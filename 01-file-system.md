# Linux File System Hierarchy (FHS)

> **FHS 3.0: a DevOps mental model, with insights and pitfalls.**
>
> Previous: [Introduction to the Command Line](00-introduction.md) · Next: [File Permissions](02-file-permissions.md)

## Table of Contents

1. [The Core Principle: Everything Is a File](#1-the-core-principle-everything-is-a-file)
2. [The Single-Rooted Tree and Navigation](#2-the-single-rooted-tree-and-navigation)
3. [Absolute vs Relative Paths](#3-absolute-vs-relative-paths)
4. [File Types in `ls -l`](#4-file-types-in-ls--l)
5. [The Root Directory `/`: Full Reference](#5-the-root-directory--full-reference)
6. [Static vs Variable × Shareable vs Non-Shareable](#6-static-vs-variable--shareable-vs-non-shareable)
7. [Critical Directories: Deep Dive](#7-critical-directories-deep-dive)
8. [Special Files to Know](#8-special-files-to-know)
9. [DevOps Quick-Reference Cheat Sheet](#9-devops-quick-reference-cheat-sheet)

---

## 1. The Core Principle: Everything Is a File

### Core Concept

In Linux, **everything is a file**:

- config files
- logs
- devices
- processes
- kernel parameters

Linux unifies all system resources under one abstraction: **the file**. This isn't just philosophy. It has practical engineering consequences.

**Why it exists:** If everything looks like a file, you only need **one set of tools** (`cat`, `less`, `tail`, `grep`, `echo`, `>`) to work with all of it. Linux doesn't need a separate tool for disks, another for processes, and another for settings.

### How It Works

Think of Linux as a giant **filing cabinet**. Some drawers hold real paper documents (config files on disk). Others are "magic drawers". When you open one, the kernel generates the contents on the spot, such as live memory statistics or a running process's details.

| Resource Type | Example Path | Engineering Implication |
|---|---|---|
| **Config files** | `/etc/nginx/nginx.conf` | Edit text to change behavior, with no registry and no binary blobs |
| **Log streams** | `/var/log/syslog` | `tail -f` works on anything: logs, devices, pipes |
| **Hardware devices** | `/dev/sda` | Disks, terminals and the null sink all behave as readable/writable files |
| **Processes** | `/proc/1234/status` | Inspect a live process's memory, limits and open files through the filesystem |
| **Kernel parameters** | `/sys/class/net/eth0/` | Tune networking, power and hardware without rebooting |

> **Note:** *Added.* `/proc` and `/sys` are **virtual filesystems**. Their files take up no disk space, because the kernel creates the contents when you read them. That's why `ls -l /proc/meminfo` shows a size of `0` even though `cat` prints plenty of text.

### Practical Examples

```bash
cat /proc/meminfo | head -3        # live memory stats, read like a text file
```

```text
MemTotal:        8041232 kB
MemFree:         2113408 kB
MemAvailable:    5520112 kB
```

```bash
cat /proc/$$/status | head -4      # $$ = the PID of your current shell
```

```text
Name:   bash
Umask:  0002
State:  S (sleeping)
Tgid:   2841
```

```bash
cat /sys/class/net/eth0/operstate  # is the network interface up?
```

```text
up
```

### Why This Matters (Engineering Insight)

- **Scripting becomes universal:** the same read/write tools work on configs, logs and hardware.
- **Debugging is consistent:** `cat`, `less`, `tail` and `grep` work on virtually any system resource.
- **Containers rely on it heavily:** namespaces, cgroups and devices are all exposed as file trees.

### Common Pitfalls

- **Writing to device files carelessly:** `/dev/sda` *is* your disk. Something like `echo hi > /dev/sda` writes raw bytes over the disk's partition table.
- **Network interface names vary:** `eth0` is a classic name, but modern systems often use names like `enp0s3` or `ens5`. Run `ls /sys/class/net/` to see yours.

### Quick Summary

- **Everything is a file**: configs, logs, devices, processes and kernel settings.
- One toolset (`cat`, `tail`, `grep`, `>`) works on all of it.
- `/proc` and `/sys` are virtual. The kernel generates their contents live.

---

## 2. The Single-Rooted Tree and Navigation

### Core Concept

Linux follows the **Filesystem Hierarchy Standard (FHS 3.0)**, a published standard that defines which directories exist and what belongs in each one.

Linux uses a **single-rooted tree**, starting from:

```text
/
```

- This root (`/`) is the **entry point of the entire OS**.
- `/` is **also used as the path separator** (as in `/home/aryan/notes.txt`).

Every DevOps task (deployments, logs, services, configs) touches something under `/`.

> **Note:** *Added.* **How this differs from Windows:** Windows has a separate root for each drive (`C:\`, `D:\`). Linux has only **one** tree. Extra disks and USB drives don't get their own letters. They are **mounted** (attached) onto a directory somewhere inside the tree, such as `/mnt/data` or `/media/usb`.

### How It Works

```mermaid
graph TD
    R["/  (root)"] --> bin["/bin"]
    R --> boot["/boot"]
    R --> dev["/dev"]
    R --> etc["/etc"]
    R --> home["/home"]
    R --> opt["/opt"]
    R --> proc["/proc"]
    R --> tmp["/tmp"]
    R --> usr["/usr"]
    R --> var["/var"]
    home --> aryan["/home/aryan"]
    etc --> nginx["/etc/nginx"]
    var --> log["/var/log"]
    usr --> ubin["/usr/bin"]
```

**Special directory entries.** Every directory contains two hidden entries:

| Entry | Meaning |
|---|---|
| `.` | The **current** directory |
| `..` | The **parent** directory (one level up) |

The parent of `/` is `/` itself, so you can't go any higher than root.

### Practical Examples: Changing Directories (`cd`)

```bash
cd .                  # stay where you are ("." = current directory)
cd ..                 # move up one level
cd directory_name     # move down into a subdirectory
cd                    # go to your home directory
cd ~                  # same as plain cd
cd -                  # go back to the previous directory
cd ../..              # move up two levels
```

```bash
pwd                   # /home/aryan/projects/app
cd ..
pwd                   # /home/aryan/projects
cd /var/log
pwd                   # /var/log
```

### Common Pitfalls

- **`cd` into a file:** `cd notes.txt` fails with `Not a directory`.
- **Case sensitivity:** `/home/aryan/Documents` and `/home/aryan/documents` are different directories.
- **Spaces in names:** use `cd "My Folder"` or `cd My\ Folder`.

### Quick Summary

- One tree, starting at **`/`**. Disks are **mounted** into it, not given drive letters.
- `.` = here, `..` = parent, `~` = home, `-` = previous directory.
- `cd` with no argument always takes you home.

---

## 3. Absolute vs Relative Paths

### Core Concept

A **path** is the address of a file in the tree. Paths come in two forms:

- **Absolute**: starts with `/`. A full address from root that works no matter where you are.
- **Relative**: based on your **current location**. It doesn't start with `/`.

### How It Works

Analogy: an absolute path is a **full postal address** ("12 Main St, Pune"). A relative path is a **direction** ("two doors down"). The direction only makes sense if you know where you're standing.

| Type | Starts With | Example | When to Use |
|---|---|---|---|
| **Absolute** | `/` | `/home/aryan/deploy.sh` | Scripts, cron jobs, systemd. Never assume a working directory. |
| **Relative** | `.` or a directory name | `../config/nginx.conf` | Interactive sessions, when you know your current location |
| **Home shortcut** | `~` | `~/.ssh/authorized_keys` | User-specific paths in shell configs and scripts |

### Practical Examples

```bash
# Current directory: /home/aryan/projects
cat /home/aryan/projects/app/README.md   # absolute: works from anywhere
cat app/README.md                        # relative: same file, from here
cat ./app/README.md                      # "./" makes "relative to here" explicit
cat ../notes.txt                         # relative: /home/aryan/notes.txt
```

Getting a script's own directory reliably (so it works no matter where it's called from):

```bash
DIR="$(cd "$(dirname "$0")" && pwd)"
cat "$DIR/config.yml"
```

### Common Pitfalls

- **cron runs without your shell environment**, so relative paths will fail. Always use absolute paths in **cron jobs** and **systemd units**.
- **Scripts called from other directories:** relative paths are resolved from where the script was *run*, not where it *lives*. Use the `DIR="$(cd "$(dirname "$0")" && pwd)"` pattern above.
- **`~` inside quotes doesn't expand:** `cd "~/projects"` fails. Use `cd ~/projects` or `cd "$HOME/projects"`.

> **Note:** *Added.* To run a program in the current directory, you must type `./script.sh`, not just `script.sh`. For security reasons, the shell only searches the directories listed in **`$PATH`**, and the current directory isn't one of them.

### Quick Summary

- **Absolute** = starts with `/`, always works. **Relative** = depends on `pwd`.
- Scripts, cron and systemd → **always absolute**.
- Use `./name` to run something in the current directory.

---

## 4. File Types in `ls -l`

### Core Concept

The **first character** of each line in `ls -l` tells you **what kind of file** it is. Because "everything is a file," Linux needs a way to tell a regular file apart from a directory, a disk, or a terminal.

### How It Works

```text
drwxr-xr-x  2 aryan aryan 4096 Jan 14 10:30 projects
↑
└── first character = file type
```

| First Character | Type | Example / DevOps Relevance |
|---|---|---|
| `-` | **Regular file** | Scripts, configs, binaries |
| `d` | **Directory** | Folders. The `x` bit is required to enter one |
| `l` | **Symbolic link** | Aliases (shortcuts). Check the target with `ls -la` |
| `c` | **Character device** | Terminals (`/dev/tty`). Read/written as a stream, one character at a time |
| `b` | **Block device** | Hard disks (`/dev/sda`). Read in blocks, then partitioned, formatted and mounted |
| `p` | **Named pipe** (FIFO) | A channel that passes data between processes |
| `s` | **Socket** | Inter-process communication endpoints (e.g. `/run/docker.sock`) |

### Practical Examples

```bash
ls -l /dev/sda /dev/tty /bin /run/docker.sock
```

```text
brw-rw---- 1 root disk  8, 0 Dec 14 09:00 /dev/sda
crw-rw-rw- 1 root tty   5, 0 Dec 14 09:00 /dev/tty
lrwxrwxrwx 1 root root     7 Apr 22  2024 /bin -> usr/bin
srw-rw---- 1 root docker   0 Dec 14 09:01 /run/docker.sock
```

> **Note:** *Added.* `file` and `stat` identify a file's type directly:
>
> ```bash
> file /bin/ls          # /bin/ls: ELF 64-bit LSB pie executable, x86-64 ...
> stat -c '%F' /dev/sda # block special file
> ```

### Common Pitfalls

- **Editing a symlink edits its target.** `l` entries are just pointers, so changes land on the real file they point to.
- **Broken symlinks:** a link whose target was deleted still shows up in `ls`, but opening it fails with `No such file or directory`.
- **Linux doesn't care about extensions.** `app.txt` could be a binary program. Trust `file`, not the name.

### Quick Summary

- `-` file · `d` directory · `l` link · `c` character device · `b` block device · `p` pipe · `s` socket
- **Character devices** → terminals. **Block devices** → hard disks (`/dev/sda`).

---

## 5. The Root Directory `/`: Full Reference

### Core Concept

Every file path begins at `/`. The FHS defines what each top-level directory is for. Understanding what lives where lets you **debug, deploy and navigate any Linux system**.

> **DevOps rule of thumb:** if you know **what lives where**, you can debug **80% of Linux issues** quickly.

### How It Works

| Directory | Purpose | DevOps Relevance |
|---|---|---|
| `/bin` | **Essential user commands** | `ls`, `cp`, `grep`, `bash`. Available even in recovery mode |
| `/boot` | **Bootloader & kernel images** | ⚠️ Touch only when replacing the kernel. Mistakes = unbootable system |
| `/dev` | **Device files** | Disk partitioning, `/dev/null` for suppressing output, containers |
| `/etc` | **System configuration** | 🔥 The #1 DevOps directory. All service configs live here |
| `/home` | **User home directories** | CI/CD users, SSH keys, non-root operations |
| `/lib` | **Shared libraries** | Runtime dependencies for `/bin` & `/sbin`. Broken libraries = broken commands |
| `/media` | **Auto-mounted removable media** | USB, CD-ROM. Auto-mounted by desktop environments |
| `/mnt` | **Manual mount points** | EBS volumes, NFS shares, temporary disk attachments |
| `/opt` | **Optional / third-party apps** | Prometheus, SonarQube, vendor software. Clean isolation |
| `/proc` | **Kernel/process virtual FS** | Live system info: `/proc/meminfo`, `/proc/cpuinfo`, `/proc/PID` |
| `/run` | **Runtime process data** | PID files and sockets. Cleared on reboot |
| `/sbin` | **System administration binaries** | `reboot`, `iptables`, `fdisk`. For root/admin use |
| `/srv` | **Service data** | Web root data, FTP files. Rarely used directly |
| `/tmp` | **Temporary files** | ⚠️ World-writable, cleared on reboot. Never store critical data |
| `/usr` | **Secondary hierarchy / installed applications** | Most package-installed software. Treat as read-only at runtime |
| `/var` | **Variable / runtime data** | Logs, DB files, caches, mail. The primary debug target |

> **Note:** *Added.* Three more directories you'll see on almost every system:
>
> | Directory | Purpose |
> |---|---|
> | `/root` | The **root user's** home directory (not under `/home`) |
> | `/sys` | Virtual filesystem for **kernel & hardware settings** (like `/proc`, but for devices and drivers) |
> | `/lost+found` | Where `fsck` puts recovered file fragments after a filesystem crash |

### Practical Example

```bash
ls /
```

```text
bin   dev  home  lib64       media  opt   root  sbin  sys  usr
boot  etc  lib   lost+found  mnt    proc  run   srv   tmp  var
```

### Common Pitfalls

- **Confusing `/root` with `/`:** `/` is the top of the tree. `/root` is just the root *user's* home folder.
- **Installing software by hand into `/usr/bin`:** package managers own that directory. Put manually built software in `/usr/local` or `/opt` (see [Section 7](#7-critical-directories-deep-dive)).

### Quick Summary

| Task | Directory |
|---|---|
| Config | `/etc` |
| Logs | `/var/log` |
| Commands | `/bin`, `/sbin` |
| Apps | `/usr`, `/opt` |
| Users | `/home` |
| Temp | `/tmp` |
| Devices | `/dev` |
| Boot | `/boot` |

---

## 6. Static vs Variable × Shareable vs Non-Shareable

### Core Concept

The FHS classifies directories along **two independent axes**:

- **Static**: files **do not change** during normal system operation.
- **Variable**: files **change** while the system is running.
- **Shareable**: files **can be shared** across multiple systems (e.g. over a network file system like NFS).
- **Non-shareable**: files are **system-specific** and can't be shared.

**Why it exists:** this classification drives real decisions about **NFS mounts, backup strategies and container volume design**.

### How It Works

|  | **Shareable** | **Non-Shareable** |
|---|---|---|
| **Static** | `/usr`, `/opt` | `/etc`, `/boot` |
| **Variable** | `/var/mail` | `/var/run`, `/var/lock` |

**Static examples:**
- `/usr`, `/opt` → installed programs
- `/etc`, `/boot` → configuration and boot files

**Variable examples:**
- `/var/mail` → user mail
- `/var/run`, `/var/lock` → runtime and lock data

**Shareable examples:** `/usr`, `/opt`, `/var/mail`

**Non-shareable examples:** `/etc`, `/boot`, `/var/run`, `/var/lock`

**One-line memory trick (for exams):**
> **Static** = doesn't change, **Variable** = changes, **Shareable** = common across machines, **Non-shareable** = machine-specific.

> **Note:** *Added.* `/etc` is "static" in FHS terms because it doesn't change *on its own* while the system runs. Admins still edit it. Also, on modern systems `/var/run` is a symlink to **`/run`**, and `/var/lock` points to **`/run/lock`**. Both are memory-backed and empty after a reboot.

### Engineering Insight: Container & NFS Design

- **NFS / shared storage:** only mount **shareable** directories (`/usr`, `/opt`, `/var/mail`) over the network. Non-shareable paths are machine-specific.
- **Docker volumes:** persist **variable** directories (`/var/lib`, `/var/log`). Static directories belong in the **image layer**.
- **Backups:** always back up **variable + non-shareable** data (`/etc` + `/var`). Static content can be reinstalled from packages.

### Common Pitfalls

- **Sharing `/etc` between servers over NFS:** hostnames, IP settings and machine IDs would clash.
- **Baking logs or databases into a container image:** they're variable data and should live on volumes, or they're lost when the container is replaced.

### Quick Summary

- Two axes: **static/variable** (does it change?) × **shareable/non-shareable** (is it machine-specific?).
- **Back up** `/etc` + `/var`. **Reinstall** `/usr` + `/opt`.
- **Volumes** for variable data. **Image layers** for static data.

---

## 7. Critical Directories: Deep Dive

Each directory below follows the same pattern: purpose → how it's used → examples → pitfalls → a mental model.

### 7.1 `/etc`: System Configuration Hub 🔥 (Most Important for DevOps)

**Core concept:** `/etc` holds **configuration files**, which are plain-text settings for the system and every service. (`/etc` → *configuration files*.)

**How it's used in DevOps:**
- Configure services (nginx, ssh, systemd, cron, network interfaces)
- Change ports, users and permissions
- Manage system behavior

Changes here take effect on **service restart** (sometimes immediately).

**Examples:**

```text
/etc/nginx/nginx.conf      # web server config
/etc/ssh/sshd_config       # SSH server config
/etc/systemd/system/       # custom systemd service units
/etc/passwd, /etc/group    # user and group accounts
/etc/hosts                 # local hostname → IP overrides
/etc/fstab                 # filesystems to mount at boot
/etc/sudoers               # who can use sudo
```

```bash
sudo nano /etc/ssh/sshd_config     # edit (needs root)
sudo sshd -t                       # validate config syntax before restarting
sudo systemctl restart ssh         # apply ("sshd" on RHEL-family systems)
```

**Pitfalls:**
- **Restarting a service without validating its config first.** Most services have a test flag (`nginx -t`, `sshd -t`, `apachectl configtest`). A broken config plus a restart means downtime.
- **Not backing up before editing:** `sudo cp /etc/app.conf /etc/app.conf.bak`.
- **Untracked changes:** version-control `/etc` with **etckeeper** for change tracking in production.

🧠 **Mental model:** *If something is misbehaving, check `/etc` first. Always. Config is the #1 source of production issues.*

---

### 7.2 `/var`: Runtime & Log Data 📊

**Core concept:** **variable data**, meaning files that grow and change over time. (`/var` → *variable files*.)

**Important subdirectories:**

| Path | Description |
|---|---|
| `/var/log` | **Log files**: system & app logs (`syslog`, `auth.log`, `nginx/access.log`) |
| `/var/cache` | **Cache data** (e.g. package downloads). Safe to delete; it will be regenerated |
| `/var/lib` | **Variable state**: persistent app data (Docker images, MySQL data, apt state) |
| `/var/run` | **Runtime data**: PID files and sockets. Cleared on reboot |
| `/var/lock` | **Lock files** that stop two processes from using a resource at once |
| `/var/tmp` | **Persistent temp files**: they survive a reboot (unlike `/tmp`) |

**How it's used in DevOps:**
- Debug production issues
- Monitor services
- Check crashes and errors

**Examples:**

```bash
tail -f /var/log/syslog                 # follow the system log live (Ctrl + C to stop)
tail -n 50 /var/log/nginx/access.log    # last 50 web requests
sudo grep -i error /var/log/messages    # search for errors (RHEL-family)
```

```text
Dec 14 10:30:01 web01 systemd[1]: Started nginx.service - A high performance web server.
Dec 14 10:31:12 web01 kernel: [ 3021.1] eth0: Link is Up - 1Gbps/Full
```

> **Note:** *Added.*
> - **Log file names depend on the distro:** `/var/log/syslog` on **Debian/Ubuntu**, `/var/log/messages` on **RHEL/CentOS/Fedora**. Auth logs: `/var/log/auth.log` vs `/var/log/secure`.
> - Many systemd-based distros also keep logs in the **journal**. Read it with `journalctl -u nginx` (one service) or `journalctl -xe` (recent entries with explanations).

**Pitfalls:**
- **Disk full because of logs:** `/var/log` and `/var/lib/docker` are the usual culprits. Find the biggest consumers with `sudo du -sh /var/* | sort -rh | head -20`.
- **Deleting a log file that a process still has open** doesn't free the space until the process restarts. Empty it instead with `sudo truncate -s 0 /var/log/app.log`.

🧠 **Mental model:** *Service down? Run `tail -f /var/log/syslog`. That answers 80% of production incidents.*

---

### 7.3 `/bin` & `/sbin`: Core System Binaries ⚙️

**Core concept:** **binaries** are compiled, executable programs.

| Directory | Contains | Used by |
|---|---|---|
| `/bin` → **User binaries** | `ls`, `cp`, `mv`, `cat`, `grep`, `bash` | **All users**, even in single-user/recovery mode |
| `/sbin` → **System binaries** | `reboot`, `iptables`, `fdisk`, `ifconfig`, `fsck` | Mainly **root / admins** |

On modern systems, `/bin` and `/sbin` are often **symlinks** to `/usr/bin` and `/usr/sbin` (the **unified `/usr`**, or "usrmerge").

```bash
ls -ld /bin /sbin
```

```text
lrwxrwxrwx 1 root root 7 Apr 22  2024 /bin -> usr/bin
lrwxrwxrwx 1 root root 8 Apr 22  2024 /sbin -> usr/sbin
```

```bash
which ls        # where does a command live?     → /usr/bin/ls
type ls         # alias, builtin or file?        → ls is aliased to `ls --color=auto'
```

> **Note:** *Added.*
> - Normal users *can* usually **run** many `/sbin` programs, but most of them fail without root privileges. "Admin only" describes their purpose, not a hard lock.
> - `ifconfig` is **deprecated** and missing from many modern distros. Use `ip addr` instead.

**Pitfalls:** If `/bin` or `/sbin` (or the libraries in `/lib`) are corrupted, the **system may not boot**. Never delete or move files here.

---

### 7.4 `/usr`: Installed Application Tree 📦

**Core concept:** user-level programs and libraries. This is where **most installed packages live**. It's the **secondary hierarchy**: a second, larger tree that mirrors the root layout (`bin`, `lib`, `sbin`, ...). (`/usr` → *user binaries*.)

| Path | Description |
|---|---|
| `/usr/bin` | **User commands**: package-installed programs (`python3`, `git`, `curl`, `vim`) |
| `/usr/lib` | **Libraries**: shared libraries for `/usr/bin` programs |
| `/usr/local` | **Local installations**: manually compiled/installed software (not from the package manager) |
| `/usr/sbin` | **Non-vital admin commands** |
| `/usr/share` | **Architecture-independent data**: docs, icons, man pages, locale files |
| `/usr/include` | **C header files** (used when compiling software) |
| `/usr/src` | **Source code** (e.g. kernel sources/headers) |

> **Note:** *Added.* "usr" historically stood for **user**, from early Unix when user home directories lived there. Today it holds shared, read-only **system** software, not personal files.

**How it's used in DevOps:**
- Most installed packages live here.
- **Read-only during runtime** (good practice). Mount it read-only in containers for security.

**Pitfalls:**
- **`sudo make install` into `/usr/bin`:** this overwrites files the package manager tracks. Install into `/usr/local` (the default for most source builds) instead.
- **Two versions of a tool:** `/usr/local/bin` usually comes **before** `/usr/bin` in `$PATH`. Run `which -a python3` to see all of them.

🧠 **Mental model:** *OS apps live in `/usr`, configs live in `/etc`.*

---

### 7.5 `/home`: User Workspaces

**Core concept:** **personal directories**, one per user, e.g. `/home/aryan`. (`/home` → *home directory*.) Each user's files, dotfile configs and SSH keys (`~/.ssh/`) live here.

**How it's used in DevOps:**
- SSH user homes
- CI/CD user scripts
- Non-root operations

```bash
echo $HOME          # /home/aryan
ls -la ~/.ssh/      # SSH keys and authorized_keys
```

**Pitfall / best practice:** **production services should NOT depend on `/home`.** Home directories get cleaned up when users leave, and they may be mounted over the network. Put app code in `/opt` or `/srv`, its config in `/etc`, and its data in `/var/lib`.

---

### 7.6 `/tmp`: Temporary Storage ⚠️

**Core concept:** scratch space for temporary files. (`/tmp` → *temporary files*.)

**Characteristics:**
- **Cleared on reboot**
- **Writable by all users** (world-writable, protected by the **sticky bit** so users can't delete each other's files; see [File Permissions](02-file-permissions.md))

**How it's used in DevOps:**
- Temporary builds
- Downloads
- Script scratch space

```bash
TMPFILE=$(mktemp)            # create a unique, safe temp file → /tmp/tmp.Xq3k9ZpL2a
echo "scratch" > "$TMPFILE"
rm "$TMPFILE"                # clean up when done
```

> **Note:** *Added.* How `/tmp` is cleared depends on the distro. Some mount it as **tmpfs** (stored in RAM, gone at shutdown). Others clean it at boot or delete old files on a timer (systemd-tmpfiles). Either way: **never rely on it**.

**Pitfalls:**
- **Never store important data in `/tmp`.** Never store important build artifacts there either, because a reboot will delete them. Use **`/var/tmp`** if you need persistence.
- **Predictable names like `/tmp/myapp.txt`** can be pre-created or hijacked by another user. Use `mktemp`.

---

### 7.7 `/dev`: Devices as Files 🖥️

**Core concept:** **hardware and virtual devices** exposed as files. (`/dev` → *device files*.)

| Path | What it is |
|---|---|
| `/dev/sda`, `/dev/sdb` | **Block devices**: hard disks (`sda1` = first partition). NVMe disks look like `/dev/nvme0n1` |
| `/dev/null` | **Discard sink**: anything written here disappears |
| `/dev/tty` | The **current terminal** (character device) |
| `/dev/zero` | An endless source of zero bytes |
| `/dev/random`, `/dev/urandom` | Sources of random data |

**How it's used in DevOps:**
- Disk management
- Containers
- Redirecting output

```bash
echo "test" > /dev/null          # output disappears
cmd > /dev/null 2>&1             # suppress BOTH stdout and stderr
head -c 16 /dev/urandom | base64 # 16 random bytes → e.g. 3q2+7w0LJk1vX9aQmP4c4A==
lsblk                            # list block devices (disks & partitions)
```

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   50G  0 disk
├─sda1   8:1    0    1G  0 part /boot
└─sda2   8:2    0   49G  0 part /
```

**Pitfall:** `2>&1` must come **after** `> /dev/null`. `cmd 2>&1 > /dev/null` still prints errors, because stderr was pointed at the terminal *before* stdout was redirected.

🧠 **Mental model:** *Suppress output: `cmd > /dev/null 2>&1` sends both stdout and stderr into the void.*

---

### 7.8 `/boot`: System Startup

**Core concept:** the **bootloader and kernel**. (`/boot` → *boot loader files*.) Contains:
- **GRUB** (the bootloader that starts Linux)
- **Linux kernel images** (`vmlinuz-*`) and the initial RAM disk (`initrd.img-*` / `initramfs-*`)

```bash
ls /boot
```

```text
config-6.8.0-45-generic  grub  initrd.img-6.8.0-45-generic  vmlinuz-6.8.0-45-generic
```

**Pitfall:** ⚠️ **Do NOT touch it unless you know exactly what you're doing.** Touch it only when replacing the kernel. Mistakes = unbootable system. A full `/boot` partition (from old kernels piling up) is a common cause of failed updates. Let the package manager clean up (`sudo apt autoremove`), and don't delete files by hand.

---

### 7.9 `/opt`: Optional / Third-Party Apps

**Core concept:** **external, self-contained software**, usually from vendors. (`/opt` → *optional applications*.)

```text
/opt/prometheus
/opt/sonarqube
/opt/jetbrains
```

**How it's used in DevOps:**
- **Clean separation** of vendor apps
- **Easy uninstall / upgrade**: delete or replace one directory

**Pitfall:** software in `/opt` usually isn't on your `$PATH`. Either call it by its full path or symlink it: `sudo ln -s /opt/prometheus/prometheus /usr/local/bin/prometheus`.

---

### 7.10 `/mnt` & `/media`: Mount Points

**Core concept:** a **mount point** is an empty directory where another filesystem (a disk, USB drive or network share) is attached to the tree.

| Directory | Used for |
|---|---|
| `/mnt` | **Temporary, manual mounts**: EBS volumes, NFS, additional disks |
| `/media` | **Removable media**: USB, CD, external drives (auto-mounted by desktop environments) |

**How it's used in DevOps:**
- Mount EBS volumes
- Attach storage

```bash
lsblk                              # find the new disk, e.g. /dev/sdb1
sudo mkdir -p /mnt/data            # create the mount point
sudo mount /dev/sdb1 /mnt/data     # attach it
df -h /mnt/data                    # verify
sudo umount /mnt/data              # detach (note: "umount", not "unmount")
```

> **Note:** *Added.* A `mount` command only lasts until the next reboot. To make it permanent, add a line to **`/etc/fstab`**. Then run `sudo mount -a` to test it **before** rebooting, because a bad `fstab` entry can stop the system from booting.

**Pitfall:** mounting onto a non-empty directory hides its existing files (they come back after `umount`). `umount` fails with `target is busy` if your shell is `cd`'d into the mount.

---

## 8. Special Files to Know

```text
/etc/passwd     # User accounts (no passwords: those are in /etc/shadow)
/etc/shadow     # Password hashes (root-only)
/etc/group      # Groups and their members
/etc/fstab      # Filesystem mount table: controls what mounts at boot
/etc/hosts      # Local DNS overrides: useful for container networking
/etc/crontab    # System-wide cron jobs
/proc/meminfo   # Live memory stats
/proc/cpuinfo   # CPU details
/dev/null       # Black hole: discard output with  cmd > /dev/null 2>&1
```

> **Note:** *Added.* `/etc/os-release` (which distro and version this is) and `/etc/resolv.conf` (which DNS servers to use) are two more you'll read constantly.

---

## 9. DevOps Quick-Reference Cheat Sheet

| Task / Symptom | First Directory to Check | Key Command |
|---|---|---|
| Service won't start | `/etc/<service>/` | `cat /etc/nginx/nginx.conf && nginx -t` |
| Application crashing | `/var/log/` | `tail -f /var/log/syslog` OR `journalctl -xe` |
| Disk full | `/var/log`, `/var/lib` | `du -sh /var/* \| sort -rh \| head -20` |
| Command not found | `/usr/bin`, `/usr/local/bin` | `which cmd` OR `ls /usr/bin \| grep cmd` |
| SSH key issues | `/home/user/.ssh/` | `ls -la ~/.ssh/` (check permissions: `600` for keys) |
| Mount a new volume | `/mnt/` | `mount /dev/sdb1 /mnt/data` |
| Find a config file | `/etc/` | `find /etc -name '*.conf' \| grep nginx` |
| Port conflict debug | `/var/run/` + `/proc/` | `lsof -i :8080` OR `ss -tulpn \| grep 8080` |
| Check installed app path | `/usr/`, `/opt/` | `which app` OR `ls /opt/` |

> **Note:** *Added.* Most of these need `sudo` on a real server: `du` on `/var`, `mount`, `nginx -t`, and seeing other users' processes with `lsof`/`ss -p`.

### DevOps Mental Map

| Task | Directory |
|---|---|
| Config | `/etc` |
| Logs | `/var/log` |
| App state / data | `/var/lib` |
| Commands | `/bin`, `/sbin` |
| Apps | `/usr`, `/opt` |
| Users | `/home` |
| Temp | `/tmp` (lost on reboot), `/var/tmp` (kept) |
| Devices | `/dev` |
| Boot | `/boot` |
| Live system info | `/proc`, `/sys` |
