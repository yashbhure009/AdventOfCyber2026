# 🎄 Advent of Cyber 2026 — Day 21: Top To The Stairs

> **Category:** Linux Privilege Escalation / CVE-2025-32463  
> **Difficulty:** Medium  
> **Tools:** SSH, sudo, Bash, gcc  
> **Theme:** Final Stand — climbing from a low-privilege foothold to root on Techo's relay box

---

## 📖 Overview

The SOC hall goes quiet. Echo reveals the truth: the entire December campaign was a single authorized penetration test signed off by a TBFC employee who forgot about it. Every intrusion was authorized.

Then a monitor flares red: **TECHO: ROGUE**. Echo's own partner has gone rogue. The attack is now real, and Techo has reclaimed root on `techo-relay` — the same grid relay box McSkidy fought to take back during the blackout.

McSkidy and Echo go on the offensive. They have a foothold on Techo's box: a working login for the low-privilege account `bandit-hunter` with password `CatchMeIfYouCan`. But a foothold is not ownership. The grid override Techo holds, and the files that show where he went next, sit behind root-only permissions.

This room is the climb from ordinary user to full administrative control.

---

## 🎯 Learning Objectives

- Understand what privilege escalation is, and why a low-privilege foothold is not the same as controlling a machine
- Understand how trusted, privileged Linux components can become the route to root
- Enumerate a machine to find and confirm a weakness before exploiting it
- Escalate from an ordinary user to root, verify it, and understand the defense

---

## 🖥️ Setup

1. Start the **Lab Machine** and **AttackBox**.
2. Connect via SSH:

```bash
ssh bandit-hunter@MACHINE_IP
# Password: CatchMeIfYouCan
```

---

## 🪜 Task 2: From Foothold to Root

### What is Privilege Escalation?

**Privilege escalation** is moving from a lower-permission account to a higher-permission one by abusing a flaw or misconfiguration.

- **Vertical escalation** — moving straight up from an ordinary account to the admin account on the same machine.
- **Horizontal escalation** — moving sideways into another account at the same permission level.

At the top of the ladder sits **root** (UID 0), the all-powerful Linux account that can read, write, or run anything.

### The SUID Mechanism

Normally a program runs with the privileges of the person who launched it. The **SUID (set user ID)** bit changes that: when set, the program runs with the privileges of the **file's owner** instead.

```bash
ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

The `s` where `x` would normally be means SUID is set. Because `/usr/bin/passwd` is owned by root, any user who runs it briefly gains root's power — just long enough to update their password. This is deliberate and safe. It becomes dangerous when a SUID program can be tricked into running arbitrary commands.

### When Trusted Tools Become the Way In

Two named examples of flaws in trusted, default-installed components:

- **PwnKit (CVE-2021-4034)** — a bug in `pkexec`, part of polkit, which ships by default on major Linux distributions and runs with full admin power. Any ordinary user could turn it into complete control. The flaw had been present since 2009.
- **Baron Samedit (CVE-2021-3156)** — a flaw in how `sudo` parsed its arguments, letting almost any local user become root without a password.

The pattern: the route to root was not an exotic kernel exploit. It was a trusted, everyday tool with a hidden flaw. Attackers find the door someone left unlocked.

Techo's relay box runs a specific, recent, critically flawed version of **sudo** — the same trusted tool Baron Samedit abused.

### Answers

| Question | Answer |
|---|---|
| What is the name of the all-powerful Linux account, the one with user ID 0? | **root** |
| The Baron Samedit flaw abused the very command people trust to safely run things as an administrator. What is that command? | **sudo** |
| When the SUID bit is set on a program, it runs with the privileges of the file's ___, not the person who launched it. | **owner** |
| Moving straight up from an ordinary account to the admin account is called ___ privilege escalation. | **vertical** |

---

## 🔍 Task 3: Finding the Weakness

### Enumeration First, Exploitation Second

Experienced attackers gather facts before touching anything. You cannot pick the right key until you know the shape of the lock.

### Step 1: Who am I?

```bash
id
```

Output:

```text
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

We are UID 1001, an ordinary account. No special groups, and critically, **no sudo group membership**.

### Step 2: Read the sudo version

```bash
sudo --version
```

Output:

```text
Sudo version 1.9.15p5
```

**1.9.15p5** sits inside the vulnerable range for **CVE-2025-32463**, which affects sudo releases **1.9.14 through 1.9.17**.

### Step 3: Check sudo permissions

```bash
sudo -l
```

Output:

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

`bandit-hunter` is not permitted to run anything through sudo. On an ordinary box, this means the account is a dead end for sudo abuse. Here, it does not — and understanding why is the heart of the vulnerability.

### Why CVE-2025-32463 Hands Out Root

sudo is itself a SUID-root binary. The bug is in sudo's own decision-making, not in a file left lying around.

The abused option is **`--chroot`** (short form **`-R`**). Normally `--chroot` tells sudo to treat a named directory as the fake root of the filesystem. The flaw is one of ordering: **sudo resolves paths inside that user-controlled fake root before it checks the sudoers policy that should authorize the request.**

An attacker builds a fake root directory, then plants a malicious **`nsswitch.conf`** inside it. That file normally lives in `/etc` and tells the system where to look up users, groups, and hosts. The rogue copy points those lookups at an attacker-supplied shared object. When sudo resolves paths against the fake root, it loads that library as root and runs the attacker's code. **No sudoers entry required** — which is why the `sudo -l` refusal is irrelevant.

### The Fix and the Defense

The sudo maintainers patched this in release **1.9.17p1**. Upgrading past the vulnerable range closes the flaw outright. Alongside patching, **least privilege** is the standing defense: keep accounts and options trimmed to only what is genuinely needed.

### Answers

| Question | Answer |
|---|---|
| What sudo version is installed on Techo's box? | **1.9.15p5** |
| Which sudo command-line option does CVE-2025-32463 abuse to escalate to root? | **--chroot** (or **-R**) |
| The exploit places a malicious configuration file inside the fake root directory so that sudo loads an attacker-supplied library as root. What is the filename? | **nsswitch.conf** |
| Which sudo release fixed CVE-2025-32463? | **1.9.17p1** |

---

## 🧗 Task 4: The Climb

### Meet the Exploit

Echo left two files in the home directory:

- **`library.c`** — the source for a rogue shared object. Its only job is one function marked as a constructor, which runs automatically the instant the library is loaded. That function calls `setreuid(0,0)` and `setregid(0,0)` to become root, then launches `/bin/bash`.
- **`exploit.sh`** — the driver script that builds the trap and pulls the trigger.

You can inspect them with `nano library.c` and `nano exploit.sh` (exit with `Ctrl+X`).

### How `exploit.sh` Works

1. Creates a scratch directory and builds a fake root inside it, copying `/etc/group` in so group lookups keep resolving normally.
2. Plants a malicious `nsswitch.conf` in that fake root that tells the system to look up passwords from a directory we own.
3. Compiles `library.c` into a rogue shared object named to match that lookup.
4. Fires the trigger: `sudo -R woot woot`, pointing sudo's chroot resolution at our fake root so it loads that rogue library, and its constructor runs with root's privileges.

### Run the Exploit

```bash
cd ~
./exploit.sh
```

Watch the prompt:

```text
root@techo-relay:/#
```

The `$` that marks an ordinary user became a `#`, and the username is now `root`.

### Confirm Root

Never trust a changed prompt alone. Confirm it:

```bash
id
```

Output:

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

In Task 3, `id` returned `uid=1001(bandit-hunter)`. Now it reads `uid=0(root)`, with `bandit-hunter`'s old group trailing along as a supplementary group.

### Capture the Flag

```bash
cat /root/flag.txt
```

**🚩 Final Flag:** `THM{Priv_escing_to_the_grid}`

---

## 🧠 Key Takeaways

**Attacker view:**
- A foothold is not ownership. Privilege escalation is the bridge.
- Enumerate first: `id`, `sudo --version`, `sudo -l`. Understand the lock before picking the key.
- A trusted, privileged component running a vulnerable version is the route to root.
- CVE-2025-32463 abuses `--chroot` path resolution before policy check.
- The malicious `nsswitch.conf` in a fake root loads an attacker-supplied library as root.
- Confirm root with `id`, not just a changed prompt.

**Defender view:**
- Patch sudo past **1.9.17p1** to close CVE-2025-32463.
- Apply least privilege: keep accounts and options trimmed to only what is needed.
- Monitor for unusual `sudo -R` / `--chroot` usage.
- Do not rely on `sudo -l` refusals as a security boundary when the binary itself is flawed.
- The order is always: **enumerate, understand, exploit, verify**.

---

## ✅ Final Answer Summary

| Task | Question | Answer |
|---|---|---|
| 2 | All-powerful Linux account with UID 0 | **root** |
| 2 | Command abused by Baron Samedit | **sudo** |
| 2 | SUID runs with privileges of the file's ___ | **owner** |
| 2 | Moving straight up to admin account is ___ escalation | **vertical** |
| 3 | Sudo version installed | **1.9.15p5** |
| 3 | Option abused by CVE-2025-32463 | **--chroot** (or **-R**) |
| 3 | Malicious config filename in fake root | **nsswitch.conf** |
| 3 | Sudo release that fixed CVE-2025-32463 | **1.9.17p1** |
| 4 | Final flag from `/root/flag.txt` | **THM{Priv_escing_to_the_grid}** |
