# Module 5 — Compression & Archiving 📦

[⬅ Module 4](../04-file-permissions/README.md) · [Roadmap](../../README.md) · [Next: Module 6 ➡](../06-remote-access-and-file-transfer/README.md)

**You will learn:** zip/unzip, gzip/gunzip, and `tar` for DevOps backups.

---

## 🧠 Archive vs Compress

```mermaid
flowchart LR
    F[Many files] -->|tar: ARCHIVE<br/>bundle into one| T[project.tar]
    T -->|gzip: COMPRESS<br/>shrink| G[project.tar.gz]
```

- **Archive** = bundle many files into one (no size reduction) → `tar`
- **Compress** = reduce size → `gzip`, `zip`
- `.tar.gz` / `.tgz` = both

| Tool | Extension | Best for |
|---|---|---|
| zip / unzip | `.zip` | sharing across OSes |
| gzip / gunzip | `.gz` | single file |
| tar + gzip | `.tar.gz` | folders, backups, DevOps |

---

## 🤐 zip / unzip

```bash
sudo apt install zip unzip -y
zip -r project.zip project/          # compress folder
unzip project.zip                    # extract
unzip project.zip -d /tmp/out        # extract to folder
unzip -l project.zip                 # list contents
```

## 🗜️ gzip / gunzip

```bash
gzip large_log.txt                   # → large_log.txt.gz (original REMOVED)
gunzip large_log.txt.gz              # → large_log.txt
gzip -k file.txt                     # keep original
zcat large_log.txt.gz | head         # read without extracting
```

## 🏆 tar

| Flag | Meaning |
|---|---|
| `c` | **c**reate |
| `x` | e**x**tract |
| `v` | **v**erbose |
| `z` | g**z**ip |
| `f` | **f**ilename (put last!) |
| `t` | list contents |
| `-C` | target directory |

```bash
tar -cvzf project.tar.gz project/          # create
tar -xvzf project.tar.gz                   # extract
tar -xvzf project.tar.gz -C /destination/  # extract elsewhere
tar -tvzf project.tar.gz                   # list without extracting
```

> 🧠 **Compress = `-cvzf`** (Create Verbose Zip File) · **Extract = `-xvzf`**

### Real-life backup flow

```mermaid
flowchart LR
    A["/var/www/"] -->|"tar -cvzf"| B["backup.tar.gz"] -->|"scp / rsync"| C["Remote server"]
```

```bash
tar -cvzf backup-$(date +%F).tar.gz /var/www/
```

---

## 🧪 Mini Lab

```bash
mkdir -p lab/data && echo hi > lab/data/a.txt
tar -cvzf lab.tar.gz lab/
ls -lh lab.tar.gz
rm -r lab
tar -xvzf lab.tar.gz
cat lab/data/a.txt
```

## ❓ Recall Questions

<details><summary>1. Archive vs compress?</summary>Archive bundles files; compress shrinks size.</details>
<details><summary>2. Create and extract a tar.gz?</summary>tar -cvzf / tar -xvzf.</details>
<details><summary>3. Does gzip keep the original?</summary>No (use -k to keep).</details>
<details><summary>4. View a .gz without extracting?</summary>zcat.</details>

[⬅ Module 4](../04-file-permissions/README.md) · [Roadmap](../../README.md) · [Next: Module 6 ➡](../06-remote-access-and-file-transfer/README.md)
