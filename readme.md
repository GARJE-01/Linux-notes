# 🐧 Linux For DevOps — The Ultimate Guide

> **Source:** *"Linux For DevOps In One Shot"* — Train With Shubham
> Organized chronologically (Day 1 → Day 4), every command, flag & concept explained for **deep learning** and **quick revision**.

---

## 📑 Table of Contents

| # | Module | Topics |
|---|--------|--------|
| 0 | [Fundamentals](#module-0--fundamentals) | Internet, Servers, OS, Linux Architecture |
| 1 | [Basic Shell Commands](#module-1--basic-shell-commands) | File & Directory Operations |
| 2 | [System Commands](#module-2--system-level-commands--package-management) | Identity, Packages, Shutdown |
| 3 | [User & Group Management](#module-3--user--group-management) | Users, Groups, Passwords |
| 4 | [File Permissions](#module-4--file-permissions) | The Permission Matrix |
| 5 | [Compression & Archiving](#module-5--compression--archiving) | zip, gzip, tar |
| 6 | [Remote Access & File Transfer](#module-6--remote-access--file-transfer) | SSH, SCP, rsync |
| 7 | [Monitoring](#module-7--disk-process--resource-monitoring) | Disk, Process, Memory |
| 8 | [Networking](#module-8--networking-commands) | ping, netstat, traceroute, curl… |
| 9 | [Text Processing](#module-9--text-processing-powerhouses-awk-sed-grep) | awk, sed, grep |
| 10 | [Storage & LVM](#module-10--storage-management-ebs-block-storage-and-lvm) | EBS, Volumes, LVM |
| 🏁 | [Master Command Index](#-master-command-index) | All 80+ commands |
| 🎯 | [Interview Quick-Fire](#-key-conceptual-summaries-for-quick-interview-revision) | Top 14 concepts |

---

## MODULE 0 — Fundamentals
*Internet · Servers · Operating Systems · Linux Architecture*

---

### 0.1 🌐 How the Internet Works

```
  🏠 Your Device                                          🏢 Data Center
  ┌──────────┐     ISP (Airtel/Jio)    ┌──────────────┐
  │  📱 💻   │ ◄══════════════════════► │  🖥️ 🖥️ 🖥️  │
  │  Client   │    Undersea Fiber       │  Servers     │
  └──────────┘    Optic Cables 🌊      └──────────────┘
```

- The world is connected through **undersea fiber-optic cables** (not satellites! 🛰️❌)
  - *Why?* Satellite round-trip = massive latency; fiber = speed of light through glass
  - Companies laying cables: **AT&T**, **Jio**, **Reliance**, etc.
- **Data Centers** = massive facilities storing & transmitting data
- **ISP (Internet Service Provider)** = the company charging you for access (your "data pack")

### 0.2 🖥️ Server vs Client

> **💡 One-Liner:** Server **serves** information • Client **requests** information

```
  ┌─────────────────────────────────────────────────────┐
  │                    🖥️ SERVER TYPES                   │
  ├──────────────┬──────────────────────────────────────┤
  │ Email Server │ Serves emails (Gmail backend)        │
  │ File Server  │ Stores/serves files (Google Drive)   │
  │ DB Server    │ Stores/serves database records       │
  │ App Server   │ Runs apps (youtube.com, facebook.com)│
  │ Web Server   │ Serves static content (HTML, images) │
  └──────────────┴──────────────────────────────────────┘
```

**🎯 Classic Interview Question:** *"Difference between Server and Client?"*
> Server **serves** information; Client **requests** information. That's it!

#### What happens when you type `youtube.com`?

```
  You type youtube.com
        │
        ▼
  ① ISP checks your internet access ✅
        │
        ▼
  ② "youtube.com" is a Domain name
        │
        ▼
  ③ DNS Server resolves domain ──► IP Address (e.g. 142.250.190.46)
        │
        ▼
  ④ Request reaches YouTube's Application Server
        │
        ▼
  ⑤ Server sends back the webpage 🎬
```

#### Web Server vs Application Server

| | Web Server | Application Server |
|---|---|---|
| **Serves** | Mostly **static** data (HTML, images) | Mostly **dynamic** data (logic-driven) |
| **Example** | **NGINX**, Apache | **Django**, **Node.js**, Spring Boot |
| **Think of it as** | A librarian handing you a book | A chef cooking your custom order |

### 0.3 📱 Types of Applications

| Type | Needs Internet? | Example | Dependencies |
|---|---|---|---|
| **Standalone** | ❌ No | Airport feedback kiosk, offline games | Almost none |
| **Web Application** | ✅ Yes | Instagram, YouTube | DB, email, cache, app servers |

> **🔧 DevOps Tip:** Always know which type you're working with — standalone apps need far fewer integrations!

### 0.4 🛠️ Application Support & Maintenance

All apps run on an **Operating System**. "Application Support & Maintenance" = making sure apps:
- ✅ Run properly
- ✅ Don't crash
- ✅ Have healthy connections to dependent services

> **Real-world example:** Email server connection breaks → emails stop sending → users complain → **you** get the alert at 3 AM 😅

### 0.5 🐧 What is Linux?

```
  ╔══════════════════════════════════════════════════════╗
  ║  📊 Fun Fact:                                        ║
  ║  • 90% of people USE Windows on their laptops        ║
  ║  • 90% of REAL-WORLD APPS run on Linux servers       ║
  ║                                                      ║
  ║  If you want a DevOps career, Linux isn't             ║
  ║  optional — it's ESSENTIAL! 🔥                       ║
  ╚══════════════════════════════════════════════════════╝
```

- **Created in 1991** by **Linus Torvalds** 🇫🇮
- **Key Superpowers:**

| Feature | Linux | Windows |
|---|---|---|
| Antivirus needed? | ❌ No | ✅ Yes |
| True multitasking? | ✅ Yes | Partial |
| Security | 🔒 Top-notch | 🔓 More vulnerable |
| Open Source | ✅ Free & community-driven | ❌ Paid/Commercial |
| Forced updates | ❌ Never | 😡 "Windows is updating…" |

### 0.6 🚀 Ways to Run Linux

```
  ┌─ Option 1: Dual Boot / Direct Install (advanced)
  │
  ├─ Option 2: Virtual Machine inside Windows
  │    └─ Tools: VirtualBox, WSL, VMware
  │
  ├─ Option 3: ☁️ Cloud VM (RECOMMENDED for learning!)
  │    └─ AWS EC2, Azure VM, GCP Compute Engine
  │
  └─ Option 4: Vagrant (by HashiCorp)
       └─ Programmatic VM management
```

**Remote Access Tools:** SSH, RDP, AnyDesk — because troubleshooting at 3 AM happens from your couch 🛋️

### 0.7 🧠 Kernel, Shell, Bootloader — Linux's Brain

#### The Three Pillars

```
  ┌───────────────────────────────────────────────────┐
  │  🧠 KERNEL                                        │
  │  "The Heart of the OS"                            │
  │  • Core program that runs EVERYTHING              │
  │  • Named "Linux" (Linus + Unix = Linux)           │
  │  • Written in C                                   │
  ├───────────────────────────────────────────────────┤
  │  🐚 SHELL                                         │
  │  "The Translator"                                 │
  │  • You type commands → Shell tells the Kernel     │
  │  • Gateway between YOU and the KERNEL             │
  │  • Examples: bash, zsh, fish                      │
  ├───────────────────────────────────────────────────┤
  │  🔌 BOOTLOADER                                    │
  │  "The Alarm Clock"                                │
  │  • FIRST process that runs on power-on            │
  │  • Wakes up all other OS processes                │
  │  • Most common: GRUB (GRand Unified Bootloader)   │
  └───────────────────────────────────────────────────┘
```

> **🎯 Interview Q:** *"Name a Linux bootloader"* → **GRUB** ✅

### 0.8 🏗️ Linux System Architecture

```
  ╭────────────────────────────────────╮
  │        🖥️ Applications            │  ← Terminal, Firefox, VS Code
  │            (You interact here)     │
  ╰──────────────┬─────────────────────╯
                 │ talks to
  ╭──────────────▼─────────────────────╮
  │          🐚 Shell                  │  ← Translates your commands
  ╰──────────────┬─────────────────────╯
                 │ talks to
  ╭──────────────▼─────────────────────╮
  │         🧠 Kernel                  │  ← The brain / OS core
  ╰──────────────┬─────────────────────╯
                 │ controls
  ╭──────────────▼─────────────────────╮
  │        ⚙️ Hardware                 │  ← CPU, RAM, Disk, Camera
  ╰────────────────────────────────────╯

  Flow: App → Shell → Kernel → Hardware
  Example: Turn camera ON → App tells Shell → Shell tells Kernel → Kernel activates camera hardware
```

### 0.9 🔍 Hardware Info Commands (Quick Peek)

| Command | What it Shows | Example Output |
|---|---|---|
| `free -h` | 🧠 **RAM usage** | `total: 1.0G  used: 174M  free: 430M` |
| `df -h` | 💾 **Disk/storage usage** | `Size: 8G  Used: 1.7G  Avail: 6G` |
| `top` | ⚡ **CPU & running processes** | Live updating process list |

### 0.10 📂 The Root Filesystem — "Everything starts from `/`"

```
  /  (ROOT — The Big Bang of Linux 💥)
  │
  ├── 🏠 /home      ← User home directories (/home/mayur, /home/ubuntu)
  ├── 👤 /root      ← Superuser's home (PROTECTED 🔒 — need sudo!)
  ├── ⚙️ /bin       ← Essential binaries (ls, cp, mv, cat…)
  ├── 📦 /usr       ← User programs & binaries
  ├── 🔧 /etc       ← System configuration files (the "settings" folder)
  ├── 📊 /var       ← Variable data (logs live here! → /var/log)
  ├── 🔌 /dev       ← Device files
  ├── 💻 /proc      ← Process information (virtual filesystem)
  ├── 🗂️ /tmp       ← Temporary files
  └── 📚 /lib       ← Shared libraries
```

> **💡 Mnemonic:** Linux organizes everything by **purpose** — logs always go to `/var/log`, configs to `/etc`, binaries to `/bin`

### 0.11 ⚡ Process Concepts

| State | Symbol | What's Happening | Real-Life Analogy |
|---|---|---|---|
| **Running** | R | Actively executing | 🏃 Sprinting |
| **Sleeping** | S | Idle, waiting for work | 😴 Napping on the couch |
| **Stopped** | T | Explicitly paused | ⏸️ Paused video |
| **Zombie** | Z | Finished but entry still in table | 🧟 Dead but ID card still active |
| **Killed** | - | Terminated | ☠️ Gone forever |

> **📌 PID 1** is always the **first process** the bootloader launches — it's special!

### 0.12 ☁️ Setting Up an AWS EC2 Instance

<details>
<summary>📋 Click to expand: Step-by-step AWS EC2 Setup</summary>

1. Go to **aws.amazon.com** → Sign up (needs card + OTP)
2. Search for **EC2** (Elastic Compute Cloud)
3. Click **Launch Instance**
4. Name it (e.g., `linux-for-devops`)
5. **OS Image:** Ubuntu (Free Tier eligible ✅)
6. **Instance type:** `t2.micro` (Free Tier ✅)
7. **Key pair:** Create new → Download `.pem` file (🔑 KEEP THIS SAFE!)
8. Launch! → Click **Connect** → Browser terminal opens 🎉

</details>

> **✅ Good news:** All commands work identically on EC2, VirtualBox, Vagrant, or WSL!

---

## MODULE 1 — Basic Shell Commands
*File & Directory Operations — Your First Hands-On Block* 🛠️

---

### 1.1 `date` — What time is it?

```bash
$ date
Fri Dec 15 09:00:00 UTC 2024
```

> **Under the hood:** Shell asks Kernel → Kernel checks hardware clock → Shell displays on screen

### 1.2 `ls` — List directory contents

**The command you'll use 1000x a day.** 📂

```bash
$ ls              # Basic listing
$ ls -l           # Long format (permissions, owner, size, date)
$ ls -a           # Show ALL files (including hidden .dotfiles)
$ ls -la          # Both long + all (THE combo you'll use most!)
```

**Reading `ls -l` output:**
```
drwxrwxr-x  2  ubuntu  ubuntu  4096  Dec 15 09:00  devops
│                                                     │
└─ 'd' = directory                                    └─ name
   '-' = regular file
```

### 1.3 `mkdir` — Make a directory

```bash
$ mkdir devops          # Create folder "devops"
$ mkdir -p a/b/c        # Create nested folders (parents too!)
```

### 1.4 `pwd` — Where am I?

```bash
$ pwd
/home/ubuntu/devops     # "You are HERE 📍"
```

> **Mnemonic:** **P**rint **W**orking **D**irectory

### 1.5 `cd` — Navigate the filesystem

```bash
$ cd devops              # Go INTO a subfolder
$ cd ..                  # Go UP one level (parent directory)
$ cd ../..               # Go UP two levels
$ cd /                   # Jump to ROOT
$ cd ~                   # Jump to HOME directory
$ cd                     # Same as cd ~ (shortcut!)
$ cd /home/ubuntu/devops # Absolute path (go anywhere directly)
```

**🗺️ Navigation Example Walkthrough:**
```
   /                          ← cd /
   └── home/                  ← cd home
       └── ubuntu/            ← cd ubuntu
           └── devops/        ← cd devops  (YOU ARE HERE 📍)

   From devops:
     cd ..          → /home/ubuntu
     cd ../..       → /home
     cd /           → /  (root)
```

### 1.6 `touch` — Create an empty file

```bash
$ touch notes.txt       # Creates empty file (or updates timestamp if exists)
$ touch a.txt b.txt     # Create multiple files at once!
```

### 1.7 `rm` — Remove (DELETE!) files & folders

```bash
$ rm file.txt            # Delete a file
$ rm -r folder/          # Delete a folder AND everything inside
$ rm -rf folder/         # Force delete (no prompts, no mercy 💀)
```

> **⚠️ WARNING:** There is **NO Recycle Bin** in the terminal! `rm` = **permanently gone**. Double-check before you press Enter!

### 1.8 `rmdir` — Remove an empty directory

```bash
$ rmdir empty_folder     # Only works if folder is empty!
```

> **Quick Rule:** `rm` = files • `rmdir` = empty directories • `rm -r` = folders with stuff

### 1.9 `cat` — Display file contents

```bash
$ cat notes.txt          # Print entire file to screen
$ cat file1 file2        # Concatenate & display multiple files
```

> **Mnemonic:** **cat** = con**cat**enate and print

### 1.10 `echo` — Print text

```bash
$ echo "Hello DevOps World!"
Hello DevOps World!
```

### 1.11 Output Redirection `>` and `>>`

```bash
$ echo "Hello" > file.txt      # Write to file (OVERWRITES existing content!)
$ echo "World" >> file.txt     # APPEND to file (adds to the end)

$ cat file.txt
Hello
World
```

> **Memory trick:** `>` = one arrow = **overwrite** (destructive!) • `>>` = two arrows = **append** (safe!)

### 1.12–1.16 File Viewing Commands

```
  ┌──────────────────────────────────────────────────┐
  │           📄 FILE VIEWING TOOLKIT                 │
  ├──────────┬───────────────────────────────────────┤
  │ cat      │ Dump ENTIRE file to screen             │
  │ zcat     │ View compressed .gz file directly      │
  │ head     │ Show FIRST 10 lines (top of file)      │
  │ head -n5 │ Show first 5 lines                     │
  │ tail     │ Show LAST 10 lines (bottom of file)    │
  │ tail -n5 │ Show last 5 lines                      │
  │ tail -f  │ 🔴 LIVE FOLLOW a file (for logs!)      │
  │ less     │ Page through file (↑↓ navigation)      │
  │ more     │ Page through file (forward only)       │
  └──────────┴───────────────────────────────────────┘
```

**🔥 The most important one for DevOps — `tail -f`:**
```bash
$ tail -f /var/log/syslog     # Watch logs LIVE as they stream in!
                                # Press Ctrl+C to stop
```

> **Real-world scenario:** Your app is crashing at 2 AM. You SSH in and run `tail -f /var/log/app.log` to watch errors appear in real-time. This is how you debug in production. 🕵️

### 1.17 `cp` — Copy files/folders

```bash
$ cp file.txt backup/           # Copy file into backup/ folder
$ cp -r project/ backup/        # Copy entire folder (recursive!)
```

### 1.18 `mv` — Move OR Rename

```bash
$ mv file.txt documents/        # MOVE file (disappears from original location)
$ mv old_name.txt new_name.txt  # RENAME file (same location, new name)
```

**cp vs mv — Key Distinction:**
```
  cp: Source ──copy──► Destination    (BOTH exist after)
  mv: Source ──move──► Destination    (Only destination exists after)
```

### 1.19 `wc` — Word Count

```bash
$ wc notes.txt
  42  186  1024  notes.txt
  │    │     │
  │    │     └── bytes
  │    └── words
  └── lines
```

### 1.20 🔗 Hard Links vs Soft Links

> **🎯 VERY common interview question!**

**Analogy:** Think of Windows Desktop shortcuts 🖱️

```
  ┌─────────────────────────────────────────────────────────┐
  │                SOFT LINK (Symbolic Link)                 │
  │                                                         │
  │   📄 Original File ◄──────── 🔗 Soft Link               │
  │        │                         │                      │
  │        │   If original deleted:  │                      │
  │        ❌ DELETED                 💀 BREAKS! (dead link)  │
  │                                                         │
  │  Created with: ln -s source link_name                   │
  ├─────────────────────────────────────────────────────────┤
  │                    HARD LINK                            │
  │                                                         │
  │   📄 Original File ◄──────── 🔗 Hard Link               │
  │        │                         │                      │
  │        │   If original deleted:  │                      │
  │        ❌ DELETED                 ✅ STILL WORKS!         │
  │                    (same underlying data)               │
  │                                                         │
  │  Created with: ln source link_name                      │
  └─────────────────────────────────────────────────────────┘
```

**Commands:**
```bash
# Create a SOFT link
$ ln -s /path/to/original softlink_name
$ ls -l  # Shows: softlink_name -> /path/to/original (in blue with arrow →)

# Create a HARD link
$ ln /path/to/original hardlink_name
```

**Practical Example:**
```bash
$ echo "secret data" > original.txt

# Soft link
$ ln -s original.txt soft_link.txt
$ cat soft_link.txt   # → "secret data" ✅
$ rm original.txt
$ cat soft_link.txt   # → ERROR: No such file ❌ (broken!)

# Hard link
$ echo "secret data" > original.txt
$ ln original.txt hard_link.txt
$ cat hard_link.txt   # → "secret data" ✅
$ rm original.txt
$ cat hard_link.txt   # → "secret data" ✅ (still works!)
```

| | Soft Link | Hard Link |
|---|---|---|
| **Created with** | `ln -s source link` | `ln source link` |
| **Source deleted?** | Link **BREAKS** 💀 | Link **SURVIVES** ✅ |
| **Points to** | A path/location | The actual data (inode) |
| **Across filesystems?** | ✅ Yes | ❌ No |

### 1.21 `cut` — Extract portions of text

```bash
$ echo "Hello World" | cut -b 1-5    # → "Hello" (bytes 1-5)
$ cut -d',' -f2 data.csv             # → second field, comma-delimited
```

### 1.22 `tee` — Split output two ways

```bash
$ echo "log entry" | tee logfile.txt
# Output: prints "log entry" on screen AND writes to logfile.txt
```

> **Mnemonic:** Named after a plumbing **T-junction** — splits flow into two! 🔧

### 1.23 `sort` — Sort file lines

```bash
$ sort names.txt          # Alphabetical sort
$ sort -n numbers.txt     # Numeric sort
$ sort -r names.txt       # Reverse sort
```

### 1.24 `diff` — Compare two files

```bash
$ diff file1.txt file2.txt
# No output = files are IDENTICAL ✅
# Output shows exactly which lines differ
```

### 1.25 ✍️ `vi` / `vim` Editor — The Terminal's Notepad

```
  ╔═══════════════════════════════════════════════╗
  ║         VIM SURVIVAL GUIDE 🆘                 ║
  ╠═══════════════════════════════════════════════╣
  ║                                               ║
  ║   Open file:    vim filename.txt              ║
  ║                                               ║
  ║   Press  i   →  INSERT MODE (start typing)    ║
  ║   Press ESC  →  Back to NORMAL MODE           ║
  ║   Type :wq   →  💾 Save and Quit             ║
  ║   Type :q!   →  🚪 Quit WITHOUT saving       ║
  ║   Type :w    →  💾 Save (don't quit)          ║
  ║                                               ║
  ╚═══════════════════════════════════════════════╝
```

> **Pro tip:** `vim` = "**Vi IM**proved" — same as `vi` but with syntax highlighting and more features

---

## MODULE 2 — System-Level Commands & Package Management
*Day 2 — System identity, users, packages, shutdown/reboot* ⚙️

---

### 2.1–2.5 System Identity Commands

| Command | What it Does | Example Output |
|---|---|---|
| `uname` | Show OS/kernel name | `Linux` (or `Darwin` on Mac) |
| `uname -a` | Show ALL system info | Full kernel version, arch, etc. |
| `uptime` | System uptime + load | `up 5 days, 3 users, load: 0.5` |
| `who` | List ALL logged-in users | `ubuntu  pts/0  Dec 15 09:00` |
| `whoami` | YOUR username only | `ubuntu` |
| `which bash` | Where is bash installed? | `/usr/bin/bash` |
| `id` | Your UID, GID, groups | `uid=1000(ubuntu) gid=1000(ubuntu)` |

> **🎯 Interview Q:** *"Difference between `who` and `whoami`?"*
> - `who` → lists **ALL** logged-in users
> - `whoami` → shows only **YOUR** username

> **🔧 Real-world `which`:** Developer says "app needs Java 8" but it's running Java 7. Run `which java` to find which Java binary is active, then check its version!

### 2.6 🔐 `sudo` — The Superuser Power-Up

```
  ┌─────────────────────────────────────────────────┐
  │  🏠 The Linux System = A House                  │
  │                                                 │
  │  👤 ubuntu (you)    = A resident                │
  │  👤 jethalal        = Another resident          │
  │  👑 root            = "Papa" — SUPREME AUTHORITY │
  │                                                 │
  │  Regular residents can't enter Papa's room (/root)│
  │  but sudo lets you BORROW Papa's authority       │
  │  temporarily for one command!                   │
  └─────────────────────────────────────────────────┘
```

```bash
$ cd /root
# Permission denied! ❌

$ sudo cd /root
# Works! ✅ (borrowed root powers)

$ useradd newuser
# Permission denied! ❌

$ sudo useradd newuser
# Success! ✅
```

> **Full form:** **S**uper **U**ser **DO** — "Do this AS the superuser"

### 2.7–2.8 Shutdown & Reboot

```bash
$ sudo shutdown          # Power OFF (needs sudo!)
$ sudo shutdown -h now   # Power OFF immediately
$ sudo reboot            # Restart the system
```

> **⚠️ EC2 Note:** After stop/restart, your **public IP may change!** Always copy the fresh SSH command from the AWS console.

### 2.9 📦 Package Managers — The "App Stores" of Linux

```
  ╔══════════════════════════════════════════════════╗
  ║    🐧 Linux Distro → 📦 Package Manager         ║
  ╠══════════════════════════════════════════════════╣
  ║    Ubuntu / Debian    →  apt                     ║
  ║    CentOS (older)     →  yum                     ║
  ║    Fedora / RHEL new  →  dnf                     ║
  ║    Red Hat (RHEL)     →  rpm                     ║
  ║    Arch Linux         →  pacman                  ║
  ║    Gentoo             →  portage                 ║
  ╚══════════════════════════════════════════════════╝
```

**The `apt` workflow (Ubuntu):**
```bash
# Step 1: ALWAYS update package index first!
$ sudo apt update                    # Download latest package metadata

# Step 2: Install software
$ sudo apt install docker.io         # Install Docker
$ sudo apt install nginx             # Install Nginx web server

# Step 3: Verify installation
$ which docker                       # → /usr/bin/docker ✅

# Step 4: Remove software
$ sudo apt remove docker.io          # Uninstall

# Bonus: Search for packages
$ apt search "web server"
```

> **⌨️ Pro Tip:** Press **Ctrl+R** in terminal → reverse-search command history! Start typing and it auto-suggests previous commands. Game changer! 🎮

---

## MODULE 3 — User & Group Management
*Day 3 — Creating, managing, and organizing users & groups* 👥

---

### The Big Picture

```
  ┌──────────────────────────────────────────────────────────┐
  │                   🏢 Company "G"                         │
  │                                                          │
  │   👥 Group: DevOps              👥 Group: Testers        │
  │   ┌────────────────┐           ┌────────────────┐       │
  │   │ 👤 jethalal     │           │ 👤 ayer         │       │
  │   │ 👤 ubuntu       │           │ 👤 tappu        │       │
  │   │ 👤 babita       │           │ 👤 bheed        │       │
  │   └────────────────┘           └────────────────┘       │
  │                                                          │
  │   Instead of permissioning 25,000 users individually,   │
  │   assign permissions to GROUPS! 🧠                       │
  └──────────────────────────────────────────────────────────┘
```

### User Management Commands

```bash
# CREATE a user (with home directory)
$ sudo useradd -m jethalal
# Verified: /home/jethalal now exists ✅

# SET password
$ sudo passwd jethalal
# Enter new password: ****
# "password updated successfully" ✅

# SWITCH to another user
$ su jethalal
# Enter password: ****
$ whoami    # → jethalal ✅
$ pwd       # → /home/jethalal
$ exit      # → back to original user

# VIEW all users
$ cat /etc/passwd

# DELETE a user
$ sudo userdel jethalal
```

### Group Management Commands

```bash
# CREATE groups
$ sudo groupadd devops
$ sudo groupadd testers

# ADD user to a group (one at a time)
$ sudo gpasswd -a jethalal devops
# → "Adding user jethalal to group devops" ✅

# ADD multiple users at once
$ sudo gpasswd -M ayer,tappu,bheed testers

# VIEW all groups
$ cat /etc/group
# Output: devops:x:1002:jethalal,ubuntu
#         testers:x:1003:ayer,tappu,bheed

# DELETE a group
$ sudo groupdel testers
```

### Quick Reference Table

| Task | Command |
|---|---|
| Create user | `sudo useradd -m username` |
| Set password | `sudo passwd username` |
| Switch user | `su username` |
| View all users | `cat /etc/passwd` |
| Delete user | `sudo userdel username` |
| Create group | `sudo groupadd groupname` |
| Add to group | `sudo gpasswd -a user group` |
| Add multiple | `sudo gpasswd -M u1,u2,u3 group` |
| View groups | `cat /etc/group` |
| Delete group | `sudo groupdel groupname` |

---

## MODULE 4 — File Permissions
*The Permission Matrix — Heavily tested in interviews!* 🔐

---

### 4.1 Why Permissions Matter

> One user shouldn't be able to read another's confidential salary file! Permissions = **security boundaries**.

### 4.2 🔍 Anatomy of `ls -l` Output

```
  d rwx rwx r-x   2   ubuntu   devops   4096   Dec 15   project
  │  │   │   │     │     │        │       │       │        │
  │  │   │   │     │     │        │       │       │        └── Name
  │  │   │   │     │     │        │       │       └── Date modified
  │  │   │   │     │     │        │       └── Size (bytes)
  │  │   │   │     │     │        └── Group owner
  │  │   │   │     │     └── File owner
  │  │   │   │     └── Link count
  │  │   │   │
  │  │   │   └── OTHER permissions  (everyone else)
  │  │   └── GROUP permissions      (group members)
  │  └── OWNER permissions          (file creator)
  └── Type: 'd' = directory, '-' = file
```

### 4.3 The Three Permission Types

```
  ╔═══════╦══════════╦═══════════════════════════════════╗
  ║ Symbol║ Meaning  ║ What it allows                    ║
  ╠═══════╬══════════╬═══════════════════════════════════╣
  ║   r   ║  READ    ║ 📖 Open/view the file contents   ║
  ║   w   ║  WRITE   ║ ✏️ Modify/edit the file           ║
  ║   x   ║  EXECUTE ║ 🚀 Run as a program/script       ║
  ║   -   ║  NONE    ║ 🚫 Permission NOT granted        ║
  ╚═══════╩══════════╩═══════════════════════════════════╝
```

### 4.4 🧮 The Permission Number System (Octal)

**The magic conversion table — MEMORIZE THIS:**

```
  ┌─────────┬────────┬──────────┬────────────────────────┐
  │ Decimal │ Binary │ Symbolic │ Meaning                │
  │         │ r w x  │          │                        │
  ├─────────┼────────┼──────────┼────────────────────────┤
  │    0    │ 0 0 0  │  ---     │ No permissions         │
  │    1    │ 0 0 1  │  --x     │ Execute only           │
  │    2    │ 0 1 0  │  -w-     │ Write only             │
  │    3    │ 0 1 1  │  -wx     │ Write + Execute        │
  │    4    │ 1 0 0  │  r--     │ Read only              │
  │    5    │ 1 0 1  │  r-x     │ Read + Execute         │
  │    6    │ 1 1 0  │  rw-     │ Read + Write           │
  │    7    │ 1 1 1  │  rwx     │ ALL PERMISSIONS        │
  └─────────┴────────┴──────────┴────────────────────────┘
```

> **🧠 Memory Trick:** r=**4**, w=**2**, x=**1** — just ADD them up!
> - Read + Write = 4 + 2 = **6** (`rw-`)
> - Read + Execute = 4 + 1 = **5** (`r-x`)
> - All = 4 + 2 + 1 = **7** (`rwx`)

**🎯 Practice Exercise — Decode these:**

```
  Permission String    →   Number   →   Who gets what?
  ──────────────────────────────────────────────────────
  rwxrwxr-x            →    775     →   Owner: ALL, Group: ALL, Other: read+exec
  rwx------            →    700     →   Owner: ALL, Group: NOTHING, Other: NOTHING
  rw-rw-r--            →    664     →   Owner: read+write, Group: read+write, Other: read
  rw-r--r--            →    644     →   Owner: read+write, Group: read, Other: read
```

### 4.5 `chmod` — Change Permissions

```bash
$ chmod 777 script.sh      # 🔓 Open to ALL (dangerous in production!)
$ chmod 700 secret.txt     # 🔒 Only owner can do anything
$ chmod 644 config.ini     # 📖 Owner can edit, everyone else read-only
$ chmod 755 deploy.sh      # 🚀 Owner: full, Others: read + execute
```

> **Visual cue:** After adding `x` (execute), `ls` often shows the file in **green** = executable!

### 4.6 `umask` — Default Permissions for New Files

```bash
$ umask          # View current mask
0002             # Means: new files get rw-rw-r-- (664) by default

# How it works:
# 777 - 002 = 775 (for directories)
# 666 - 002 = 664 (for files)
```

### 4.7–4.8 Change Ownership

```bash
# Change OWNER
$ sudo chown jethalal file.txt       # file now belongs to jethalal

# Change GROUP
$ sudo chgrp devops file.txt         # file now belongs to devops group

# Change BOTH at once
$ sudo chown jethalal:devops file.txt
```

**Summary:**
```
  chown = Change who OWNS it        (the user)
  chgrp = Change which GROUP it's in (the team)
  chmod = Change what they can DO    (the permissions)
```

---

## MODULE 5 — Compression & Archiving
*zip, gzip, tar — Packaging files for transfer & backup* 📦

---

### At a Glance

```
  ┌─────────────┬──────────────────┬──────────────────────────┐
  │ Tool        │ Extension        │ Best For                 │
  ├─────────────┼──────────────────┼──────────────────────────┤
  │ zip/unzip   │ .zip             │ Sharing (cross-platform) │
  │ gzip/gunzip │ .gz              │ Single file compression  │
  │ tar + gzip  │ .tar.gz / .tgz   │ DevOps bundles, backups  │
  └─────────────┴──────────────────┴──────────────────────────┘
```

### 5.1 `zip` / `unzip`

```bash
$ sudo apt install zip unzip        # Install first!

$ zip -r project.zip project/       # Compress folder → .zip
$ unzip project.zip                 # Extract .zip contents
```

### 5.2 `gzip` / `gunzip`

```bash
$ gzip large_log.txt                # Compress → large_log.txt.gz (original removed!)
$ gunzip large_log.txt.gz           # Decompress → large_log.txt
```

### 5.3 `tar` — The DevOps Go-To 🏆

**The flags spell out what you want:**

```
  ┌─────┬───────────────────────────────────┐
  │  c  │  Create (compress/bundle)         │
  │  x  │  eXtract (decompress/unbundle)    │
  │  v  │  Verbose (show progress)          │
  │  z  │  gZip compression                 │
  │  f  │  Filename (must be last flag!)     │
  └─────┴───────────────────────────────────┘
```

```bash
# COMPRESS a folder
$ tar -cvzf project.tar.gz project/
# c=create, v=verbose, z=gzip, f=filename

# EXTRACT an archive
$ tar -xvzf project.tar.gz
# x=extract, v=verbose, z=gzip, f=filename

# EXTRACT to a specific directory
$ tar -xvzf project.tar.gz -C /destination/path/
```

> **🧠 Memory trick:**
> - **C**ompress = `-cvzf` (Create Verbose Zip File)
> - e**X**tract = `-xvzf` (eXtract Verbose Zip File)

---

## MODULE 6 — Remote Access & File Transfer
*SSH, SCP, rsync — Connecting to and moving files between machines* 🔑

---

### 6.1 🔐 SSH Key Pairs — The Concept

```
  ┌─────────────────────────────────────────────────────────────┐
  │                    🔑 KEY PAIR SYSTEM                        │
  │                                                             │
  │   🔒 PRIVATE KEY (.pem)              🔓 PUBLIC KEY          │
  │   ┌──────────────────┐              ┌──────────────────┐   │
  │   │ Stays on YOUR     │              │ Lives on the      │   │
  │   │ local machine     │  ◄── match ──►│ remote SERVER     │   │
  │   │ (keep it SECRET!) │              │ (can be shared)   │   │
  │   └──────────────────┘              └──────────────────┘   │
  │                                                             │
  │   Analogy: Private key = your house key 🏠                  │
  │            Public key = your lock 🔒                        │
  │            Only YOUR key opens YOUR lock!                   │
  └─────────────────────────────────────────────────────────────┘
```

> **Generated by:** `ssh-keygen` (runs automatically when creating AWS key pairs)

### 6.2 `ssh` — Secure Shell Connection

```bash
# Step 1: Set proper permissions on your key (REQUIRED!)
$ chmod 400 my-key.pem          # Read-only for owner, nothing for others

# Step 2: Connect!
$ ssh -i "my-key.pem" ubuntu@ec2-xx-xx-xx-xx.compute.amazonaws.com
# First time: "Are you sure you want to continue?" → type "yes"
```

> **⚠️ Common Gotcha:** EC2 public IP can change after stop/start. Always re-copy the SSH command from the AWS Connect tab!

### 6.3 `scp` — Secure Copy (Between Machines)

```
  cp  = copy within ONE machine
  scp = copy between TWO machines (over SSH)
```

```bash
# UPLOAD: Local → Remote
$ scp -i key.pem myfile.txt ubuntu@remote:/home/ubuntu/

# DOWNLOAD: Remote → Local
$ scp -i key.pem ubuntu@remote:/home/ubuntu/file.txt ./

# Copy entire FOLDER (recursive)
$ scp -i key.pem -r ubuntu@remote:/home/ubuntu/project/ ./
```

### 6.4 `rsync` — Smart Sync

```bash
$ rsync -avz -e "ssh -i key.pem" ./local_folder ubuntu@remote:/home/ubuntu/
#  -a = archive (preserve everything)
#  -v = verbose
#  -z = compress during transfer
#  -e = specify SSH with key
```

**rsync vs scp:**

| | `scp` | `rsync` |
|---|---|---|
| **Type** | Simple one-shot copy | Smart incremental sync |
| **Speed** | Copies EVERYTHING | Only transfers CHANGES |
| **Direction** | One way | Bidirectional |
| **Best for** | Quick file transfer | Ongoing backups/syncs |

---

## MODULE 7 — Disk, Process & Resource Monitoring
*Keeping your system healthy — the DevOps dashboard* 📊

---

### Quick Reference Dashboard

```
  ╔═══════════════════════════════════════════════════════════╗
  ║             🖥️ SYSTEM MONITORING TOOLKIT                  ║
  ╠═══════════╦═══════════════════════════════════════════════╣
  ║ DISK      ║  df -h     → Filesystem-wide disk usage      ║
  ║           ║  du        → Per-folder disk usage            ║
  ╠═══════════╬═══════════════════════════════════════════════╣
  ║ PROCESS   ║  ps aux    → List all processes               ║
  ║           ║  top       → Live process monitor (q to quit) ║
  ║           ║  kill -9   → Force-kill by PID                ║
  ╠═══════════╬═══════════════════════════════════════════════╣
  ║ MEMORY    ║  free -h   → RAM usage                        ║
  ║           ║  vmstat    → Virtual memory stats             ║
  ╠═══════════╬═══════════════════════════════════════════════╣
  ║ LOGGING   ║  nohup     → Capture output to log file       ║
  ╚═══════════╩═══════════════════════════════════════════════╝
```

### 7.1–7.2 Disk Commands

```bash
$ df -h                    # Filesystem disk usage (human-readable)
# Filesystem      Size  Used  Avail  Use%  Mounted on
# /dev/xvda1      7.6G  1.7G  6.0G   22%  /

$ du -sh /var/log           # How much space does /var/log use?
# 45M    /var/log

$ du -sh *                  # Size of everything in current directory
```

### 7.3–7.4 Process Commands

```bash
$ ps aux                   # Snapshot of ALL running processes
$ top                      # LIVE dashboard (press 'q' to quit)
```

### 7.5–7.6 Kill a Process

```bash
$ ps aux | grep nginx      # Find nginx's PID
# ubuntu  1234  ...  nginx

$ kill -9 1234             # Force-kill process 1234
```

> **⚠️ Be careful!** Killing the wrong process can break things. Always verify the PID first.

### 7.7 Memory Check

```bash
$ free -h
#               total    used    free    shared  buff/cache  available
# Mem:          949M     174M    430M    ...     ...         ...
```

### 7.8 `nohup` — Log Collection Pattern

```bash
$ nohup ./my_script.sh > output.log &     # Run in background, log to file

# Or append outputs over time:
$ free -h >> nohup.out
$ free -h >> nohup.out       # Each run APPENDS — builds a running log!

$ tail -5 nohup.out          # Check latest entries
```

### 7.9 `vmstat` — Virtual Memory Stats

```bash
$ vmstat              # Basic memory stats
$ vmstat -a           # Active vs inactive memory breakdown
```

---

## MODULE 8 — Networking Commands
*Day 4 — The complete networking toolkit* 🌐

---

### 🗺️ Networking Commands Map

```
  ┌─── CONNECTIVITY ───────────────────────────────────────┐
  │  ping         → "Can I reach this host?"               │
  │  telnet       → "Is this specific PORT open?"          │
  │  traceroute   → "What path do packets take?"           │
  │  tracepath    → Same, but simpler                      │
  │  mtr          → ping + traceroute combined (live!)     │
  ├─── DNS ────────────────────────────────────────────────┤
  │  nslookup     → Domain → IP resolution                │
  │  dig          → Detailed DNS lookup                    │
  │  whois        → Domain registration info               │
  ├─── INTERFACE INFO ─────────────────────────────────────┤
  │  ifconfig     → Network interface details              │
  │  ip addr show → Modern alternative to ifconfig         │
  │  iwconfig     → Wireless interfaces                    │
  │  ifplugstatus → Is the cable plugged in?               │
  ├─── CONNECTIONS ────────────────────────────────────────┤
  │  netstat      → Active connections & ports             │
  │  ss           → Modern alternative to netstat          │
  │  arp          → IP ↔ MAC address mapping               │
  ├─── SECURITY & SCANNING ────────────────────────────────┤
  │  nmap         → Port scanning                          │
  │  iptables     → Firewall rules                         │
  ├─── DATA TRANSFER ──────────────────────────────────────┤
  │  curl         → API calls                              │
  │  wget         → Download files                         │
  ├─── UTILITIES ──────────────────────────────────────────┤
  │  route        → Kernel routing table                   │
  │  watch        → Repeat any command on an interval      │
  │  nc (netcat)  → Swiss-army knife networking            │
  └────────────────────────────────────────────────────────┘
```

### 8.1 Ports — Quick Concept

```
  🖥️ Your Server
  ┌──────────────────────────────────┐
  │  Port 22   → SSH 🔐             │
  │  Port 80   → HTTP 🌐            │
  │  Port 443  → HTTPS 🔒           │
  │  Port 3000 → Your app maybe 🚀  │
  │  Port 5432 → PostgreSQL 🐘      │
  │  Port 3306 → MySQL 🐬           │
  └──────────────────────────────────┘
  Ports = docks where network connections "park" 🚢
```

### 8.2 `ping` — Am I connected?

```bash
$ ping google.com
# PING google.com (142.250.190.46): 56 bytes
# 64 bytes from 142.250.190.46: time=1.2 ms
# 64 bytes from 142.250.190.46: time=1.1 ms
# --- 18 packets transmitted, 18 received, 0% packet loss ---
# Ctrl+C to stop

$ ping -c 5 google.com    # Only 5 pings, then stop automatically
```

### 8.3 `netstat` — What's connected?

```bash
$ sudo apt install net-tools    # Install first!
$ netstat

# Key columns:
# Proto  Local Address    Foreign Address     State
# tcp    192.168.1.5:443  52.7.234.10:https   ESTABLISHED ← healthy!
```

### 8.4 `ifconfig` — Network Interfaces

```bash
$ ifconfig

# Key interfaces:
# docker0 → Docker's virtual network (auto-created by Docker)
# eth0    → Ethernet / main NIC (Network Interface Card)
# lo      → Loopback (localhost = 127.0.0.1)
```

> **💡 Remember:** `lo` = loopback = `localhost` = `127.0.0.1` — a server talking to **itself**!

### 8.5–8.7 Trace the Route

```bash
# See EVERY hop between you and the destination
$ traceroute youtube.com          # Detailed route
$ tracepath youtube.com           # Simpler alternative (max 30 hops)
$ mtr youtube.com                 # LIVE ping + traceroute (best of both!)
```

> **🎯 Interview Q:** *"How many hops between source and destination?"* → Use **`traceroute`**!

### 8.8–8.9 DNS Lookups

```bash
$ nslookup google.com        # Quick: domain → IP
# Address: 142.250.190.46

$ dig google.com             # Detailed: full DNS records

$ whois google.com           # Who registered this domain?
# Registrar: MarkMonitor Inc.
# Creation Date: 1997-09-15
```

### 8.10 `telnet` — Is a port open?

```bash
$ telnet google.com 80      # Test HTTP port
$ telnet google.com 443     # Test HTTPS port
```

| Port | Protocol | Encrypted? |
|---|---|---|
| **80** | HTTP | ❌ No (public, unencrypted) |
| **443** | HTTPS | ✅ Yes (secured with SSL/TLS) |

### 8.18 `curl` vs `wget` — The Dynamic Duo

```bash
# CURL → API calls (GET data from an endpoint)
$ curl -X GET https://api.github.com/users/octocat
# Returns raw JSON...

# Pretty-print with jq:
$ curl -X GET https://api.github.com/users/octocat | jq
# Beautiful, indented JSON! 🎨

# WGET → Download files
$ wget https://example.com/report.pdf
# → Downloads report.pdf to current directory
```

**curl vs wget:**
```
  curl  → 📡 "Hey API, give me data!"        (fetch responses)
  wget  → 📥 "Download this file for me!"     (save files)
```

### 8.19 `watch` — Auto-repeat commands

```bash
$ watch df -h                    # Monitor disk space every 2 seconds
$ watch -n 5 "ps aux | wc -l"   # Count processes every 5 seconds
```

### 8.20 `nmap` — Port Scanner

```bash
$ nmap -v example.com
# PORT   STATE  SERVICE
# 80/tcp open   http        ← Website is accessible!
# 443/tcp open  https       ← Secure site too!
```

> **⚠️ Ethics Warning:** Only scan systems you own/manage. Scanning others' systems without permission = not okay!

### 8.21–8.22 Routing & Firewall

```bash
$ route                          # View kernel routing table
$ sudo iptables --list-rules     # View firewall rules
```

---

## MODULE 9 — Text Processing Powerhouses: `awk`, `sed`, `grep`
*The "real fun" module — mini-programming on the command line* 🔬

---

### 🎯 When to Use Which?

```
  ╔═══════════════════════════════════════════════════════════╗
  ║  CHOOSING YOUR WEAPON                                    ║
  ╠══════════╦══════════════════════════════════════════════╣
  ║          ║                                              ║
  ║  grep    ║  "Find me all lines containing X"           ║
  ║          ║  → Fast pattern search & counting            ║
  ║          ║                                              ║
  ╠══════════╬══════════════════════════════════════════════╣
  ║          ║                                              ║
  ║  awk     ║  "From matching lines, give me columns 2&5" ║
  ║          ║  → Column-based extraction on STRUCTURED data║
  ║          ║                                              ║
  ╠══════════╬══════════════════════════════════════════════╣
  ║          ║                                              ║
  ║  sed     ║  "Replace every X with Y in this file"      ║
  ║          ║  → Line-by-line stream editing on ANY data   ║
  ║          ║                                              ║
  ╚══════════╩══════════════════════════════════════════════╝
```

### 9.2 `awk` — Column-Based Powerhouse

**Sample log file (`app.log`):**
```
2024-12-15 08:53:01 INFO  User logged in from 192.168.1.5
2024-12-15 08:53:15 ERROR Database connection timeout
2024-12-15 08:53:22 INFO  Request processed successfully
2024-12-15 08:54:01 TRACE Memory usage: 45%
```

```bash
# Print specific columns
$ awk '{print $1}' app.log              # → Just dates
$ awk '{print $1, $2}' app.log          # → Date + Time
$ awk '{print $1, $2, $3}' app.log      # → Date + Time + Level

# Filter by pattern (only INFO lines)
$ awk '/INFO/ {print $0}' app.log

# Save filtered output
$ awk '/INFO/ {print $0}' app.log > only_info.txt

# COUNT occurrences
$ awk '/INFO/{count++} END{print "INFO count:", count}' app.log
# → INFO count: 2

# COUNT specific IP addresses
$ awk '/192.168.1.5/{count++} END{print count}' app.log
# → 1

# Filter by TIME RANGE (e.g., 08:53:00 to 08:53:59)
$ awk '{if ($2 >= "08:53:00" && $2 <= "08:53:59") print $0}' app.log

# Print with ROW NUMBERS (NR = line Number)
$ awk '{if (NR >= 2 && NR <= 10) print NR, $0}' app.log
```

**Key `awk` variables:**
| Variable | Meaning | Example |
|---|---|---|
| `$1, $2...` | Column 1, 2... | `print $3` → 3rd column |
| `$0` | **Entire line** | `print $0` → full row |
| `NR` | Current row Number | `if (NR == 5)` → 5th row |

### 9.3 `sed` — Stream Editor

```bash
# FILTER lines matching a pattern
$ sed -n '/INFO/p' app.log
# -n = suppress auto-print, /INFO/p = print INFO lines only

# FIND AND REPLACE (globally)
$ sed 's/INFO/LOG/g' app.log
# s = substitute, g = global (all occurrences, not just first per line)

# Replace only in lines 1-15
$ sed '1,15 s/INFO/LOG/g' app.log

# Show LINE NUMBERS of matches
$ sed -n '/ERROR/=' app.log
# → 2  (ERROR is on line 2)

# Show line numbers AND content together
$ sed -n -e '/ERROR/=' -e '/ERROR/p' app.log

# Print only lines 1-10, then STOP (efficient for huge files!)
$ sed -n '1,10p;10q' app.log
```

### 9.4 `grep` — The Search King 👑

```bash
# Basic search
$ grep "ERROR" app.log                  # All lines containing "ERROR"

# Case-insensitive
$ grep -i "error" app.log              # Matches ERROR, Error, error...

# COUNT matches
$ grep -c "INFO" app.log               # → 2 (just the number!)

# Show line numbers
$ grep -n "INFO" app.log               # → 1:..., 3:... (with line #s)

# Invert match (lines NOT containing pattern)
$ grep -v "INFO" app.log               # Everything EXCEPT INFO lines

# Search recursively in directories
$ grep -r "TODO" ./src/                 # Find TODOs in all source files
```

### 🔗 Chaining Commands with Pipes `|`

**The real power is combining them!**

```bash
# Find all processes by "ubuntu" user, then extract just PIDs
$ ps aux | grep ubuntu | awk '{print $2}'

# Count how many nginx processes are running
$ ps aux | grep nginx | grep -v grep | wc -l

# Find top 5 memory-consuming processes
$ ps aux | sort -nrk 4 | head -5
```

### awk vs sed vs grep — Interview Comparison Table

| | `grep` | `awk` | `sed` |
|---|---|---|---|
| **Full form** | Global Regular Expression Print | - | Stream Editor |
| **Works on** | Any text | **Structured** (CSV/columns) | Any text |
| **Processes** | Line matching | **Column by column** | **Line by line** |
| **Best for** | Fast search & count | Column extraction, math | Find/replace, editing |
| **Example** | `grep "ERROR" log` | `awk '{print $3}' file` | `sed 's/old/new/g' file` |

---

## MODULE 10 — Storage Management: EBS, Block Storage, and LVM
*The Final Boss — Dynamic storage on AWS* 💾

---

### 10.1 🧱 Core Concepts

```
  ┌─────────────────────────────────────────────────────────┐
  │  Block = fundamental storage unit = a disk              │
  │                                                         │
  │  Think of it like your laptop drives:                   │
  │    C: drive  ← a volume                                 │
  │    D: drive  ← another volume                           │
  │                                                         │
  │  AWS EC2  = Compute (servers)     🖥️                    │
  │  AWS EBS  = Storage (disks)       💾                    │
  │                                                         │
  │  Default: EC2 comes with 8GB root volume minimum        │
  └─────────────────────────────────────────────────────────┘
```

### 10.2 Two Essential Commands

```bash
$ lsblk         # List all ATTACHED block devices
# NAME    SIZE  TYPE
# xvda     8G   disk
# └─xvda1  8G   part    ← root partition

$ df -h          # Show MOUNTED volumes with usage
# Filesystem  Size  Used  Avail  Use%  Mounted on
# /dev/xvda1  7.6G  1.7G  6.0G   22%  /
```

> **🎯 CRITICAL DISTINCTION:**
> - **Attached** = disk added to instance (shows in `lsblk`)
> - **Mounted** = disk bound to a path and **actually usable** (shows in `df -h`)
> - *"Attaching adds the block; mounting makes it usable."*

### 10.5 🏗️ The LVM Architecture

```
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │    💾 Physical Volume 1    💾 Physical Volume 2    💾 PV 3   │
  │      (10 GB disk)           (12 GB disk)           (14 GB)   │
  │          │                       │                     │     │
  │          └───────────┬───────────┘                     │     │
  │                      ▼                                 │     │
  │         ┌────────────────────────┐                     │     │
  │         │   📦 Volume Group      │     (not included   │     │
  │         │   "tw_volume_group"    │      in group)      │     │
  │         │   Total: 22 GB        │                     │     │
  │         └──────────┬─────────────┘                     │     │
  │                    ▼                                   │     │
  │         ┌─────────────────────┐                        │     │
  │         │  📂 Logical Volume   │                        │     │
  │         │  "tw_lv" = 10 GB     │    Can be resized!     │     │
  │         │  (like a C: drive)   │    ← THIS is the       │     │
  │         │                      │      game-changer 🎯   │     │
  │         └─────────────────────┘                        │     │
  │                                                        │     │
  │         12 GB still FREE in the Volume Group           │     │
  │         → Can extend tw_lv later on demand!            │     │
  │                                                              │
  └──────────────────────────────────────────────────────────────┘
```

**The hierarchy:**
```
  Physical Volume (PV)  →  Raw disk turned into LVM-managed unit
          ↓
  Volume Group (VG)     →  Pool combining multiple PVs (sizes ADD UP)
          ↓
  Logical Volume (LV)   →  Resizable slice carved from the VG
```

### 10.6–10.13 LVM Workflow — Step by Step

```bash
# ① Switch to root (avoid typing sudo for every command)
$ sudo su -

# ② Create Physical Volumes from raw disks
$ pvcreate /dev/xvdf /dev/xvdg /dev/xvdh
# "Physical volume successfully created" ×3 ✅

$ pvdisplay    # View PV details

# ③ Create a Volume Group (combining PVs)
$ vgcreate tw_volume_group /dev/xvdf /dev/xvdg
# Total: 10 + 12 = ~22 GB ✅

$ vgdisplay    # View VG details

# ④ Create a Logical Volume (carve out a slice)
$ lvcreate -L 10G -n tw_lv tw_volume_group
# 10 GB logical volume "tw_lv" created ✅

$ lvdisplay    # View LV details

# ⑤ Create a mount point
$ mkdir /mnt/tw_lv_mount

# ⑥ FORMAT the logical volume with a filesystem
$ mkfs.ext4 /dev/tw_volume_group/tw_lv
# (Like formatting a new USB drive)

# ⑦ MOUNT it!
$ mount /dev/tw_volume_group/tw_lv /mnt/tw_lv_mount

# ⑧ Verify it works!
$ df -h
# /dev/mapper/tw_volume_group-tw_lv  9.8G  ... /mnt/tw_lv_mount ✅

$ cd /mnt/tw_lv_mount
$ mkdir devops && echo "Hello!" > devops/hello.txt    # IT WORKS! 🎉
```

### 10.14 Mounting a Raw Volume (Without LVM)

```bash
# For when you don't need LVM's flexibility — just a simple extra disk
$ mkdir /mnt/tw_disk_mount
$ mkfs.ext4 /dev/xvdh                    # Format the raw device
$ mount /dev/xvdh /mnt/tw_disk_mount     # Mount directly
$ df -h                                   # Both mounts visible! ✅
```

### 10.15 🎯 The Killer Feature — Dynamic Resizing

**Why LVM exists — extend volumes ON THE FLY without downtime!**

```bash
# Your 10GB logical volume is filling up...
# The Volume Group still has 12GB free!

$ lvextend -L +5G /dev/tw_volume_group/tw_lv
# "Size of logical volume changed from 10GB to 15GB"
# "Logical volume successfully resized" ✅

# Resize the filesystem to use the new space
$ resize2fs /dev/tw_volume_group/tw_lv

$ df -h    # → Mount point now shows 15GB available! No remount needed! 🎉
```

> **🔥 Why this matters:** In production, you can't just "create a new bigger disk and migrate data." LVM lets you **grow storage seamlessly** without downtime or data migration.

### 10.16 LVM Commands Cheat Sheet

| Command | Purpose | Mnemonic |
|---|---|---|
| `pvcreate` | Create Physical Volume(s) | **P**hysical **V**olume **create** |
| `pvdisplay` | Show PV details | |
| `vgcreate` | Create Volume Group | **V**olume **G**roup **create** |
| `vgdisplay` | Show VG details | |
| `lvcreate -L -n` | Create Logical Volume | **L**ogical **V**olume **create** |
| `lvdisplay` | Show LV details | |
| `lvextend -L +size` | Grow a Logical Volume | |
| `mkfs.ext4` | Format with filesystem | **m**a**k**e **f**ile**s**ystem |
| `mount src dst` | Bind to a path | |
| `umount path` | Unbind from path | |
| `lsblk` | List block devices | **l**i**s**t **bl**oc**k** |
| `df -h` | Disk free (human-readable) | |

---

## 🏁 MASTER COMMAND INDEX
*All 80+ commands in one place — alphabetical*

---

| Command | One-Line Purpose | Category |
|---|---|---|
| `apt install/update/remove` | Debian/Ubuntu package manager | 📦 Packages |
| `arp` | IP ↔ MAC address table | 🌐 Network |
| `awk` | Column-based text processing | 🔬 Text |
| `cat` | Print file contents | 📂 Files |
| `cd` | Change directory | 📂 Files |
| `chgrp` | Change group ownership | 🔐 Permissions |
| `chmod` | Change permission bits | 🔐 Permissions |
| `chown` | Change file owner | 🔐 Permissions |
| `cp` | Copy files/folders | 📂 Files |
| `curl` | API calls / HTTP requests | 🌐 Network |
| `cut` | Extract byte/char ranges | 🔬 Text |
| `date` | Show current date/time | ⚙️ System |
| `df -h` | Disk space usage | 📊 Monitor |
| `diff` | Compare two files | 📂 Files |
| `dig` | Detailed DNS lookup | 🌐 Network |
| `du` | Disk usage per folder | 📊 Monitor |
| `echo` | Print text / write to file | 📂 Files |
| `free -h` | RAM usage | 📊 Monitor |
| `fuser` | Identify process using file/mount | 📊 Monitor |
| `gpasswd` | Add user(s) to group | 👥 Users |
| `grep` | Search text by pattern | 🔬 Text |
| `groupadd/groupdel` | Create/delete group | 👥 Users |
| `gunzip` | Decompress .gz | 📦 Archive |
| `gzip` | Compress to .gz | 📦 Archive |
| `head` | First N lines of file | 📂 Files |
| `id` | Show UID/GID/groups | ⚙️ System |
| `ifconfig` | Network interface config | 🌐 Network |
| `ifplugstatus` | Is interface plugged in? | 🌐 Network |
| `ip addr show` | Modern ifconfig | 🌐 Network |
| `iptables` | Firewall rules | 🌐 Network |
| `iwconfig` | Wireless interface config | 🌐 Network |
| `jq` | Pretty-print JSON | 🔬 Text |
| `kill -9 PID` | Force-kill a process | 📊 Monitor |
| `less / more` | Page through files | 📂 Files |
| `ln / ln -s` | Hard / soft links | 📂 Files |
| `ls` | List directory contents | 📂 Files |
| `lsblk` | List block devices | 💾 Storage |
| `lvcreate/lvdisplay/lvextend` | Logical Volume ops | 💾 Storage |
| `lvm` | LVM toolset | 💾 Storage |
| `mkdir` | Create directory | 📂 Files |
| `mkfs.ext4 / mkfs.xfs` | Format volume | 💾 Storage |
| `mount / umount` | Mount/unmount volume | 💾 Storage |
| `mtr` | Live ping + traceroute | 🌐 Network |
| `mv` | Move or rename | 📂 Files |
| `nc` (netcat) | Network Swiss-army knife | 🌐 Network |
| `netstat` | Active connections | 🌐 Network |
| `nmap` | Port scanner | 🌐 Network |
| `nohup` | Run with log capture | 📊 Monitor |
| `nslookup` | Domain → IP lookup | 🌐 Network |
| `passwd` | Set/change password | 👥 Users |
| `ping` | Test connectivity | 🌐 Network |
| `ps aux` | List processes | 📊 Monitor |
| `pvcreate/pvdisplay` | Physical Volume ops | 💾 Storage |
| `pwd` | Print working directory | 📂 Files |
| `reboot` | Restart system | ⚙️ System |
| `rm / rm -rf` | Remove files/folders | 📂 Files |
| `rmdir` | Remove empty directory | 📂 Files |
| `route` | Kernel routing table | 🌐 Network |
| `rsync` | Smart file sync | 🔑 Remote |
| `scp` | Secure copy between machines | 🔑 Remote |
| `sed` | Stream text editing | 🔬 Text |
| `shutdown` | Power off | ⚙️ System |
| `sort` | Sort file lines | 📂 Files |
| `ss` | Socket stats (modern netstat) | 🌐 Network |
| `ssh` | Secure remote login | 🔑 Remote |
| `su` | Switch user | 👥 Users |
| `sudo` | Run as superuser | ⚙️ System |
| `tail / tail -f` | Last N lines / live follow | 📂 Files |
| `tar` | Archive & compress | 📦 Archive |
| `tee` | Output to screen + file | 📂 Files |
| `telnet` | Test host:port connectivity | 🌐 Network |
| `top` | Live process monitor | 📊 Monitor |
| `touch` | Create empty file | 📂 Files |
| `traceroute/tracepath` | Network hop path | 🌐 Network |
| `umask` | Default permission mask | 🔐 Permissions |
| `uname` | OS/kernel identity | ⚙️ System |
| `unzip` | Extract .zip | 📦 Archive |
| `uptime` | System uptime & load | ⚙️ System |
| `useradd/userdel` | Create/delete user | 👥 Users |
| `vgcreate/vgdisplay` | Volume Group ops | 💾 Storage |
| `vi / vim` | Terminal text editor | ⚙️ System |
| `vmstat` | Virtual memory stats | 📊 Monitor |
| `watch` | Auto-repeat command | 🌐 Network |
| `wc` | Count lines/words/bytes | 📂 Files |
| `wget` | Download files from URL | 🌐 Network |
| `which` | Find command's install path | ⚙️ System |
| `who / whoami` | Logged-in users / your name | ⚙️ System |
| `whois` | Domain registration info | 🌐 Network |
| `zcat` | View .gz without extracting | 📂 Files |
| `zip` | Compress to .zip | 📦 Archive |

---

## 🎯 KEY CONCEPTUAL SUMMARIES (For Quick Interview Revision)

---

```
  ╔══════════════════════════════════════════════════════════════════════════╗
  ║                    🎤 TOP 14 INTERVIEW CONCEPTS                         ║
  ╠═══╦════════════════════════════════════════════════════════════════════╣
  ║ 1 ║  Server vs Client                                                 ║
  ║   ║  Server SERVES info • Client REQUESTS info                        ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 2 ║  Web Server vs Application Server                                 ║
  ║   ║  Web = static content (NGINX) • App = dynamic (Django, Node)      ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 3 ║  Kernel vs Shell vs Bootloader                                    ║
  ║   ║  Kernel = OS brain • Shell = translator • Bootloader = wake-up    ║
  ║   ║  (GRUB is the most common bootloader)                             ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 4 ║  who vs whoami                                                    ║
  ║   ║  who = ALL logged-in users • whoami = just YOU                    ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 5 ║  Hard Link vs Soft Link                                           ║
  ║   ║  Hard = survives source deletion • Soft = breaks if source gone   ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 6 ║  Permission Triplet                                               ║
  ║   ║  [type][owner rwx][group rwx][other rwx] • r=4, w=2, x=1        ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 7 ║  sudo                                                            ║
  ║   ║  SuperUser DO — borrow root privileges for one command            ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 8 ║  awk vs sed vs grep                                              ║
  ║   ║  awk = columns • sed = lines/replace • grep = search/count       ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║ 9 ║  Volume Attach vs Mount                                          ║
  ║   ║  Attach = adds block device • Mount = makes it USABLE            ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║10 ║  PV → VG → LV                                                    ║
  ║   ║  Raw disks → pooled group → resizable slices                     ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║11 ║  scp vs rsync                                                     ║
  ║   ║  scp = one-shot copy • rsync = smart incremental sync            ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║12 ║  curl vs wget                                                     ║
  ║   ║  curl = API calls • wget = download files                         ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║13 ║  Port 80 vs 443                                                   ║
  ║   ║  80 = HTTP (unencrypted) • 443 = HTTPS (encrypted)               ║
  ╠═══╬════════════════════════════════════════════════════════════════════╣
  ║14 ║  Package Managers by Distro                                       ║
  ║   ║  Ubuntu→apt • CentOS→yum • Fedora→dnf • Arch→pacman • Gentoo→portage ║
  ╚═══╩════════════════════════════════════════════════════════════════════╝
```

---

> 🏁 **End of notes.** These cover the full progression: Internet/OS fundamentals → AWS EC2 → file commands → links → system commands & packages → user/group management → permissions → compression → SSH/SCP/rsync → monitoring → networking → awk/sed/grep → EBS/LVM storage.
>
> *"Bleed more in practice, so you sweat less in war"* — Train With Shubham 💪
