# Module 9 — Text Processing: grep, sed, awk 🔬

[⬅ Module 8](../08-networking/README.md) · [Roadmap](../../README.md) · [Next: Module 10 ➡](../10-storage-and-lvm/README.md)

**You will learn:** search, edit and analyse text/logs from the command line, and chain commands with pipes.

---

## 🎯 Choosing the Right Tool

```mermaid
flowchart TD
    Q{What do you need?} -->|Find lines containing X| G[grep]
    Q -->|Replace / edit text| S[sed]
    Q -->|Pick columns, count, math| A[awk]
```

| | `grep` | `sed` | `awk` |
|---|---|---|---|
| Meaning | **G**lobal **R**egular **E**xpression **P**rint | **S**tream **Ed**itor | named after Aho, Weinberger, Kernighan |
| Works | line matching | line by line | column by column |
| Best for | search & count | find/replace, editing | extraction, reports |

## 📄 Sample file used below — `app.log`

```
2024-12-15 08:53:01 INFO  User logged in from 192.168.1.5
2024-12-15 08:53:15 ERROR Database connection timeout
2024-12-15 08:53:22 INFO  Request processed successfully
2024-12-15 08:54:01 TRACE Memory usage: 45%
```
Fields for awk: `$1`=date `$2`=time `$3`=level `$4...`=message.

---

## 🔎 grep — the search king

```bash
grep "ERROR" app.log          # lines containing ERROR
grep -i "error" app.log       # case-insensitive
grep -c "INFO" app.log        # count → 2
grep -n "INFO" app.log        # with line numbers
grep -v "INFO" app.log        # everything EXCEPT INFO
grep -r "TODO" ./src/         # recursive in folder
grep -w "INFO" app.log        # whole word
grep -A 2 "ERROR" app.log     # + 2 lines After
grep -B 2 "ERROR" app.log     # + 2 lines Before
grep -E "ERROR|WARN" app.log  # either (extended regex)
grep -l "ERROR" *.log         # only file names
```

| Flag | Meaning |
|---|---|
| `-i` | ignore case |
| `-c` | count |
| `-n` | line numbers |
| `-v` | invert |
| `-r` | recursive |
| `-E` | extended regex |
| `-A/-B/-C` | context lines |

## ✂️ sed — stream editor

```bash
sed -n '/INFO/p' app.log                   # print matches only
sed 's/INFO/LOG/g' app.log                 # replace (s=substitute, g=global)
sed '1,15 s/INFO/LOG/g' app.log            # only lines 1-15
sed -n '/ERROR/=' app.log                  # line numbers of matches → 2
sed -n -e '/ERROR/=' -e '/ERROR/p' app.log # number + content
sed -n '1,10p;10q' app.log                 # first 10 lines then QUIT (fast)
sed '/TRACE/d' app.log                     # delete lines
sed -i 's/old/new/g' file.txt              # edit file IN PLACE ⚠️
sed -i.bak 's/old/new/g' file.txt          # in place + backup
```

```mermaid
flowchart LR
    I[input line] --> M{matches pattern?} -->|yes| E[apply edit] --> O[output]
    M -->|no| O
```

> Syntax: `s/OLD/NEW/FLAGS` — `s` substitute, `g` all occurrences per line.

## 🧮 awk — column powerhouse

```bash
awk '{print $1}' app.log                 # dates
awk '{print $1, $2}' app.log             # date + time
awk '{print $1, $2, $3}' app.log         # date time level
awk '/INFO/ {print $0}' app.log          # INFO lines
awk '/INFO/ {print $0}' app.log > only_info.txt
awk '/INFO/{c++} END{print "INFO count:", c}' app.log
awk '/192.168.1.5/{c++} END{print c}' app.log
awk '{if ($2 >= "08:53:00" && $2 <= "08:53:59") print $0}' app.log   # time range
awk '{if (NR >= 2 && NR <= 10) print NR, $0}' app.log                # rows 2-10 with numbers
awk -F',' '{print $2}' data.csv          # custom delimiter
awk '{sum+=$3} END{print sum}' nums.txt  # sum a column
```

| Variable | Meaning |
|---|---|
| `$1, $2…` | column 1, 2… |
| `$0` | entire line |
| `NR` | current row number |
| `NF` | number of fields in row |
| `FS` / `-F` | field separator |

```
awk 'PATTERN { ACTION }' file
BEGIN{...}  → before reading     END{...} → after last line
```

---

## 🔗 Pipes `|` — chain commands

```mermaid
flowchart LR
    A[ps aux] -->|stdout| B[grep ubuntu] -->|stdout| C["awk print col 2"] --> D[PIDs]
```

```bash
ps aux | grep ubuntu | awk '{print $2}'             # PIDs of ubuntu's processes
ps aux | grep nginx | grep -v grep | wc -l          # count nginx processes
ps aux | sort -nrk 4 | head -5                      # top 5 memory hogs
```

### Real log-analysis recipes

```bash
# error count
grep -c "ERROR" app.log

# most frequent IPs in an access log
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head

# count by log level
awk '{print $3}' app.log | sort | uniq -c

# errors in last lines, live
tail -f app.log | grep --line-buffered ERROR

# replace config value across files
grep -rl "oldhost" /etc/myapp | xargs sed -i 's/oldhost/newhost/g'
```

### Redirection recap

| Symbol | Meaning |
|---|---|
| `>` | stdout to file (overwrite) |
| `>>` | stdout to file (append) |
| `2>` | stderr to file |
| `2>&1` | stderr into stdout |
| `\|` | pipe stdout to next command |

---

## 🧪 Mini Lab

Create `app.log` above, then:

```bash
grep -c INFO app.log
sed 's/INFO/LOG/g' app.log
awk '{print $3}' app.log | sort | uniq -c
awk '/ERROR/ {print $1, $2, $4, $5}' app.log
sed -n '/ERROR/=' app.log
```

## ❓ Recall Questions

<details><summary>1. grep vs sed vs awk?</summary>Search / edit / column processing.</details>
<details><summary>2. Count lines matching INFO?</summary>grep -c INFO file.</details>
<details><summary>3. Replace all old with new?</summary>sed 's/old/new/g' file.</details>
<details><summary>4. What is NR in awk?</summary>Current line (row) number.</details>
<details><summary>5. Print 3rd column?</summary>awk '{print $3}' file.</details>
<details><summary>6. Find the 5 biggest memory processes?</summary>ps aux | sort -nrk 4 | head -5.</details>

[⬅ Module 8](../08-networking/README.md) · [Roadmap](../../README.md) · [Next: Module 10 ➡](../10-storage-and-lvm/README.md)
