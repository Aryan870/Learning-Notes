# Bash Scripting

> **From "I typed these commands" to "the server runs them for me."**
>
> Previous: [Text Processing](10-text-processing.md) · Next: [SSH in Depth](12-ssh.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [What Is a Shell Script?](#1-what-is-a-shell-script)
2. [Your First Script](#2-your-first-script)
3. [Variables & Quoting](#3-variables--quoting)
4. [Command Substitution & Arithmetic](#4-command-substitution--arithmetic)
5. [Script Arguments & User Input](#5-script-arguments--user-input)
6. [Exit Codes, `&&` and `||`](#6-exit-codes--and-)
7. [Conditions: `if` and `[[ ]]`](#7-conditions-if-and--)
8. [`case`](#8-case)
9. [Loops: `for`, `while`](#9-loops-for-while)
10. [Functions](#10-functions)
11. [Safety Settings: `set -euo pipefail` & `trap`](#11-safety-settings-set--euo-pipefail--trap)
12. [Complete Example: Backup Script with Rotation](#12-complete-example-backup-script-with-rotation)
13. [Debugging & Linting](#13-debugging--linting)
14. [Cheat Sheet](#14-cheat-sheet)

---

## 1. What Is a Shell Script?

### Core Concept

A **shell script** is a text file containing the same commands you'd type in a terminal, plus **logic** (variables, conditions, loops) so they can make decisions and repeat. It's the first step from manual work to automation, and the payoff for every "can this be scripted?" in this series.

### How It Works

```mermaid
flowchart LR
    A["Typed commands<br/>(manual, error-prone)"] --> B["script.sh<br/>(repeatable)"]
    B --> C["+ variables, if, loops<br/>(handles real situations)"]
    C --> D["cron / systemd timer<br/>(runs by itself)"]
```

**When to use bash vs a "real" language:** bash is perfect for **gluing commands together** (backups, deployments, health checks, setup). Once a script passes roughly 200 lines, or needs complex data structures, JSON or API calls, Python is usually the better tool.

---

## 2. Your First Script

### Practical Example

```bash
#!/usr/bin/env bash
# hello.sh: my first script
echo "Hello, $USER! Today is $(date +%A)."
echo "You are in: $(pwd)"
```

```bash
chmod +x hello.sh       # make it executable (see 02-file-permissions.md)
./hello.sh              # run it
```

```text
Hello, aryan! Today is Tuesday.
You are in: /home/aryan
```

### How It Works

- **`#!/usr/bin/env bash`** is the **shebang**. It tells the kernel which interpreter runs the file. `/usr/bin/env bash` finds bash wherever it's installed. `#!/bin/bash` also works on most Linux systems.
- `#` starts a **comment**.
- `./` is needed because the current directory isn't in `$PATH` (see [Paths](01-file-system.md#3-absolute-vs-relative-paths)).

| How you run it | Needs `+x`? | Shebang used? | Runs in |
|---|---|---|---|
| `./hello.sh` | ✅ Yes | ✅ Yes | A new process |
| `bash hello.sh` | ❌ No | ❌ Ignored | A new bash process |
| `source hello.sh` or `. hello.sh` | ❌ No | ❌ | **Your current shell** (variables stay set afterwards) |

### Common Pitfalls

- **`bad interpreter: /bin/bash^M`:** the file was saved with **Windows line endings**. Fix it with `sed -i 's/\r$//' hello.sh` (or `dos2unix`).
- **`sh script.sh`** runs it with `sh` (often `dash` on Ubuntu), not bash, and bash-only features like `[[ ]]` and arrays break.

---

## 3. Variables & Quoting

### Core Concept

A **variable** stores a value under a name. Assign it with `NAME=value` (**no spaces around `=`**), and read it with `$NAME`.

### Practical Examples

```bash
APP_NAME="myapp"
LOG_DIR="/var/log/$APP_NAME"
count=5

echo "$APP_NAME logs are in $LOG_DIR"
echo "${APP_NAME}_backup.tar.gz"        # braces separate the name from the text after it
echo "${LOG_LEVEL:-info}"               # default value if LOG_LEVEL is unset/empty → info
readonly MAX_RETRIES=3                  # can't be changed later
```

**Quoting rules (the most important bash habit):**

| Quotes | Variables expanded? | Example | Output |
|---|---|---|---|
| `"double"` | ✅ Yes | `echo "Hi $USER"` | `Hi aryan` |
| `'single'` | ❌ No (everything literal) | `echo 'Hi $USER'` | `Hi $USER` |
| none | ✅ Yes, **but then split on spaces and globbed** | `rm $FILE` | 💥 if FILE="my file.txt" |

```bash
FILE="my report.txt"
rm $FILE        # ❌ tries to delete "my" and "report.txt"
rm "$FILE"      # ✅ deletes "my report.txt"
```

**Arrays (lists):**

```bash
SERVERS=("web01" "web02" "db01")
echo "${SERVERS[0]}"        # web01
echo "${SERVERS[@]}"        # all elements
echo "${#SERVERS[@]}"       # count → 3
```

### Common Pitfalls

- **`NAME = value`** (with spaces) runs a *command* called `NAME`. Write `NAME=value`.
- **Unquoted variables** are the #1 source of bash bugs. **Quote every `"$variable"`** unless you have a specific reason not to.
- **Uppercase names** like `PATH`, `HOME` or `USER` are system variables. Overwriting `PATH` breaks every command after it. Use lowercase or app-prefixed names for your own variables.

### Quick Summary

- `name=value` (no spaces) · `"$name"` (always quoted) · `${name:-default}`
- Single quotes = literal, double quotes = expand variables.

---

## 4. Command Substitution & Arithmetic

```bash
TODAY=$(date +%F)                       # run a command, store its output
FILES=$(ls /var/log | wc -l)
echo "Backup for $TODAY, $FILES log files"

KERNEL=$(uname -r)
FREE_GB=$(df -BG --output=avail / | tail -1 | tr -dc '0-9')

a=7; b=3
echo $(( a + b ))     # 10
echo $(( a * b ))     # 21
echo $(( a / b ))     # 2   ← integers only
echo $(( a % b ))     # 1   (remainder)
(( count++ ))         # increment
```

**Pitfall:** bash maths is **integer-only**. For decimals, use `awk 'BEGIN {print 7/3}'` or `bc`. Old scripts use backticks `` `cmd` ``. Prefer `$(cmd)`, which nests cleanly.

---

## 5. Script Arguments & User Input

### Core Concept

Values passed after the script name (`./deploy.sh staging v1.2`) arrive as **positional parameters**.

| Variable | Meaning |
|---|---|
| `$0` | The script's own name |
| `$1`, `$2`, ... | The 1st, 2nd, ... argument |
| `$#` | **Number** of arguments |
| `"$@"` | **All** arguments, each kept separate (use it quoted) |
| `$?` | Exit code of the last command |
| `$$` | PID of this script |

### Practical Example

```bash
#!/usr/bin/env bash
# deploy.sh ENV VERSION
if [[ $# -ne 2 ]]; then
  echo "Usage: $0 <env> <version>" >&2      # >&2 = print to stderr
  exit 1
fi
ENV="$1"
VERSION="$2"
echo "Deploying $VERSION to $ENV..."
```

```bash
./deploy.sh staging
```

```text
Usage: ./deploy.sh <env> <version>
```

**Reading input interactively:**

```bash
read -rp "Continue? [y/N] " answer
[[ "$answer" == "y" ]] || exit 0
read -rsp "Password: " pass; echo     # -s = don't echo what's typed
```

**Pitfall:** interactive `read` prompts hang in cron or CI. Automated scripts should take arguments or environment variables instead.

---

## 6. Exit Codes, `&&` and `||`

### Core Concept

Every command returns an **exit code**: **`0` = success**, **anything else = failure** (see [Introduction → Key Takeaways](00-introduction.md#10-key-takeaways)). Scripts make decisions based on these codes.

```bash
mkdir -p /backup && echo "ready"            # && : run the right side only if the left SUCCEEDED
ping -c1 -W2 db01 > /dev/null || echo "db01 unreachable"   # || : run only if the left FAILED
cd /opt/app || exit 1                        # very common: stop the script if cd fails

grep -q "ERROR" app.log
echo $?                                      # 0 if found, 1 if not
exit 0                                       # end your script with an explicit status
```

**Pitfall:** `cmd1 && cmd2 || cmd3` isn't a true if/else. `cmd3` also runs when `cmd2` fails. Use a real `if` when it matters.

---

## 7. Conditions: `if` and `[[ ]]`

### How It Works

```bash
if CONDITION; then
  ...
elif OTHER_CONDITION; then
  ...
else
  ...
fi
```

The condition is **any command**. `if` checks its exit code. `[[ ... ]]` is bash's built-in **test** command.

**Common tests:**

| Test | True when... |
|---|---|
| `[[ -f FILE ]]` | FILE exists and is a regular file |
| `[[ -d DIR ]]` | DIR exists and is a directory |
| `[[ -e PATH ]]` | Anything exists at PATH |
| `[[ -x FILE ]]` | FILE is executable |
| `[[ -s FILE ]]` | FILE exists and isn't empty |
| `[[ -z "$S" ]]` / `[[ -n "$S" ]]` | String is empty / not empty |
| `[[ "$a" == "$b" ]]` / `!=` | Strings equal / different |
| `[[ "$s" == *.log ]]` | Pattern match |
| `[[ "$s" =~ ^[0-9]+$ ]]` | Regex match |
| `[[ $n -eq 5 ]]` · `-ne -lt -le -gt -ge` | **Numeric** comparisons |
| `(( n > 5 ))` | Numeric comparison, maths style |
| `&&` / `\|\|` / `!` inside `[[ ]]` | AND / OR / NOT |

### Practical Examples

```bash
if [[ ! -d /backup ]]; then
  mkdir -p /backup
fi

if systemctl is-active --quiet nginx; then        # a command used directly as the condition
  echo "nginx is up"
else
  echo "nginx is DOWN" >&2
fi

USAGE=$(df --output=pcent / | tail -1 | tr -dc '0-9')
if (( USAGE > 90 )); then
  echo "CRITICAL: / is ${USAGE}% full"
elif (( USAGE > 80 )); then
  echo "WARNING: / is ${USAGE}% full"
fi

if [[ $EUID -ne 0 ]]; then
  echo "Run as root (sudo)" >&2; exit 1
fi
```

### Common Pitfalls

- **Missing spaces:** `[[$a==$b]]` is a syntax error. Spaces are required: `[[ $a == $b ]]`.
- **Comparing numbers with `==` or `<`:** inside `[[ ]]`, `<` compares **alphabetically** (`"10" < "9"` is true). Use `-lt` or `(( ))`.
- **`[ ]` vs `[[ ]]`:** single brackets are the older POSIX `test` and need far more quoting. In bash scripts, use `[[ ]]`.

---

## 8. `case`

The clean way to branch on one value:

```bash
case "$1" in
  start)   systemctl start myapp ;;
  stop)    systemctl stop myapp ;;
  restart) systemctl restart myapp ;;
  status)  systemctl status myapp --no-pager ;;
  *)       echo "Usage: $0 {start|stop|restart|status}" >&2; exit 1 ;;
esac
```

`*)` is the catch-all, and `;;` ends each branch.

---

## 9. Loops: `for`, `while`

### Practical Examples

```bash
# Over a list
for server in web01 web02 db01; do
  echo "Checking $server"
  ssh "$server" uptime
done

# Over an array
for s in "${SERVERS[@]}"; do echo "$s"; done

# Over files (glob): safe with spaces
for f in /var/log/*.log; do
  [[ -e "$f" ]] || continue          # skip if the glob matched nothing
  echo "$f: $(wc -l < "$f") lines"
done

# Numeric range
for i in {1..5}; do echo "Attempt $i"; done

# Read a file line by line (the correct way)
while IFS= read -r line; do
  echo "Host: $line"
done < servers.txt

# Retry until success (max 5 times)
for i in {1..5}; do
  curl -fs http://localhost:8080/health && break
  echo "Not ready, retry $i..."; sleep 3
done
```

`break` exits a loop, and `continue` skips to the next iteration.

### Common Pitfalls

- **`for line in $(cat file)`** splits on **spaces**, not lines. Use `while IFS= read -r line`.
- **`ssh` inside a `while read` loop** swallows the rest of the input file. Use `ssh -n` (or `< /dev/null`).

---

## 10. Functions

```bash
log() {
  echo "$(date '+%F %T') [$1] $2"
}

check_service() {
  local name="$1"                    # "local" keeps the variable inside the function
  if systemctl is-active --quiet "$name"; then
    log INFO "$name is running"
    return 0
  else
    log ERROR "$name is not running"
    return 1
  fi
}

check_service nginx || systemctl restart nginx
```

```text
2026-12-15 10:31:02 [ERROR] nginx is not running
```

- Arguments inside a function are `$1`, `$2`, ... (the function's own, not the script's).
- `return N` sets the function's exit code (0–255). To pass back **data**, `echo` it and capture it with `$(func)`.
- Define functions **before** you call them.

---

## 11. Safety Settings: `set -euo pipefail` & `trap`

### Core Concept

By default bash **keeps going after errors**, which is dangerous in scripts that delete or deploy things. Put this line at the top of almost every script:

```bash
set -euo pipefail
```

| Option | Effect |
|---|---|
| `-e` | **Exit** immediately if a command fails |
| `-u` | Treat **unset variables** as an error (catches typos like `$BAKUP_DIR`) |
| `-o pipefail` | A pipeline fails if **any** command in it fails (not just the last one) |

Why `-u` matters:

```bash
rm -rf "$BUILD_DIR/"*     # if BUILD_DIR is unset → rm -rf /*  💥
# with set -u: "BUILD_DIR: unbound variable" and the script stops
```

**`trap`: cleanup that always runs:**

```bash
TMP=$(mktemp -d)
trap 'rm -rf "$TMP"' EXIT                # runs whenever the script exits, success or failure
trap 'echo "Failed at line $LINENO" >&2' ERR
```

### Common Pitfalls

- **`set -e` exceptions:** it doesn't trigger for commands in `if` conditions, or for commands followed by `||` / `&&`. That's intentional, so `grep -q x file || true` is how you tolerate an "expected" failure.
- **Commands that return non-zero normally** (`grep` with no match, `diff` with differences) will stop a `set -e` script. Handle them with `|| true` or an `if`.

---

## 12. Complete Example: Backup Script with Rotation

Everything above, combined (see [Backups](05-tar-compression-backups.md#6-backup-strategy-what-to-back-up)):

```bash
#!/usr/bin/env bash
# /opt/scripts/backup.sh: back up configs and app data, keep N days
set -euo pipefail

BACKUP_DIR="${BACKUP_DIR:-/backup}"
RETENTION_DAYS="${RETENTION_DAYS:-7}"
SOURCES=(/etc /var/lib/myapp /opt/myapp)
STAMP=$(date +%F_%H%M)
ARCHIVE="$BACKUP_DIR/backup_${STAMP}.tar.gz"
LOG="/var/log/backup.log"

log() { echo "$(date '+%F %T') [$1] $2" | tee -a "$LOG"; }

trap 'log ERROR "Backup failed at line $LINENO"' ERR

[[ $EUID -eq 0 ]] || { echo "Must run as root" >&2; exit 1; }
mkdir -p "$BACKUP_DIR"

# Free-space check (needs at least 2 GB)
avail_gb=$(df -BG --output=avail "$BACKUP_DIR" | tail -1 | tr -dc '0-9')
if (( avail_gb < 2 )); then
  log ERROR "Only ${avail_gb}G free in $BACKUP_DIR"; exit 1
fi

log INFO "Creating $ARCHIVE"
tar -czf "$ARCHIVE" "${SOURCES[@]}" 2>>"$LOG"

# Verify the archive is readable
tar -tzf "$ARCHIVE" > /dev/null
log INFO "Verified $(du -h "$ARCHIVE" | cut -f1) archive"

# Rotation: delete backups older than RETENTION_DAYS
deleted=$(find "$BACKUP_DIR" -name 'backup_*.tar.gz' -mtime +"$RETENTION_DAYS" -print -delete | wc -l)
log INFO "Removed $deleted old backup(s). Done."
```

```bash
sudo chmod 700 /opt/scripts/backup.sh
sudo /opt/scripts/backup.sh
```

```text
2026-12-15 02:00:01 [INFO] Creating /backup/backup_2026-12-15_0200.tar.gz
2026-12-15 02:00:19 [INFO] Verified 148M archive
2026-12-15 02:00:19 [INFO] Removed 1 old backup(s). Done.
```

Schedule it with cron (`0 2 * * * /opt/scripts/backup.sh`) or a [systemd timer](08-systemd-services.md#8-systemd-timers-the-cron-alternative).

---

## 13. Debugging & Linting

```bash
bash -n script.sh        # syntax check only (doesn't run anything)
bash -x script.sh        # trace: print each command before running it
set -x                   # turn tracing on inside a script (set +x turns it off)
shellcheck script.sh     # lint: catches quoting bugs and common mistakes (install the shellcheck package)
```

```text
In script.sh line 4:
rm $FILE
   ^---^ SC2086: Double quote to prevent globbing and word splitting.
```

**Make `shellcheck` a habit.** It catches most of the pitfalls on this page automatically.

---

## 14. Cheat Sheet

| Topic | Syntax |
|---|---|
| Shebang + safety | `#!/usr/bin/env bash` · `set -euo pipefail` |
| Variable | `name="value"` · `"$name"` · `"${name:-default}"` |
| Command output | `out=$(cmd)` |
| Maths | `$(( a + b ))` · `(( n > 5 ))` |
| Arguments | `$1` · `$#` · `"$@"` · `$0` |
| Exit code | `$?` · `exit 1` · `cmd \|\| exit 1` |
| If | `if [[ -f "$f" ]]; then ...; elif ...; else ...; fi` |
| File tests | `-f` file · `-d` dir · `-e` exists · `-x` executable · `-s` not empty |
| String tests | `-z` empty · `-n` not empty · `==` · `!=` · `=~` regex |
| Number tests | `-eq -ne -lt -le -gt -ge` |
| Case | `case "$x" in a) ...;; *) ...;; esac` |
| For loop | `for x in a b c; do ...; done` · `for i in {1..5}` |
| Read lines | `while IFS= read -r line; do ...; done < file` |
| Function | `f() { local x="$1"; ...; return 0; }` |
| Cleanup | `trap 'rm -rf "$TMP"' EXIT` |
| Print to stderr | `echo "msg" >&2` |
| Debug | `bash -n` · `bash -x` · `shellcheck` |
