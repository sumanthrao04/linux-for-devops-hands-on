# **Linux Package Management – 35 Interview Questions with Answers**

Below are answers to all 35 questions from the previous list, written for a **5-year experienced DevOps Engineer preparing for Senior DevOps / SRE interviews**.

I'll include:

- Interview-ready answers.
- Practical Linux commands.
- Real-world production examples.
- Important differences interviewers expect you to know.

# **1. Basic Linux Package Management Questions**

### **1. What is Linux Package Management?**

**Answer:**

Linux package management is the process of installing, upgrading, configuring, verifying and removing software packages in a Linux operating system.

A package manager handles software dependencies, downloads packages from repositories and maintains package information.

For example, in CentOS, we use DNF or YUM to install packages.

```bash
sudo yum install nginx -y
sudo yum update -y
sudo yum remove nginx -y
```

### **2. What is RPM?**

**Answer:**

RPM stands for Red Hat Package Manager. It is a package format and a low-level package management tool used in Red Hat-based Linux distributions.

It is used to install, upgrade, remove, query and verify RPM packages.

Examples:

```bash
rpm -ivh nginx.rpm
rpm -qa
rpm -qi nginx
rpm -e nginx
```

One important point: RPM does not automatically resolve dependencies from repositories.

### **3. What is YUM?**

**Answer:**

YUM stands for Yellowdog Updater, Modified.

It is a high-level package management tool used in older CentOS and RHEL distributions.

It automatically resolves package dependencies and downloads software from configured repositories.

Examples:

```bash
yum install nginx -y
yum update -y
yum remove nginx -y
yum repolist
```

### **4. What is DNF?**

**Answer:**

DNF stands for Dandified YUM. It is the modern replacement for YUM in newer Fedora and RHEL-based distributions.

It provides dependency resolution, repository management, package installation and updates.

```bash
dnf install nginx -y
dnf update -y
dnf info nginx
dnf history
```

### **5. What is the difference between RPM and DNF?**

**Answer:**

RPM is a low-level package management utility, whereas DNF is a high-level package manager.

| RPM                                                 | DNF                                               |
| --------------------------------------------------- | ------------------------------------------------- |
| Low-level tool                                      | High-level tool                                   |
| Works with RPM files and installed package database | Works with repositories and RPM packages          |
| Does not automatically resolve dependencies         | Automatically resolves dependencies               |
| Installs local RPM packages                         | Installs from repositories or local package files |
| Used for querying and verification                  | Used for complete package lifecycle management    |

**Interview tip:** In production, I generally prefer DNF/YUM for normal package installation because dependency resolution is handled automatically.

### **6. What is a repository?**

**Answer:**

A repository is a central location where Linux software packages and metadata are stored.

When we install software using YUM or DNF, the package manager downloads the package from a configured repository.

Repository configuration files are generally stored here:

```bash
/etc/yum.repos.d/
```

Check repositories:

```bash
yum repolist
```

### **7. What is a package dependency?**

**Answer:**

A package dependency is another package or library required for software to work correctly.

For example, Nginx may depend on OpenSSL libraries and other supporting packages.

When we install Nginx using DNF, it identifies and installs the required dependencies automatically.

```bash
dnf repoquery --requires nginx
```

### **8. What is GPG verification?**

**Answer:**

GPG stands for GNU Privacy Guard.

It is used to verify the authenticity and integrity of software packages using digital signatures.

When GPG checking is enabled, the package manager verifies the package signature against a trusted public key before installation.

```bash
grep -i gpgcheck /etc/yum.repos.d/*.repo
```

Usually, we configure:

```ini
gpgcheck=1
```

This helps prevent installation of packages from untrusted sources.

### **9. What is an RPM file?**

**Answer:**

An RPM file is a software package file used in Red Hat-based Linux distributions.

It contains application files, metadata, version information and dependency information.

Example:

```bash
nginx-1.24.0-1.el9.x86_64.rpm
```

It includes the package name, version, release, distribution compatibility and architecture.

### **10. What is the difference between install and upgrade?**

**Answer:**

Installation means adding a new software package to the system.

Upgrade means updating an already installed package to a newer version.

Example:

```bash
yum install nginx
yum update nginx
```

An upgrade may also update dependencies if required.

# **2. Intermediate Linux Package Management Questions**

### **11. How do you check installed packages?**

**Answer:**

I use RPM or YUM/DNF commands to identify installed packages.

```bash
rpm -qa
yum list installed
```

To search for a specific package:

```bash
rpm -qa | grep nginx
```

### **12. How do you find which package provides a command?**

**Answer:**

I use the `which` command to locate the executable and `rpm -qf` to identify its owning package.

```bash
which curl
rpm -qf $(which curl)
```

Alternatively:

```bash
yum provides /usr/bin/curl
```

The `provides` command can search repositories for the package providing a file or capability.

### **13. How do you find package dependencies?**

**Answer:**

I use the RPM query or DNF repository query commands.

```bash
rpm -qR nginx
dnf repoquery --requires nginx
```

To identify packages that depend on a particular package:

```bash
dnf repoquery --whatrequires openssl
```

### **14. How do you configure a custom repository?**

**Answer:**

I create a `.repo` configuration file under `/etc/yum.repos.d/`.

Example:

```ini
[customrepo]
name=Custom Repository
baseurl=https://repo.example.com/packages/
enabled=1
gpgcheck=1
gpgkey=https://repo.example.com/RPM-GPG-KEY
```

Then refresh repository metadata:

```bash
yum clean all
yum makecache
yum repolist
```

Before using it in production, I verify repository connectivity and GPG key trust.

### **15. How do you disable a repository temporarily?**

**Answer:**

We can disable a repository for a single transaction using:

```bash
yum --disablerepo=epel install nginx
```

To disable it permanently, edit the repository file and set:

```ini
enabled=0
```

With DNF:

```bash
dnf config-manager --set-disabled epel
```

The exact plugin availability depends on the distribution.

### **16. How do you install a local RPM file?**

**Answer:**

Using RPM:

```bash
rpm -ivh nginx.rpm
```

However, RPM does not automatically resolve dependencies.

I prefer:

```bash
yum localinstall nginx.rpm
```

Or:

```bash
dnf install ./nginx.rpm
```

These can resolve dependencies using configured repositories.

### **17. How do you upgrade only one package?**

**Answer:**

We can specify the package name instead of updating the entire operating system.

```bash
yum update nginx -y
```

With DNF:

```bash
dnf upgrade nginx -y
```

Before upgrading, I check the current version, available version and application compatibility.

### **18. How do you downgrade a package?**

**Answer:**

If an application update introduces an issue, we may need to downgrade to a previously working version.

```bash
yum downgrade nginx
```

With DNF:

```bash
dnf downgrade nginx
```

First, I check the available versions:

```bash
dnf list --showduplicates nginx
```

For production, I also verify compatibility and dependencies before downgrading.

### **19. How do you clean the YUM/DNF cache?**

**Answer:**

Package managers maintain metadata and downloaded package caches.

We can clean them using:

```bash
yum clean all
```

Or:

```bash
dnf clean all
```

To regenerate repository metadata:

```bash
dnf makecache
```

This is useful when troubleshooting stale metadata or repository-related installation failures.

### **20. How do you check package installation history?**

**Answer:**

I use the package manager's transaction history.

```bash
yum history
```

To get transaction details:

```bash
yum history info 10
```

With DNF:

```bash
dnf history
dnf history info 10
```

This helps identify which packages were installed, upgraded or removed.

### **21. What happens if a dependency is missing?**

**Answer:**

If a required dependency is missing, package installation may fail.

For example, an RPM package might report that a required library is unavailable.

I investigate the missing dependency:

```bash
dnf provides '*/libexample.so'
dnf repoquery --requires nginx
```

Then I check repository availability, package compatibility and dependency versions.

I avoid using `--nodeps` in production because it can leave the software in a broken state.

### **22. What is the difference between DNF update and upgrade?**

**Answer:**

Both commands update installed packages to newer available versions.

On modern DNF, `upgrade` is essentially an alias for `update` and can remove obsolete packages as needed.

```bash
dnf update
dnf upgrade
```

The precise behavior should be checked against the installed package manager version.

### **23. How do you verify installed package files?**

**Answer:**

I use the RPM verification command.

```bash
rpm -V nginx
```

It compares installed files against metadata stored in the RPM database.

If the command produces no output, no differences were detected in the checked attributes.

If differences are found, it displays indicators showing which file attributes changed.

### **24. How do you find packages that require a particular package?**

**Answer:**

I use:

```bash
dnf repoquery --whatrequires openssl
```

For installed packages, I can also use:

```bash
rpm -q --whatrequires openssl
```

This helps understand the impact before removing or changing a dependency.

### **25. What is the difference between enabled and disabled repositories?**

**Answer:**

An enabled repository is available to the package manager during package searches and installation.

A disabled repository is not normally used.

Check:

```bash
yum repolist
yum repolist all
```

Enable or disable a repository using configuration or repository management commands.

# **3. Advanced Linux Package Management – Senior DevOps Questions**

These questions are particularly important for your 5-year experience level.

### **26. How do you manage packages across 100 Linux servers?**

**Answer:**

I use Ansible for centralized package management instead of manually installing packages on individual servers.

My approach would be:

1. Maintain server inventory.
2. Define required packages and versions.
3. Execute Ansible playbooks.
4. Deploy changes to development and staging first.
5. Roll out to production in batches.
6. Verify package versions and application health.

Example:

```yaml
---
- name: Install packages across servers
  hosts: linux_servers
  become: yes

  tasks:
    - name: Install required packages
      ansible.builtin.yum:
        name:
          - nginx
          - curl
          - wget
        state: present
```

For CentOS 7, the `yum` Ansible module is appropriate.

### **27. How do you ensure consistent package versions across environments?**

**Answer:**

I maintain package versions in configuration management or automation variables.

For example, development, staging and production should use the same tested application dependencies.

Using Ansible:

```yaml
packages:
  - name: nginx
    version: "1.20.1"
```

Then:

```yaml
- name: Install specific package version
  ansible.builtin.yum:
    name: "nginx-{{ item.version }}"
    state: present
  loop: "{{ packages }}"
```

I also use controlled repositories and test package changes before production deployment.

### **28. How do you troubleshoot a failed package installation in production?**

**Answer:**

First, I identify the exact error instead of immediately retrying the installation.

My troubleshooting approach:

**Step 1: Check repository configuration**

```bash
yum repolist
```

**Step 2: Check network connectivity**

```bash
ping -c 4 google.com
curl -I https://repo.example.com
```

**Step 3: Clean package manager cache**

```bash
yum clean all
yum makecache
```

**Step 4: Check dependencies**

```bash
yum deplist nginx
```

**Step 5: Check package manager logs**

```bash
tail -100 /var/log/yum.log
```

**Step 6: Retry installation after fixing the root cause.**

In production, I also check whether the failed transaction changed any existing packages or services.

### **29. How do you prevent unauthorized package installation?**

**Answer:**

I use multiple security controls:

- Restrict root access.
- Use sudo permissions.
- Apply role-based access control.
- Configure trusted repositories.
- Enable GPG signature verification.
- Monitor package installation activities.
- Audit privileged commands.

For example:

```bash
sudo visudo
```

We can grant package management permissions only to approved administrator groups.

I would also integrate Linux audit logging to monitor privileged operations.

### **30. How do you maintain an internal RPM repository?**

**Answer:**

An internal RPM repository is used to distribute approved software packages across enterprise Linux servers.

My approach:

1. Download approved RPM packages.
2. Store them in an internal repository server.
3. Generate repository metadata.
4. Configure GPG signing and verification.
5. Configure client servers to use the internal repository.
6. Maintain package versions and repository access.

Example:

```bash
sudo yum install createrepo -y

mkdir -p /repo/packages

createrepo /repo/packages
```

Then configure a client repository:

```ini
[internalrepo]
name=Internal RPM Repository
baseurl=http://repo-server/repo/packages/
enabled=1
gpgcheck=0
```

For production, I would enable GPG verification and use HTTPS or another secured repository transport.

### **31. How do you patch production Linux servers without downtime?**

**Answer:**

I follow a controlled patch management strategy.

1. Identify available security and software updates.
2. Review the impact of updates.
3. Take appropriate backups or snapshots.
4. Test patches in development and staging.
5. Patch production servers in batches.
6. Use load balancer draining where applicable.
7. Validate application health after patching.
8. Roll back or recover if issues occur.

For example:

```bash
yum check-update
yum update --security
```

The security-only option depends on installed YUM plugins and repository metadata.

**Important:** For kernel updates, a reboot is generally required to start using the newly installed kernel. For user-space packages, whether a restart is necessary depends on which processes are using the updated libraries or binaries.

### **32. How do you roll back a package update?**

**Answer:**

If an update causes application problems, I first identify the previous working package version.

Check transaction history:

```bash
yum history
yum history info 10
```

Undo a transaction:

```bash
yum history undo 10
```

Or downgrade an individual package:

```bash
yum downgrade nginx
```

Before rollback, I check dependencies and compatibility.

For critical production systems, I prefer having tested rollback procedures, snapshots and configuration backups.

### **33. What happens when you update the Linux kernel?**

**Answer:**

The Linux kernel is the core component of the operating system. It manages CPU, memory, devices, processes and system resources.

When we install a new kernel package:

1. The new kernel files are installed.
2. The existing kernel is generally retained.
3. Bootloader configuration is updated.
4. The running kernel remains unchanged.
5. A reboot is generally required to boot into the new kernel.

Check the currently running kernel:

```bash
uname -r
```

List installed kernels:

```bash
rpm -q kernel
```

Check available kernel packages:

```bash
yum list kernel
```

After reboot:

```bash
uname -r
```

This verifies the running kernel version.

**Senior-level point:** I generally keep a known-good kernel available as a fallback until the new kernel is validated.

### **34. How do you automate package installation using Ansible?**

**Answer:**

Ansible helps automate package installation, upgrades and removal across multiple Linux servers.

Example:

```yaml
---
- name: Configure Linux servers
  hosts: all
  become: yes

  tasks:
    - name: Install required packages
      ansible.builtin.yum:
        name:
          - nginx
          - git
          - curl
          - wget
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
```

Run the playbook:

```bash
ansible-playbook install-packages.yml
```

I use Ansible because it is idempotent, scalable and helps maintain consistent configurations across environments.

### **35. How do you manage package versions in a CI/CD pipeline?**

**Answer:**

I integrate package management into the infrastructure provisioning and configuration management stages of the CI/CD pipeline.

My approach:

1. Maintain approved package versions in configuration files.
2. Validate package availability.
3. Run Ansible playbooks from Jenkins or another CI/CD platform.
4. Deploy changes to development.
5. Run validation and application tests.
6. Promote the changes to staging and production.
7. Monitor the application after deployment.

Example Jenkins pipeline:

```groovy
pipeline {
    agent any

    stages {
        stage('Install Packages') {
            steps {
                sh '''
                  ansible-playbook \
                  -i inventory \
                  install-packages.yml
                '''
            }
        }

        stage('Validation') {
            steps {
                sh 'ansible all -i inventory -m ping'
            }
        }
    }
}
```

I would also use approval gates before production changes and ensure that secrets and SSH credentials are managed securely.

# **4. Additional questions interviewers may ask**

These are useful because Linux package management often leads into operating-system troubleshooting.

| Question                                                      | Short answer                                              |
| ------------------------------------------------------------- | --------------------------------------------------------- |
| What is the difference between RPM and DEB?                   | Different Linux package formats.                          |
| What is APT?                                                  | Package manager used in Debian/Ubuntu.                    |
| What is dpkg?                                                 | Low-level Debian package management tool.                 |
| What is an orphan package?                                    | A package no longer required by installed software.       |
| What is package pinning?                                      | Controlling which package versions are selected.          |
| What is a package lock?                                       | Preventing selected packages from being updated.          |
| What is kernel live patching?                                 | Applying certain kernel security fixes without rebooting. |
| What is a repository mirror?                                  | A replicated copy of a package repository.                |
| What is an RPM spec file?                                     | Instructions and metadata used to build an RPM package.   |
| What is the difference between package update and OS upgrade? | Updating packages versus moving to a newer OS release.    |

# **5. Important CentOS 7 commands cheat sheet**

Since you're practising on CentOS 7, remember that CentOS 7 uses YUM as its primary package manager, not DNF.

| Task                | Command                   |
| ------------------- | ------------------------- |
| OS version          | `cat /etc/centos-release` |
| Kernel version      | `uname -r`                |
| Install             | `yum install nginx -y`    |
| Remove              | `yum remove nginx -y`     |
| Update              | `yum update -y`           |
| Search              | `yum search nginx`        |
| Package details     | `yum info nginx`          |
| Installed packages  | `rpm -qa`                 |
| Verify package      | `rpm -V nginx`            |
| Package owner       | `rpm -qf /usr/bin/curl`   |
| Dependencies        | `yum deplist nginx`       |
| Repository list     | `yum repolist`            |
| Cache cleanup       | `yum clean all`           |
| Transaction history | `yum history`             |
| Downgrade           | `yum downgrade nginx`     |



Important

&#x20;CentOS Linux 7 reached end of life on June 30, 2024. In 2026, its standard updates and security support have ended. You can continue using it to practise legacy YUM commands, but I recommend moving your main practice environment to Rocky Linux 9 or another supported RHEL-compatible distribution.



# **6. Test yourself – Senior DevOps interview**

Let's see how well you understand package management.

**Linux package management quiz**

0/8 answered

**1. Which package manager is primarily used in CentOS 7?**

DNF

YUM

APT

APK

**2. Which command identifies the package that owns /usr/bin/curl?**

rpm -qi curl

rpm -qf /usr/bin/curl

yum info curl

rpm -ql curl

**3. What is the main limitation of RPM compared with YUM?**

Cannot install packages

Cannot query packages

Does not automatically resolve repository dependencies

Cannot remove packages

**4. Which command displays package transaction history?**

yum history

rpm -V

yum provides

rpm -ql

**5. After installing a new Linux kernel, what is generally required to run it?**

Restart SSH

Clear cache

Reboot the server

Restart cron

**6. Which Ansible state ensures a package is installed?**

latest

present

enabled

running

**7. Where are YUM repository configuration files stored?**

/etc/yum.repos.d/

/etc/packages/

/var/yum/

/usr/repos/

**8. Which command checks RPM package file integrity?**

rpm -qa

rpm -V nginx

rpm -e nginx

rpm -qf nginx

Submit answers

**My recommendation:** Don't stop at package management. For senior DevOps interviews, your next topic should be **Linux Process Management and systemd**. Interviewers frequently combine package installation with service startup failures, dependency issues, system logs and production troubleshooting.