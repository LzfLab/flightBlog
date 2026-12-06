---
title: 'Common Linux Security Settings and Configuration'
date: '2025-08-20'
summary: 'Common basic Linux setup'
tags: ['linux']
draft: false
authors: ['default']
---


#### 1. Add a public key to the server
- Run the following as root
vim .ssh/authorized_keys
- Find the local user's public key (ssh-pub) and paste it in

#### 2. Restrict connections to key-only auth and change the port
- Run the command
vim /etc/ssh/sshd_config
- port: the desired port
- PubkeyAuthentication yes
- Comment out and change PasswordAuthentication to no

#### 3. Firewall settings
- Check the firewall status
firewall-cmd --state
- Show all firewall information
firewall-cmd --list-all
- Show the ports opened in the firewall
firewall-cmd --list-ports
- Enable the firewall
service firewalld start
#### 3.1 Add an allowed firewall port
- Set port 9877 as the connection port
- Notes:
- zone # scope
- add-port=9877/tcp # add a port, format: port/protocol
- permanent takes effect permanently; without this flag it is lost after a restart

firewall-cmd --zone=public --add-port=9822/tcp --permanent

- Reload the firewall

firewall-cmd --reload

- Make ports 7001-7050 available

firewall-cmd --zone=public --add-port=7001-7050/tcp --permanent

- Disable the firewall:

systemctl stop firewalld.service # stop firewall
systemctl disable firewalld.service # disable firewall on boot

#### 3.2 Remove an open port
- Remove port 80

firewall-cmd --zone=public --remove-port=80/tcp --permanent

#### 4. Linux command tips
- Copy a local file to the server
scp -P 9722 -r scjiaxing/ root@132.232.49.238:/var/www/

- Download a file from the server to local
scp -P 5555  -r root@IP:/usr/local/shadowsocksr/mudb.json /E

#### 5. Domain name resolution summary
* 6.1 How to add a subdomain
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181013567.png)

#### 6. Upgrade the Linux kernel on CentOS 7
- 6.1 Update the repositories
yum -y update

- 6.2 Enable the ELRepo repository
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm

- 6.3 List the available kernel packages
yum --disablerepo="*" --enablerepo="elrepo-kernel" list available

- 6.4 Install the latest kernel

yum --enablerepo=elrepo-kernel install kernel-m

- 6.5 Set up grub2
After the kernel is installed, you need to make it the default boot entry and reboot for it to take effect

- 6.6 Show all available kernels on the system:
vim /etc/grub.con
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181013897.png)

- 7.1 Set GRUB_DEFAULT=0
vim /etc/default/grub

- 7.2 Edit /etc/grub.cfg
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181014192.png)

- 7.3 Add the grub.cfg file
cd /boot/grub2/
cp grub.cfg.bak grub.cfg
#### 7. Check the server status
- Ping the server IP
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181014402.png)

#### 8. Test server network speed
wget -qO- --no-check-certificate https://raw.githubusercontent.com/oooldking/script/master/superbench.sh | bash

#### 9. Common file operations
- Copy a folder to a target directory

cp -r folder /var/www/

- Delete a folder

rm -rf SCJiaXing/

- Rename a folder
mv A B

#### 10. View Linux login logs

#### 10.1 lastlog lists the latest login information for all users
- lastlog reads from /var/log/lastlog, including login-name, port, and last login time
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181014091.png)
#### 10.2 last lists information about current and past logged-in users
- By default it reads /var/log/wtmp. The output includes: username, terminal location, login source, start time, end time, and duration. Note that the last line is the start time of the wtmp file. You can also use the -f parameter to specify a file, which can be /var/log/btmp, /var/run/utmp
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181014995.png)
#### 10.3 lastb lists failed login attempts
- It works exactly like last, except it reads /var/log/btmp by default. You can also use the -f parameter to specify a file, which can be /var/log/btmp, /var/run/utmp
![](https://markdownimage-1257263724.cos.ap-chengdu.myqcloud.com/typroa/202109181014806.png)

<blockquote class="blockquote-center">Check whether a Linux server is 32-bit or 64-bit</blockquote>

```bash
 getconf LONG_BIT
```

#### source command usage

```bash
source fileName
```

- The source command reads and executes the commands in FileName in the current bash environment. It is usually replaced by the "." command. In ". filename" there is a space between them.

##### Show the first 10 lines in Linux

```bash
 head -n 10 /etc/profile
```

#### Check disk usage

```bash
 df -m
 df -k
```

#### Check memory usage

```bash
 top
```

- PID: ID of the currently running process
- USER: owner of the process
- PR: priority of each process
- NInice: a value reflecting a process's "priority" state, ranging from -20 to 19,
　　　　 40 levels in total. The smaller the value, the higher the process "priority"; the larger the value,
　　　　the lower the "priority". The nice value is generally called the static priority
- VIRT: virtual memory used by the process
- RES: physical memory used by the process
- SHR: shared memory used by the process
- S: process state. S means sleeping, R means running, Z means zombie, N means
　 the process's nice value is negative
- %CPU: CPU usage of the process
- %MEM: percentage of physical memory used by the process out of total memory
- TIME+: total CPU time used by the process since it started, i.e. the accumulated CPU time
- COMMAND: name of the process start command

##### Permission changes

```bash
sudo chmod  777 /etc/squid

Permission	Value	Binary	Effect
r	4	00000100	read. The current user can read file contents and browse directories.
w	2	00000010	write. The current user can add or modify file contents and delete or move directories or files within them.
x	1	00000001	execute. The current user can execute files and enter directories.
```
