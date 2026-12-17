# SSH in Depth

> **Keys, config files, file transfer, tunnels, jump hosts and hardening.**
>
> Previous: [Bash Scripting](11-bash-scripting.md) · Next: [Disks & Storage](13-disks-storage.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [What Is SSH?](#1-what-is-ssh)
2. [Connecting & Host Keys](#2-connecting--host-keys)
3. [Key-Based Authentication](#3-key-based-authentication)
4. [`ssh-agent`: Unlock Once, Use All Day](#4-ssh-agent-unlock-once-use-all-day)
5. [The Client Config File: `~/.ssh/config`](#5-the-client-config-file-sshconfig)
6. [Running Remote Commands](#6-running-remote-commands)
7. [Copying Files: `scp`, `rsync`, `sftp`](#7-copying-files-scp-rsync-sftp)
8. [Jump Hosts / Bastions](#8-jump-hosts--bastions)
9. [Port Forwarding (Tunnels)](#9-port-forwarding-tunnels)
10. [Hardening the SSH Server](#10-hardening-the-ssh-server)
11. [Troubleshooting SSH](#11-troubleshooting-ssh)
12. [Cheat Sheet](#12-cheat-sheet)

---

## 1. What Is SSH?

### Core Concept

**SSH (Secure Shell)** gives you an **encrypted** terminal on a remote machine, plus encrypted file transfer and tunnels. It replaced `telnet` and `rsh`, which sent everything, passwords included, in plain text.

- **Client:** `ssh` (on your laptop)
- **Server:** `sshd` (the daemon on the remote machine), listening on **TCP port 22** by default

### How It Works

```mermaid
sequenceDiagram
    participant C as ssh client (your laptop)
    participant S as sshd (server :22)
    C->>S: TCP connect to port 22
    S-->>C: Server's HOST KEY (proves server identity)
    C->>C: Check against ~/.ssh/known_hosts
    C->>S: Agree on an encrypted session
    C->>S: Authenticate USER (public key or password)
    S-->>C: Shell (encrypted from here on)
```

Two different kinds of keys are involved, which confuses many beginners:

| Key | Proves | Lives in |
|---|---|---|
| **Host key** | The **server** is who it claims to be | Server: `/etc/ssh/ssh_host_*_key` · Client remembers it in `~/.ssh/known_hosts` |
| **User key** | **You** are allowed to log in | Client: `~/.ssh/id_ed25519` (private) · Server: `~/.ssh/authorized_keys` (public) |

---

## 2. Connecting & Host Keys

### Practical Examples

```bash
ssh aryan@203.0.113.10               # user@host
ssh -p 2222 aryan@203.0.113.10       # non-default port
ssh -i ~/.ssh/work_key aryan@server  # use a specific private key
exit                                 # or Ctrl + D to log out
```

First connection to a new server:

```text
The authenticity of host '203.0.113.10 (203.0.113.10)' can't be established.
ED25519 key fingerprint is SHA256:Xq3k9ZpL2aR7vYb1mN0cT4uW8eH5jK6dF2gS1aQ9zXc.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '203.0.113.10' (ED25519) to the list of known hosts.
```

Typing `yes` saves the server's host key in `~/.ssh/known_hosts`. On every later connection, SSH checks the server presents the **same** key.

### Common Pitfalls

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

The server's host key **changed**. Either the server was **rebuilt** or reinstalled (common in the cloud, where IPs get reused), or someone is **intercepting** the connection (a man-in-the-middle). **Confirm which one** before continuing. If it's a legitimate rebuild, remove the old entry:

```bash
ssh-keygen -R 203.0.113.10
```

**Don't** make a habit of `StrictHostKeyChecking no`. It turns off exactly this protection.

---

## 3. Key-Based Authentication

### Core Concept

Instead of a password, you prove your identity with a **key pair**:

- **Private key** (`id_ed25519`): stays on **your** machine. **Never share it.**
- **Public key** (`id_ed25519.pub`): goes onto **every server** you want to reach, in `~/.ssh/authorized_keys`.

Analogy: the public key is a **padlock** you hand out freely. Only your private key opens it.

**Why keys beat passwords:** they can't be guessed or brute-forced, nobody types them on a server, they work in automation, and you can revoke one per person.

### How It Works

```mermaid
flowchart LR
    G["ssh-keygen on laptop"] --> PRIV["~/.ssh/id_ed25519<br/>PRIVATE: never leaves the laptop"]
    G --> PUB["~/.ssh/id_ed25519.pub<br/>PUBLIC"]
    PUB -->|ssh-copy-id| AK["server: ~/.ssh/authorized_keys"]
    PRIV -.->|proves possession at login| AK
```

### Practical Examples

```bash
# 1. Generate a key pair (ed25519 = modern, short, secure)
ssh-keygen -t ed25519 -C "aryan@laptop"
#   → accept the default path, and SET A PASSPHRASE (it protects the key if your laptop is stolen)

# 2. Copy the public key to the server (asks for your password one last time)
ssh-copy-id aryan@203.0.113.10

# 3. Log in: no password prompt (only the key's passphrase, if set)
ssh aryan@203.0.113.10
```

```text
Your identification has been saved in /home/aryan/.ssh/id_ed25519
Your public key has been saved in /home/aryan/.ssh/id_ed25519.pub
```

**Manual alternative** to `ssh-copy-id` (e.g. when password login is already disabled and someone else adds your key):

```bash
cat ~/.ssh/id_ed25519.pub        # send THIS line to the admin
# on the server, as that user:
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAAC3Nza... aryan@laptop' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**Required permissions** (SSH silently **ignores** keys if they're too open, see [File Permissions](02-file-permissions.md#11-production-checklist--cheat-sheet)):

| Path | Mode |
|---|---|
| `~` (home directory) | Not group/world-writable (e.g. `755` or `700`) |
| `~/.ssh/` | `700` |
| `~/.ssh/authorized_keys` | `600` |
| `~/.ssh/id_ed25519` (private) | `600` |
| `~/.ssh/id_ed25519.pub` | `644` |

### Common Pitfalls

- **Pasting the private key** (the file without `.pub`) into `authorized_keys` or a chat. If that happens, treat the key as compromised and generate a new one.
- **Old RSA keys:** if you must use RSA for legacy systems, use `-t rsa -b 4096`. Very old `ssh-rsa` (SHA-1) signatures are disabled by default in modern OpenSSH.
- **One key for everything, forever:** use separate keys for work and personal use, and remove keys from `authorized_keys` when people leave.

### Quick Summary

- `ssh-keygen -t ed25519` → `ssh-copy-id user@host` → log in with no password.
- Private key stays home with `600`. `~/.ssh` is `700`, `authorized_keys` is `600`.

---

## 4. `ssh-agent`: Unlock Once, Use All Day

A **passphrase** protects your key, but typing it constantly is tiring. **`ssh-agent`** holds the **unlocked** key in memory for your session.

```bash
eval "$(ssh-agent -s)"           # start the agent (most desktops already run one)
ssh-add ~/.ssh/id_ed25519        # unlock once
ssh-add -l                       # list loaded keys
ssh-add -D                       # remove all keys from the agent
```

**Agent forwarding** (`ssh -A`, or `ForwardAgent yes`) lets a remote server use your local agent, e.g. to `git pull` from a server with your own key. ⚠️ Anyone with **root on that server** can use your agent while you're connected. Only forward to trusted hosts. **`ProxyJump`** ([Section 8](#8-jump-hosts--bastions)) is safer for hopping between servers.

---

## 5. The Client Config File: `~/.ssh/config`

### Core Concept

Stop typing long commands. **`~/.ssh/config`** stores per-host settings, so `ssh prod-web` replaces `ssh -i ~/.ssh/work_key -p 2222 deploy@203.0.113.10`.

### Practical Example

```text
# ~/.ssh/config  (permissions: chmod 600 ~/.ssh/config)

Host prod-web
    HostName 203.0.113.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/work_key

Host staging-*
    User aryan
    IdentityFile ~/.ssh/work_key

Host *
    # Send a keep-alive every 60 s (stops idle disconnects)
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
```

```bash
ssh prod-web                     # uses everything above
scp app.tar.gz prod-web:/tmp/    # works for scp/rsync/sftp too
```

### Common Pitfalls

- **The first matching value wins.** Put **specific** `Host` blocks **above** the generic `Host *` block.
- **Wrong file permissions:** `Bad owner or permissions on ~/.ssh/config`. Run `chmod 600 ~/.ssh/config`.

---

## 6. Running Remote Commands

```bash
ssh web01 'uptime'                                   # run one command, print the result, exit
ssh web01 'df -h / && free -h'
ssh web01 'sudo systemctl restart nginx'             # may need -t for sudo's password prompt:
ssh -t web01 'sudo systemctl restart nginx'          # -t = allocate a terminal
for h in web01 web02; do ssh "$h" 'hostname; uptime'; done
ssh web01 'bash -s' < local-script.sh                # run a LOCAL script on the remote host
```

**Quoting:** single quotes send the command to the remote side **unexpanded**, so `$HOME` means the **remote** home directory. Double quotes expand variables **locally first**.

---

## 7. Copying Files: `scp`, `rsync`, `sftp`

### Core Concept

| Tool | Best for |
|---|---|
| **`scp`** | Quick one-off copies |
| **`rsync`** | **Syncing** directories: copies only **changed** files, can resume, preserves permissions. **The DevOps default** |
| **`sftp`** | Interactive browsing (`ls`, `get`, `put`) |

### Practical Examples

```bash
# scp: local → remote, remote → local, directories
scp app.tar.gz web01:/tmp/
scp web01:/var/log/nginx/error.log ./
scp -r ./site/ web01:/var/www/          # -r = recursive
scp -P 2222 file user@host:/tmp/        # note: capital -P for the port in scp

# rsync: the workhorse
rsync -avz ./site/ web01:/var/www/site/               # archive, verbose, compress
rsync -avz --dry-run --delete ./site/ web01:/var/www/site/   # PREVIEW an exact mirror
rsync -avz --delete ./site/ web01:/var/www/site/      # mirror (deletes extra files on the target!)
rsync -avzP big.iso web01:/data/                      # -P = progress + resume partial transfers
rsync -avz -e 'ssh -p 2222' ./dir/ host:/dir/         # custom SSH options
```

| `rsync` flag | Meaning |
|---|---|
| `-a` | **Archive**: recursive + keep permissions, owners, timestamps, symlinks |
| `-v` | Verbose |
| `-z` | Compress during transfer |
| `-P` | Show progress + keep partial files (resume) |
| `-n` / `--dry-run` | **Show what would happen, without doing it** |
| `--delete` | Delete files on the target that aren't in the source |
| `--exclude='*.log'` | Skip matching files |

### Common Pitfalls

- **The trailing slash matters in rsync:** `rsync -a site/ dest/` copies the **contents** of `site` into `dest`. `rsync -a site dest/` creates `dest/site/`.
- **`--delete` with the wrong path** can wipe the target directory. **Always `--dry-run` first.**
- **`rsync` must be installed on both ends.**

---

## 8. Jump Hosts / Bastions

### Core Concept

Production servers usually sit in **private networks** with no public IP. You reach them through a hardened **bastion** (jump host) that is the only machine exposed to SSH.

```mermaid
flowchart LR
    L[Your laptop] -->|SSH :22| B["bastion<br/>public IP"]
    B -->|SSH| P1["app01<br/>10.0.1.15"]
    B -->|SSH| P2["db01<br/>10.0.2.20"]
```

### Practical Examples

```bash
ssh -J aryan@bastion.example.com aryan@10.0.1.15     # -J = ProxyJump
```

In `~/.ssh/config`:

```text
Host bastion
    HostName bastion.example.com
    User aryan

Host app01
    HostName 10.0.1.15
    User aryan
    ProxyJump bastion
```

```bash
ssh app01                # hops through the bastion automatically
scp file.txt app01:/tmp/ # file transfer works through it too
```

Your private key **never leaves your laptop**. The bastion only relays the encrypted connection, which is why ProxyJump is safer than agent forwarding.

---

## 9. Port Forwarding (Tunnels)

### Core Concept

SSH can carry **other** TCP traffic through its encrypted connection. This is great for reaching services that are (correctly) bound to `127.0.0.1` or hidden in a private network (see [Ports](06-networking-basics.md#5-ports--listening-services)).

| Type | Flag | Use case |
|---|---|---|
| **Local** | `-L local_port:target_host:target_port` | Reach a **remote** service as if it were local (DB, admin UI) |
| **Remote** | `-R remote_port:local_host:local_port` | Expose a **local** service to the remote side |
| **Dynamic** | `-D port` | A SOCKS proxy: browse through the server |

### Practical Examples

```bash
# Reach a PostgreSQL that only listens on the server's 127.0.0.1:5432
ssh -L 5433:localhost:5432 db01
# now, on your laptop:  psql -h localhost -p 5433 -U app

# Reach a private Grafana via the bastion, in the background, no shell
ssh -fN -L 3000:10.0.3.40:3000 bastion
# open http://localhost:3000 in your browser

# SOCKS proxy on localhost:1080
ssh -D 1080 -N bastion
```

`-N` = don't run a remote command (just the tunnel). `-f` = go to the background.

**Pitfall:** in `-L 5433:localhost:5432`, the second `localhost` is resolved **on the server**, so it means *the server itself*, not your laptop.

---

## 10. Hardening the SSH Server

### Core Concept

`sshd` faces the internet on most servers and gets scanned and brute-forced constantly. Harden it in **`/etc/ssh/sshd_config`**, or better, a drop-in file in **`/etc/ssh/sshd_config.d/`**.

### Practical Example

```text
# /etc/ssh/sshd_config.d/10-hardening.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups ssh-users
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```

| Setting | Why |
|---|---|
| `PermitRootLogin no` | Log in as yourself, then use `sudo` (see [sudo](03-user-group-management.md#9-sudo-controlled-privilege-escalation)) |
| `PasswordAuthentication no` | Keys only: brute-force attacks become pointless |
| `AllowGroups` / `AllowUsers` | Only listed users or groups may log in at all |
| `MaxAuthTries 3` | Fewer guesses per connection |

**Apply it safely (never lock yourself out):**

```bash
# 1. Confirm key login works for an account with sudo, in a SECOND terminal
# 2. Validate the config, then reload
sudo sshd -t                     # no output = valid
sudo systemctl reload ssh        # "sshd" on RHEL-family
# 3. KEEP your current session open, and test a fresh login from another terminal
ssh prod-web
```

Combine this with a firewall that limits port 22 to known IPs (see [Firewall](06-networking-basics.md#9-firewall-firewalld--iptables)) and with **fail2ban** (see [Security Hardening](16-security-hardening.md)).

### Common Pitfalls

- **The first value wins in `sshd_config`.** The main file usually has an `Include /etc/ssh/sshd_config.d/*.conf` line **near the top**, so a drop-in's value beats a later line in the main file, and a cloud-image file (like `50-cloud-init.conf` setting `PasswordAuthentication yes`) can beat yours. Name your file so it sorts **first** (e.g. `10-`), and check the effective settings with:

  ```bash
  sudo sshd -T | grep -iE 'passwordauth|permitroot'
  ```

- **Changing the port on newer Ubuntu releases:** `ssh` may be **socket-activated** (`ssh.socket`), so the listening port is controlled by systemd, not by `Port` in the config. Follow your release's docs, and remember to open the new port in the firewall **first**.
- **Disabling passwords before your key works** = locked out. Test first, keep a session open, and know where your cloud provider's console access is.

---

## 11. Troubleshooting SSH

```bash
ssh -v user@host          # verbose (-vv, -vvv for more): shows which keys are tried and why they fail
```

```text
debug1: Offering public key: /home/aryan/.ssh/id_ed25519 ED25519 SHA256:...
debug1: Authentications that can continue: publickey
debug1: No more authentication methods to try.
aryan@host: Permission denied (publickey).
```

| Symptom | Likely cause | Check / fix |
|---|---|---|
| `Connection timed out` | Firewall/security group drops port 22, wrong IP | `nc -zv host 22`, cloud security group |
| `Connection refused` | `sshd` not running, or listening on a different port | `systemctl status ssh` · `ss -tlnp \| grep ssh` |
| `Permission denied (publickey)` | Key not in `authorized_keys`, wrong user, **bad permissions** | `ssh -v`, then on the server `sudo tail /var/log/auth.log` (or `journalctl -u ssh`) |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Server rebuilt (or MITM) | Verify, then `ssh-keygen -R host` |
| `Too many authentication failures` | The agent offers too many keys | `ssh -o IdentitiesOnly=yes -i KEY host` |
| Freezes when idle | NAT/firewall drops idle connections | `ServerAliveInterval 60` in `~/.ssh/config` |

The **server-side log** usually states the exact reason:

```text
sshd[2210]: Authentication refused: bad ownership or modes for directory /home/aryan/.ssh
```

---

## 12. Cheat Sheet

| Task | Command |
|---|---|
| Connect | `ssh user@host` · `-p PORT` · `-i KEY` |
| Generate a key | `ssh-keygen -t ed25519 -C "me@laptop"` |
| Install a key on a server | `ssh-copy-id user@host` |
| Load a key into the agent | `ssh-add ~/.ssh/id_ed25519` |
| Remove an old host key | `ssh-keygen -R host` |
| Run a remote command | `ssh host 'cmd'` · `ssh -t host 'sudo cmd'` |
| Copy a file | `scp file host:/path` · `scp -r dir host:/path` |
| Sync a directory | `rsync -avz --dry-run src/ host:/dst/` → drop `--dry-run` |
| Through a bastion | `ssh -J bastion target` · `ProxyJump bastion` |
| Local tunnel | `ssh -fN -L 5433:localhost:5432 db01` |
| Validate the server config | `sudo sshd -t` · effective settings: `sudo sshd -T` |
| Debug | `ssh -v` · server: `journalctl -u ssh` / `/var/log/auth.log` / `/var/log/secure` |
| Permissions | `~/.ssh` 700 · `authorized_keys` 600 · private key 600 · `config` 600 |
