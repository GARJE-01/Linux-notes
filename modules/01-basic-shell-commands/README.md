# Module 1 — Basic Shell Commands 🛠️

[⬅ Module 0](../00-fundamentals/README.md) · [Roadmap](../../README.md) · [Next: Module 2 ➡](../02-system-commands-and-packages/README.md)

**You will learn:** navigate the filesystem, create/copy/move/delete files, read files and logs, redirect output, use links, and edit with vim.

---

## 🧭 Command Map

```mermaid
mindmap
  root((Basic Shell))
    Navigate
      pwd
      cd
      ls
    Create
      mkdir
      touch
      echo
    Remove
      rm
      rmdir
    Copy/Move
      cp
      mv
      ln
    View
      cat
      head
      tail
      less
      more
      zcat
    Process text
      wc
      cut
      sort
      tee
      diff
    Edit
      vi/vim
```

---

## 📍 Navigation

### `date`
```bash
date        # current date/time
```

### `pwd` — **P**rint **W**orking **D**irectory
```bash
pwd         # /home/ubuntu/devops
```

### `ls` — list contents
```bash
ls          # basic
ls -l       # long format: permissions, owner, size, date
ls -a       # include hidden (dot) files
ls -la      # both (most used)
ls -lh      # human-readable sizes
```
```
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 15 09:00 devops
│                                            └── name
└── d = directory, - = file, l = link
```

### `cd` — change directory
```bash
cd devops           # go into
cd ..               # up one level
cd ../..            # up two levels
cd /                # root
cd ~   (or cd)      # home
cd -                # previous directory
cd /home/ubuntu/devops   # absolute path
```
```
/
└── home
    └── ubuntu
        └── devops   ← you are here
cd ..   → /home/ubuntu
cd ../..→ /home
```

> **Absolute path** starts with `/`. **Relative path** starts from where you are.

---

## 📝 Create & Delete

```bash
mkdir devops            # make folder
mkdir -p a/b/c          # nested folders
touch notes.txt         # empty file (or update timestamp)
touch a.txt b.txt       # multiple files

rm file.txt             # delete file
rm -r folder/           # delete folder + contents
rm -rf folder/          # force, no prompts
rmdir empty_folder      # only empty directories
```

> ⚠️ **No recycle bin!** `rm` is permanent. Never run `rm -rf /` or `rm -rf *` without checking `pwd`.

| Want to delete | Use |
|---|---|
| a file | `rm` |
| an empty folder | `rmdir` |
| a folder with contents | `rm -r` |

---

## 📖 Reading & Writing

```bash
echo "Hello DevOps"          # print text
echo "Hello" > file.txt      # OVERWRITE file
echo "World" >> file.txt     # APPEND to file
cat file.txt                 # print file
cat a.txt b.txt              # concatenate
```

```mermaid
flowchart LR
    E[echo 'Hi'] -->|>| O[(file.txt<br/>overwritten)]
    E2[echo 'Hi'] -->|>>| A[(file.txt<br/>appended)]
```

> `>` one arrow = overwrite (destructive). `>>` two arrows = append.

### Viewing toolkit

| Command | Does |
|---|---|
| `cat` | whole file |
| `head` / `head -n 5` | first 10 / 5 lines |
| `tail` / `tail -n 5` | last 10 / 5 lines |
| `tail -f file` | **live follow** (logs!) |
| `less` | scroll up/down, `q` to quit |
| `more` | scroll forward only |
| `zcat file.gz` | read compressed file |

```bash
tail -f /var/log/syslog     # watch logs live, Ctrl+C to stop
```

> 🕵️ **Real scenario:** app crashing at 2 AM → SSH in → `tail -f /var/log/app.log` → watch errors appear in real time.

---

## 📋 Copy, Move, Rename

```bash
cp file.txt backup/          # copy file
cp -r project/ backup/       # copy folder
mv file.txt documents/       # move
mv old.txt new.txt           # rename
```

```
cp: source ──copy──► dest   (both exist)
mv: source ──move──► dest   (only dest exists)
```

---

## 🔗 Hard Links vs Soft Links  🎯 *very common interview question*

```mermaid
flowchart LR
    subgraph Soft link
    S[soft_link] -->|points to path| F1[original.txt] --> D1[(data)]
    end
    subgraph Hard link
    H[hard_link] --> D2[(data / inode)]
    F2[original.txt] --> D2
    end
```

```bash
ln -s original.txt soft_link.txt     # soft
ln original.txt hard_link.txt        # hard

echo "secret" > original.txt
ln -s original.txt soft.txt
ln original.txt hard.txt
rm original.txt
cat soft.txt     # ❌ No such file (broken)
cat hard.txt     # ✅ secret
ls -li           # compare inode numbers
```

| | Soft link | Hard link |
|---|---|---|
| Command | `ln -s` | `ln` |
| Original deleted | breaks | still works |
| Points to | a path | the inode (data) |
| Across filesystems | ✅ | ❌ |
| Works on directories | ✅ | ❌ |

---

## ✂️ Text Utilities

```bash
wc notes.txt                         # lines words bytes
wc -l notes.txt                      # lines only
echo "Hello World" | cut -b 1-5      # Hello
cut -d',' -f2 data.csv               # 2nd CSV field
echo "log" | tee logfile.txt         # screen AND file
sort names.txt                       # alphabetical
sort -n numbers.txt                  # numeric
sort -r names.txt                    # reverse
diff file1.txt file2.txt             # no output = identical
```

`tee` is named after a plumbing **T-junction** — output splits two ways.

---

## ✍️ vim Survival Guide

```mermaid
stateDiagram-v2
    [*] --> Normal: vim file
    Normal --> Insert: press i
    Insert --> Normal: press ESC
    Normal --> Saved: :wq (save+quit)
    Normal --> Quit: :q! (no save)
```

| Keys | Action |
|---|---|
| `i` | insert mode |
| `ESC` | normal mode |
| `:w` | save |
| `:wq` | save + quit |
| `:q!` | quit without saving |
| `dd` | delete line |
| `/word` | search |
| `u` | undo |

---

## 🧪 Mini Lab

```bash
mkdir -p ~/lab1/{docs,backup}
cd ~/lab1
echo "line one" > docs/a.txt
echo "line two" >> docs/a.txt
cp docs/a.txt backup/
ln -s docs/a.txt shortcut.txt
ls -la
cat shortcut.txt
wc -l docs/a.txt
mv backup/a.txt backup/a_old.txt
rm -r backup
```

## ❓ Recall Questions

<details><summary>1. Difference between &gt; and &gt;&gt;?</summary>&gt; overwrites, &gt;&gt; appends.</details>
<details><summary>2. rm vs rmdir vs rm -r?</summary>Files / empty dirs / dirs with contents.</details>
<details><summary>3. cp vs mv?</summary>cp keeps source; mv removes it (also renames).</details>
<details><summary>4. Hard vs soft link?</summary>Hard survives deleting original; soft breaks.</details>
<details><summary>5. Which command follows a log live?</summary>tail -f</details>
<details><summary>6. Exit vim without saving?</summary>ESC then :q!</details>

[⬅ Module 0](../00-fundamentals/README.md) · [Roadmap](../../README.md) · [Next: Module 2 ➡](../02-system-commands-and-packages/README.md)
