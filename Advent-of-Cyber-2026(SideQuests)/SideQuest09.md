# TryHackMe — Advent of Cyber 2026 SideQuest 9: “Dashing Through the CAN-mas”
### Category: Boot2Root | Difficulty: Insane | Points: 120

---

## 🎄 Challenge Premise

> *“The fleet at Cypher Creek Mountain Operations has been acting strange: snowcats veering off-trail, GPS logs wiped, and a maintenance gateway nobody remembers installing.”*

The ops team locked everything behind PeakBoard, their custom dashboard. Your job: start at the front desk, peel back the layers—from the web portal, through the network defenses, all the way down to the vehicle bus. Three stages, each deeper than the last.

**Note:** The narrative framing comes from the challenge’s own text. Port numbers and internal identifiers are specific to my instance; rediscover them for your own attempt.

---

## 🧭 Phase 1 — Reconnaissance

### Port Scan

```bash
export TARGET="<target IP>"
nmap -Pn -sV -sC -p- "$TARGET" -oN full-scan.txt
```

The target exposes a PHP web application (PeakBoard) and, after initial access, a second host reachable on the internal network. The first box is a PHP 8.2 application with SQLite at `/var/www/html/data/peakboard.db` .

### PeakBoard Application

The dashboard has a login form, a ticket tracker, and a report exporter. The ticket creation endpoint accepts a `subject`, `description`, and a raw `priority` field—and inserts the row into SQLite **without sanitization** .

---

## 🚩 Flag 1 — Stored PHP + Path Traversal

*“Find a way in and recover the first flag.”*

### The vulnerability

The `priority` field is stored raw in SQLite. Because the application later includes its own database file (path traversal), PHP code planted in the database gets executed .

### The exploit

1. Create a ticket with PHP code in the `priority` field. The payload needs to trigger the privilege-escalation daemon on the box.
2. The container runs a daemon that checks `/tmp/pb_cache/readflag.trigger` every second. If the content matches the expected token, it runs `/readflag` and writes the output to `/tmp/pb_cache/flag.out` (readable by www-data) .
3. The expected token is `sha256("readflag:" + TRIGGER_SECRET)`, and `TRIGGER_SECRET` is exposed in the PHP-FPM configuration.
4. Write the correct token to the trigger file via the planted PHP code. Because the daemon removes the trigger every second, a short retry loop covers the race .
5. Read `/tmp/pb_cache/flag.out` to obtain **Flag 1**.

**🚩 Flag 1: `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}`** 

---

## 🚩 Flag 2 — WAF Content-Type Bypass

*“Push deeper through the defences and claim the second flag.”*

### Pivoting to the second host

The PeakBoard container runs `/usr/local/sbin/pb-fleet-syncd`, a Go health-sync daemon with module name `ccmo-health-agent`. The binary is readable and reveals the fleet-sync credentials in clear :

- User-Agent: `CCMOFleetSync/2.1`
- An `X-Idempotency-Key` header
- Target: `https://10.10.10.2` + `/api/v1/healthcheck`
- A `HEALTH_TARGET` environment override

Run the agent locally with `HEALTH_TARGET=http://127.0.0.1:18080` pointed at a listener, and the agent performs its periodic health check against you. The captured request carries the fleet-sync credentials :

```
eyJyb2xlIjoib3BlcmF0b3IiLCJ1aWQiOjEsInVzZXIiOiJzdmNfd2FmIn0.ayq9vQ.fNv7BW_0weLgBmWg4eLfmW31SQ4
```

### The WAF bypass

The second host is a Flask application (Creek Fleet Registry) running under gunicorn, with nginx acting as a WAF in front. The WAF blocks obvious SQL injection in the URL .

**The vulnerability**: The WAF and Flask **parse the request body differently**. The WAF inspects requests it believes are form submissions and lets through requests it believes are something else—while Flask parses the body regardless of `Content-Type` .

Send the malicious payload with a `Content-Type` that the WAF does not consider a form. The payload bypasses the filter and reaches the vulnerable handler, allowing reading of the `ops.db` file of the registry. The flag is a record inside that database .

**🚩 Flag 2: `THM{c0nt3nt_typ3_waf_byp4ss3d}`** 

---

## 🚩 Flag 3 — CAN Bus Gateway ECU

*“Follow the trail to the end and extract the final flag.”*

### Network pivoting to the vehicle network

The second host is **dual-homed** and forwards packets—it acts as a router between the network you reached and a deeper network where the vehicle electronics reside. The gateway device in the deep network does not forward packets to you, but box2 does .

From the root shell on box1, add a route to send vehicle-network traffic through box2. In the deep network, a service runs at `10.10.20.3:29536`—this is **CAN-over-TCP** .

### CAN-over-TCP framing

Every TCP chunk is a sequence of **12-byte frames** :

| Offset | Size | Content |
|--------|------|---------|
| 0 | 4 bytes | Arbitration ID (big-endian) |
| 4 | 8 bytes | CAN data |

Longer messages use ISO-TP: a First Frame (`[0x1L][0xLL][6 bytes]`), a Flow Control from the receiver (`30 00 00 00 00 00 00 00`), and Consecutive Frames (`[0x2N][7 bytes]`) until the length is reached .

### The gateway ECU

Two ECUs answer if you ask :

| ECU | TX ID | RX ID |
|-----|-------|-------|
| Engine | `0x7E0` | `0x7E8` |
| Gateway | `0x7E7` | `0x7EF` |

**The gateway is the flag path.** Above the CAN layer runs **UDS** (Unified Diagnostic Services), a standard automotive diagnostic protocol .

### Exploiting the gateway

The gateway ECU’s “security access” key is a **CRC32 of its own seed**. By sending diagnostic requests via UDS (using ISO-TP for multi-frame messages), you can exploit this weakness to compromise the diagnostic gateway and retrieve the final flag from its memory .

From the webshell on box1, you don’t need the root chain for every test—PHP’s `fsockopen` is not in `disable_functions`, and with the route in place, box1 can reach the vehicle network directly. This makes trial-and-error much faster .

**🚩 Flag 3: `THM{d14g_m0dul3_pwn3d_g4t3w4y}`** 

---

## 🏁 Final Flag Summary

| # | Flag | Technique | Root Cause |
|---|------|-----------|------------|
| 1 | `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}` | Stored PHP in SQLite + path traversal + trigger daemon | Unsanitized `priority` field inserted raw into database |
| 2 | `THM{c0nt3nt_typ3_waf_byp4ss3d}` | WAF Content-Type parsing mismatch | WAF and Flask disagree on body parsing |
| 3 | `THM{d14g_m0dul3_pwn3d_g4t3w4y}` | CAN-over-TCP + UDS + CRC32 security access | Gateway ECU derives security key from its own seed |

Flags compiled from multiple sources .

---

## 🧠 Key Takeaways

- **Stored PHP in a database is still PHP**: If the application includes its own database file (path traversal), planted code executes. Sanitize all database inputs and never include database files as PHP.
- **WAF parsing mismatches are a recurring bypass**: When the WAF and the backend framework disagree on how to parse a request body, the WAF’s rules can be sidestepped. Test `Content-Type` variations.
- **Dual-homed hosts are pivots**: A host with two network interfaces and IP forwarding enabled bridges segmented networks. Route through it to reach deeper targets.
- **Automotive protocols are reachable over TCP**: CAN-over-TCP exposes the vehicle bus to network attackers. UDS diagnostic services often have weak authentication (CRC32 of seed is predictable).
- **Race conditions in trigger daemons**: If a daemon removes a trigger file every second, a retry loop is needed to land the write and be validated.

---

*Before publishing: confirm official challenge metadata (points/difficulty) against the current TryHackMe page, and check TryHackMe’s current policy on including full flag strings in public writeups for an active/recent side quest.*
