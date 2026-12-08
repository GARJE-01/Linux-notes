# Module 7 — Disk, Process & Resource Monitoring 📊

[⬅ Module 6](../06-remote-access-and-file-transfer/README.md) · [Roadmap](../../README.md) · [Next: Module 8 ➡](../08-networking/README.md)

**You will learn:** check disk, memory, CPU and processes; find and kill problem processes; collect logs with `nohup`.

---

## 🩺 Troubleshooting Flow

```mermaid
flowchart TD
    A[Server is slow / app down] --> B{What is exhausted?}
    B --> C[Disk full?<br/>df -h · du -sh]
    B --> D[Memory?<br/>free -h · vmstat]
    B --> E[CPU / runaway process?<br/>top · ps aux]
    C --> F[Clean logs / extend volume]
    D --> G[Find hog → kill / restart]
    E --> G
    G --> H[Verify + check logs<br/>tail -f /var/log/...]
```

| Area | Commands |
|---|---|
| Disk | `df -h`, `du -sh` |
| Process | `ps aux`, `top`, `kill -9` |
| Memory | `free -h`, `vmstat` |
| Logging | `nohup`, `tail -f` |

---

## 💾 Disk

```bash
df -h                    # filesystem usage
# Filesystem  Size  Used  Avail  Use%  Mounted on
# /dev/xvda1  7.6G  1.7G  6.0G   22%   /

du -sh /var/log          # size of one folder
du -sh *                 # size of each item here
du -sh * | sort -h       # biggest last
du -ah /var | sort -rh | head -10   # top 10 space hogs
```

> `df` = whole filesystem. `du` = specific folders. Disk 100% full = apps crash.

## ⚡ Processes

```bash
ps aux                       # all processes
ps aux | grep nginx          # find one
top                          # live view (q quit)
```

Inside `top`: `P` sort by CPU, `M` sort by memory, `k` kill, `q` quit.

Reading `ps aux` columns: `USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND`

### Kill a process

```mermaid
flowchart LR
    A["ps aux, grep app"] --> B[note PID] --> C[kill PID<br/>polite SIGTERM] --> D{stopped?}
    D -- No --> E[kill -9 PID<br/>force SIGKILL]
    D -- Yes --> F[✅ done]
```

```bash
ps aux | grep nginx          # ubuntu 1234 ... nginx
kill 1234                    # graceful (SIGTERM, 15)
kill -9 1234                 # force (SIGKILL, 9)
pkill nginx                  # by name
```

> ⚠️ Verify the PID. Killing the wrong process can break the system. Try plain `kill` before `-9`.

## 🧠 Memory

```bash
free -h
#        total  used  free  shared  buff/cache  available
# Mem:   949M   174M  430M  ...     ...         ...
vmstat            # snapshot
vmstat 2 5        # every 2s, 5 times
vmstat -a         # active vs inactive memory
```

> Look at **available**, not just **free** — Linux uses spare RAM as cache.

## 📜 Load average (`uptime`)

`load average: 0.5, 0.7, 0.9` = 1, 5, 15-minute averages. Rule of thumb: load above your **CPU core count** means overload (`nproc` shows cores).

## 📝 `nohup` — keep running & collect logs

```bash
nohup ./my_script.sh > output.log 2>&1 &    # background, survives logout
free -h >> nohup.out                         # append snapshots
free -h >> nohup.out
tail -5 nohup.out
jobs; fg; bg                                  # job control
```

---

## 🧪 Mini Lab

```bash
sleep 600 &              # fake runaway process
ps aux | grep sleep
kill <PID>
df -h; free -h; uptime
du -ah ~ | sort -rh | head -5
```

## ❓ Recall Questions

<details><summary>1. df vs du?</summary>df = filesystem usage; du = per-folder usage.</details>
<details><summary>2. kill vs kill -9?</summary>SIGTERM (graceful) vs SIGKILL (force).</details>
<details><summary>3. Command for live process view?</summary>top.</details>
<details><summary>4. What does nohup do?</summary>Keeps a command running after logout and captures output.</details>

[⬅ Module 6](../06-remote-access-and-file-transfer/README.md) · [Roadmap](../../README.md) · [Next: Module 8 ➡](../08-networking/README.md)
