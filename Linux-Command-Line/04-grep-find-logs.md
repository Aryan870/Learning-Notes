# grep, find & Logs: The DevOps Debugging Toolkit

> **No Google required.**
>
> Previous: [User & Group Management](03-user-group-management.md) · Next: [tar, Compression & Backups](05-tar-compression-backups.md)

> 🧠 **Production mantra:** if a service is broken in production, you don't Google. You **`grep` + `find` + `tail`** your way to the answer.

## Table of Contents

1. [Logs: Where DevOps Lives](#1-logs-where-devops-lives)
2. [`grep`: Search Text Inside Files](#2-grep-search-text-inside-files)
3. [`grep` with Pipes: Production Power Combos](#3-grep-with-pipes-production-power-combos)
4. [`find`: Locate Files by Any Condition](#4-find-locate-files-by-any-condition)
5. [`head` & `tail`: Reading and Watching Logs](#5-head--tail-reading-and-watching-logs)
6. [Output Redirection: Save & Combine Results](#6-output-redirection-save--combine-results)
7. [Production Debug Scenario: Website Down](#7-production-debug-scenario-website-down)
8. [Cheat Sheets & Debug Checklist](#8-cheat-sheets--debug-checklist)

---

## 1. Logs: Where DevOps Lives

### Core Concept

A **log** is a file where a program writes down what it's doing: when it starts, what requests it handles, and what goes wrong. Every Linux service writes events to logs. Knowing **where those files live and how to read them** is the single most valuable debugging skill in production.

🧠 **Rule:** *no logs = blind debugging.*

### How It Works

Most logs live in **`/var/log`** (see [File System → `/var`](01-file-system.md#72-var-runtime--log-data-)). Services either write their own files there, or send messages to a central logging service (**rsyslog** or the **systemd journal**), which then decides where they're stored.

```mermaid
flowchart LR
    A[nginx] -->|writes directly| N["/var/log/nginx/*.log"]
    B[sshd, sudo, cron, kernel...] --> J[systemd journal]
    J --> R[rsyslog]
    R --> S["/var/log/syslog, auth.log, ..."]
    J -->|journalctl| Y[You]
```

| Log File | What It Captures | When To Check |
|---|---|---|
| `/var/log/syslog` | **General system events**: kernel, services, daemons (Debian/Ubuntu) | Anything unexpected, service crashes, boot issues |
| `/var/log/messages` | **Same as syslog** on RHEL/CentOS systems | General system health on Red Hat-based distros |
| `/var/log/auth.log` | **All authentication**: sudo, SSH login, su, PAM | Unauthorized access, sudo abuse, failed logins |
| `/var/log/kern.log` | **Kernel-level** messages: hardware errors, OOM kills | Disk errors, memory pressure, driver failures |
| `/var/log/dmesg` | **Boot-time hardware detection** and the kernel ring buffer | Hardware failure at boot, disk recognition |
| `/var/log/nginx/access.log` | **Every HTTP request** to nginx: IP, method, status, time | Traffic analysis, 404s, diagnosing slowness |
| `/var/log/nginx/error.log` | **nginx errors**: misconfig, upstream failures, timeouts | 502/503 errors, config issues, proxy failures |
| `/var/log/mysql/error.log` | **MySQL** startup, query errors, replication issues | DB connection failures, slow queries, crashes |
| `/var/log/dpkg.log` | **Package install/remove/upgrade history** (Debian/Ubuntu) | After a broken `apt` operation |
| `/var/log/cron` | **Cron job execution** history and errors (RHEL-family) | Silent cron failures: the job ran but did nothing? |

> **Note:** *Added.* Distro differences that cause confusion:
>
> | Purpose | Debian / Ubuntu | RHEL / CentOS / Rocky / Fedora |
> |---|---|---|
> | General system log | `/var/log/syslog` | `/var/log/messages` |
> | Authentication | `/var/log/auth.log` | `/var/log/secure` |
> | Cron | inside `/var/log/syslog` (`grep CRON`) | `/var/log/cron` |
> | Package history | `/var/log/dpkg.log`, `/var/log/apt/history.log` | `/var/log/dnf.log` |
>
> `/var/log/dmesg` isn't present on every system. The `dmesg` command (often needs `sudo`) or `journalctl -k` always shows the kernel messages.

### Modern Systems: `journalctl`

**systemd-based distros** log to the **journal**, not just to `/var/log` files. `journalctl` reads it.

```bash
journalctl -xe                              # most recent events with explanations (after a failure)
journalctl -u nginx --since '10 min ago'    # filter by service and time window
journalctl -f                               # live stream of all entries (like tail -f syslog)
```

> **Note:** *Added.* More `journalctl` flags you'll use constantly:
>
> | Flag | Effect |
> |---|---|
> | `-u nginx` | Only one **unit** (service) |
> | `-f` | **Follow** live |
> | `-n 100` | Last 100 lines |
> | `-p err` | Only priority **error** and worse (`emerg`, `alert`, `crit`, `err`) |
> | `-b` / `-b -1` | This **boot** / the previous boot (great after a crash-reboot) |
> | `-k` | **Kernel** messages only (like `dmesg`) |
> | `--since "2026-12-14 09:00" --until "10:00"` | A time window |
> | `--no-pager` | Print directly (useful in scripts and pipes) |

### Common Pitfalls

- **Reading logs without `sudo`:** many logs (`auth.log`, `secure`, `kern.log`) are readable only by root or the `adm` group. Empty output may just mean "permission denied."
- **Rotated logs:** **logrotate** periodically renames logs (`syslog.1`, `syslog.2.gz`, ...) to stop them growing forever. Yesterday's error may be in `syslog.1`. Use **`zgrep`**/**`zcat`** for the compressed ones.
- **App logs aren't always in `/var/log`:** check the app's config, `/opt/<app>/logs`, or `journalctl -u <app>`. Containers log to stdout (`docker logs <container>`).

### Quick Summary

- Logs live in **`/var/log`**, plus the **journal** (`journalctl`).
- `syslog` (Debian) = `messages` (RHEL). `auth.log` = `secure`.
- `journalctl -u SERVICE -f` is the modern `tail -f`.

---

## 2. `grep`: Search Text Inside Files

### Core Concept

**`grep`** = **search text inside files**. It prints every line that matches a **pattern**. It's your **#1 debug command**: the fastest path from a symptom to the exact line in a log or config file that caused it.

(The name comes from an old editor command, `g/re/p`: **g**lobally search for a **r**egular **e**xpression and **p**rint matching lines.)

### How It Works

```bash
# Syntax
grep [options] 'pattern' file(s)

# Grep piped output
command | grep 'pattern'
```

`grep` reads its input **line by line**. For each line that contains the pattern, it prints the line. Lines that don't match are skipped.

The **pattern** is a **regular expression (regex)**, a mini-language for describing text:

> **Note:** *Added.* The regex characters you'll need most:
>
> | Symbol | Meaning | Example | Matches |
> |---|---|---|---|
> | `.` | Any single character | `h.t` | hat, hot, h9t |
> | `*` | Previous item zero or more times | `ab*c` | ac, abc, abbbc |
> | `^` | Start of line | `^root` | lines starting with "root" |
> | `$` | End of line | `bash$` | lines ending with "bash" |
> | `[abc]` | Any one of these characters | `[Ee]rror` | Error, error |
> | `[0-9]` | A range | `5[0-9][0-9]` | 500–599 |
> | `\|` (needs `-E`) | OR | `grep -E 'error\|fail'` | either word |
> | `\.` | A literal dot | `192\.168` | "192.168" exactly |
>
> **Always quote patterns** (single quotes are safest) so the shell doesn't interpret `*`, `$`, `|` or spaces before `grep` sees them.

### Practical Examples: Most-Used grep Patterns (Real World)

```bash
grep error /var/log/syslog           # 🔍 search a word in a file
grep -i error /var/log/syslog        # 🔍 case-insensitive search
grep -r "listen" /etc                # 🔍 search recursively (VERY IMPORTANT)
grep -v root /etc/passwd             # 🔍 invert match: everything EXCEPT lines with "root"
grep -n error app.log                # 🔍 show line numbers
grep -l error /var/log/*             # 🔍 show only file names
grep -L error /var/log/*             # 🔍 files NOT containing the string
```

Sample output of `grep -n`:

```bash
grep -n 'timeout' /etc/nginx/nginx.conf
```

```text
14:    keepalive_timeout 65;
27:    proxy_read_timeout 300;
```

### Essential Flags

| Flag | Meaning | Example | Why You Use It |
|---|---|---|---|
| `-i` | **Case-insensitive** | `grep -i 'error' /var/log/syslog` | Matches ERROR, Error, error, eRrOr. Never miss a case variant |
| `-r` | **Recursive** search | `grep -r 'listen 80' /etc/nginx/` | Searches every file in a directory tree. Essential for config hunting |
| `-n` | Show **line numbers** | `grep -n 'timeout' /etc/nginx/nginx.conf` | Go directly to the problem line in vim or nano |
| `-v` | **Invert** match (exclude) | `grep -v 'nologin' /etc/passwd` | Shows human/login accounts by excluding system shells |
| `-l` | File **names only** | `grep -l 'error' /var/log/*` | Just the filenames that contain a match. Useful for audit scans |
| `-L` | Files **WITHOUT** a match | `grep -L 'ssl' /etc/nginx/sites-enabled/*` | Find configs missing required directives |
| `-c` | **Count** matches | `grep -c 'GET /api' /var/log/nginx/access.log` | Count API calls without wading through output |
| `-A` / `-B` / `-C` | **Context** lines | `grep -A 3 -B 3 'segfault' /var/log/syslog` | Show N lines **A**fter, **B**efore, or both (**C**ontext) around the match |
| `-E` | **Extended** regex | `grep -E 'error\|fail\|denied' /var/log/auth.log` | Match multiple patterns in one pass. The most used flag in log analysis |

> **Note:** *Added.* More flags worth knowing:
>
> | Flag | Meaning | Example |
> |---|---|---|
> | `-w` | Match **whole words** only | `grep -w 80` won't match `8080` |
> | `-o` | Print **only the matching part** | `grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log` (extract IPs) |
> | `-h` / `-H` | Hide / show the filename prefix | Useful with `-r` |
> | `--include` / `--exclude` | Limit `-r` to certain files | `grep -r --include='*.conf' listen /etc` |
> | `-F` | **Fixed string**: no regex | `grep -F '[error]' log` (brackets taken literally) |
> | `-q` | **Quiet**: no output, only an exit code | `if grep -q ERROR app.log; then ...` |
> | `-a` | Treat binary files as text | `grep -a pattern file.bin` |

### Common Pitfalls

- **`-c` counts matching *lines*, not total occurrences.** A line with "error" three times counts once. For occurrences, use `grep -o 'error' file | wc -l`.
- **Unquoted patterns:** `grep error log*` is fine, but `grep failed login file` searches for "failed" in the files `login` and `file`. Quote multi-word patterns: `grep 'failed login' file`.
- **Basic vs extended regex:** without `-E`, `|` `+` `?` `()` are literal characters (GNU grep accepts `\|` as OR). `grep 'error|fail'` looks for the literal text "error|fail". Use `-E`.
- **Binary files:** `grep` may print `Binary file matches`. Add `-a` to treat binary as text, or use `strings file | grep pattern`.
- **Permission denied errors:** `grep -r` on `/etc` or `/var` may show many `Permission denied` lines. Suppress them with `grep -r pattern /etc 2>/dev/null` (or run with `sudo` if you need those files).

### Quick Summary

- `grep [options] 'pattern' file`, or `command | grep 'pattern'`
- Top flags: **`-i -r -n -v -l -L -c -C -E`** (+ `-w`, `-o`)
- Quote patterns. Use `-E` for OR (`'a|b'`).

---

## 3. `grep` with Pipes: Production Power Combos

### Core Concept

The **pipe** (`|`) sends one command's output straight into the next command's input. `grep` becomes a **filter** for anything: process lists, port lists, logs.

🧠 **Mental model:** *command output → grep → insight.*

### How It Works

```mermaid
flowchart LR
    A["grep '404' access.log"] -->|lines| B["awk '{print $1}'"]
    B -->|IPs| C[sort]
    C --> D["uniq -c"]
    D -->|"count + IP"| E["sort -rn"]
    E --> F[head]
```

Each command does one small job, and the pipe chains them into an analysis pipeline.

### Practical Examples

```bash
# Is nginx running?
ps aux | grep nginx

# What's using port 80?
netstat -tulnp | grep 80             # quick version (also matches 8080; see pitfalls)
netstat -tulnp | grep ':80'          # more precise
ss -tulnp | grep ':80'               # modern equivalent

# All failed SSH attempts, excluding the internal network
grep 'Failed password' /var/log/auth.log | grep -v '192.168'

# Count 5xx errors in nginx
grep ' 5[0-9][0-9] ' /var/log/nginx/access.log | wc -l

# Which IP caused the most 404s?
grep '404' /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head

# Search the process list for anything java-related (excluding grep itself)
ps aux | grep -i java | grep -v grep

# Find 'CRIT' or 'FATAL' across all logs
grep -rE 'CRIT|FATAL' /var/log/ 2>/dev/null
```

Sample output of the "top IPs" pipeline:

```text
    142 203.0.113.45
     37 198.51.100.7
      9 192.0.2.18
```

> **Note:** *Added.* What each step in that pipeline does:
>
> | Command | Job |
> |---|---|
> | `awk '{print $1}'` | Print the 1st space-separated field (the client IP in nginx's default log format) |
> | `sort` | Put identical IPs next to each other (`uniq` only collapses **adjacent** duplicates) |
> | `uniq -c` | Collapse duplicates and prefix each line with a **count** |
> | `sort -rn` | Sort **n**umerically in **r**everse (biggest first) |
> | `head` | Top 10 |
> | `wc -l` | Count lines |

### Common Pitfalls

- **`grep` matches itself in `ps` output:** `ps aux | grep nginx` also shows the `grep nginx` process. Filter it with `ps aux | grep '[n]ginx'`. The bracket tricks grep into not matching itself, because the regex `[n]ginx` matches "nginx" but the literal text `[n]ginx` in grep's own command line doesn't. Or just use **`pgrep -a nginx`**.
- **Loose port matching:** `grep 80` also matches `8080`, `:180` and PIDs containing 80. Use `grep ':80 '` or `grep -w 80`.
- **Fuzzy status-code matching:** `' 5[0-9][0-9] '` can also match a response *size* like ` 512 `. A precise version: `awk '$9 ~ /^5/' access.log | wc -l` (field 9 = status in nginx's default format).
- **`netstat` may not be installed** (it's in the legacy `net-tools` package). Prefer `ss`. Both need `sudo` to show process names (`-p`) for other users' processes.

### Quick Summary

- `cmd | grep pattern` filters any output.
- Counting pattern: `... | sort | uniq -c | sort -rn | head`
- Use `pgrep` or `'[n]ginx'` to avoid grep matching itself.

---

## 4. `find`: Locate Files by Any Condition

### Core Concept

**`find`** searches the filesystem by **condition**, not just by name: **name, type, size, age, owner, permissions**, or any combination. It's not just a file locator. It's a **file processing engine**, because it can run an **action** on every file it finds.

### How It Works

```bash
# Syntax
find <path> [conditions] [action]
#     │         │            └─ -print (default), -exec, -delete
#     │         └─ -name, -type, -user, -size, -mtime, -perm ...
#     └─ where to start (searches everything below it)
```

```mermaid
flowchart LR
    A["Start at path"] --> B["Walk every file & directory below it"]
    B --> C{"Matches ALL conditions?"}
    C -- No --> B
    C -- Yes --> D["Run action: print / -exec / -delete"]
    D --> B
```

Multiple conditions are combined with **AND** by default. Use `-o` for OR and `!` (or `-not`) for NOT.

> **Note:** *Added.* `find` vs `locate`: **`locate nginx.conf`** is almost instant because it searches a pre-built database (`updatedb`, usually refreshed daily), but it misses new files and can't filter by size, age or owner. `find` is slower but always current and far more powerful.

### Practical Examples

**By name & type:**

```bash
find / -name 'nginx.conf'               # exact name, entire filesystem
find / -name nginx.conf 2>/dev/null     # suppress permission-denied errors
find /etc -name '*.conf'                # wildcard: all .conf files under /etc
find /etc -iname '*.CONF'               # case-insensitive name match
find /var -type f                       # files only (not directories)
find /var -type d                       # directories only
find /etc -type l                       # symbolic links only
```

```text
/etc/nginx/nginx.conf
```

**By owner & group:**

```bash
find / -user nginx                      # all files owned by the nginx user
find / -group devops                    # all files owned by the devops group
find / -nouser                          # files with no valid owner (orphaned: security risk)
find / -nogroup                         # files with no valid group
find / -uid 1005                        # files owned by a deleted user (the UID is still in the inode)
```

**By size & age:**

```bash
find /var -size +10M                    # larger than 10 MB
find /var -size +100M                   # larger than 100 MB
find /var -size -1k                     # smaller than 1 KB (empty/tiny files)
find /tmp -mtime +7                     # modified MORE than 7 days ago
find /var/log -mtime -1                 # modified LESS than 1 day ago (recent logs)
find /etc -newer /etc/passwd            # modified AFTER /etc/passwd was last changed
find /var/log -mtime +30 -type f        # log files older than 30 days
```

> **Note:** *Added.* How `find` reads numbers:
>
> | Form | Meaning | Example |
> |---|---|---|
> | `+N` | **More than** N | `-size +10M`, `-mtime +7` |
> | `-N` | **Less than** N | `-size -1k`, `-mtime -1` |
> | `N` | **Exactly** N | `-mtime 0` = changed in the last 24 h |
>
> Size units: `c` bytes, `k` KiB, `M` MiB, `G` GiB. Time tests: `-mtime` = content **modified** (days), `-mmin` = the same in **minutes** (`-mmin -30` = changed in the last half hour), `-atime` = accessed, `-ctime` = metadata changed. `-mtime` counts in **whole 24-hour periods**, so `+7` effectively means "at least 8 days old."
>
> Other useful options: `-maxdepth N` (don't go deeper than N levels), `-empty` (empty files/dirs), `-ls` (print `ls -l`-style details).

**By permissions (security auditing):**

```bash
find / -perm 4755                       # EXACT permissions: SUID set + rwxr-xr-x
find / -perm -4000                      # ANY file with the SUID bit set (security scan)
find / -perm -2000                      # any file with the SGID bit set
find / -perm -o+w                       # world-writable files (serious security risk)
find / -perm 777                        # fully open permissions: should rarely exist

# Monthly SUID audit: run it and review the output
find / -perm -4000 -type f 2>/dev/null
```

> **Note:** *Added.* **`-perm 4755` vs `-perm -4000`:** a bare number matches files whose permissions are **exactly** that value. A `-` prefix means **"at least these bits are set."** So `-perm 4755` misses an SUID file with mode `4711`. For security audits, always use **`-perm -4000`**. (See [File Permissions → Special Bits](02-file-permissions.md#8-special-permission-bits-suid-sgid-sticky).)

**With actions (`-exec` & `-delete`):**

```bash
# Delete temp files older than 7 days (safe pattern: -type f first) ⚠️ dangerous
find /tmp -type f -mtime +7 -delete

# Change ownership of all files in a directory
find /var/www -type f -exec chown nginx:nginx {} \;

# Fix directory permissions (without touching files)
find /var/www -type d -exec chmod 755 {} \;

# Find and compress old logs
find /var/log -name '*.log' -mtime +30 -exec gzip {} \;

# Preview before deleting: ALWAYS do this first
find /tmp -type f -mtime +7             # check what would be deleted
find /tmp -type f -mtime +7 -delete     # then delete
```

> **Note:** *Added.* How `-exec` works: `{}` is replaced by each file's path, and `\;` marks the end of the command (the backslash stops the shell from eating the `;`). Ending with **`{} +`** instead passes **many files to one command**, which is much faster on big trees:
>
> ```bash
> find /var/www -type d -exec chmod 755 {} +
> ```
>
> Use `-ok` instead of `-exec` to be **asked to confirm** each file.

### Common Pitfalls

- ⚠️ **`-delete` runs silently with no confirmation.** Always run the same command **without** `-delete` first to see what would be removed. **There is no undo.**
- **Scope your path:** `find / -delete` is catastrophic. Always specify the narrowest useful path (`/tmp`, `/var/log/old/`, etc.).
- **Option order matters with `-delete`:** `find /tmp -delete -name '*.tmp'` deletes **everything** in `/tmp`, because the action runs before the filter is checked. Put conditions first, action last.
- **Unquoted wildcards:** `find . -name *.log` can break if the current directory contains `.log` files (the shell expands the `*` first). Always quote: `-name '*.log'`.
- **Noise from `/`:** forgetting `2>/dev/null` buries real results under `Permission denied` lines. Also add `-xdev` to stay on one filesystem and skip `/proc`, network mounts, etc.

### Quick Summary

- `find PATH CONDITIONS ACTION`. Conditions are ANDed. The action goes last.
- `-name -iname -type -user -group -size -mtime -perm -newer -nouser`
- `+N` more than, `-N` less than. `-perm -4000` = SUID audit.
- **Preview, then `-delete`.** Use `-exec ... {} +` for speed.

---

## 5. `head` & `tail`: Reading and Watching Logs

### Core Concept

- **`head`** shows the **start** of a file (default: first 10 lines).
- **`tail`** shows the **end** of a file (default: last 10 lines). Logs grow at the bottom, so **`tail` is where the newest events are**.
- **`tail -f`** (follow) keeps the file open and **streams new lines live** as they're written.

🧠 **DevOps reality:** *most production debugging is `tail -f`.*

### How It Works

```mermaid
sequenceDiagram
    participant App as nginx
    participant Log as error.log
    participant You as tail -f
    You->>Log: print last 10 lines, then wait
    App->>Log: writes new line
    Log-->>You: new line appears instantly
    App->>Log: writes new line
    Log-->>You: new line appears instantly
    Note over You: Ctrl + C to stop
```

### Practical Examples

```bash
head file.log                    # first 10 lines (default)
head -n 50 file.log              # first 50 lines
head -n 1 /etc/passwd            # just the first line: quick check

tail file.log                    # last 10 lines (default)
tail -n 100 file.log             # last 100 lines
tail -n +5 file.log              # all lines FROM line 5 onward

# 🔥 Live log monitoring: the most important command in live production debugging
tail -f /var/log/nginx/error.log
#    └─ -f = follow (streams new lines as they're written)

tail -f /var/log/nginx/error.log /var/log/syslog   # follow multiple files at once
tail -f /var/log/nginx/access.log | grep '500'     # follow AND grep: a live filtered stream
timeout 30 tail -f /var/log/nginx/error.log        # stop tail -f automatically after 30 seconds
```

Following several files labels each block:

```text
==> /var/log/nginx/error.log <==
2026/12/14 11:02:13 [error] 1022#1022: *41 connect() failed (111: Connection refused) while connecting to upstream

==> /var/log/syslog <==
Dec 14 11:02:14 web01 systemd[1]: app.service: Main process exited, code=exited, status=1/FAILURE
```

### 💡 `tail -f` Is Your Production Nerve Centre

- **Open `tail -f` on the error log *before* you restart a service.** You'll see errors the moment they appear, instead of running grep after the fact.
- **Combine with grep:** `tail -f app.log | grep -E 'ERROR|WARN'` filters the live stream down to high-priority lines.
- **The `less` alternative:** `less +F /var/log/syslog` is follow mode inside `less`. Press **Ctrl + C** to stop following and search the buffer (`/pattern`), then **`F`** to resume following.

> **Note:** *Added.* **Use `tail -F` (capital F) for logs that get rotated.** When logrotate renames `app.log` to `app.log.1` and creates a new `app.log`, plain `-f` keeps following the **old, renamed** file and goes silent. `-F` notices the change and reopens the new file.

### Common Pitfalls

- **Reading only the last 10 lines.** The real cause usually happened *before* the final error. Use `tail -n 100` (or `-n 500`).
- **Piping `tail -f` into several filters shows nothing:** output gets buffered. Use `grep --line-buffered` in the middle of a chain: `tail -f app.log | grep --line-buffered ERROR | awk ...`.
- **Opening huge logs in an editor:** `vim` on a 5 GB log can hang the server. Use `less`, `tail` or `grep`.

### Quick Summary

- `head -n N` start · `tail -n N` end · `tail -n +N` from line N
- **`tail -f`** live · **`tail -F`** live and survives rotation · `less +F` follow mode you can search in
- Start `tail -f` **before** restarting a service.

---

## 6. Output Redirection: Save & Combine Results

### Core Concept

Every command has three standard streams:

| Stream | Number | Default destination | Contains |
|---|---|---|---|
| **stdin** | 0 | keyboard | Input |
| **stdout** | 1 | terminal | Normal output |
| **stderr** | 2 | terminal | Error messages |

**Redirection** sends these streams somewhere else, such as a file, `/dev/null`, or another command. It's how you build **logs and reports**.

### How It Works

```mermaid
flowchart LR
    C[command] -->|"1 stdout"| T1[terminal]
    C -->|"2 stderr"| T2[terminal]
    C -.->|"> file"| F[file]
    C -.->|"2> /dev/null"| N[discarded]
```

| Operator | Effect | Example |
|---|---|---|
| `>` | Write stdout to a file (**overwrites**) | `grep error app.log > errors.txt` |
| `>>` | **Append** stdout to a file | `grep error app.log >> errors.txt` |
| `2>` | Redirect **stderr only** | `find / -name 'x' 2> /dev/null` |
| `2>&1` | **Merge stderr into stdout** | `command > out.txt 2>&1` |
| `tee` | Output to the screen **AND** a file at the same time | `tail -f app.log \| tee /tmp/live.log` |
| `/dev/null` | **Discard** output entirely | `command > /dev/null 2>&1` |

### Practical Examples

```bash
grep error app.log > errors.txt          # save (overwrite)
grep error app.log >> errors.txt         # append

# Save errors to a dated file to share with the team
grep -E 'error|fail' /var/log/syslog > /tmp/incident-$(date +%F).txt
#                                          └─ $(date +%F) → 2026-12-14

# Live debug + save at the same time
tail -f /var/log/nginx/error.log | tee /tmp/nginx-debug.log

# Run find, suppress permission errors, save the results
find / -perm -4000 2>/dev/null > /tmp/suid-audit.txt

# Combine stdout + stderr into one report
grep -r 'FATAL' /var/log/ > /tmp/fatal-report.txt 2>&1
```

> **Note:** *Added.* `$(command)` is **command substitution**: the shell runs the command and inserts its output. `date +%F` prints the date as `YYYY-MM-DD`, which sorts correctly and is perfect for filenames. `tee -a` **appends** instead of overwriting.

### Common Pitfalls

- **Order matters:** `cmd > file 2>&1` captures both streams. `cmd 2>&1 > file` sends errors to the **terminal**, because stderr was pointed at stdout's *old* destination before stdout moved.
- **`>` silently overwrites.** One typo (`>` instead of `>>`) wipes a file. Run `set -o noclobber` to make bash refuse to overwrite (use `>|` to force it).
- **Redirecting into the file you're reading:** `grep x file > file` empties `file` **before** grep reads it. Write to a new file instead.
- **`sudo` doesn't apply to redirection:** `sudo echo x > /etc/file` fails, because the redirect runs as you. Use `echo x | sudo tee /etc/file`.

### Quick Summary

- `>` overwrite · `>>` append · `2>` errors · `2>&1` merge · `| tee` screen + file · `/dev/null` discard
- Write `> file 2>&1` in that order.

---

## 7. Production Debug Scenario: Website Down

### Core Concept

**❌ Problem:** the website is down.

**✅ DevOps steps (quick version):**

```bash
systemctl status nginx
tail -f /var/log/nginx/error.log
grep error /var/log/nginx/error.log
grep -r listen /etc/nginx
```

A **systematic workflow** using everything in this section. Follow this order every time.

### How It Works

```mermaid
flowchart TD
    A[Website down] --> B[1 systemctl status]
    B --> C[2-3 Read error log: tail -f / grep]
    C --> D[4-5 Config valid? nginx -t, grep -r listen]
    D --> E[6 Port listening? ss -tulpn]
    E --> F[7-8 Access log & system messages]
    F --> G[9 Disk full? df -h]
    G --> H[10 Restart + watch the log]
```

| Step | Goal | Command |
|---|---|---|
| 1 | Service status | `systemctl status nginx` |
| 2 | Live error stream | `tail -f /var/log/nginx/error.log` |
| 3 | Recent errors | `grep -iE 'error\|crit\|emerg' /var/log/nginx/error.log \| tail -20` |
| 4 | Config syntax | `nginx -t` (or `apache2 -t`) |
| 5 | Config search | `grep -r 'listen' /etc/nginx/` |
| 6 | Port in use? | `netstat -tulnp \| grep ':80'` OR `ss -tulpn \| grep ':80'` |
| 7 | Recent log lines | `tail -n 100 /var/log/nginx/access.log` |
| 8 | System messages | `journalctl -xe` OR `tail -50 /var/log/syslog` |
| 9 | Disk full? | `df -h` (a full disk makes services hang) |
| 10 | Restart + watch | `systemctl restart nginx && tail -f /var/log/nginx/error.log` |

### Practical Example

```bash
sudo systemctl status nginx
```

```text
× nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled)
     Active: failed (Result: exit-code) since Mon 2026-12-14 11:20:02 IST; 2min ago
    Process: 4120 ExecStartPre=/usr/sbin/nginx -t -q (code=exited, status=1/FAILURE)
```

```bash
sudo nginx -t
```

```text
nginx: [emerg] unexpected "}" in /etc/nginx/sites-enabled/app:23
nginx: configuration file /etc/nginx/nginx.conf test failed
```

The cause is a syntax error on line 23. Fix it, run `nginx -t` again, then restart while watching the log.

> **Note:** *Added.* Two quick checks that often solve "website down" instantly:
>
> ```bash
> curl -I http://localhost          # does the server answer locally? (prints HTTP status headers)
> df -i                             # out of inodes? A disk can be "full" with space left on it
> ```
>
> Use `sudo apachectl configtest` for Apache on RHEL, and `sudo apache2ctl -t` on Debian/Ubuntu.

### Common Pitfalls

- **Restarting a service without reading the error log first.** The restart may "fix" it temporarily and destroy the evidence.
- **Restarting without validating the config:** if the config is broken, a restart turns a running (but misbehaving) service into a **stopped** one. Always run `nginx -t` first.
- **Forgetting the disk:** a full `/var` causes strange failures (can't write logs, PID files or sessions).

### Quick Summary

**Status → logs → config test → port → disk → restart while watching.**

---

## 8. Cheat Sheets & Debug Checklist

### grep Quick Reference

| Pattern / Scenario | Command |
|---|---|
| Find 'error' in a log (any case) | `grep -i 'error' /var/log/syslog` |
| Search all files under `/etc` | `grep -r 'ServerName' /etc/` |
| Show matching line numbers | `grep -n 'timeout' nginx.conf` |
| Exclude lines containing 'nologin' | `grep -v 'nologin' /etc/passwd` |
| Files containing 'error' | `grep -l 'error' /var/log/*` |
| Files NOT containing 'ssl' | `grep -L 'ssl' /etc/nginx/sites-enabled/*` |
| Count matching lines | `grep -c '404' /var/log/nginx/access.log` |
| Match ERROR or FAIL or WARN | `grep -E 'ERROR\|FAIL\|WARN' app.log` |
| Show 3 lines of context | `grep -C 3 'segfault' /var/log/syslog` |
| Live filter a log stream | `tail -f app.log \| grep 'ERROR'` |
| Whole word only | `grep -w 80 file` |
| Search compressed (rotated) logs | `zgrep 'error' /var/log/syslog.2.gz` |

### find Quick Reference

| Scenario | Command |
|---|---|
| Find a file by name | `find / -name 'nginx.conf' 2>/dev/null` |
| Find all `.conf` files | `find /etc -name '*.conf'` |
| Files owned by a user | `find / -user nginx 2>/dev/null` |
| Files owned by a group | `find / -group devops 2>/dev/null` |
| Files > 10 MB | `find /var -size +10M` |
| Files older than 30 days | `find /var/log -mtime +30 -type f` |
| Changed in the last 30 min | `find /etc -mmin -30` |
| SUID files (security scan) | `find / -perm -4000 -type f 2>/dev/null` |
| World-writable files | `find / -perm -o+w -type f 2>/dev/null` |
| Delete old temp files | `find /tmp -type f -mtime +7 -delete` |
| Fix directory permissions | `find /var/www -type d -exec chmod 755 {} \;` |

### Log Watching Quick Reference

| Task | Command |
|---|---|
| First / last 10 lines | `head file` · `tail file` |
| Last 100 lines | `tail -n 100 file` |
| Follow live | `tail -f file` (`-F` for rotated logs) |
| Follow + filter | `tail -f file \| grep -E 'ERROR\|WARN'` |
| One service's journal, live | `journalctl -u nginx -f` |
| Errors since this boot | `journalctl -b -p err` |

### Debug Checklist ✔

| ✅ Debug Steps | ❌ Common Mistakes |
|---|---|
| ☐ Check the service status first (`systemctl status`) | ✗ Restarting a service without reading the error log first |
| ☐ `tail -f` the error log before restarting | ✗ Grepping directories without `-r` |
| ☐ grep for `error`, `fail`, `denied`, `refused` | ✗ Using `find -delete` without previewing first |
| ☐ `grep -r` in `/etc` for config values / find config files | ✗ Forgetting `2>/dev/null` on `find` (noise from denials) |
| ☐ Check for port conflicts (`netstat` / `ss \| grep PORT`) | ✗ Searching `/var/log` without `-i` (missing case variants) |
| ☐ Verify file ownership & permissions (`ls -la`, `stat`) | ✗ Not piping grep output through `wc -l` to gauge scale |
| ☐ Check disk space (`df -h`) | ✗ Reading only the last 10 lines (use `tail -n 100`) |
| ☐ Check `journalctl -xe` for recent events | ✗ Ignoring `Permission denied` in `grep -r` output |
| ☐ Restart the service (while watching the log) | |
