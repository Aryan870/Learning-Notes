# systemd & Services

> **Starting, stopping, enabling, writing and debugging services.**
>
> Previous: [Processes & Signals](07-processes-signals.md) · Next: [Package Management](09-package-management.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [What Is systemd?](#1-what-is-systemd)
2. [Units & Where They Live](#2-units--where-they-live)
3. [`systemctl`: Controlling Services](#3-systemctl-controlling-services)
4. [Start vs Enable](#4-start-vs-enable)
5. [Writing Your Own Service](#5-writing-your-own-service)
6. [Overriding a Service Safely: `systemctl edit`](#6-overriding-a-service-safely-systemctl-edit)
7. [Logs with `journalctl`](#7-logs-with-journalctl)
8. [systemd Timers (the cron Alternative)](#8-systemd-timers-the-cron-alternative)
9. [Targets & Boot](#9-targets--boot)
10. [Debugging a Failed Service](#10-debugging-a-failed-service)
11. [Cheat Sheet](#11-cheat-sheet)

---

## 1. What Is systemd?

### Core Concept

**systemd** is the **init system** and **service manager** on almost every modern Linux distro (Ubuntu, Debian, RHEL, Rocky, Fedora, Amazon Linux). It's **PID 1**, the first process started at boot (see [Processes](07-processes-signals.md#1-what-is-a-process)), and it:

- **starts services** at boot, in the right order
- **restarts** them if they crash
- **collects their logs** (the journal)
- **runs scheduled jobs** (timers)
- controls each service's resources and security settings

**Why it exists:** before systemd, every service had its own hand-written shell start script (in `/etc/init.d/`). They were slow, inconsistent and poor at handling crashes. systemd replaced them with short, declarative **unit files**.

### How It Works

Analogy: systemd is a **building manager**. Each tenant (service) has a lease (unit file) that says what to run, when to start, who it runs as, and what to do if it falls over. The manager enforces every lease.

```mermaid
flowchart TD
    K[Kernel boots] --> S["systemd (PID 1)"]
    S --> T["Reaches default target<br/>multi-user.target"]
    T --> A[sshd.service]
    T --> B[nginx.service]
    T --> C[cron.service]
    T --> D[myapp.service]
    B -. crashes .-> S
    S -. "Restart=on-failure" .-> B
```

### Quick Summary

- systemd = PID 1 + service manager + logging + timers.
- You control it with **`systemctl`** and read its logs with **`journalctl`**.

---

## 2. Units & Where They Live

### Core Concept

Everything systemd manages is a **unit**, described by a **unit file**. The file extension tells you the unit's type:

| Type | Extension | Manages | Example |
|---|---|---|---|
| **Service** | `.service` | A program/daemon | `nginx.service` |
| **Timer** | `.timer` | Scheduled activation | `logrotate.timer` |
| **Socket** | `.socket` | Start a service on the first connection | `ssh.socket` |
| **Target** | `.target` | A group of units / a boot stage | `multi-user.target` |
| **Mount** | `.mount` | A filesystem mount | `home.mount` |

### How It Works: Unit File Locations (Priority Order)

| Path | Who puts files there | Edit it? |
|---|---|---|
| **`/etc/systemd/system/`** | **You** (admins). **Highest priority** | ✅ Yes: your units and overrides go here |
| `/run/systemd/system/` | Runtime-generated units | ❌ No (temporary) |
| `/lib/systemd/system/` (Debian) or `/usr/lib/systemd/system/` (RHEL) | **Packages** | ❌ **No**: overwritten on package updates |

If a unit with the same name exists in more than one place, **`/etc` wins**.

```bash
systemctl cat nginx          # show the unit file in use (plus any overrides)
systemctl show nginx -p FragmentPath   # where it's loaded from
```

### Quick Summary

- Unit = something systemd manages (`.service`, `.timer`, `.target`, ...).
- Write your own in **`/etc/systemd/system/`**. Never edit package files under `/lib` or `/usr/lib`.

---

## 3. `systemctl`: Controlling Services

### Practical Examples

```bash
sudo systemctl start nginx         # start now
sudo systemctl stop nginx          # stop now
sudo systemctl restart nginx       # stop + start (brief downtime)
sudo systemctl reload nginx        # re-read config WITHOUT stopping (if the service supports it)
sudo systemctl reload-or-restart nginx   # reload if possible, otherwise restart

systemctl status nginx             # state + recent logs (no sudo needed)
systemctl is-active nginx          # → active / inactive / failed (handy in scripts)
systemctl is-enabled nginx         # → enabled / disabled / masked
systemctl is-failed nginx

systemctl list-units --type=service              # running/loaded services
systemctl list-units --type=service --state=failed
systemctl --failed                               # short version
systemctl list-unit-files --type=service         # every installed service + enabled state
```

**Reading `systemctl status`:**

```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-14 09:00:03 IST; 1 day ago
   Main PID: 1020 (nginx)
      Tasks: 3 (limit: 9387)
     Memory: 6.1M
        CPU: 1.204s
     CGroup: /system.slice/nginx.service
             ├─1020 "nginx: master process /usr/sbin/nginx"
             └─1021 "nginx: worker process"

Dec 14 09:00:03 web01 systemd[1]: Started nginx.service - A high performance web server.
```

| Line | Tells you |
|---|---|
| `Loaded` | Where the unit file is, and whether it's **enabled** at boot |
| `Active` | **Current** state: `active (running)`, `inactive (dead)`, `failed`, `activating` |
| `Main PID` / `CGroup` | Its processes |
| Bottom lines | The **last few log lines**, often showing the exact error |

### Common Pitfalls

- **`restart` when `reload` would do:** restarting drops active connections. Prefer `reload` for config changes (after validating the config, e.g. `nginx -t`).
- **`status` truncates long lines.** Add `-l` or `--no-pager -l` to see them in full.
- **Service names differ by distro:** `ssh` vs `sshd`, `cron` vs `crond`, `apache2` vs `httpd`.

### Quick Summary

- `start` · `stop` · `restart` · `reload` · `status`
- `--failed` to see what's broken.

---

## 4. Start vs Enable

### Core Concept

This is the #1 systemd confusion:

| Command | Effect | Survives reboot? |
|---|---|---|
| `systemctl start X` | Runs it **now** | ❌ No: it won't start at the next boot |
| `systemctl enable X` | Starts it **at boot** | ✅ Yes, but it doesn't start it now |
| **`systemctl enable --now X`** | **Both** | ✅ **Usually what you want** |
| `systemctl disable --now X` | Stop now + don't start at boot | |
| `systemctl mask X` | **Block** it from being started at all, even manually or as a dependency | Undo with `unmask` |

### How It Works

`enable` creates a **symlink** from the target's `.wants/` directory to the unit file. That's how systemd knows to start it when it reaches that target at boot:

```bash
sudo systemctl enable nginx
```

```text
Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /lib/systemd/system/nginx.service.
```

### Common Pitfalls

- **"It worked until the server rebooted."** It was started but never enabled. Check with `systemctl is-enabled`.
- **Masking a needed service by accident:** `systemctl start` then fails with `Unit is masked`. Run `systemctl unmask X`.

### Quick Summary

- **`enable --now`** for new services. `start` alone doesn't survive a reboot.

---

## 5. Writing Your Own Service

### Core Concept

Any long-running program (a Node/Python/Java app, a worker, an agent) should run as a **systemd service**, not with `nohup` or in a tmux window. systemd gives it auto-start at boot, restart on crash, logging and a dedicated user.

### How It Works: Anatomy of a Unit File

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Python API
# Start after the network is up
After=network-online.target
Wants=network-online.target

[Service]
# simple = the process in ExecStart IS the service
Type=simple
# Never run as root (see 03-user-group-management.md)
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
# KEY=value lines; keeps secrets out of the unit file
EnvironmentFile=/etc/myapp/myapp.env
ExecStart=/opt/myapp/venv/bin/python /opt/myapp/app.py
# Restart if it crashes, waiting 5 s between attempts
Restart=on-failure
RestartSec=5

[Install]
# "enable" hooks it into normal boot
WantedBy=multi-user.target
```

> ⚠️ systemd unit files **don't support comments at the end of a line**. `Type=simple  # comment` makes the comment part of the value. Put comments on their own line, starting with `#`.

| Section | Key | Meaning |
|---|---|---|
| `[Unit]` | `Description`, `After`, `Wants`, `Requires` | What it is and its **ordering/dependencies** |
| `[Service]` | `ExecStart` | The command (**absolute path required**) |
| | `User` / `Group` | Who it runs as |
| | `WorkingDirectory` | Its current directory (relative paths resolve from here) |
| | `Environment=` / `EnvironmentFile=` | Variables |
| | `Restart` | `no` · `on-failure` · `always` |
| | `Type` | `simple` (default) · `forking` (old daemons that background themselves) · `oneshot` (run once and exit) · `notify` |
| `[Install]` | `WantedBy` | Which target pulls it in when it's enabled |

### Practical Example: Full Workflow

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin myapp
sudo nano /etc/systemd/system/myapp.service      # paste the unit above
sudo systemctl daemon-reload                      # make systemd re-read unit files
sudo systemctl enable --now myapp
systemctl status myapp
journalctl -u myapp -f                            # watch its output
```

> Anything the app prints to stdout/stderr goes **straight into the journal**. You don't need to redirect to a log file.

**Optional hardening lines** (add them to `[Service]`):

```ini
# Can't gain privileges via SUID binaries
NoNewPrivileges=true
# /usr, /boot and /etc are read-only for this service
ProtectSystem=full
# Its own private /tmp
PrivateTmp=true
```

Check how exposed a service is with `systemd-analyze security myapp`.

### Common Pitfalls

- **Forgetting `daemon-reload`** after editing a unit file. systemd keeps using the old version (and warns `changed on disk`).
- **Relative paths or shell features in `ExecStart`:** `ExecStart` isn't run by a shell, so `cd`, `&&`, `>`, `|` and `~` don't work. Use absolute paths, or wrap the command: `ExecStart=/bin/bash -c '...'`.
- **`Type=simple` with a daemon that forks into the background:** systemd thinks it exited and marks the service failed or restarts it. Run the app in foreground mode, or use `Type=forking` with a `PIDFile=`.
- **`Restart=always` + an instant crash = a restart loop.** systemd gives up after several rapid failures (`start request repeated too quickly`). Fix the bug, then run `systemctl reset-failed myapp`.
- **Missing `[Install]`** → `enable` fails with "no installation config."

### Quick Summary

- Unit in `/etc/systemd/system/NAME.service` → `daemon-reload` → `enable --now` → `status` / `journalctl -u`
- Use `User=`, absolute `ExecStart`, and `Restart=on-failure`.

---

## 6. Overriding a Service Safely: `systemctl edit`

### Core Concept

To change a **package-provided** service (e.g. raise nginx's file limit), don't edit its file under `/lib`. Create a **drop-in override**, which survives package upgrades.

### Practical Example

```bash
sudo systemctl edit nginx
```

This opens an editor for `/etc/systemd/system/nginx.service.d/override.conf`. Add only the lines you want to change:

```ini
[Service]
LimitNOFILE=65535
Restart=on-failure
```

Save, and systemd reloads automatically. Then:

```bash
sudo systemctl restart nginx
systemctl cat nginx            # shows the original + "# /etc/systemd/system/nginx.service.d/override.conf"
```

> **To replace a list setting like `ExecStart`**, clear it first with an empty line, then set the new value:
> ```ini
> [Service]
> ExecStart=
> ExecStart=/usr/sbin/nginx -g 'daemon off;'
> ```

`sudo systemctl edit --full nginx` copies the **whole** unit into `/etc/systemd/system/` (a full override). `sudo systemctl revert nginx` removes all your overrides.

### Quick Summary

- `systemctl edit X` = safe, upgrade-proof changes. `systemctl cat X` = see the result.

---

## 7. Logs with `journalctl`

### Practical Examples

```bash
journalctl -u nginx                     # all logs for one service
journalctl -u nginx -f                  # follow live
journalctl -u nginx -n 50 --no-pager    # last 50 lines
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx --since today -p err   # only errors
journalctl -b                           # since the current boot
journalctl -b -1 -p err                 # errors from the PREVIOUS boot (after a crash)
journalctl -xe                          # recent entries, with explanations
journalctl --disk-usage                 # how much space the journal takes
sudo journalctl --vacuum-time=14d       # delete entries older than 14 days
```

(More flags in [grep, find & Logs → journalctl](04-grep-find-logs.md#modern-systems-journalctl).)

### Common Pitfalls

- **Logs disappear after a reboot:** on some systems the journal is stored only in memory. Make it persistent with `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald` (or set `Storage=persistent` in `/etc/systemd/journald.conf`).
- **No output without `sudo`:** normal users only see their own logs unless they're in the `adm` or `systemd-journal` group.

### Quick Summary

- `journalctl -u SERVICE -f` · `--since` · `-p err` · `-b -1`

---

## 8. systemd Timers (the cron Alternative)

### Core Concept

A **timer** unit activates a matching **service** unit on a schedule. It does what [cron](05-tar-compression-backups.md#8-cron-scheduled-repeating-jobs) does, plus it logs to the journal, catches up on runs missed while the machine was off (`Persistent=true`), and won't start a second copy while the first is still running.

### Practical Example: Nightly Backup

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Nightly /etc backup

[Service]
Type=oneshot
ExecStart=/opt/scripts/backup.sh
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup.service daily at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer        # enable the TIMER, not the service
systemctl list-timers                           # next/last run times
sudo systemctl start backup.service             # run it once now, to test
journalctl -u backup.service                    # its output
```

| `OnCalendar=` | Meaning |
|---|---|
| `daily` / `hourly` / `weekly` | Shortcuts |
| `*-*-* 02:00:00` | Every day at 02:00 |
| `Mon..Fri 09:00` | Weekdays at 09:00 |
| `*:0/15` | Every 15 minutes |

Check an expression with `systemd-analyze calendar "Mon..Fri 09:00"`.

### Quick Summary

- `.timer` + a `.service` with the same name → `enable --now NAME.timer` → `list-timers`.

---

## 9. Targets & Boot

### Core Concept

A **target** is a named **group of units** that represents a system state, replacing the old "runlevels."

| Target | Meaning | Old runlevel |
|---|---|---|
| `multi-user.target` | Full system, text mode (**servers**) | 3 |
| `graphical.target` | `multi-user` + a desktop | 5 |
| `rescue.target` | Single-user repair mode | 1 |
| `emergency.target` | Bare minimum shell | — |

### Practical Examples

```bash
systemctl get-default                            # → multi-user.target
sudo systemctl set-default multi-user.target     # boot to text mode
systemd-analyze                                  # how long the boot took
systemd-analyze blame | head                     # slowest units at boot
systemctl list-dependencies multi-user.target    # what a target pulls in
```

```bash
sudo systemctl reboot
sudo systemctl poweroff
```

### Quick Summary

- Servers run `multi-user.target`. `systemd-analyze blame` = slow boot culprits.

---

## 10. Debugging a Failed Service

### How It Works

```mermaid
flowchart TD
    A["systemctl status X<br/>shows failed"] --> B["journalctl -u X -n 50 --no-pager"]
    B --> C{"What does the error say?"}
    C -->|"config error"| D["Validate config<br/>nginx -t, sshd -t"]
    C -->|"permission denied"| E["Check User=, file owners,<br/>namei -l, SELinux"]
    C -->|"address in use"| F["ss -tulnp / lsof -i :PORT"]
    C -->|"exec format / not found"| G["Check ExecStart path,<br/>chmod +x, shebang"]
    D --> H["Fix → daemon-reload if unit changed<br/>→ restart → status"]
    E --> H
    F --> H
    G --> H
```

### Practical Example

```bash
systemctl status myapp
```

```text
× myapp.service - My Python API
     Active: failed (Result: exit-code) since Tue 2026-12-15 10:02:11 IST; 4s ago
    Process: 5120 ExecStart=/opt/myapp/venv/bin/python /opt/myapp/app.py (code=exited, status=1/FAILURE)
```

```bash
journalctl -u myapp -n 20 --no-pager
```

```text
myapp[5120]: PermissionError: [Errno 13] Permission denied: '/var/log/myapp/app.log'
```

The fix is in [File Permissions](02-file-permissions.md): `sudo chown myapp:myapp /var/log/myapp`, then `sudo systemctl restart myapp`.

**Reproduce exactly what systemd does:**

```bash
sudo -u myapp /opt/myapp/venv/bin/python /opt/myapp/app.py
```

### Common Pitfalls

- **It works when you run it by hand but fails under systemd:** a different **user**, **working directory** and **environment** (systemd doesn't load your `.bashrc`, see [Environment](14-environment-shell-config.md)). Set them explicitly in the unit.
- **Status code `203/EXEC`:** the `ExecStart` binary isn't found or isn't executable.
- **Status code `217/USER`:** the `User=` account doesn't exist.

### Quick Summary

- `status` → `journalctl -u` → fix → `daemon-reload` (if the unit changed) → `restart` → `status`.

---

## 11. Cheat Sheet

| Task | Command |
|---|---|
| Start / stop / restart / reload | `sudo systemctl start\|stop\|restart\|reload NAME` |
| Status | `systemctl status NAME -l --no-pager` |
| Start now + at boot | `sudo systemctl enable --now NAME` |
| Stop now + not at boot | `sudo systemctl disable --now NAME` |
| Block completely | `sudo systemctl mask NAME` (undo: `unmask`) |
| Is it running / enabled? | `systemctl is-active NAME` · `is-enabled NAME` |
| What failed? | `systemctl --failed` |
| After editing unit files | `sudo systemctl daemon-reload` |
| Safe override | `sudo systemctl edit NAME` · view: `systemctl cat NAME` |
| Logs | `journalctl -u NAME -f` · `-n 50` · `--since "1 hour ago"` · `-p err` |
| Timers | `systemctl list-timers` |
| Boot analysis | `systemd-analyze blame` |
| Clear a failure counter | `sudo systemctl reset-failed NAME` |
