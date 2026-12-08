# Module 0 — Fundamentals 🌐

[⬅ Main roadmap](../../README.md) · [Next: Module 1 ➡](../01-basic-shell-commands/README.md)

**You will learn:** how the internet works, client vs server, what Linux is, kernel/shell/bootloader, the filesystem layout, processes, and how to get a Linux machine.

---

## 🌐 How the Internet Works

```mermaid
flowchart LR
    C[📱 Your device<br/>Client] -->|Wi-Fi / Mobile data| ISP[ISP<br/>Airtel / Jio]
    ISP -->|Undersea fiber-optic cables 🌊| DC[🏢 Data Center<br/>Servers]
    DC -->|Response| C
```

- The world is connected mostly by **undersea fiber-optic cables**, not satellites (satellites add large latency).
- A **Data Center** is a facility full of servers.
- An **ISP** sells you access to the network.

## 🖥️ Server vs Client

> **Server serves** information. **Client requests** information.

| Server type | Serves | Example |
|---|---|---|
| Web server | Static content (HTML, images) | NGINX, Apache |
| Application server | Dynamic, logic-driven content | Django, Node.js, Spring Boot |
| Database server | Records | MySQL, PostgreSQL |
| File server | Files | Google Drive backend |
| Mail server | Emails | Gmail backend |

### What happens when you type `youtube.com`?

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS Server
    participant S as YouTube App Server
    B->>D: Where is youtube.com?
    D-->>B: 142.250.x.x (IP address)
    B->>S: GET / (HTTPS request)
    S-->>B: HTML + data (response)
    Note over B: Page rendered 🎬
```

| | Web Server | Application Server |
|---|---|---|
| Content | Mostly static | Mostly dynamic |
| Analogy | 📚 Librarian handing you a book | 👨‍🍳 Chef cooking a custom order |

## 📱 Types of Applications

| Type | Needs internet? | Example |
|---|---|---|
| Standalone | ❌ | Offline game, kiosk |
| Web application | ✅ | Instagram, YouTube (needs DB, cache, email, app servers) |

**Application Support & Maintenance** = keep apps running, prevent crashes, keep dependent services connected. This is what DevOps/support engineers do.

---

## 🐧 What is Linux?

- Created in **1991** by **Linus Torvalds**.
- ~90% of real-world servers run Linux; ~90% of laptops run Windows.

| | Linux | Windows |
|---|---|---|
| Antivirus needed | Usually no | Yes |
| Open source | ✅ | ❌ |
| Forced updates | ❌ | Often |
| Security model | Strong permission model | More attack surface |

### Ways to run Linux

```mermaid
flowchart TD
    A[Run Linux] --> B[Dual boot / install]
    A --> C[Virtual machine<br/>VirtualBox · VMware · WSL]
    A --> D[☁️ Cloud VM<br/>AWS EC2 · Azure · GCP<br/>⭐ recommended]
    A --> E[Vagrant<br/>scripted VMs]
```

---

## 🧠 Kernel, Shell, Bootloader

| Component | Role | Analogy |
|---|---|---|
| **Kernel** | Core of the OS; talks to hardware (written in C) | 🧠 Brain |
| **Shell** | Takes your commands and passes them to the kernel (bash, zsh) | 🗣️ Translator |
| **Bootloader** | First thing that runs at power-on (e.g. **GRUB**) | ⏰ Alarm clock |

### Architecture layers

```mermaid
flowchart TD
    U[👤 You / Applications] --> SH[🐚 Shell]
    SH --> K[🧠 Kernel]
    K --> H[⚙️ Hardware: CPU · RAM · Disk]
```

Example: *turn on camera* → app asks shell → shell asks kernel → kernel drives the camera hardware.

### Boot sequence

```mermaid
flowchart LR
    P[Power on] --> BIOS[BIOS/UEFI] --> G[GRUB bootloader] --> K[Kernel loads] --> I[PID 1 init/systemd] --> S[Services & login]
```

---

## 📂 The Root Filesystem

Everything starts at `/` (root). Linux organizes files **by purpose**.

```
/
├── home/     user home dirs (/home/ubuntu)
├── root/     superuser's home (needs sudo)
├── bin/      essential commands (ls, cp, mv, cat)
├── usr/      user programs
├── etc/      configuration files
├── var/      variable data → logs in /var/log
├── dev/      device files
├── proc/     process info (virtual)
├── tmp/      temporary files
└── lib/      shared libraries
```

> 💡 **Mnemonic:** logs → `/var/log`, configs → `/etc`, commands → `/bin`.

## ⚡ Processes

```mermaid
stateDiagram-v2
    [*] --> Running: start
    Running --> Sleeping: waiting for I/O
    Sleeping --> Running: event arrives
    Running --> Stopped: Ctrl+Z / SIGSTOP
    Stopped --> Running: fg / SIGCONT
    Running --> Zombie: finished, parent hasn't collected
    Running --> [*]: killed / exited
    Zombie --> [*]: parent reaps
```

| State | Symbol | Analogy |
|---|---|---|
| Running | R | 🏃 Sprinting |
| Sleeping | S | 😴 Napping |
| Stopped | T | ⏸️ Paused |
| Zombie | Z | 🧟 Dead, ID card still active |

**PID 1** is the first process started by the system.

## 🔍 Quick hardware peek

| Command | Shows |
|---|---|
| `free -h` | RAM |
| `df -h` | Disk |
| `top` | CPU + processes |

---

## ☁️ Setting Up an AWS EC2 Instance

1. Sign up at **aws.amazon.com** (card + OTP required).
2. Search **EC2** → **Launch Instance**.
3. Name it, e.g. `linux-for-devops`.
4. **AMI:** Ubuntu (Free Tier eligible).
5. **Instance type:** `t2.micro` (Free Tier).
6. **Key pair:** create new, download the `.pem` file and keep it safe 🔑.
7. Launch → **Connect** → browser terminal (or use SSH, see [Module 6](../06-remote-access-and-file-transfer/README.md)).

> ⚠️ Stop instances when not studying to avoid charges. The public IP can change after stop/start.

---

## 🧪 Mini Lab

1. Launch an Ubuntu VM (EC2 or VirtualBox).
2. Run `free -h`, `df -h`, `top` (quit with `q`).
3. Run `ls /` and write one line about what each directory holds.

## ❓ Recall Questions

<details><summary>1. Server vs client?</summary>Server serves information; client requests it.</details>
<details><summary>2. Web server vs application server?</summary>Web = static content (NGINX); application = dynamic logic (Django, Node.js).</details>
<details><summary>3. Kernel, shell, bootloader?</summary>Brain / translator / first process at boot (GRUB).</details>
<details><summary>4. Where do logs and configs live?</summary>/var/log and /etc.</details>
<details><summary>5. What is a zombie process?</summary>Finished process whose entry remains in the process table until the parent reaps it.</details>

[⬅ Main roadmap](../../README.md) · [Next: Module 1 ➡](../01-basic-shell-commands/README.md)
