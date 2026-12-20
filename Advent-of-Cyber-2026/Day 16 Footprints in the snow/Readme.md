# 🎄 Advent of Cyber 2026 — Day 16: Footprints in the Snow

**Category:** Incident Detection / SSH Brute-Force Analysis  
**Difficulty:** Beginner  
**Tools:** SSH, grep, Linux Authentication Logs  
**Theme:** Blackout Week — Investigating a Compromised Server

---

## 📖 Overview

The GET Bandits have found a forgotten server connected to Wareville's network and are trying to break into it. McSkidy's SOC detected hundreds of failed login attempts from an unknown machine before the system was compromised.

Your mission is to log into the compromised server via SSH, investigate the authentication logs, determine whether the brute-force attack succeeded, and recover the credentials the attackers used.

## 🎯 Learning Objectives

- Understand what SSH is and how remote authentication works.
- Learn how attackers perform password brute-force attacks against SSH services.
- Recognise brute-force activity inside authentication logs.
- Understand how to defend SSH servers against password attacks.

## 🖥️ Setup

Start the Lab Machine and AttackBox (or connect via VPN).

**Credentials provided:**

| Field | Value |
|---|---|
| Username | `analyst` |
| Password | `Analyst123!` |
| IP Address | `MACHINE_IP` |

**Connect via SSH:**

```bash
ssh analyst@MACHINE_IP
# Password: Analyst123!
```

---

## 📦 Task 2: SSH Authentication Basics

SSH is a protocol that lets users securely connect to another computer over a network. The server verifies identity through authentication — usually a username and password.

### How SSH Authentication Works

| Step | Description |
|---|---|
| 1. Connection | User connects to the SSH service. |
| 2. Username | User provides the account name. |
| 3. Password | User provides a password to prove ownership. |
| 4. Verification | Server checks whether credentials are correct. |
| 5. Access | A successful login creates a remote shell session. |

### Password vs. Key Authentication

| Method | Strength | Weakness |
|---|---|---|
| Password | Simple and easy to deploy. | Can be guessed through brute-force attacks. |
| SSH Keys | Strong cryptographic protection. | Requires careful key management. |

### Why Attackers Target SSH

A successful SSH login gives the attacker a real account on the system — a remote command line where they can:

- Explore files.
- Steal information.
- Install malicious tools.
- Move deeper into the network.

---

## 🔨 Task 3: The Threat Actor's Side — Brute-Force Attacks

A brute-force attack is a method where an attacker attempts many possible passwords until the correct one is found. The attacker does not need to know the password beforehand — they rely on repeated guesses and automation.

### How SSH Brute-Force Attacks Work

The attacker needs three pieces of information:

1. **Target server:** IP address or hostname running SSH.
2. **Username:** The account they want to access.
3. **Password list:** Common or stolen passwords to test.

### Automating the Attack with Hydra

`hydra` is a fast login cracker that supports SSH, FTP, HTTP, and more.

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

| Option | Meaning |
|---|---|
| `-l` | Specifies the username to test. |
| `-P` | Provides a file containing password guesses. |
| `ssh://` | Specifies the service being tested. |
| `server_ip` | The target machine address. |

### Why Brute-Force Attacks Succeed

- **Password strength:** Short and common passwords are easier to guess.
- **Password reuse:** A leaked password from another service may work on SSH.
- **Available information:** Knowing usernames or organisation details helps narrow guesses.
- **Automation:** Tools like Hydra perform thousands of attempts much faster than a human.

**Question:** Which tool do attackers regularly use for brute-force attacks?

**Answer:** `hydra`

---

## 🔍 Task 4: Ready to Detect — Reading Authentication Logs

Every SSH login attempt is recorded in authentication logs. On Linux systems, SSH events are stored in `/var/log/auth.log` (or rotated versions like `/var/log/auth.log.1`).

### Understanding Log Entries

| Log Entry | Meaning |
|---|---|
| `Failed password` | A login attempt was made, but the password was incorrect. |
| `invalid user` | The username does not exist on the system. |
| `Accepted password` | A successful password login occurred. |

### Spotting Brute-Force Behaviour

Warning signs include:

- The same IP address making many login attempts.
- Repeated attempts against the same username.
- Attempts against many different usernames.
- A successful login after many failures.

### Filtering Logs Efficiently

**Search for failed logins:**

```bash
grep "Failed password" /var/log/auth.log.1
```

**Search for successful logins:**

```bash
grep "Accepted password" /var/log/auth.log.1
```

---

## 🕵️ Task 5: Investigating the Compromised Server

Now log into the server and investigate `/var/log/auth.log.1`.

### Step 1: Confirm the Brute-Force Attack

```bash
grep "Failed password" /var/log/auth.log.1 | head -20
```

You will see a large number of `Failed password` entries, all from the same source IP.

**Question:** Was the server actually under a brute-force attack? (Yea/Nay)

**Answer:** `Yea`

### Step 2: Identify the Attacking IP

```bash
grep "Failed password" /var/log/auth.log.1 | grep -oP "from \K\S+" | sort | uniq -c | sort -rn
```

The IP with the highest count is the attacker.

**Question:** Which IP address was used for the brute-force attack?

**Answer:** `192.168.130.54`

### Step 3: List the Targeted Usernames

```bash
grep "Failed password" /var/log/auth.log.1 | grep -oP "for (invalid user )?\K\S+" | sort -u
```

**Question:** Which users were targeted by the brute-force attack? List them in alphabetical order.

**Answer:**
- `it-admin`
- `it-backup`
- `it-support`

### Step 4: Determine Which Account Actually Exists

```bash
grep "Failed password" /var/log/auth.log.1 | grep "invalid user"
```

The invalid user entries indicate usernames that do not exist on the system. Only the account that is not marked as invalid is the real one.

**Question:** Which of the user accounts actually exists on the system?

**Answer:** `it-support`

### Step 5: Find the First Successful Login Time

```bash
grep "Accepted password" /var/log/auth.log.1
```

You will see a line like:

```text
2026-07-28T10:27:29 ... Accepted password for it-support from 192.168.130.54 ...
```

The timestamp is the moment the password was cracked.

**Question:** When was the active user's password first cracked during the brute-force attack?

**Format:** `YYYY-MM-DD HH:MM:SS`

**Answer:** `2026-07-28 10:27:29`

---

## 🧠 Key Takeaways

### Attacker View

- Brute-force does not break SSH encryption — it exploits weak passwords.
- Hydra automates thousands of login attempts in seconds.
- A single valid credential gives the attacker a real shell on the system.

### Defender View

- Use SSH keys instead of passwords where possible.
- Enforce strong password policies — long, unique, and not reused.
- Rate-limit or lock accounts after repeated failed attempts.
- Monitor `/var/log/auth.log` for patterns: same IP, many failures, then a success.
- Deploy Fail2ban or similar tools to automatically block brute-force sources.
- Restrict SSH access by IP allowlist or VPN.
- Disable password authentication for accounts that only need key-based access.

---

## ✅ Final Answer Summary

| Question | Answer |
|---|---|
| Which tool do attackers regularly use for brute-force attacks? | `hydra` |
| Was the server actually under a brute-force attack? (Yea/Nay) | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted by the brute-force attack? | `it-admin`, `it-backup`, `it-support` |
| Which of the user accounts actually exists on the system? | `it-support` |
| When was the active user's password first cracked? | `2026-07-28 10:27:29` |

---

**🎯 Day 16 Complete — Footprints in the Snow**

*Learn to detect the footprints attackers leave behind. Every failed login is a clue, and every successful login deserves investigation.*
