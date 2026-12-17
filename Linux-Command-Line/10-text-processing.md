# Text Processing: `cut`, `sort`, `uniq`, `tr`, `sed`, `awk`, `xargs`

> **Turning raw logs and command output into answers.**
>
> Previous: [Package Management](09-package-management.md) · Next: [Bash Scripting](11-bash-scripting.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [The Unix Philosophy: Small Tools + Pipes](#1-the-unix-philosophy-small-tools--pipes)
2. [Viewing & Counting: `cat`, `less`, `wc`](#2-viewing--counting-cat-less-wc)
3. [Columns: `cut`](#3-columns-cut)
4. [Ordering & Counting: `sort` & `uniq`](#4-ordering--counting-sort--uniq)
5. [Characters: `tr`](#5-characters-tr)
6. [Find & Replace: `sed`](#6-find--replace-sed)
7. [Field Processing: `awk`](#7-field-processing-awk)
8. [Feeding Arguments: `xargs`](#8-feeding-arguments-xargs)
9. [Comparing: `diff`](#9-comparing-diff)
10. [Real-World Recipes](#10-real-world-recipes)
11. [Cheat Sheet](#11-cheat-sheet)

---

## 1. The Unix Philosophy: Small Tools + Pipes

### Core Concept

Linux text tools each do **one small job well**: cut columns, sort lines, count duplicates, replace text. On their own they're simple. Chained with **pipes** (`|`), they answer complex questions without writing a program.

### How It Works

```mermaid
flowchart LR
    A["access.log<br/>(raw lines)"] --> B["grep ' 500 '<br/>filter"]
    B --> C["awk '{print $7}'<br/>pick the URL column"]
    C --> D["sort<br/>group"]
    D --> E["uniq -c<br/>count"]
    E --> F["sort -rn | head<br/>top 10"]
```

Analogy: an **assembly line**. Each worker (command) does one step and passes the result to the next.

The sample files used below:

```text
# /etc/passwd-style lines (fields separated by ":")
aryan:x:1001:1001:Aryan Dev:/home/aryan:/bin/bash
nginx:x:101:101:nginx user:/var/cache/nginx:/usr/sbin/nologin

# nginx access.log (fields separated by spaces)
203.0.113.45 - - [15/Dec/2026:10:01:12 +0530] "GET /api/users HTTP/1.1" 200 512 "-" "curl/8.5"
198.51.100.7 - - [15/Dec/2026:10:01:13 +0530] "GET /login HTTP/1.1" 500 128 "-" "Mozilla/5.0"
```

In the access log (split on spaces), **`$1` = IP**, **`$7` = URL path**, **`$9` = status code**, **`$10` = response size**.

---

## 2. Viewing & Counting: `cat`, `less`, `wc`

```bash
cat file.txt                 # print the whole file
cat -n file.txt              # with line numbers
cat a.txt b.txt > both.txt   # concatenate (the original meaning of "cat")

less /var/log/syslog         # scroll through big files safely
#   Space/b = page down/up · /word = search · n = next · G = end · g = start · q = quit · F = follow

wc -l access.log             # count lines     → 18234 access.log
wc -w file.txt               # count words
wc -c file.txt               # count bytes
```

**Pitfall:** `cat bigfile.log` floods your terminal. Use `less`, `head` or `tail` for anything large.

---

## 3. Columns: `cut`

### Core Concept

**`cut`** pulls out specific **fields** (columns) from each line, using a **single-character** delimiter.

### Practical Examples

```bash
cut -d: -f1 /etc/passwd            # usernames (field 1, delimiter ":")
cut -d: -f1,7 /etc/passwd          # username + shell
cut -d: -f1-3 /etc/passwd          # fields 1 through 3
cut -c1-10 file.txt                # characters 1–10 of each line
```

```text
aryan:/bin/bash
nginx:/usr/sbin/nologin
```

| Flag | Meaning |
|---|---|
| `-d X` | Delimiter character (default: **Tab**) |
| `-f N` | Field(s): `1`, `1,3`, `2-4`, `3-` |
| `-c N` | Character positions |

### Common Pitfalls

- **Multiple spaces between columns** (as in `ps` or `df` output) break `cut -d' '`, because each space counts as a separator, so the fields shift. Use **`awk`** for space-aligned output.

---

## 4. Ordering & Counting: `sort` & `uniq`

### Core Concept

- **`sort`** orders lines.
- **`uniq`** collapses **adjacent** duplicate lines. That's why you nearly always `sort` first.

### Practical Examples

```bash
sort names.txt                     # alphabetical
sort -r names.txt                  # reverse
sort -n numbers.txt                # numeric (2 before 10)
sort -h sizes.txt                  # human sizes (1K < 5M < 2G), e.g. du -sh output
sort -t: -k3 -n /etc/passwd        # by field 3 (UID), ":" delimiter, numeric
sort -u names.txt                  # sort + remove duplicates

uniq file.txt                      # collapse adjacent duplicates
uniq -c file.txt                   # prefix each line with its count
uniq -d file.txt                   # show only lines that were duplicated
```

**The classic counting pattern:**

```bash
awk '{print $9}' access.log | sort | uniq -c | sort -rn
```

```text
  15872 200
   1903 304
    412 404
     47 500
```

| Flag | `sort` meaning |
|---|---|
| `-n` | Numeric |
| `-h` | Human-readable sizes |
| `-r` | Reverse |
| `-k N` | Sort by field N |
| `-t X` | Field delimiter |
| `-u` | Unique |

### Common Pitfalls

- **`uniq` without `sort`** misses duplicates that aren't next to each other.
- **Plain `sort` on numbers** sorts as text: `10` comes before `9`. Use `-n` (or `-h` for `du` output).

---

## 5. Characters: `tr`

### Core Concept

**`tr`** (*translate*) replaces or deletes **individual characters**. It only reads from stdin, so pipe into it.

```bash
echo "Hello World" | tr 'a-z' 'A-Z'        # → HELLO WORLD
echo "a,b,c" | tr ',' '\n'                  # commas → newlines (one item per line)
echo "too    many   spaces" | tr -s ' '     # squeeze repeated spaces → "too many spaces"
tr -d '\r' < windows.txt > unix.txt         # delete Windows carriage returns
cat /proc/1/cmdline | tr '\0' ' '           # NUL separators → spaces
```

**Pitfall:** `tr` works on **characters, not words**. `tr 'cat' 'dog'` maps c→d, a→o, t→g everywhere. Use `sed` for words.

---

## 6. Find & Replace: `sed`

### Core Concept

**`sed`** (*stream editor*) edits text line by line as it flows through, most commonly **find & replace**. It's how scripts and automation change config files without opening an editor.

### How It Works

```text
sed 's/OLD/NEW/FLAGS' file
     │  │   │   └─ g = every match on the line (not just the first), I = case-insensitive
     │  │   └──── replacement
     │  └──────── pattern (regex)
     └─────────── s = substitute
```

By default `sed` **prints the result to the screen** and does **not** change the file. Add `-i` to edit the file in place.

### Practical Examples

```bash
sed 's/http/https/' urls.txt                 # replace the FIRST match on each line
sed 's/http/https/g' urls.txt                # replace ALL matches on each line
sed -i 's/listen 80;/listen 8080;/' /etc/nginx/sites-available/app   # edit the file in place
sed -i.bak 's/DEBUG/INFO/g' app.conf         # in place, keeping a backup at app.conf.bak

sed -n '10,20p' big.log                      # print only lines 10–20
sed -n '/ERROR/p' app.log                    # print only matching lines (like grep)
sed '/^#/d' config.conf                      # delete comment lines
sed '/^$/d' config.conf                      # delete empty lines
sed 's|/var/www|/srv/www|g' site.conf        # use | as the delimiter when the text has slashes

# Real-world: switch an SSH setting (see 12-ssh.md)
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
```

Show only meaningful config lines (no comments, no blanks):

```bash
sed -e '/^\s*#/d' -e '/^\s*$/d' /etc/ssh/sshd_config
```

### Common Pitfalls

- **`sed -i` without testing:** run the command **without** `-i` first and check the output. Then add `-i` (or `-i.bak` for a safety copy).
- **Slashes in paths:** `s//var/www//srv/g` breaks. Switch delimiters: `s|/var/www|/srv|g`.
- **macOS/BSD `sed`** needs `sed -i ''` (an empty backup suffix). Scripts written on a Mac may behave differently on Linux.
- **Special characters** in the pattern (`.`, `*`, `[`, `/`) are regex symbols. Escape them (`\.`) for a literal match.

### Quick Summary

- `sed 's/a/b/g'` replace · `-i` in place (`-i.bak` with a backup) · `-n 'X,Yp'` print a range · `'/re/d'` delete matching lines

---

## 7. Field Processing: `awk`

### Core Concept

**`awk`** is a small programming language for **column-based text**. It splits each line into fields (`$1`, `$2`, ...) on whitespace and lets you filter, print and calculate. If `cut` is a knife, `awk` is a Swiss Army knife.

### How It Works

```text
awk 'PATTERN { ACTION }' file
     │         └─ what to do (default: print the line)
     └─────────── which lines (default: all)
```

| Built-in | Meaning |
|---|---|
| `$0` | The whole line |
| `$1`, `$2`, ... | Field 1, field 2, ... |
| `$NF` | The **last** field (`NF` = number of fields) |
| `NR` | Current line number |
| `-F X` | Field separator (default: any run of spaces/tabs) |
| `BEGIN { }` / `END { }` | Run before the first line / after the last line |

### Practical Examples

```bash
awk '{print $1}' access.log                       # client IPs
awk '{print $1, $9}' access.log                   # IP + status
awk -F: '{print $1, $7}' /etc/passwd              # username + shell (":" separator)
awk '$9 == 500' access.log                        # lines where status is 500
awk '$9 >= 500 {print $1, $7}' access.log         # IP + URL for every 5xx
awk -F: '$3 >= 1000 {print $1}' /etc/passwd       # human users (UID ≥ 1000)
awk 'NR==5' file.txt                              # just line 5
awk '{print $NF}' file.txt                        # last field of each line

# Calculations
awk '{sum += $10} END {print sum/1024/1024 " MB served"}' access.log
awk '{count[$9]++} END {for (s in count) print s, count[s]}' access.log   # count by status

# df: show filesystems above 80% use
df -h | awk 'NR>1 && $5+0 > 80 {print $6, $5}'
```

```text
/var 91%
```

### Common Pitfalls

- **Double quotes around the program:** the shell expands `$1` before awk sees it. **Always use single quotes** around awk programs.
- **Comparing `"91%"` as a number:** `$5+0` converts `91%` into `91`.
- **Log formats differ:** check which field is which with `awk '{print NF": "$0}' | head -3` before trusting `$9`.

### Quick Summary

- `awk '{print $N}'` columns · `-F:` separator · `'$9==500'` filter · `END{}` totals · `count[$x]++` group-by

---

## 8. Feeding Arguments: `xargs`

### Core Concept

Some commands read **stdin** (`grep`, `sort`). Others only accept **arguments** (`rm`, `chmod`, `gzip`). **`xargs`** turns lines of input into **arguments** for a command.

### Practical Examples

```bash
find /var/log -name '*.log' -mtime +30 | xargs gzip            # gzip each old log
cat servers.txt | xargs -I {} ssh {} uptime                     # run a command per line ({} = the line)
pgrep -f old-worker | xargs -r kill                             # -r: don't run if the input is empty
find . -name '*.tmp' -print0 | xargs -0 rm                      # SAFE with spaces in filenames
cat urls.txt | xargs -n 1 -P 4 curl -sO                         # 1 arg per call, 4 in parallel
```

| Flag | Meaning |
|---|---|
| `-I {}` | Replace `{}` with each input line (one command per line) |
| `-n N` | At most N arguments per command |
| `-P N` | Run N commands in **parallel** |
| `-0` | Input is NUL-separated (pair it with `find -print0`) |
| `-r` | Don't run at all if the input is empty (GNU) |
| `-p` | Ask before each command |

### Common Pitfalls

- **Filenames with spaces** are split into separate arguments. Always use `find ... -print0 | xargs -0`.
- **Destructive commands:** preview first with `xargs echo rm` (prints the commands instead of running them).

---

## 9. Comparing: `diff`

```bash
diff old.conf new.conf                  # line-by-line differences
diff -u old.conf new.conf               # "unified" format (the format git and patches use)
diff -r dir1/ dir2/                     # compare whole directories
diff <(sort a.txt) <(sort b.txt)        # compare command outputs (process substitution)
```

```text
--- old.conf
+++ new.conf
@@ -3 +3 @@
-worker_processes 2;
+worker_processes auto;
```

`-` lines are only in the first file, `+` lines only in the second. Useful after a restore (see [Backups](05-tar-compression-backups.md#5-inspecting--extracting-archives)) or before deploying a config change.

---

## 10. Real-World Recipes

```bash
# Top 10 client IPs
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# Top 10 URLs returning 500
awk '$9 == 500 {print $7}' access.log | sort | uniq -c | sort -rn | head

# Requests per minute (from the [15/Dec/2026:10:01:12 timestamp)
awk '{print substr($4, 2, 17)}' access.log | uniq -c | tail

# Failed SSH logins by IP (Debian/Ubuntu auth log)
grep 'Failed password' /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head

# All human users and their shells
awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $7}' /etc/passwd

# Biggest directories under /var
sudo du -sh /var/* 2>/dev/null | sort -rh | head

# Replace a value across many config files (preview, then apply)
grep -rl 'old.example.com' /etc/app/
grep -rl 'old.example.com' /etc/app/ | xargs sed -i 's/old\.example\.com/new.example.com/g'

# Turn a list into a comma-separated line
cut -d: -f1 /etc/passwd | paste -sd, -
```

---

## 11. Cheat Sheet

| Tool | Job | Must-know usage |
|---|---|---|
| `less` | Read big files | `/search`, `G`, `q`, `F` |
| `wc` | Count | `wc -l` |
| `cut` | Columns (single-char delimiter) | `cut -d: -f1,7` |
| `sort` | Order | `-n` · `-h` · `-r` · `-k3` · `-t:` · `-u` |
| `uniq` | Collapse/count duplicates | `sort \| uniq -c \| sort -rn` |
| `tr` | Characters | `tr 'a-z' 'A-Z'` · `tr -d '\r'` · `tr -s ' '` |
| `sed` | Replace / delete / print lines | `s/a/b/g` · `-i.bak` · `-n '10,20p'` · `'/^#/d'` |
| `awk` | Fields, filters, maths | `'{print $1}'` · `-F:` · `'$9>=500'` · `END{print sum}` |
| `xargs` | stdin → arguments | `-I {}` · `-0` · `-P 4` · `-r` |
| `diff` | Compare | `diff -u a b` · `diff -r dir1 dir2` |
| `paste` | Join lines | `paste -sd, -` |
| `column` | Align columns | `column -t -s:` |
