# Module 3 — User & Group Management 👥

[⬅ Module 2](../02-system-commands-and-packages/README.md) · [Roadmap](../../README.md) · [Next: Module 4 ➡](../04-file-permissions/README.md)

**You will learn:** create/delete users and groups, set passwords, switch users, and why permissions are given to groups.

---

## 🏢 Why groups?

```mermaid
flowchart TD
    subgraph DevOps group
    U1[jethalal]
    U2[ubuntu]
    U3[babita]
    end
    subgraph Testers group
    T1[ayer]
    T2[tappu]
    T3[bheed]
    end
    DevOps[DevOps group] -->|rwx| P[/project folder/]
    Testers[Testers group] -->|r--| P
```

With 25,000 users you can't set permissions one by one — **give permissions to groups**, then add users to groups.

---

## 👤 User Commands

```bash
sudo useradd -m jethalal        # -m creates /home/jethalal
sudo passwd jethalal            # set password
su jethalal                     # switch user (asks password)
whoami                          # jethalal
exit                            # back to previous user
cat /etc/passwd                 # list all users
sudo userdel jethalal           # delete user (keep home)
sudo userdel -r jethalal        # delete user + home dir
```

### Anatomy of `/etc/passwd`

```
jethalal:x:1001:1001::/home/jethalal:/bin/bash
   │     │  │    │         │            └─ login shell
   │     │  │    │         └─ home directory
   │     │  │    └─ primary GID
   │     │  └─ UID
   │     └─ password placeholder (real hash in /etc/shadow)
   └─ username
```

> 💡 UID `0` = root. Normal users start at `1000`.

---

## 👥 Group Commands

```bash
sudo groupadd devops
sudo groupadd testers

sudo gpasswd -a jethalal devops          # add ONE user
sudo gpasswd -M ayer,tappu,bheed testers # set members (replaces list)
sudo gpasswd -d jethalal devops          # remove user from group

cat /etc/group
# devops:x:1002:jethalal,ubuntu
# testers:x:1003:ayer,tappu,bheed

groups jethalal                          # groups of a user
sudo groupdel testers                    # delete group
```

> ⚠️ `gpasswd -M` **replaces** the member list. Use `-a` to add without removing others.

### Flow: onboarding a new developer

```mermaid
flowchart LR
    A[useradd -m dev1] --> B[passwd dev1] --> C[gpasswd -a dev1 devops] --> D[su dev1 / test login] --> E[chown/chmod shared folders]
```

---

## 📋 Quick Reference

| Task | Command |
|---|---|
| Create user | `sudo useradd -m user` |
| Set password | `sudo passwd user` |
| Switch user | `su user` |
| List users | `cat /etc/passwd` |
| Delete user | `sudo userdel user` |
| Create group | `sudo groupadd grp` |
| Add to group | `sudo gpasswd -a user grp` |
| Add many | `sudo gpasswd -M u1,u2 grp` |
| List groups | `cat /etc/group` |
| Delete group | `sudo groupdel grp` |

---

## 🧪 Mini Lab

```bash
sudo useradd -m alice && sudo useradd -m bob
sudo passwd alice
sudo groupadd team
sudo gpasswd -a alice team
sudo gpasswd -a bob team
cat /etc/group | grep team
id alice
sudo userdel -r bob
```

## ❓ Recall Questions

<details><summary>1. Why does useradd need -m?</summary>To create the user's home directory.</details>
<details><summary>2. Where are users and groups stored?</summary>/etc/passwd and /etc/group.</details>
<details><summary>3. gpasswd -a vs -M?</summary>-a adds one user; -M sets the full member list.</details>
<details><summary>4. Why use groups?</summary>Manage permissions for many users at once.</details>

[⬅ Module 2](../02-system-commands-and-packages/README.md) · [Roadmap](../../README.md) · [Next: Module 4 ➡](../04-file-permissions/README.md)
