For a **Senior DevOps Engineer with 5 years of experience**, Linux troubleshooting is one of the most important interview topics.

Interviewers generally don't expect you to simply explain Linux commands. They want to know how you troubleshoot a production server when something goes wrong, identify the root cause, fix the issue, and prevent it from happening again.

Since you're practising on **CentOS using VirtualBox**, I'll use CentOS/RHEL commands and real-world production scenarios.

# **Linux troubleshooting – Senior DevOps interview preparation**

I recommend preparing these 15 troubleshooting areas thoroughly.

## **Linux troubleshooting roadmap**

15 important interview areas, ordered by practical relevance

01

**High CPU utilization**

Critical

02

**High memory utilization**

Critical

03

**Disk space issues**

Critical

04

**Linux server not reachable**

Critical

05

**Process troubleshooting**

High

06

**Systemd and service failures**

Critical

07

**Network troubleshooting**

Critical

08

**File permissions and ownership**

High

09

**Disk I/O and performance**

High

10

**Load average troubleshooting**

High

11

**Boot issues and kernel problems**

High

12

**SSH troubleshooting**

High

13

**DNS troubleshooting**

High

14

**Log analysis and troubleshooting**

Critical

15

**Zombie and orphan processes**

Medium

# **1. High CPU utilization troubleshooting**

Very frequently asked

**Interview question:**

Your production Linux server is experiencing 100% CPU utilization. How will you troubleshoot?

**Step-by-step approach:**

Step 1: Check CPU utilization.

```bash
top
```

Step 2: Identify the process consuming CPU.

```bash
top -o %CPU
```

Step 3: Check process details.

```bash
ps aux --sort=-%cpu | head
```

Step 4: Check CPU core information.

```bash
lscpu
```

Step 5: Check CPU utilization over time.

```bash
sar -u 1 5
```

Step 6: Check process threads if necessary.

```bash
top -H -p <PID>
```

**Possible root causes:**

- Application consuming excessive CPU.
- Infinite loops in application code.
- Too many concurrent requests.
- Excessive background processes.
- High system load due to resource contention.

**How to fix:**

- Identify the application causing the issue.
- Check application logs and thread dumps.
- Restart the service if necessary and approved.
- Optimize application code or scale resources.
- Configure appropriate CPU limits in Kubernetes where applicable.

**Senior-level follow-up:** How do you differentiate between user CPU, system CPU, I/O wait and CPU steal?

```bash
top
mpstat -P ALL 1
```

Understand these CPU metrics:

| Metric | Meaning    |
| ------ | ---------- |
| us     | User CPU   |
| sy     | System CPU |
| id     | Idle CPU   |
| wa     | I/O wait   |
| st     | Steal time |

# **2. High memory utilization**

Very frequently asked

**Interview question:**

Your Linux server memory utilization is 95%. How do you troubleshoot?

Commands:

```bash
free -h
```

```bash
top
```

```bash
ps aux --sort=-%mem | head
```

```bash
vmstat 1 5
```

Check memory information:

```bash
cat /proc/meminfo
```

Check OOM killer events:

```bash
dmesg -T | grep -i "out of memory"
```

Or:

```bash
journalctl -k | grep -i oom
```

**Things you should understand:**

- Physical memory versus virtual memory.
- Swap memory.
- Linux page cache and buffers.
- Memory leaks.
- OOM Killer.
- Process memory consumption.

**Interview follow-up:** Linux shows 90% memory utilization. Does that always mean a memory issue?

Answer: No. Linux uses available memory for page cache and buffers. I would check `available` memory using `free -h`, swap activity and application memory consumption before concluding that the server has a memory problem.

# **3. Disk space troubleshooting**

Very frequently asked

**Interview question:**

Your production server disk usage reaches 100%. What will you do?

Step 1: Check filesystem utilization.

```bash
df -h
```

Step 2: Identify which directory consumes space.

```bash
du -sh /*
```

Step 3: Find large files.

```bash
find /var -type f -size +500M -ls
```

Step 4: Check inode utilization.

```bash
df -i
```

Step 5: Check deleted files still held open by processes.

```bash
lsof +L1
```

**Common root causes:**

- Application logs growing continuously.
- Old backup files.
- Docker images and unused containers.
- Large temporary files.
- Log rotation not configured.
- Too many small files exhausting inodes.

**Docker-specific troubleshooting:**

```bash
docker system df
docker ps -a
docker images
```

**Important:** Never randomly delete production logs or application files. Identify the owner, confirm whether the file is needed, and follow the cleanup or log rotation process.

# **4. Linux server is not reachable**

Very frequently asked

**Interview question:**

An EC2 Linux instance is running, but you cannot connect to it using SSH. How will you troubleshoot?

Follow this order:

```bash
ping <server-ip>
```

Check network connectivity:

```bash
ip addr
ip route
```

Check SSH port connectivity:

```bash
nc -zv <server-ip> 22
```

Check SSH service:

```bash
systemctl status sshd
```

Check whether SSH is listening:

```bash
ss -tulpn | grep :22
```

Check firewall:

```bash
firewall-cmd --list-all
```

Check SSH logs:

```bash
journalctl -u sshd
```

**Possible reasons:**

1. Server is down.
2. Network connectivity issue.
3. Security group is blocking port 22.
4. Firewall is blocking SSH.
5. SSH service is stopped.
6. Incorrect SSH key or permissions.
7. Routing or subnet issue.

**Senior DevOps angle:** For an AWS EC2 instance, also check:

- Security groups.
- Network ACLs.
- Route tables.
- Internet Gateway or NAT Gateway, depending on connectivity.
- Instance status checks.
- Public/private IP configuration.

# **5. Process troubleshooting**

**Interview question:** An application process is consuming resources or not responding. How will you troubleshoot?

```bash
ps -ef
```

```bash
ps aux | grep java
```

```bash
pgrep -a java
```

Check process details:

```bash
ps -p <PID> -o pid,ppid,%cpu,%mem,stat,cmd
```

Kill a process gracefully:

```bash
kill -15 <PID>
```

Force kill only when necessary:

```bash
kill -9 <PID>
```

Check process hierarchy:

```bash
pstree -p
```

Understand:

- PID
- PPID
- Foreground and background processes
- Signals
- Zombie processes
- Orphan processes

# **6. Systemd and service troubleshooting**

Very frequently asked

**Interview question:** Your application service is failing to start. What will you check?

```bash
systemctl status nginx
```

Check detailed service logs:

```bash
journalctl -u nginx -xe
```

Check recent logs:

```bash
journalctl -u nginx -n 100
```

Check service configuration:

```bash
systemctl cat nginx
```

Check whether the required port is already occupied:

```bash
ss -tulpn
```

Restart service:

```bash
systemctl restart nginx
```

Enable service at boot:

```bash
systemctl enable nginx
```

**Possible root causes:**

- Incorrect configuration.
- Port already in use.
- Missing dependencies.
- Permission issues.
- Incorrect environment variables.
- Application startup failure.

**Senior-level question:** What is the difference between `systemctl restart` and `systemctl reload`?

- `restart`: Stops and starts the service.
- `reload`: Asks the service to reload its configuration without a full restart, if supported.

# **7. Linux networking troubleshooting**

Very frequently asked

**Interview question:** Your application server cannot communicate with another server. How will you troubleshoot?

Important commands:

```bash
ip addr
```

```bash
ip route
```

```bash
ping <IP>
```

```bash
traceroute <IP>
```

```bash
ss -tulpn
```

```bash
netstat -tulpn
```

```bash
curl -v http://example.com
```

```bash
nc -zv <hostname> <port>
```

Understand these networking concepts:

- TCP vs UDP.
- Three-way handshake.
- Ports and sockets.
- Routing table.
- Default gateway.
- Firewall rules.
- DNS resolution.
- TCP connection states.
- Connection timeout vs connection refused.

**Example scenario:**

Your application cannot connect to a database on port 5432.

```bash
nc -zv db-server 5432
```

If it fails, check:

1. DNS resolution.
2. Network route.
3. Firewall rules.
4. Database server status.
5. Whether PostgreSQL listens on port 5432.
6. Database access configuration.

# **8. File permission troubleshooting**

**Interview question:** Your application is unable to read a configuration file. How will you troubleshoot?

```bash
ls -l config.properties
```

Check ownership:

```bash
ls -ld /opt/application
```

Change ownership:

```bash
chown appuser:appgroup config.properties
```

Change permissions:

```bash
chmod 644 config.properties
```

Check directory traversal permissions:

```bash
namei -l /opt/application/config.properties
```

Check SELinux:

```bash
getenforce
```

```bash
ausearch -m AVC -ts recent
```

Understand:

- Read, write and execute permissions.
- User, group and others.
- Numeric permissions: 755, 644, 700.
- SUID, SGID and sticky bit.
- ACL.
- SELinux.

# **9. Disk I/O troubleshooting**

**Interview question:** The server has high disk I/O wait, and the application is responding slowly. How will you troubleshoot?

```bash
iostat -xz 1 5
```

```bash
iotop
```

```bash
vmstat 1 5
```

```bash
lsblk
```

```bash
df -h
```

Important metrics:

- IOPS.
- Disk throughput.
- I/O wait.
- Read/write latency.
- Queue depth.
- Disk utilization.

Check whether the problem is caused by heavy database queries, log writing, backup jobs or storage latency.

# **10. Load average troubleshooting**

**Interview question:** Your Linux server load average is 20. Is it a CPU issue?

Check:

```bash
uptime
```

```bash
top
```

```bash
vmstat 1 5
```

**Important concept:**

Linux load average represents the average number of tasks that are runnable or in uninterruptible sleep.

Example:

```plaintext
load average: 10.00, 8.00, 6.00
```

These represent:

- 1-minute load average.
- 5-minute load average.
- 15-minute load average.

You must compare load average against the number of CPU cores.

For example, a load average of 10 on a 2-core server deserves investigation. The same load on a 32-core server may be less concerning.

# **11. Boot issues and kernel troubleshooting**

**Interview question:** Your Linux server is not booting after a configuration change. How will you troubleshoot?

Commands:

```bash
journalctl -b
```

```bash
journalctl -p err -b
```

```bash
dmesg -T
```

```bash
systemctl --failed
```

```bash
lsblk
```

Understand:

- GRUB bootloader.
- Linux kernel.
- initramfs.
- systemd targets.
- Filesystem mounting.
- `/etc/fstab`.
- Kernel panic.
- Emergency mode and rescue mode.

# **12. SSH troubleshooting**

**Interview question:** SSH connection gives Permission denied. How will you troubleshoot?

```bash
ssh -vvv user@server
```

Check permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_rsa
```

Check SSH service:

```bash
systemctl status sshd
```

Check authentication logs:

```bash
journalctl -u sshd
```

Check SSH configuration:

```bash
sshd -T
```

Understand public/private keys, authorized_keys, password authentication, SSH agent and host key verification.

# **13. DNS troubleshooting**

**Interview question:** You can ping an IP address but cannot access the application using its hostname. What will you do?

```bash
cat /etc/resolv.conf
```

```bash
nslookup example.com
```

```bash
dig example.com
```

```bash
getent hosts example.com
```

Check:

- DNS server configuration.
- A record.
- CNAME record.
- DNS propagation and caching.
- `/etc/hosts`.
- Search domains.

# **14. Log analysis and troubleshooting**

**Interview question:** Your application is failing in production. How will you identify the issue from Linux logs?

Important log locations:

| Log file                   | Purpose                            |
| -------------------------- | ---------------------------------- |
| `/var/log/messages`        | General system logs on CentOS/RHEL |
| `/var/log/secure`          | Authentication and security        |
| `/var/log/cron`            | Cron job logs                      |
| `/var/log/boot.log`        | Boot-related logs                  |
| `/var/log/audit/audit.log` | Audit events                       |

Useful commands:

```bash
tail -f /var/log/messages
```

```bash
grep -i error /var/log/messages
```

```bash
journalctl -xe
```

```bash
journalctl --since "1 hour ago"
```

```bash
dmesg -T
```

Learn how to correlate timestamps between application logs, system logs and deployment events.

# **15. Zombie and orphan processes**

**Interview question:** What is a zombie process, and how do you identify it?

```bash
ps aux | grep Z
```

Or:

```bash
ps -eo pid,ppid,stat,cmd | grep Z
```

- **Zombie:** A process that has exited, but its parent has not collected its exit status.
- **Orphan:** A running process whose parent has exited. It is adopted by another process, commonly PID 1 or a subreaper.

A zombie cannot be terminated with `kill -9` because it has already exited. Investigate the parent process and why it is not reaping its children.

# **Most asked real-world Linux troubleshooting interview questions**

These are the scenario-based questions I would particularly prepare for a senior DevOps interview.

| No. | Interview question                                                          |
| --- | --------------------------------------------------------------------------- |
| 1   | Production server CPU utilization suddenly reaches 100%. What do you do?    |
| 2   | Linux server memory is 95%. How do you identify the process?                |
| 3   | Disk utilization reaches 100%. How do you find the root cause?              |
| 4   | `df -h` shows 100%, but `du -sh` shows less usage. Why?                     |
| 5   | Disk space is available, but you cannot create a file. Why?                 |
| 6   | Your server is running, but SSH is not working.                             |
| 7   | An application service is continuously restarting. How do you troubleshoot? |
| 8   | Application is running, but port 8080 is not accessible.                    |
| 9   | Server load average is high, but CPU utilization is low. Why?               |
| 10  | A process is stuck in D state. How do you troubleshoot?                     |
| 11  | How do you troubleshoot an OOM Killer event?                                |
| 12  | How do you identify which process is consuming disk I/O?                    |
| 13  | How do you troubleshoot DNS resolution failures?                            |
| 14  | How do you identify which process is listening on a particular port?        |
| 15  | What happens when the `/etc/fstab` configuration is incorrect?              |
| 16  | How do you troubleshoot a Linux server that fails to boot?                  |
| 17  | What is the difference between soft link and hard link?                     |
| 18  | How do you identify zombie processes?                                       |
| 19  | How do you troubleshoot SELinux permission denials?                         |
| 20  | How do you investigate a sudden increase in application response time?      |

# **Essential Linux commands for a Senior DevOps Engineer**

You should be comfortable using these without referring to documentation.

| Category    | Commands                                                       |
| ----------- | -------------------------------------------------------------- |
| CPU         | `top`, `htop`, `mpstat`, `lscpu`, `sar`                        |
| Memory      | `free`, `vmstat`, `pmap`, `ps`                                 |
| Disk        | `df`, `du`, `lsblk`, `blkid`, `iostat`                         |
| Processes   | `ps`, `top`, `pgrep`, `kill`, `pstree`                         |
| Networking  | `ip`, `ss`, `ping`, `traceroute`, `curl`, `nc`                 |
| DNS         | `dig`, `nslookup`, `getent`                                    |
| Services    | `systemctl`, `journalctl`                                      |
| Logs        | `tail`, `grep`, `awk`, `sed`, `less`                           |
| Permissions | `chmod`, `chown`, `umask`, `getfacl`, `setfacl`                |
| Storage     | `fdisk`, `parted`, `mount`, `umount`, `lvdisplay`, `vgdisplay` |
| Security    | `getenforce`, `ausearch`, `firewall-cmd`                       |
| Boot        | `dmesg`, `grub2-mkconfig`, `journalctl -b`                     |

# **How to answer troubleshooting questions in a senior interview**

Don't just give commands. Follow a structured troubleshooting approach.

## **Production troubleshooting methodology**

1. **Understand the problem**

   Ask when it started, which application is affected and whether it affects one server or multiple servers.
2. **Check system health**

   Check CPU, memory, disk, network and load average.
3. **Identify the root cause**

   Analyze processes, logs, ports, services and system metrics.
4. **Apply corrective action**

   Fix the actual issue, following production change procedures.
5. **Validate recovery**

   Confirm application availability, logs, resource utilization and connectivity.
6. **Prevent recurrence**

   Configure monitoring, alerts, log rotation, automation and capacity planning.

An impressive interview statement:

"I follow a systematic troubleshooting approach. First, I understand the impact and scope of the issue. Then I check system-level metrics such as CPU, memory, disk and network utilization. I identify the affected process or service, analyze system and application logs, isolate the root cause, and apply the appropriate fix. Finally, I validate service recovery and implement monitoring or automation to prevent recurrence."

# **Hands-on practice in your CentOS VirtualBox**

Reading alone is not enough. You should simulate production issues in your lab.

| Lab    | What you should practise                         |
| ------ | ------------------------------------------------ |
| Lab 1  | Generate CPU load and identify the process       |
| Lab 2  | Consume memory and observe system behavior       |
| Lab 3  | Fill a test filesystem and troubleshoot          |
| Lab 4  | Stop SSH and troubleshoot connectivity           |
| Lab 5  | Break an Nginx configuration and fix the service |
| Lab 6  | Configure incorrect file permissions             |
| Lab 7  | Block a test port using firewall rules           |
| Lab 8  | Configure a DNS resolution problem               |
| Lab 9  | Create and troubleshoot a failed systemd service |
| Lab 10 | Configure LVM and extend a logical volume        |

**Important:** Perform potentially disruptive exercises only inside your VirtualBox lab, not on your production machine.

# **Your 7-day Linux troubleshooting preparation plan**

**Your preparation tracker**

0/7 completed

**Day 1: CPU and memory troubleshooting**

• top and htop

• free and vmstat

• OOM Killer and memory leaks

**Day 2: Disk and storage troubleshooting**

• df and du

• Inodes and deleted files

• LVM and filesystem expansion

**Day 3: Networking troubleshooting**

• ip, ss and ping

• DNS and routing

• Ports, firewall and connectivity

**Day 4: Process and service troubleshooting**

• ps and kill

• systemctl and journalctl

• Zombie and D-state processes

**Day 5: Linux security and permissions**

• chmod and chown

• ACL and SELinux

• SSH troubleshooting

**Day 6: Boot and log troubleshooting**

• GRUB and systemd

• Kernel logs and dmesg

• Emergency and rescue mode

**Day 7: Senior-level mock interview**

• 20 scenario-based questions

• Hands-on troubleshooting

• Explain root cause and preventive actions

# **Recommended YouTube learning resources**

These are useful for hands-on Linux and RHEL/CentOS learning:

1. [Linux troubleshooting for DevOps engineers](https://www.youtube.com/results?search_query=Linux+troubleshooting+for+DevOps+engineers\&utm_source=chatgpt.com)
2. [Linux performance troubleshooting](https://www.youtube.com/results?search_query=Linux+performance+troubleshooting+CPU+memory+disk+I%2FO\&utm_source=chatgpt.com)
3. [Linux networking troubleshooting](https://www.youtube.com/results?search_query=Linux+networking+troubleshooting+for+DevOps\&utm_source=chatgpt.com)
4. [RHEL systemd troubleshooting](https://www.youtube.com/results?search_query=Red+Hat+Linux+systemd+troubleshooting\&utm_source=chatgpt.com)
5. [Linux production troubleshooting interview questions](https://www.youtube.com/results?search_query=Linux+production+troubleshooting+interview+questions\&utm_source=chatgpt.com)

## **My recommendation**

For your 5-year DevOps experience, don't spend all your preparation time memorizing basic Linux commands.

Focus especially on these five areas:

1. **CPU, memory and disk performance troubleshooting.**
2. **Networking, DNS, ports and connectivity.**
3. **Systemd, processes and service failures.**
4. **Linux storage, LVM and filesystem troubleshooting.**
5. **Production incident investigation and root-cause analysis.**

These are the areas where you should be able to explain not only *what command you use*, but also *why you use it, what output you expect, and what action you take next*.

# **Senior DevOps Engineer – Linux Troubleshooting Mock Interview**



5 Years Experience

30 Scenario-Based Questions



These questions are designed for **Senior DevOps Engineer / DevOps Engineer / SRE / Platform Engineer** interviews.

The interviewer expects you to demonstrate:

- Production troubleshooting experience.
- Linux commands and their practical usage.
- Root Cause Analysis (RCA).
- Incident resolution.
- Preventive measures and automation.

## **Round 1: CPU and Memory Troubleshooting**

High priority

**Q1. High CPU utilization**

Your production Linux server CPU utilization suddenly reaches 100%. Application response time increases. How will you troubleshoot this issue step by step?

**Q2. High memory utilization**

Your Linux server shows 95% memory utilization. How will you identify which process is consuming memory and troubleshoot the issue?

**Q3. OOM Killer**

Your Java application suddenly gets killed, and you find an Out of Memory (OOM) message in system logs. How will you investigate the root cause?

**Q4. High load average**

Your server shows the following output:

```bash
uptime

load average: 15.50, 12.40, 10.20
```

CPU utilization is only 20%. What could be the reason? How will you troubleshoot?

**Q5. Process consuming high CPU**

One Java process is consuming 100% CPU. How will you identify the exact thread causing the high CPU utilization?

## **Round 2: Disk and Storage Troubleshooting**

High priority

**Q6. Disk utilization reaches 100%**

Your production server `/var` partition reaches 100%. Application services start failing. How will you troubleshoot and resolve this?

**Q7. Difference between df and du**

`df -h` shows that the filesystem is 100% full, but `du -sh /var` shows only 60% usage. Why does this happen? How will you troubleshoot?

**Q8. Inode utilization**

Your Linux server has 50% disk space available, but you cannot create new files. What could be the issue?

**Q9. Deleted file still consuming disk space**

You deleted a 10 GB application log file, but disk utilization has not decreased. Why? How will you fix it?

**Q10. LVM expansion**

Your production server has an LVM logical volume that is running out of space. How will you extend the logical volume and filesystem without losing data?

## **Round 3: Networking Troubleshooting**

High priority

**Q11. Server is not reachable**

Your AWS EC2 Linux instance is running, but you cannot connect through SSH. How will you troubleshoot?

**Q12. Application port is not accessible**

Your application is running on port 8080, but users cannot access it through a browser. How will you investigate?

**Q13. DNS resolution failure**

You can ping Google's IP address, but you cannot access `google.com`. What could be the issue? How will you troubleshoot?

**Q14. Connection refused vs connection timeout**

What is the difference between connection refused and connection timeout? How would you troubleshoot both scenarios?

**Q15. High network latency**

Your application server is experiencing high network latency while communicating with the database server. How will you identify the issue?

## **Round 4: Process and Service Troubleshooting**

**Q16. Application service continuously restarting**

Your Nginx service keeps restarting every few seconds. How will you identify the root cause?

**Q17. Process in D state**

You execute `top` and observe that a process is stuck in D state. What does D state mean? How will you troubleshoot it?

**Q18. Zombie processes**

Your production server has thousands of zombie processes. What are zombie processes? How will you identify the parent process and resolve the issue?

**Q19. Service is running but application is unavailable**

`systemctl status nginx` shows that Nginx is active, but the application is not accessible. What will you check?

**Q20. Port already in use**

You are deploying a new application on port 8080, but the application fails to start because the port is already in use. How will you troubleshoot?

## **Round 5: Linux Security, Logs and Boot Troubleshooting**

**Q21. Permission denied**

Your application cannot read a configuration file even though the file exists. How will you troubleshoot Linux permissions and SELinux?

**Q22. SSH Permission denied**

You are unable to SSH into a Linux server. It returns:

```plaintext
Permission denied (publickey).
```

How will you troubleshoot this issue?

**Q23. Server not booting**

After a configuration change, your Linux server is not booting properly. How will you troubleshoot using GRUB, systemd and rescue mode?

**Q24. Filesystem mount failure**

Your server enters emergency mode after reboot because of an incorrect `/etc/fstab` entry. How will you recover the server?

**Q25. Application logs show errors**

Your production application is failing intermittently. How will you analyze Linux system logs and application logs to identify the root cause?

## **Round 6: Senior-Level Real-World Production Scenarios**

Most important for senior interviews

**Q26. Server suddenly becomes slow**

A production Linux server was working normally yesterday. Today, users report that the application is very slow. CPU, memory and disk utilization look normal. How will you investigate?

**Q27. Multiple services are failing**

Suddenly, multiple applications running on the same Linux server become unavailable. How will you identify whether the issue is OS-level, network-level or application-level?

**Q28. After deployment, application is not working**

Your Jenkins pipeline successfully deployed a new application version to a Linux server. However, the application is not starting. How will you troubleshoot this from the Linux side?

**Q29. Production server disk fills repeatedly**

Your production server disk reaches 100% every two days, even after cleanup. How will you identify the recurring issue and implement a permanent solution?

**Q30. Complete production incident**

You receive a critical production alert at midnight:

- CPU utilization: 95%.
- Memory utilization: 90%.
- Disk utilization: 98%.
- Application response time: 30 seconds.
- Some users are getting 502 Bad Gateway.

As a Senior DevOps Engineer, how will you handle this incident from initial investigation to RCA and preventive actions?



For every question, structure your interview answer in this order:

1. **Understand:** What exactly is the issue?
2. **Investigate:** Which Linux commands will you execute?
3. **Analyze:** What output are you expecting?
4. **Root cause:** What could be causing the issue?
5. **Resolution:** How will you fix it?
6. **Prevention:** How will you prevent recurrence?
