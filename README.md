<h1 align="center">🐧 Linux For DevOps Notes</h1>

<p align="center"><b>A hands-on revision guide covering 11 modules — from Linux fundamentals to LVM storage.</b></p>

<p align="center">
  <img src="https://img.shields.io/github/stars/GARJE-01/Linux-notes?style=for-the-badge&label=STARS&labelColor=555555&color=007ec6" alt="Stars">
  <img src="https://img.shields.io/github/last-commit/GARJE-01/Linux-notes?style=for-the-badge&label=LAST%20COMMIT&labelColor=555555&color=4c1" alt="Last commit">
  <img src="https://img.shields.io/github/repo-size/GARJE-01/Linux-notes?style=for-the-badge&label=REPO%20SIZE&labelColor=555555&color=007ec6" alt="Repo size">
</p>

<p align="center"><i>Command explanations • Diagrams & flowcharts • Real-world examples • Mini labs • Interview questions</i></p>

---

> **Personal study notes** based on the **"Linux For DevOps In One Shot"** course by **Train With Shubham**.
> These are my own structured notes, written for active revision, interview prep and real-world reference. I added extra diagrams, examples, practice labs and interview questions to help me understand and remember the topics.
>
> 📌 *This is not an official course repository. All credit for the original teaching goes to the course author.*

Learn in order (Module 0 → 10), then use the **cheatsheets** and **interview bank** for revision.

![Modules](https://img.shields.io/badge/modules-11-blue) ![Level](https://img.shields.io/badge/level-beginner%20→%20intermediate-green) ![Platform](https://img.shields.io/badge/platform-Ubuntu%20%7C%20AWS%20EC2-orange) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🗺️ The Roadmap

```mermaid
flowchart LR
    A[0 Fundamentals] --> B[1 Basic Shell]
    B --> C[2 System & Packages]
    C --> D[3 Users & Groups]
    D --> E[4 Permissions]
    E --> F[5 Compression]
    F --> G[6 SSH / SCP / rsync]
    G --> H[7 Monitoring]
    H --> I[8 Networking]
    I --> J[9 awk / sed / grep]
    J --> K[10 Storage & LVM]
    K --> L((🎯 Job-ready))
```

| Stage | Modules | You will be able to... |
|---|---|---|
| 🟢 **Foundation** | 0, 1, 2 | Understand how Linux works and move around confidently |
| 🟡 **Administration** | 3, 4, 5, 6 | Manage users, secure files, transfer data to servers |
| 🟠 **Operations** | 7, 8, 9 | Monitor, debug and analyse logs in production |
| 🔴 **Advanced** | 10 | Manage storage dynamically with LVM on AWS |

---

## 📚 Modules

| # | Module | Key topics | Time |
|---|---|---|---|
| 0 | [Fundamentals](./modules/00-fundamentals/README.md) | Internet, client/server, kernel, shell, filesystem, EC2 setup | 2 h |
| 1 | [Basic Shell Commands](./modules/01-basic-shell-commands/README.md) | ls, cd, cp, mv, rm, cat, tail -f, links, vim | 3 h |
| 2 | [System Commands & Packages](./modules/02-system-commands-and-packages/README.md) | uname, who, sudo, apt, shutdown | 1.5 h |
| 3 | [Users & Groups](./modules/03-users-and-groups/README.md) | useradd, passwd, groupadd, gpasswd | 1.5 h |
| 4 | [File Permissions](./modules/04-file-permissions/README.md) | rwx, octal, chmod, chown, umask | 2 h |
| 5 | [Compression & Archiving](./modules/05-compression-and-archiving/README.md) | zip, gzip, tar | 1 h |
| 6 | [Remote Access & Transfer](./modules/06-remote-access-and-file-transfer/README.md) | ssh keys, scp, rsync | 1.5 h |
| 7 | [Monitoring](./modules/07-monitoring/README.md) | df, du, ps, top, kill, free, vmstat | 2 h |
| 8 | [Networking](./modules/08-networking/README.md) | ping, netstat, dig, curl, nmap, iptables | 3 h |
| 9 | [Text Processing](./modules/09-text-processing/README.md) | grep, sed, awk, pipes | 3 h |
| 10 | [Storage & LVM](./modules/10-storage-and-lvm/README.md) | EBS, lsblk, PV/VG/LV, lvextend | 2.5 h |

## 🧰 Revision Material

| Resource | Purpose |
|---|---|
| [Master Command Index](./cheatsheets/command-index.md) | All commands, A→Z, by category |
| [Interview Question Bank](./cheatsheets/interview-questions.md) | Q&A for quick-fire revision |
| [Practice Labs](./cheatsheets/practice-labs.md) | Hands-on exercises, module by module |

---

## 🧠 How to Study (Recall Method)

```mermaid
flowchart TD
    R[Read module README] --> T[Type every command yourself]
    T --> L[Do the Mini Lab]
    L --> Q[Answer the Recall Questions without looking]
    Q --> S{Score ≥ 80%?}
    S -- No --> R
    S -- Yes --> N[Next module]
    N --> W[Weekly: review cheatsheets]
```

1. **Don't copy-paste** commands — typing builds muscle memory.
2. Use a free **AWS EC2 t2.micro (Ubuntu)** or a local VM. See [Module 0](./modules/00-fundamentals/README.md#-setting-up-an-aws-ec2-instance).
3. Every module ends with **Recall Questions** — cover the answers and test yourself.
4. Revisit with spaced repetition: **Day 1 → Day 3 → Day 7 → Day 21**.

---

## 📁 Repository Structure

```
Linux-notes/
├── README.md                      ← you are here
├── LICENSE
├── modules/
│   ├── 00-fundamentals/README.md
│   ├── 01-basic-shell-commands/README.md
│   ├── 02-system-commands-and-packages/README.md
│   ├── 03-users-and-groups/README.md
│   ├── 04-file-permissions/README.md
│   ├── 05-compression-and-archiving/README.md
│   ├── 06-remote-access-and-file-transfer/README.md
│   ├── 07-monitoring/README.md
│   ├── 08-networking/README.md
│   ├── 09-text-processing/README.md
│   └── 10-storage-and-lvm/README.md
└── cheatsheets/
    ├── command-index.md
    ├── interview-questions.md
    └── practice-labs.md
```

> *"Bleed more in practice, so you sweat less in war."* — Train With Shubham 💪

## 📄 License

Released under the [MIT License](./LICENSE). These are personal notes based on the "Linux For DevOps In One Shot" course by Train With Shubham; all credit for the original teaching goes to the author.

⭐ If these notes help you, star the repo!
