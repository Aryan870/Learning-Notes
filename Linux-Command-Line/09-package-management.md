# Package Management

> **Installing, updating and removing software the right way: `apt`, `dnf`, `dpkg`, `rpm`.**
>
> Previous: [systemd & Services](08-systemd-services.md) · Next: [Text Processing](10-text-processing.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [What Is a Package Manager?](#1-what-is-a-package-manager)
2. [The Two Families: Debian vs Red Hat](#2-the-two-families-debian-vs-red-hat)
3. [`apt`: Debian / Ubuntu](#3-apt-debian--ubuntu)
4. [`dnf`: RHEL / Rocky / Alma / Fedora](#4-dnf-rhel--rocky--alma--fedora)
5. [Low-Level Tools: `dpkg` & `rpm`](#5-low-level-tools-dpkg--rpm)
6. [Repositories & GPG Keys](#6-repositories--gpg-keys)
7. [Holding Versions & Automatic Security Updates](#7-holding-versions--automatic-security-updates)
8. [Other Ways Software Gets Installed](#8-other-ways-software-gets-installed)
9. [Cheat Sheet: apt vs dnf](#9-cheat-sheet-apt-vs-dnf)

---

## 1. What Is a Package Manager?

### Core Concept

A **package** is an archive containing a program, its config files, its documentation and **metadata**: name, version, and which other packages it **depends on**. A **package manager** downloads packages from trusted **repositories**, resolves the dependencies, installs everything in the right places (see [FHS](01-file-system.md)), and keeps a database of what's installed, so it can upgrade or remove it cleanly later.

**Why it exists:** without one, you'd download software by hand, hunt down its libraries, and have no idea which files to delete when uninstalling. A package manager is like an **app store for the whole OS**, with automatic updates.

### How It Works

```mermaid
flowchart LR
    U["sudo apt install nginx"] --> I["Read the local package index<br/>(from the last apt update)"]
    I --> D["Work out dependencies<br/>nginx → nginx-common, libssl ..."]
    D --> G["Download .deb files from the repo<br/>and verify GPG signatures"]
    G --> X["Unpack into /usr, /etc, /lib ...<br/>run install scripts"]
    X --> DB["Record in the package database"]
```

Two layers of tools:

| Layer | Debian / Ubuntu | RHEL family | Job |
|---|---|---|---|
| **High-level** | `apt` | `dnf` (older: `yum`) | Repos, downloads, **dependency resolution** |
| **Low-level** | `dpkg` | `rpm` | Install/query a single package file. **No dependency resolution** |

**Use the high-level tool day to day.** Use the low-level one for queries ("which package owns this file?").

### Quick Summary

- Package = program + metadata + dependencies. Repo = trusted source. Package manager = installs, upgrades and removes cleanly.

---

## 2. The Two Families: Debian vs Red Hat

| | **Debian family** | **Red Hat family** |
|---|---|---|
| Distros | Debian, **Ubuntu**, Mint | **RHEL**, Rocky, AlmaLinux, CentOS Stream, **Fedora**, Amazon Linux |
| Package format | `.deb` | `.rpm` |
| High-level tool | **`apt`** | **`dnf`** (`yum` on old systems; on new ones it's an alias for dnf) |
| Low-level tool | `dpkg` | `rpm` |
| Repo config | `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` | `/etc/yum.repos.d/*.repo` |

**Which one am I on?**

```bash
cat /etc/os-release
```

```text
NAME="Ubuntu"
VERSION="24.04.1 LTS (Noble Numbat)"
ID=ubuntu
ID_LIKE=debian
```

`ID_LIKE` tells you the family.

> Package **names** sometimes differ between families: `apache2` vs `httpd`, `build-essential` vs `@development-tools`, `dnsutils` vs `bind-utils`.

---

## 3. `apt`: Debian / Ubuntu

### Core Concept

The key idea: **`apt update` refreshes the *list* of available packages. It doesn't upgrade anything.** `apt upgrade` installs the newer versions.

### Practical Examples

```bash
sudo apt update                    # refresh package lists from the repos (do this first)
sudo apt upgrade                   # upgrade installed packages (never removes any)
sudo apt full-upgrade              # upgrade, adding/removing packages if needed (e.g. new kernels)

sudo apt install nginx             # install (+ dependencies)
sudo apt install -y nginx curl     # several packages, auto-confirm (scripts)
sudo apt install ./app_1.2_amd64.deb   # install a local .deb AND resolve its dependencies

sudo apt remove nginx              # remove the program, keep its config files
sudo apt purge nginx               # remove the program AND its config in /etc
sudo apt autoremove                # remove dependencies nothing needs anymore

apt search nginx                   # search names/descriptions
apt show nginx                     # details: version, size, dependencies
apt list --installed | grep nginx  # is it installed?
apt list --upgradable              # what would be upgraded
apt policy nginx                   # installed vs candidate version, and which repo
sudo apt clean                     # delete downloaded .deb files (/var/cache/apt/archives)
```

Sample output of `apt policy nginx`:

```text
nginx:
  Installed: 1.24.0-2ubuntu7
  Candidate: 1.24.0-2ubuntu7.1
  Version table:
     1.24.0-2ubuntu7.1 500
        500 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
 *** 1.24.0-2ubuntu7 100
        100 /var/lib/dpkg/status
```

> `apt` is designed for humans (progress bars, colors). In **scripts**, prefer `apt-get` (`apt-get install -y ...`): its output format is stable, and `apt` warns that its CLI "is not stable" for scripting.

### Common Pitfalls

- **`Unable to locate package`:** you forgot `apt update`, or the package is in a repo you haven't enabled (e.g. `universe` on Ubuntu).
- **`Could not get lock /var/lib/dpkg/lock-frontend`:** another apt process is running, often automatic updates right after boot. **Wait for it.** Don't delete the lock file. Check with `ps aux | grep -i apt`.
- **`dpkg was interrupted`** (after a crash mid-install): run `sudo dpkg --configure -a`, then `sudo apt -f install`.
- **Interactive prompts hang scripts and Dockerfiles:** use `DEBIAN_FRONTEND=noninteractive apt-get install -y ...`.

### Quick Summary

- `update` (refresh the list) → `upgrade` (install newer versions)
- `install` · `remove` (keeps config) · `purge` (removes config) · `autoremove`
- `search` · `show` · `policy` · `list --installed`

---

## 4. `dnf`: RHEL / Rocky / Alma / Fedora

### Core Concept

`dnf` refreshes its metadata automatically when the cache is old, so there's no separate mandatory "update the list" step. **`dnf upgrade`** (same as `dnf update`) upgrades packages.

### Practical Examples

```bash
sudo dnf check-update              # list available updates
sudo dnf upgrade                   # upgrade everything (= dnf update)
sudo dnf upgrade --security        # security fixes only (RHEL-family)

sudo dnf install nginx             # install
sudo dnf install -y nginx curl
sudo dnf install ./app-1.2.x86_64.rpm   # local rpm + dependencies

sudo dnf remove nginx              # remove (+ unneeded dependencies)
sudo dnf autoremove

dnf search nginx
dnf info nginx
dnf list installed | grep nginx
dnf provides /usr/sbin/semanage    # which package provides this file/command?
dnf repolist                       # enabled repositories

dnf history                        # every transaction, with an ID
sudo dnf history undo 15           # roll back transaction 15
sudo dnf clean all                 # clear caches
```

```text
ID     | Command line             | Date and time    | Action(s)      | Altered
-------------------------------------------------------------------------------
    15 | install nginx            | 2026-12-15 10:12 | Install        |    4
    14 | upgrade                  | 2026-12-10 02:00 | Upgrade        |   37
```

> **EPEL** (Extra Packages for Enterprise Linux) is a popular extra repo with packages RHEL doesn't ship (e.g. `htop`, `fail2ban`): `sudo dnf install epel-release` on Rocky/Alma.

### Common Pitfalls

- **`dnf provides` with just a command name:** it needs a path or glob, e.g. `dnf provides '*/semanage'`.
- **Mixing repos from different major versions** (EL8 packages on EL9) causes dependency hell.

### Quick Summary

- `dnf upgrade` · `install` · `remove` · `search` · `info` · `provides` · **`history undo`**

---

## 5. Low-Level Tools: `dpkg` & `rpm`

### Core Concept

These work directly with single package files and the installed-package database. They're great for **queries**, and risky for installs, because they **don't resolve dependencies**.

### Practical Examples

| Question | Debian (`dpkg`) | Red Hat (`rpm`) |
|---|---|---|
| List all installed packages | `dpkg -l` | `rpm -qa` |
| Is X installed? | `dpkg -l nginx` | `rpm -q nginx` |
| Which files did X install? | `dpkg -L nginx` | `rpm -ql nginx` |
| **Which package owns this file?** | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| Info about a package file | `dpkg -I app.deb` | `rpm -qip app.rpm` |
| Install a file (no deps!) | `sudo dpkg -i app.deb` | `sudo rpm -ivh app.rpm` |
| Verify installed files changed | `dpkg --verify nginx` | `rpm -V nginx` |

```bash
dpkg -S /usr/bin/dig
```

```text
bind9-dnsutils: /usr/bin/dig
```

### Common Pitfalls

- **`dpkg -i` fails on missing dependencies** and leaves the package half-installed. Fix it with `sudo apt -f install`, or use `sudo apt install ./file.deb` from the start.

### Quick Summary

- Query with `dpkg -L/-S` or `rpm -ql/-qf`. Install with `apt`/`dnf`.

---

## 6. Repositories & GPG Keys

### Core Concept

A **repository** is a web server hosting packages plus a signed index. Your system only trusts repos whose **GPG signing key** it has. That's how it knows a package wasn't tampered with.

### How It Works

| | Debian / Ubuntu | Red Hat family |
|---|---|---|
| Repo definitions | `/etc/apt/sources.list` and `/etc/apt/sources.list.d/*.list` or `*.sources` | `/etc/yum.repos.d/*.repo` |
| Keys | `/etc/apt/keyrings/` (modern) | `rpm --import KEY_URL` / `gpgkey=` in the `.repo` file |

> Ubuntu 24.04 and newer use the **deb822** format by default (`/etc/apt/sources.list.d/ubuntu.sources`) instead of one-line entries in `sources.list`.

### Practical Example: Adding a Vendor Repo (Docker on Ubuntu)

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce
```

(Always copy the current commands from the vendor's official docs. Repo URLs and key steps change over time.)

### Common Pitfalls

- **`apt-key add`** is deprecated: it trusted a key for *every* repo. Use `signed-by=` with a key in `/etc/apt/keyrings/`.
- **`NO_PUBKEY` errors** mean the repo's key is missing or expired. Re-import it from the vendor.
- **Random PPAs or third-party repos** can replace core system packages. Add only repos you trust.

### Quick Summary

- Repos are defined in `sources.list.d/` or `yum.repos.d/`, and trusted via **GPG keys**.

---

## 7. Holding Versions & Automatic Security Updates

### Pinning a Version

Stop a critical package (a database, Kubernetes components, a kernel) from upgrading by accident:

```bash
sudo apt-mark hold nginx          # Debian/Ubuntu
apt-mark showhold
sudo apt-mark unhold nginx

sudo dnf install 'dnf-command(versionlock)'   # RHEL family (plugin)
sudo dnf versionlock add nginx
sudo dnf versionlock list
```

### Automatic Security Updates

```bash
# Ubuntu / Debian
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# RHEL family
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic-install.timer
```

**Does the server need a reboot?** (Kernel and core library updates only take effect after one.)

```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required   # Ubuntu/Debian
sudo dnf needs-restarting -r                                      # RHEL family
```

### Common Pitfalls

- **Holding packages forever** means missing security fixes. Review holds regularly.
- **Auto-updates on production databases** without a maintenance window can restart services unexpectedly. Configure allowed packages and reboot times.

### Quick Summary

- Pin: `apt-mark hold` / `dnf versionlock`.
- Patch automatically: `unattended-upgrades` / `dnf-automatic`. Check whether a reboot is required.

---

## 8. Other Ways Software Gets Installed

| Method | Example | Notes |
|---|---|---|
| **Snap** (Ubuntu) | `sudo snap install btop` | Self-contained, auto-updating, sandboxed. Lives under `/snap` |
| **Flatpak** (desktops) | `flatpak install ...` | Self-contained desktop apps |
| **Language managers** | `pip`, `npm`, `gem`, `go install` | App dependencies. Use a **virtualenv**/project folder, **not** system-wide with `sudo` |
| **Vendor binaries / tarballs** | Prometheus in `/opt` | See [FHS → `/opt`](01-file-system.md#79-opt-optional--third-party-apps) |
| **Build from source** | `./configure && make && sudo make install` | Installs into `/usr/local` by default. Not tracked by the package manager |
| **Containers** | `docker run nginx` | The app and its dependencies are packaged into an image |

### Common Pitfalls

- **`sudo pip install`** into the system Python can break OS tools that depend on it. Newer distros block it outright (`externally-managed-environment`). Use `python3 -m venv`.
- **`curl https://... | sudo bash`** runs whatever that URL serves, as root. Download it, **read it**, then run it.

---

## 9. Cheat Sheet: apt vs dnf

| Task | Debian / Ubuntu | RHEL / Rocky / Fedora |
|---|---|---|
| Refresh package lists | `sudo apt update` | (automatic) `dnf check-update` |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` |
| Install | `sudo apt install PKG` | `sudo dnf install PKG` |
| Install a local file | `sudo apt install ./x.deb` | `sudo dnf install ./x.rpm` |
| Remove | `sudo apt remove PKG` (`purge` = + config) | `sudo dnf remove PKG` |
| Clean up unused dependencies | `sudo apt autoremove` | `sudo dnf autoremove` |
| Search | `apt search WORD` | `dnf search WORD` |
| Package info | `apt show PKG` | `dnf info PKG` |
| List installed | `apt list --installed` | `dnf list installed` |
| Which package owns a file | `dpkg -S /path` | `rpm -qf /path` |
| Files in a package | `dpkg -L PKG` | `rpm -ql PKG` |
| Which package provides a command | `apt-file search bin/cmd` (install `apt-file`) | `dnf provides '*/cmd'` |
| History / undo | `/var/log/apt/history.log` | `dnf history` · `dnf history undo ID` |
| Hold a version | `apt-mark hold PKG` | `dnf versionlock add PKG` |
| Repo config | `/etc/apt/sources.list.d/` | `/etc/yum.repos.d/` |
