# 🎤 Interview Question Bank

[⬅ Main roadmap](../README.md)

Cover the answers, say yours out loud, then check. Click to expand.

## 🟢 Fundamentals ([Module 0](../modules/00-fundamentals/README.md))

<details><summary>Server vs client?</summary>Server serves information; client requests it.</details>
<details><summary>Web server vs application server?</summary>Web server serves mostly static content (NGINX, Apache). Application server runs business logic and serves dynamic content (Django, Node.js, Spring Boot).</details>
<details><summary>What happens when you type youtube.com?</summary>ISP gives connectivity → DNS resolves the domain to an IP → request reaches the application server → server returns the page.</details>
<details><summary>Kernel vs shell vs bootloader?</summary>Kernel = core of the OS talking to hardware. Shell = interface that passes your commands to the kernel. Bootloader (GRUB) = first program at power-on that loads the kernel.</details>
<details><summary>What is PID 1?</summary>The first process started by the system (init/systemd); it parents other processes.</details>
<details><summary>What is a zombie process?</summary>A finished process still listed in the process table because its parent hasn't read its exit status.</details>
<details><summary>Where are logs and config files?</summary>/var/log and /etc.</details>

## 🟢 Shell & System ([Modules 1–2](../modules/01-basic-shell-commands/README.md))

<details><summary>Difference between &gt; and &gt;&gt;?</summary>&gt; overwrites the file; &gt;&gt; appends.</details>
<details><summary>Hard link vs soft link?</summary>Soft link points to a path and breaks if the original is deleted. Hard link points to the same inode/data and survives. Hard links can't cross filesystems or link directories.</details>
<details><summary>rm vs rmdir?</summary>rm deletes files (rm -r for directories with content); rmdir only removes empty directories.</details>
<details><summary>How do you watch a log live?</summary>tail -f /var/log/file.log</details>
<details><summary>who vs whoami?</summary>who lists all logged-in users; whoami prints only your username.</details>
<details><summary>What is sudo?</summary>SuperUser DO — run a single command with root privileges.</details>
<details><summary>Why run apt update before apt install?</summary>To refresh the package index so the latest package versions are known.</details>
<details><summary>How do you find where a command is installed?</summary>which &lt;command&gt;</details>

## 🟡 Users & Permissions ([Modules 3–4](../modules/03-users-and-groups/README.md))

<details><summary>How do you create a user with a home directory and password?</summary>sudo useradd -m user; sudo passwd user</details>
<details><summary>Where are users and groups defined?</summary>/etc/passwd and /etc/group (password hashes in /etc/shadow).</details>
<details><summary>What does chmod 755 mean?</summary>Owner rwx, group r-x, others r-x.</details>
<details><summary>What does chmod 644 mean?</summary>Owner rw-, group r--, others r--.</details>
<details><summary>Permission values?</summary>r=4, w=2, x=1.</details>
<details><summary>chown vs chgrp vs chmod?</summary>Change owner / change group / change permissions.</details>
<details><summary>What is umask?</summary>A mask that removes permissions from new files/directories; umask 002 → files 664, dirs 775.</details>
<details><summary>Why must a .pem file be chmod 400?</summary>SSH refuses private keys that other users can read.</details>
<details><summary>Why is chmod 777 bad?</summary>Everyone can read, write and execute — a security risk.</details>

## 🟡 Archive & Remote ([Modules 5–6](../modules/05-compression-and-archiving/README.md))

<details><summary>Create and extract a tar.gz?</summary>tar -cvzf name.tar.gz folder/ ; tar -xvzf name.tar.gz</details>
<details><summary>Archive vs compression?</summary>Archive bundles files into one; compression reduces size. tar.gz does both.</details>
<details><summary>scp vs rsync?</summary>scp copies everything once. rsync transfers only differences, can resume, and is better for backups.</details>
<details><summary>How does SSH key authentication work?</summary>Public key sits on the server; the client proves it holds the matching private key without sending it.</details>
<details><summary>Which key do you share?</summary>Only the public key.</details>

## 🟠 Monitoring & Networking ([Modules 7–8](../modules/07-monitoring/README.md))

<details><summary>df vs du?</summary>df shows filesystem usage; du shows space used by specific directories.</details>
<details><summary>A server is slow. What do you check?</summary>uptime/top (CPU, load), free -h (memory), df -h (disk), ps aux (runaway process), logs in /var/log.</details>
<details><summary>kill vs kill -9?</summary>kill sends SIGTERM (graceful); -9 sends SIGKILL (forced, cannot be handled).</details>
<details><summary>What does nohup do?</summary>Keeps a process running after you log out and captures output in nohup.out.</details>
<details><summary>How do you check if a port is open?</summary>telnet host port, nc -zv host port, nmap, or ss -tulnp locally.</details>
<details><summary>How many hops to a destination?</summary>traceroute.</details>
<details><summary>ping IP works, ping domain fails — why?</summary>DNS resolution problem.</details>
<details><summary>curl vs wget?</summary>curl is for API/HTTP requests and output; wget downloads files.</details>
<details><summary>What is the loopback interface?</summary>lo, 127.0.0.1 (localhost) — a machine talking to itself.</details>
<details><summary>Ports 22 / 80 / 443?</summary>SSH / HTTP / HTTPS.</details>
<details><summary>netstat replacement?</summary>ss. (ifconfig → ip addr.)</details>

## 🟠 Text Processing ([Module 9](../modules/09-text-processing/README.md))

<details><summary>grep vs sed vs awk?</summary>grep searches lines; sed edits streams (find/replace); awk processes column-structured data and does calculations.</details>
<details><summary>Count occurrences of ERROR in a log?</summary>grep -c "ERROR" file</details>
<details><summary>Replace all "old" with "new"?</summary>sed 's/old/new/g' file (add -i to edit in place).</details>
<details><summary>Print the 2nd column?</summary>awk '{print $2}' file</details>
<details><summary>Top 5 memory-consuming processes?</summary>ps aux | sort -nrk 4 | head -5</details>
<details><summary>Most frequent IPs in an access log?</summary>awk '{print $1}' access.log | sort | uniq -c | sort -nr | head</details>

## 🔴 Storage ([Module 10](../modules/10-storage-and-lvm/README.md))

<details><summary>Attach vs mount?</summary>Attach connects the block device to the instance (visible in lsblk); mount binds it to a directory so it is usable (visible in df -h).</details>
<details><summary>What is LVM?</summary>Logical Volume Manager — abstracts disks into PV → VG → LV so volumes can be resized dynamically.</details>
<details><summary>Steps to create an LVM volume?</summary>pvcreate → vgcreate → lvcreate → mkfs → mkdir → mount.</details>
<details><summary>How do you extend a logical volume online?</summary>lvextend -L +5G /dev/vg/lv then resize2fs /dev/vg/lv (or lvextend -r).</details>
<details><summary>How do you persist a mount across reboots?</summary>Add an entry in /etc/fstab and test with mount -a.</details>
<details><summary>What if the VG has no free space?</summary>Add a disk: pvcreate, vgextend, then lvextend.</details>

## 🧩 Scenario Questions

<details><summary>Disk is 100% full on production — what do you do?</summary>df -h to find the full filesystem → du -ah / | sort -rh | head to find big files → clear/rotate old logs (gzip them) → if genuinely out of space, extend the volume (LVM/EBS) and resize the filesystem.</details>
<details><summary>An app is hung and consuming 100% CPU.</summary>top to confirm → ps aux | grep app for PID → check logs → kill PID; if unresponsive kill -9 → restart the service and investigate root cause.</details>
<details><summary>Developer can't read a shared folder.</summary>ls -ld folder; check owner/group/others bits and group membership with id user; add user to the group (gpasswd -a) or fix with chmod/chown.</details>
<details><summary>Website not loading from your laptop.</summary>ping/DNS (nslookup) → port reachable (nc -zv host 443) → traceroute → on server: ss -tulnp (is it listening?), firewall (iptables), service logs.</details>
