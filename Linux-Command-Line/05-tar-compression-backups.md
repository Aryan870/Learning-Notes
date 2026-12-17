# tar, Compression, Backups & Job Automation

> **Backups · cron · at. Never lose data, and never do the same manual work twice.**
>
> Previous: [grep, find & Logs](04-grep-find-logs.md) · Next: [Networking Basics](06-networking-basics.md)

> 🧠 **DevOps mindset:** **bundle** with `tar`. **Compress** for speed. **Automate** with `cron`. **Restore fast** when things break. Manual work is the failure mode.

Every DevOps engineer must know:

- how to **bundle** files
- how to **compress** data
- how to **restore fast** when things break
- how to **schedule** it all so nobody has to remember

## Table of Contents

1. [What Is an Archive?](#1-what-is-an-archive)
2. [`tar` Command Basics](#2-tar-command-basics)
3. [Compression Formats: When to Use Which](#3-compression-formats-when-to-use-which)
4. [Creating Archives](#4-creating-archives)
5. [Inspecting & Extracting Archives](#5-inspecting--extracting-archives)
6. [Backup Strategy: What to Back Up](#6-backup-strategy-what-to-back-up)
7. [Job Automation: `cron` vs `at`](#7-job-automation-cron-vs-at)
8. [`cron`: Scheduled Repeating Jobs](#8-cron-scheduled-repeating-jobs)
9. [`at`: One-Time Scheduled Jobs](#9-at-one-time-scheduled-jobs)
10. [Quick Reference Cheat Sheet](#10-quick-reference-cheat-sheet)

---

## 1. What Is an Archive?

### Core Concept

**Archiving** = combining **multiple files/directories into one file**.

Used for:

- **Backups**
- **Deployments**
- **Transfers**
- **CI/CD artifacts**

Linux uses **`tar`** (**T**ape **AR**chive). It got that name because it was originally built to write backups onto magnetic tape.

### How It Works

**Archiving** and **compression** are **two different jobs**, and `tar` can do both in one step:

```mermaid
flowchart LR
    A["Many files<br/>/etc/nginx/..."] -->|"archive (tar)"| B["One file<br/>backup.tar<br/>same total size"]
    B -->|"compress (gzip / bzip2 / xz)"| C["One smaller file<br/>backup.tar.gz"]
```

Analogy: **archiving** is putting all your clothes into **one suitcase**. **Compression** is **vacuum-sealing** the suitcase so it takes up less space.

> **Note:** *Added.* Why bundle before compressing? Tools like `gzip` only compress **one file** at a time, and they don't store directory structure, ownership or permissions. `tar` keeps **paths, permissions, owners and timestamps**, and then hands one stream to the compressor. That's why `.tar.gz` (also written `.tgz`) is the standard Linux package format.

### Quick Summary

- **Archive** = many files → one file (`tar`).
- **Compress** = make it smaller (`gzip`, `bzip2`, `xz`, `zstd`).
- `.tar.gz` = both.

---

## 2. `tar` Command Basics

### Core Concept

**`tar`** is the standard Linux tool for bundling files into a single archive, **with or without compression**. Nearly every backup, deployment package and CI artifact uses it.

### How It Works

```bash
# Syntax
tar <options> <archive_name> <files>
tar [options] archive_name.tar[.gz] source_path(s)
```

Think of the options as **one action + modifiers**:

- **Action** (pick one): `c` create · `x` extract · `t` list
- **Modifiers**: `v` verbose · `f` file name · `z`/`j`/`J` compression · `C` target directory

### Common Options (YOU MUST REMEMBER)

| Flag | Name | Purpose | Example |
|---|---|---|---|
| `-c` | **create** | Create a new archive | `tar -cf backup.tar /etc` |
| `-x` | **extract** | Extract an archive | `tar -xf backup.tar` |
| `-v` | **verbose** | Print files as they're processed | `tar -cvf ...` (always useful) |
| `-f` | **file** | Specify the archive filename (**REQUIRED**) | `tar -cf backup.tar ...` |
| `-t` | **list** | List archive contents **without extracting** | `tar -tvf backup.tar.gz` |
| `-z` | **gzip** | Compress / decompress with gzip (`.gz`) | `tar -czf backup.tar.gz /etc` |
| `-j` | **bzip2** | Compress / decompress with bzip2 (`.bz2`) | `tar -cjf backup.tar.bz2 /var` |
| `-J` | **xz** | Compress / decompress with xz (`.xz`) | `tar -cJf backup.tar.xz /home` |
| `-C` | **directory** (destination) | Extract into a specific directory | `tar -xzf file.tar.gz -C /restore` |
| `--exclude` | **exclude** | Skip files matching a pattern | `--exclude='*.log'` |

> **Note:** *Added.* Memory aid: **c**reate **z**e **v**erbose **f**ile → `czvf`; e**x**tract **z**e **v**erbose **f**ile → `xzvf`.
>
> Other useful flags:
>
> | Flag | Effect |
> |---|---|
> | `-p` | Preserve permissions on extract (the default when running as root) |
> | `--strip-components=N` | Drop the first N directory levels from paths when extracting |
> | `-r` | **Append** files to an existing *uncompressed* `.tar` |
> | `-W` / `--verify` | Verify an *uncompressed* archive after writing it |
> | `--zstd` | Use zstd compression |
> | `-a` | **Auto**-pick the compression from the file extension (`tar -caf x.tar.xz dir/`) |

### Common Pitfalls

- **`f` must be followed by the filename.** Because of that, keep `f` **last** in a group of flags: `tar -czvf backup.tar.gz dir` ✅. `tar -cfzv backup.tar.gz dir` ❌ creates an archive literally named `zv`.
- **Archive name and source swapped:** `tar -czvf /etc backup.tar.gz` tries to write the archive *into* `/etc`. The archive name always comes **right after `f`**.

### Quick Summary

- One action: `c` / `x` / `t`. Then modifiers: `v`, `z`/`j`/`J`, and **`f` last**.
- `tar -czvf OUT.tar.gz SRC` · `tar -xzvf IN.tar.gz -C DEST` · `tar -tvf IN.tar.gz`

---

## 3. Compression Formats: When to Use Which

### Core Concept

Compression **reduces file size at the cost of CPU time**. Choosing the wrong algorithm for the context wastes time or disk space.

### How It Works

Compressors find repeated patterns and store them once. Text (logs, configs) compresses very well, often to 10–20% of its original size. Already-compressed data (JPEGs, videos, `.gz` files) barely shrinks at all.

| Format | Extension | Flag | Speed | Best For |
|---|---|---|---|---|
| **none** (tar) | `.tar` | (none) | Fastest | Transferring over a fast LAN: no CPU overhead, any size |
| **gzip** | `.tar.gz` / `.tgz` | `-z` | Fast | ✅ **Most common.** Good balance of speed and ratio. CI/CD artifacts, logs |
| **bzip2** | `.tar.bz2` | `-j` | Medium | Better compression than gzip, but slower. Rarely preferred today |
| **xz** | `.tar.xz` | `-J` | Slowest | **Best ratio** (max compression). Long-term cold storage, large infrequent archives |
| **zstd** | `.tar.zst` | `--zstd` | Very fast | **Modern choice**: near-gzip speed with near-xz compression. Growing adoption |

> **Note:** *Added.* Compressing **single files** without `tar`:
>
> | Compress | Decompress | View without extracting | Notes |
> |---|---|---|---|
> | `gzip file` | `gunzip file.gz` | `zcat`, `zless`, `zgrep` | **Replaces** the original file (`-k` keeps it) |
> | `bzip2 file` | `bunzip2 file.bz2` | `bzcat` | |
> | `xz file` | `unxz file.xz` | `xzcat` | `xz -T0` uses all CPU cores |
> | `zip -r out.zip dir/` | `unzip out.zip` | `unzip -l out.zip` | For sharing with Windows users. May need installing |
>
> `--zstd` needs GNU tar 1.31 or newer and the `zstd` package.

### Practical Example

```bash
du -sh /var/log/nginx               # 120M   original size
tar -czf logs.tar.gz /var/log/nginx
tar -cJf logs.tar.xz /var/log/nginx
ls -lh logs.tar.*
```

```text
-rw-r--r-- 1 root root 9.8M Dec 14 11:40 logs.tar.gz
-rw-r--r-- 1 root root 6.1M Dec 14 11:41 logs.tar.xz
```

(Exact sizes depend on the data. The pattern **xz < gzip < original** is typical for text.)

### Common Pitfalls

- **Using xz for quick, frequent jobs:** it can be 5–10× slower than gzip. That's fine for a monthly archive, painful for a 5-minute CI step.
- **Compressing already-compressed data** (images, videos, `.gz` files) wastes CPU for almost no gain.
- **A mismatched extension:** naming a gzip archive `.tar.xz` confuses people and tools. Use the extension that matches the flag.

### Quick Summary

- **gzip (`-z`)** = default · **xz (`-J`)** = smallest/slowest · **zstd** = fast and small · **bzip2 (`-j`)** = legacy.

---

## 4. Creating Archives

### Practical Examples

```bash
# 📦 Plain tar (no compression): fastest, use on fast networks
tar -cvf backup.tar /etc/nginx

# 📦 gzip compressed (.tar.gz): the standard production choice
tar -czvf nginx_backup.tar.gz /etc/nginx

# 📦 bzip2 compressed (.tar.bz2): better ratio, slower
tar -cjvf backup.tar.bz2 /var/log
tar -cjvf logs_backup.tar.bz2 /var/log

# 📦 xz compressed (.tar.xz): max compression, slowest (long-term storage)
tar -cJvf backup.tar.xz /home
tar -cJvf home_backup.tar.xz /home

# Multiple sources in one archive
tar -czvf full_backup.tar.gz /etc /var/lib /opt

# Exclude directories or patterns (put --exclude BEFORE the source paths)
tar -czvf app_backup.tar.gz --exclude='*.log' --exclude='var/www/cache' /var/www

# Timestamped backup filename (essential for daily rotation)
tar -czvf backup_$(date +%F).tar.gz /etc
# Creates: backup_2026-12-14.tar.gz
```

Sample output:

```text
tar: Removing leading `/' from member names
/etc/nginx/
/etc/nginx/nginx.conf
/etc/nginx/sites-enabled/
/etc/nginx/sites-enabled/default
```

> **Note:** *Added.* **What `Removing leading '/' from member names` means:** tar stores **relative** paths (`etc/nginx/nginx.conf`, not `/etc/nginx/nginx.conf`) on purpose. That way an archive can never accidentally overwrite system files when it's extracted somewhere else. It's a safety feature, not an error. It's also why extraction is relative to your current directory (see [Section 5](#5-inspecting--extracting-archives)).

> **Note:** *Correction.* These notes originally placed `--exclude` **after** the source path and used `--exclude='/var/www/cache'`. Two problems:
> 1. Newer GNU tar versions warn that options placed after the file arguments **have no effect**. Put `--exclude` **before** the paths.
> 2. Because tar strips the leading `/`, a pattern starting with `/` may not match. Use `var/www/cache` (or just `cache` to exclude every directory with that name).

**Using `-C` while creating:** archive *contents* without the full path above them:

```bash
tar -czvf site.tar.gz -C /var/www html     # stores "html/...", not "var/www/html/..."
```

### Common Pitfalls

- **Writing the archive inside the directory you're archiving:** `tar -czf /etc/backup.tar.gz /etc` tries to archive itself (`file changed as we read it`). Write archives somewhere else (e.g. `/backup`).
- **Backing up live databases with tar:** copying `/var/lib/mysql` while MySQL is running can produce a **corrupt, inconsistent** backup. Use the database's own dump tool (`mysqldump`, `pg_dump`) or stop the service first.
- **Running as a normal user:** tar silently skips files it can't read (`Permission denied` in the output). Use `sudo` for system backups.

### Quick Summary

- `tar -czvf NAME_$(date +%F).tar.gz SRC1 SRC2`
- `--exclude` goes **before** the sources, with patterns that don't start with `/`.
- Don't tar a live database's files.

---

## 5. Inspecting & Extracting Archives

### Core Concept

**List (`-t`) first, then extract (`-x`).** Listing is a **safe check**: it shows exactly what's inside and where it would land, without touching your filesystem.

### How It Works

> **⚠️ Critical: tar extracts relative paths by default.**
> - `tar -xzvf backup.tar.gz` extracts **relative to the current directory**. If the archive contains `etc/nginx/nginx.conf`, it extracts to **`./etc/nginx/nginx.conf`**, not to `/etc/nginx/`.
> - That's a good thing: you can't overwrite live configs by accident.

**Safe restore workflow:**

```mermaid
flowchart LR
    A["1 List contents<br/>tar -tvf"] --> B["2 Extract to a temp dir<br/>-C /tmp/restore/"]
    B --> C["3 Verify contents<br/>ls, diff, cat"]
    C --> D["4 Move or copy to the<br/>final location"]
```

### Practical Examples

**Inspect before extracting:**

```bash
# ALWAYS list contents before extracting: verify it's what you expect
tar -tvf backup.tar.gz
```

```text
drwxr-xr-x root/root        0 2026-01-14 10:00 etc/nginx/
-rw-r--r-- root/root     1234 2026-01-14 09:55 etc/nginx/nginx.conf
```

```bash
# Check for a specific file inside the archive
tar -tvf backup.tar.gz | grep nginx.conf
```

**Extract:**

```bash
tar -xvf backup.tar                                 # extract in the current directory
tar -xzvf backup.tar.gz                             # extract a gzip archive
tar -xzvf nginx_backup.tar.gz
tar -xjvf logs_backup.tar.bz2                       # extract a bzip2 archive
tar -xJvf home_backup.tar.xz                        # extract an xz archive

# Extract to a specific location (MOST IMPORTANT for restores)
tar -xzvf backup.tar.gz -C /restore
tar -xzvf nginx_backup.tar.gz -C /restore/

# Extract a SINGLE file from an archive (use the path exactly as tar -t shows it)
tar -xzvf backup.tar.gz etc/nginx/nginx.conf

# Remove leading path levels while extracting
tar -xzvf backup.tar.gz --strip-components=1
# "etc/nginx/nginx.conf" → "nginx/nginx.conf"
```

**Full safe restore:**

```bash
mkdir -p /tmp/restore
tar -tzvf backup.tar.gz | head                      # 1. list
tar -xzvf backup.tar.gz -C /tmp/restore/            # 2. extract to temp
diff -r /tmp/restore/etc/nginx /etc/nginx           # 3. compare with the live config
sudo cp -a /tmp/restore/etc/nginx/nginx.conf /etc/nginx/   # 4. put back what you need
sudo nginx -t && sudo systemctl reload nginx
```

> **Note:** *Added.* Modern GNU tar **detects the compression automatically when extracting**, so `tar -xf backup.tar.gz` works without `z`/`j`/`J`. You still need the flag when **creating**.

### Common Pitfalls

- **The `-C` directory must already exist.** Create it with `mkdir -p` first.
- **Extracting archives from unknown sources as root:** a crafted archive can overwrite files or set odd ownership. List it first, and extract into an empty temporary directory.
- **"Tarbombs":** some archives contain hundreds of files with **no top-level folder** and spill them all over your current directory. Run `tar -tf | head` first to check.
- **Ownership on restore:** as root, tar restores the original owners **by name**. If UIDs differ between servers, add `--numeric-owner`.

### Quick Summary

- `tar -tvf` → `tar -xzvf ... -C /tmp/restore/` → verify → copy into place
- Extraction is **relative**, and `-C` picks the destination.
- Extract a single file using the path **as listed** (no leading `/`).

---

## 6. Backup Strategy: What to Back Up

### Core Concept

> **A backup that isn't tested is not a backup. A backup without a restore plan is also not a backup.**

A good backup includes **config (`/etc`), app data (`/var/lib`), logs (`/var/log`) and scripts (`/opt`, `/usr/local`)**.

### How It Works

| Directory | Contains | Priority & Notes |
|---|---|---|
| `/etc` | **All system configs** | 🔴 **Critical**: service configs, passwd, sudoers, sshd_config |
| `/var/lib` | **App runtime data** | 🔴 **Critical**: databases, Docker volumes, app state |
| `/var/spool/cron` | **Cron job definitions** | 🔴 **Critical**: losing this loses all scheduled automation |
| `/var/log` | **Log files** | 🟡 Important: for audits and post-incident analysis |
| `/opt` | **Third-party apps** | 🟡 Important: vendor software with custom configs |
| `/home` | **User files & scripts** | 🟡 Important: CI/CD scripts, SSH keys, dotfiles |
| `/usr/local` | **Manually installed tools** | 🟢 Useful: compiled or custom-installed binaries |

(This lines up with the [FHS static/variable split](01-file-system.md#6-static-vs-variable--shareable-vs-non-shareable): back up **variable + non-shareable** data. Static content can be reinstalled from packages.)

> **Note:** *Added.* **The 3-2-1 rule:** keep **3** copies of your data, on **2** different types of storage, with **1** copy **off-site** (another server, cloud storage like S3, a different region). A backup stored on the same disk as the data dies along with that disk.

> **Note:** *Added.* On Debian/Ubuntu, user crontabs live in `/var/spool/cron/crontabs/`. On RHEL they're in `/var/spool/cron/`. System-wide jobs live in `/etc/crontab` and `/etc/cron.d/`, which an `/etc` backup already covers.

### Practical Examples

```bash
# Daily backup example
tar -czvf daily_backup_$(date +%F).tar.gz /etc /var/lib

# Daily backup of critical dirs with a date stamp
tar -czvf /backup/daily_$(date +%F).tar.gz /etc /var/lib /opt

# Verify the backup was created and has a sensible size
ls -lh /backup/daily_$(date +%F).tar.gz

# Test-restore to a temp location (DO THIS REGULARLY)
mkdir -p /tmp/restore-test
tar -xzvf /backup/daily_$(date +%F).tar.gz -C /tmp/restore-test/
ls /tmp/restore-test/etc/            # verify the contents look correct

# Backup to a remote server over SSH (no intermediate file)
tar -czvf - /etc | ssh user@backup-server 'cat > /backups/etc_$(date +%F).tar.gz'
```

> **Note:** *Added.* In the remote example, **`-f -`** means "write the archive to **stdout**" instead of a file. The pipe carries it over SSH, and `cat >` writes it on the other side. Nothing is stored locally, which is useful when the local disk is nearly full.
>
> A quick way to check that an archive isn't corrupted: `gzip -t backup.tar.gz && echo OK` (or `tar -tzf backup.tar.gz > /dev/null`).

### Common Pitfalls

- **Never testing restores.** Many teams discover their backups are empty or corrupt only during an outage.
- **No rotation:** daily backups fill the disk. Delete old ones automatically (see the cron example `find /backup -name '*.tar.gz' -mtime +30 -delete` in [Section 8](#8-cron-scheduled-repeating-jobs)).
- **Backups readable by everyone:** an `/etc` backup contains `/etc/shadow` and private keys. Store backups with `chmod 600` / `700`.

### Quick Summary

- Back up `/etc`, `/var/lib`, `/var/spool/cron` (critical) + `/var/log`, `/opt`, `/home`, `/usr/local`.
- Date-stamp → verify → **test-restore** → rotate → keep a copy **off-site**.

---

## 7. Job Automation: `cron` vs `at`

### Core Concept

> Manually running commands ❌ → **Scheduled jobs** ✅

| Tool | Purpose |
|---|---|
| **`at`** | **One-time** job |
| **`cron`** | **Repeated** job |

| ✅ Use `at` when... | ✅ Use `cron` when... |
|---|---|
| A task needs to run **exactly once** at a future time | A task must **repeat on a schedule** (daily, weekly, etc.) |
| Taking a pre-deploy backup before a risky change | Ongoing log cleanup or log rotation |
| Delaying a service restart after a config change | Running regular health checks and monitoring scripts |
| Running a one-time data migration at low-traffic hours | Running recurring backup jobs |
| Testing a scheduled behavior before committing it to cron | Any automation that must survive reboots and run forever |

> **Note:** *Added.* On systemd distros, **systemd timers** are a modern alternative to cron, with built-in logging (`journalctl`), dependency handling and catch-up of missed runs. List them with `systemctl list-timers`. cron is still everywhere and is the one to learn first.

---

## 8. `cron`: Scheduled Repeating Jobs

### Core Concept

**cron** is the **heart of DevOps automation** ❤️ and the backbone of Linux automation. Every repeating task (backups, cleanups, health checks, reports) should run via cron.

A background service (**`cron`** / **`crond`**) wakes up **every minute**, checks every **crontab** (cron table), and runs any job whose schedule matches the current time.

### How It Works

```text
# ┌─────────────── minute        (0–59)
# │ ┌───────────── hour          (0–23)
# │ │ ┌─────────── day of month  (1–31)
# │ │ │ ┌───────── month         (1–12)
# │ │ │ │ ┌─────── day of week   (0–7, 0 and 7 = Sunday)
# │ │ │ │ │
  * * * * * /path/to/command --args >> /var/log/job.log 2>&1
```

Reading order from left to right: **minute → hour → day → month → day of week**.

**Special characters:**

| Symbol | Meaning | Example |
|---|---|---|
| `*` | **Any / every** value | `*` in hour = every hour |
| `,` | **List** of values | `1,15,30` in minute = at :01, :15, :30 |
| `-` | **Range** of values | `1-5` in day of week = Mon to Fri |
| `/` | **Step** / interval | `*/15` in minute = every 15 minutes |
| `@reboot` | Run **once at startup** | `@reboot /opt/scripts/init.sh` |
| `@daily` | Once per day (midnight) | Same as `0 0 * * *` |
| `@weekly` | Once per week | Same as `0 0 * * 0` |
| `@monthly` | Once per month | Same as `0 0 1 * *` |

> **Note:** *Added.* Also available: `@hourly` (`0 * * * *`) and `@yearly` (`0 0 1 1 *`). Use **[crontab.guru](https://crontab.guru)** to translate any expression into plain English.

### Practical Examples

**Common cron jobs (real world):**

```bash
# Daily backup at 1 AM
0 1 * * * tar -czvf /backup/etc.tar.gz /etc

# Daily backup of /etc at 1 AM: production version (absolute path, escaped %, logging)
0 1 * * * /usr/bin/tar -czvf /backup/etc_$(date +\%F).tar.gz /etc >> /var/log/backup.log 2>&1

# Delete backups older than 30 days
0 3 * * * /usr/bin/find /backup -name '*.tar.gz' -mtime +30 -delete

# Restart nginx every night at midnight (if needed)
0 0 * * * systemctl restart nginx
0 0 * * * /usr/bin/systemctl restart nginx

# Run a script every 15 minutes
*/15 * * * * /opt/scripts/healthcheck.sh >> /var/log/healthcheck.log 2>&1

# Weekdays only, at 9 AM
0 9 * * 1-5 /opt/scripts/morning-report.sh

# First day of every month
0 6 1 * * /opt/scripts/monthly-cleanup.sh

# Run on reboot (e.g. start a custom daemon)
@reboot /opt/myapp/start.sh >> /var/log/myapp-start.log 2>&1
```

**Managing crontabs:**

```bash
crontab -e                 # edit YOUR cron jobs (opens $EDITOR)
crontab -l                 # list (view) your current cron jobs
crontab -r                 # ⚠️ remove ALL your cron jobs (no confirmation!)
crontab -u aryan -e        # edit another user's crontab (root only)
crontab -u aryan -l        # list another user's crontab
```

```bash
crontab -l
```

```text
# m h  dom mon dow   command
0 2 * * * /usr/bin/tar -czf /backup/etc_$(date +\%F).tar.gz /etc >> /var/log/backup.log 2>&1
```

**System-wide cron (root-managed):**

```bash
cat /etc/crontab           # system crontab (has an extra USER field)
ls /etc/cron.d/            # drop-in cron files for services (same format as /etc/crontab)
ls /etc/cron.daily/        # scripts run daily (by anacron / run-parts)
ls /etc/cron.hourly/       # scripts run hourly
```

> **Note:** *Added.* **User crontab vs system crontab format:**
>
> ```text
> # crontab -e (user crontab): 5 time fields + command
> 0 2 * * * /opt/scripts/backup.sh
>
> # /etc/crontab and /etc/cron.d/*: 5 time fields + USER + command
> 0 2 * * * root /opt/scripts/backup.sh
> ```
>
> Putting a username in a personal crontab (or leaving it out in `/etc/cron.d/`) is a classic reason a job never runs. Scripts dropped into `/etc/cron.daily/` must be executable and, on Debian, **must not have a `.` in their name** (`backup.sh` is skipped; use `backup`).

**Check that cron is running, and read its logs:**

```bash
systemctl status cron        # Debian/Ubuntu
systemctl status crond       # RHEL/CentOS

grep CRON /var/log/syslog    # Debian/Ubuntu
grep CRON /var/log/cron      # RHEL/CentOS
```

```text
Dec 14 02:00:01 web01 CRON[5521]: (root) CMD (/usr/bin/tar -czf /backup/etc_2026-12-14.tar.gz /etc >> /var/log/backup.log 2>&1)
```

### Production Best Practices & Pitfalls ⚠️

- ✔ **Always use absolute paths.** cron runs with a **minimal `PATH`** (often just `/usr/bin:/bin`). Write `/usr/bin/tar`, not just `tar`. Use `which tar` to find the full path.
- ✔ **Always redirect output to logs.** Without `>> log 2>&1`, cron emails the output to the local user, and on servers with no mail setup, errors are **silently dropped**.
- ✔ **Test the command manually first.** Run your exact command in a shell before putting it in a crontab. Silent cron failures are the hardest to debug.
- ✔ **Don't run heavy jobs too often**, and avoid scheduling them all at the same minute (e.g. everything at `0 0`).
- **`%` in a crontab must be escaped:** `date +%F` becomes `date +\%F` inside a crontab entry. An unescaped `%` is treated as a **newline**, and the command breaks.
- **`crontab -r` has no undo.** Keep a backup: `crontab -l > ~/crontab.bak` before any destructive operation. (`r` sits right next to `e` on the keyboard.)

Production example combining all of these:

```bash
0 2 * * * /usr/bin/tar -czvf /backup/etc.tar.gz /etc >> /var/log/backup.log 2>&1
```

> **Note:** *Added.* More cron gotchas:
> - **`-v` (verbose) in cron jobs** writes every filename into your log each night. That's usually noise, so drop `v` in cron (`tar -czf`).
> - **Day-of-month AND day-of-week:** if *both* fields are set (e.g. `0 0 13 * 5`), cron runs when **either** matches (the 13th **or** any Friday), not only on Friday the 13th.
> - **Time zone:** cron uses the **server's** time zone. Check it with `timedatectl`, since cloud servers are often set to UTC.
> - **Environment:** cron doesn't load `~/.bashrc`. Set variables at the top of the crontab (`PATH=/usr/local/bin:/usr/bin:/bin`, `MAILTO=""`) or inside your script.
> - **Overlapping runs:** if a job takes longer than its interval, copies pile up. Wrap it with `flock`: `*/5 * * * * /usr/bin/flock -n /tmp/job.lock /opt/scripts/job.sh`.

### Quick Summary

- Format: **`m h dom mon dow command`**
- `crontab -e` edit · `-l` list · `-r` delete all (back up first!) · `-u user` for another user
- Absolute paths · `>> log 2>&1` · `\%` · test manually first

---

## 9. `at`: One-Time Scheduled Jobs

### Core Concept

**`at`** schedules a command to run **once** at a specific time. Use it for one-off tasks: a single backup before a risky change, a delayed restart, a timed notification.

### How It Works

You type `at <time>`, enter the commands at the `at>` prompt, and press **Ctrl + D** to save. The **`atd`** service runs the job at that time.

> **Note:** *Added.* `at` often isn't installed by default. Install and start it with `sudo apt install at` (or `sudo dnf install at`), then `sudo systemctl enable --now atd`.

### Practical Examples

```bash
# Schedule a job at 23:30 tonight
at 23:30
at> tar -czvf /backup/etc.tar.gz /etc
at> tar -czvf /backup/pre-deploy.tar.gz /etc /var/lib
at> <Ctrl + D>                     # confirm and save
```

```text
job 3 at Mon Dec 14 23:30:00 2026
```

```bash
# Other time formats
at now + 30 minutes      # 30 minutes from now
at 2am tomorrow          # tomorrow morning
at 14:00 next friday     # next Friday at 2 PM
at midnight              # tonight at midnight

# One-liner (no interactive prompt): handy in scripts
echo "/usr/bin/systemctl restart nginx" | at now + 10 minutes

atq                      # view queued jobs
```

```text
3	Mon Dec 14 23:30:00 2026 a root
```

(Columns: **job ID**, date/time, queue, user.)

```bash
atrm 3                   # remove the job with ID 3 (e.g. atrm 1)
at -c 3                  # show the full command (and environment) for job 3
```

### Common Pitfalls

- **Forgetting Ctrl + D:** the job isn't saved until you press it. Pressing Ctrl + C cancels.
- **Same rules as cron:** use absolute paths, and redirect output (`>> /var/log/x.log 2>&1`), or the results get mailed or lost.
- **Time zone and "tomorrow":** `at 9:00` means the *next* 9:00 on the server's clock. Check with `atq` after scheduling.

### Quick Summary

- `at TIME` → type commands → **Ctrl + D**
- `atq` list · `atrm ID` remove · `at -c ID` inspect

---

## 10. Quick Reference Cheat Sheet

### Mental Model Recap 🧠

| Task | Tool |
|---|---|
| Backup | `tar` |
| Compression | `gzip` / `bzip2` / `xz` (/ `zstd`) |
| Automation | `cron` |
| One-time job | `at` |
| Restore | `tar -x` |

### tar Cheat Sheet

| Create | Extract |
|---|---|
| `tar -cvf file.tar dir/` | `tar -xvf file.tar` |
| `tar -czvf file.tar.gz dir/` | `tar -xzvf file.tar.gz` |
| `tar -cjvf file.tar.bz2 dir/` | `tar -xjvf file.tar.bz2` |
| `tar -cJvf file.tar.xz dir/` | `tar -xJvf file.tar.xz` |
| `tar -tvf file.tar.gz` (list) | `tar -xzvf file.tar.gz -C /dest/` |

### cron Timing Quick Reference

| Schedule | Cron Expression |
|---|---|
| Every minute | `* * * * * command` |
| Every 5 minutes | `*/5 * * * * command` |
| Every hour (on the hour) | `0 * * * * command` |
| Every day at 2 AM | `0 2 * * * command` |
| Every weekday at 9 AM | `0 9 * * 1-5 command` |
| Every Sunday at midnight | `0 0 * * 0 command` |
| First of every month at 6 AM | `0 6 1 * * command` |
| Every 15 minutes, 9 AM–5 PM on weekdays | `*/15 9-17 * * 1-5 command` |
| On system reboot | `@reboot command` |

### Scheduling Commands

| Task | Command |
|---|---|
| Edit / list / back up your crontab | `crontab -e` · `crontab -l` · `crontab -l > ~/crontab.bak` |
| Another user's crontab | `sudo crontab -u aryan -l` |
| Is cron running? | `systemctl status cron` (Debian) · `crond` (RHEL) |
| Did the job run? | `grep CRON /var/log/syslog` · `/var/log/cron` |
| One-time job | `at 23:30` → commands → Ctrl + D |
| List / remove `at` jobs | `atq` · `atrm ID` |
| systemd timers | `systemctl list-timers` |
