# 🎄 Advent of Cyber 2026 — Day 20: Casing the Joint

> **Category:** Network Reconnaissance / Port Scanning / Port Knocking  
> **Difficulty:** Beginner  
> **Tools:** `nmap`, `netcat (nc)`, `curl`  
> **Theme:** Blackout Week — mapping the seized power grid server to find Techo's hidden control channel

---

## 📖 Overview

Techo has seized Wareville's power grid control server and locked down access. McSkidy and Echo are done playing defence. Step one of the offensive is **casing the joint**: find the hidden control channel Techo is using to maintain access to the grid.

This room teaches the core reconnaissance workflow:

**default TCP scan → full port scan → web dashboard inspection → service version detection → banner grabbing → UDP scanning → port knocking → connecting to the hidden channel**

---

## 🎯 Learning Objectives

- Run a basic TCP port scan with `nmap` and interpret results
- Use `-p-` to scan all 65,535 TCP ports
- Detect service names and version strings with `-sV`
- Grab a raw service banner using `netcat (nc)`
- Run a UDP scan with `nmap -sU` and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

---

## 🖥️ Setup

1. Start the **Lab Machine** and **AttackBox**.
2. Target IP in this walkthrough: `10.48.148.242` (replace with your lab IP).

---

## 🔍 Task 2: A Knock Before Christmas

### Step 1: Default TCP Scan

```bash
nmap 10.48.148.242
```

By default, Nmap scans the 1,000 most common TCP ports.

**Output:**

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy
```

Four open TCP ports. The service column is Nmap's best guess based on well-known port assignments — not always accurate.

### Step 2: Full TCP Scan (`-p-`)

```bash
nmap -p- 10.48.148.242
```

This scans all 65,535 TCP ports and catches services hiding on unusual ports.

**Output:**

```text
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
1225/tcp filtered slinkysearch
3000/tcp open     ppp
8080/tcp open     http-proxy
```

**Port 1225 is `filtered`** — it exists but is gated behind a firewall rule. That is the control channel.

### Step 3: Read the Power Grid Operations Dashboard (Port 80)

```bash
curl http://10.48.148.242
```

Or open a browser and view the page source. The HTML contains a comment left behind by the bandits:

```html
<!-- grid relay still broadcasting on UDP 40311, kill it later -->
```

That is the hint: there is a UDP service broadcasting on port `40311`.

### Step 4: Service and Version Detection on Port 8080

```bash
nmap -sV -p 8080 10.48.148.242
```

**Output:**

```text
8080/tcp open  http-proxy GridManager/1.6.1
```

**GridManager 1.6.1** — old grid management software. A penetration tester immediately checks known vulnerability databases for CVEs against this version.

### Step 5: Banner Grabbing Port 3000 with Netcat

```bash
nc 10.48.148.242 3000
```

The service sends a banner immediately:

```text
+--------------------------------------------------+
|                 Techo-Relay v3.1                 |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |
|  FLAG: THM{b4nd1t_c0mms_l3ak3d}                  |
|                                                  |
+--------------------------------------------------+
```

**🚩 Flag 1:** `THM{b4nd1t_c0mms_l3ak3d}`

Press `Ctrl + C` to close the connection.

### Step 6: UDP Scanning the Grid Relay Beacon (Port 40311)

```bash
sudo nmap -sUVC -p 40311 10.48.148.242
```

| Flag | Meaning |
|---|---|
| `-sU` | UDP mode |
| `-V` | Service versioning |
| `-C` | Run default scripts |

The Grid Relay Beacon responds with the port-knock sequence:

```text
**** GRID RELAY BEACON ****
Wareville Power-Grid Relay Frequency 40311

You have found the grid relay broadcast!
The control channel is locked down.

To open the control channel (port 1225),
knock in order: 24, 12, 2026

**** END TRANSMISSION ****
```

**The knock sequence is: 24 → 12 → 2026.**

### Step 7: Port Knocking to Open Port 1225

```bash
nmap -Pn -n -p 24 10.48.148.242 && nmap -Pn -n -p 12 10.48.148.242 && nmap -Pn -n -p 2026 10.48.148.242
```

| Flag | Meaning |
|---|---|
| `&&` | Run each command strictly in order — the knock daemon expects the sequence in order |
| `-Pn` | Skip host discovery |
| `-n` | Skip DNS resolution — makes each scan complete almost instantly |

Verify the port is now open:

```bash
nmap -p 1225 10.48.148.242
```

**Output:**

```text
1225/tcp open  slinkysearch
```

### Step 8: Connect to Port 1225 — The Way In

```bash
nc 10.48.148.242 1225
```

The service confirms access:

```text
+--------------------------------------------------+
|    *** TECHO'S RELAY UNLOCKED - ACCESS OK ***    |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |
|   FLAG: THM{f0und_th3_w4y_1n}                    |
|                                                  |
|   Next stop: take back the grid.                 |
|         -- keep going, McSkidy                   |
+--------------------------------------------------+
```

**🚩 Flag 2:** `THM{f0und_th3_w4y_1n}`

Press `Ctrl + C` to close the connection.

---

## 🧠 Key Takeaways

**Attacker / Recon view:**
- Default `nmap` scans the top 1,000 ports — always follow with `-p-` to catch services on unusual ports.
- `filtered` means a firewall is blocking the port — it exists but is gated.
- Read web dashboards carefully — comments and UI text often leak hints.
- `-sV` reveals real service names and versions — check for CVEs against old versions.
- `nc` grabs raw banners — some services leak flags or credentials immediately.
- UDP scanning is slower and less definitive because UDP is connectionless.
- Port knocking: the firewall watches for a specific sequence of connection attempts. Use `-Pn -n` and `&&` to make the sequence fast and ordered.

**Defender view:**
- Do not leave hints in HTML comments or dashboard text.
- Do not expose management software versions unnecessarily.
- Port knocking is security through obscurity — it delays but does not stop a determined attacker.
- Patch old software (GridManager 1.6.1) before it becomes the weak point.
- Monitor for sequential connection attempts to closed ports — that is the signature of port knocking.
- Banner grabbing is trivial — do not leak sensitive data in service banners.

---

## ✅ Final Answer Summary

| Question | Answer |
|---|---|
| How many TCP ports were open on the initial nmap scan? | **4** |
| What version string does the service on port 8080 report? | **GridManager/1.6.1** |
| What flag does the Techo-relay service on port 3000 reveal in its banner? | **THM{b4nd1t_c0mms_l3ak3d}** |
| What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | **24, 12, 2026** |
| Which TCP port opens after a successful knock? | **1225** |
| What is the final flag from the uncovered service? | **THM{f0und_th3_w4y_1n}** |
