# Linux Administration Handbook for Azure DevOps Engineers

## Project Overview

This repository contains a comprehensive Linux Administration Handbook designed for students, system administrators, and aspiring Azure DevOps Engineers. The handbook covers 60 essential commands frequently used in Linux administration, cloud environments, CI/CD pipelines, container platforms, and infrastructure automation.

## Objectives

* Learn essential Linux administration commands.
* Understand command usage through practical examples.
* Build a strong foundation for Azure DevOps roles.
* Prepare for Linux and DevOps interview questions.
* Improve troubleshooting and automation skills.

---

# 1. File and Directory Management Commands

| Command | Purpose                     | Example              | Output Explanation                 |
| ------- | --------------------------- | -------------------- | ---------------------------------- |
| pwd     | Show current directory      | `pwd`                | Displays present working directory |
| ls      | List files and folders      | `ls -la`             | Shows hidden files and permissions |
| cd      | Change directory            | `cd /var/log`        | Moves to specified directory       |
| mkdir   | Create directory            | `mkdir project`      | Creates a new folder               |
| rmdir   | Remove empty directory      | `rmdir olddir`       | Deletes an empty directory         |
| touch   | Create file                 | `touch app.log`      | Creates an empty file              |
| cp      | Copy files/directories      | `cp file1 file2`     | Creates a copy of file             |
| mv      | Move/Rename file            | `mv old.txt new.txt` | Renames or moves a file            |
| rm      | Remove file/directory       | `rm file.txt`        | Deletes file                       |
| tree    | Display directory structure | `tree`               | Shows folder hierarchy             |

---

# 2. File Viewing and Text Processing Commands

| Command | Purpose            | Example                    | Output Explanation                   |
| ------- | ------------------ | -------------------------- | ------------------------------------ |
| cat     | View file contents | `cat config.yml`           | Prints file content                  |
| less    | View large files   | `less logfile.log`         | Scroll through file                  |
| head    | Show first lines   | `head -10 file.txt`        | Displays first 10 lines              |
| tail    | Show last lines    | `tail -f app.log`          | Displays last lines and live updates |
| grep    | Search text        | `grep ERROR app.log`       | Finds matching text                  |
| find    | Search files       | `find /home -name "*.txt"` | Finds files by name                  |
| locate  | Quickly find files | `locate nginx.conf`        | Searches indexed files               |
| sort    | Sort file contents | `sort names.txt`           | Sorts data alphabetically            |
| uniq    | Remove duplicates  | `uniq names.txt`           | Removes duplicate entries            |
| wc      | Count lines/words  | `wc -l file.txt`           | Counts lines in file                 |

---

# 3. User and Permission Management Commands

| Command  | Purpose                  | Example                    | Output Explanation                        |
| -------- | ------------------------ | -------------------------- | ----------------------------------------- |
| chmod    | Change permissions       | `chmod 755 script.sh`      | Modifies file permissions                 |
| chown    | Change ownership         | `chown user:user file.txt` | Changes file owner                        |
| umask    | Set default permissions  | `umask 022`                | Defines default permissions               |
| sudo     | Run as administrator     | `sudo apt update`          | Executes command with elevated privileges |
| id       | Display user information | `id`                       | Shows UID, GID and groups                 |
| useradd  | Create user              | `useradd devops`           | Adds new user                             |
| usermod  | Modify user              | `usermod -aG sudo devops`  | Adds user to group                        |
| passwd   | Set password             | `passwd devops`            | Updates user password                     |
| groupadd | Create group             | `groupadd developers`      | Creates new group                         |
| whoami   | Show current user        | `whoami`                   | Displays logged-in user                   |

---

# 4. Process and Service Management Commands

| Command    | Purpose                   | Example                  | Output Explanation             |
| ---------- | ------------------------- | ------------------------ | ------------------------------ |
| ps         | View running processes    | `ps -ef`                 | Lists active processes         |
| top        | Monitor system resources  | `top`                    | Displays CPU and memory usage  |
| htop       | Advanced process monitor  | `htop`                   | Interactive process viewer     |
| kill       | Stop process              | `kill 1234`              | Terminates process by PID      |
| pgrep      | Find process ID           | `pgrep nginx`            | Returns PID of process         |
| systemctl  | Manage services           | `systemctl status nginx` | Shows service status           |
| service    | Control services          | `service nginx restart`  | Restarts service               |
| journalctl | View system logs          | `journalctl -xe`         | Displays system logs           |
| nohup      | Run process in background | `nohup script.sh &`      | Continues process after logout |
| jobs       | List background jobs      | `jobs`                   | Shows running jobs             |

---

# 5. Networking Commands

| Command    | Purpose                     | Example                       | Output Explanation          |
| ---------- | --------------------------- | ----------------------------- | --------------------------- |
| ip         | View network settings       | `ip addr`                     | Displays IP information     |
| ping       | Test connectivity           | `ping google.com`             | Checks network reachability |
| curl       | Test APIs and URLs          | `curl https://api.github.com` | Retrieves URL response      |
| wget       | Download files              | `wget file-url`               | Downloads remote file       |
| netstat    | Display network connections | `netstat -tulpn`              | Lists active ports          |
| ss         | Socket statistics           | `ss -tulpn`                   | Modern netstat replacement  |
| nslookup   | DNS lookup                  | `nslookup google.com`         | Resolves domain names       |
| dig        | Advanced DNS query          | `dig google.com`              | Detailed DNS information    |
| traceroute | Trace network path          | `traceroute google.com`       | Shows route packets travel  |
| hostname   | Show system hostname        | `hostname`                    | Displays machine name       |

---

# 6. Disk and System Monitoring Commands

| Command | Purpose             | Example           | Output Explanation              |
| ------- | ------------------- | ----------------- | ------------------------------- |
| df      | Disk space usage    | `df -h`           | Shows available disk space      |
| du      | Directory size      | `du -sh /var/log` | Shows directory size            |
| free    | Memory usage        | `free -m`         | Displays RAM usage              |
| uptime  | System uptime       | `uptime`          | Shows running duration          |
| vmstat  | System performance  | `vmstat`          | Reports memory and CPU stats    |
| iostat  | Disk I/O statistics | `iostat`          | Displays storage performance    |
| lscpu   | CPU information     | `lscpu`           | Shows processor details         |
| lsblk   | List block devices  | `lsblk`           | Displays disks and partitions   |
| uname   | System information  | `uname -a`        | Shows kernel information        |
| dmesg   | Kernel messages     | `dmesg`           | Displays boot and hardware logs |

---

# 7. Archive and Compression Commands

| Command | Purpose           | Example                        | Output Explanation       |
| ------- | ----------------- | ------------------------------ | ------------------------ |
| tar     | Archive files     | `tar -cvf backup.tar project/` | Creates archive          |
| zip     | Compress files    | `zip backup.zip file.txt`      | Creates ZIP archive      |
| unzip   | Extract ZIP files | `unzip backup.zip`             | Extracts ZIP archive     |
| gzip    | Compress files    | `gzip logfile.log`             | Creates .gz file         |
| gunzip  | Decompress files  | `gunzip logfile.log.gz`        | Extracts compressed file |

---

# 8. Essential DevOps Commands

| Command   | Purpose                   | Example                         | Output Explanation             |
| --------- | ------------------------- | ------------------------------- | ------------------------------ |
| ssh       | Remote server access      | `ssh user@server`               | Connects to remote machine     |
| scp       | Secure file transfer      | `scp file.txt user@server:/tmp` | Copies files securely          |
| rsync     | File synchronization      | `rsync -av src/ dest/`          | Syncs directories efficiently  |
| crontab   | Schedule tasks            | `crontab -e`                    | Creates scheduled jobs         |
| git       | Version control           | `git clone repo-url`            | Downloads repository           |
| docker    | Container management      | `docker ps`                     | Lists running containers       |
| kubectl   | Kubernetes administration | `kubectl get pods`              | Lists cluster pods             |
| terraform | Infrastructure as Code    | `terraform apply`               | Deploys cloud resources        |
| ansible   | Configuration management  | `ansible-playbook site.yml`     | Automates server configuration |
| az        | Azure CLI management      | `az vm list`                    | Manages Azure resources        |

---

# Total Commands Covered

* Linux Administration Commands: **50**
* Azure DevOps Commands: **10**
* Total Commands: **60**

---

## Skills Gained

* Linux Administration
* User and Permission Management
* Process Monitoring
* Service Management
* Networking Troubleshooting
* System Monitoring
* Shell Operations
* Git Version Control
* Docker Containers
* Kubernetes Administration
* Terraform IaC
* Azure CLI Operations
* DevOps Automation

---

## Author

**Shankar**

B.Tech Graduate | Aspiring Azure DevOps Engineer

Technologies: Linux, Azure, Docker, Kubernetes, Git, Terraform, Ansible, Python, SQL, Power BI, Tableau
