# 🏁 Master Command Index

[⬅ Main roadmap](../README.md)

All commands, grouped by category, with the module that teaches them.

## 📂 Files & Directories — [Module 1](../modules/01-basic-shell-commands/README.md)

| Command | Purpose |
|---|---|
| `pwd` | print working directory |
| `ls -la` | list all files, long format |
| `cd` | change directory |
| `mkdir -p` | create (nested) directories |
| `touch` | create empty file / update timestamp |
| `rm -rf` / `rmdir` | delete files / empty dirs |
| `cp -r` / `mv` | copy / move or rename |
| `cat` `head` `tail -f` `less` `more` `zcat` | view files |
| `echo` `>` `>>` | print / overwrite / append |
| `ln` / `ln -s` | hard / soft link |
| `wc` `cut` `sort` `tee` `diff` | text utilities |
| `vi` / `vim` | editor |

## ⚙️ System & Packages — [Module 2](../modules/02-system-commands-and-packages/README.md)

| Command | Purpose |
|---|---|
| `date` `uname -a` `uptime` | system info |
| `who` / `whoami` / `id` | users and identity |
| `which` | path of a command |
| `sudo` / `su` | run as root / switch user |
| `shutdown` / `reboot` | power control |
| `apt update/install/remove` | Ubuntu packages (`yum`, `dnf`, `rpm`, `pacman`) |

## 👥 Users & Groups — [Module 3](../modules/03-users-and-groups/README.md)

`useradd -m` · `passwd` · `userdel` · `groupadd` · `groupdel` · `gpasswd -a/-M` · `/etc/passwd` · `/etc/group`

## 🔐 Permissions — [Module 4](../modules/04-file-permissions/README.md)

`chmod` · `chown` · `chgrp` · `umask` — r=4, w=2, x=1

## 📦 Archive — [Module 5](../modules/05-compression-and-archiving/README.md)

`zip` · `unzip` · `gzip` · `gunzip` · `tar -cvzf` · `tar -xvzf`

## 🔑 Remote — [Module 6](../modules/06-remote-access-and-file-transfer/README.md)

`ssh -i` · `scp` · `rsync -avz` · `ssh-keygen`

## 📊 Monitoring — [Module 7](../modules/07-monitoring/README.md)

`df -h` · `du -sh` · `ps aux` · `top` · `kill -9` · `free -h` · `vmstat` · `nohup` · `fuser`

## 🌐 Networking — [Module 8](../modules/08-networking/README.md)

`ping` · `traceroute` · `tracepath` · `mtr` · `telnet` · `nc` · `nslookup` · `dig` · `whois` · `ifconfig` · `ip addr` · `iwconfig` · `ifplugstatus` · `netstat` · `ss` · `arp` · `nmap` · `iptables` · `route` · `curl` · `wget` · `jq` · `watch`

## 🔬 Text Processing — [Module 9](../modules/09-text-processing/README.md)

`grep` · `sed` · `awk` · `sort` · `uniq` · `cut` · `wc` · `tee` · pipes `|`

## 💾 Storage — [Module 10](../modules/10-storage-and-lvm/README.md)

`lsblk` · `pvcreate` · `pvdisplay` · `vgcreate` · `vgdisplay` · `lvcreate` · `lvdisplay` · `lvextend` · `mkfs.ext4` · `mkfs.xfs` · `mount` · `umount` · `resize2fs`

---

## 🔤 Alphabetical Index

| Command | One-line purpose | Category |
|---|---|---|
| `apt` | Debian/Ubuntu package manager | Packages |
| `arp` | IP ↔ MAC table | Network |
| `awk` | column-based text processing | Text |
| `cat` | print file | Files |
| `cd` | change directory | Files |
| `chgrp` | change group | Permissions |
| `chmod` | change permissions | Permissions |
| `chown` | change owner | Permissions |
| `cp` | copy | Files |
| `curl` | HTTP / API requests | Network |
| `cut` | extract fields/bytes | Text |
| `date` | date and time | System |
| `df -h` | disk free | Monitor |
| `diff` | compare files | Files |
| `dig` | DNS lookup | Network |
| `du` | disk usage per folder | Monitor |
| `echo` | print text | Files |
| `free -h` | RAM usage | Monitor |
| `fuser` | who uses a file/mount | Monitor |
| `gpasswd` | manage group members | Users |
| `grep` | search text | Text |
| `groupadd` / `groupdel` | create / delete group | Users |
| `gunzip` / `gzip` | decompress / compress | Archive |
| `head` | first lines | Files |
| `id` | UID/GID/groups | System |
| `ifconfig` / `ip addr` | interfaces | Network |
| `iptables` | firewall rules | Network |
| `jq` | pretty-print JSON | Text |
| `kill -9` | force kill | Monitor |
| `less` / `more` | pager | Files |
| `ln` | links | Files |
| `ls` | list | Files |
| `lsblk` | block devices | Storage |
| `lvcreate` `lvdisplay` `lvextend` | logical volumes | Storage |
| `mkdir` | make directory | Files |
| `mkfs.ext4` | format volume | Storage |
| `mount` / `umount` | mount / unmount | Storage |
| `mtr` | live ping + traceroute | Network |
| `mv` | move/rename | Files |
| `nc` | netcat | Network |
| `netstat` / `ss` | connections | Network |
| `nmap` | port scan | Network |
| `nohup` | run with log capture | Monitor |
| `nslookup` | domain → IP | Network |
| `passwd` | set password | Users |
| `ping` | test reachability | Network |
| `ps aux` | processes | Monitor |
| `pvcreate` `pvdisplay` | physical volumes | Storage |
| `pwd` | working directory | Files |
| `reboot` | restart | System |
| `rm` / `rmdir` | delete | Files |
| `route` | routing table | Network |
| `rsync` | incremental sync | Remote |
| `scp` | secure copy | Remote |
| `sed` | stream editor | Text |
| `shutdown` | power off | System |
| `sort` | sort lines | Files |
| `ssh` | secure login | Remote |
| `su` | switch user | Users |
| `sudo` | run as root | System |
| `tail` | last lines / follow | Files |
| `tar` | archive | Archive |
| `tee` | screen + file | Files |
| `telnet` | test port | Network |
| `top` | live processes | Monitor |
| `touch` | create file | Files |
| `traceroute` / `tracepath` | hops | Network |
| `umask` | default permissions | Permissions |
| `uname` | OS info | System |
| `unzip` / `zip` | zip files | Archive |
| `uptime` | uptime + load | System |
| `useradd` / `userdel` | create / delete user | Users |
| `vgcreate` `vgdisplay` | volume groups | Storage |
| `vi` / `vim` | editor | System |
| `vmstat` | memory stats | Monitor |
| `watch` | repeat a command | Network |
| `wc` | count lines/words | Files |
| `wget` | download | Network |
| `which` | command path | System |
| `who` / `whoami` | logged-in users / you | System |
| `whois` | domain registration | Network |
| `zcat` | read .gz | Files |
