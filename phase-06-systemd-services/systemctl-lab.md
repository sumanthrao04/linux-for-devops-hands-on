# **Systemd & Services in Linux – Senior DevOps Interview Preparation**

For a **Senior DevOps Engineer interview**, you should understand systemd beyond basic Linux commands. Interviewers expect you to know how Linux services work, how to manage them, troubleshoot failures, analyze logs, configure automatic restarts, and recover services in production environments.

Let's prepare this topic from **basic concepts to real-time production scenarios and interview questions**.

## **Learning roadmap**

1. **Linux services fundamentals**

   What is a process, daemon, service, and systemd?
2. **Systemd architecture**

   systemd, PID 1, systemctl, systemd units.
3. **Service management**

   start, stop, restart, enable, disable, reload.
4. **Systemd unit files**

   Understand and create custom services.
5. **Logs and troubleshooting**

   journalctl, service failures, exit codes.
6. **Advanced systemd**

   Dependencies, targets, restart policies, timers.
7. **Production scenarios**

   Troubleshooting failed services in real environments.
8. **Senior DevOps interview questions**

   Practical questions with answers.

## **1. What is a Linux service?**

A Linux service is a background program that runs without requiring direct user interaction.

Services typically provide functionality to other applications or users.

**Examples:**

| Service    | Purpose                    |
| ---------- | -------------------------- |
| SSH (sshd) | Remote server access       |
| Nginx      | Web server                 |
| Docker     | Container management       |
| Cron       | Scheduled jobs             |
| Jenkins    | CI/CD automation           |
| kubelet    | Kubernetes node management |
| PostgreSQL | Database service           |

### **What is a daemon?**

A daemon is a background process that runs continuously or waits for requests.

For example:

- `sshd` – SSH daemon.
- `nginx` – Web server process.
- `dockerd` – Docker daemon.

**Interview question: What is the difference between a process, daemon, and service?**

- Process: A running instance of a program.
- Daemon: A background process that provides a service.
- Service: A managed unit of functionality, commonly controlled by systemd.

## **2. What is systemd?**

[systemd Boot Process · Better Tomorrow with Computer Science](https://images.openai.com/static-rsc-4/7OBr-L_CH1uFB7pwaKVmj2uMZ4sC9Ae0PYknKidwuqj7Wz_AotrWqMGGQLZpHwdE3_SW1gJAGhZnikJmwAyuLwiMpCuTDedZSLmD364WcqY3Gw1xF1mwb89ujVO59dPdMi1bMbW9ROeD9cxEC46UWHKy3PKHMAXu8mkJnNCDiM8?purpose=inline)

**systemd** is the system and service manager used by most modern Linux distributions, including Ubuntu, RHEL, CentOS, and Debian.

It manages system startup, services, background processes, dependencies, and system states.

When a Linux machine boots:

1. The BIOS/UEFI initializes the hardware.
2. The bootloader loads the Linux kernel.
3. The kernel initializes the system.
4. The kernel starts systemd as PID 1 (on systems using systemd).
5. systemd starts the required services and reaches the configured target.

### **Important concept: PID 1**

PID 1 is the first userspace process started by the Linux kernel.

Check it:

```
ps -p 1 -o pid,comm,args
```

Expected output:

```
PID  COMMAND  COMMAND
1    systemd  /sbin/init
```

**Interview question: Why is systemd important in Linux?**

Answer:

Systemd is responsible for managing system initialization and services. It supports parallel service startup, dependency management, automatic service recovery, logging integration, and system state management.

## **3. Important systemctl commands**

`systemctl` is the command-line utility used to interact with systemd.

These commands are very important for interviews and daily DevOps operations.

| Command                                    | Purpose                           |
| ------------------------------------------ | --------------------------------- |
| `systemctl start nginx`                    | Start service                     |
| `systemctl stop nginx`                     | Stop service                      |
| `systemctl restart nginx`                  | Restart service                   |
| `systemctl reload nginx`                   | Reload configuration              |
| `systemctl status nginx`                   | Check service status              |
| `systemctl enable nginx`                   | Enable at boot                    |
| `systemctl disable nginx`                  | Disable at boot                   |
| `systemctl is-active nginx`                | Check whether active              |
| `systemctl is-enabled nginx`               | Check boot enablement             |
| `systemctl daemon-reload`                  | Reload systemd unit definitions   |
| `systemctl list-units --type=service`      | List loaded services              |
| `systemctl list-unit-files --type=service` | List installed service unit files |

### **Important interview difference**

**start vs enable**

- `start`: Starts the service immediately.
- `enable`: Configures the service to start automatically during boot.

For example:

```
sudo systemctl start nginx
sudo systemctl enable nginx
```

You can also do both:

```
sudo systemctl enable --now nginx
```

**restart vs reload**

- `restart`: Stops and starts the service again.
- `reload`: Asks the running service to reload its configuration without a full restart, if supported.

Example:

```
sudo systemctl reload nginx
```

Not every service supports reload.

## **4. Understanding systemd unit files**

Very important for Senior DevOps interviews

A systemd unit file defines how systemd should manage a service.

Unit files are generally stored in these locations:

| Location                   | Purpose                                                     |
| -------------------------- | ----------------------------------------------------------- |
| `/etc/systemd/system/`     | Custom administrator-created services and overrides         |
| `/usr/lib/systemd/system/` | System-installed unit files (common on RHEL)                |
| `/lib/systemd/system/`     | Distribution-installed unit files (common on Debian/Ubuntu) |

Let's create a custom service.

### **Practical example: Create a custom Python application service**

Suppose you have a Python application:

```
/opt/myapp/app.py
```

You want this application to run as a Linux service.

**Step 1: Create a systemd service file**

```
sudo vi /etc/systemd/system/myapp.service
```

**Step 2: Add the following configuration**

```
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Let's understand every section.

### **Section 1: [Unit]**

```
[Unit]
Description=My Python Application
After=network.target
```

- `Description`: Provides information about the service.
- `After`: Defines startup ordering. This service starts after the network target has been reached.

Important: `After=` controls ordering, not dependency by itself.

### **Section 2: [Service]**

```
[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always
RestartSec=5
```

| Parameter          | Explanation                                   |
| ------------------ | --------------------------------------------- |
| `Type=simple`      | Main process runs directly                    |
| `User=ubuntu`      | Runs the application as ubuntu                |
| `WorkingDirectory` | Application working directory                 |
| `ExecStart`        | Command used to start the application         |
| `Restart=always`   | Automatically restarts the service after exit |
| `RestartSec=5`     | Waits 5 seconds before restarting             |

### **Section 3: [Install]**

```
[Install]
WantedBy=multi-user.target
```

This configures the service to be started when the system reaches `multi-user.target`, typically the normal multi-user server operating state.

### **Step 3: Reload systemd**

Whenever you create or modify a unit file:

```
sudo systemctl daemon-reload
```

This makes systemd read the updated unit definitions.

### **Step 4: Start the service**

```
sudo systemctl start myapp
```

### **Step 5: Enable automatic startup**

```
sudo systemctl enable myapp
```

### **Step 6: Check the service**

```
sudo systemctl status myapp
```

**Expected service status**

**Active: active (running)**

Illustrative output, not a live service check.

```
● myapp.service - My Python Application
     Loaded: loaded
     Active: active (running)
     Main PID: 1234 (python3)
```

## **5. Different types of systemd services**

You should understand the different `Type` options.

| Type      | Explanation                                                   |
| --------- | ------------------------------------------------------------- |
| `simple`  | Main process starts directly                                  |
| `exec`    | Main process is considered started after successful execution |
| `forking` | Parent process forks and exits; daemon runs separately        |
| `oneshot` | Runs a short task and exits                                   |
| `notify`  | Application notifies systemd when startup is complete         |
| `idle`    | Delays execution until other jobs are dispatched              |

**Interview question: What is the difference between simple and forking?**

Answer:

With `simple`, systemd considers the service started when the main process is launched. With `forking`, the original process forks into a background process and exits; systemd tracks the daemon process, usually using a PID file or process tracking.

**Interview question: When would you use oneshot?**

For scripts that execute a task and exit, such as:

- Mounting a filesystem.
- Running initialization scripts.
- Performing a one-time configuration task.

Example:

```
[Unit]
Description=Application Initialization

[Service]
Type=oneshot
ExecStart=/opt/scripts/init.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

## **6. Troubleshooting services using journalctl**

Frequently asked in production interviews

`journalctl` is used to view logs collected by systemd's journal.

Important commands:

**1. View all system logs**

```
sudo journalctl
```

**2. View logs for a specific service**

```
sudo journalctl -u nginx
```

**3. View recent logs**

```
sudo journalctl -u nginx -n 50
```

**4. Follow logs in real time**

```
sudo journalctl -u nginx -f
```

**5. View logs since the last boot**

```
sudo journalctl -b
```

**6. View logs from the previous boot**

```
sudo journalctl -b -1
```

**7. View logs within a specific time range**

```
sudo journalctl -u nginx --since "1 hour ago"
```

**8. View only error priority logs**

```
sudo journalctl -p err
```

### **Practical production scenario**

**Question: Your Nginx service is failing. How will you troubleshoot it?**

I would follow this sequence:

```
# 1. Check service status
sudo systemctl status nginx

# 2. Check recent service logs
sudo journalctl -u nginx -n 100

# 3. Validate Nginx configuration
sudo nginx -t

# 4. Check whether port 80 is occupied
sudo ss -lntp | grep ':80'

# 5. Check disk space
df -h

# 6. Restart the service after fixing the issue
sudo systemctl restart nginx

# 7. Verify service status
sudo systemctl status nginx
```

**What problems might you identify?**

- Incorrect Nginx configuration.
- Port already in use.
- Permission issues.
- Missing configuration files.
- Disk space exhaustion.
- Application dependency failures.

A senior engineer should identify the root cause rather than simply restarting the service.

## **7. Systemd service dependencies**

This is another important senior-level topic.

Systemd supports dependencies between services.

Consider:

- Your application depends on PostgreSQL.
- PostgreSQL must be available before your application starts.

Example:

```
[Unit]
Description=My Application
Requires=postgresql.service
After=postgresql.service

[Service]
Type=simple
ExecStart=/opt/myapp/start.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Understand these keywords:

| Directive   | Meaning                                                 |
| ----------- | ------------------------------------------------------- |
| `After=`    | Controls startup ordering                               |
| `Before=`   | Starts this unit before another                         |
| `Requires=` | Adds a required dependency                              |
| `Wants=`    | Adds a weaker dependency                                |
| `BindsTo=`  | Ties the lifecycle of one unit to another more strongly |

**Important interview question: Difference between Requires and Wants?**

- `Requires`: A stronger dependency. If the required unit cannot be activated, activation of the dependent unit fails.
- `Wants`: A weaker dependency. Systemd attempts to start the wanted unit, but its failure generally doesn't prevent the dependent unit from starting.

Remember: `Requires=` alone does not guarantee startup order. Combine it with `After=` when ordering matters.

## **8. Restart policies in systemd**

Suppose your application crashes unexpectedly in production.

You want systemd to restart it automatically.

You can configure:

```
[Service]
Restart=always
RestartSec=10
```

Common restart policies:

| Policy        | Behavior                           |
| ------------- | ---------------------------------- |
| `no`          | Never automatically restart        |
| `always`      | Restart after the process exits    |
| `on-success`  | Restart after successful exit      |
| `on-failure`  | Restart after unsuccessful exit    |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort`    | Restart after an uncaught signal   |
| `on-watchdog` | Restart after a watchdog timeout   |

**Interview question: Difference between always and on-failure?**

- `always`: Restarts even if the process exits successfully.
- `on-failure`: Restarts only when the process fails, such as a non-zero exit code or abnormal termination.

For a typical long-running production application, `on-failure` is often a sensible starting point.

You can also configure:

```
StartLimitIntervalSec=60
StartLimitBurst=5
```

These settings limit repeated service start attempts within a time window. They help prevent a service from entering an endless rapid restart loop.

## **9. Understanding systemd targets**

A target is a systemd unit used to group units and represent a particular system state.

Common targets:

| Target                  | Purpose                          |
| ----------------------- | -------------------------------- |
| `poweroff.target`       | Shut down system                 |
| `rescue.target`         | Rescue mode                      |
| `multi-user.target`     | Multi-user, non-graphical system |
| `graphical.target`      | Graphical user environment       |
| `reboot.target`         | Reboot system                    |
| `network-online.target` | Network is considered online     |

Check the default target:

```
systemctl get-default
```

Change the default target:

```
sudo systemctl set-default multi-user.target
```

Check the current system state:

```
systemctl list-units --type=target
```

**Interview question: What is the difference between a target and a service?**

A service unit manages a process or service, whereas a target groups units together and represents a system state or synchronization point.

## **10. Systemd timers**

Systemd timers provide scheduled execution, similar to cron jobs.

For example, suppose you want to execute a backup script every day.

Create a service:

`/etc/systemd/system/backup.service`

```
[Unit]
Description=Daily Backup

[Service]
Type=oneshot
ExecStart=/opt/scripts/backup.sh
```

Create a timer:

`/etc/systemd/system/backup.timer`

```
[Unit]
Description=Daily Backup Timer

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

Enable the timer:

```
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
```

Check scheduled timers:

```
systemctl list-timers
```

**Interview question: Difference between cron and systemd timers?**

Both schedule jobs. Systemd timers integrate with systemd services, provide journal logging, support dependencies, and can catch up missed calendar events with `Persistent=true` when the system comes back online.

## **11. Advanced systemd commands for Senior DevOps**

These commands are useful when troubleshooting production servers.

| Command                             | Purpose                               |
| ----------------------------------- | ------------------------------------- |
| `systemctl cat nginx`               | Display service unit configuration    |
| `systemctl show nginx`              | Display service properties            |
| `systemctl list-dependencies nginx` | Display service dependencies          |
| `systemctl reset-failed nginx`      | Clear failed state                    |
| `systemctl mask nginx`              | Completely prevent service activation |
| `systemctl unmask nginx`            | Remove service mask                   |
| `systemctl edit nginx`              | Create a service override             |
| `systemd-analyze blame`             | Identify slow boot services           |
| `systemd-analyze critical-chain`    | Analyze critical boot dependencies    |
| `systemctl kill nginx`              | Send a signal to service processes    |

### **Important: disable vs mask**

- `disable`: Prevents automatic startup at boot, but the service can still be started manually.
- `mask`: Prevents the service from being started, including manually, until it is unmasked.

Example:

```
sudo systemctl disable nginx
sudo systemctl mask nginx
sudo systemctl unmask nginx
```

### **Understanding service overrides**

In production, avoid directly modifying vendor-provided unit files.

Instead:

```
sudo systemctl edit nginx
```

Example override:

```
[Service]
Restart=on-failure
RestartSec=5
```

After modifying:

```
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

This is a cleaner approach because the override is maintained separately from the original unit file.

# **12. Real-time production scenarios**

These are the kinds of questions I would expect in a Senior DevOps interview.

### **Scenario 1: Service is failing continuously**

**Interviewer:** Your application service is continuously restarting in production. How will you troubleshoot it?

**Answer:**

I will first check the service status and identify its exit code.

```
systemctl status myapp
journalctl -u myapp -n 100
```

Then I will investigate:

1. Application exceptions.
2. Incorrect environment variables.
3. Missing configuration files.
4. File permission issues.
5. Port conflicts.
6. Memory or resource exhaustion.
7. Incorrect service configuration.

I will identify the root cause, fix it, and verify that the service remains stable.

### **Scenario 2: Service is running but application is inaccessible**

**Interviewer:** Nginx shows active (running), but the application is not accessible. What will you check?

**Answer:**

I will not assume that an active service means the application is healthy.

```
systemctl status nginx

ss -lntp

curl -v http://localhost

nginx -t

journalctl -u nginx -n 100
```

I will check:

- Whether Nginx is listening on the expected port.
- Whether the backend application is running.
- Whether the reverse proxy configuration is correct.
- Whether firewall rules are blocking traffic.
- Whether the application is returning HTTP errors.

### **Scenario 3: Service is not starting automatically after reboot**

**Interviewer:** Your application works when started manually but does not start after reboot. How will you troubleshoot?

```
systemctl is-enabled myapp

systemctl status myapp

systemctl get-default

systemctl list-dependencies multi-user.target
```

I will verify:

- Whether the service is enabled.
- Whether the service is attached to the correct target.
- Whether its dependencies are available.
- Whether it depends on network availability.
- Whether the service user has the necessary permissions.

### **Scenario 4: Port 8080 is already occupied**

**Interviewer:** Your Java application is failing because port 8080 is already in use. How will you identify the process?

```
sudo ss -lntp | grep ':8080'
```

Alternative:

```
sudo lsof -i :8080
```

Then:

```
ps -fp <PID>
```

I will identify the application holding the port before deciding whether to stop it or change the application configuration.

### **Scenario 5: Service fails because of insufficient memory**

**Interviewer:** Your service keeps crashing because of memory pressure. What will you investigate?

```
free -h

top

ps aux --sort=-%mem | head

journalctl -k -g 'oom'

systemctl status myapp
```

I will investigate memory usage, OOM killer events, application memory leaks, and resource limits.

# **13. Top 20 systemd interview questions**

Use these to test your understanding.

**Interview flashcards**

5/20 reviewed

QUESTION 1What is systemd?

Systemd is the system and service manager responsible for initializing Linux userspace and managing services, units, dependencies and system states.

QUESTION 2What is PID 1?

PID 1 is the first userspace process started by the Linux kernel. On systemd-based systems, it is systemd.

QUESTION 3What is systemctl?

It is the command-line utility used to manage systemd units.

QUESTION 4Difference between start and enable?

Start runs a service immediately. Enable configures it to start automatically during boot.

QUESTION 5Difference between restart and reload?

Restart stops and starts the service. Reload asks a supported service to reload its configuration.

QUESTION 6What is daemon-reload?

QUESTION 7What is a unit file?

QUESTION 8What is Type=simple?

QUESTION 9What is Type=forking?

QUESTION 10What is Type=oneshot?

QUESTION 11What is journalctl?

QUESTION 12How do you check failed services?

QUESTION 13How do you view live service logs?

QUESTION 14Difference between Requires and Wants?

QUESTION 15What is After?

QUESTION 16What is Restart=on-failure?

QUESTION 17What is a systemd target?

QUESTION 18What is systemd timer?

QUESTION 19Difference between disable and mask?

QUESTION 20How do you troubleshoot a failed service?

Reveal all answersReset

# **14. Hands-on Linux practice**

Theory alone is not sufficient for a Senior DevOps interview. Practice these commands on an Ubuntu or RHEL virtual machine.

## **Your practical lab checklist**

0 of 12 completed

0%

Check PID 1 and identify systemd

Check the status of SSH service

Start, stop and restart Nginx

Enable Nginx at system boot

Find all failed services

View the last 50 Nginx log entries

Follow Nginx logs in real time

Create a custom systemd service

Configure Restart=on-failure

Configure a service dependency

Create a systemd timer

Troubleshoot an intentionally broken service

## **15. What you should know at Senior DevOps level**

For your interview, prioritize these areas:

| Topic               | Expected knowledge                      |
| ------------------- | --------------------------------------- |
| systemctl           | Advanced service management             |
| Unit files          | Create and troubleshoot custom services |
| journalctl          | Production log investigation            |
| Dependencies        | Requires, Wants, After                  |
| Restart policies    | Automatic recovery                      |
| Targets             | Boot process and system states          |
| Timers              | Scheduled jobs                          |
| Troubleshooting     | Root-cause analysis                     |
| Resource management | CPU, memory and service limits          |
| Overrides           | Safely customize vendor unit files      |

Also learn these advanced service properties:

```
[Service]
MemoryMax=1G
CPUQuota=80%
LimitNOFILE=65535
TimeoutStartSec=60
TimeoutStopSec=30
```

These help manage resource consumption and process limits. Understand how they affect applications before applying them in production.

## **My recommendation: Prepare in this order**

1. Day 1 – Linux services, daemon, systemd architecture and PID 1.
2. Day 2 – systemctl commands and service unit files.
3. Day 3 – journalctl and production troubleshooting.
4. Day 4 – dependencies, targets, timers and restart policies.
5. Day 5 – Practical scenarios and mock interview.

**One important interview tip:** Don't just say that you will restart a failed service. Explain how you will investigate logs, identify the root cause, fix the issue, verify recovery and prevent recurrence. That's the difference between a basic Linux administrator answer and a senior DevOps engineer answer.
