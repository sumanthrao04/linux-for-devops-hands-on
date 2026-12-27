Before breaking anything, create a **safe 100 MB virtual disk** on your CentOS 9 VM. This lets you fill disks and exhaust inodes to 100% without ever freezing or crashing your actual operating system.

### One-Time Safe Lab Setup (Run Once as Root / `sudo`)

```bash
sudo mkdir -p /mnt/lab_disk
sudo dd if=/dev/zero of=/tmp/lab_disk.img bs=1M count=100
sudo mkfs.ext4 /tmp/lab_disk.img
sudo mount -o loop /tmp/lab_disk.img /mnt/lab_disk
df -h /mnt/lab_disk

```

*(You now have a dedicated ~93 MB test mount at `/mnt/lab_disk`.)*

---

## Scenario 1: Disk 100% Full (`No space left on device`)

### 1. Create the Failure (Break It)

Simulate a runaway application log filling the entire partition:

```bash
sudo dd if=/dev/zero of=/mnt/lab_disk/app.log bs=1M count=95
# Try writing a new file to see the error:
sudo touch /mnt/lab_disk/test.txt

```

*Expected Error:* `dd: error writing '/mnt/lab_disk/app.log': No space left on device`

### 2. Troubleshoot Step-by-Step

1. **Confirm which mount is 100% full:**
```bash
df -h

```


*(Look at `Use%` = `100%` on `/mnt/lab_disk`.)*
2. **Find the largest directories/files inside that mount:**
```bash
sudo du -sh /mnt/lab_disk/* | sort -rh | head -n 10

```


*(You will immediately see `app.log` consuming ~90M+.)*
3. **Alternative (find all files > 50 MB):**
```bash
sudo find /mnt/lab_disk -type f -size +50M -exec ls -lh {} +

```



### 3. Fix & Verify

* **Best Practice (Truncate, don't `rm` if an app is actively writing to it):**
```bash
sudo truncate -s 0 /mnt/lab_disk/app.log
# Or: sudo sh -c '> /mnt/lab_disk/app.log'

```


* **Verify:**
```bash
df -h /mnt/lab_disk

```


*(Usage drops back to ~1%. In production, configure `logrotate` so it doesn't happen again.)*

### 4. Interview Answer (45 Seconds)

> "When I see `No space left on device`, I first run `df -h` to identify which filesystem mount is at 100%. Next, I drill down into that mount using `du -sh * | sort -rh | head -n 10` or `find -type f -size +100M` to locate the largest files—usually runaway logs in `/var/log` or unpruned container images. Instead of running `rm` on an active log file—which can leave the file descriptor open—I safely clear it using `truncate -s 0 <logfile>` to reclaim space immediately without restarting the application. Finally, I verify with `df -h` and check `logrotate` or disk alerts to prevent recurrence."

---

## Scenario 2: Inodes Exhausted (Free GBs, Yet Writes Fail)

### 1. Create the Failure (Break It)

Check how many inodes `/mnt/lab_disk` has (~25,600), then create thousands of tiny 0-byte files until inodes hit 100% while disk space stays nearly empty:

```bash
sudo mkdir -p /mnt/lab_disk/tiny_files
# Create 26,000 empty files (this takes ~5 seconds):
sudo bash -c 'for i in {1..26000}; do touch /mnt/lab_disk/tiny_files/file_$i 2>/dev/null || break; done'
# Now try creating one more file:
sudo touch /mnt/lab_disk/newfile.txt

```

*Expected Error:* `No space left on device` — even though disk space is only ~10% used!

### 2. Troubleshoot Step-by-Step

1. **Check disk space (the trap):**
```bash
df -h /mnt/lab_disk

```


*(Shows ~80%+ free space!)*
2. **Check inode usage (the real culprit):**
```bash
df -i /mnt/lab_disk

```


*(Shows `IUse%` = `100%`!)*
3. **Find which directory holds the most files:**
```bash
sudo find /mnt/lab_disk -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -n 10

```


*(Points straight to `/mnt/lab_disk/tiny_files`.)*

### 3. Fix & Verify

* **Delete the flood of tiny files safely** *(using `find ... -delete` avoids `Argument list too long` errors that `rm *` throws)*:
```bash
sudo find /mnt/lab_disk/tiny_files -type f -delete

```


* **Verify:**
```bash
df -i /mnt/lab_disk

```


*(Inode usage drops back to ~1%.)*

### 4. Interview Answer (45 Seconds)

> "If an application throws `No space left on device` but `df -h` shows plenty of free gigabytes, I immediately run `df -i` to check inode utilization. Every file and directory consumes an inode, so millions of tiny files—like stuck cron mail spools, session files, or cache files—can exhaust inodes at 100%. I locate the offending directory using `find /path -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head`. Since `rm *` fails with 'Argument list too long', I clean them up with `find <dir> -type f -delete` and confirm recovery with `df -i`."

---

## Scenario 3: Ghost Space (Deleted File Still Holding Disk)

### 1. Create the Failure (Break It)

Have a background process hold a large file open, then **delete (`rm`)** the file while the process is still running:

```bash
# Install lsof if not already present on CentOS 9:
sudo dnf install -y lsof

# Create an 80 MB file:
sudo dd if=/dev/zero of=/mnt/lab_disk/ghost.log bs=1M count=80

# Start a background process holding the file open:
sudo tail -f /mnt/lab_disk/ghost.log > /dev/null 2>&1 &

# Now delete the file while tail is still holding it:
sudo rm -f /mnt/lab_disk/ghost.log

```

### 2. Troubleshoot Step-by-Step

1. **Spot the mismatch between `df` and `du`:**
```bash
df -h /mnt/lab_disk      # Still shows ~85-90% FULL!
sudo du -sh /mnt/lab_disk # Shows only ~16K!

```


2. **Find deleted files still held open by running processes:**
```bash
sudo lsof +L1 /mnt/lab_disk
# Or across the whole system:
sudo lsof | grep deleted

```


*(You will see `tail`, its **PID**, and `/mnt/lab_disk/ghost.log (deleted)`.)*

### 3. Fix & Verify

* **Fix (Gracefully restart or kill the PID holding the file descriptor):**
```bash
# Replace <PID> with the PID shown in lsof:
sudo kill <PID>

```


*(In production, you would run `sudo systemctl restart <service>` or `systemctl reload <service>`.)*
* **Verify:**
```bash
df -h /mnt/lab_disk

```


*(The 80 MB is immediately released by the kernel!)*

### 4. Interview Answer (45 Seconds)

> "When `df -h` shows a partition is full but `du -sh` shows almost nothing, it means a large file was deleted with `rm` while a running process still holds an open file descriptor to it—so the Linux kernel hasn't freed the disk blocks yet. I run `lsof +L1` or `lsof | grep deleted` to identify the exact PID and process holding the deleted file. Then I gracefully restart or reload that service via `systemctl`—or if I cannot restart a critical service immediately, I truncate its file descriptor via `/proc/<PID>/fd/<FD>`—and verify the space is reclaimed with `df -h`."

---

### Clean Up When Done (Optional)

```bash
sudo umount /mnt/lab_disk
sudo rm -f /tmp/lab_disk.img

```

Try these three on your CentOS 9 VM first—once you're ready, let me know and we'll move to **Scenarios 4, 5, and 6 (Processes, `systemd`, High CPU, and OOM Killer)**.