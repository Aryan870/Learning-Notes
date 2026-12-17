# Processes & Signals

> **What's running, who started it, and how to control it.**
>
> Previous: [Networking Basics](06-networking-basics.md) · Next: [systemd & Services](08-systemd-services.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [What Is a Process?](#1-what-is-a-process)
2. [Viewing Processes: `ps`, `pstree`, `pgrep`](#2-viewing-processes-ps-pstree-pgrep)
3. [Live Monitoring: `top` & `htop`](#3-live-monitoring-top--htop)
4. [Signals: Talking to Processes](#4-signals-talking-to-processes)
5. [Killing Processes: `kill`, `pkill`, `killall`](#5-killing-processes-kill-pkill-killall)
6. [Foreground, Background & Jobs](#6-foreground-background--jobs)
7. [Keeping Processes Alive: `nohup`, `disown`, `tmux`](#7-keeping-processes-alive-nohup-disown-tmux)
8. [Priority: `nice` & `renice`](#8-priority-nice--renice)
9. [Zombies, Orphans & `/proc`](#9-zombies-orphans--proc)
10. [Cheat Sheet](#10-cheat-sheet)

---

## 1. What Is a Process?

### Core Concept

A **program** is a file on disk (e.g. `/usr/bin/nginx`). A **process** is a **running instance** of that program, with its own memory, open files and a unique number: the **PID** (Process ID).

Analogy: a program is a **recipe**. A process is someone **actually cooking it** right now. Ten cooks can follow the same recipe at once, so one program can run as ten processes.

### How It Works

- Every process has a **parent**, the process that started it. Its parent's ID is the **PPID**.
- **PID 1** is the first process the kernel starts (on modern systems that's **systemd**). Everything else descends from it.
- Each process runs **as a user** (see [User & Group Management](03-user-group-management.md)), and that user decides what it may access.

```mermaid
graph TD
    S["systemd (PID 1)"] --> SSHD["sshd (PID 810)"]
    S --> NG["nginx master (PID 1020)"]
    NG --> W1["nginx worker (PID 1021)"]
    NG --> W2["nginx worker (PID 1022)"]
    SSHD --> SS["sshd: aryan session"]
    SS --> B["bash (PID 2841)"]
    B --> P["ps (PID 3107)"]
```

When you type a command, your shell **forks** (makes a copy of itself) and the copy **execs** (turns into) the new program. That's why `bash` is the parent of every command you run.

**Process states** (the `STAT` column in `ps`):

| State | Meaning |
|---|---|
| `R` | **Running** or ready to run |
| `S` | **Sleeping**: waiting for something (input, network, a timer). Most processes are here |
| `D` | **Uninterruptible sleep**: waiting on disk/IO. Can't be killed until the IO finishes |
| `T` | **Stopped** (e.g. after **Ctrl + Z**) |
| `Z` | **Zombie**: finished, but the parent hasn't collected its exit status yet |

Extra letters: `s` = session leader, `+` = in the foreground, `l` = multi-threaded, `<` = high priority, `N` = low priority.

### Quick Summary

- Program = file. Process = running copy, with a **PID**.
- Every process has a parent (**PPID**). **PID 1** = systemd.
- Common states: `R` running, `S` sleeping, `D` stuck on IO, `T` stopped, `Z` zombie.

---

## 2. Viewing Processes: `ps`, `pstree`, `pgrep`

### Core Concept

**`ps`** takes a **snapshot** of processes at one moment. Its two famous styles, `ps aux` (BSD style) and `ps -ef` (Unix style), show the same processes with different columns.

### Practical Examples

```bash
ps                      # processes in this terminal only
ps aux                  # ALL processes, user-oriented format
ps -ef                  # ALL processes, with PPID (good for seeing parents)
ps -u nginx             # processes of one user
ps -p 1234 -o pid,ppid,user,%cpu,%mem,etime,cmd   # pick your own columns
```

```text
USER       PID %CPU %MEM    VSZ   RSS TTY   STAT START   TIME COMMAND
root         1  0.0  0.1 167732 11924 ?     Ss   09:00   0:02 /sbin/init
root      1020  0.0  0.1  55180  1580 ?     Ss   09:00   0:00 nginx: master process
www-data  1021  0.1  0.3  55840  5120 ?     S    09:00   0:04 nginx: worker process
```

| Column | Meaning |
|---|---|
| `PID` | Process ID |
| `%CPU` / `%MEM` | Share of CPU / RAM |
| `VSZ` | **Virtual** memory size in KB (includes memory that's reserved but unused) |
| `RSS` | **Resident** memory in KB: real RAM in use. **This is the one to watch** |
| `TTY` | Attached terminal (`?` = none, i.e. a background service) |
| `STAT` | State (see [Section 1](#1-what-is-a-process)) |
| `START` / `TIME` | When it started / total CPU time used |

**Sorting: find the heaviest processes:**

```bash
ps aux --sort=-%mem | head -5     # top 5 by memory
ps aux --sort=-%cpu | head -5     # top 5 by CPU
```

**Process tree & finding PIDs:**

```bash
pstree -p                         # tree view with PIDs
pgrep nginx                       # PIDs of processes named nginx → 1020 1021 1022
pgrep -a nginx                    # PIDs + full command line
pgrep -u aryan                    # all of aryan's processes
pidof nginx                       # PIDs of an exact program name
```

### Common Pitfalls

- **`ps aux | grep x` matches itself.** Use `pgrep -a x` instead (see [grep with Pipes](04-grep-find-logs.md#3-grep-with-pipes-production-power-combos)).
- **Judging memory by `VSZ`.** It's often huge and meaningless. Use **`RSS`**.
- **Mixing up the styles:** `ps -aux` (with a dash) works, but prints a warning on some systems. Use `ps aux`.

### Quick Summary

- `ps aux` / `ps -ef` = snapshot · `--sort=-%mem` = heaviest first
- `pgrep -a NAME` = find PIDs · `pstree -p` = family tree

---

## 3. Live Monitoring: `top` & `htop`

### Core Concept

**`top`** is a **live, auto-refreshing** view of processes and system load. **`htop`** is a friendlier version with colors, scrolling and mouse support (install it with `sudo apt install htop` / `sudo dnf install htop`).

### How It Works

```text
top - 11:02:14 up 3 days,  2:01,  1 user,  load average: 0.52, 0.61, 0.58
Tasks: 182 total,   1 running, 181 sleeping,   0 stopped,   0 zombie
%Cpu(s):  4.1 us,  1.2 sy,  0.0 ni, 94.3 id,  0.3 wa,  0.0 hi,  0.1 si,  0.0 st
MiB Mem :   7853.2 total,   2063.1 free,   2410.5 used,   3379.6 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   5120.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1021 www-data  20   0   55840   5120   3300 S   2.3   0.1   0:04.12 nginx
```

| Area | What to read |
|---|---|
| `load average` | Average number of runnable/waiting processes over the last **1, 5 and 15 minutes** (see [Performance](15-performance-troubleshooting.md)) |
| `us` / `sy` | CPU time spent in user programs / in the kernel |
| `wa` | CPU time spent **waiting on disk IO**. High = slow storage |
| `st` | **Steal**: CPU taken by the hypervisor (cloud VMs). High = a noisy neighbor |
| `avail Mem` | Memory really available to new programs |
| `RES` | Real RAM used by the process |

**Keys inside `top`:**

| Key | Action |
|---|---|
| `P` / `M` | Sort by CPU / memory |
| `k` | Kill a process (asks for the PID) |
| `1` | Show each CPU core separately |
| `c` | Show full command lines |
| `u` | Filter by user |
| `q` | Quit |

```bash
top -u nginx               # only nginx's processes
top -b -n 1 | head -15     # batch mode: one snapshot, good for scripts and logs
```

### Common Pitfalls

- **Panicking at low "free" memory.** Linux uses spare RAM as disk cache (`buff/cache`). Look at **`avail Mem`** instead.
- **`%CPU` over 100%** is normal on multi-core machines: 200% = two full cores.

### Quick Summary

- `top` (always present) / `htop` (nicer). Sort with `P`/`M`, quit with `q`.
- Watch: load average, `wa`, `st`, `avail Mem`, `RES`.

---

## 4. Signals: Talking to Processes

### Core Concept

A **signal** is a small message the kernel delivers to a process: "please stop," "reload your config," "you're being killed." `kill` doesn't just kill. It **sends signals**.

### How It Works

A process can **catch** most signals and react (for example, clean up and exit, or reload config). Two signals **can't be caught or ignored**: **`SIGKILL` (9)** and **`SIGSTOP` (19)**. The kernel enforces those directly.

| # | Name | Sent by | Default effect | Typical use |
|---|---|---|---|---|
| 1 | **SIGHUP** | Terminal closing / `kill -HUP` | Terminate | Many daemons treat it as **"reload config"** |
| 2 | **SIGINT** | **Ctrl + C** | Terminate | Interrupt a foreground command |
| 9 | **SIGKILL** | `kill -9` | **Kill immediately** | Last resort: no cleanup possible |
| 15 | **SIGTERM** | `kill` (the default) | Terminate | **Polite stop**: lets the process clean up |
| 18 | **SIGCONT** | `fg`, `bg`, `kill -CONT` | Continue | Resume a stopped process |
| 19 | **SIGSTOP** | `kill -STOP` | Pause | Freeze a process (can't be ignored) |
| 20 | **SIGTSTP** | **Ctrl + Z** | Pause | Suspend a foreground job (can be caught) |

```mermaid
flowchart LR
    A["Need to stop a process"] --> B["kill PID<br/>SIGTERM 15"]
    B --> C{"Gone after<br/>a few seconds?"}
    C -- Yes --> D[Done, cleanly]
    C -- No --> E["kill -9 PID<br/>SIGKILL"]
    E --> F["Gone, no cleanup"]
```

```bash
kill -l                  # list all signal names and numbers
```

### Common Pitfalls

- **Reaching for `kill -9` first.** SIGKILL gives the process no chance to flush data, remove lock/PID files or close connections, which can leave corrupted files or stale locks. **Always try SIGTERM first.**
- **Assuming HUP always reloads.** That's a convention, not a rule. Check the program's docs. For systemd services, use `systemctl reload` (see [systemd](08-systemd-services.md)).

### Quick Summary

- `15 TERM` = ask nicely (default) · `9 KILL` = force · `1 HUP` = often reload · `2 INT` = Ctrl + C · `20 TSTP` = Ctrl + Z

---

## 5. Killing Processes: `kill`, `pkill`, `killall`

### Practical Examples

```bash
kill 1234                # send SIGTERM (15) to PID 1234
kill -15 1234            # same, explicit
kill -TERM 1234          # same, by name
kill -9 1234             # SIGKILL: force (last resort)
kill -HUP 1020           # ask nginx's master process to reload its config

pkill nginx              # SIGTERM to every process whose NAME matches "nginx"
pkill -x nginx           # exact name match only
pkill -u aryan           # every process owned by aryan
pkill -f 'python app.py' # match against the FULL command line
killall nginx            # by exact name (Linux version)
```

Check that it's gone:

```bash
kill 1234; sleep 2; ps -p 1234 || echo "stopped"
```

### Common Pitfalls

- **`pkill` patterns are partial matches.** `pkill java` kills *every* process with "java" in its name. Preview with **`pgrep -a PATTERN`** first, the same way you preview `find -delete`.
- **Killing a process that a service manager restarts.** If systemd runs the service with `Restart=always`, it just comes back. Use `systemctl stop SERVICE` instead.
- **Permission:** you can only signal **your own** processes. Root can signal anyone.
- **`killall` on other Unix systems** (e.g. Solaris) kills **every process on the machine**. On Linux it's name-based, but `pkill -x` is the safer habit.
- **A `D`-state process ignores even `kill -9`** until its IO completes (often a hung NFS mount or a failing disk).

### Quick Summary

- `kill PID` → wait → `kill -9 PID` only if needed.
- `pgrep -a` to preview → `pkill -x NAME` to act.
- Services: use `systemctl stop`, not `kill`.

---

## 6. Foreground, Background & Jobs

### Core Concept

A **foreground** job owns your terminal: you wait until it finishes. A **background** job runs while you keep typing. The shell tracks both as **jobs**, numbered `%1`, `%2`, and so on.

### How It Works

```mermaid
stateDiagram-v2
    [*] --> Foreground: run cmd
    [*] --> Background: run cmd &
    Foreground --> Stopped: Ctrl + Z
    Stopped --> Background: bg
    Stopped --> Foreground: fg
    Background --> Foreground: fg %1
    Foreground --> [*]: finishes / Ctrl + C
```

### Practical Examples

```bash
sleep 300 &              # start in the background
```

```text
[1] 4512                 ← job number 1, PID 4512
```

```bash
jobs                     # list this shell's jobs
```

```text
[1]+  Running                 sleep 300 &
```

```bash
fg %1                    # bring job 1 to the foreground
# press Ctrl + Z → [1]+  Stopped   sleep 300
bg %1                    # resume it in the background
kill %1                  # job numbers work with kill too
```

### Common Pitfalls

- **Background jobs still print to your screen**, mixing their output into what you're typing. Redirect it: `cmd > out.log 2>&1 &`.
- **Jobs belong to the shell.** Close the terminal or SSH session, and they usually receive **SIGHUP** and die. See the next section.
- **`jobs` only shows this shell's jobs.** Use `ps` to see everything.

### Quick Summary

- `cmd &` background · `Ctrl + Z` pause · `bg` resume in background · `fg` bring back · `jobs` list

---

## 7. Keeping Processes Alive: `nohup`, `disown`, `tmux`

### Core Concept

When your terminal or SSH session closes, its processes get **SIGHUP** and usually exit. To keep a long job running after you log out:

| Tool | How | Best for |
|---|---|---|
| **`nohup`** | Start the process ignoring SIGHUP | A one-off long command |
| **`disown`** | Detach an **already running** job from the shell | "Oops, I forgot to use nohup" |
| **`tmux` / `screen`** | Run inside a session that survives disconnects | Interactive work you want to **reattach to** |
| **systemd service** | Let systemd manage it | Anything permanent (see [systemd](08-systemd-services.md)) |

### Practical Examples

```bash
nohup ./long-migration.sh > migration.log 2>&1 &
# without the redirect, output goes to ./nohup.out

./long-task.sh           # started normally...
# Ctrl + Z
bg
disown -h %1             # keep running after logout

tmux new -s work         # covered in 00-introduction.md
```

### Common Pitfalls

- **Using `nohup` for a production service.** It won't restart on a crash or a reboot. Write a systemd unit.
- **`nohup` without `&`** still blocks your terminal. You need both.

### Quick Summary

- Survive logout: **`nohup cmd > log 2>&1 &`**, `disown`, or **tmux**.
- Anything permanent → **systemd**.

---

## 8. Priority: `nice` & `renice`

### Core Concept

The **nice value** (from **-20** to **19**) tells the scheduler how "nice" a process is to others. **Higher = nicer = lower priority.** The default is **0**.

### Practical Examples

```bash
nice -n 10 tar -czf /backup/big.tar.gz /data   # start a heavy job at low priority
renice -n 15 -p 4512                           # lower an existing process's priority
sudo renice -n -5 -p 1020                      # raise priority (negative values need root)
ps -o pid,ni,cmd -p 4512                       # check the NI column
```

> For disk-heavy jobs, also lower the **IO** priority: `ionice -c3 tar -czf ...` (class 3 = only use the disk when it's otherwise idle).

### Common Pitfalls

- **Normal users can only *raise* their nice value** (lower their priority). Going back down needs root.
- **`nice` doesn't limit memory or disk.** It only affects CPU scheduling when the CPU is busy.

### Quick Summary

- `-20` most important ↔ `19` least important. Default `0`.
- Backups and batch jobs: `nice -n 10 ionice -c3 cmd`.

---

## 9. Zombies, Orphans & `/proc`

### Core Concept

- A **zombie** (`Z`) has **finished**, but its parent hasn't read its exit status yet. It uses no CPU or memory, only a slot in the process table.
- An **orphan** is a running process whose parent died. It gets **adopted** by PID 1 (systemd), which cleans it up properly.
- **`/proc/<PID>/`** is a live, virtual view of every process (see [Everything Is a File](01-file-system.md#1-the-core-principle-everything-is-a-file)).

### Practical Examples

```bash
ps aux | awk '$8 ~ /^Z/'                 # list zombies
ps -o ppid= -p <zombie_pid>              # find the zombie's parent
```

You **can't kill a zombie**, because it's already dead. Fix or restart its **parent**. Once the parent exits, PID 1 adopts the zombie and cleans it up.

```bash
cat /proc/1020/cmdline | tr '\0' ' '     # full command line
ls -l /proc/1020/cwd                     # the process's working directory
ls -l /proc/1020/fd | head               # its open files
cat /proc/1020/status | grep -E 'State|VmRSS|Threads'
sudo lsof -p 1020                        # open files and sockets, readable form
```

### Common Pitfalls

- **A few zombies are harmless.** Thousands of them point to a buggy parent program that never collects its children.
- **`kill -9` on a zombie does nothing.** Target the parent.

### Quick Summary

- Zombie = finished, parent hasn't collected it → fix the **parent**.
- Orphan = adopted by PID 1 (fine).
- `/proc/PID/` and `lsof -p PID` show what a process is doing.

---

## 10. Cheat Sheet

| Task | Command |
|---|---|
| All processes | `ps aux` · `ps -ef` |
| Heaviest by memory / CPU | `ps aux --sort=-%mem \| head` · `--sort=-%cpu` |
| Find PIDs | `pgrep -a NAME` · `pidof NAME` |
| Process tree | `pstree -p` |
| Live view | `top` · `htop` |
| Polite stop | `kill PID` (SIGTERM) |
| Force stop | `kill -9 PID` (last resort) |
| Reload config (by convention) | `kill -HUP PID` |
| Stop by name | `pkill -x NAME` (preview: `pgrep -a NAME`) |
| Background / foreground | `cmd &` · `Ctrl + Z` · `bg` · `fg` · `jobs` |
| Survive logout | `nohup cmd > log 2>&1 &` · `disown` · `tmux` |
| Lower priority | `nice -n 10 cmd` · `renice -n 10 -p PID` · `ionice -c3 cmd` |
| Open files of a process | `sudo lsof -p PID` · `ls -l /proc/PID/fd` |
| List zombies | `ps aux \| awk '$8 ~ /^Z/'` |
