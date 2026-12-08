# Module 2 — System Commands & Package Management ⚙️

[⬅ Module 1](../01-basic-shell-commands/README.md) · [Roadmap](../../README.md) · [Next: Module 3 ➡](../03-users-and-groups/README.md)

**You will learn:** identify the system and users, use `sudo`, shut down/reboot, and install software with package managers.

---

## 🪪 System Identity

| Command | Shows | Example |
|---|---|---|
| `uname` | OS name | `Linux` |
| `uname -a` | everything (kernel, arch) | full line |
| `uname -r` | kernel version | `6.x` |
| `uptime` | uptime + load average | `up 5 days, load: 0.5` |
| `who` | **all** logged-in users | `ubuntu pts/0 ...` |
| `whoami` | **your** username | `ubuntu` |
| `id` | UID, GID, groups | `uid=1000(ubuntu)...` |
| `which bash` | path of a command | `/usr/bin/bash` |
| `hostname` | machine name | `ip-172-31-...` |

> 🎯 **who vs whoami** — `who` lists everyone logged in; `whoami` only you.

> 🔧 **`which` in real life:** app needs Java 8 but runs Java 7 → `which java` shows which binary is used → `java -version` to confirm.

---

## 🔐 `sudo` — borrow root power

```mermaid
flowchart LR
    U[👤 normal user] -->|command| X{needs root?}
    X -- no --> OK[runs]
    X -- yes --> D[❌ Permission denied]
    U -->|sudo command| R[👑 runs as root ✅]
```

**House analogy:** you and other users are residents; **root** is the owner with supreme authority. `sudo` lets you borrow the owner's authority for one command.

```bash
useradd newuser          # ❌ Permission denied
sudo useradd newuser     # ✅
sudo su -                # become root shell (use with care)
exit                     # leave root shell
```

> **S**uper**U**ser **DO**. Always think before running anything with `sudo`.

---

## ⏻ Shutdown & Reboot

```bash
sudo shutdown               # power off (in 1 min by default)
sudo shutdown -h now        # power off immediately
sudo shutdown -r now        # reboot immediately
sudo reboot                 # restart
```

> ⚠️ **EC2:** after stop/start the **public IP changes** (unless you use an Elastic IP). Copy the fresh SSH command from the AWS console.

---

## 📦 Package Managers — the "app stores" of Linux

```mermaid
flowchart TD
    L[Linux family] --> D[Debian / Ubuntu → apt]
    L --> R[RHEL / CentOS → yum / dnf / rpm]
    L --> F[Fedora → dnf]
    L --> A[Arch → pacman]
    L --> G[Gentoo → portage]
```

| Distro | Manager |
|---|---|
| Ubuntu / Debian | `apt` |
| CentOS (older) | `yum` |
| Fedora / newer RHEL | `dnf` |
| Red Hat packages | `rpm` |
| Arch | `pacman` |
| Gentoo | `portage` |

### The apt workflow

```mermaid
flowchart LR
    U[sudo apt update<br/>refresh package list] --> I[sudo apt install pkg] --> V[which pkg / pkg --version] --> M[sudo apt remove pkg]
```

```bash
sudo apt update                  # ALWAYS first
sudo apt install nginx           # install
sudo apt install docker.io
which docker                     # verify → /usr/bin/docker
apt search "web server"          # search
sudo apt remove nginx            # uninstall (keep config)
sudo apt purge nginx             # uninstall + config
sudo apt upgrade                 # upgrade installed packages
sudo apt autoremove              # clean unused dependencies
```

> ⌨️ **Pro tip:** `Ctrl+R` in the terminal = reverse search your command history.

---

## 🧪 Mini Lab

```bash
uname -a
whoami; id; who
sudo apt update
sudo apt install tree -y
which tree
tree ~ | head
sudo apt remove tree -y
```

## ❓ Recall Questions

<details><summary>1. who vs whoami?</summary>All logged-in users vs only you.</details>
<details><summary>2. What does sudo stand for?</summary>SuperUser DO.</details>
<details><summary>3. Why run apt update first?</summary>It refreshes the package index so you get latest versions/metadata.</details>
<details><summary>4. Package manager on Ubuntu / CentOS / Fedora?</summary>apt / yum / dnf.</details>
<details><summary>5. What does `which` do?</summary>Shows the path of the executable that would run.</details>

[⬅ Module 1](../01-basic-shell-commands/README.md) · [Roadmap](../../README.md) · [Next: Module 3 ➡](../03-users-and-groups/README.md)
