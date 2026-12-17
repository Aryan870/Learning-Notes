# Security Hardening

> **Reducing the attack surface: updates, firewall, fail2ban, SELinux/AppArmor, logrotate and auditing.**
>
> Previous: [Performance & Troubleshooting](15-performance-troubleshooting.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [Security Principles](#1-security-principles)
2. [Patch Everything: Updates](#2-patch-everything-updates)
3. [Reduce the Attack Surface](#3-reduce-the-attack-surface)
4. [Lock Down Access](#4-lock-down-access)
5. [Firewall: Default Deny](#5-firewall-default-deny)
6. [fail2ban: Ban Brute-Force Attackers](#6-fail2ban-ban-brute-force-attackers)
7. [Mandatory Access Control: SELinux & AppArmor](#7-mandatory-access-control-selinux--apparmor)
8. [Kernel Hardening with `sysctl`](#8-kernel-hardening-with-sysctl)
9. [Logging & Auditing: Who Did What?](#9-logging--auditing-who-did-what)
10. [`logrotate`: Keeping Logs Under Control](#10-logrotate-keeping-logs-under-control)
11. [Server Hardening Checklist](#11-server-hardening-checklist)

---

## 1. Security Principles

### Core Concept

Hardening means **removing every unnecessary way in**, and **limiting the damage** if someone gets in anyway. Three principles drive every decision:

| Principle | Meaning | Example from this series |
|---|---|---|
| **Least privilege** | Give every user and service only the access it needs | Service accounts with `nologin`, narrow `sudo` rules ([Users](03-user-group-management.md)) |
| **Defense in depth** | Several independent layers, so one failure isn't fatal | Cloud firewall + host firewall + SSH keys + SELinux |
| **Minimize attack surface** | Fewer running services, open ports and packages = fewer bugs to exploit | Disable unused services, close ports |

### How It Works

```mermaid
flowchart LR
    A[Attacker] --> L1["Cloud firewall /<br/>security group"]
    L1 --> L2["Host firewall<br/>firewalld / ufw"]
    L2 --> L3["SSH: keys only,<br/>no root, fail2ban"]
    L3 --> L4["Least-privilege users<br/>& file permissions"]
    L4 --> L5["SELinux / AppArmor<br/>confine services"]
    L5 --> D[(Data)]
    L1 & L2 & L3 & L4 & L5 -.-> LOG["Logging & auditing<br/>detect what got through"]
```

Analogy: a **bank**. It has a fence, a locked door, a guard who checks IDs, a vault, and cameras. Any single layer can fail, but all of them failing together is unlikely.

---

## 2. Patch Everything: Updates

### Core Concept

Most real-world compromises exploit **known vulnerabilities that already have a fix**. Patching is the highest-value security task there is.

### Practical Examples

```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade
sudo apt install unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades

# RHEL family
sudo dnf upgrade --security
sudo dnf install dnf-automatic && sudo systemctl enable --now dnf-automatic-install.timer

# Does it need a reboot (e.g. a kernel update)?
[ -f /var/run/reboot-required ] && echo "Reboot needed"   # Ubuntu/Debian
sudo dnf needs-restarting -r                              # RHEL family
```

(Details in [Package Management](09-package-management.md#7-holding-versions--automatic-security-updates).)

### Common Pitfalls

- **Updating but never rebooting:** the system keeps running the **old, vulnerable kernel** and libraries. Schedule reboots in a maintenance window.
- **"If it works, don't touch it"** servers that go unpatched for years. These are the ones that get breached.

---

## 3. Reduce the Attack Surface

### Practical Examples

```bash
sudo ss -tulnp                                     # 1. what is LISTENING? (see 06-networking-basics.md)
systemctl list-units --type=service --state=running   # 2. what is running?
sudo systemctl disable --now cups avahi-daemon     # 3. disable what you don't need (examples)
sudo apt purge telnetd rsh-server                  # 4. remove insecure/legacy packages
```

**Bind internal services to localhost** (e.g. Redis/MySQL `bind 127.0.0.1`) unless other machines truly need them (see [127.0.0.1 vs 0.0.0.0](06-networking-basics.md#5-ports--listening-services)).

### Common Pitfalls

- **Debug/admin ports exposed publicly:** Docker API `2375`, Redis `6379`, Elasticsearch `9200`, database ports, `/actuator` or `/metrics` endpoints. These are favorite attack targets.
- **Default credentials** on databases, dashboards and admin panels.

---

## 4. Lock Down Access

A recap of the earlier topics, as a checklist:

| Control | How | Topic |
|---|---|---|
| **SSH keys only, no root login** | `PasswordAuthentication no`, `PermitRootLogin no`, `AllowGroups` | [SSH Hardening](12-ssh.md#10-hardening-the-ssh-server) |
| **Personal accounts + sudo** | No shared accounts, `%group` sudo rules, audit `/var/log/auth.log` | [sudo](03-user-group-management.md#9-sudo-controlled-privilege-escalation) |
| **Service accounts** | One per app, `nologin` shell, never root | [User Types](03-user-group-management.md#2-linux-user-types) |
| **File permissions** | No `777`, keys at `600`, configs at `640`, audit SUID | [Permissions](02-file-permissions.md#11-production-checklist--cheat-sheet) |
| **Remove old accounts** | `userdel -r`, and check for leftover keys/cron jobs | [Deleting Users](03-user-group-management.md#7-deleting-users) |

```bash
# Quick audits
awk -F: '$3 == 0 {print $1}' /etc/passwd             # accounts with UID 0 (should be root ONLY)
sudo awk -F: '$2 == "" {print $1}' /etc/shadow       # accounts with NO password
sudo find / -xdev -perm -4000 -type f 2>/dev/null    # SUID binaries: anything unexpected?
sudo find / -xdev -perm -o+w -type f 2>/dev/null     # world-writable files
grep -r . /etc/sudoers.d/ 2>/dev/null                # who has sudo, via drop-ins
```

---

## 5. Firewall: Default Deny

### Core Concept

**Default deny:** block **all** incoming traffic, then allow **only** what's needed (e.g. 22 from the office/VPN, 80/443 from anywhere).

### Practical Examples

```bash
# Ubuntu (ufw)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp   # SSH only from the office range
sudo ufw allow 80,443/tcp
sudo ufw enable
sudo ufw status numbered

# RHEL family (firewalld): zones are default-deny for anything not listed
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="203.0.113.0/24" service name="ssh" accept'
sudo firewall-cmd --permanent --remove-service=ssh            # then remove the open-to-all SSH rule
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### Common Pitfalls

- **Locking yourself out:** allow SSH from your own IP **before** enabling default deny or removing the open SSH rule, and keep your session open while testing (see [Firewall](06-networking-basics.md#9-firewall-firewalld--iptables)).
- **Docker bypasses ufw/firewalld rules** for published container ports (`-p 8080:80`), because it inserts its own iptables rules. Bind published ports to localhost (`-p 127.0.0.1:8080:80`), or filter in the `DOCKER-USER` chain.

---

## 6. fail2ban: Ban Brute-Force Attackers

### Core Concept

**fail2ban** watches logs for repeated failures (e.g. failed SSH logins) and **temporarily bans the offending IP** with a firewall rule.

### How It Works

```mermaid
flowchart LR
    A["Attacker IP fails SSH login<br/>5 times in 10 min"] --> L["/var/log/auth.log<br/>or journal"]
    L --> F["fail2ban 'sshd' jail<br/>matches failures"]
    F --> B["Firewall rule:<br/>block IP for 1 hour"]
```

### Practical Examples

```bash
sudo apt install fail2ban          # RHEL: sudo dnf install epel-release && sudo dnf install fail2ban
```

Configure it in **`/etc/fail2ban/jail.local`** (never edit `jail.conf`, because upgrades overwrite it):

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
# Never ban your own office/VPN range
ignoreip = 127.0.0.1/8 203.0.113.0/24

[sshd]
enabled = true
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd                 # currently banned IPs + counters
sudo fail2ban-client set sshd unbanip 198.51.100.7   # unban someone
```

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 3
|  `- Total failed:     1420
`- Actions
   |- Currently banned: 12
   `- Banned IP list:   198.51.100.7 192.0.2.44 ...
```

**Pitfall:** fail2ban adds little if SSH already allows **keys only**, but it still cuts log noise and protects other services (nginx auth, Postfix, etc.) that have their own jails.

---

## 7. Mandatory Access Control: SELinux & AppArmor

### Core Concept

Normal Linux permissions (**DAC**, *discretionary* access control) let a file's **owner** decide who gets access, and root bypasses them. **MAC** (*mandatory* access control) adds a **second, system-wide policy** that even root processes must obey. If an attacker takes over nginx, MAC still stops it from reading `/etc/shadow` or users' home directories.

| | **SELinux** | **AppArmor** |
|---|---|---|
| Default on | RHEL, Rocky, Alma, Fedora | Ubuntu, Debian, SUSE |
| Model | **Labels** (contexts) on every file and process | **Path-based profiles** per program |
| Check status | `getenforce` · `sestatus` | `sudo aa-status` |

### How It Works: SELinux

Every file and process has a **context** (`user:role:type:level`). The **type** is what matters day to day: e.g. the nginx process runs as `httpd_t`, and may only read files labelled `httpd_sys_content_t`.

```bash
getenforce                     # Enforcing / Permissive / Disabled
ls -Z /var/www/html/index.html
```

```text
unconfined_u:object_r:httpd_sys_content_t:s0 /var/www/html/index.html
```

```bash
ps -eZ | grep nginx            # the process context → system_u:system_r:httpd_t:s0
```

**Modes:**

| Mode | Effect |
|---|---|
| **Enforcing** | Policy is enforced: violations are **blocked** and logged |
| **Permissive** | Violations are only **logged** (good for diagnosing) |
| **Disabled** | Off (not recommended) |

### Practical Examples: Fixing Common SELinux Denials

```bash
# 1. See what was denied, and why
sudo ausearch -m avc -ts recent
sudo ausearch -m avc -ts recent | audit2why        # plain-English explanation (policycoreutils-python-utils)

# 2. Wrong file label (e.g. files mv'd from /home keep their old label)
sudo restorecon -Rv /var/www/html                  # reset labels to the policy defaults

# 3. Serving from a custom directory: teach the policy the new path
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/site(/.*)?"
sudo restorecon -Rv /srv/site

# 4. A non-standard port
sudo semanage port -a -t http_port_t -p tcp 8081

# 5. Booleans: pre-built on/off switches
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on     # e.g. nginx as a reverse proxy to an app
```

**Temporary diagnosis only:** `sudo setenforce 0` (permissive until reboot). If the problem disappears, it's SELinux: fix the label/boolean/port, then run `sudo setenforce 1`.

### Practical Examples: AppArmor

```bash
sudo aa-status                                     # loaded profiles, enforce/complain mode
sudo journalctl -k | grep -i apparmor              # denials: apparmor="DENIED" ...
sudo aa-complain /usr/sbin/nginx                   # log only, for one program (apparmor-utils)
sudo aa-enforce /usr/sbin/nginx                    # back to enforcing
```

### Common Pitfalls

- **Disabling SELinux as the first fix.** It removes a whole layer of protection. The real fix is usually a one-line `restorecon`, `semanage` or `setsebool`.
- **`mv` vs `cp`:** `mv` keeps a file's old SELinux label, and `cp` gives it the destination directory's label. Files moved from `/home` into `/var/www` are a classic cause of nginx `403 Forbidden`.
- **Permissions look perfect but you still get `Permission denied`** → check SELinux/AppArmor (step 6 of the [debug workflow](02-file-permissions.md#10-permission-denied-debug-workflow)).

---

## 8. Kernel Hardening with `sysctl`

### Core Concept

**`sysctl`** reads and sets kernel parameters (the files under `/proc/sys/`). A few settings harden the network stack.

### Practical Example

```bash
# /etc/sysctl.d/90-hardening.conf
# Don't accept or send ICMP redirects (MITM protection)
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
# Ignore source-routed packets
net.ipv4.conf.all.accept_source_route = 0
# Reverse-path filtering (anti-spoofing)
net.ipv4.conf.all.rp_filter = 1
# SYN flood protection
net.ipv4.tcp_syncookies = 1
# Log packets with impossible addresses
net.ipv4.conf.all.log_martians = 1
# Hide kernel pointers from non-root users
kernel.kptr_restrict = 2
# Restrict dmesg to root
kernel.dmesg_restrict = 1
```

```bash
sudo sysctl --system                         # load all files from /etc/sysctl.d/
sysctl net.ipv4.tcp_syncookies               # check one value → 1
```

**Pitfall:** routers, VPN servers, Docker and Kubernetes hosts **need** `net.ipv4.ip_forward = 1`. Don't blindly copy hardening lists onto those machines.

---

## 9. Logging & Auditing: Who Did What?

### Core Concept

You can't defend what you can't see. Make sure logins, sudo use and important changes are **recorded**, and ideally **shipped off the server** (an attacker with root can erase local logs).

### Practical Examples

```bash
who                          # who is logged in right now
w                            # ...and what they're doing
last -n 20                   # recent logins (from /var/log/wtmp)
sudo lastb -n 20             # recent FAILED logins (/var/log/btmp)
lastlog                      # last login of every account
sudo grep 'sudo:' /var/log/auth.log | tail      # sudo usage (RHEL: /var/log/secure)
journalctl _COMM=sshd --since today             # SSH activity
```

**`auditd`**: detailed, tamper-resistant auditing of file access and commands:

```bash
sudo apt install auditd          # RHEL: usually preinstalled
sudo auditctl -w /etc/passwd -p wa -k identity        # watch writes/attribute changes
sudo auditctl -w /etc/sudoers -p wa -k sudoers
sudo ausearch -k identity -i                          # who touched /etc/passwd?
```

Make rules permanent in `/etc/audit/rules.d/*.rules`.

**File integrity monitoring:** tools like **AIDE** take a fingerprint of system files and report anything that changes unexpectedly (`sudo aide --check`).

**Central logging:** forward logs to a separate system (rsyslog to a log server, or ELK / Loki / a cloud logging service). Local logs can be wiped. Remote copies survive.

---

## 10. `logrotate`: Keeping Logs Under Control

### Core Concept

Logs grow forever unless something trims them. **`logrotate`** periodically **rotates** them: it renames the current log (`app.log` → `app.log.1`), optionally compresses older ones, deletes the oldest, and signals the app to start a fresh file. It runs daily through a systemd timer or `/etc/cron.daily/`.

This prevents the classic [disk-full outage](13-disks-storage.md#9-disk-full-troubleshooting) and keeps logs available for audits.

### How It Works

```text
Day 1:  app.log
Day 2:  app.log  app.log.1
Day 3:  app.log  app.log.1  app.log.2.gz
...     (after "rotate 14", the oldest file is deleted)
```

### Practical Example: A Config for Your App

```text
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}
```

| Directive | Meaning |
|---|---|
| `daily` / `weekly` / `size 100M` | When to rotate |
| `rotate 14` | Keep 14 old files |
| `compress` / `delaycompress` | gzip old logs, but leave the newest rotated one uncompressed for a cycle |
| `missingok` / `notifempty` | No error if missing, skip if empty |
| `create 0640 myapp myapp` | Permissions/owner of the new log file |
| `postrotate ... endscript` | Command to run after rotating (tell the app to reopen its log) |
| `copytruncate` | Alternative for apps that **can't** reopen logs: copy, then truncate in place (may lose a few lines) |

```bash
sudo logrotate -d /etc/logrotate.d/myapp      # DRY RUN: show what would happen
sudo logrotate -f /etc/logrotate.d/myapp      # force a rotation now (to test)
cat /var/lib/logrotate/status | grep myapp    # when it last ran (RHEL: /var/lib/logrotate/logrotate.status)
```

### Common Pitfalls

- **The app keeps writing to the rotated file** (`app.log.1` keeps growing): it was never told to reopen. Add a `postrotate` reload, or use `copytruncate`.
- **Wrong permissions on the log directory** make logrotate skip it with an "insecure permissions" error. Add `su myapp myapp` to the block if the directory isn't owned by root.

---

## 11. Server Hardening Checklist

### ✅ Baseline for Every New Server

| # | Item | Command / where |
|---|---|---|
| 1 | Fully patched + automatic security updates | `apt upgrade` / `dnf upgrade` · `unattended-upgrades` / `dnf-automatic` |
| 2 | Personal user with sudo; **no shared or root logins** | `useradd -m -G sudo` (or `wheel`) |
| 3 | **SSH keys only**, `PermitRootLogin no`, `AllowGroups` | `/etc/ssh/sshd_config.d/10-hardening.conf` → `sshd -t` |
| 4 | **Firewall default deny**; SSH restricted to known IPs | `ufw` / `firewalld` + cloud security group |
| 5 | **fail2ban** for SSH (and web auth) | `/etc/fail2ban/jail.local` |
| 6 | SELinux **Enforcing** / AppArmor **enabled** | `getenforce` · `aa-status` |
| 7 | Unused services disabled, nothing unexpected listening | `ss -tulnp` · `systemctl disable --now` |
| 8 | Internal services bound to `127.0.0.1` | App configs |
| 9 | Service accounts with `nologin`, no apps running as root | `/etc/passwd` · `ps aux` |
| 10 | Permissions audited: no `777`, keys `600`, SUID reviewed | `find -perm -4000`, `find -perm -o+w` |
| 11 | Time sync on (accurate logs, TLS, Kerberos) | `timedatectl` (chrony / systemd-timesyncd) |
| 12 | **logrotate** configured for every app log | `/etc/logrotate.d/` |
| 13 | Logs shipped off-server, and sudo/SSH activity reviewed | rsyslog / agent → central logging |
| 14 | **Backups** taken, stored off-site, and **restore-tested** | [Backups](05-tar-compression-backups.md#6-backup-strategy-what-to-back-up) |
| 15 | Monitoring and alerts (disk, CPU, memory, service health) | Prometheus / cloud monitoring |

> **Going further:** the **CIS Benchmarks** are detailed, free hardening guides for each distro. Tools like **Lynis** (`sudo lynis audit system`) scan a server and suggest improvements.

### ❌ Never

- Run services as root, or use `chmod 777` to "fix" an error
- Expose databases, Redis, Docker's API or admin panels to the internet
- Disable SELinux/AppArmor or the firewall as a troubleshooting "fix"
- Share accounts, passwords or private keys
- Skip updates because "it works"

> 🎯 **Linux track complete:** CLI · FHS · Permissions · Users · Logs · Backups · Networking · Processes · systemd · Packages · Text processing · Bash · SSH · Storage · Environment · Performance · Security.
>
> **Next steps:** Git → Docker → CI/CD → Cloud → Terraform/Ansible → Kubernetes → Monitoring.
