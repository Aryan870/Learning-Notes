# Environment & Shell Configuration

> **Variables, `PATH`, `.bashrc` vs `.profile`, aliases, and why "it works in my shell but not in cron."**
>
> Previous: [Disks & Storage](13-disks-storage.md) · Next: [Performance & Troubleshooting](15-performance-troubleshooting.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [Shell Variables vs Environment Variables](#1-shell-variables-vs-environment-variables)
2. [Important Built-In Variables](#2-important-built-in-variables)
3. [`PATH`: How the Shell Finds Commands](#3-path-how-the-shell-finds-commands)
4. [Startup Files: Which One Runs When?](#4-startup-files-which-one-runs-when)
5. [Aliases & Functions](#5-aliases--functions)
6. [Customizing the Prompt & History](#6-customizing-the-prompt--history)
7. [Environments Outside Your Shell: cron, sudo, systemd](#7-environments-outside-your-shell-cron-sudo-systemd)
8. [`.env` Files & Secrets](#8-env-files--secrets)
9. [Cheat Sheet](#9-cheat-sheet)

---

## 1. Shell Variables vs Environment Variables

### Core Concept

- A **shell variable** exists only in the **current shell**.
- An **environment variable** is a shell variable that has been **exported**, so it's **copied to every program the shell starts**.

### How It Works

```mermaid
flowchart TD
    S["Your bash shell<br/>APP=dev (shell var)<br/>export DB_HOST=db01 (env var)"] -->|starts| C["python app.py"]
    C --> R["sees DB_HOST=db01 ✅<br/>does NOT see APP ❌"]
```

Inheritance only flows **down** (parent → child) and is a **copy**. A child can never change its parent's variables.

### Practical Examples

```bash
APP=dev                      # shell variable
export DB_HOST=db01          # environment variable
bash -c 'echo "APP=$APP DB_HOST=$DB_HOST"'
```

```text
APP= DB_HOST=db01
```

```bash
DEBUG=1 ./app.sh             # set a variable for ONE command only
unset DB_HOST                # remove a variable
env                          # list environment variables
printenv HOME                # one variable
set | less                   # ALL variables and functions (shell + env)
```

### Common Pitfalls

- **Running a script to set variables:** `./set-env.sh` runs in a **child** process, and its exports vanish when it exits. **`source set-env.sh`** (or `. set-env.sh`) runs it in your current shell instead.
- **Spaces around `=`:** `export X = 1` is wrong. Write `export X=1`.
- **Variables set in a terminal are temporary.** Close it, and they're gone. Persist them in a startup file ([Section 4](#4-startup-files-which-one-runs-when)).

### Quick Summary

- `VAR=x` = this shell only. `export VAR=x` = also passed to child programs.
- `source file` to load variables into the current shell.

---

## 2. Important Built-In Variables

| Variable | Meaning | Example |
|---|---|---|
| `HOME` | Your home directory | `/home/aryan` |
| `USER` | Your username | `aryan` |
| `SHELL` | Your **login** shell | `/bin/bash` |
| `PATH` | Directories searched for commands | `/usr/local/bin:/usr/bin:/bin` |
| `PWD` / `OLDPWD` | Current / previous directory (`cd -` uses `OLDPWD`) | |
| `EDITOR` / `VISUAL` | Default editor (used by `crontab -e`, `git`, `visudo`) | `vim`, `nano` |
| `LANG` / `LC_ALL` | Language and character encoding | `en_US.UTF-8` |
| `TZ` | Time zone override | `Asia/Kolkata` |
| `HOSTNAME` | Machine name | |
| `PS1` | The prompt's format | |
| `?` / `$` / `!` | Last exit code / this shell's PID / last background PID | `echo $?` |

```bash
export EDITOR=nano           # crontab -e and visudo now open nano
```

---

## 3. `PATH`: How the Shell Finds Commands

### Core Concept

When you type `nginx`, the shell searches each directory in **`$PATH`** in order (separated by `:`) and runs the **first** match. If none matches, you get `command not found`.

### How It Works

```bash
echo $PATH
```

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

```mermaid
flowchart LR
    A["you type: python3"] --> B["/usr/local/bin/python3 ?"]
    B -- no --> C["/usr/bin/python3 ?"]
    C -- yes --> D["run /usr/bin/python3"]
```

### Practical Examples

```bash
which python3                   # which file would run → /usr/bin/python3
which -a python3                # ALL matches, in PATH order
type ll                         # alias, function, builtin or file?
command -v docker               # script-friendly "is it installed?" check

export PATH="$HOME/.local/bin:$PATH"      # ADD a directory at the front (searched first)
export PATH="$PATH:/opt/tools/bin"        # ADD at the end (searched last)
hash -r                         # forget cached command locations after changes
```

### Common Pitfalls

- **Overwriting instead of extending:** `export PATH=/opt/tools/bin` **replaces** the whole list, and `ls`, `sudo` and everything else stop working in that shell. Always include `$PATH`. (Fix a broken session by typing `export PATH=/usr/local/bin:/usr/bin:/bin`.)
- **Never add `.` (the current directory) to `PATH`.** A malicious `ls` dropped into a shared directory would run instead of the real one.
- **"It's installed, but command not found":** the binary is in a directory that isn't in `PATH` (e.g. `/opt/app/bin`, `~/.local/bin`). Find it, then add the directory or symlink it into `/usr/local/bin`.

---

## 4. Startup Files: Which One Runs When?

### Core Concept

bash reads different config files depending on **how it was started**:

| Shell type | When | Example |
|---|---|---|
| **Login shell** | You log in (SSH, console, `su -`) | `ssh server`, `bash -l` |
| **Interactive non-login** | A new terminal window/tab on a desktop, or running `bash` inside a shell | Opening GNOME Terminal |
| **Non-interactive** | Running a script | `./script.sh`, cron jobs |

### How It Works

```mermaid
flowchart TD
    L["Login shell<br/>(SSH, su -)"] --> P["/etc/profile<br/>+ /etc/profile.d/*.sh"]
    P --> U["FIRST found of:<br/>~/.bash_profile → ~/.bash_login → ~/.profile"]
    U -->|"usually sources"| RC["~/.bashrc"]
    I["Interactive non-login<br/>(new terminal tab)"] --> SB["/etc/bash.bashrc (Debian)<br/>or /etc/bashrc (RHEL)"]
    SB --> RC
    N["Non-interactive<br/>(scripts, cron)"] --> X["NONE of these by default"]
```

| File | Scope | Put here |
|---|---|---|
| `/etc/environment` | **All users**, all sessions (simple `KEY=value` lines, **not** a script) | System-wide variables |
| `/etc/profile.d/*.sh` | All users, login shells | System-wide `PATH` additions (e.g. `/etc/profile.d/java.sh`) |
| `~/.bash_profile` or `~/.profile` | You, login shells | Environment variables, `PATH` |
| **`~/.bashrc`** | You, interactive shells | **Aliases, functions, prompt, history settings** |

**The common pattern:** `~/.bash_profile` simply loads `~/.bashrc`, so both kinds of shell get the same setup:

```bash
# ~/.bash_profile
[ -f ~/.bashrc ] && . ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
```

### Practical Examples

```bash
echo 'export EDITOR=vim' >> ~/.bashrc
source ~/.bashrc          # apply now, without logging out
```

### Common Pitfalls

- **Creating `~/.bash_profile` on Ubuntu "hides" `~/.profile`.** bash only reads the **first** one it finds, so your old settings stop loading. Keep one, and have it source the others.
- **Putting `echo` output in `.bashrc`** can break `scp`/`rsync`, which start non-interactive shells that don't expect extra text. Guard it with `[[ $- == *i* ]] && echo "hi"`.
- **zsh** (the default on macOS) uses `~/.zshrc` and `~/.zprofile` instead.

---

## 5. Aliases & Functions

### Core Concept

An **alias** is a shortcut for a longer command. A **function** is a mini-script that can take arguments. Put both in `~/.bashrc`.

### Practical Examples

```bash
# ~/.bashrc
alias ll='ls -alF'
alias ..='cd ..'
alias grep='grep --color=auto'
alias dfh='df -hT -x tmpfs -x devtmpfs'
alias k='kubectl'
alias rm='rm -i'                         # confirm before each delete (training wheels)

mkcd() { mkdir -p "$1" && cd "$1"; }     # function: make a dir and enter it
logs() { sudo journalctl -u "$1" -f; }   # usage: logs nginx
```

```bash
alias                 # list all aliases
unalias ll            # remove one
\ls                   # run the REAL ls, bypassing an alias
type mkcd             # show a function's definition
```

### Common Pitfalls

- **Aliases don't take arguments in the middle.** Use a function.
- **Aliases don't work in scripts** (non-interactive shells don't load them), so scripts should use full commands.
- **Relying on `alias rm='rm -i'`** builds a false sense of safety. On a server without your `.bashrc`, `rm` won't ask.

---

## 6. Customizing the Prompt & History

### The Prompt: `PS1`

```bash
# ~/.bashrc
PS1='\u@\h:\w\$ '                                     # user@host:dir$
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ ' # with colors
```

| Code | Shows |
|---|---|
| `\u` | Username |
| `\h` | Short hostname |
| `\w` | Current directory (`~` for home) |
| `\$` | `$` for users, `#` for root (see [The Prompt](00-introduction.md#4-the-command-prompt)) |
| `\t` | Time |
| `\[\e[31m\]` ... `\[\e[0m\]` | Color on (red here) ... reset |

**Production tip:** put **`PROD`** in **red** in the prompt on production servers (e.g. in `/etc/profile.d/prompt.sh`). Together with colored terminal profiles, it makes accidents much less likely.

### History

```bash
# ~/.bashrc
HISTSIZE=10000                  # lines kept in memory
HISTFILESIZE=20000              # lines kept in ~/.bash_history
HISTCONTROL=ignoreboth          # skip duplicates and commands starting with a space
HISTTIMEFORMAT='%F %T '         # timestamps in `history`
shopt -s histappend             # append instead of overwriting (multiple terminals)
```

```bash
history | tail -5
```

```text
  998  2026-12-15 10:41:02 sudo systemctl status nginx
  999  2026-12-15 10:41:20 history | tail -5
```

```bash
!998            # re-run command 998
!!              # re-run the last command
!$              # last argument of the previous command (e.g. vim !$)
```

**Security tip:** with `ignoreboth`, starting a command with a **space** keeps it out of history. That's useful when a secret must appear on the command line (better still: avoid that entirely).

---

## 7. Environments Outside Your Shell: cron, sudo, systemd

### Core Concept

**Your `.bashrc` doesn't apply everywhere.** Many "works when I run it, fails when automated" bugs come from a **different environment**:

| Runs under | Environment it gets | Fix |
|---|---|---|
| **cron** | Minimal: `PATH=/usr/bin:/bin`, `HOME`, `SHELL=/bin/sh`. **No `.bashrc`** | Absolute paths, or set `PATH=` at the top of the crontab (see [cron Pitfalls](05-tar-compression-backups.md#8-cron-scheduled-repeating-jobs)) |
| **sudo** | **Resets** most variables, and uses `secure_path` from sudoers as `PATH` | `sudo -E` keeps your env (if allowed) · `sudo VAR=x cmd` · or full paths |
| **systemd services** | Clean environment, no shell files | `Environment=KEY=value` or `EnvironmentFile=` in the unit (see [systemd](08-systemd-services.md#5-writing-your-own-service)) |
| **ssh host 'cmd'** | A non-interactive shell; `.bashrc` may exit early | Full paths, or `ssh host 'bash -lc "cmd"'` |
| **Docker containers** | Only `ENV` from the image + `-e`/`--env-file` | Pass the variables explicitly |

### Practical Example: Seeing the Difference

```bash
env | sort > /tmp/my-env.txt
sudo env | sort > /tmp/sudo-env.txt
diff /tmp/my-env.txt /tmp/sudo-env.txt | head

# Capture cron's real environment once:
# * * * * * env > /tmp/cron-env.txt     (then remove the line)
```

### Quick Summary

- cron, sudo, systemd and remote `ssh` commands **don't** read your `.bashrc`. Use absolute paths and set variables explicitly.

---

## 8. `.env` Files & Secrets

### Core Concept

Apps are commonly configured through **environment variables** (the "12-factor app" approach): the same code runs anywhere, and only the environment changes. These variables are often stored in a **`.env` file**:

```bash
# /etc/myapp/myapp.env
DB_HOST=db01.internal
DB_USER=app
DB_PASSWORD=change-me
LOG_LEVEL=info
```

```bash
set -a; source /etc/myapp/myapp.env; set +a     # load into the shell; set -a auto-exports everything
# systemd:   EnvironmentFile=/etc/myapp/myapp.env
# docker:    docker run --env-file /etc/myapp/myapp.env myimage
```

### Common Pitfalls

- **Committing `.env` to Git:** add it to `.gitignore` and commit a `.env.example` with placeholder values instead.
- **World-readable secrets:** `sudo chown root:myapp myapp.env && sudo chmod 640 myapp.env` (see [Permissions](02-file-permissions.md#4-numeric-octal-permissions)).
- **Secrets in `ps` output:** variables passed on the command line (`DB_PASSWORD=x ./app`) can show up in process listings and shell history. Prefer files with tight permissions, or a secrets manager (Vault, AWS Secrets Manager).

---

## 9. Cheat Sheet

| Task | Command |
|---|---|
| Set for this shell | `VAR=value` |
| Set for child programs too | `export VAR=value` |
| Set for one command | `VAR=value cmd` |
| Show | `echo "$VAR"` · `printenv VAR` · `env` |
| Remove | `unset VAR` |
| Load a file into this shell | `source file` · `. file` |
| Add to PATH | `export PATH="$HOME/bin:$PATH"` |
| Where is a command? | `which -a cmd` · `type cmd` · `command -v cmd` |
| Per-user permanent settings | `~/.bashrc` (aliases, prompt) · `~/.profile` / `~/.bash_profile` (env, PATH) |
| System-wide settings | `/etc/environment` · `/etc/profile.d/*.sh` |
| Apply changes now | `source ~/.bashrc` |
| Aliases | `alias ll='ls -alF'` · `unalias ll` · `\cmd` bypasses |
| Default editor | `export EDITOR=nano` |
| History tricks | `Ctrl + R` · `!!` · `!$` · `HISTTIMEFORMAT='%F %T '` |
| Env for services | `Environment=` / `EnvironmentFile=` in a systemd unit |
