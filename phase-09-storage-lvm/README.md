# **Linux Storage and LVM – Senior DevOps Interview Guide**

Linux storage and **LVM (Logical Volume Manager)** are important topics for DevOps and SRE engineers. You should understand how disks are detected, partitioned, formatted, mounted, extended, and troubleshot in production.

We'll use **CentOS/RHEL-style commands** and practical examples you can try in your VirtualBox lab.

## **1. Linux storage architecture**

A typical Linux storage setup looks like this:

**Filesystem**

XFS / ext4

**Logical Volume (LV)**

/dev/vg_data/lv_data

**Volume Group (VG)**

vg_data – storage pool

**Physical Volumes (PV)**

/dev/sdb1 + /dev/sdc1

**Physical Disks**

/dev/sdb + /dev/sdc

**Remember these three LVM components:**

| Component | Meaning                                                        |
| --------- | -------------------------------------------------------------- |
| PV        | Physical Volume – disk or partition initialized for LVM        |
| VG        | Volume Group – pool of storage made from PVs                   |
| LV        | Logical Volume – usable virtual block device created from a VG |

## **2. Basic Linux storage commands**

| Command                    | Purpose                                |
| -------------------------- | -------------------------------------- |
| `lsblk`                    | List disks and partitions              |
| `fdisk -l`                 | Display partition information          |
| `blkid`                    | Display filesystem UUID and type       |
| `df -hT`                   | Show mounted filesystem usage and type |
| `du -sh /var/log`          | Show directory size                    |
| `findmnt`                  | Show mounted filesystems               |
| `mount`                    | Mount a filesystem                     |
| `umount`                   | Unmount a filesystem                   |
| `parted -l`                | Display partition tables               |
| `ls -l /dev/disk/by-uuid/` | List disk UUID links                   |

Example:

```bash
lsblk
df -hT
fdisk -l
blkid
findmnt
```

**Interview question: What is the difference between&#x20;**`df`**&#x20;and&#x20;**`du`**?**

- `df -h` shows filesystem-level used and available space.
- `du -sh` shows the space consumed by files and directories.
- They can differ because of deleted-but-still-open files, filesystem metadata, and reserved space.

## **3. What is LVM?**

LVM stands for **Logical Volume Manager**.

It allows you to manage storage flexibly without depending entirely on fixed disk partitions.

For example, suppose your application storage is 20 GB and it becomes full. With LVM, you can add another disk to the volume group and extend the logical volume without rebuilding the entire storage layout.

**Benefits:**

- Dynamically extend logical volumes.
- Combine multiple disks into one storage pool.
- Reduce or reorganize storage where the filesystem supports it.
- Create snapshots.
- Simplify storage management.

## **4. Hands-on LVM lab**

Let's assume you add a new **10 GB virtual disk** to your CentOS VirtualBox machine. Linux detects it as `/dev/sdb`.



Important

&#x20;The commands below initialize `/dev/sdb` and create a filesystem. Make sure `/dev/sdb` is the new, empty disk. Do not run them on your OS disk or a disk containing data.



### **Step 1: Identify the new disk**

```bash
lsblk
fdisk -l
```

Example output:

```plaintext
NAME   SIZE TYPE MOUNTPOINT
sda     40G disk
├─sda1   1G part /boot
└─sda2  39G part /
sdb     10G disk
```

Here, `/dev/sdb` is the additional disk.

### **Step 2: Create a physical volume**

```bash
pvcreate /dev/sdb
```

Verify:

```bash
pvs
pvdisplay
```

### **Step 3: Create a volume group**

```bash
vgcreate vg_data /dev/sdb
```

Verify:

```bash
vgs
vgdisplay
```

`vg_data` is now your storage pool.

### **Step 4: Create a logical volume**

Create a 5 GB logical volume:

```bash
lvcreate -L 5G -n lv_app vg_data
```

Verify:

```bash
lvs
lvdisplay
```

The logical volume will be available at:

```plaintext
/dev/vg_data/lv_app
```

### **Step 5: Create a filesystem**

For CentOS/RHEL, XFS is commonly used.

```bash
mkfs.xfs /dev/vg_data/lv_app
```

This formats the logical volume. It erases existing data on that LV.

### **Step 6: Mount the logical volume**

```bash
mkdir -p /data/app

mount /dev/vg_data/lv_app /data/app
```

Verify:

```bash
df -hT
lsblk
```

### **Step 7: Make the mount persistent**

Get the UUID:

```bash
blkid /dev/vg_data/lv_app
```

Edit `/etc/fstab`:

```bash
vi /etc/fstab
```

Add an entry using the actual UUID returned by `blkid`:

```plaintext
UUID=<your-uuid>  /data/app  xfs  defaults  0  0
```

Test the configuration:

```bash
umount /data/app
mount -a
df -hT
```

If `mount -a` succeeds, the entry is valid. Keep an existing recovery path before changing `/etc/fstab`, because a bad entry can cause boot issues.

## **5. How to extend LVM in production**

This is one of the most important senior DevOps interview scenarios.

**Scenario:** Your `/data/app` filesystem is 5 GB and running out of space. You need to increase it to 8 GB.

First check available space:

```bash
vgs
lvs
df -hT
```

If the VG has at least 3 GB free, extend the LV and filesystem together:

```bash
lvextend -L +3G -r /dev/vg_data/lv_app
```

Verify:

```bash
lvs
df -hT /data/app
```

The `-r` option asks LVM to resize the filesystem along with the logical volume.

### **What if the volume group has no free space?**

Add another disk, for example `/dev/sdc`.

```bash
lsblk
pvcreate /dev/sdc
vgextend vg_data /dev/sdc
vgs
```

Now extend the logical volume:

```bash
lvextend -L +3G -r /dev/vg_data/lv_app
```

The VG can combine storage from multiple PVs.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.redhat.com\&sz=32)

Red Hat Documentation+2



## **6. Important LVM commands – interview cheat sheet**

| Command     | Description             |
| ----------- | ----------------------- |
| `pvs`       | List physical volumes   |
| `pvdisplay` | Detailed PV information |
| `pvcreate`  | Create a PV             |
| `pvremove`  | Remove PV metadata      |
| `vgs`       | List volume groups      |
| `vgdisplay` | Detailed VG information |
| `vgcreate`  | Create a VG             |
| `vgextend`  | Add PV to a VG          |
| `vgreduce`  | Remove PV from a VG     |
| `lvs`       | List logical volumes    |
| `lvdisplay` | Detailed LV information |
| `lvcreate`  | Create an LV            |
| `lvextend`  | Extend an LV            |
| `lvreduce`  | Reduce an LV            |
| `lvremove`  | Remove an LV            |

## **7. XFS vs EXT4 – important interview topic**

| Feature               | XFS          | EXT4         |
| --------------------- | ------------ | ------------ |
| Grow filesystem       | Yes          | Yes          |
| Shrink filesystem     | No           | Yes, offline |
| Common resize command | `xfs_growfs` | `resize2fs`  |
| Common in RHEL        | Yes          | Yes          |

**Important:** XFS cannot be shrunk. If you need a smaller XFS filesystem, back up the data, recreate it at the desired size, and restore the data.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.redhat.com\&sz=32)

Red Hat Documentation+1



### **Filesystem resize commands**

For XFS:

```bash
xfs_growfs /data/app
```

For EXT4:

```bash
resize2fs /dev/vg_data/lv_app
```

When extending an LV, you can use `lvextend -r` to resize both the LV and supported filesystem.

## **8. LVM snapshots**

An LVM snapshot captures a point-in-time view of a logical volume.

Example:

```bash
lvcreate -L 1G -s -n lv_app_snapshot \
/dev/vg_data/lv_app
```

Verify:

```bash
lvs
```

Remove the snapshot:

```bash
lvremove /dev/vg_data/lv_app_snapshot
```

**Where are snapshots useful?**

- Before application upgrades.
- Before configuration changes.
- Before maintenance activities.
- For short-term recovery workflows.

Remember: snapshots are not a replacement for proper backups. Their space requirements and performance impact must be monitored.

## **9. Production troubleshooting scenarios**

**Scenario 1: Disk usage is 100%.**

```bash
df -hT
du -xhd1 /var
find /var -type f -size +500M
```

Check for deleted files still held open:

```bash
lsof +L1
```

**Scenario 2: VG has free space, but filesystem is full.**

```bash
vgs
lvs
df -hT
lvextend -L +5G -r /dev/vg_data/lv_app
```

**Scenario 3: Disk was expanded in VMware or AWS, but Linux doesn't show the new size.**

Check:

```bash
lsblk
fdisk -l
```

For a supported SCSI device, rescan it:

```bash
echo 1 > /sys/class/block/sdb/device/rescan
```

Then check the PV size and resize it if necessary:

```bash
pvresize /dev/sdb
pvs
vgs
```

If the PV is on a partition, rescan and grow the partition first using an appropriate partitioning procedure, then run `pvresize` on that partition.

**Scenario 4: Need to remove a disk from a VG safely.**

Move allocated extents to another PV with enough free space:

```bash
pvmove /dev/sdb
vgreduce vg_data /dev/sdb
pvremove /dev/sdb
```

Do not remove a PV while it still contains allocated data.

## **10. Senior DevOps interview questions**

Try answering these without looking at the notes.

**Interview practice**

0/8 answers viewed

**1. What is the difference between PV, VG and LV?**

Show answer

**2. How do you extend an LVM filesystem online?**

Show answer

**3. Can you shrink an XFS filesystem?**

Show answer

**4. What happens if a VG runs out of free space?**

Show answer

**5. What is pvmove used for?**

Show answer

**6. What is an LVM snapshot?**

Show answer

**7. What is the difference between lvextend and vgextend?**

Show answer

**8. How do you troubleshoot a filesystem showing 100% usage?**

Show answer

## **11. Your hands-on practice checklist**

- Add a second virtual disk in VirtualBox.
- Identify the disk using `lsblk`.
- Create a PV using `pvcreate`.
- Create a VG using `vgcreate`.
- Create an LV using `lvcreate`.
- Format it with XFS.
- Mount it and configure `/etc/fstab`.
- Extend the LV using `lvextend -r`.
- Add another PV using `vgextend`.
- Create and remove an LVM snapshot.

**My recommendation:** Practise the full workflow until you can explain it confidently. LVM extension, disk expansion, filesystem troubleshooting, and safe disk removal are particularly useful for senior DevOps/SRE interviews.

For deeper reference, use the official [Red Hat LVM administration guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/?utm_source=chatgpt.com).

Next, I can walk you through a **realistic LVM lab in CentOS VirtualBox**, including adding two disks and expanding a full `/data` filesystem step by step.