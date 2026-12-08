# Module 4 — File Permissions 🔐

[⬅ Module 3](../03-users-and-groups/README.md) · [Roadmap](../../README.md) · [Next: Module 5 ➡](../05-compression-and-archiving/README.md)

**You will learn:** read `ls -l` permissions, convert rwx ↔ numbers, use `chmod`, `chown`, `chgrp`, `umask`. *Heavily tested in interviews.*

---

## 🔍 Anatomy of `ls -l`

```
 -  rw-  r--  r--   1  ubuntu  devops  1024  Dec 15  notes.txt
 │   │    │    │    │    │       │      │      │       └─ name
 │   │    │    │    │    │       │      │      └─ modified
 │   │    │    │    │    │       │      └─ size (bytes)
 │   │    │    │    │    │       └─ group owner
 │   │    │    │    │    └─ user owner
 │   │    │    │    └─ link count
 │   │    │    └─ OTHERS permissions
 │   │    └─ GROUP permissions
 │   └─ OWNER (user) permissions
 └─ type: - file, d directory, l link
```

```mermaid
flowchart LR
    T[Type] --- O[Owner<br/>u] --- G[Group<br/>g] --- X[Others<br/>o]
```

## 🔑 r, w, x meanings

| Symbol | On a **file** | On a **directory** |
|---|---|---|
| `r` (4) | read contents | list contents (`ls`) |
| `w` (2) | modify contents | create/delete files inside |
| `x` (1) | execute as program | enter it (`cd`) |
| `-` (0) | not granted | not granted |

---

## 🧮 Octal (Number) System

**r = 4, w = 2, x = 1 — just add them.**

| Number | Binary | Symbolic | Meaning |
|---|---|---|---|
| 0 | 000 | `---` | none |
| 1 | 001 | `--x` | execute |
| 2 | 010 | `-w-` | write |
| 3 | 011 | `-wx` | write+execute |
| 4 | 100 | `r--` | read |
| 5 | 101 | `r-x` | read+execute |
| 6 | 110 | `rw-` | read+write |
| 7 | 111 | `rwx` | all |

```mermaid
flowchart LR
    A["rwx r-x r--"] --> B["4+2+1, 4+0+1, 4+0+0"] --> C["7 5 4 = 754"]
```

### Decode these

| String | Number | Meaning |
|---|---|---|
| `rwxrwxr-x` | 775 | owner all, group all, others r+x |
| `rwx------` | 700 | owner only |
| `rw-rw-r--` | 664 | owner/group rw, others read |
| `rw-r--r--` | 644 | owner rw, others read |
| `rwxr-xr-x` | 755 | owner all, others r+x |

### Common real-world values

| Mode | Use |
|---|---|
| `400` | SSH private key (`.pem`) |
| `600` | private config / secrets |
| `644` | normal files / configs |
| `755` | scripts, directories |
| `777` | ❌ avoid in production |

---

## 🛠️ `chmod` — change permissions

```bash
# numeric
chmod 755 deploy.sh
chmod 644 config.ini
chmod 700 secret.txt
chmod 400 my-key.pem

# symbolic: who (u g o a) + operator (+ - =) + permission (r w x)
chmod u+x script.sh        # give owner execute
chmod g-w file             # remove group write
chmod o=r file             # others read-only
chmod a+r file             # everyone read
chmod -R 755 folder/       # recursive
```

### Making a script executable

```bash
echo -e '#!/bin/bash\necho Hello' > hello.sh
./hello.sh                 # ❌ Permission denied
chmod +x hello.sh
./hello.sh                 # ✅ Hello
```

```mermaid
flowchart TD
    A[Run ./script.sh] --> B{x bit set?}
    B -- No --> C[Permission denied] --> D[chmod +x script.sh] --> A
    B -- Yes --> E[Runs ✅]
```

---

## 👑 Ownership: `chown` & `chgrp`

```bash
sudo chown jethalal file.txt            # change owner
sudo chgrp devops file.txt              # change group
sudo chown jethalal:devops file.txt     # both
sudo chown -R ubuntu:ubuntu /var/www    # recursive
```

```
chown = WHO owns it       (user)
chgrp = WHICH group       (team)
chmod = WHAT they can do  (permissions)
```

## 🎭 `umask` — default permissions for new files

```bash
umask          # 0002 (typical)
# files:       666 - 002 = 664  (rw-rw-r--)
# directories: 777 - 002 = 775  (rwxrwxr-x)
umask 022      # files 644, dirs 755
```

> Files never get `x` by default (base 666); directories base is 777.

---

## ✅ How Linux decides access

```mermaid
flowchart TD
    A[User accesses file] --> B{Is user the owner?}
    B -- Yes --> O[Apply OWNER bits]
    B -- No --> C{In file's group?}
    C -- Yes --> G[Apply GROUP bits]
    C -- No --> X[Apply OTHERS bits]
```

(Root bypasses these checks.)

---

## 🧪 Mini Lab

```bash
mkdir ~/perm-lab && cd ~/perm-lab
echo "salary data" > salary.txt
chmod 600 salary.txt && ls -l salary.txt
sudo useradd -m spy && sudo passwd spy
su spy
cat /home/ubuntu/perm-lab/salary.txt   # ❌ denied
exit
chmod 644 salary.txt
```

## ❓ Recall Questions

<details><summary>1. Values of r, w, x?</summary>4, 2, 1.</details>
<details><summary>2. What is 754?</summary>Owner rwx, group r-x, others r--.</details>
<details><summary>3. chmod number for SSH key?</summary>400 (or 600).</details>
<details><summary>4. chown vs chgrp vs chmod?</summary>Owner / group / permissions.</details>
<details><summary>5. umask 002 gives what for new files?</summary>664.</details>
<details><summary>6. What does x mean on a directory?</summary>Permission to enter (cd) it.</details>

[⬅ Module 3](../03-users-and-groups/README.md) · [Roadmap](../../README.md) · [Next: Module 5 ➡](../05-compression-and-archiving/README.md)
