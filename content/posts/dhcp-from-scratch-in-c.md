---
title: "I Built a DHCP Client and Server in C - Here Are the 4 Linux Traps That Caught Me Off Guard"
date: "2026-12-06"
#dateFormat = "2006-01-02" # This value can be configured for per-post date formatting
author: "Ayush Garg"
authorTwitter: "bebetterengineer" #do not include @
cover: ""
tags: ["networking", "linux", "c", "systems-programming"]
keywords: ["networking", "linux", "c", "dhcp"]
description: ""
showFullContent: false
readingTime: false
hideComments: false
ReadMore: Read More
---

I thought building a DHCP client and server from scratch in C would mostly be about packing structs and implementing the DORA handshake.

I was wrong. The protocol itself is straightforward. The real learning happened when the Linux kernel started silently dropping my packets, rejecting my routes, and letting my test client overwrite my laptop's DNS.

If you've ever wondered what *actually* happens between a raw Ethernet frame and a working internet connection on Linux, here are the several "aha!" moments from my build. It is best if you follow the [code](https://github.com/ayush-garg341/raw-networking/tree/main/dhcp) along. Or if you don't want to follow or see the code, just run the below commands to build client and server program.

---
## Building client and server

```bash

gcc dhcp/client.c dhcp/processlease.c -o client
gcc dhcp/server.c dhcp/lease.c -o server

```

---

## First: How Do You Test DHCP Without Breaking Your Home Wi-Fi?

You can't just run a custom DHCP client on your main Linux interface - it'll broadcast straight to your home router and fight with your real network.

To keep everything isolated, I used a Linux **network namespace** (`dhcp_client_ns`) wired to my host with a **veth pair** (basically a virtual Ethernet cable):

```bash
# 1. Create an isolated namespace for the client
sudo ip netns add dhcp_client_ns

# 2. Create a virtual cable and plug one end into the namespace
sudo ip link add veth_server type veth peer name veth_client
sudo ip link set veth_client netns dhcp_client_ns

# 3. Give the server side an IP on the host
sudo ip addr add 192.168.50.1/24 dev veth_server
sudo ip link set veth_server up

# 4. Bring up the client side with NO IP
sudo ip netns exec dhcp_client_ns ip link set lo up
sudo ip netns exec dhcp_client_ns ip link set veth_client up

# 5. Run the client and server
sudo ./server
sudo ip netns exec dhcp_client_ns ./client veth_client
```

Now my server binds to `veth_server` (UDP port 67), my client runs inside `dhcp_client_ns` on `veth_client` (UDP port 68), and nothing touches my actual LAN.

That's when the fun started.

---

## Aha Moment #1: `tcpdump` Saw My Packet, But My C Program Got Nothing

I fired up the client, sent a `DHCPDISCOVER`, and watched `tcpdump` on `veth_server`. The packet was right there—perfectly formed.

Yet my server's `recvfrom()` loop sat there completely dead.

Turns out, `tcpdump` taps into the NIC driver at Layer 2 *before* the Linux kernel's security checks run. My packet was surviving the wire, only to get silently murdered at two different checkpoints:

1. **Reverse Path Filtering (`rp_filter`):** Linux checks the Source IP of every incoming packet and asks its routing table, *"If I replied to this IP, would it go back out this same interface?"* Because a DHCP client doesn't have an IP yet, its Source IP is `0.0.0.0`. `rp_filter` saw `0.0.0.0` arriving on a `192.168.50.0/24` interface, assumed it was a spoofed packet, and dropped it.
2. **Host Firewall (`iptables`):** Even after disabling `rp_filter`, my server still got nothing. I checked `ss` and realized I had `libvirt` (`virbr0` / `dnsmasq`) running on my Ubuntu host, which puts strict rules on the `INPUT` chain blocking random interfaces from hitting UDP port 67.

Fixing both got my `recvfrom()` loop alive:

```bash
sudo sysctl -w net.ipv4.conf.all.rp_filter=0
sudo sysctl -w net.ipv4.conf.veth_server.rp_filter=0
sudo iptables -I INPUT 1 -i veth_server -p udp --dport 67 -j ACCEPT
```

**The takeaway:** Seeing a packet in `tcpdump` only proves it hit the interface. Between `tcpdump` and your socket sit `rp_filter` and `iptables`.

---

## Aha Moment #2: Why My Client Built 4 Headers, While My Server Built 1

On the client side, I had to use a raw `AF_PACKET` (`SOCK_RAW`) socket and manually construct all four layers:

```text
[ Ethernet (14B) ] -> [ IPv4 (20B) ] -> [ UDP (8B) ] -> [ DHCP Payload (240B+) ]
```

So naturally, when I started writing the server's `DHCPOFFER`, I assumed I had to build all four headers again.

Nope. On the server, I just used a normal `AF_INET` (`SOCK_DGRAM`) UDP socket and passed `struct dhcp_packet` straight to `sendto()`. Because the server already has a valid IP (`192.168.50.1`), the Linux kernel happily wraps the DHCP payload in UDP, IPv4, and Ethernet headers for me.

**The catch:** In a normal UDP echo server, you just take the `client_addr` struct from `recvfrom()` and pass it right back to `sendto()`. If you do that in DHCP, it fails immediately—because the client's Source IP was `0.0.0.0`.

Instead, you have to explicitly broadcast the reply to `255.255.255.255:68`:

```c
struct sockaddr_in broadcast_addr;
memset(&broadcast_addr, 0, sizeof(broadcast_addr));
broadcast_addr.sin_family      = AF_INET;
broadcast_addr.sin_port        = htons(68);
broadcast_addr.sin_addr.s_addr = inet_addr("255.255.255.255");
```

If you're wondering how the right client knows the offer is for them when it's broadcast to everyone: every client receives it at the hardware level and filters it in software using `chaddr` (its MAC address) and `xid` (the transaction ID) inside the DHCP payload.

---

## Aha Moment #3: I Accidentally Overwrote My Host's DNS (and Hit `EBUSY`)

Once DORA worked, I wanted my client to write the DNS server (`8.8.8.8`) to `/etc/resolv.conf`.

I assumed that because my client was running inside `dhcp_client_ns`, it was completely isolated from my laptop. It wasn't. **Network namespaces isolate interfaces and routing tables—they do NOT isolate the filesystem.** That's the job of a *mount* namespace. So my test client happily clobbered my Ubuntu host's `/etc/resolv.conf`.

Thankfully, `ip netns exec` has a built-in trick for this. If you create `/etc/netns/dhcp_client_ns/resolv.conf`, `ip netns exec` automatically spins up a private mount namespace and bind-mounts that file right on top of `/etc/resolv.conf`.

Problem solved, right? Almost.

Like a good Linux programmer, I wrote my DNS config to `/etc/resolv.conf.tmp` and called `rename()` to swap it in atomically. It failed with `EBUSY` ("Device or resource busy"), leaving my file at 0 bytes.

**Why?** Because `/etc/resolv.conf` inside the namespace is an *active single-file bind mount*, and the Linux kernel forbids `rename()` from unlinking and replacing a mount point.

The fix was to drop `rename()` and open `/etc/resolv.conf` directly with `fopen("/etc/resolv.conf", "w")`, which truncates and writes straight through the bind mount into the underlying inode.

Here are some pictures that shows the host system `resolve.conf` and `netns resolve.conf` state before running the client/server program and after running the client/server program. You will notice that after we run the program, the `netns resolve.conf` is populated with DNS nameserver and you are able to ping any system. But before running the client/server program, the same ping is failing because we don't have any DNS server set in  `netns resolve.conf`.

![File state before running the program](before.png)

![During prog run](prog_run.png)

![File state after running the program](after.png)

**Note**: You will not be able to ping successfully unless you run Step 4 commands. Even though you will find that netns resolve.conf is populated with DNS nameserver.

---

## Aha Moment #4: Getting Real Internet Inside the Namespace

Writing the IP, subnet mask, and gateway to a `.lease` file doesn't actually configure anything in the kernel. To make `ping 8.8.8.8` work from inside `dhcp_client_ns`, my C client had to push the config via `ioctl()` in a very specific order:

1. `SIOCSIFADDR` (assign `192.168.50.2`)
2. `SIOCSIFNETMASK` (assign `255.255.255.0`)
3. `SIOCSIFFLAGS` (`IFF_UP | IFF_RUNNING` — this makes the kernel auto-insert the local `192.168.50.0/24` route)
4. `SIOCADDRT` (install `default via 192.168.50.1`)

If you try to run step 4 before step 3, the kernel rejects it with `ENETUNREACH` because it doesn't know `192.168.50.1` is reachable on-link yet.

Even after that, pinging `192.168.50.1` worked, but pinging `8.8.8.8` still timed out. Two walls left on the host:
* **IP Forwarding:** Linux defaults to `net.ipv4.ip_forward=0` so laptops don't act as routers.
* **NAT (`MASQUERADE`):** Even with forwarding on, packets left my laptop with Source IP `192.168.50.2`. My home router has no idea what `192.168.50.0/24` is, so the return packets from `8.8.8.8` got dropped. So MASQUERADE rewrites the source IP address of outgoing packets to match the Linux host's outbound interface IP, letting devices on a private network share one external IP address.

**Note**: There are two kind of IPs now on your linux, one what router has assigned to your linux machine for the internet connectivity and the other is what we have assigned to the interface veth_server `192.168.50.1` ( our veth_client is `192.168.50.2` assigned by DHCP server)

Four lines on the host opened the door to the real internet:

```bash
OUT_IF=$(ip route show default | awk '{print $5; exit}')

sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 192.168.50.0/24 -o "$OUT_IF" -j MASQUERADE
sudo iptables -A FORWARD -i veth_server -o "$OUT_IF" -j ACCEPT
sudo iptables -A FORWARD -i "$OUT_IF" -o veth_server -m state --state RELATED,ESTABLISHED -j ACCEPT
```

This article is very dense in terms of linux concepts and commands. So if you feel stuck please read more on the internet or take help from AI. Once you read this article complete, you will be able to relate it to existing concepts like Docker. Docker does similar port forwarding so that data goes out of container and in-container from outside. Running `if config` you will see that docker also creates an interface with the name bridge something.

---

*(Bonus tip if you're debugging this in C: you can launch GDB directly inside the namespace with `sudo ip netns exec dhcp_client_ns gdb --args ./client veth_client` and print IP addresses live using `p (char *)inet_ntoa(*(struct in_addr *)&dhcp->yiaddr)`.)* You will find many more upcoming and existing interesting projects on my github.

---

You can check out the full C source code and lab scripts in my GitHub repo: `[https://github.com/ayush-garg341/raw-networking/tree/main/dhcp]`

If you've ever built a network protocol from scratch on Linux, what was the weirdest kernel behavior or silent packet drop that tripped you up? Let me know.
