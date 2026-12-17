# Linux Networking Basics

> **`ip` · `ss` · `nmcli` · DNS · Firewall: the DevOps practical view.**
>
> Previous: [tar, Compression & Backups](05-tar-compression-backups.md) · Next: [Processes & Signals](07-processes-signals.md)

> 🧠 **DevOps networking mindset:** as a DevOps engineer, networking means answering four questions:
>
> 1. **Can my service bind to a port?**
> 2. **Can two machines talk to each other?**
> 3. **Is DNS resolving correctly?** (And is the IP **static or dynamic**?)
> 4. **Is the firewall blocking it?**
>
> Treat it as a rule of thumb that these four questions explain **~95% of network failures**.

## Table of Contents

1. [Networking Fundamentals in 5 Minutes](#1-networking-fundamentals-in-5-minutes)
2. [Check the IP Address: The First Thing You Do](#2-check-the-ip-address-the-first-thing-you-do)
3. [Connectivity Testing: `ping`, `traceroute`, `mtr`](#3-connectivity-testing-ping-traceroute-mtr)
4. [DNS Diagnostics](#4-dns-diagnostics)
5. [Ports & Listening Services](#5-ports--listening-services)
6. [NetworkManager & `nmcli`](#6-networkmanager--nmcli)
7. [`nmtui`: Beginner-Friendly Text UI](#7-nmtui-beginner-friendly-text-ui)
8. [Hostname & Routing](#8-hostname--routing)
9. [Firewall: `firewalld` & `iptables`](#9-firewall-firewalld--iptables)
10. [Production Debug Scenario: App Not Accessible](#10-production-debug-scenario-app-not-accessible)
11. [Complete Linux DevOps Mental Map](#11-complete-linux-devops-mental-map)

---

## 1. Networking Fundamentals in 5 Minutes

> **Note:** *Added.* This section is new. It explains the vocabulary that the rest of this topic depends on (IP, port, gateway, DNS, CIDR).

### Core Concept

| Term | What it is | Analogy |
|---|---|---|
| **IP address** | A machine's address on a network (e.g. `192.168.1.50`) | A building's street address |
| **Port** | A number (0–65535) that identifies one service on that machine (e.g. `443`) | An apartment number inside the building |
| **Interface** | A network connection point (`eth0`, `ens5`, `wlan0`, `lo`) | A door of the building |
| **MAC address** | A hardware ID burned into a network card | The building's serial number |
| **Subnet / CIDR** | A range of IPs on the same local network (`192.168.1.0/24`) | A neighborhood |
| **Gateway** | The router that forwards traffic **out** of your subnet | The neighborhood's exit to the highway |
| **DNS** | Translates names (`google.com`) into IPs | A phone book |
| **TCP / UDP** | Transport protocols. TCP = reliable, connection-based (web, SSH, DBs). UDP = fast, no connection (DNS, video) | A registered letter vs a postcard |

### How It Works

What happens when you run `curl http://app.example.com:8080`:

```mermaid
sequenceDiagram
    participant C as Your machine
    participant D as DNS server
    participant G as Gateway / router
    participant F as Server firewall
    participant A as App on port 8080
    C->>D: What is the IP of app.example.com?
    D-->>C: 203.0.113.10
    C->>G: Packet to 203.0.113.10:8080 (not in my subnet)
    G->>F: Routed across networks
    F->>A: Allowed? Port 8080 open → deliver
    A-->>C: HTTP response
```

**Every arrow is a place where things can break**: DNS, routing/gateway, the firewall, or the app not listening. The rest of this topic gives you a tool for checking each one.

### Quick Summary

- **IP** finds the machine, **port** finds the service, **DNS** turns names into IPs, the **gateway** gets you off your subnet, and the **firewall** decides what gets in.

---

## 2. Check the IP Address: The First Thing You Do

### Core Concept

Before debugging any network issue, you must know **what address your system has**.

🧠 **DevOps habit:** *no IP = no service = no debugging.*

### How It Works

The kernel assigns one or more IPs to each **interface**. They come either from **DHCP** (dynamic: handed out automatically by a server or router) or from a **static** configuration (fixed: set by you). `ip` (from the `iproute2` package) is the modern tool for viewing them.

### Practical Examples

```bash
# Modern command (use this)
ip a
ip addr show                     # same, long form
ip addr show eth0                # one specific interface only

# Older systems (may not be installed by default)
ifconfig
ifconfig eth0

# Quick: just show the IPs without interface detail
hostname -I
hostname -I | awk '{print $1}'   # only the first (primary) IP
```

**Reading `ip a` output:**

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    inet 127.0.0.1/8 scope host lo
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 00:0c:29:ab:12:34 brd ff:ff:ff:ff:ff:ff               # MAC address
    inet 192.168.1.50/24 brd 192.168.1.255 scope global eth0          # IP address / subnet mask (CIDR)
    inet6 fe80::20c:29ff:feab:1234/64 scope link                      # IPv6 link-local
```

| Field | Example | Meaning |
|---|---|---|
| **Interface state** | `UP,LOWER_UP` | The interface is administratively **up** and **physically connected** (cable/link present) |
| **inet** | `192.168.1.50/24` | **IPv4 address** with a CIDR subnet mask (`/24` = `255.255.255.0`) |
| **link/ether** | `00:0c:29:ab:12:34` | **MAC (hardware) address**: unique per network interface |
| **lo** | `127.0.0.1/8` | **Loopback**: internal only. No external traffic goes here |
| **inet6** | `fe80::.../64` | **IPv6 link-local** address: auto-generated, scope limited to the LAN |

### 💡 Engineering Insight: CIDR Notation

The number after the `/` says how many bits of the address are the **network** part. The rest identifies the **host**.

| CIDR | Addresses | Subnet mask | Typical use |
|---|---|---|---|
| **/32** | 1 (single host) | `255.255.255.255` | Firewall rules targeting exactly **one IP** |
| **/24** | 256 (**254 usable**) | `255.255.255.0` | Most common in **office/server LANs** |
| **/16** | **65,536** | `255.255.0.0` | Common in **cloud VPCs** (AWS, GCP) |
| **/8** | 16.7 million | `255.0.0.0` | e.g. `10.0.0.0/8`, `127.0.0.0/8` |

> **Note:** *Added.* Why only 254 usable in a `/24`? The first address (`.0`) identifies the **network** itself, and the last (`.255`) is the **broadcast** address. Also good to know: the **private** IP ranges that never appear on the public internet are **`10.0.0.0/8`**, **`172.16.0.0/12`** and **`192.168.0.0/16`**. If a cloud server shows only a `10.x` or `172.x` address, its public IP is handled by the cloud provider (via NAT), not configured on the machine.

### Common Pitfalls

- **Interface is `DOWN`:** there's no IP at all. Bring it up with `sudo ip link set eth0 up` (or `nmcli con up <name>`).
- **Seeing only `127.0.0.1`:** loopback is always present, so it doesn't mean the network works.
- **An address starting with `169.254.x.x`:** DHCP failed, and the system picked a fallback "link-local" address. Check the DHCP server or cable.
- **Interface names:** don't assume `eth0`. Modern systems use names like `enp0s3`, `ens5` or `eno1`. Check with `ip -br a`.

> **Note:** *Added.* `ip -br a` (brief) gives a clean one-line-per-interface summary:
>
> ```text
> lo      UNKNOWN  127.0.0.1/8 ::1/128
> eth0    UP       192.168.1.50/24 fe80::20c:29ff:feab:1234/64
> ```

### Quick Summary

- **`ip a`** (modern) · `ifconfig` (legacy) · **`hostname -I`** (just the IPs)
- `/24` = 254 hosts · `/16` = 65,536 · `/32` = one host
- `UP,LOWER_UP` = up and connected

---

## 3. Connectivity Testing: `ping`, `traceroute`, `mtr`

### Core Concept

- **`ping`** asks "can I reach that host, and how fast?" It sends small ICMP "echo" packets and waits for replies.
- **`traceroute` / `mtr`** ask "**which path** do my packets take, and **where** do they get stuck?"

### How It Works

Test **in layers**, from near to far. The first layer that fails tells you where the problem is:

```mermaid
flowchart LR
    A["ping 127.0.0.1<br/>local stack"] --> B["ping 192.168.1.1<br/>gateway"]
    B --> C["ping 8.8.8.8<br/>internet, no DNS"]
    C --> D["ping google.com<br/>internet + DNS"]
```

### Practical Examples

```bash
ping google.com                  # test DNS + internet reachability
ping 8.8.8.8                     # test internet WITHOUT DNS (bypasses DNS issues)
ping 192.168.1.1                 # test local gateway reachability
ping -c 4 google.com             # send exactly 4 packets, then stop
ping -i 0.2 google.com           # faster pings (200 ms interval)
```

```text
PING google.com (142.250.80.46) 56(84) bytes of data.
64 bytes from 142.250.80.46: icmp_seq=1 ttl=117 time=12.4 ms
64 bytes from 142.250.80.46: icmp_seq=2 ttl=117 time=12.1 ms
--- google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
```

On Linux, `ping` runs **forever** until you press **Ctrl + C**. Use `-c` to limit it.

**If ping fails: DNS issue? Gateway issue? Firewall?** Use the table to narrow it down:

| What Fails | Likely Cause & Next Step |
|---|---|
| `ping 8.8.8.8` fails | **No internet route**: check the gateway (`ip route`) and whether the interface is up (`ip a`) |
| `ping google.com` fails but `8.8.8.8` works | **DNS issue**: check `/etc/resolv.conf`, try `dig google.com @8.8.8.8` |
| `ping <gateway>` fails | **Wrong IP config** or gateway unreachable: check `ip route show` |
| ping works, service unreachable | **Firewall blocking the port**: check `firewall-cmd --list-all` or `iptables -L` |
| ping works, DNS fails | `/etc/resolv.conf` has the **wrong nameserver**: check and fix the `nameserver` entry |

**Path tracing with `traceroute` & `mtr`:**

```bash
traceroute google.com            # trace each hop to the destination
traceroute -n google.com         # skip reverse DNS lookups (faster)
mtr google.com                   # real-time traceroute + ping stats (the best tool)
mtr --report google.com          # run once and print a report
```

```text
 1  192.168.1.1     0.512 ms
 2  10.20.0.1       4.103 ms
 3  * * *                         ← this hop doesn't answer traceroute probes (often normal)
 4  142.250.80.46  12.230 ms
```

### Common Pitfalls

- **"Ping fails, so the server is down."** Not necessarily. Many networks and **cloud security groups block ICMP** by default. A server can serve HTTPS perfectly while ignoring ping. Test the real port instead (`curl`, `nc -zv host 443`).
- **`* * *` in traceroute** usually just means that router doesn't reply to probes. Only worry if every hop **after** it is also `*`.
- **Missing tools:** `traceroute`, `mtr` and `dig` often aren't installed on minimal images (`sudo apt install traceroute mtr-tiny dnsutils` / `sudo dnf install traceroute mtr bind-utils`).

### Quick Summary

- Test in layers: **loopback → gateway → 8.8.8.8 → google.com**
- `ping -c 4` · `traceroute -n` · `mtr --report`
- A ping failure ≠ service down (ICMP may be blocked).

---

## 4. DNS Diagnostics

### Core Concept

**DNS (Domain Name System)** turns names into IP addresses. If DNS is wrong, traffic goes to the wrong server, or nowhere at all. Classic symptom: **`ping 8.8.8.8` works, `ping google.com` doesn't.**

### How It Works

```mermaid
flowchart LR
    A["App asks for<br/>app.example.com"] --> B{"/etc/hosts<br/>has it?"}
    B -- Yes --> R[Use that IP]
    B -- No --> C["Nameserver listed in<br/>/etc/resolv.conf"]
    C --> R
```

1. Linux checks **`/etc/hosts`** first (local overrides; the order comes from `/etc/nsswitch.conf`).
2. If the name isn't there, it asks the **nameserver(s)** listed in **`/etc/resolv.conf`**.

### Practical Examples

```bash
cat /etc/resolv.conf             # which DNS server is configured?
```

```text
nameserver 127.0.0.53
search ec2.internal
```

```bash
dig google.com                   # detailed DNS query (preferred)
nslookup google.com              # simpler DNS lookup
host google.com                  # quick single-line answer
dig google.com @8.8.8.8          # query a SPECIFIC DNS server
dig -x 142.250.80.46             # reverse DNS lookup (IP → hostname)
dig +trace google.com            # trace the full resolution path
dig +short google.com            # just the IP(s)
```

```text
;; ANSWER SECTION:
google.com.		137	IN	A	142.250.80.46
;; Query time: 11 msec
;; SERVER: 127.0.0.53#53(127.0.0.53)
```

> **Note:** *Added.*
> - **`127.0.0.53` in `resolv.conf`** means **systemd-resolved** is running as a local DNS cache (the default on Ubuntu). See the real upstream servers with **`resolvectl status`**, and don't edit `resolv.conf` directly, because it gets regenerated.
> - **`getent hosts app.example.com`** resolves a name **exactly the way applications do** (including `/etc/hosts`). `dig` talks to DNS servers directly and **ignores `/etc/hosts`**, which explains many "dig says X but my app connects to Y" mysteries.

### Common Pitfalls

- **Stale entries in `/etc/hosts`** silently override DNS. Check them first when one machine resolves differently from all the others.
- **DNS caching:** after changing a DNS record, clients may keep the old answer until its **TTL** (the `137` in the dig output, in seconds) expires.
- **Editing `resolv.conf` by hand** on a system managed by NetworkManager or systemd-resolved: your change disappears at the next reconnect. Set DNS via `nmcli` (see [Section 6](#6-networkmanager--nmcli)).

### Quick Summary

- `/etc/hosts` first, then `/etc/resolv.conf` nameservers.
- `dig NAME`, `dig NAME @8.8.8.8`, `dig +short`, `dig -x IP`
- `getent hosts NAME` = what your app actually sees.

---

## 5. Ports & Listening Services

### Core Concept

🧠 **DevOps thinking:** *app running ≠ app reachable.* A process must actively **listen** on a port for traffic to reach it. Verifying this is **step 2 of every service debug**.

### How It Works

When an app starts, it **binds** to an **address + port** and listens there. **Which address** it binds to decides who can reach it:

| Local Address | Meaning | DevOps Implication |
|---|---|---|
| `0.0.0.0:80` | Listening on **ALL interfaces** | Accessible from any network: typical for public web services |
| `127.0.0.1:3306` | Listening on **localhost only** | MySQL is only accessible locally. Correct for a DB, but not reachable externally |
| `192.168.1.50:8080` | One **specific interface** only | The service is bound to one NIC. Other interfaces can't reach it |
| `[::]:443` (`:::443` in netstat) | **All IPv6 interfaces** | The IPv6 equivalent of `0.0.0.0`. On dual-stack systems this often covers IPv4 too |

### Practical Examples

```bash
# Modern: ss (socket statistics): preferred
ss -tulnp
#   -t TCP  -u UDP  -l listening  -n numeric (no DNS lookups)  -p show process

ss -tulnp | grep 80              # example from the basics
ss -tulnp | grep ':80'           # is anything on port 80?
ss -tulnp | grep nginx           # is nginx listening?
ss -tulnp | grep ':8080'         # app port check

# Legacy: netstat (may need the net-tools package)
netstat -tulnp
netstat -an | grep ESTABLISHED   # all active connections

# Which process owns a specific port?
lsof -i :80                      # who is using port 80?
lsof -i :8080 -n -P              # port 8080, no DNS or port-name lookups
lsof -i -p $(pgrep nginx)        # all ports a specific process is using
```

**`ss` output explained:**

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
tcp   LISTEN 0      128    0.0.0.0:80         0.0.0.0:*         users:(("nginx",pid=1234,fd=6))
tcp   LISTEN 0      80     127.0.0.1:3306     0.0.0.0:*         users:(("mysqld",pid=880,fd=21))
#                          └── 0.0.0.0   = all interfaces
#                              127.0.0.1 = localhost only (not publicly accessible!)
```

> **Note:** *Added.*
> - Run `ss -tulnp` with **`sudo`**. Without it, the **Process** column is empty for services owned by other users (like root's nginx).
> - `lsof -i -p $(pgrep nginx)` only works when `pgrep` returns **one** PID. nginx usually has several (master + workers), so use `sudo lsof -i -a -c nginx` instead.
> - `ss -tnp state established` lists active connections (the modern version of `netstat -an | grep ESTABLISHED`).

### Common Port Reference

| Port | Protocol | Service | DevOps Notes |
|---|---|---|---|
| 22 | TCP | **SSH** | Remote access. Restrict it with a firewall to known IPs |
| 80 | TCP | **HTTP** | Web traffic. Often redirects to 443 in prod |
| 443 | TCP | **HTTPS** | Encrypted web. Requires a TLS certificate |
| 3306 | TCP | **MySQL** | Bind to `127.0.0.1` unless replication is needed |
| 5432 | TCP | **PostgreSQL** | Same as MySQL: local bind by default |
| 6379 | TCP | **Redis** | Cache. Never expose publicly without auth |
| 8080 | TCP | **App servers** | Common dev/staging port for Java, Node and Python apps |
| 9090 | TCP | **Prometheus** | Metrics. Restrict to the monitoring network |
| 2375/2376 | TCP | **Docker API** | ⚠️ **Never expose 2375 (unencrypted) publicly** |

> **Note:** *Added.* Ports **below 1024** are "privileged": only root (or a process given the `CAP_NET_BIND_SERVICE` capability) can bind to them. That's why apps run as normal users usually use `8080` and sit behind nginx on `80`/`443`. Also: `53` (DNS, UDP+TCP) and `25` (SMTP).

### Common Pitfalls

- **App binds to `127.0.0.1`, but you need it externally:** the app is running fine, but external traffic can never reach it. Check the app config for a `bind` or `listen` address, and change it to `0.0.0.0` (or the specific interface IP).
- **`Address already in use` error:** another process owns that port. Find it with `lsof -i :PORT` (or `ss -tulnp | grep :PORT`), then decide whether to stop it or change your app's port.
- **Loose grep:** `grep 80` also matches `8080` and `180`. Use `grep ':80 '`.

### Quick Summary

- **`sudo ss -tulnp`** = what's listening, and which process owns it.
- `0.0.0.0` = everyone · `127.0.0.1` = this machine only.
- Port conflict → `lsof -i :PORT`.

---

## 6. NetworkManager & `nmcli`

### Core Concept

Modern **RHEL, CentOS, Rocky, AlmaLinux and Fedora** systems manage network configuration through **NetworkManager**, a background service. **`nmcli`** is its command-line interface: reliable, scriptable, and **persistent across reboots**.

### How It Works

NetworkManager separates two ideas:

| Term | Meaning | Example |
|---|---|---|
| **Device** | A real network interface | `eth0`, `ens192` |
| **Connection** (profile) | A saved set of settings (IP, gateway, DNS) that can be applied to a device | `citynet`, `Wired connection 1` |

```mermaid
flowchart LR
    P["Connection profile 'citynet'<br/>IP, gateway, DNS"] -->|nmcli con up| D["Device eth0"]
    P -.->|stored in| F["/etc/NetworkManager/system-connections/"]
```

You **modify the profile**, then **re-activate** it to apply the changes.

> **Note:** *Added.* **Not every distro uses NetworkManager for servers.** Ubuntu **Server** uses **netplan** (YAML files in `/etc/netplan/`, applied with `sudo netplan apply`), and Debian servers often use `/etc/network/interfaces`. Cloud VMs typically get their IP through DHCP and cloud-init. Check which one you have with `systemctl is-active NetworkManager`.

### Practical Examples: Inspect Connections

```bash
nmcli con show                   # all configured connections
nmcli con show --active          # only currently active connections
nmcli device status              # all network interfaces and their state
nmcli device show eth0           # full detail for one interface
nmcli con show 'Wired connection 1'   # current IP, gateway and DNS for one connection
```

```text
NAME     UUID                                  TYPE      DEVICE
citynet  7f3c2a1e-6c0b-4b1a-9a33-0d5f2b8e1c44  ethernet  eth0
lo       a1b2c3d4-0000-4000-8000-000000000001  loopback  lo
```

### Configure a Static IP: Full Workflow (Production Skill)

```bash
# Step 1: identify the connection name (the NAME column, e.g. 'citynet' or 'Wired connection 1')
nmcli con show

# Step 2: switch from DHCP to static
nmcli con mod citynet ipv4.method manual

# Step 3: set the IP address with a CIDR mask
nmcli con mod citynet ipv4.addresses 192.168.0.100/24

# Step 4: set the gateway
nmcli con mod citynet ipv4.gateway 192.168.0.1

# Step 5: set DNS (single, or several comma-separated)
nmcli con mod citynet ipv4.dns 8.8.8.8
nmcli con mod citynet ipv4.dns '8.8.8.8,8.8.4.4'

# Step 6: apply by cycling the connection
nmcli con down citynet
nmcli con up citynet
# or in one line:
nmcli con down citynet && nmcli con up citynet

# Step 7: verify
ip a show eth0
ping -c 2 8.8.8.8
```

> **Note:** *Added.* **⚠️ Over SSH, `nmcli con down` cuts off your own session**, so the `up` never runs and you're locked out. When working remotely, apply changes with a **single command** that doesn't drop the link first:
>
> ```bash
> sudo nmcli con up citynet          # re-applies the profile in place
> # or
> sudo nmcli device reapply eth0
> ```
>
> Better still, keep a console session (cloud serial console, iDRAC/iLO, hypervisor console) open while changing network settings remotely.

**Switch back to DHCP:**

```bash
nmcli con mod citynet ipv4.method auto
nmcli con mod citynet ipv4.addresses ''
nmcli con mod citynet ipv4.gateway ''
nmcli con mod citynet ipv4.dns ''
nmcli con down citynet && nmcli con up citynet
```

### Connection Management (Enable / Disable / Remove)

```bash
nmcli con up citynet             # activate (enable) a connection
nmcli con down citynet           # deactivate (disable) a connection
nmcli con delete citynet         # remove the connection config
nmcli con reload                 # re-read config files from disk

# Create a new connection from scratch
nmcli con add type ethernet ifname eth0 con-name myconn \
  ipv4.method manual ipv4.addresses 10.0.0.5/24 \
  ipv4.gateway 10.0.0.1 ipv4.dns 8.8.8.8
nmcli con up myconn
```

> **Note:** *Added.* `nmcli` changes need **root** (`sudo`). Also, `nmcli` accepts abbreviations: `con` = `connection`, `mod` = `modify`, `dev` = `device`.

### ⚠️ Where Network Config Is Stored (Don't Edit It Directly)

- NetworkManager stores connections in **`/etc/NetworkManager/system-connections/`**.
- Editing these files directly can cause NetworkManager to **ignore or corrupt** them.
- **Best practice:** always use **`nmcli` or `nmtui`** to modify connections. If you must edit the files, run **`nmcli con reload`** after saving.

### Common Pitfalls

- **Forgetting `ipv4.method manual`:** the address is added, but DHCP stays on, so the interface ends up with two IPs or the old one comes back.
- **Connection names with spaces** must be quoted: `nmcli con mod 'Wired connection 1' ...`.
- **`ipv4.dns` replaces the list.** Use `+ipv4.dns 1.1.1.1` to **add** to it.
- **IP conflicts:** picking a static IP that's inside the DHCP range (or already in use) causes intermittent failures. Check first with `ping` or `arping`.

### Quick Summary

- Inspect: `nmcli con show [--active]`, `nmcli device status`
- Static IP: `ipv4.method manual` + `ipv4.addresses` + `ipv4.gateway` + `ipv4.dns` → `nmcli con up NAME`
- Never hand-edit `/etc/NetworkManager/system-connections/`. Use `nmcli`/`nmtui`.

---

## 7. `nmtui`: Beginner-Friendly Text UI

### Core Concept

**`nmtui`** is a **text-based menu** (a "TUI") for NetworkManager. It does the same things as `nmcli`, using arrow keys instead of commands.

```bash
sudo nmtui
```

It opens a menu with three options: **Edit a connection**, **Activate a connection**, and **Set system hostname**. Use the **arrow keys/Tab** to move, **Enter** to select, and **Esc** to go back.

**Useful when:**

- There's **no GUI**
- You only have **SSH access**
- You're doing **manual troubleshooting**

### Common Pitfalls

- Activating or deactivating a connection in `nmtui` over SSH has the same **lock-out risk** as `nmcli con down`.
- It's interactive, so it **can't be scripted**. Use `nmcli` for automation (Ansible, cloud-init, scripts).

### Quick Summary

- `nmtui` = menus for humans · `nmcli` = commands for scripts. Both edit the same profiles.

---

## 8. Hostname & Routing

### 8.1 Hostname Management

#### Core Concept

The **hostname** is the machine's name (e.g. `prod-server-01`). It appears in your prompt, logs, monitoring dashboards and certificates.

🧠 **DevOps tip:** *hostnames matter in logs, monitoring and clusters.*

#### Practical Examples

```bash
hostname                                     # show the current hostname
hostname -f                                  # show the fully qualified domain name (FQDN)
hostnamectl                                  # show full system identity (hostname, OS, kernel)
hostnamectl set-hostname prod-server-1       # set a persistent hostname (needs sudo)
hostnamectl set-hostname prod-server-01

# Verify the hostname is in /etc/hosts (important for local resolution)
grep $(hostname) /etc/hosts
# Add it if missing:
echo '127.0.1.1 prod-server-01' | sudo tee -a /etc/hosts
```

```text
 Static hostname: prod-server-01
Operating System: Ubuntu 24.04.1 LTS
          Kernel: Linux 6.8.0-45-generic
    Architecture: x86-64
```

> **Note:** *Correction.* These notes originally used `echo '127.0.1.1 prod-server-01' >> /etc/hosts`. That only works in a **root shell**. With `sudo echo ... >> file`, the redirection still runs as you and fails. Use `| sudo tee -a` (the `-a` **appends**; without it, `tee` overwrites the whole file).

**💡 Why hostnames matter in DevOps:**

- **Log aggregation tools** (ELK, Datadog, Splunk) identify servers by hostname. Wrong or duplicate names = mixed-up logs.
- **Kubernetes, Ansible and Terraform** use hostnames in inventory and node identification.
- **SSL certificates** may be issued against FQDNs. A mismatched hostname = certificate errors.

#### Common Pitfalls

- **`sudo` is slow or says `unable to resolve host`:** the new hostname is missing from `/etc/hosts`. Add it as shown above.
- **Using the plain `hostname NAME` command:** it changes the name only until the next reboot. Use `hostnamectl set-hostname`.
- **Cloud images may reset the hostname at boot** through cloud-init. Set `preserve_hostname: true` in `/etc/cloud/cloud.cfg` if needed.

### 8.2 Routing Table

#### Core Concept

The **routing table** tells the kernel **where to send packets** for each destination. The **default route** (the default gateway) handles everything that doesn't match a more specific route.

#### Practical Examples

```bash
ip route show                    # show the routing table
ip route show default            # just the default gateway
```

```text
default via 192.168.1.1 dev eth0 proto dhcp
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

How to read it:
- **`default via 192.168.1.1`**: anything not local goes to the router at `192.168.1.1`.
- **`192.168.1.0/24 dev eth0`**: addresses in this subnet are reached **directly** on `eth0`, with no router needed.

```bash
# Add a temporary static route (lost on reboot)
ip route add 10.10.0.0/24 via 192.168.1.254

# Delete a route
ip route del 10.10.0.0/24

# Persistent routes → use nmcli
nmcli con mod citynet +ipv4.routes '10.10.0.0/24 192.168.1.254'
```

> **Note:** *Added.* `ip route get 8.8.8.8` shows **exactly which route, interface and source IP** the kernel would use for a given destination. It's the quickest way to answer "which way is my traffic going?"

#### Common Pitfalls

- **`ip route add` changes are temporary.** They vanish on reboot or network restart. Persist them with `nmcli` (or netplan).
- **No default route:** the local network works, but nothing beyond it does. `ping 8.8.8.8` fails.
- **Two default routes** (e.g. Wi-Fi + Ethernet, or two NICs) can cause traffic to leave through the wrong interface.

### Quick Summary

- `hostnamectl set-hostname NAME` + add it to `/etc/hosts`
- `ip route` / `ip route get IP`. Make routes persistent with `nmcli ... +ipv4.routes`.

---

## 9. Firewall: `firewalld` & `iptables`

### Core Concept

A **firewall** decides which network traffic is **allowed in or out** based on rules (port, protocol, source IP). A working service on an open port can still be **unreachable** if the firewall blocks it. Firewall misconfiguration is one of the top causes of *"the service works locally but not remotely."*

### How It Works

```mermaid
flowchart LR
    P[Incoming packet<br/>to port 8080] --> CF{Cloud security group /<br/>network firewall}
    CF -- blocked --> X1[Dropped]
    CF -- allowed --> HF{Host firewall<br/>firewalld / iptables / ufw}
    HF -- blocked --> X2[Dropped or rejected]
    HF -- allowed --> L{Anything listening<br/>on 8080?}
    L -- No --> X3[Connection refused]
    L -- Yes --> APP[App receives it]
```

Under the hood, all Linux host firewalls program the kernel's packet filter (**netfilter**). The tools are front-ends to it:

| Tool | Typical distro | Style |
|---|---|---|
| **firewalld** (`firewall-cmd`) | RHEL / CentOS / Rocky / Alma / Fedora | Zones and services, with runtime vs permanent rules |
| **ufw** | Ubuntu | Simple ("uncomplicated") commands |
| **iptables** / **nftables** (`nft`) | Any (low-level) | Raw rule chains |

> **Note:** *Added.* On **cloud servers** there's usually a **second firewall outside the machine**: AWS **Security Groups**, GCP firewall rules, Azure NSGs. Opening a port with `firewall-cmd` does nothing if the cloud firewall still blocks it. Check both.

### Practical Examples: firewalld (RHEL/CentOS/Rocky/Alma)

```bash
# Check firewall status
firewall-cmd --state
systemctl status firewalld

# List all open ports and services
firewall-cmd --list-all
```

```text
public (active)
  interfaces: eth0
  services: dhcpv6-client ssh
  ports: 8080/tcp
```

```bash
# Open a port (temporary: lost on reload)
firewall-cmd --add-port=8080/tcp

# Open a port permanently (survives a reboot)
firewall-cmd --add-port=8080/tcp --permanent
firewall-cmd --reload                         # apply permanent changes

# Allow a named service (uses predefined port sets)
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --reload

# Remove a port rule
firewall-cmd --remove-port=8080/tcp --permanent
firewall-cmd --reload

# List predefined services
firewall-cmd --get-services
```

(All of these that change rules need `sudo`.)

### ⚠️ firewalld Pitfall: Temporary vs Permanent

- `firewall-cmd --add-port=8080/tcp` (without `--permanent`) is **lost on a firewall reload or server reboot**. Always add **`--permanent`**, followed by **`--reload`**, for production changes.
- **Verify after reloading:** run `firewall-cmd --list-all` and confirm the port actually appears in the active ruleset.

> **Note:** *Added.* A useful alternative: make the change at runtime, test it, and **then** save it with `firewall-cmd --runtime-to-permanent`.

### Practical Examples: iptables (Debian/Ubuntu / Manual)

```bash
# List all rules with line numbers
iptables -L -n -v --line-numbers

# Allow incoming traffic on a port
iptables -A INPUT -p tcp --dport 8080 -j ACCEPT

# Block an IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# Delete a rule by line number
iptables -D INPUT 3

# Save the rules (Debian/Ubuntu)
iptables-save > /etc/iptables/rules.v4
```

> **Note:** *Added.* iptables gotchas:
> - **Rules are checked top to bottom, and the first match wins.** `-A` **appends** to the end, so if an earlier rule already DROPs everything, your ACCEPT is never reached. Use **`-I INPUT 1 ...`** to **insert** at the top.
> - **iptables rules are lost on reboot** unless saved. On Debian/Ubuntu, install `iptables-persistent`. Also, `iptables-save > /etc/iptables/rules.v4` needs a root shell (or `sudo sh -c 'iptables-save > /etc/iptables/rules.v4'`).
> - **Don't lock yourself out:** before adding a default DROP rule, make sure SSH (port 22) is explicitly allowed.
> - On **Ubuntu**, the friendly front-end is **ufw**:
>
>   ```bash
>   sudo ufw status verbose
>   sudo ufw allow 22/tcp        # allow SSH FIRST
>   sudo ufw allow 8080/tcp
>   sudo ufw enable
>   ```

### Common Pitfalls

- **Opening the port on the host but not in the cloud security group** (or the other way around).
- **Running two firewall tools at once** (e.g. firewalld + manual iptables rules, or ufw + firewalld). They overwrite each other's rules. Pick one.
- **SELinux still blocks the app** even when the firewall allows it (RHEL). See step 10 below.

### Quick Summary

- firewalld: `--add-port=PORT/tcp --permanent` → `--reload` → `--list-all`
- iptables: `-I` to insert at the top, `-A` to append, `-L -n -v` to list, and **save** your rules.
- Ubuntu: `ufw allow PORT/tcp`. Cloud: check the **security group** too.

---

## 10. Production Debug Scenario: App Not Accessible

### Core Concept

**❌ Problem:** the app isn't accessible from the browser.

**✅ DevOps checklist (quick version):**

```bash
ip a
ss -tulnp | grep 8080
systemctl status app
firewall-cmd --list-all
ping server-ip
```

The systematic approach when a service is unreachable from outside the server. **Follow this order every time.**

### How It Works

```mermaid
flowchart TD
    A[App not accessible] --> B{1 Has an IP?}
    B -- No --> B1[Fix networking first]
    B -- Yes --> C{2 Service running?}
    C -- No --> C1[Start it, read its logs]
    C -- Yes --> D{3 Listening on the port?<br/>On 0.0.0.0?}
    D -- No --> D1[Fix the app's bind address/port]
    D -- Yes --> E{4 Firewall allows the port?}
    E -- No --> E1[Open it permanently]
    E -- Yes --> F{5 curl localhost works?}
    F -- No --> F1[App problem: check the app logs]
    F -- Yes --> G[6-8 Check the network path:<br/>ping, nc/telnet, DNS]
    G --> H[9-10 App logs and SELinux]
```

| # | Goal | Command | What You're Checking |
|---|---|---|---|
| 1 | **Has an IP?** | `ip a` | No IP = you can't proceed. Fix networking first |
| 2 | **Service running?** | `systemctl status app` | A stopped service = nothing to debug. Start it |
| 3 | **Port open?** | `ss -tulnp \| grep 8080` | Not listening = an app config issue (bind address, port) |
| 4 | **Firewall blocking?** | `firewall-cmd --list-all` | Port missing from the rules = blocked. Add it permanently |
| 5 | **Can the server reach itself?** | `curl localhost:8080` | Works locally = the issue is the network or firewall, not the app |
| 6 | **Can you reach the server IP?** | `ping <server-ip>` from the client | Fails = routing/firewall between client and server |
| 7 | **Port reachable remotely?** | `telnet <server-ip> 8080` | **Connection refused** vs **timeout** (see the note below) |
| 8 | **DNS resolving?** | `dig app.example.com` | Wrong IP in DNS = traffic going to the wrong server |
| 9 | **Check the app logs** | `tail -f /var/log/app/error.log` | The app may be running but rejecting connections (auth, config) |
| 10 | **Check SELinux** | `getenforce && ausearch -m avc` | SELinux may block traffic even if the firewall allows it (RHEL systems) |

> **Note:** *Correction / Added.* How to read step 7 precisely:
> - **`Connection refused`** = the packet **reached** the server, but **nothing is listening** on that port (or a firewall actively REJECTs it). Recheck step 3 first.
> - **Timeout (hangs)** = packets are being **silently dropped**, usually by a firewall (host or cloud security group) that DROPs them.
>
> `telnet` is often not installed anymore. These do the same job:
>
> ```bash
> nc -zv <server-ip> 8080                 # "succeeded" / "refused" / timeout
> curl -v telnet://<server-ip>:8080       # works wherever curl exists
> curl -I http://<server-ip>:8080         # full HTTP test: prints status headers
> ```
>
> For step 10, `ausearch` needs `sudo`. If SELinux is blocking a non-standard port, allow it with `sudo semanage port -a -t http_port_t -p tcp 8080`. Don't just disable SELinux.

### Common Pitfalls

- **Skipping steps:** jumping straight to "it's the firewall" when the app is actually bound to `127.0.0.1`. Step 3 catches that in seconds.
- **Testing only from the server itself:** `curl localhost` working proves the app is fine, **not** that it's reachable from outside. Always test from the client side too.
- **Forgetting the cloud layer:** security groups, load balancer target health and NACLs sit outside the server.

### Quick Summary

**IP → service → listening (on `0.0.0.0`) → firewall → `curl localhost` → ping → port test → DNS → app logs → SELinux.**

---

## 11. Complete Linux DevOps Mental Map

### Final Mental Map 🧠

| Area | Commands |
|---|---|
| Filesystem | `/etc`, `/var`, `/usr` |
| Permissions | `chmod`, `chown`, ACL |
| Users | `useradd`, `groupadd`, `sudo` |
| Logs | `tail -f`, `grep` |
| Search | `find` |
| Backup | `tar` |
| Automation | `cron` |
| Networking | `ip`, `ss`, `nmcli` |

### The Full Picture: Every Domain in This Series

| Area | Key Commands | What It Solves | Notes |
|---|---|---|---|
| **CLI & Shell** | `ls`, `cd`, `pwd`, `man`, `ps` | System navigation, process inspection, documentation | [00-introduction.md](00-introduction.md) |
| **Filesystem (FHS)** | `/etc`, `/var`, `/usr`, `/tmp` | Knowing where configs, logs and apps live | [01-file-system.md](01-file-system.md) |
| **File Permissions** | `chmod`, `chown`, `getfacl`, `setfacl` | Controlling who reads, writes and executes | [02-file-permissions.md](02-file-permissions.md) |
| **User & Group Mgmt** | `useradd`, `groupadd`, `gpasswd`, `sudo` | Isolated service accounts, group-based access | [03-user-group-management.md](03-user-group-management.md) |
| **Debugging** | `grep`, `find`, `tail -f`, `journalctl` | Locating errors, tracing issues, parsing logs | [04-grep-find-logs.md](04-grep-find-logs.md) |
| **Archiving** | `tar -czf` / `tar -xzf` | Bundling files for backup, deployment and transfer | [05-tar-compression-backups.md](05-tar-compression-backups.md) |
| **Automation** | `crontab -e`, `at` | Scheduling recurring and one-time jobs | [05-tar-compression-backups.md](05-tar-compression-backups.md) |
| **Networking** | `ip a`, `ss`, `ping`, `dig`, `nmcli` | IP config, port status, DNS, connectivity | this file |
| **Firewall** | `firewall-cmd`, `iptables` | Controlling inbound/outbound traffic rules | this file |
| **Services** | `systemctl start/stop/status` | Managing daemons, checking health, viewing logs | |

### Networking Cheat Sheet

| Task | Command |
|---|---|
| Show IPs | `ip a` · `ip -br a` · `hostname -I` |
| Bring an interface up | `sudo ip link set eth0 up` |
| Reachability | `ping -c 4 HOST` |
| Path | `traceroute -n HOST` · `mtr --report HOST` |
| DNS | `dig HOST` · `dig +short HOST` · `dig HOST @8.8.8.8` · `getent hosts HOST` |
| DNS config | `cat /etc/resolv.conf` · `resolvectl status` |
| Listening ports | `sudo ss -tulnp` |
| Who owns a port | `sudo lsof -i :PORT` |
| Test a remote port | `nc -zv HOST PORT` · `curl -v telnet://HOST:PORT` |
| HTTP check | `curl -I http://HOST:PORT` |
| Connections | `nmcli con show [--active]` · `nmcli device status` |
| Static IP | `nmcli con mod NAME ipv4.method manual ipv4.addresses IP/CIDR ipv4.gateway GW ipv4.dns DNS` → `nmcli con up NAME` |
| Text UI | `sudo nmtui` |
| Hostname | `hostnamectl set-hostname NAME` |
| Routes | `ip route` · `ip route get IP` |
| Firewall (RHEL) | `firewall-cmd --list-all` · `--add-port=P/tcp --permanent` + `--reload` |
| Firewall (Ubuntu) | `sudo ufw status` · `sudo ufw allow P/tcp` |

> 🎯 **Series complete:** Linux CLI · FHS · Permissions · Users & Groups · grep/find/Logs · tar/cron · Networking.
>
> You now have the full DevOps Linux mental model. **Practice it. The commands will become instinct.**
