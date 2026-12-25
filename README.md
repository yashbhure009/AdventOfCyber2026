# 🎄❄️ Advent of Cyber 2026 — The Complete Wareville Chronicle ❄️🎄

### By Yash Bhure

> *Welcome to Wareville. The town is empty, the SOC hall runs on backup power, and somewhere out there the GET Bandits — Echo and Techo — are rewriting the rules of Christmas. This repo is the full trail: 24 days, 10 side quests, and one bonus clinic break-in, documented analyst-style from the first disabled account to the final root shell on the mountain.*

**Author:** Yash Bhure ([yashbhure009](https://github.com/yashbhure009)) · **Event:** TryHackMe Advent of Cyber 2026 · **Status:** ✅ Complete (24/24 days, 10/10 side quests, bonus room)

---

## 🧭 How to use this repo

This is the **master index**. Every writeup lives in its own file; this page exists to connect them, summarise what each one teaches, and tell the whole story end-to-end so you don't have to open 35 files to understand the shape of the month.

```
AdventOfCyber2026/
├── Advent-of-Cyber-2026/              ← 24 daily writeups (Day 01 – Day 24)
├── Advent-of-Cyber-2026(SideQuests)/  ← 10 side quest writeups + 1 bonus clinic room
└── README.md                          ← you are here
```

Jump straight to what you need:

- 🎯 [The story so far](#-the-story-so-far) — the plot, for readers who want the *why*
- 📅 [Daily Missions](#-daily-missions-day-01--day-24) — all 24 days, grouped by week, with one-line takeaways
- 🧩 [Side Quests](#-side-quests) — 10 standalone boot2root / cloud / AI challenges, hardest-first
- 🩺 [Bonus Room](#-bonus-room) — Doctor's Orders (DICOM + privesc)
- 🏆 [Skills index](#-skills-index) — "I want to learn X, which writeup teaches it?"
- 🏁 [The end goal](#-the-end-goal) — what all of this was actually building toward
- 🔗 [Redirects / quick links](#-redirects--quick-links) — flat link table, every file, one click away

---

## 🎯 The story so far

Wareville empties out overnight. Every resident gets the same email — *A Fully Paid December Off* — and leaves. McSkidy, alone in the SOC hall on backup power, has to work out what happened and who did it.

The trail runs in four acts:

1. **Weeks 1–2 — Reconnaissance & the human attack surface.** Account auditing, password hygiene, phishing, OSINT, LLM-assisted triage, then straight into the web fundamentals (HTML/DNS/HTTP, Gobuster, IDOR, SQLi, prompt injection, race conditions) that the attackers — later revealed as **the GET Bandits, Echo and Techo** — used to walk through Wareville's web apps one by one.
2. **Week 3 — Blackout Week.** The power goes out. McSkidy builds a SOC workflow from scratch: SIEM triage, info-stealer malware, Wireshark packet forensics, SSH brute-force hunting, file carving and steganography, and a full Living-Off-the-Land (LOTL) Windows intrusion reconstruction.
3. **Week 4 — Final Stand.** The twist: the whole campaign was an *authorised* penetration test — until Techo goes rogue mid-engagement. McSkidy and Echo go on the offensive: port knocking, Linux privilege escalation (CVE-2025-32463), AI agent hijacking (indirect prompt injection), and an AWS IAM role-chaining finale to retake the power plant.
4. **Day 24 — The Final Showdown.** A Peggle-style boss revision game testing everything from Weeks 1–4, followed by **10 side quests** of escalating (and eventually *insane*) difficulty that take the same themes — web, cloud, AI, Active Directory, automotive CAN bus, memory forensics — several levels deeper than the daily rooms ever go.

Every day builds on the last. The GET Bandits' tradecraft is consistent throughout: **personalised phishing → web app foothold → living off the land → scope violations when the "test" turns real**. Read the days in order once, and the side quests make a lot more sense.

---

## 📅 Daily Missions (Day 01 – Day 24)

### Week 1 — Who's Home? (Account & Human Security)

| Day | Title | Topic | Key takeaway |
|---|---|---|---|
| 01 | [Who's Home?](Advent-of-Cyber-2026/Day%2001%20Whos%20Home/Readme.md) | Account auditing, Windows Event Logs | Audit accounts and admin groups regularly — an intruder is invisible until you check who's actually there. Know `4720` (account created) and `4624` (logon). |
| 02 | [Key Under the Mat](Advent-of-Cyber-2026/Day%2002%20Key%20Under%20The%20Mat/Readme.md) | Password security, MFA | Length beats complexity. Reused passwords turn one breach into many — use a password manager and MFA. |
| 03 | [Gone Phishing](Advent-of-Cyber-2026/Day%2003%20Gone%20Phishing/Readme.md) | Phishing awareness, email analysis | Read the real sender address and the real link destination, not the display name. No link ≠ no threat (gift-card scams). |
| 04 | [Home Alone](Advent-of-Cyber-2026/Day%2004%20Home%20Alone/Readme.md) | Linux CLI basics, local enumeration | `pwd`/`whoami`/`uptime`/`systemctl status` first on any unknown box. Never hardcode secrets in scripts sitting in a web root. |
| 05 | [Open House](Advent-of-Cyber-2026/Day%2005%20Open%20House/Readme.md) | OSINT | `robots.txt` is not access control. Strip metadata before publishing files; watch for username reuse across sites. |
| 06 | [The Machine Behind the Message](Advent-of-Cyber-2026/Day%2006%20hLLM%20Alone/Readme.md) | LLMs, next-token prediction, AI-assisted analysis | LLMs predict, they don't understand — hallucination is structural, not a bug to patch. Fluent ≠ accurate. Defenders can use the same tools attackers do. |
| 07 | [Home (Page) Alone](Advent-of-Cyber-2026/Day%2007%20Home%28Page%29%20Alone/Readme.md) | HTML/CSS/JS, DNS, HTTP | A page is HTML+CSS+JS; DNS resolves names to IPs; GET reads, POST sends — the POST is the moment stolen data actually leaves. |

### Week 2 — The GET Bandits' Playbook (Web Exploitation)

| Day | Title | Topic | Key takeaway |
|---|---|---|---|
| 08 | [Behind Every Door](Advent-of-Cyber-2026/Day%2008%20Behind%20Every%20Door/Readme.md) | Directory brute-forcing (Gobuster) | Hidden ≠ secure. A page nobody links to still loads if you type the URL. Never ship `.env` files in the web root. |
| 09 | [One Number Away](Advent-of-Cyber-2026/Day%2009%20Next%20Door%20Neighbour/Readme.md) | IDOR, authN vs authZ | Authentication proves *who* you are; authorisation must check *what you're allowed to see* — on the server, every single request. Base64 ≠ encryption. |
| 10 | [Sneaking Past the Front Door](Advent-of-Cyber-2026/Day%2010%20Let%20MySelf%20In/Readme.md) | SQL injection, auth bypass | `' OR 1=1 --` turns a login check into "return every row." Fix: parameterised queries, always — never concatenate input into SQL. |
| 11 | [Say The Magic Words](Advent-of-Cyber-2026/Day%2011%20Say%20The%20Magic%20Word/Readme.md) | Direct prompt injection, LLM guardrails | A system prompt is not a security boundary — it's just more text in the same context window. Keep secrets *out* of the model entirely; enforce access control in the backend. |
| 12 | [Last Cookie Standing](Advent-of-Cyber-2026/Day%2012%20Last%20Cookie%20Standing/Readme.md) | Race conditions, TOCTOU | "Check-then-act" application logic breaks under concurrency. Enforce one-time rules with DB-level `UNIQUE` constraints and atomic transactions, not sequential code. |
| 13 | [The Town Goes Dark](Advent-of-Cyber-2026/Day%2013%20Neighbourhood%20Watch/Readme.md) | SOC/SIEM fundamentals, alert triage | An alert is a question, not a verdict. Separate observed evidence from assumptions, and escalate without naming an attacker you can't prove. **Flag:** `THM{EV1DENCE_B4_CL41MS}` |

### Week 3 — Blackout Week (SOC, Forensics & Malware)

| Day | Title | Topic | Key takeaway |
|---|---|---|---|
| 14 | [The Pickpocket](Advent-of-Cyber-2026/Day%2014%20The%20PickPocket/Readme.md) | Info stealers, malware types | Browser-saved passwords are decryptable because the unlock key lives on the same machine. A real password-manager vault (master password *not* stored locally) stops this cold. |
| 15 | [Who Turned Out the Lights?](Advent-of-Cyber-2026/Day%2015%20Who%20Turned%20Out%20the%20Lights%3F/Readme.md) | Wireshark, packet analysis | Filter → Follow Stream → read decoded headers. Basic Auth over plaintext HTTP is Base64, not encryption — anyone sniffing the wire reads it instantly. |
| 16 | [Footprints in the Snow](Advent-of-Cyber-2026/Day%2016%20Footprints%20in%20the%20snow/Readme.md) | SSH brute-force, auth.log analysis | Same IP + many failures + then a success = brute-force signature. Rate-limit, Fail2ban, and prefer SSH keys over passwords. |
| 17 | [Unwrap The Evidence](Advent-of-Cyber-2026/Day%2017%20Unwrap%20The%20Evidence/Readme.md) | File carving, EXIF, steganography | File extensions lie; magic bytes don't. A corrupted file is often just a damaged header — the data survives. `binwalk`/`strings` find what's hidden inside. |
| 18 | [Homemade](Advent-of-Cyber-2026/Day%2018%20HomeMade/Readme.md) | Living Off the Land (LOTL), Sysmon | Attackers don't need malware when `certutil`, `powershell -enc`, and `schtasks` are already signed by Microsoft. Watch *behaviour* (parent/child process chains), not just file hashes. |
| 19 | [The Signed Brief](Advent-of-Cyber-2026/Day%2019%20Battle%20Plan/Readme.md) | Pentest methodology, legal scope | Permission is what separates a security test from a crime. Smallest reversible action, then restore, stop, and report honestly — including what you *didn't* test. **Flag:** `THM{SC0PE_1S_THE_L1NE}` |

### Week 4 — Final Stand (Offense & Cloud)

| Day | Title | Topic | Key takeaway |
|---|---|---|---|
| 20 | [Casing the Joint](Advent-of-Cyber-2026/Day%2020%20Casing%20The%20Joint/Readme.md) | Nmap, port knocking, banner grabbing | `-p-` always, after the default top-1000 scan. `filtered` means a firewall is hiding something — port knocking delays attackers, it doesn't stop them. |
| 21 | [Top To The Stairs](Advent-of-Cyber-2026/Day%2021%20Top%20To%20The%20Stairs/Readme.md) | Linux privesc, CVE-2025-32463 (sudo `--chroot`) | A foothold is not ownership. Enumerate (`id`, `sudo -l`, `sudo --version`) before exploiting — a trusted SUID-root binary with a hidden flaw *is* the route to root. |
| 22 | [The Agent](Advent-of-Cyber-2026/Day%2022%20Booby-Trapped%20Invite/Readme.md) | Indirect prompt injection, AI agents | Direct prompt injection gets hardened against; indirect injection (hidden instructions in a calendar event an agent later ingests) bypasses it entirely — the attacker doesn't even need to be present. |
| 23 | [IAM Home Alone](Advent-of-Cyber-2026/Day%2023%20IAM%20Home%20Alone/Readme.md) | AWS IAM privilege escalation | Forgotten temporary accounts with `sts:AssumeRole` are quiet backdoors. Role-chaining (Audit role → Ops role) escalates read-only S3 access all the way to Lambda invocation. |
| 24 | [The Final Showdown](Advent-of-Cyber-2026/Day%2024%20Merry%20Christmas%2C%20Ya%20Filthy%20Animal/Readme.md) | Cumulative revision (boss game) | A Peggle-style physics/quiz hybrid testing all 4 weeks at once. No game over, no answer key — just whether the month's concepts stuck. **Flag:** `THM{A0C_2026_C0mpl3t3}` |

---

## 🧩 Side Quests

Standalone boot2root / cloud / AI challenges, each deeper and gnarlier than the daily rooms. Sorted easiest → hardest.

| # | Title | Category | Difficulty | Highlights |
|---|---|---|---|---|
| [SQ01](Advent-of-Cyber-2026%28SideQuests%29/SideQuest01.md) | The Unwinnable Game | Boot2Root | Easy | Forged client-side HMAC scoreboard → command injection → predictable password rotation → root via a watcher that trusts file ownership. 5 flags, one clean chain. |
| [SQ02](Advent-of-Cyber-2026%28SideQuests%29/SideQuest02.md) | Box Office | File Forensics | Medium | MP4 container forensics — a padding `free` atom hides an ELF polyglot game; solving its Sokoban puzzle programmatically (BFS) reveals the flag. |
| [SQ03](Advent-of-Cyber-2026%28SideQuests%29/SideQuest03.md) *(bonus)* | Doctor's Orders | OSINT + Privesc | Medium | See [Bonus Room](#-bonus-room) below. |
| [SQ04](Advent-of-Cyber-2026%28SideQuests%29/SideQuest04.md) | Hand-Me-Down | Windows RE / Privesc | Medium | License key recovered from a SYSTEM crash dump; a debug-mode file-trigger leaks a process handle; parent-process spoofing turns that handle into a SYSTEM shell. |
| [SQ05](Advent-of-Cyber-2026%28SideQuests%29/SideQuest05.md) | Silent Night | Network Forensics / Memory | Medium | Fermat-factor a weak 1024-bit RSA key to decrypt a TLS session, then reverse a side-loaded DLL in a memory image to reconstruct an RC4 token via XOR. |
| [SQ06](Advent-of-Cyber-2026%28SideQuests%29/SideQuest06.md) | The Matryoshka | Boot2Root + Nesting | Hard | 278 open ports, SSTI → Jinja2 `cycler` RCE → unsafe YAML deserialization in a build pipeline → restricted-shell escape via `vi` → Docker socket breakout to the real host. |
| [SQ07](Advent-of-Cyber-2026%28SideQuests%29/SideQuest07.md) | Peak 404 | Boot2Root + Multi-Path | Hard | Unicode homoglyph identity collision, MD5 length-extension forgery, integer-truncation heap leak, blind SQLi, symlink abuse, PID-reuse race, and a UAF + forged-policy-struct dual-key timing race for the summit flag. |
| [SQ08](Advent-of-Cyber-2026%28SideQuests%29/SideQuest08.md) | The Stream | AI & Cloud | Hard | Prompt-inject an AI code-review bot past its own secret redaction filter, mint an OIDC token, cross Azure → AWS federation trust, then carve a deleted AES key out of 4 KiB-aligned unallocated blocks in an EBS snapshot. |
| [SQ09](Advent-of-Cyber-2026%28SideQuests%29/SideQuest09.md) | Dashing Through the CAN-mas | Boot2Root | Insane | Stored PHP in SQLite via path traversal, a WAF Content-Type parsing mismatch, then pivoting onto a literal **vehicle CAN bus** over TCP and cracking a UDS security-access key derived from its own CRC32 seed. |
| [SQ10](Advent-of-Cyber-2026%28SideQuests%29/SideQuest10.md) | The Scaling of Mt. Ransummit | Network / Active Directory | Insane | Full enterprise AD chain: RBCD + S4U delegation abuse, cross-domain golden tickets with ExtraSIDs, rogue CA injection into `NTAuthCertificates` for PKINIT, SMB-tunneled C2, ending in a Shamir-style threshold-key vault unlock. |

---

## 🩺 Bonus Room

| Room | Title | Category | Highlights |
|---|---|---|---|
| [Bonus](Advent-of-Cyber-2026%28SideQuests%29/SideQuest03.md) | Doctor's Orders | OSINT + Privesc | A DICOM `InstitutionName` text field becomes a command-injection vector against a PACS imaging server; privesc to root abuses an unquoted `tar *` wildcard in a root cron job (`--checkpoint-action=exec=...`). |

---

## 🏆 Skills index

*"I want to learn X — which writeup teaches it?"*

| Skill | Where to look |
|---|---|
| Windows Event Logs & account auditing | [Day 01](Advent-of-Cyber-2026/Day%2001%20Whos%20Home/Readme.md) |
| Phishing triage & email header analysis | [Day 03](Advent-of-Cyber-2026/Day%2003%20Gone%20Phishing/Readme.md), [Day 06](Advent-of-Cyber-2026/Day%2006%20hLLM%20Alone/Readme.md) |
| OSINT recon | [Day 05](Advent-of-Cyber-2026/Day%2005%20Open%20House/Readme.md), [SQ03/Bonus](Advent-of-Cyber-2026%28SideQuests%29/SideQuest03.md) |
| Prompt injection (direct & indirect) | [Day 11](Advent-of-Cyber-2026/Day%2011%20Say%20The%20Magic%20Word/Readme.md), [Day 22](Advent-of-Cyber-2026/Day%2022%20Booby-Trapped%20Invite/Readme.md), [SQ08](Advent-of-Cyber-2026%28SideQuests%29/SideQuest08.md) |
| Directory brute-forcing (Gobuster) | [Day 08](Advent-of-Cyber-2026/Day%2008%20Behind%20Every%20Door/Readme.md) |
| IDOR / broken access control | [Day 09](Advent-of-Cyber-2026/Day%2009%20Next%20Door%20Neighbour/Readme.md) |
| SQL injection (error-based & blind) | [Day 10](Advent-of-Cyber-2026/Day%2010%20Let%20MySelf%20In/Readme.md), [SQ07](Advent-of-Cyber-2026%28SideQuests%29/SideQuest07.md) |
| Race conditions / TOCTOU | [Day 12](Advent-of-Cyber-2026/Day%2012%20Last%20Cookie%20Standing/Readme.md), [SQ07](Advent-of-Cyber-2026%28SideQuests%29/SideQuest07.md) |
| SIEM / SOC alert triage | [Day 13](Advent-of-Cyber-2026/Day%2013%20Neighbourhood%20Watch/Readme.md) |
| Malware families & info stealers | [Day 14](Advent-of-Cyber-2026/Day%2014%20The%20PickPocket/Readme.md) |
| Wireshark / packet forensics | [Day 15](Advent-of-Cyber-2026/Day%2015%20Who%20Turned%20Out%20the%20Lights%3F/Readme.md), [SQ05](Advent-of-Cyber-2026%28SideQuests%29/SideQuest05.md) |
| SSH brute-force log analysis | [Day 16](Advent-of-Cyber-2026/Day%2016%20Footprints%20in%20the%20snow/Readme.md) |
| File carving, magic bytes, steganography | [Day 17](Advent-of-Cyber-2026/Day%2017%20Unwrap%20The%20Evidence/Readme.md), [SQ02](Advent-of-Cyber-2026%28SideQuests%29/SideQuest02.md) |
| Living Off the Land / LOLBins / Sysmon | [Day 18](Advent-of-Cyber-2026/Day%2018%20HomeMade/Readme.md) |
| Pentest methodology & scope/ethics | [Day 19](Advent-of-Cyber-2026/Day%2019%20Battle%20Plan/Readme.md) |
| Nmap, port knocking, banner grabbing | [Day 20](Advent-of-Cyber-2026/Day%2020%20Casing%20The%20Joint/Readme.md), [SQ06](Advent-of-Cyber-2026%28SideQuests%29/SideQuest06.md) |
| Linux privilege escalation (SUID / CVE) | [Day 21](Advent-of-Cyber-2026/Day%2021%20Top%20To%20The%20Stairs/Readme.md), [SQ01](Advent-of-Cyber-2026%28SideQuests%29/SideQuest01.md), [SQ03/Bonus](Advent-of-Cyber-2026%28SideQuests%29/SideQuest03.md) |
| AWS IAM role chaining / cloud privesc | [Day 23](Advent-of-Cyber-2026/Day%2023%20IAM%20Home%20Alone/Readme.md), [SQ08](Advent-of-Cyber-2026%28SideQuests%29/SideQuest08.md) |
| Windows RE, memory dumps, handle leaks | [SQ04](Advent-of-Cyber-2026%28SideQuests%29/SideQuest04.md) |
| RSA cryptanalysis (Fermat factoring) | [SQ05](Advent-of-Cyber-2026%28SideQuests%29/SideQuest05.md) |
| SSTI → RCE, YAML deserialization | [SQ06](Advent-of-Cyber-2026%28SideQuests%29/SideQuest06.md) |
| Docker socket / container escape | [SQ06](Advent-of-Cyber-2026%28SideQuests%29/SideQuest06.md) |
| Azure/AWS cross-cloud federation abuse | [SQ08](Advent-of-Cyber-2026%28SideQuests%29/SideQuest08.md) |
| Active Directory (RBCD, S4U, golden tickets, ADCS) | [SQ10](Advent-of-Cyber-2026%28SideQuests%29/SideQuest10.md) |
| Automotive CAN bus / UDS diagnostics | [SQ09](Advent-of-Cyber-2026%28SideQuests%29/SideQuest09.md) |

---

## 🏁 The end goal

Every day and every side quest in this repo is building toward the same thing: **a working analyst's instinct, not a pile of memorised commands.**

- **The daily missions** are the floor — they build a complete mental model of a SOC, in order: how attackers get in (phishing, OSINT, web bugs), how defenders detect it (SIEM, logs, packets), and how the fight escalates when a test goes rogue (privesc, AI agents, cloud IAM).
- **The side quests** are the ceiling — they take the exact same primitives (SQLi, SSRF-adjacent bugs, prompt injection, IAM misconfig, privesc) and chain them end-to-end against realistic, multi-host, multi-cloud, even multi-domain-forest environments, because real engagements rarely stop at one bug.
- **The common thread across all 35 writeups:** nothing here was ever "unhackable." Every single flag came from a *small, individually low-severity* mistake — a client-exposed secret, an unsanitised form field, a predictable password, a trusting cron job, a misconfigured trust policy — that compounded with one or two others into full compromise. That compounding is the actual lesson of Advent of Cyber: defense in depth isn't a slogan, it's the only thing that would have stopped any of these chains at step one instead of step five.

If you're reading this to learn rather than to CTF: **start at Day 01, read in order through Day 24, then pick side quests by the skill you want next** (see the [skills index](#-skills-index) above). That's the path this whole repo was written to support.

---

## 🔗 Redirects / quick links

Every single file in this repo, one click away.

**Daily Missions:**

- [Day 01 — Who's Home?](Advent-of-Cyber-2026/Day%2001%20Whos%20Home/Readme.md)
- [Day 02 — Key Under the Mat](Advent-of-Cyber-2026/Day%2002%20Key%20Under%20The%20Mat/Readme.md)
- [Day 03 — Gone Phishing](Advent-of-Cyber-2026/Day%2003%20Gone%20Phishing/Readme.md)
- [Day 04 — Home Alone](Advent-of-Cyber-2026/Day%2004%20Home%20Alone/Readme.md)
- [Day 05 — Open House](Advent-of-Cyber-2026/Day%2005%20Open%20House/Readme.md)
- [Day 06 — The Machine Behind the Message (hLLM Alone)](Advent-of-Cyber-2026/Day%2006%20hLLM%20Alone/Readme.md)
- [Day 07 — Home (Page) Alone](Advent-of-Cyber-2026/Day%2007%20Home%28Page%29%20Alone/Readme.md)
- [Day 08 — Behind Every Door](Advent-of-Cyber-2026/Day%2008%20Behind%20Every%20Door/Readme.md)
- [Day 09 — One Number Away (Next Door Neighbour)](Advent-of-Cyber-2026/Day%2009%20Next%20Door%20Neighbour/Readme.md)
- [Day 10 — Sneaking Past the Front Door (Let MySelf In)](Advent-of-Cyber-2026/Day%2010%20Let%20MySelf%20In/Readme.md)
- [Day 11 — Say The Magic Words](Advent-of-Cyber-2026/Day%2011%20Say%20The%20Magic%20Word/Readme.md)
- [Day 12 — Last Cookie Standing](Advent-of-Cyber-2026/Day%2012%20Last%20Cookie%20Standing/Readme.md)
- [Day 13 — The Town Goes Dark (Neighbourhood Watch)](Advent-of-Cyber-2026/Day%2013%20Neighbourhood%20Watch/Readme.md)
- [Day 14 — The Pickpocket](Advent-of-Cyber-2026/Day%2014%20The%20PickPocket/Readme.md)
- [Day 15 — Who Turned Out the Lights?](Advent-of-Cyber-2026/Day%2015%20Who%20Turned%20Out%20the%20Lights%3F/Readme.md)
- [Day 16 — Footprints in the Snow](Advent-of-Cyber-2026/Day%2016%20Footprints%20in%20the%20snow/Readme.md)
- [Day 17 — Unwrap The Evidence](Advent-of-Cyber-2026/Day%2017%20Unwrap%20The%20Evidence/Readme.md)
- [Day 18 — Homemade](Advent-of-Cyber-2026/Day%2018%20HomeMade/Readme.md)
- [Day 19 — The Signed Brief (Battle Plan)](Advent-of-Cyber-2026/Day%2019%20Battle%20Plan/Readme.md)
- [Day 20 — Casing the Joint](Advent-of-Cyber-2026/Day%2020%20Casing%20The%20Joint/Readme.md)
- [Day 21 — Top To The Stairs](Advent-of-Cyber-2026/Day%2021%20Top%20To%20The%20Stairs/Readme.md)
- [Day 22 — The Agent (Booby-Trapped Invite)](Advent-of-Cyber-2026/Day%2022%20Booby-Trapped%20Invite/Readme.md)
- [Day 23 — IAM Home Alone](Advent-of-Cyber-2026/Day%2023%20IAM%20Home%20Alone/Readme.md)
- [Day 24 — The Final Showdown (Merry Christmas, Ya Filthy Animal)](Advent-of-Cyber-2026/Day%2024%20Merry%20Christmas%2C%20Ya%20Filthy%20Animal/Readme.md)

**Side Quests:**

- [Side Quest 1 — The Unwinnable Game](Advent-of-Cyber-2026%28SideQuests%29/SideQuest01.md)
- [Side Quest 2 — Box Office](Advent-of-Cyber-2026%28SideQuests%29/SideQuest02.md)
- [Side Quest 3 (Bonus) — Doctor's Orders](Advent-of-Cyber-2026%28SideQuests%29/SideQuest03.md)
- [Side Quest 4 — Hand-Me-Down](Advent-of-Cyber-2026%28SideQuests%29/SideQuest04.md)
- [Side Quest 5 — Silent Night](Advent-of-Cyber-2026%28SideQuests%29/SideQuest05.md)
- [Side Quest 6 — The Matryoshka](Advent-of-Cyber-2026%28SideQuests%29/SideQuest06.md)
- [Side Quest 7 — Peak 404](Advent-of-Cyber-2026%28SideQuests%29/SideQuest07.md)
- [Side Quest 8 — The Stream](Advent-of-Cyber-2026%28SideQuests%29/SideQuest08.md)
- [Side Quest 9 — Dashing Through the CAN-mas](Advent-of-Cyber-2026%28SideQuests%29/SideQuest09.md)
- [Side Quest 10 — The Scaling of Mt. Ransummit](Advent-of-Cyber-2026%28SideQuests%29/SideQuest10.md)

**Profile:** [github.com/yashbhure009](https://github.com/yashbhure009) · [linkedin.com/in/yashbhure](https://linkedin.com/in/yashbhure) · [tryhackme.com/p/yashbhure0009](https://tryhackme.com/p/yashbhure0009)

---

*That's a wrap on Wareville. 24 days, 10 side quests, 1 bonus clinic break-in, one rogue pentester, and a whole lot of `THM{...}` flags. Happy holidays — and watch out for the GET Bandits. 🎄*

**— By Yash Bhure**
