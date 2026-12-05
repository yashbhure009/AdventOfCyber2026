# Advent of Cyber 2026 - Day 4: Home Alone

**Platform:** TryHackMe  
**Topic:** Linux command line basics and local enumeration

## Scenario

McSkidy logs in to an unfamiliar machine, `ECTO1-WEB`, using old credentials. It turns out to be her own forgotten project, left running unattended for over a year. The goal is to work out what the machine is, what it runs, and which secret was left behind.

## 1. Where am I?

```bash
pwd        # /home/mcskidy
ls         # notes.txt
```

`pwd` prints the current directory and `ls` lists its contents. `ls -l` adds permissions, size and date, and `ls -a` includes hidden files.

## 2. Who and what is this?

```bash
whoami     # mcskidy
hostname   # ECTO1-WEB
uptime -p  # up 397 days, 16 hours, 51 minutes
```

The hostname is familiar, and the uptime shows the box has not been rebooted in more than a year.

## 3. The old note

```bash
cat notes.txt
```

The dated entries describe the development of a chatbot-like project named **ECTO1**. Two lines stand out:

- It was left running over the holidays.
- "Add guardrails" was still on the TODO list.

## 4. System health check

```bash
lsb_release -a            # Ubuntu 24.04.4 LTS (noble)
free -h                   # 435Mi RAM, no swap
df -h                     # root disk 88% used (2.5G free)
systemctl status          # State: degraded, 1 failed unit
systemctl status apache2  # active (running)
```

Findings:

- The disk is filling up, which McSkidy puts down to missing log rotation.
- The system is in a `degraded` state.
- An Apache web server is still running.

## 5. Finding the ghost

Apache content usually lives under `/var/www/`.

```bash
cd /var/www/
ls                # ecto1  html
cd ecto1
ls                # call-ecto1.sh  index.html  quotes.txt
cat call-ecto1.sh | less
```

`call-ecto1.sh` is a dual CLI/CGI Bash script. ECTO1 has no real AI behind it, only keyword pattern matching. The script also contains a hardcoded secret.

The pipe (`|`) sends the output of `cat` into `less` so it can be scrolled. Press `q` to exit. Running `less call-ecto1.sh` directly does the same job.

## Answer

**What is the secret revealed in the script file?**

`THM{REDACTED}`

## Takeaways

- **Enumerate first.** User, host, uptime, OS, resources and services give a quick picture of an unknown machine.
- **Never hardcode secrets in scripts,** especially ones sitting in a web directory.
- **Forgotten servers are a risk.** Nobody is watching, patching or rotating logs on them.
- **Keep an asset inventory** and decommission what you no longer use.
