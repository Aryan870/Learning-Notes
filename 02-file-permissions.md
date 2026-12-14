# Linux File Permissions

> **The DevOps perspective: `chmod`, `chown`, ACLs and special bits.**
>
> Previous: [File System Hierarchy](01-file-system.md) · Next: [User & Group Management](03-user-group-management.md)

> ⚠️ **Production reality:** permissions decide **who can do what** on a file or directory. Permission mistakes are one of the most common causes of production outages. These notes treat it as a rule of thumb that **90% of outages** come from permission mistakes. Whatever the exact figure, they're almost entirely **preventable**. This section isn't optional knowledge.

## Table of Contents

1. [Permission Model: Actors & Rights](#1-permission-model-actors--rights)
2. [Reading `ls -l` Output](#2-reading-ls--l-output)
3. [File vs Directory Permissions](#3-file-vs-directory-permissions)
4. [Numeric (Octal) Permissions](#4-numeric-octal-permissions)
5. [`chmod`: Changing Permissions](#5-chmod-changing-permissions)
6. [`chown` & `chgrp`: Changing Ownership](#6-chown--chgrp-changing-ownership)
7. [Default Permissions: `umask`](#7-default-permissions-umask)
8. [Special Permission Bits: SUID, SGID, Sticky](#8-special-permission-bits-suid-sgid-sticky)
9. [ACL: Access Control Lists](#9-acl-access-control-lists)
10. ["Permission Denied": Debug Workflow](#10-permission-denied-debug-workflow)
11. [Production Checklist & Cheat Sheet](#11-production-checklist--cheat-sheet)

---

## 1. Permission Model: Actors & Rights

### Core Concept

Every file and directory in Linux has exactly **3 actors** and **3 permission types**. Every access decision combines these two dimensions.

**Why it exists:** Linux was built as a **multi-user** system. Many people and services share one machine, so the system needs a simple, fast way to decide who may read, change or run each file.

**3 actors (who):**

| Symbol | Name | Scope |
|---|---|---|
| **u** | **Owner** (user) | The user who owns the file (usually whoever created it) |
| **g** | **Group** | Users who share the file's group assignment |
| **o** | **Others** | Everyone else on the system |

**3 permissions (what):**

| Symbol | Permission | Meaning |
|---|---|---|
| **r** | **Read** | View file content / list a directory |
| **w** | **Write** | Modify a file / create or delete entries in a directory |
| **x** | **Execute** | Run a file as a program / enter a directory |

### How It Works

Analogy: a file is a **room**, and its permissions are three **keycards**: one for the owner, one for a team (the group), and one for visitors (others). Each keycard can open up to three doors: *look* (r), *change* (w), and *use/enter* (x).

> **Note:** *Added.* **The kernel checks only ONE class, in order.** The diagram and explanation below were added.

```mermaid
flowchart TD
    A[Process wants to access a file] --> R{Is the process running as root?}
    R -- Yes --> OK[Allowed - root bypasses most checks]
    R -- No --> B{Is the user the owner?}
    B -- Yes --> U[Use OWNER bits only]
    B -- No --> C{Is the user in the file's group?}
    C -- Yes --> G[Use GROUP bits only]
    C -- No --> O[Use OTHERS bits]
```

The classes are **not** combined. If a file is `---rwxrwx`, its **owner** is denied access, even though everyone else has full access. The owner match wins first, and the owner bits are empty. (One exception to root's bypass: root can only *execute* a file if at least one `x` bit is set.)

### Quick Summary

- **Who:** `u` owner · `g` group · `o` others (`a` = all three)
- **What:** `r` read · `w` write · `x` execute
- Only the **first matching class** applies: owner → group → others.

---

## 2. Reading `ls -l` Output

### Core Concept

`ls -l` shows a file's **type, permissions, owner and group** in one line. This is the most important skill for diagnosing permission issues. Every engineer must be able to decode it instantly.

### How It Works

```bash
ls -l app.sh
```

```text
-rwxr-xr-- 1 aryan devops 1200 Jan 14 10:30 app.sh
```

Breaking down the permission string:

```text
-   rwx   r-x   r--
│    │     │     │
│    │     │     └── Others: r-- (read only)
│    │     └──────── Group:  r-x (read + execute)
│    └────────────── Owner:  rwx (full access)
└─────────────────── File type: - (regular file)
```

The full line:

```text
-rwxr-xr--  1  aryan  devops  1200  Jan 14 10:30  app.sh
│           │  │      │       │     │             └── name
│           │  │      │       │     └── last modified
│           │  │      │       └── size in bytes
│           │  │      └── group owner
│           │  └── user owner
│           └── hard link count
└── type + permissions
```

**File type (first character):**

| First Character | Type | DevOps Relevance |
|---|---|---|
| `-` | **Regular file** | Scripts, configs, binaries |
| `d` | **Directory** | Folders. The `x` bit is required to enter one |
| `l` | **Symbolic link** (link) | Aliases. Check the target with `ls -la` |
| `c` | **Character device** | Terminals (`/dev/tty`). Read/written as a stream |
| `b` | **Block device** | Disks (`/dev/sda`). Partitioned, formatted and mounted |

(Pipes `p` and sockets `s` are covered in [File System → File Types](01-file-system.md#4-file-types-in-ls--l).)

> **Note:** *Added.* A `-` inside the permission string means *"that permission is not granted."* A **`+`** at the end (`-rw-r--r--+`) means an **ACL** is set (see [Section 9](#9-acl-access-control-lists)). A **`.`** at the end means an SELinux security context is set.

### Practical Example

```bash
stat app.sh          # detailed view: octal mode, UID, GID, all timestamps
```

```text
  File: app.sh
  Size: 1200       Blocks: 8          IO Block: 4096   regular file
Access: (0754/-rwxr-xr--)  Uid: ( 1001/   aryan)   Gid: ( 1500/  devops)
Modify: 2026-01-14 10:30:00.000000000 +0530
```

```bash
stat -c '%a %U:%G %n' app.sh     # compact: 754 aryan:devops app.sh
```

### Common Pitfalls

- **Reading the group triplet as the owner's.** Count from the left after the type character, in groups of three: owner, group, others.
- **Forgetting that `ls -l dir` lists the directory's *contents*.** Use `ls -ld dir` to see the permissions of the directory itself.

### Quick Summary

- `[type][owner rwx][group rwx][others rwx]`
- `ls -ld` for a directory itself · `stat` for octal + UID/GID
- A trailing `+` means an ACL is present.

---

## 3. File vs Directory Permissions

### Core Concept

The same three letters mean **different things** on files and on directories. This is the **critical difference** that causes the most confusion.

### How It Works

A directory is really just a **list of names** (a table that maps filenames to the actual files). So:

| Permission | 📄 On a File | 📁 On a Directory |
|---|---|---|
| **r** | Read the file | **List** the filenames inside (`ls`) |
| **w** | Edit the file | **Create / delete / rename** files inside |
| **x** | Execute the file | **Enter** the directory (`cd`) and **access** files inside |

Analogy: a directory is a **phone book**. `r` = you can read the list of names. `x` = you can actually *call* a number. `w` = you can add or remove entries.

### Critical Gotcha: The Directory `x` Bit

| Directory bits | What you can do |
|---|---|
| **`r` without `x`** | You can **list** filenames (`ls`), but you can't **access or read** any file inside it. This trips up nearly every engineer once. |
| **`x` without `r`** | You can enter the directory and access files **if you know their exact names**, but `ls` shows nothing. |
| **Both `r` and `x`** | You can list **and** access files. Always verify both bits for service directories. |

**DevOps gotcha:** without `x` on a directory, you can't access the files inside, even if you have `r`.

### Practical Example

```bash
mkdir demo && echo "hello" > demo/file.txt
chmod 644 demo            # r but no x on the directory
ls demo
```

```text
ls: cannot access 'demo/file.txt': Permission denied
file.txt
```

```bash
cat demo/file.txt
```

```text
cat: demo/file.txt: Permission denied
```

```bash
chmod 755 demo && cat demo/file.txt     # → hello
```

> **Note:** *Added.* **Deleting a file depends on the *directory's* permissions, not the file's.** If you have `w` + `x` on a directory, you can delete a file inside it even if the file itself is read-only and owned by someone else. This is exactly the problem the **sticky bit** solves (see [Section 8](#8-special-permission-bits-suid-sgid-sticky)).

### Common Pitfalls

- **Every parent directory needs `x`.** To read `/var/log/app/error.log`, the process needs `x` on `/`, `/var`, `/var/log` **and** `/var/log/app`, plus `r` on the file itself. Check the whole path at once with `namei -l`.
- **Assuming a read-only file can't be deleted.** See the note above.

### Quick Summary

- File: `r` read · `w` edit · `x` run
- Directory: `r` list · `w` create/delete · `x` enter/access
- **Directories almost always need `r` and `x` together.**

---

## 4. Numeric (Octal) Permissions

### Core Concept

Each permission has a number. **Add them up** for each actor, and you get one digit per actor. Numeric mode is faster and more precise than symbolic mode. **You must know this.**

### How It Works

| Bit | Symbol | Value |
|---|---|---|
| Read | **r** | **4** |
| Write | **w** | **2** |
| Execute | **x** | **1** |
| None | **-** | **0** |

Add them:

| Permission | Value | Calculation |
|---|---|---|
| `rwx` | **7** | 4 + 2 + 1 |
| `rw-` | **6** | 4 + 2 |
| `r-x` | **5** | 4 + 1 |
| `r--` | **4** | 4 |
| `---` | **0** | 0 |

> **Note:** *Added.* Why 4, 2 and 1? They are **binary place values**: each permission is one bit (`rwx` = `111` in binary = 7). Every combination of three bits gives a unique sum from 0 to 7, so one digit can describe one actor exactly.

Example:

```bash
chmod 755 app.sh
```

Means:

```text
Owner  → rwx (7)
Group  → r-x (5)
Others → r-x (5)
```

**Mental model, decoding any number instantly:**
- `chmod 764` → owner = 7 (`rwx`), group = 6 (`rw-`), others = 4 (`r--`) → owner full, group read/write, others read-only.
- `chmod 600` → owner = 6 (`rw-`), group = 0 (`---`), others = 0 (`---`) → only the owner can read/write. **Required for SSH private keys.**

### Common Combinations

| Octal | Symbolic | Common Use |
|---|---|---|
| **777** | `rwxrwxrwx` | ⚠️ **Never in prod**: world-writable |
| **755** | `rwxr-xr-x` | Scripts, directories, public binaries |
| **750** | `rwxr-x---` | Service directories: the group can read |
| **700** | `rwx------` | Private directories, the `~/.ssh` directory |
| **644** | `rw-r--r--` | Config files, web content |
| **640** | `rw-r-----` | Sensitive configs (group-only read) |
| **600** | `rw-------` | Private keys, credentials |
| **400** | `r--------` | Read-only secrets: no accidental writes |

### Common Pitfalls

- **"Fixing" errors with `chmod 777`.** It hides the real problem (wrong owner or group) and lets *anyone* modify the file. Fix the ownership instead.
- **Forgetting `x` on directories:** `644` on a directory makes it unusable. Directories usually need `755`/`750`/`700`.

### Quick Summary

- `r=4 w=2 x=1`, added per actor → three digits: **owner, group, others**.
- Memorize: **755** dirs/scripts · **644** files · **600** keys · **700** private dirs · **never 777**.

---

## 5. `chmod`: Changing Permissions

### Core Concept

**`chmod`** (*change mode*) sets permissions. It has two styles: **symbolic** (letters, good for small changes) and **numeric** (digits, sets everything at once).

### How It Works

**Symbolic syntax:** `chmod [who][operator][permissions] file`

| Part | Options |
|---|---|
| who | `u` owner · `g` group · `o` others · `a` all |
| operator | `+` add · `-` remove · `=` set exactly |
| permissions | `r` · `w` · `x` |

### Practical Examples

| Mode | Command | Effect |
|---|---|---|
| Symbolic | `chmod u+x deploy.sh` | Add execute for owner only |
| Symbolic | `chmod g+rw config.yml` | Add read + write for group |
| Symbolic | `chmod o-r secrets.txt` | Remove read from others |
| Symbolic | `chmod a+x script.sh` | Add execute for ALL (`a` = all) |
| Symbolic | `chmod u=rwx,g=rx,o= file` | Set exact permissions symbolically |
| Numeric | `chmod 644 config.yml` | Owner rw, group r, others r: standard config |
| Numeric | `chmod 755 deploy.sh` | Owner rwx, group rx, others rx: standard script |
| Recursive | `chmod -R 755 /var/www` | Apply to a directory and all its contents |

```bash
ls -l deploy.sh          # -rw-r--r-- 1 aryan aryan 210 Jan 14 deploy.sh
chmod u+x deploy.sh
ls -l deploy.sh          # -rwxr--r-- 1 aryan aryan 210 Jan 14 deploy.sh
./deploy.sh              # now it runs
```

> **Note:** *Added.* Useful flags:
>
> | Flag | Effect |
> |---|---|
> | `-R` | Recursive |
> | `-v` | Verbose: print every change |
> | `-c` | Print only files that actually changed |
> | `--reference=ref_file` | Copy permissions from another file |
>
> A capital **`X`** in symbolic mode (`chmod -R a+X dir`) adds execute **only to directories** (and to files that already have an `x` somewhere). It's a one-line way to fix directory access without making every file executable.

### Common Pitfalls

**`chmod -R 755` on a directory with files** makes **ALL** files executable, which is wrong for data files. Use `find` to apply permissions selectively:

```bash
# Set directories to 755 and files to 644: the correct pattern
find /var/www -type d -exec chmod 755 {} \;
find /var/www -type f -exec chmod 644 {} \;
```

(Use `{} +` instead of `{} \;` to run much faster on large trees, because it batches many files into one `chmod` call.)

- Only the file's **owner** (or root) can `chmod` it. Being in the group isn't enough.

### Quick Summary

- Symbolic: `chmod u+x`, `g+rw`, `o-r`, `a+x`, `u=rwx,g=rx,o=`
- Numeric: `chmod 644` / `755` / `600`
- **Never** use a blanket `chmod -R` on mixed content. Use `find -type d` / `-type f`.

---

## 6. `chown` & `chgrp`: Changing Ownership

### Core Concept

Every file has an **owner** and a **group**. Permissions mean nothing if the owner or group is wrong. **Always verify ownership before debugging permissions.**

### How It Works

- **`chown`** (*change owner*) sets the owner, the group, or both.
- **`chgrp`** (*change group*) sets only the group.
- Changing a file's owner requires **root** (`sudo`). A normal user may change a file's group only to a group they belong to.

### Practical Examples

```bash
chown aryan app.sh                 # change owner only
chown aryan:devops app.sh          # change owner AND group
chown :devops app.sh               # change group only (same as chgrp)
chgrp devops app.sh                # change group only
chown -R nginx:nginx /var/www/     # recursive: common for web server setup

# Verify ownership
ls -la app.sh
stat app.sh                        # detailed: shows UID, GID, all timestamps
```

**Real-world scenarios:**

| Scenario | Correct Command | Why |
|---|---|---|
| Deploy app as the nginx user | `chown -R nginx:nginx /var/www/html` | The web server must own its files to serve them |
| Jenkins needs to write to `/opt/app` | `chown -R jenkins:jenkins /opt/app` | The CI runner user must own its build directory |
| Shared config for group `devops` | `chown root:devops /etc/app.conf && chmod 640 /etc/app.conf` | Root owns it, the devops group reads it, others see nothing |
| SSH key security | `chown $USER ~/.ssh/id_rsa && chmod 600 ~/.ssh/id_rsa` | SSH refuses keys not owned by the connecting user |

> **Note:** *Added.* The web server user is named **`www-data`** on Debian/Ubuntu and **`nginx`** or **`apache`** on RHEL-family systems. Check before you `chown`:
>
> ```bash
> ps -o user= -C nginx | sort -u     # which user(s) the nginx processes run as
> ```

### Common Pitfalls

- **`chown -R` on the wrong path**, e.g. a stray space in `chown -R app:app / opt/app`, recursively changes ownership of the entire system. Double-check before pressing Enter.
- **Editing a file as root can silently change its ownership** (some editors and `cp` create new files owned by root). Re-check with `ls -l` after editing service files.

### Quick Summary

- `chown user file` · `chown user:group file` · `chown :group file` · `chgrp group file`
- `-R` = recursive. Verify with `ls -l` or `stat`.
- **Fix ownership first, permissions second.**

---

## 7. Default Permissions: `umask`

> **Note:** *Added.* This whole section is new. `umask` explains *why* new files start out as `644` and new directories as `755`. That question comes up the moment you start creating files.

### Core Concept

The **umask** is a "permission filter" that decides the **default permissions** of new files and directories. It lists the bits to **remove**.

### How It Works

- New **files** start from `666` (no execute, for safety). New **directories** start from `777`.
- The umask's bits are **removed** from that starting point.

| umask | New file | New directory | Typical for |
|---|---|---|---|
| `022` | `644` (`rw-r--r--`) | `755` (`rwxr-xr-x`) | root, and most distros' default |
| `002` | `664` (`rw-rw-r--`) | `775` (`rwxrwxr-x`) | normal users on many distros (group-friendly) |
| `077` | `600` (`rw-------`) | `700` (`rwx------`) | private / security-sensitive accounts |

### Practical Example

```bash
umask              # → 0022
touch new.txt && mkdir newdir
ls -ld new.txt newdir
```

```text
-rw-r--r-- 1 aryan aryan    0 Dec 14 11:00 new.txt
drwxr-xr-x 2 aryan aryan 4096 Dec 14 11:00 newdir
```

```bash
umask 077          # stricter for this shell session only
```

### Common Pitfalls

- `umask` only affects **new** files. It never changes existing ones.
- Running `umask` in a shell lasts only for that session. To make it permanent, set it in `~/.bashrc` (per user), or set `UMask=` in a systemd unit (per service).

### Quick Summary

- Files start at `666`, directories at `777`. The **umask subtracts** from those.
- `022` → `644` / `755`.

---

## 8. Special Permission Bits: SUID, SGID, Sticky

### Core Concept

These three bits **extend the standard model** for situations that `rwx` can't handle. They appear in the **4th (leading) digit** of a 4-digit octal number, or in the **`x` position** of `ls -l` output.

| Bit | Octal Prefix | Shows in `ls -l` as | Effect |
|---|---|---|---|
| 🔴 **SUID** (Set User ID) | **4**xxx | `s` in the **owner** `x` position | A binary runs with the file **owner's** privileges, not the caller's |
| 🟠 **SGID** (Set Group ID) | **2**xxx | `s` in the **group** `x` position | **Files:** run with the file **group's** privileges. **Directories:** new files **inherit the directory's group** automatically |
| 🟢 **Sticky Bit** | **1**xxx | `t` in the **others** `x` position | Only the file's **owner** (or the directory owner, or root) can **delete/rename** files in the directory, even if others have write access |

### How It Works

**🔴 SUID:** the classic example is `/usr/bin/passwd`. Normal users need to change their own password, which is stored in `/etc/shadow`, a file only root can write. `passwd` is owned by root and has SUID set, so **it runs as root** for anyone who launches it. It's carefully written to change *only* the caller's own password.

```bash
ls -l /usr/bin/passwd
```

```text
-rwsr-xr-x 1 root root 64152 May 30  2024 /usr/bin/passwd
   ↑ s = SUID
```

```bash
chmod 4755 file        # SUID + rwxr-xr-x
chmod u+s file         # symbolic equivalent
```

**🟠 SGID on a directory:** ideal for **shared project directories**. Every file created inside belongs to the team's group automatically, instead of each user's own primary group.

```bash
chmod 2775 /shared/dir   # SGID + rwxrwxr-x
chmod g+s /shared/dir    # symbolic equivalent
ls -ld /shared/dir
```

```text
drwxrwsr-x 2 root devops 4096 Dec 14 11:00 /shared/dir
      ↑ s = SGID
```

(These notes also use `chmod 2755 dir`. That sets SGID with group `r-x`. Use `2775` if group members also need to **create** files there.)

**🟢 Sticky bit:** used on **`/tmp`** and **shared upload directories**. Everyone can write files there, but nobody can delete anyone else's.

```bash
ls -ld /tmp
```

```text
drwxrwxrwt 18 root root 4096 Dec 14 11:00 /tmp
         ↑ t = sticky
```

```bash
chmod 1777 /tmp          # sticky + world-writable: the standard for /tmp
chmod o+t dir            # symbolic equivalent
```

> **Note:** *Added.* The sticky bit only matters on directories that **other users can write to**. The `chmod 1755 dir` example in these notes is valid syntax, but with `755` only the owner can write anyway, so the sticky bit has nothing to protect. The real-world pattern is **`1777`** (or `1770` for a group-shared directory).

> **Note:** *Added.* **Capital `S` / `T`:** if the special bit is set but the underlying `x` is **not**, `ls` shows a capital letter (`rwSr--r--`). That usually means a misconfiguration, because the bit has no useful effect without `x`.

### Common Pitfalls

- **SUID is a major security risk.** An SUID-root binary with a bug gives an attacker root. Only use it on trusted, purpose-built binaries.
- **SUID on shell scripts:** Linux **ignores** SUID on interpreted scripts (bash, Python) because they can't be made safe. Use a narrowly scoped `sudo` rule instead (see [User & Group Management](03-user-group-management.md)).
- **Audit SUID/SGID files regularly:**

  ```bash
  sudo find / -xdev -perm -4000 -type f 2>/dev/null    # all SUID files
  sudo find / -xdev -perm -2000 -type f 2>/dev/null    # all SGID files
  ```

### Quick Summary

| Bit | Octal | Symbolic | Where you see it | Typical use |
|---|---|---|---|---|
| SUID | `4` | `u+s` | `rwsr-xr-x` | `/usr/bin/passwd` |
| SGID | `2` | `g+s` | `rwxr-sr-x` | Shared team directories |
| Sticky | `1` | `o+t` | `rwxrwxrwt` | `/tmp`, upload directories |

---

## 9. ACL: Access Control Lists

### Core Concept

Standard `ugo` permissions allow only **one owner and one group**. **ACLs (Access Control Lists)** remove this limit. They allow **per-user and per-group** fine-grained access, which is essential in shared DevOps environments. Use them **when normal permissions are not enough**.

**DevOps use case:** give Jenkins access **without changing ownership**.

### How It Works

An ACL adds extra named entries on top of the normal permission bits:

```mermaid
flowchart LR
    F[app.conf] --> O["owner: aryan  rw-"]
    F --> G["group: devops  r--"]
    F --> J["user:jenkins  rw-  (ACL)"]
    F --> Q["group:qa  r--  (ACL)"]
    F --> X["others  ---"]
```

> **Note:** *Added.* ACLs also have a **mask**. It's an upper limit on what any named user, named group, or the owning group can get. If `getfacl` shows `#effective:r--` next to an entry, the mask is cutting that entry's permissions down. Running `chmod g=...` on a file with an ACL changes the **mask**, not the group entry. That surprises a lot of people.

### Practical Examples

```bash
# Check whether an ACL is set (+ at the end of the permissions = ACL active)
ls -l file.txt
```

```text
-rw-r--r--+ 1 aryan devops 512 Jan 14 file.txt
```

```bash
# View the full ACL
getfacl file.txt
```

```text
# file: file.txt
# owner: aryan
# group: devops
user::rw-
user:jenkins:rw-
group::r--
group:qa:r--
mask::rw-
other::r--
```

```bash
setfacl -m u:jenkins:rw file.txt          # grant user 'jenkins' read+write without changing ownership
setfacl -m u:john:rw file                 # give user john access
setfacl -m g:qa:r file.txt                # grant group 'qa' read access
setfacl -x u:jenkins file.txt             # remove a specific ACL entry
setfacl -x u:john file                    # remove john's entry
setfacl -b file.txt                       # remove ALL ACL entries (back to standard permissions)
setfacl -d -m u:jenkins:rw /opt/app/      # default ACL on a directory (inherited by new files)
```

| Flag | Meaning |
|---|---|
| `-m` | **Modify**: add or change an entry |
| `-x` | Remove one entry |
| `-b` | Remove **all** ACL entries |
| `-d` | Set a **default** ACL (directories only; inherited by new files) |
| `-R` | Recursive |

**Real-world uses:**

| Use Case | ACL Command | Why Not Standard Permissions? |
|---|---|---|
| Give Jenkins access to a config | `setfacl -m u:jenkins:rw /etc/app.conf` | `chown` would change ownership. An ACL adds access non-destructively |
| CI reads build output | `setfacl -m u:ci-runner:rx /opt/build/` | Multiple actors need different access to the same directory |
| New files auto-grant group access | `setfacl -d -m g:devops:rw /shared/` | A default ACL removes the need to `chmod` every new file |
| Audit who has access | `getfacl -R /etc/secrets/` | `ls -l` only shows one owner/group. The ACL shows the full picture |

### Common Pitfalls

- **Forgetting the `+`:** if permissions look correct but access behaves strangely, look for a `+` in `ls -l` and run `getfacl`.
- **`setfacl -d` only affects *new* files.** Apply to existing files too with `setfacl -R -m ...`.
- **Missing tools or filesystem support:** install the `acl` package if `getfacl` isn't found. Most modern filesystems (ext4, xfs) support ACLs out of the box.
- **Copying files can drop ACLs.** Use `cp -a` or `rsync -A` to preserve them.

### Quick Summary

- ACLs = **extra users/groups** on one file, without changing the owner.
- `getfacl` to view · `setfacl -m u:NAME:rw` to grant · `-x` to remove one · `-b` to remove all · `-d` for defaults.
- A `+` in `ls -l` = an ACL is present.

---

## 10. "Permission Denied": Debug Workflow

### Core Concept

**Problem:** the app says **`Permission denied`**.

A permission error is the end result of several layers: ownership, mode bits, parent directories, ACLs, and mandatory access control (SELinux/AppArmor). Check them **in order**, and you'll find the cause every time.

### How It Works

```mermaid
flowchart TD
    A["Permission denied"] --> B["1 - Find the exact path & error in logs"]
    B --> C["2 - Check file owner/group & mode: ls -l, stat"]
    C --> D["3 - Check x on EVERY parent directory: namei -l"]
    D --> E["4 - Which user does the process run as? ps / systemctl show"]
    E --> F["5 - Any ACL? Look for + then getfacl"]
    F --> G["6 - SELinux / AppArmor denying it?"]
```

**Quick debug steps:**

1. `ls -l`
2. Check the owner/group
3. Check the directory execute permission
4. Check SELinux / ACL

### Practical Example: Full Workflow

```bash
# Step 1: identify the error source
journalctl -xe | grep 'Permission denied'

# Step 2: check file permissions and ownership
ls -la /path/to/file
stat /path/to/file                    # shows UID, GID, octal mode

# Step 3: check EVERY directory in the path (x bit required at each level)
namei -l /var/log/app/error.log
```

```text
f: /var/log/app/error.log
drwxr-xr-x root   root   /
drwxr-xr-x root   root   var
drwxrwxr-x root   syslog log
drwx------ root   root   app          ← the nginx user can't enter this directory
-rw-r--r-- nginx  nginx  error.log
```

```bash
# Step 4: check which user the process runs as
ps aux | grep nginx                   # check the USER column
systemctl show nginx | grep User

# Step 5: check the ACL (look for + in ls -l output)
getfacl /path/to/file

# Step 6: check SELinux (if enforcing)
getenforce                            # Enforcing / Permissive / Disabled
sudo ausearch -m avc -ts recent       # recent SELinux denials
```

> **Note:** *Added.*
> - **Test as the service user directly.** This reproduces the exact problem: `sudo -u nginx cat /var/log/app/error.log`.
> - **Ubuntu/Debian use AppArmor instead of SELinux.** Check it with `sudo aa-status`, and look for `apparmor="DENIED"` in `journalctl -k` or `/var/log/syslog`.
> - **`systemctl show nginx | grep User`** prints an empty `User=` if the unit doesn't set one. That means it starts as root, though many daemons (like nginx) then switch their worker processes to another user. `ps` shows the truth.

### Common Pitfalls

- **Testing as root.** Root bypasses most permission checks, so "it works for me with sudo" proves nothing. Test as the real service user.
- **Adding a user to a group and expecting it to work immediately.** Group changes need a **new login** (or a service restart).
- **Reaching for `chmod 777`.** It's never the fix.
- **Filesystem mounted read-only or `noexec`:** check with `mount | grep /data`. Here you can get `Permission denied` even when the permissions look right.

### Quick Summary

1. Logs → 2. `ls -l`/`stat` → 3. `namei -l` → 4. Process user → 5. `getfacl` → 6. `getenforce` / `aa-status`

---

## 11. Production Checklist & Cheat Sheet

### ✅ Production Permission Checklist

- [ ] Can the service user **read** `/etc/<service>/` config?
- [ ] Can the app/service user **write** logs to `/var/log/<app>/`?
- [ ] Do scripts have the **execute** bit (`chmod +x`)?
- [ ] Is **group ownership** set correctly (especially for shared directories)?
- [ ] Are private keys at **600** or **400**?
- [ ] Are web-served files **NOT** world-writable (no `777`)?
- [ ] Are SUID/SGID bits **audited and justified**?

### ⚡ Common Fixes

| Symptom | Fix |
|---|---|
| Service can't read its config | `chown root:svc /etc/app.conf && chmod 640 /etc/app.conf` |
| App can't write logs | `chown svc:svc /var/log/app/ && chmod 755 /var/log/app/` |
| Script won't run | `chmod +x /opt/scripts/deploy.sh` |
| SSH key rejected | `chmod 600 ~/.ssh/id_rsa && chown $USER ~/.ssh/id_rsa` |
| Upload directory has wrong permissions | `chmod 1777 /var/uploads/` (sticky bit) |

> **Note:** *Added.* SSH is strict about the whole chain: `~/.ssh` must be `700`, `authorized_keys` `600`, private keys `600`, and your **home directory must not be group- or world-writable**. If any of these is wrong, SSH silently ignores your key and falls back to asking for a password.

### Master Cheat Sheet

| Task | Command |
|---|---|
| View permissions | `ls -l file` · `ls -ld dir` |
| View octal mode + owner | `stat -c '%a %U:%G' file` |
| Make a script executable | `chmod +x script.sh` |
| Standard file / directory | `chmod 644 file` · `chmod 755 dir` |
| Private key | `chmod 600 key` |
| Fix a web tree correctly | `find DIR -type d -exec chmod 755 {} +` · `find DIR -type f -exec chmod 644 {} +` |
| Change owner + group | `chown user:group file` (`-R` for recursive) |
| Change group only | `chgrp group file` |
| See default permissions | `umask` |
| Shared team directory | `chgrp devops dir && chmod 2775 dir` |
| World-writable but safe | `chmod 1777 dir` |
| Grant one extra user | `setfacl -m u:jenkins:rw file` |
| View the ACL | `getfacl file` |
| Debug the full path | `namei -l /path/to/file` |
| Test as the service user | `sudo -u svc cat /path/to/file` |
| Find SUID files | `sudo find / -xdev -perm -4000 -type f` |
