# Performance & Troubleshooting

> **Answering "the server is slow" with evidence, not guesses.**
>
> Previous: [Environment & Shell Config](14-environment-shell-config.md) · Next: [Security Hardening](16-security-hardening.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [A Method, Not Guessing: USE](#1-a-method-not-guessing-use)
2. [The 60-Second Checklist](#2-the-60-second-checklist)
3. [Load Average: `uptime`](#3-load-average-uptime)
4. [CPU](#4-cpu)
5. [Memory: `free`, the Page Cache & the OOM Killer](#5-memory-free-the-page-cache--the-oom-killer)
6. [Disk I/O: `iostat`, `iotop`](#6-disk-io-iostat-iotop)
7. [Network Performance](#7-network-performance)
8. [Going Deeper: `strace`, `lsof`, `sar`](#8-going-deeper-strace-lsof-sar)
9. [Limits: `ulimit` & Open Files](#9-limits-ulimit--open-files)
10. [Troubleshooting Scenarios](#10-troubleshooting-scenarios)
11. [Cheat Sheet](#11-cheat-sheet)

---

## 1. A Method, Not Guessing: USE

### Core Concept

When a server is slow, beginners restart things at random. Engineers **check each resource systematically**. The **USE method** (popularized by Brendan Gregg) checks, for every resource (CPU, memory, disk, network):

| Letter | Question | Example signal |
|---|---|---|
| **U**tilization | How busy is it? | CPU at 95% |
| **S**aturation | Is work **queuing** because it's too busy? | Load average > CPU cores, swap in use, disk queue |
| **E**rrors | Is it failing? | Disk I/O errors in `dmesg`, dropped packets |

### How It Works

```mermaid
flowchart LR
    S["'Server is slow'"] --> C["CPU<br/>top, mpstat"]
    S --> M["Memory<br/>free, vmstat si/so, OOM"]
    S --> D["Disk<br/>iostat, df"]
    S --> N["Network<br/>ss, ip -s"]
    C & M & D & N --> E["Errors<br/>dmesg, journalctl"]
    E --> R["Root cause → fix → verify"]
```

Analogy: a **doctor's checkup**. Pulse, blood pressure and temperature first, then specific tests. You don't operate on a guess.

> Install the extra tools once: `sudo apt install sysstat iotop htop` (Debian/Ubuntu) or `sudo dnf install sysstat iotop htop` (RHEL family). `sysstat` provides `iostat`, `mpstat`, `pidstat` and `sar`.

---

## 2. The 60-Second Checklist

The first ten commands to run on a slow server, adapted from Netflix's well-known "Linux performance analysis in 60 seconds":

```bash
uptime                     # 1. load averages: rising or falling?
dmesg -T | tail            # 2. kernel errors: OOM kills, disk errors, dropped packets
vmstat 1 5                 # 3. run queue (r), swap (si/so), I/O wait (wa), CPU split
mpstat -P ALL 1 3          # 4. per-core CPU: one core pinned at 100%?
pidstat 1 3                # 5. which processes use the CPU
iostat -xz 1 3             # 6. disk utilization & latency
free -h                    # 7. memory: look at "available"
sar -n DEV 1 3             # 8. network throughput per interface
sar -n TCP,ETCP 1 3        # 9. TCP connections & retransmits
top                        # 10. the overview, to confirm
```

Plus the classics from earlier topics: **`df -h`** ([disk full](13-disks-storage.md#9-disk-full-troubleshooting)) and **`journalctl -p err -b`** ([logs](04-grep-find-logs.md)).

---

## 3. Load Average: `uptime`

### Core Concept

**Load average** = the average number of processes that are **running or waiting** (for the CPU, **or** for disk I/O in the `D` state), over the last **1, 5 and 15 minutes**.

### How It Works

```bash
uptime
nproc                       # number of CPU cores
```

```text
 10:42:01 up 12 days,  3:10,  2 users,  load average: 7.85, 4.10, 1.95
4
```

**Read it relative to the number of cores:**

| Load vs cores (4 cores) | Meaning |
|---|---|
| Load ≈ 1 | 25% busy: fine |
| Load ≈ 4 | Fully used, no queue |
| **Load 7.85 > 4** | **Saturated**: processes are queuing |

Read the three numbers **left to right as a trend**: `7.85, 4.10, 1.95` means load is **rising fast** (a problem started recently). `1.2, 4.0, 8.0` means it's **recovering**.

### Common Pitfalls

- **High load + idle CPU** = processes stuck waiting on **disk or NFS** (`D` state). Check `wa` in `top`/`vmstat` and `iostat`, not the CPU.
- **Comparing load between machines** without dividing by their core counts.

---

## 4. CPU

### Practical Examples

```bash
top                         # press 1 for per-core view, P to sort by CPU
vmstat 1 5
```

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 6  0      0 812344  91200 3210044   0    0     2    40 2100 4300 88 10  2  0  0
```

| Column | Meaning | Worry when... |
|---|---|---|
| `r` | Processes **waiting for CPU** | Consistently > number of cores |
| `b` | Processes **blocked** on I/O | Consistently > 0 |
| `us` | User-space CPU (your apps) | High = app work (expected under load, or a hot loop) |
| `sy` | Kernel CPU | High = lots of syscalls, context switching, networking |
| `wa` | Waiting on I/O | High = **slow disk** (see [Section 6](#6-disk-io-iostat-iotop)) |
| `st` | **Stolen** by the hypervisor | > 5–10% on a cloud VM = a noisy neighbor or CPU credits exhausted |

```bash
mpstat -P ALL 1             # per core: is ONE core at 100%? (a single-threaded bottleneck)
pidstat -u 1                # CPU per process over time
ps aux --sort=-%cpu | head  # snapshot of the top consumers
```

### Common Pitfalls

- **Burstable cloud instances** (AWS `t3`/`t4g`, etc.) **throttle** once CPU credits run out. Steal time jumps, and everything gets slow at the same time.
- **One core pegged while overall CPU is 25%:** a single-threaded process (Node.js, Redis, a Python loop) is maxed out. More cores won't help it.

---

## 5. Memory: `free`, the Page Cache & the OOM Killer

### Core Concept

Linux **deliberately fills unused RAM with disk cache** (`buff/cache`) to speed up file access. This memory is **given back instantly** when apps need it. **"Free" memory being low is normal. "Available" being low is the problem.**

### How It Works

```bash
free -h
```

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       5.1Gi       180Mi        64Mi       2.4Gi       2.3Gi
Swap:          2.0Gi       1.1Gi       0.9Gi
```

| Column | Meaning |
|---|---|
| `used` | Memory used by processes |
| `free` | Completely unused (**usually small; that's fine**) |
| `buff/cache` | Disk cache, reclaimable |
| **`available`** | **What new programs can actually get** ← watch this |
| Swap `used` | Data pushed out of RAM to disk |

**Swap in use isn't automatically bad**, since old idle pages may have been swapped out long ago. **Active swapping** is bad: check `si`/`so` (swap in/out per second) in `vmstat 1`. Non-zero values every second mean RAM is too small.

**The OOM killer:** when memory truly runs out, the kernel's **Out-Of-Memory killer** picks a process (usually the biggest) and **kills it** to save the system.

```bash
dmesg -T | grep -i -E 'killed process|out of memory'
journalctl -k | grep -i oom
```

```text
[Tue Dec 15 03:12:44 2026] Out of memory: Killed process 2210 (java) total-vm:9123456kB, anon-rss:6801234kB
```

If a service "randomly dies," **always check for OOM kills**.

```bash
ps aux --sort=-%mem | head -5          # top memory users (RSS column)
sudo smem -tk                          # more accurate per-process memory (install smem)
```

### Common Pitfalls

- **"Fixing" memory with `echo 3 > /proc/sys/vm/drop_caches`** just throws away useful cache and makes things slower afterwards.
- **Memory leaks:** RSS climbing steadily for days. Restarting buys time. Fix the app, or limit it (`MemoryMax=` in systemd, or container memory limits).
- **Java/Node heap settings** larger than the container or VM memory lead to OOM kills.

---

## 6. Disk I/O: `iostat`, `iotop`

### Practical Examples

```bash
iostat -xz 1 3
```

```text
Device   r/s    w/s   rkB/s   wkB/s  r_await w_await aqu-sz  %util
nvme0n1  12.0  850.0  480.0 54200.0    0.40   28.50   24.1   99.6
```

| Column | Meaning | Worry when... |
|---|---|---|
| `r/s`, `w/s` | Reads/writes per second (IOPS) | Near the disk's or cloud volume's IOPS limit |
| `r_await`, `w_await` | **Average latency** (ms) per I/O | SSD > ~10 ms, or sharply higher than normal |
| `aqu-sz` | Average queue length | Consistently > 1–2 = **saturated** |
| `%util` | Time the device was busy | Near 100% (for single-queue disks) |

```bash
sudo iotop -o              # live: which PROCESSES are doing I/O (-o = only active ones)
pidstat -d 1               # per-process disk read/write rates
```

### Common Pitfalls

- **Cloud volume limits:** cloud disks (e.g. AWS gp3, or gp2 burst credits) have fixed **IOPS/throughput caps**. Hit them, and latency spikes even though the hardware is fine.
- **Logging too much** (debug level in production) or **swapping** shows up as heavy writes.
- **A full disk** causes failures, not slowness. Always check `df -h` too.

---

## 7. Network Performance

```bash
ss -s                              # summary: how many connections, in which states
ss -tan state time-wait | wc -l    # many TIME-WAIT = lots of short connections
ss -tnp | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head   # top remote IPs
ip -s link show eth0               # RX/TX bytes, errors, drops
sar -n DEV 1 3                     # throughput per interface
sar -n ETCP 1 3                    # TCP retransmits (packet loss)
ping -c 20 db01                    # latency + loss to a dependency
mtr --report db01                  # where the loss/latency happens
```

```text
Total: 1890
TCP:   1702 (estab 1420, closed 210, orphaned 0, timewait 205)
```

### Common Pitfalls

- **Slowness that's actually DNS:** each request waiting on a slow resolver. Time it with `dig` ([DNS](06-networking-basics.md#4-dns-diagnostics)).
- **Connection limits:** hitting the database's max connections or the app's pool size looks like "slow." Check the app and DB logs.
- **Errors/drops climbing** in `ip -s link` point to network hardware/driver problems or an overloaded NIC.

---

## 8. Going Deeper: `strace`, `lsof`, `sar`

### `strace`: What Is This Process Doing Right Now?

**`strace`** shows every **system call** a process makes: files opened, network reads, sleeps. It's perfect for "it's hung and logs nothing."

```bash
sudo strace -p 2210 -f -tt -e trace=network,file   # attach to a running process
sudo strace -c -p 2210                             # summary: which syscalls take the time (Ctrl + C)
strace -f -e trace=openat ./app 2>&1 | grep -i 'no such file'   # find a missing config file
```

```text
10:51:02.114 connect(12, {sa_family=AF_INET, sin_port=htons(5432), sin_addr=inet_addr("10.0.2.20")}, 16) = -1 ETIMEDOUT
```

That line says the process is **stuck connecting to PostgreSQL at 10.0.2.20**. The problem is the database or network, not the app.

⚠️ `strace` slows the traced process down considerably. Use it briefly in production.

### `lsof`: Open Files & Connections

```bash
sudo lsof -p 2210 | wc -l        # how many files/sockets the process has open
sudo lsof -i -a -p 2210          # its network connections
```

### `sar`: Historical Data ("What Happened at 3 AM?")

With `sysstat` enabled (`sudo systemctl enable --now sysstat`; on Debian, also set `ENABLED="true"` in `/etc/default/sysstat`), metrics are recorded every 10 minutes:

```bash
sar -u                           # CPU today
sar -r                           # memory today
sar -d -s 02:00:00 -e 04:00:00   # disk, between 2 and 4 AM
sar -u -f /var/log/sysstat/sa14  # a previous day (on RHEL: /var/log/sa/sa14)
```

---

## 9. Limits: `ulimit` & Open Files

### Core Concept

Linux limits what each process may use: **open files** (every socket counts as one), number of processes, and so on. Busy servers (nginx, databases, Java apps) often hit the default open-files limit of **1024**.

**Symptom:** `Too many open files` in the logs.

### Practical Examples

```bash
ulimit -n                        # your shell's open-file limit
ulimit -a                        # all limits
cat /proc/2210/limits | grep 'open files'   # a running PROCESS's actual limits
ls /proc/2210/fd | wc -l         # how many it currently has open
```

**Raise it for a systemd service** (the right place for daemons):

```bash
sudo systemctl edit nginx
# [Service]
# LimitNOFILE=65535
sudo systemctl restart nginx
```

For login sessions, set limits in `/etc/security/limits.conf` or `/etc/security/limits.d/`. Those **don't** apply to systemd services.

---

## 10. Troubleshooting Scenarios

| Symptom | Check | Likely cause → fix |
|---|---|---|
| High load, CPU mostly idle, high `wa` | `iostat -xz`, `iotop` | **Disk bottleneck**: slow/throttled volume, heavy logging, swapping |
| High load, `us` near 100% | `top`, `pidstat` | **CPU-bound app**: scale out, optimize, or add CPUs |
| `st` high (cloud) | `top`, `vmstat` | **Steal / CPU credits**: bigger or non-burstable instance |
| Service dies randomly | `dmesg -T \| grep -i kill`, `journalctl -k` | **OOM killer**: fix the leak, add RAM, set limits |
| `si`/`so` non-zero constantly | `vmstat 1`, `free -h` | **Not enough RAM**: actively swapping |
| `No space left on device` | `df -h`, `df -i`, `lsof +L1` | [Disk full / inodes / deleted-open files](13-disks-storage.md#9-disk-full-troubleshooting) |
| `Too many open files` | `/proc/PID/limits` | **ulimit**: `LimitNOFILE=` in the unit |
| App slow, server idle | `strace -p`, app logs, `ping`/`mtr`, `dig` | **Waiting on a dependency**: DB, API, DNS, network |
| Everything slow at the same time every night | `sar` history, `crontab -l`, `systemctl list-timers` | **Scheduled job**: backup, logrotate, updates |

**Golden rules:**

1. **Measure first, then change one thing, then measure again.**
2. **Write down the timeline**: when it started, and what changed (deploys, config, traffic).
3. **Check the logs** before and after the change ([grep, find & Logs](04-grep-find-logs.md)).

---

## 11. Cheat Sheet

| Resource | Utilization | Saturation | Errors |
|---|---|---|---|
| **CPU** | `top` (us/sy), `mpstat -P ALL 1` | `uptime` (load vs `nproc`), `vmstat` `r` | `dmesg` |
| **Memory** | `free -h` (available) | `vmstat` `si`/`so`, swap used | `dmesg \| grep -i oom` |
| **Disk** | `iostat -xz 1` `%util` | `aqu-sz`, `await`, `vmstat` `wa`/`b` | `dmesg \| grep -i error`, `smartctl -a` |
| **Network** | `sar -n DEV 1`, `ip -s link` | `ss -s`, retransmits (`sar -n ETCP`) | `ip -s link` errors/drops |
| **Space** | `df -h` | `df -i` | `lsof +L1` |

| Task | Command |
|---|---|
| Quick overview | `uptime` · `top` / `htop` |
| Per-process CPU/IO | `pidstat -u 1` · `pidstat -d 1` · `sudo iotop -o` |
| Top memory users | `ps aux --sort=-%mem \| head` |
| Kernel messages | `dmesg -T \| tail` · `journalctl -k -p warning` |
| What's a process doing? | `sudo strace -p PID -f` · `sudo lsof -p PID` |
| History | `sar -u` · `sar -r` · `sar -d` |
| Limits | `cat /proc/PID/limits` · `LimitNOFILE=` |
