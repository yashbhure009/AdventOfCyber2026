# 🎄 Advent of Cyber 2026: Day 8, Behind Every Door

> Learn directory brute-forcing with Gobuster to take control of a website.

**Topics:** Hidden directories · Directory brute-forcing · Gobuster · Exposed configuration files · Admin panel access

---

## 📖 Overview

The GET Bandits, Echo and Techo, don't kick down doors. They click around websites until they find the one door nobody remembered to lock. Their next target looks like **The Wareville Gazette**, the town's local newspaper site. McSkidy wants to check the site herself first, to see what is hiding behind the homepage.

**Learning objectives**

- Explain what a "hidden" web page or folder is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log in to an admin panel

## 🧰 Setup

| Component | Purpose |
|---|---|
| Target VM (Start Lab Machine) | The Wareville Gazette web server, ready after about 2 minutes |
| AttackBox | A browser-based attacking machine with Gobuster and wordlists preinstalled |

Open `http://MACHINE_IP/` in the AttackBox browser. The IP addresses in this writeup are from my session and will be different in yours.

> ⚠️ Only run tools like Gobuster against systems you own or are explicitly authorised to test, such as this lab machine.

---

## 🚪 Task 2: What is a hidden folder?

A website is just files and folders on a server. The homepage is one file, and pages like "About Us" or "Contact" are other files or folders.

Developers don't link everything publicly. Examples of things that exist but have no sign on the door:

- an admin login page
- a folder of backup files
- a settings file a developer forgot to delete

These pages work if you type the address directly, even though nothing on the homepage links to them.

### Directory brute-forcing

Instead of guessing `/admin`, `/staff` and `/backup` by hand, a tool tries thousands of common names automatically and reports which ones exist. This is **directory brute-forcing**.

| Method | How it works | Speed |
|---|---|---|
| **Dictionary attack** | Tries likely names from a wordlist first | Fast, and works often enough. Gobuster does this. |
| **Pure brute-force** | Tries every possible combination in order | Slow, but eventually guaranteed |

---

## 🛠️ Task 3: Using Gobuster

### Step 1: Scan for directories

```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

| Part | Meaning |
|---|---|
| `dir` | Directory and file enumeration mode |
| `-u` | The target URL |
| `-w` | The wordlist to try |

**Result**

```text
/.hta                 (Status: 403)
/.htaccess            (Status: 403)
/.htpasswd            (Status: 403)
/admin                (Status: 301) [--> http://TARGET_IP/admin/]
/index.html           (Status: 200)
/server-status        (Status: 403)
```

How to read the status codes:

| Status | Meaning |
|---|---|
| `200` | The page exists and loaded |
| `301` | Redirect. `/admin` redirects to `/admin/`, so the folder exists. |
| `403` | Forbidden. The path exists, but access is denied. |

The important finding is **`/admin`**, an admin panel that isn't linked from the homepage.

### Step 2: Look for configuration files

Gobuster can also try file extensions. I added `-x env`, to look for `.env` files:

```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

This turned up one new and very interesting result:

```text
/config.env           (Status: 200) [Size: 76]
```

A `200` on a configuration file means it can be downloaded by anyone.

### Step 3: Read the exposed file

Opening `http://TARGET_IP/config.env` in the browser showed:

```text
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=<redacted in this writeup>
```

The developer left the admin username and password in a file anyone could download.

### Step 4: Log in to the admin panel

Opening `http://TARGET_IP/admin/` and logging in with the exposed credentials gave access to the dashboard, which showed the flag.

---

## ✅ Answers

<details>
<summary>⚠️ Spoilers: click to reveal</summary>

| Question | Answer |
|---|---|
| What do we call it when a tool tries thousands of folder or file names to find unlinked ones? | `Directory brute-forcing` |
| Path of the hidden admin panel Gobuster discovered | `/admin` |
| Admin password disclosed in `config.env` | `Gazette2026!` |
| Flag after logging in to the admin dashboard | `THM{REDACTED}` |

</details>

---

## 🧠 Key Takeaways

**Attacker view**

- **Hidden is not secure.** A page nobody links to still works if you type the address.
- **Enumerate first.** Finding `/admin` and `config.env` took a single tool and a standard wordlist.
- **Extensions matter.** The first scan missed `config.env`. Adding `-x env` found it.
- **Read status codes.** `200` and `301` show something exists, and `403` shows something exists but is protected.

**Defender view**

- **Never store configuration or secrets in the web root.** Files like `.env` should sit outside publicly served folders.
- **Block access to sensitive files** in the web server configuration, and keep backups and test files off production servers.
- **Don't rely on obscurity.** Protect `/admin` with strong authentication, MFA and IP restrictions, not just a hidden URL.
- **Rotate exposed secrets.** Once a password has been served publicly, it is compromised.
- **Watch the logs.** Gobuster's default User-Agent is `gobuster/3.6`, and it sends thousands of requests quickly, mostly returning `404`. That pattern is easy to detect.

## 🔗 What's Next

The story continues with the GET Bandits' web attacks. The next days build on these web fundamentals.

---

*Writeup for learning purposes, based on a TryHackMe Advent of Cyber 2026 lab. The flag is redacted on purpose.*
