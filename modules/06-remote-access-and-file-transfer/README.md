# Module 6 — Remote Access & File Transfer 🔑

[⬅ Module 5](../05-compression-and-archiving/README.md) · [Roadmap](../../README.md) · [Next: Module 7 ➡](../07-monitoring/README.md)

**You will learn:** SSH key pairs, connecting to servers, `scp`, and `rsync`.

---

## 🔐 SSH Key Pairs

```mermaid
flowchart LR
    subgraph Your laptop
    PK[🔒 Private key<br/>my-key.pem<br/>NEVER share]
    end
    subgraph Remote server
    PUB[🔓 Public key<br/>~/.ssh/authorized_keys]
    end
    PK -. proves identity .-> PUB
```

**Analogy:** private key = your house key 🏠; public key = the lock 🔒 on the server.

```bash
ssh-keygen -t ed25519 -C "me@example.com"   # generate your own pair
# AWS generates one for you when you create a key pair (.pem)
```

### SSH handshake (simplified)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Connect (port 22)
    S-->>C: Server host key
    C->>S: "I own the private key for this public key"
    S-->>C: Challenge
    C->>S: Signed response
    S-->>C: ✅ Access granted (encrypted session)
```

---

## 🖥️ `ssh` — Secure Shell

```bash
chmod 400 my-key.pem      # REQUIRED, else: "UNPROTECTED PRIVATE KEY FILE"
ssh -i "my-key.pem" ubuntu@ec2-xx-xx-xx-xx.compute.amazonaws.com
# first time: "Are you sure you want to continue connecting?" → yes
exit                      # leave
```

| Problem | Cause / fix |
|---|---|
| `Permission denied (publickey)` | wrong key / wrong username (`ubuntu` for Ubuntu AMI, `ec2-user` for Amazon Linux) |
| `UNPROTECTED PRIVATE KEY FILE` | run `chmod 400 key.pem` |
| `Connection timed out` | security group missing port 22, or IP changed after restart |

### Easier: `~/.ssh/config`

```
Host myserver
    HostName ec2-xx-xx-xx-xx.compute.amazonaws.com
    User ubuntu
    IdentityFile ~/keys/my-key.pem
```
```bash
ssh myserver
```

---

## 📤 `scp` — Secure Copy

```
cp  = copy within ONE machine
scp = copy between TWO machines (over SSH)
```

```bash
# Upload: local → remote
scp -i key.pem myfile.txt ubuntu@host:/home/ubuntu/

# Download: remote → local
scp -i key.pem ubuntu@host:/home/ubuntu/file.txt ./

# Folder (recursive)
scp -i key.pem -r ubuntu@host:/home/ubuntu/project/ ./
```

## 🔄 `rsync` — Smart Sync

```bash
rsync -avz -e "ssh -i key.pem" ./local_folder ubuntu@host:/home/ubuntu/
```

| Flag | Meaning |
|---|---|
| `-a` | archive (preserve perms, times, links) |
| `-v` | verbose |
| `-z` | compress during transfer |
| `-e` | remote shell to use |
| `--delete` | remove files on target that no longer exist on source |
| `-n` | dry run (preview!) |

```mermaid
flowchart LR
    S[Source] -->|scp: copy everything every time| D[Destination]
    S2[Source] -->|rsync: only the changes| D2[Destination]
```

| | scp | rsync |
|---|---|---|
| Type | one-shot copy | incremental sync |
| Transfers | everything | only differences |
| Resume | ❌ | ✅ |
| Best for | quick transfers | backups, deployments |

---

## 🧪 Mini Lab

```bash
# on your laptop
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<EC2-IP>
# on server
echo "hello from server" > hello.txt
exit
# back on laptop
scp -i my-key.pem ubuntu@<EC2-IP>:~/hello.txt .
rsync -avzn -e "ssh -i my-key.pem" ./notes ubuntu@<EC2-IP>:~/   # dry run first
```

## ❓ Recall Questions

<details><summary>1. Which key stays secret?</summary>The private key.</details>
<details><summary>2. Why chmod 400 on the pem?</summary>SSH refuses keys readable by others.</details>
<details><summary>3. scp vs rsync?</summary>scp copies everything once; rsync syncs only changes.</details>
<details><summary>4. Default SSH port?</summary>22.</details>

[⬅ Module 5](../05-compression-and-archiving/README.md) · [Roadmap](../../README.md) · [Next: Module 7 ➡](../07-monitoring/README.md)
