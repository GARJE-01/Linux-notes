# Module 8 — Networking Commands 🌐

[⬅ Module 7](../07-monitoring/README.md) · [Roadmap](../../README.md) · [Next: Module 9 ➡](../09-text-processing/README.md)

**You will learn:** test connectivity, trace routes, resolve DNS, inspect interfaces and connections, call APIs, scan ports, view firewall rules.

---

## 🗺️ Command Map

```mermaid
mindmap
  root((Networking))
    Connectivity
      ping
      telnet
      traceroute
      tracepath
      mtr
    DNS
      nslookup
      dig
      whois
    Interfaces
      ifconfig
      ip addr
      iwconfig
      ifplugstatus
    Connections
      netstat
      ss
      arp
    Security
      nmap
      iptables
    Transfer
      curl
      wget
    Utilities
      route
      watch
      nc
```

## 🪜 Debugging Ladder (bottom-up)

```mermaid
flowchart TD
    A[1. Is my interface up?<br/>ip addr · ifconfig] --> B[2. Can I reach my gateway / internet by IP?<br/>ping 8.8.8.8]
    B --> C[3. Does DNS work?<br/>nslookup / dig google.com]
    C --> D[4. Is the port open?<br/>telnet / nc host port]
    D --> E[5. Where does it break?<br/>traceroute / mtr]
    E --> F[6. Is the app answering?<br/>curl -I url]
```

> Ping `8.8.8.8` works but `ping google.com` fails → **DNS problem**.

---

## 🚪 Ports Cheat

```
22 SSH · 80 HTTP · 443 HTTPS · 53 DNS · 3306 MySQL
5432 PostgreSQL · 6379 Redis · 27017 MongoDB · 3000 Node app
```

Ports are numbered "docks" where connections park 🚢.

| Port | Protocol | Encrypted |
|---|---|---|
| 80 | HTTP | ❌ |
| 443 | HTTPS | ✅ TLS |

---

## 📡 Connectivity

### `ping`
```bash
ping google.com            # Ctrl+C to stop
ping -c 5 google.com       # 5 packets only
# 64 bytes from 142.250.x.x: time=1.2 ms
# 5 packets transmitted, 5 received, 0% packet loss
```
Look for: **packet loss %** and **time (latency)**.

### `traceroute` / `tracepath` / `mtr`
```bash
traceroute youtube.com     # every hop
tracepath youtube.com      # simpler, max 30 hops
mtr youtube.com            # live ping + traceroute
```
> 🎯 "How many hops between source and destination?" → **traceroute**.

```mermaid
flowchart LR
    Y[You] --> R1[Router 1] --> R2[ISP] --> R3[Backbone] --> R4[Data center] --> S[youtube.com]
```

### `telnet` / `nc` — is a port open?
```bash
telnet google.com 80
telnet google.com 443
nc -zv google.com 443      # quick port test
```

## 🔎 DNS

```bash
nslookup google.com        # domain → IP
dig google.com             # detailed records
dig +short google.com      # IP only
dig google.com MX          # mail records
whois google.com           # registration info
```

```mermaid
sequenceDiagram
    Browser->>Resolver: google.com?
    Resolver->>Root/TLD/Authoritative: ask
    Root/TLD/Authoritative-->>Resolver: 142.250.x.x
    Resolver-->>Browser: 142.250.x.x
```

## 🔌 Interfaces

```bash
sudo apt install net-tools -y     # for ifconfig, netstat, route, arp
ifconfig                          # old style
ip addr show                      # modern
ip a                              # short
```

| Interface | Meaning |
|---|---|
| `lo` | loopback, `127.0.0.1` / localhost |
| `eth0` / `ens5` | main network card |
| `docker0` | Docker's virtual bridge |
| `wlan0` | Wi-Fi |

## 🔗 Connections

```bash
netstat                    # connections
netstat -tulnp             # listening TCP/UDP ports + process
ss -tulnp                  # modern netstat
arp -a                     # IP ↔ MAC table
```

`-t` tcp · `-u` udp · `-l` listening · `-n` numeric · `-p` process.

| State | Meaning |
|---|---|
| LISTEN | waiting for connections |
| ESTABLISHED | healthy active connection |
| TIME_WAIT | closed, waiting to clean up |

> "Is my app listening on 8080?" → `ss -tulnp | grep 8080`

## 📥 curl vs wget

```bash
curl https://api.github.com/users/octocat
curl -X GET https://api.github.com/users/octocat | jq     # pretty JSON
curl -I https://google.com                                # headers only
curl -o page.html https://example.com                     # save
curl -X POST -H "Content-Type: application/json" -d '{"a":1}' https://httpbin.org/post
wget https://example.com/report.pdf                       # download
```

```
curl → "API, give me data!"        (talk to APIs)
wget → "Download this file!"        (save files)
```

## 🔭 nmap

```bash
sudo apt install nmap -y
nmap -v example.com
# 80/tcp open http · 443/tcp open https
```
> ⚠️ Only scan systems you own or have written permission to test.

## 🔥 Routing & Firewall

```bash
route                              # kernel routing table
ip route                           # modern
sudo iptables --list-rules         # firewall rules
sudo iptables -L -n -v             # readable
```

## ⏱️ watch

```bash
watch df -h                        # every 2 s
watch -n 5 "ps aux | wc -l"        # every 5 s
```

---

## 🧪 Mini Lab

```bash
ping -c 3 8.8.8.8
ping -c 3 google.com
nslookup google.com
traceroute google.com
curl -I https://google.com
ss -tulnp
ip a
```

## ❓ Recall Questions

<details><summary>1. ping 8.8.8.8 works, ping google.com fails?</summary>DNS issue.</details>
<details><summary>2. Count hops to a destination?</summary>traceroute.</details>
<details><summary>3. curl vs wget?</summary>API calls vs file downloads.</details>
<details><summary>4. What is lo?</summary>Loopback interface, 127.0.0.1.</details>
<details><summary>5. Ports for HTTP/HTTPS/SSH?</summary>80 / 443 / 22.</details>
<details><summary>6. Modern replacement for netstat/ifconfig?</summary>ss and ip.</details>

[⬅ Module 7](../07-monitoring/README.md) · [Roadmap](../../README.md) · [Next: Module 9 ➡](../09-text-processing/README.md)
