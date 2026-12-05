# Lab 3: Networking and the GPU Networking Stack

Previous: [Lab 2](../02-programming-languages/) · [Roadmap](../../README.md#layer-3-networking-and-the-gpu-networking-stack) · Next: [Lab 4](../04-databases-and-storage/)

**Goal.** Watch your own traffic: the hops, the DNS lookups, the handshake, the packets.

---

## Lab 3.1: Your addresses and routes

```bash
# macOS
ipconfig getifaddr en0
netstat -rn | head -15        # routing table
# Linux / WSL
ip addr
ip route

curl -s https://ifconfig.me ; echo   # your public IP
```

Answer: why is your laptop's IP different from your public IP? What sits in between?

## Lab 3.2: Trace the path

```bash
ping -c 4 google.com
traceroute google.com          # Windows: tracert google.com
```

Count the hops. Where does the latency jump? That's usually where you leave your ISP.

## Lab 3.3: Watch DNS resolve

```bash
dig google.com
dig +trace google.com          # every step from the root servers down
dig google.com MX
dig -x 8.8.8.8                 # reverse lookup
```

Then go to [Mess With DNS](https://messwithdns.net/), create a record, and look it up with `dig`.

## Lab 3.4: HTTP, TLS and APIs

```bash
curl -v https://api.github.com 2>&1 | head -40    # read the TLS handshake and headers
curl -s https://api.github.com/repos/kubernetes/kubernetes | head -20
curl -I http://github.com                          # notice the redirect to HTTPS
```

Answer: which TLS version did the handshake use? What status code did the HTTP request get, and why?

## Lab 3.5: Capture packets

Install [Wireshark](https://www.wireshark.org/), start a capture on your Wi-Fi interface, and load a website.

Filter by:
- `dns` to see the lookups
- `tcp.flags.syn == 1` to see the start of each TCP handshake
- `tls.handshake` to see the TLS hello messages

## Lab 3.6: Run a proxy

```bash
docker run -d --name web -p 8080:80 nginx
curl -I localhost:8080
docker logs web
docker rm -f web
```

Containers are covered in Layer 6. For now, note that nginx answered on port 8080 because that port was mapped to the container.

## Lab 3.7: The GPU networking stack, on paper

After the reading, fill in this table from memory:

| Connection | Technology |
|---|---|
| GPU to GPU in the same server | |
| GPU to GPU across servers | |
| Server to server without the CPU | |
| The two fabrics that carry it | |

Answers: NVLink; NVLink Switch or the network fabric; RDMA; InfiniBand and RoCE.

---

## Self-check

1. What's the difference between TCP and UDP? Give one use for each.
2. How many usable hosts are in a `/24`? In a `/28`?
3. What happens, step by step, when you type a URL and press Enter?
4. What's the difference between latency and bandwidth?
5. What is MTU, and what goes wrong when it's misconfigured?
6. REST vs gRPC vs WebSockets: when would you pick each?
7. What does BGP do?
8. What is RDMA, and why does it matter for AI clusters?
9. InfiniBand vs RoCE: what's the difference?
