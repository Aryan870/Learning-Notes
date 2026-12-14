# User & Group Management

> **`useradd` · `groupadd` · `sudo` · `/etc/passwd`, the DevOps way.**
>
> Previous: [File Permissions](02-file-permissions.md)

> ⚠️ **Production stakes:** wrong user/group setup = **service failures, broken deployments and open security vulnerabilities**. This isn't theoretical. It affects every running system.

In production:

- **Apps run as users**
- **Permissions are granted via groups**
- **Root access is tightly controlled**

If you mess this up → security risk or broken deployments.

## Table of Contents

1. [Users, Groups and IDs: The Big Picture](#1-users-groups-and-ids-the-big-picture)
2. [Linux User Types](#2-linux-user-types)
3. [Critical User Files: `/etc/passwd`, `/etc/shadow`, `/etc/group`](#3-critical-user-files-etcpasswd-etcshadow-etcgroup)
4. [Creating Users](#4-creating-users)
5. [Modifying Users](#5-modifying-users)
6. [Switching Users](#6-switching-users)
7. [Deleting Users](#7-deleting-users)
8. [Group Management: How DevOps Scales Access](#8-group-management-how-devops-scales-access)
9. [`sudo`: Controlled Privilege Escalation](#9-sudo-controlled-privilege-escalation)
10. [DevOps Security Principles](#10-devops-security-principles)
11. [Quick Reference Cheat Sheet](#11-quick-reference-cheat-sheet)

---

## 1. Users, Groups and IDs: The Big Picture

> **Note:** *Added.* This section is new. It ties together how users, groups and file permissions connect before diving into the commands.

### Core Concept

- A **user** is an identity that runs processes and owns files. It could be a person, or a service like `nginx`.
- A **group** is a named collection of users. You grant permissions to the group once, and every member gets them.
- The kernel doesn't actually use names. It uses numbers: the **UID** (User ID) and **GID** (Group ID). Names are just labels looked up in `/etc/passwd` and `/etc/group`.

Every user has:
- exactly **one primary group** (stored in `/etc/passwd`; the default group for new files), and
- **zero or more supplementary groups** (listed in `/etc/group`; give extra access).

### How It Works

```mermaid
flowchart LR
    U1[aryan] --> G[devops group]
    U2[john] --> G
    U3[jenkins] --> G
    G -->|"group owner, rwx (770)"| D["/var/log/app"]
```

Analogy: users are **employees**, groups are **departments**, and permissions are **badge access**. You don't program each badge for each door. You give the department access to the door and add people to the department.

### Practical Example

```bash
id                 # who am I, and which groups am I in?
```

```text
uid=1001(aryan) gid=1001(aryan) groups=1001(aryan),27(sudo),1500(devops)
```

```bash
whoami             # → aryan
```

### Quick Summary

- Kernel = **numbers** (UID/GID). Humans = **names**.
- One **primary** group + any number of **supplementary** groups.
- **Users get access by joining groups.**

---

## 2. Linux User Types

### Core Concept

Linux users fall into **3 categories**. Understanding their purpose prevents the most common security anti-patterns.

| | 🔴 **Root User** | 🟠 **System Users** | 🟢 **Normal Users** |
|---|---|---|---|
| **UID** | **0** | **1–999** | **1000+** |
| **Purpose** | **Full, unrestricted** system control. Used **only for admin tasks** | Used by **services** (`nginx`, `docker`, `mysql`). Created by packages at install time | **Human operators / SSH users** and **CI/CD users** (`jenkins`, `gitlab-ci`) |
| **Login shell** | `/bin/bash` | **Usually none:** `/sbin/nologin` | `/bin/bash` or `/bin/sh` |
| **Notes** | No permission checks apply. The prompt shows `#` instead of `$` | ✅ Each service = an isolated user | ✅ Least privilege always |
| **Rule** | ⛔ **Never run apps as root** | | |

### How It Works

Why should every service get its own user? **Blast radius.** If an attacker breaks into nginx running as the `nginx` user, they can only touch what `nginx` can touch. If nginx runs as **root**, they own the whole machine.

> **Note:** *Added.* The UID ranges are set in **`/etc/login.defs`** (`UID_MIN`, `SYS_UID_MIN`, ...). They vary slightly by distro. For example, Debian reserves `0–99` for statically allocated system accounts and uses `100–999` for dynamic ones. Older RHEL versions used `500+` for normal users. Check yours:
>
> ```bash
> grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' /etc/login.defs
> ```

### Practical Example

```bash
getent passwd root nginx aryan
```

```text
root:x:0:0:root:/root:/bin/bash
nginx:x:101:101:nginx user:/var/cache/nginx:/sbin/nologin
aryan:x:1001:1001:Aryan Dev:/home/aryan:/bin/bash
```

### Common Pitfalls

- **Running applications as root** "because it was easier." It's the #1 user-management security mistake.
- **Giving service accounts a real shell.** If a service account doesn't need interactive login, set `/sbin/nologin` (or `/usr/sbin/nologin` on Debian/Ubuntu).

### Quick Summary

- **Root** = UID 0, everything allowed, admin tasks only.
- **System** = UID 1–999, one per service, no login shell.
- **Normal** = UID 1000+, humans and CI users.
- **DevOps best practice: never run applications as root.**

---

## 3. Critical User Files: `/etc/passwd`, `/etc/shadow`, `/etc/group`

### Core Concept

These files are the **source of truth for user identity**. Every engineer must know their structure. (**Very important.**)

### 3.1 `/etc/passwd`: User Account Database (World-Readable)

**Format:** 7 fields separated by `:`

```text
username:password:UID:GID:comment:home:shell
```

```text
aryan:x:1001:1001:Aryan Dev:/home/aryan:/bin/bash
nginx:x:101:101:nginx user:/var/cache/nginx:/sbin/nologin
jenkins:x:1005:1005:Jenkins CI:/home/jenkins:/bin/bash
```

| Field | Example | Meaning |
|---|---|---|
| **username** | `aryan` | Login name, used in all permission lookups |
| **password** | `x` | `x` means the password is in `/etc/shadow` (never plain text) |
| **UID** | `1001` | Numeric user ID. The kernel uses this, not the name |
| **GID** | `1001` | **Primary group** ID, the default group for new files |
| **comment** | `Aryan Dev` | **GECOS** field: display name, phone, etc. Often empty |
| **home** | `/home/aryan` | Home directory, set as `$HOME` on login |
| **shell** | `/bin/bash` | Login shell. `/sbin/nologin` = system user that can't log in interactively |

> **Note:** *Correction.* The original example `aryan:x:1001:1001:/home/aryan:/bin/bash` has only **6** fields. It's missing the **comment (GECOS)** field. When the comment is empty, the line still keeps the separator, so you get two colons in a row: `aryan:x:1001:1001::/home/aryan:/bin/bash`.

### 3.2 `/etc/shadow`: Encrypted Password Store (Root-Only)

- Stores **password hashes** (one-way scrambled, not reversible "encryption"), plus password-ageing rules.
- **Root-only access.**

**Format:**

```text
username:hashed_pw:last_change:min:max:warn:inactive:expire
```

```text
aryan:$6$salt$hashedpassword...:19740:0:99999:7:::
       └── $6$ = SHA-512 hash algorithm
```

| Field | Example | Meaning |
|---|---|---|
| `hashed_pw` | `$6$...` | The hash. `!` or `*` at the start = **locked** / no password login |
| `last_change` | `19740` | Days since **1 Jan 1970** that the password was last changed |
| `min` / `max` | `0` / `99999` | Minimum / maximum days between password changes |
| `warn` | `7` | Days of warning before the password expires |
| `inactive` / `expire` | (empty) | Grace period after expiry / account expiry date |

> **Note:** *Added.* Hash prefixes you'll see: `$6$` = SHA-512, `$y$` = **yescrypt** (the default on newer Debian, Ubuntu and Fedora), `$5$` = SHA-256, `$1$` = MD5 (obsolete and insecure). View or change ageing rules in a readable form with `sudo chage -l aryan`.

**💡 Engineering insight: why two files?**
- `/etc/passwd` **must be world-readable** so any process can turn a UID into a username (that's how `ls -l` shows `aryan` instead of `1001`). `/etc/shadow` stores the **hashes** and is readable by **root only**. This split is a **deliberate security boundary**.
- **A leaked shadow file allows an offline brute-force attack.** Audit `/etc/shadow` permissions regularly: they must be `000` (RHEL-family) or `640 root:shadow` (Debian/Ubuntu).

### 3.3 `/etc/group`: Group Database

> **Note:** *Added.* The group file's format, since the group commands below all edit it.

```text
group_name:password:GID:member_list
devops:x:1500:aryan,john,jenkins
```

The member list shows **supplementary** members only. A user whose *primary* group is `devops` won't appear in this list. Use `id user` for the complete picture.

### Practical Examples

```bash
grep aryan /etc/passwd        # check a user's properties
getent passwd aryan           # better: also checks LDAP/SSSD directory users
sudo grep aryan /etc/shadow   # needs root
ls -l /etc/passwd /etc/shadow
```

```text
-rw-r--r-- 1 root root   2847 Dec 10 09:12 /etc/passwd
-rw-r----- 1 root shadow 1563 Dec 10 09:12 /etc/shadow
```

### Common Pitfalls

- **Editing these files by hand with a normal editor.** A typo can lock everyone out. Use `useradd`/`usermod`/`groupmod`, or **`vipw`** / **`vigr`**, which lock the file and check it.
- **Thinking the `x` in `/etc/passwd` is the password.** It's a placeholder meaning *look in `/etc/shadow`*.

### Quick Summary

- `/etc/passwd` → **who exists** (7 fields, world-readable)
- `/etc/shadow` → **password hashes** (root-only)
- `/etc/group` → **groups and members**

---

## 4. Creating Users

### Core Concept

**`useradd`** creates an account. **`passwd`** sets its password.

### How It Works

What happens internally:

```mermaid
flowchart TD
    A["useradd -m aryan"] --> B["Entry added to /etc/passwd"]
    A --> C["Entry added to /etc/shadow (locked until passwd is set)"]
    A --> D["Primary group 'aryan' added to /etc/group"]
    A --> E["Home directory /home/aryan created (with -m)"]
    E --> F["Starter dotfiles copied from /etc/skel"]
    G["passwd aryan"] --> H["Password hash stored in /etc/shadow"]
```

- Entry added to **`/etc/passwd`**
- Password hash stored in **`/etc/shadow`**
- Home directory created (**if `-m`**)

### Practical Examples

```bash
# Basic creation (no home directory by default on some distros)
useradd aryan
passwd aryan

# Production-grade: explicit options
useradd -m -d /home/aryan -s /bin/bash -c 'Aryan Dev' -G devops aryan

# Create a system user for a service (no login shell, no home)
useradd --system --no-create-home --shell /sbin/nologin myapp

# Verify creation
id aryan                  # shows UID, GID, all groups
grep aryan /etc/passwd    # verify the entry
```

```text
uid=1001(aryan) gid=1001(aryan) groups=1001(aryan),1500(devops)
aryan:x:1001:1001:Aryan Dev:/home/aryan:/bin/bash
```

| Flag | Meaning |
|---|---|
| `-m` | **Create** the home directory |
| `-d /path` | Home directory path |
| `-s /bin/bash` | Login **shell** |
| `-c 'text'` | **Comment** (GECOS / full name) |
| `-G group1,group2` | **Supplementary groups** to add the user to |
| `-g group` | Set the **primary** group (instead of a new one with the same name) |
| `-u 1050` | Set a specific UID |
| `--system` / `-r` | Create a **system** account (UID < 1000) |
| `--no-create-home` / `-M` | Don't create a home directory |

> **Note:** *Added.*
> - **Debian/Ubuntu** also have **`adduser`**, a friendlier interactive wrapper that creates the home directory, sets the shell and asks for a password in one go. `useradd` works the same everywhere, so it's the better choice for scripts.
> - `useradd` and `passwd <user>` need **root**. Prefix them with `sudo` as a normal user.

### Common Pitfalls

- **No home directory:** on Debian/Ubuntu, plain `useradd` creates **no home** and sets the shell to `/bin/sh`. Always pass `-m -s /bin/bash` (RHEL creates the home by default, but being explicit is portable).
- **Forgetting to set a password:** a new account's password is **locked** (`!` in shadow) until you run `passwd`, so the user can't log in with a password. That's fine for SSH-key-only users.
- **Typing passwords on the command line** (e.g. in `echo pass | passwd --stdin`) leaves them in shell history. For automation, use `chpasswd` with input from a protected file, or use SSH keys.

### Quick Summary

- Human: `useradd -m -s /bin/bash -c 'Name' -G group user` + `passwd user`
- Service: `useradd --system --no-create-home --shell /sbin/nologin svc`
- Verify: `id user`, `getent passwd user`

---

## 5. Modifying Users

### Core Concept

**`usermod`** changes an existing account: groups, shell, home, lock status, expiry.

### Practical Examples

```bash
usermod -aG devops aryan          # add to a group (-a = append, NEVER omit -a)
usermod -s /bin/zsh aryan         # change shell
usermod -d /new/home -m aryan     # move the home directory (-m moves the contents)
usermod -L aryan                  # lock the account (disable password login)
usermod -U aryan                  # unlock the account
usermod -e 2025-12-31 aryan       # set the account expiry date (YYYY-MM-DD)
```

> **Note:** *Added.* `usermod -L` only blocks **password** logins (it puts `!` in front of the shadow hash). A user with an SSH key can **still log in**. To fully disable an account, also expire it (`usermod -e 1 aryan` or `chage -E 0 aryan`) or set its shell to `nologin`.

### ⚠️ Critical Pitfall: `usermod -G` Without `-a`

- `usermod -G devops aryan` **REPLACES** all supplementary groups. The user instantly loses membership in every other group (including `sudo`/`wheel`, which can lock them out of admin access).
- **Always use:** `usermod -aG devops aryan`. The `-a` flag **appends** without removing existing groups.

```bash
id aryan                 # groups=1001(aryan),27(sudo),1500(devops)
usermod -G docker aryan  # ❌ forgot -a
id aryan                 # groups=1001(aryan),999(docker)   ← sudo and devops are gone
```

### Quick Summary

- `usermod -aG group user` (**always `-a`**)
- `-s` shell · `-d -m` move home · `-L`/`-U` lock/unlock · `-e` expiry

---

## 6. Switching Users

### Core Concept

**`su`** (*substitute user*) starts a new shell as another user. **`sudo -u`** runs a **single command** as another user.

### Practical Examples

```bash
su aryan                  # switch user (keeps the current environment)
su - aryan                # switch + load the full login environment (PREFERRED, recommended)
sudo -u aryan command     # run a single command as another user
exit                      # return to the previous user (logout)
```

### 💡 `su` vs `su -`: This Matters

| | `su aryan` | `su - aryan` |
|---|---|---|
| Identity | Switches to aryan | Switches to aryan |
| Environment | **Inherits your current shell environment**: `PATH`, variables and working directory mostly stay the same | **Full login simulation**: loads aryan's profile, sets their `HOME` and `PATH` |
| Starts in | Your current directory | **aryan's home directory** |
| Risk | Subtle **"command not found"** issues and wrong config being picked up | Predictable. **Use this in production** |

> **Note:** *Added.* With plain `su` you are asked for the **target user's** password. With `sudo -u` you're asked for **your own** password (if sudoers allows it). `sudo -i` is the sudo way to get a full root login shell, and `sudo -iu aryan` does the same for another user. `su` with no username means `root`.

### Common Pitfalls

- **Forgetting which user you are after several `su` hops.** Check with `whoami`. Each `exit` steps back one level.
- **`su -` into a `nologin` system account fails** (`This account is currently not available`). Use `sudo -u nginx <command>` instead.

### Quick Summary

- `su - user` = a proper login as that user.
- `sudo -u user cmd` = one command as that user (the best way to test service permissions).
- `exit` / `Ctrl + D` = go back.

---

## 7. Deleting Users

### Core Concept

**`userdel`** removes an account from the user database.

### Practical Examples

```bash
userdel aryan        # delete the user only (the home directory stays)
userdel -r aryan     # delete the user AND home directory AND mail spool
```

> **Note:** *Added.* Things to check before deleting a user:
>
> ```bash
> sudo pkill -u aryan                     # end their running processes (userdel refuses if they're logged in)
> sudo crontab -r -u aryan                # remove their cron jobs
> sudo find / -xdev -user aryan 2>/dev/null   # files they own outside their home
> ```

### Common Pitfalls

- **Orphaned files:** files the user owned outside their home keep the **old UID number**. In `ls -l` they show up as a bare number, like `1001`. If a new user is later given UID 1001, **they inherit those files**. Clean up or `chown` first.
- **Leaving test/temp accounts on production servers.** Remove them as soon as they're no longer needed.

### Quick Summary

- `userdel user` keeps the home · `userdel -r user` removes the home + mail.
- Kill their processes and find their leftover files first.

---

## 8. Group Management: How DevOps Scales Access

### Core Concept

**Groups replace per-user permission management.** One group change = an access update for **every member at once**.

Instead of:
- ❌ giving permission to users individually

We do:
- ✅ **give permission to groups**

### How It Works

| ❌ Wrong: Per-User Permissions | ✅ Right: Group-Based Permissions |
|---|---|
| `chown aryan /var/log/app` | `groupadd devops` |
| `chown john /var/log/app` | `chown :devops /var/log/app` |
| `chown jenkins /var/log/app` | `chmod 770 /var/log/app` |
| *Only one owner allowed...* | *Add anyone with:* `gpasswd -a aryan devops` |
| **Doesn't scale. Breaks as the team grows.** | **One config. Scales to 100 users.** |

**Why groups matter (real example):**

```bash
chown :devops /var/log/app
chmod 770 /var/log/app
```

- ✔ Any DevOps user can write logs
- ✔ No root required
- ✔ Secure & scalable

### Practical Examples: Group Commands

```bash
groupadd devops                          # create a group
groupadd -g 1500 devops                  # create with a specific GID
grep devops /etc/group                   # check the group / verify members
```

```text
devops:x:1500:aryan,john,jenkins
```

```bash
gpasswd -a aryan devops                  # add a single user to the group
gpasswd -M aryan,john,jenkins devops     # set ALL members (replaces existing!)
gpasswd -d aryan devops                  # remove a user from the group

id aryan                                 # see all groups for a user
groups aryan                             # list groups for a user
groupmod -n newname devops               # rename a group
groupdel devops                          # delete a group
```

| Command | Purpose | Watch out for |
|---|---|---|
| `gpasswd -a user group` | Add **one** user | Safe: appends |
| `usermod -aG group user` | Add **one** user (same result) | Must include `-a` |
| `gpasswd -M u1,u2 group` | Set the **whole** member list | **Replaces** all existing members |
| `gpasswd -d user group` | Remove one user | Takes effect at next login |

> **Note:** *Added.* `groupdel` refuses to delete a group that is some user's **primary** group. Change that user's primary group first (`usermod -g othergroup user`).

### ⚠️ Group Changes Take Effect on Next Login

- After `usermod -aG` or `gpasswd -a`, the user must **log out and back in** for the new group to apply in their session. Existing shells and running services keep their old group list.
- **Immediate effect without re-login:** `newgrp devops` starts a new shell with the group active for the current session.
- **Services** need a **restart** to pick up new group membership (e.g. after adding `jenkins` to `docker`: `sudo systemctl restart jenkins`).

```bash
sudo usermod -aG docker aryan
docker ps          # still "permission denied": the old session doesn't have the group yet
newgrp docker      # or log out and back in
docker ps          # works
```

### Common Pitfalls

- **`gpasswd -M` used to "add" someone** wipes everyone else out of the group.
- **"I added them but it doesn't work"** → they haven't logged in again (see above).
- **Combine groups with SGID directories** (see [File Permissions → Special Bits](02-file-permissions.md#8-special-permission-bits-suid-sgid-sticky)) so that new files also belong to the team group.

### Quick Summary

- `groupadd` → `gpasswd -a` / `usermod -aG` → `chown :group` + `chmod 770`/`2775`
- Verify with `id user` / `getent group name`.
- **Changes need a new login** (or `newgrp`, or a service restart).

---

## 9. `sudo`: Controlled Privilege Escalation ⚡

### Core Concept

**`sudo`** (*superuser do*) grants **temporary elevated (root) privileges** for one command, with a **full audit trail**. It is the correct mechanism for all privileged operations, not `su root` or direct root login.

**Why sudo exists:**
- **Track commands**: every use is logged with who, what and when
- **Limit access**: you can allow only specific commands
- **Prevent mistakes**: you're root for one command, not a whole session
- **No shared root password**: people authenticate with their **own** password

### How It Works

```mermaid
sequenceDiagram
    participant U as aryan
    participant S as sudo
    participant P as /etc/sudoers (+ sudoers.d)
    participant L as auth log
    U->>S: sudo systemctl restart nginx
    S->>P: Is aryan allowed to run this?
    P-->>S: Yes (via %devops rule)
    S->>U: Ask for aryan's OWN password (cached ~5-15 min)
    S->>L: Log user, TTY, PWD, command
    S->>S: Run command as root
```

**Comparing methods:**

| Method | Risk Level | Audit Trail | DevOps Verdict |
|---|---|---|---|
| SSH as root | 🔴 Critical | None | **Never.** Disable `PermitRootLogin` in `sshd_config` |
| `su root` (shared password) | 🔴 High | None | **Avoid.** No individual accountability |
| `su -` with a personal root password | 🟡 Medium | Partial | Acceptable in an isolated lab only |
| `sudo command` | 🟢 Low | **Full**: `/var/log/auth.log` | ✅ **Standard production pattern** |
| `sudo` with `NOPASSWD` | 🟡 Medium | Full | **CI/CD only.** Never for human users |

### 9.1 Configuring `/etc/sudoers`

**⚠️ Always use `visudo`.** Never edit `/etc/sudoers` directly with a text editor. A syntax error makes `sudo` unusable and can lock you out. **`visudo` validates the syntax before saving.**

**Sudoers syntax:**

```text
who    where=(as_whom)    commands
aryan  ALL=(ALL)          ALL
```

| Part | Example | Meaning |
|---|---|---|
| who | `aryan` or `%devops` | A user, or a group (`%` prefix = group) |
| where | `ALL` | On which hosts (almost always `ALL`) |
| (as_whom) | `(ALL)` | Which users they may run commands as |
| commands | `ALL` or `/usr/bin/systemctl restart app` | What they may run. Use **full paths** |

```bash
# Open sudoers safely
sudo visudo
```

```text
# Give a single user full sudo
aryan ALL=(ALL) ALL

# Give a group sudo access (% prefix = group): BEST PRACTICE / PREFERRED
%devops ALL=(ALL) ALL
# Now any user in the devops group has sudo

# Wheel group (RHEL/CentOS default sudo group): usually pre-configured
%wheel ALL=(ALL) ALL

# Passwordless sudo: CI/CD automation only
jenkins ALL=(ALL) NOPASSWD: ALL
aryan   ALL=(ALL) NOPASSWD: ALL

# Restrict to specific commands only (principle of least privilege)
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart app, /usr/bin/docker pull
```

### 9.2 Wheel Group (RHEL / CentOS)

**`wheel`** is the **default sudo group** on RHEL/CentOS/Fedora. Adding someone to it grants sudo:

```bash
gpasswd -a aryan wheel
```

> **Note:** *Added.* On **Debian/Ubuntu**, the equivalent group is called **`sudo`**: `sudo usermod -aG sudo aryan`.

### 9.3 Passwordless sudo (CI/CD Use)

Used for **Jenkins**, **automation** and **Ansible**. Pipelines can't type passwords. ⚠️ **Use carefully.** Always combine `NOPASSWD` with a **command whitelist** rather than `ALL`.

### 9.4 Drop-in Config Files (Preferred)

Instead of editing the main sudoers file, create small files in **`/etc/sudoers.d/`**. Their changes are easy to track, deploy with config management, and remove.

```bash
# Create: /etc/sudoers.d/devops-team
echo '%devops ALL=(ALL) ALL' | sudo tee /etc/sudoers.d/devops-team
sudo chmod 440 /etc/sudoers.d/devops-team
sudo visudo -cf /etc/sudoers.d/devops-team     # validate → "parsed OK"

# Or edit one directly and safely:
sudo visudo -f /etc/sudoers.d/devops-team
```

> **Note:** *Correction.* These notes originally used `echo '%devops ALL=(ALL) ALL' > /etc/sudoers.d/devops-team`. That only works in a **root** shell. With `sudo echo ... > file`, the redirection runs as *you* and fails. Use `| sudo tee` as above, and always validate with `visudo -cf`. Also: files in `sudoers.d` whose names contain a **`.`** or end in **`~`** are **silently ignored** (so `devops.conf` won't work).

### 9.5 Auditing sudo Usage

```bash
grep sudo /var/log/auth.log          # Debian/Ubuntu: view all sudo activity
grep 'sudo:' /var/log/secure         # RHEL/CentOS
journalctl _COMM=sudo                # systemd-based distros
```

```text
Jan 14 10:30:01 server sudo: aryan : TTY=pts/0 ; PWD=/home/aryan ; USER=root ; COMMAND=/bin/systemctl restart nginx
```

Who ran what, and when: a **full accountability trail**.

```bash
sudo -l          # list what YOU are allowed to run with sudo
```

```text
User aryan may run the following commands on server:
    (ALL) ALL
```

### Common Pitfalls

- **Editing sudoers without `visudo`** → a syntax error → nobody can use sudo. (Recovery means booting into rescue mode or using a root console.)
- **`NOPASSWD: ALL` for humans.** A stolen laptop session = instant root.
- **Command whitelists that can be escaped:** allowing `vim`, `less`, `find` or `bash` via sudo effectively grants full root, because they can spawn shells. Whitelist **narrow** commands with fixed arguments.
- **Rule order:** in sudoers, **the last matching line wins**. A broad rule later in the file can override a restrictive one above it.
- **Forgetting `sudo` doesn't pass your environment:** `sudo` resets most variables by default, so `$PATH` differences can cause "command not found" under sudo.

### Quick Summary

- `sudo cmd` = root for one command, logged.
- **Always `visudo`**. Prefer `/etc/sudoers.d/` drop-ins, `440` permissions, and filenames without dots.
- Grant to **groups** (`%devops`), not individuals. `wheel` (RHEL) / `sudo` (Debian).
- `NOPASSWD` = **CI/CD only**, with a **command whitelist**.
- Audit: `/var/log/auth.log`, `/var/log/secure`, `journalctl _COMM=sudo`.

---

## 10. DevOps Security Principles

**DevOps security rules (important):**

- ❌ Don't SSH as root
- ❌ Don't give everyone sudo
- ✅ Use groups
- ✅ Log sudo usage
- ✅ Least privilege

| ✅ Do These | ❌ Never Do These |
|---|---|
| Use **dedicated service accounts** per app (`nginx`, `postgres`, `myapp`) | Run web servers or databases as **root** |
| Assign users to groups, and assign permissions to groups | Share **root passwords** across team members |
| Use **sudo** for all privileged actions, never direct root | Give **ALL** users `NOPASSWD` sudo access |
| Create **`/etc/sudoers.d/` drop-in files** instead of editing sudoers | Use `usermod -G` **without `-a`** (erases all groups) |
| Set the **`/sbin/nologin`** shell on system/service accounts | Leave **test/temp accounts** on production servers |
| Disable **`PermitRootLogin`** in `/etc/ssh/sshd_config` | Run application code in **root's home directory** |
| **Audit sudo logs weekly** via `/var/log/auth.log` | Ignore **failed sudo attempts** in the logs |
| Use **`NOPASSWD` sudo for CI/CD with command whitelists only** | **SSH directly as root** to production servers |

> **Note:** *Added.* Disabling root SSH login safely:
>
> ```bash
> # 1. Confirm a non-root user can SSH in AND use sudo (in a SECOND terminal)
> # 2. Edit the SSH config:
> sudo -v                                          # confirm sudo works for you
> sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
> sudo sshd -t && sudo systemctl restart ssh       # "sshd" on RHEL-family
> ```
>
> Keep your existing session open until you've confirmed a fresh login works. Otherwise a mistake can lock you out of the server.

---

## 11. Quick Reference Cheat Sheet

### Mental Model Recap 🧠

| Task | Tool |
|---|---|
| Create user | `useradd` |
| Group access | `groupadd`, `gpasswd` |
| Permissions | `chmod`, `chown` |
| Root access | `sudo` |
| CI/CD | Passwordless sudo |

### Full Command Reference

| Task | Command | Notes |
|---|---|---|
| Create a user with a home | `useradd -m -s /bin/bash username` | Always specify the shell explicitly |
| Set / change a password | `passwd username` | Root can change any user's password |
| Create a system account | `useradd --system --shell /sbin/nologin svc` | No home, no login: for services |
| Add a user to a group | `usermod -aG groupname username` | `-a` is mandatory. Never omit it |
| Check a user's groups | `id username` | Shows UID, GID and supplementary groups |
| Create a group | `groupadd groupname` | Add `-g GID` to set a numeric ID |
| Set group members | `gpasswd -M u1,u2,u3 group` | **Replaces ALL** members. Use carefully |
| Remove from a group | `gpasswd -d username group` | Takes effect at next login |
| Switch user (full env) | `su - username` | The dash loads the user's full profile |
| Run as another user | `sudo -u username command` | No password prompt if sudoers is configured |
| Safe sudoers edit | `visudo` | Validates syntax. **Never** edit directly |
| Grant group sudo | `%groupname ALL=(ALL) ALL` | In `/etc/sudoers` or `/etc/sudoers.d/` |
| Lock an account | `usermod -L username` | Puts `!` in front of the shadow hash. SSH keys still work |
| Delete user + home | `userdel -r username` | `-r` removes the home directory and mail spool |
| Check the sudo log | `grep sudo /var/log/auth.log` | Full command history with timestamps |
| What can I sudo? | `sudo -l` | Lists your allowed commands |
| Password ageing | `sudo chage -l username` | View expiry and ageing rules |
| Look up any user/group | `getent passwd user` · `getent group name` | Includes LDAP/SSSD users |
