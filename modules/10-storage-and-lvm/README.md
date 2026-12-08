# Module 10 — Storage Management: EBS, Block Storage & LVM 💾

[⬅ Module 9](../09-text-processing/README.md) · [Roadmap](../../README.md) · [Back to start ⏫](../../README.md)

**You will learn:** block devices, attach vs mount, LVM (PV → VG → LV), and extending storage **without downtime**.

---

## 🧱 Core Concepts

- **Block** = fundamental storage unit = a disk.
- **AWS EC2** = compute (server) · **AWS EBS** = storage (disks).
- EC2 comes with a root volume (commonly 8 GB).

```mermaid
flowchart LR
    EC2[🖥️ EC2 instance] --- R[xvda<br/>root 8GB]
    EC2 --- V1[xvdf 10GB EBS]
    EC2 --- V2[xvdg 12GB EBS]
    EC2 --- V3[xvdh 14GB EBS]
```

### 🎯 Attached vs Mounted

```mermaid
flowchart LR
    A[Disk created in AWS] -->|Attach| B[Visible in lsblk]
    B -->|Format: mkfs.ext4| C[Has filesystem]
    C -->|Mount to a folder| D[Usable · visible in df -h ✅]
```

> **Attaching adds the block; mounting makes it usable.**

| Command | Shows |
|---|---|
| `lsblk` | all **attached** block devices |
| `df -h` | **mounted** filesystems + usage |

```bash
lsblk
# NAME    SIZE TYPE MOUNTPOINT
# xvda     8G  disk
# └─xvda1  8G  part /
# xvdf    10G  disk       ← attached, NOT mounted
```

---

## 🏗️ LVM Architecture

```mermaid
flowchart TD
    D1[💾 /dev/xvdf 10GB] --> PV1[PV]
    D2[💾 /dev/xvdg 12GB] --> PV2[PV]
    D3[💾 /dev/xvdh 14GB] --> PV3[PV not in VG]
    PV1 --> VG[📦 Volume Group<br/>tw_volume_group · 22GB]
    PV2 --> VG
    VG --> LV[📂 Logical Volume<br/>tw_lv · 10GB]
    VG -.-> FREE[12GB free in VG<br/>for later growth]
    LV --> FS[ext4 filesystem] --> MP["/mnt/tw_lv_mount"]
```

```
Physical Volume (PV) → raw disk prepared for LVM
Volume Group    (VG) → pool of PVs (sizes ADD UP)
Logical Volume  (LV) → resizable slice from the VG (your "drive")
```

**Why LVM?** Normal partitions are fixed. With LVM you can **grow (or shrink) volumes on the fly**, span multiple disks, and snapshot.

---

## 🔧 Step-by-Step Workflow

```mermaid
flowchart TD
    S1[1. sudo su -] --> S2[2. pvcreate disks] --> S3[3. vgcreate group] --> S4[4. lvcreate -L size -n name] --> S5[5. mkdir mount point] --> S6[6. mkfs.ext4 LV] --> S7[7. mount LV] --> S8[8. df -h verify]
```

```bash
# 1. root shell
sudo su -

# 2. Physical Volumes
pvcreate /dev/xvdf /dev/xvdg /dev/xvdh
pvdisplay                # or: pvs

# 3. Volume Group (combine two of them)
vgcreate tw_volume_group /dev/xvdf /dev/xvdg
vgdisplay                # or: vgs   → ~22GB

# 4. Logical Volume
lvcreate -L 10G -n tw_lv tw_volume_group
lvdisplay                # or: lvs

# 5. Mount point
mkdir /mnt/tw_lv_mount

# 6. Format
mkfs.ext4 /dev/tw_volume_group/tw_lv

# 7. Mount
mount /dev/tw_volume_group/tw_lv /mnt/tw_lv_mount

# 8. Verify
df -h
cd /mnt/tw_lv_mount && mkdir devops && echo "Hello!" > devops/hello.txt
```

## 💿 Mounting a raw volume (no LVM)

```bash
mkdir /mnt/tw_disk_mount
mkfs.ext4 /dev/xvdh                  # ⚠️ erases the disk
mount /dev/xvdh /mnt/tw_disk_mount
df -h
```

> ⚠️ `mkfs` **destroys existing data**. Double-check the device name with `lsblk`.

---

## 🚀 Killer Feature — Extend on the Fly

```mermaid
flowchart LR
    A[LV 10GB<br/>almost full] -->|lvextend -L +5G| B[LV 15GB] -->|resize2fs| C[Filesystem sees 15GB ✅<br/>no downtime, no remount]
```

```bash
lvextend -L +5G /dev/tw_volume_group/tw_lv
resize2fs /dev/tw_volume_group/tw_lv      # ext4
df -h                                     # now 15GB

# shortcut: extend AND resize filesystem in one go
lvextend -r -L +5G /dev/tw_volume_group/tw_lv

# use all free space
lvextend -r -l +100%FREE /dev/tw_volume_group/tw_lv
```

> For **xfs** use `xfs_growfs /mount/point` instead of `resize2fs`.

### Out of VG space? Add a disk

```bash
pvcreate /dev/xvdh
vgextend tw_volume_group /dev/xvdh
lvextend -r -L +10G /dev/tw_volume_group/tw_lv
```

## 💾 Make the mount permanent (`/etc/fstab`)

`mount` is lost on reboot. Add a line:

```bash
blkid /dev/tw_volume_group/tw_lv           # get UUID
echo '/dev/tw_volume_group/tw_lv /mnt/tw_lv_mount ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a                              # test — must give no error!
```

## 🔁 Unmounting

```bash
umount /mnt/tw_lv_mount
fuser -mv /mnt/tw_lv_mount     # who is using it? (if "target is busy")
```

---

## 📋 LVM Cheat Sheet

| Command | Purpose |
|---|---|
| `lsblk` | list block devices |
| `pvcreate` / `pvdisplay` / `pvs` | physical volumes |
| `vgcreate` / `vgdisplay` / `vgs` / `vgextend` | volume groups |
| `lvcreate -L -n` / `lvdisplay` / `lvs` | logical volumes |
| `lvextend -L +size` (`-r` resize fs) | grow LV |
| `mkfs.ext4` | format |
| `mount` / `umount` | attach / detach to path |
| `resize2fs` | grow ext4 filesystem |
| `df -h` | mounted usage |

---

## 🧪 Mini Lab (EC2)

1. In AWS: **EBS → Create volume** (2 × 5 GB) in the same Availability Zone as your instance → **Attach**.
2. `lsblk` (see `xvdf`, `xvdg` or `nvme1n1`, `nvme2n1` on newer instances).
3. Build PV → VG → LV (3 GB) → format → mount.
4. Write a file, then `lvextend -r -L +2G` and confirm with `df -h` that the file is intact.

## ❓ Recall Questions

<details><summary>1. Attach vs mount?</summary>Attach adds the block device (lsblk); mount makes it usable at a path (df -h).</details>
<details><summary>2. PV → VG → LV?</summary>Raw disks → pooled group → resizable slices.</details>
<details><summary>3. Why LVM?</summary>Resize volumes dynamically without downtime or data migration.</details>
<details><summary>4. After lvextend what else is needed?</summary>Resize the filesystem (resize2fs / xfs_growfs) or use lvextend -r.</details>
<details><summary>5. How to keep a mount after reboot?</summary>Add it to /etc/fstab.</details>

[⬅ Module 9](../09-text-processing/README.md) · [Roadmap](../../README.md)
