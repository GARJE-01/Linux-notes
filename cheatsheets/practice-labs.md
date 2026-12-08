# 🧪 Practice Labs

[⬅ Main roadmap](../README.md)

Run these on a throw-away Ubuntu VM or EC2 `t2.micro`. Try each task **before** opening the hint.

---

## Lab 1 — Files & Navigation ([Module 1](../modules/01-basic-shell-commands/README.md))

**Tasks**
1. Create `~/devops-lab/{logs,scripts,backup}`.
2. Create `logs/app.log` with 3 lines using `echo` and `>>`.
3. Copy it into `backup/`, then rename the copy to `app.log.bak`.
4. Create a soft link `latest.log` → `logs/app.log`.
5. Show only the last 2 lines of the log.

<details><summary>Hint</summary>

```bash
mkdir -p ~/devops-lab/{logs,scripts,backup} && cd ~/devops-lab
echo "line1" > logs/app.log; echo "line2" >> logs/app.log; echo "line3" >> logs/app.log
cp logs/app.log backup/ && mv backup/app.log backup/app.log.bak
ln -s logs/app.log latest.log
tail -n 2 latest.log
```
</details>

## Lab 2 — Users, Groups & Permissions ([Modules 3–4](../modules/03-users-and-groups/README.md))

**Tasks**
1. Create users `dev1`, `dev2`, `qa1` with home directories.
2. Create groups `developers` and `testers`; put dev1, dev2 in developers and qa1 in testers.
3. Create `/opt/project`, owned by `root:developers`, with mode `770`.
4. Verify dev1 can write, qa1 cannot even enter.

<details><summary>Hint</summary>

```bash
for u in dev1 dev2 qa1; do sudo useradd -m $u; done
sudo groupadd developers; sudo groupadd testers
sudo gpasswd -a dev1 developers; sudo gpasswd -a dev2 developers; sudo gpasswd -a qa1 testers
sudo mkdir /opt/project
sudo chown root:developers /opt/project
sudo chmod 770 /opt/project
sudo -u dev1 touch /opt/project/a.txt     # works
sudo -u qa1 ls /opt/project               # Permission denied
```
</details>

## Lab 3 — Archive & Transfer ([Modules 5–6](../modules/05-compression-and-archiving/README.md))

**Tasks**
1. Archive `~/devops-lab` into `devops-lab-<date>.tar.gz`.
2. List the archive contents without extracting.
3. Extract it into `/tmp/restore`.
4. (EC2) `scp` the archive to your laptop.

<details><summary>Hint</summary>

```bash
tar -cvzf devops-lab-$(date +%F).tar.gz ~/devops-lab
tar -tvzf devops-lab-*.tar.gz
mkdir /tmp/restore && tar -xvzf devops-lab-*.tar.gz -C /tmp/restore
# on laptop:
scp -i key.pem ubuntu@<IP>:~/devops-lab-*.tar.gz .
```
</details>

## Lab 4 — Monitoring ([Module 7](../modules/07-monitoring/README.md))

**Tasks**
1. Start `sleep 1000 &` three times.
2. Find their PIDs and kill two gracefully, one with `-9`.
3. Report free memory, disk usage of `/`, and load average.
4. Find the 5 largest items in `/var`.

<details><summary>Hint</summary>

```bash
sleep 1000 & sleep 1000 & sleep 1000 &
ps aux | grep "[s]leep 1000"
kill <PID1> <PID2>; kill -9 <PID3>
free -h; df -h /; uptime
sudo du -ah /var 2>/dev/null | sort -rh | head -5
```
</details>

## Lab 5 — Networking ([Module 8](../modules/08-networking/README.md))

**Tasks**
1. Prove internet works (by IP) and DNS works (by name).
2. Find the IP of `github.com`.
3. List all listening ports with owning process.
4. Fetch HTTP headers of `https://example.com`.
5. Check whether port 443 on `github.com` is open.

<details><summary>Hint</summary>

```bash
ping -c 3 8.8.8.8; ping -c 3 github.com
dig +short github.com
sudo ss -tulnp
curl -I https://example.com
nc -zv github.com 443
```
</details>

## Lab 6 — Log Analysis ([Module 9](../modules/09-text-processing/README.md))

Create `access.log`:

```
10.0.0.1 GET /index.html 200
10.0.0.2 GET /login 200
10.0.0.1 POST /login 401
10.0.0.3 GET /admin 403
10.0.0.1 GET /index.html 200
10.0.0.2 GET /about 500
```

**Tasks**
1. Count lines with status 200.
2. List unique IPs and how many requests each made.
3. Show only requests with status ≥ 400.
4. Replace `/login` with `/signin` in a copy of the file.

<details><summary>Hint</summary>

```bash
awk '$4==200' access.log | wc -l
awk '{print $1}' access.log | sort | uniq -c | sort -nr
awk '$4>=400' access.log
sed 's#/login#/signin#g' access.log > new.log
```
</details>

## Lab 7 — LVM ([Module 10](../modules/10-storage-and-lvm/README.md))

**Tasks** (EC2 with two extra 5 GB EBS volumes)
1. Create PVs on both, a VG `labvg`, and a 4 GB LV `lablv`.
2. Format ext4, mount at `/mnt/lab`, write a file.
3. Extend the LV by 3 GB while mounted; confirm the file still exists.
4. Add the mount to `/etc/fstab` and run `sudo mount -a`.

<details><summary>Hint</summary>

```bash
sudo pvcreate /dev/xvdf /dev/xvdg
sudo vgcreate labvg /dev/xvdf /dev/xvdg
sudo lvcreate -L 4G -n lablv labvg
sudo mkfs.ext4 /dev/labvg/lablv
sudo mkdir /mnt/lab && sudo mount /dev/labvg/lablv /mnt/lab
echo hi | sudo tee /mnt/lab/hi.txt
sudo lvextend -r -L +3G /dev/labvg/lablv
df -h /mnt/lab; cat /mnt/lab/hi.txt
```
</details>

---

## 🏆 Capstone — "Fix the broken server"

Set up a VM, then: create a service user, deploy a tarball to `/opt/app`, lock down permissions, run a script with `nohup`, tail its log, find and kill it, then archive the logs and copy them off the box. Write the commands you used in your own `my-solution.md`.
