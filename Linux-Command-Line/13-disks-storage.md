# Disks & Storage

> **Disks, partitions, filesystems, mounting, `fstab`, LVM and swap. Fixing "disk full."**
>
> Previous: [SSH in Depth](12-ssh.md) · Next: [Environment & Shell Config](14-environment-shell-config.md)

> **Note:** This topic was written from scratch to fill a gap in the series. There were no source notes for it.

## Table of Contents

1. [The Storage Stack](#1-the-storage-stack)
2. [Seeing Disks: `lsblk`, `blkid`, `findmnt`](#2-seeing-disks-lsblk-blkid-findmnt)
3. [Space Usage: `df` & `du`](#3-space-usage-df--du)
4. [Partitioning: `fdisk`, `parted`, `growpart`](#4-partitioning-fdisk-parted-growpart)
5. [Filesystems: `mkfs`](#5-filesystems-mkfs)
6. [Mounting & `/etc/fstab`](#6-mounting--etcfstab)
7. [LVM: Flexible Volumes](#7-lvm-flexible-volumes)
8. [Swap](#8-swap)
9. ["Disk Full" Troubleshooting](#9-disk-full-troubleshooting)
10. [Cheat Sheet](#10-cheat-sheet)

---

## 1. The Storage Stack

### Core Concept

Before Linux can store a file on a new disk, the disk goes through several layers:

| Layer | What it is | Example |
|---|---|---|
| **Block device** | The raw disk | `/dev/sdb`, `/dev/nvme1n1`, `/dev/xvdf` |
| **Partition** | A slice of the disk | `/dev/sdb1` |
| (optional) **LVM** | A flexible layer that pools disks into resizable volumes | `/dev/vg_data/lv_app` |
| **Filesystem** | The structure that organizes files (ext4, xfs) | Created with `mkfs` |
| **Mount point** | The directory where it appears in the tree | `/mnt/data`, `/var/lib/mysql` |

### How It Works

```mermaid
flowchart LR
    D["Disk<br/>/dev/sdb"] --> P["Partition<br/>/dev/sdb1"]
    P --> F["Filesystem<br/>mkfs.ext4"]
    F --> M["Mount point<br/>/data"]
    M --> FS["/etc/fstab<br/>(mount at every boot)"]
```

Analogy: the **disk** is an empty plot of land. **Partitions** are fenced sections. The **filesystem** is the building with numbered rooms. **Mounting** connects a door from your existing house (the `/` tree, see [FHS](01-file-system.md#2-the-single-rooted-tree-and-navigation)) into that building.

> **Inodes:** every file uses one **inode**, a record holding its owner, permissions, size and where its data lives. A filesystem has a fixed number of inodes, so millions of tiny files can fill it up even when there are free gigabytes left (see [Section 9](#9-disk-full-troubleshooting)).

---

## 2. Seeing Disks: `lsblk`, `blkid`, `findmnt`

```bash
lsblk                     # tree of disks, partitions and mount points
lsblk -f                  # + filesystem type, label, UUID
```

```text
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda       8:0    0   50G  0 disk
├─sda1    8:1    0    1G  0 part /boot
└─sda2    8:2    0   49G  0 part /
sdb       8:16   0  100G  0 disk                 ← new, empty disk
```

```bash
sudo blkid /dev/sda2      # UUID + filesystem type of one device
findmnt                   # everything mounted, as a tree
findmnt /var              # what is mounted at /var?
```

| Disk naming | Where you'll see it |
|---|---|
| `/dev/sda`, `sdb` | SATA/SCSI/USB disks, many VMs |
| `/dev/vda` | KVM/virtio VMs |
| `/dev/xvda`, `xvdf` | Older AWS Xen instances |
| `/dev/nvme0n1`, partition `nvme0n1p1` | NVMe disks (**modern AWS/GCP instances**) |

**Pitfall:** device names can **change between boots** (a disk that was `sdb` may become `sdc`). Use **UUIDs** in `fstab` (see [Section 6](#6-mounting--etcfstab)).

---

## 3. Space Usage: `df` & `du`

### Core Concept

- **`df`** (*disk free*): how full each **mounted filesystem** is.
- **`du`** (*disk usage*): how much space **specific directories/files** use.

### Practical Examples

```bash
df -h                      # human-readable sizes
df -hT                     # + filesystem type
df -i                      # INODE usage (out of inodes = "disk full" with free space left)
```

```text
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sda2      ext4   49G   45G  2.1G  96% /
/dev/sda1      ext4  974M  210M  697M  24% /boot
/dev/sdb1      xfs   100G   12G   88G  12% /data
```

```bash
du -sh /var/log                         # total size of one directory
sudo du -sh /var/* 2>/dev/null | sort -rh | head     # biggest directories under /var
sudo du -xh / --max-depth=1 | sort -rh | head        # top level; -x = stay on this filesystem
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null   # huge files
```

> **`ncdu`** is an interactive, sortable `du` (install it with `apt`/`dnf`). Run `sudo ncdu -x /` to drill down with the arrow keys, the fastest way to find what's eating space.

### Common Pitfalls

- **`df` and `du` disagree:** usually because a **deleted file is still held open** by a running process. Its space isn't freed until the process closes it (see [Section 9](#9-disk-full-troubleshooting)).
- **ext4 reserves ~5%** of space for root, so "Avail" can be lower than "Size − Used."

---

## 4. Partitioning: `fdisk`, `parted`, `growpart`

### Core Concept

A **partition table** divides a disk. Two formats exist:

| | **MBR** (old) | **GPT** (modern) |
|---|---|---|
| Max disk size | 2 TB | Huge (zettabytes) |
| Max partitions | 4 primary | 128 |
| Use | Legacy BIOS systems | **Everything new** |

### Practical Example: Partition a New Empty Disk

```bash
lsblk                                  # 1. CONFIRM the device name. Triple-check: this is destructive!
sudo parted /dev/sdb --script mklabel gpt mkpart primary 0% 100%   # one partition, whole disk
lsblk /dev/sdb                         # → sdb1 appears
```

Interactive alternative: `sudo fdisk /dev/sdb` → `g` (new GPT table) → `n` (new partition, accept the defaults) → `w` (write). Press `m` for help and `q` to quit **without** saving.

> **Note:** you don't strictly need a partition. You can put a filesystem directly on a whole data disk (`mkfs.xfs /dev/sdb`), which is common for cloud data volumes. Partitions are still the conventional, more widely understood choice.

**Growing a partition after resizing a cloud disk** (e.g. an EBS volume enlarged from 50 GB to 100 GB):

```bash
sudo growpart /dev/nvme0n1 1        # grow partition 1 to fill the disk (cloud-guest-utils / cloud-utils-growpart)
sudo resize2fs /dev/nvme0n1p1       # then grow an ext4 filesystem
sudo xfs_growfs /                   # or grow an xfs filesystem (takes the MOUNT POINT)
df -h /
```

### Common Pitfalls

- **Partitioning the wrong disk** destroys data instantly. Always confirm with `lsblk` (size, existing mounts) first.
- **Enlarging the cloud disk isn't enough:** the partition **and** the filesystem must be grown too.

---

## 5. Filesystems: `mkfs`

### Core Concept

**`mkfs`** (*make filesystem*) **formats** a partition so it can store files. ⚠️ It **erases** everything on that device.

| Filesystem | Strengths | Default on | Notes |
|---|---|---|---|
| **ext4** | Mature, reliable, can **shrink** | Debian/Ubuntu | Safe general-purpose choice |
| **xfs** | Great with large files and parallel I/O | RHEL/Rocky/Alma | **Can grow but can NEVER shrink** |
| **btrfs** | Snapshots, compression | Fedora, openSUSE | More features, more complexity |
| **vfat** | Readable everywhere | USB sticks, the EFI boot partition | No Linux permissions |

### Practical Examples

```bash
sudo mkfs.ext4 -L data /dev/sdb1     # -L = label
sudo mkfs.xfs  -L data /dev/sdb1
sudo blkid /dev/sdb1                 # → UUID="3f1c..." TYPE="ext4" LABEL="data"
```

**Repairs:** `sudo fsck /dev/sdb1` (ext4) or `sudo xfs_repair /dev/sdb1` (xfs). **Only on an unmounted filesystem.**

---

## 6. Mounting & `/etc/fstab`

### Core Concept

**Mounting** attaches a filesystem to a directory. A `mount` command lasts **until reboot**. **`/etc/fstab`** lists filesystems to mount **automatically at boot**.

### Practical Examples

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data           # temporary mount
df -h /data
sudo umount /data                    # detach ("umount", not "unmount")
mount | grep /data                   # or: findmnt /data
```

**Making it permanent with `/etc/fstab`:**

```bash
sudo blkid /dev/sdb1                 # copy the UUID
sudo nano /etc/fstab
```

```text
# <device>                                 <mount point>  <type>  <options>          <dump> <pass>
UUID=3f1c2a9e-7b4d-4c1e-9a2f-5d6e8b0c1a23  /data          ext4    defaults,nofail    0      2
```

| Field | Meaning |
|---|---|
| device | **`UUID=...`** (stable). Avoid `/dev/sdb1`, which can change |
| mount point | Where it appears |
| type | `ext4`, `xfs`, `nfs`, `swap`, ... |
| options | `defaults` · **`nofail`** (boot even if the disk is missing) · `noatime` · `ro` · `noexec` |
| dump | Legacy backup flag, usually `0` |
| pass | `fsck` order at boot: `1` = root, `2` = others, `0` = never |

**ALWAYS test before rebooting:**

```bash
sudo mount -a          # mount everything in fstab, so errors appear NOW, not at boot
sudo findmnt --verify  # check fstab syntax
```

**Network filesystems (NFS):**

```bash
sudo mount -t nfs 10.0.0.5:/exports/shared /mnt/shared
# fstab:  10.0.0.5:/exports/shared  /mnt/shared  nfs  defaults,_netdev,nofail  0 0
```

### Common Pitfalls

- **A typo in `fstab` can stop the server from booting** (it drops into emergency mode). Always run `mount -a`, and use `nofail` for non-essential disks. Cloud VMs have no keyboard to fix it from, so you'd need the serial console.
- **Mounting over a non-empty directory** hides its contents (they come back after `umount`).
- **`umount: target is busy`:** something is using it. `cd` out of it, and find the culprit with `sudo lsof +f -- /data` or `sudo fuser -vm /data`.
- **New filesystem owned by root:** after mounting, `chown` the mount point for the app user (see [Permissions](02-file-permissions.md#6-chown--chgrp-changing-ownership)).

### Quick Summary

- `mkdir` → `mount DEVICE DIR` → add a `UUID=` line to `fstab` with `nofail` → `mount -a` → `df -h`.

---

## 7. LVM: Flexible Volumes

### Core Concept

**LVM (Logical Volume Manager)** adds a layer between disks and filesystems so you can **resize volumes, span several disks, and add space without downtime**. Many RHEL-family and Ubuntu server installs use LVM by default.

### How It Works

| Term | Meaning | Analogy |
|---|---|---|
| **PV**: Physical Volume | A disk/partition prepared for LVM | Individual bricks |
| **VG**: Volume Group | A pool made of one or more PVs | A pile of bricks |
| **LV**: Logical Volume | A "virtual partition" carved from the VG, where you put a filesystem | Walls built from the pile, resizable |

```mermaid
flowchart BT
    D1["/dev/sdb (PV)"] --> VG["Volume Group vg_data<br/>(pooled space)"]
    D2["/dev/sdc (PV)"] --> VG
    VG --> LV1["LV lv_app → /app"]
    VG --> LV2["LV lv_logs → /var/log/app"]
```

### Practical Examples

```bash
# Build
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_data /dev/sdb /dev/sdc
sudo lvcreate -n lv_app -L 50G vg_data          # fixed size
sudo lvcreate -n lv_logs -l 100%FREE vg_data    # all remaining space
sudo mkfs.xfs /dev/vg_data/lv_app
sudo mount /dev/vg_data/lv_app /app

# Inspect
sudo pvs; sudo vgs; sudo lvs                    # short summaries
```

```text
  LV      VG      Attr       LSize
  lv_app  vg_data -wi-ao---- 50.00g
  lv_logs vg_data -wi-ao---- 149.99g
```

```bash
# GROW online: the main reason LVM exists
sudo lvextend -r -L +20G /dev/vg_data/lv_app      # -r grows the filesystem too
# Out of space in the VG? Add a disk first:
sudo pvcreate /dev/sdd && sudo vgextend vg_data /dev/sdd
```

### Common Pitfalls

- **Forgetting `-r`** on `lvextend`: the volume grows but the filesystem doesn't, so `df` shows no change. Fix it with `resize2fs` (ext4) or `xfs_growfs` (xfs).
- **Shrinking:** xfs can't shrink at all. ext4 can only shrink **while unmounted**, and the filesystem must be shrunk **before** the LV. Take a backup first.
- **LVM isn't a backup or RAID:** losing one PV in a spanned VG can lose the data on it.

---

## 8. Swap

### Core Concept

**Swap** is disk space used as overflow when RAM is full. It prevents sudden out-of-memory crashes, but it's **much slower** than RAM. Heavy swapping means the server needs more memory.

### Practical Examples

```bash
swapon --show          # active swap
free -h                # RAM + swap usage

# Create a 2 GB swap file
sudo fallocate -l 2G /swapfile       # (use dd if fallocate isn't supported, e.g. on some filesystems)
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

cat /proc/sys/vm/swappiness          # 0–100: how eagerly the kernel swaps (default 60)
sudo sysctl vm.swappiness=10         # prefer RAM (put it in /etc/sysctl.d/ to persist)
```

**Pitfall:** Kubernetes nodes traditionally require swap to be **off**, and some databases recommend low swappiness. Follow the specific software's guidance.

---

## 9. "Disk Full" Troubleshooting

### How It Works

```mermaid
flowchart TD
    A["No space left on device"] --> B["df -h: which filesystem?"]
    B --> C{"Use% at 100%?"}
    C -- No --> I["df -i: out of INODES?<br/>find tiny files: sessions, cache, mail queue"]
    C -- Yes --> D["du / ncdu on that filesystem:<br/>what is big?"]
    D --> E{"du total much smaller than df?"}
    E -- Yes --> F["Deleted-but-open files:<br/>lsof +L1 → restart that process"]
    E -- No --> G["Usual suspects: /var/log, /var/lib/docker,<br/>journal, old kernels, /tmp, backups"]
```

### Practical Examples

```bash
df -h                                          # 1. which mount is full?
df -i                                          # 2. or out of inodes?
sudo du -xh /var --max-depth=2 | sort -rh | head -15   # 3. what's big?

sudo lsof +L1 | head                           # 4. deleted files still held open
```

```text
COMMAND  PID USER  FD  TYPE DEVICE  SIZE/OFF NLINK  NODE NAME
java    2210 app   1w  REG  259,1 9.1G      0      5521 /var/log/app/app.log (deleted)
```

That 9.1 GB is only freed when PID 2210 **restarts** (or closes the file).

**Safe space reclaimers:**

```bash
sudo journalctl --vacuum-size=500M             # shrink the systemd journal
sudo apt clean && sudo apt autoremove          # package cache + old kernels (Debian/Ubuntu)
sudo dnf clean all                             # (RHEL family)
docker system df && docker system prune        # unused images/containers (careful!)
sudo truncate -s 0 /var/log/app/huge.log       # empty a log WITHOUT deleting it
sudo find /var/log -name '*.gz' -mtime +30 -delete   # old rotated logs (preview without -delete first!)
```

### Common Pitfalls

- **`rm` on a log the app still writes to** frees nothing and loses the log. **`truncate`** it instead, and fix **logrotate** (see [Security Hardening](16-security-hardening.md)) so it doesn't happen again.
- **Deleting random files in `/var/lib`** (databases, Docker, package state) can corrupt services.
- **A full `/` breaks everything**: logins, sudo, services writing PID files. Monitor disk usage and alert at 80%.

---

## 10. Cheat Sheet

| Task | Command |
|---|---|
| List disks & partitions | `lsblk` · `lsblk -f` |
| UUID & filesystem type | `sudo blkid` |
| What's mounted where | `findmnt` · `df -hT` |
| Space / inodes | `df -h` · `df -i` |
| Biggest directories | `sudo du -xh DIR --max-depth=1 \| sort -rh \| head` · `ncdu -x /` |
| Partition a new disk | `sudo parted /dev/sdX --script mklabel gpt mkpart primary 0% 100%` |
| Format | `sudo mkfs.ext4 /dev/sdX1` · `sudo mkfs.xfs /dev/sdX1` |
| Mount / unmount | `sudo mount DEV DIR` · `sudo umount DIR` |
| Persist | `UUID=... DIR TYPE defaults,nofail 0 2` in `/etc/fstab` → `sudo mount -a` |
| Grow after a cloud resize | `growpart DISK N` → `resize2fs PART` / `xfs_growfs MOUNT` |
| LVM status | `sudo pvs` · `vgs` · `lvs` |
| Grow an LV + filesystem | `sudo lvextend -r -L +20G /dev/VG/LV` |
| Swap | `swapon --show` · `free -h` |
| Deleted-but-open files | `sudo lsof +L1` |
| Who's using a mount | `sudo fuser -vm DIR` |
