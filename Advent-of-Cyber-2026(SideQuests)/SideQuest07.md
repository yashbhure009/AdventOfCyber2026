# TryHackMe — Advent of Cyber SideQuest 7: "Peak 404"
### Category: Boot2Root + Multi-Path | Difficulty: Hard | Points: 90

---

## 🎄 Challenge Premise

> *"The Aurora Beacon on the summit of Peak 404 has gone dark. Summit Station is split between two paths, RED and BLUE, and each path holds what the other needs."*

The narrative frames the target as a mountaineering expedition where two climbers must cooperate to light the beacon. **Note:** the "two climbers" framing comes from the challenge's own narrative text, not from anything independently confirmed during exploitation — it's included here as context, not as a verified finding.

Port numbers and internal IP addresses throughout this writeup are specific to my instance. Rediscover them for your own attempt rather than assuming they're fixed across deployments.

---

## 🧭 Phase 1 — Reconnaissance

### Full port sweep

```bash
export TARGET="<target IP>"
nmap -Pn -n -p- --open -T4 "$TARGET" -oN full-port-scan.txt
nmap -Pn -n -sC -sV -p <open ports> "$TARGET" -oN service-scan.txt
```

Initial scan reveals only **22 (SSH), 8080 (Intranet), 8443 (Permit Office)**. The important structural fact: **service availability is stage-gated**. The sensor and route-planner ports only open after you redeem the Level 1 permits, and the two High Camp SSH ports only open after the Level 2 permits. Re-run nmap after every checkpoint, or you'll think a service is missing when it just hasn't been unlocked yet.

### Permit Office

Access `https://<IP>:8443`. After login, you receive a `sess` cookie in the format:

```
base64url(sid=<32hex>&user=<name>&role=<role>).<16-byte MAC>
```

The MAC is calculated as `MD5(secret ‖ payload)` — a **secret-prefix MAC**, vulnerable to length extension attacks.

**Solo Mode**: The Permit Office has an undocumented endpoint `POST /mode`, passing `mode=solo` allows you to play both paths yourself.

---

## 🚩 Flag 1 — RED Base Permit (Unicode Identity Collision)

*"The portal was only the first wall."*

The Permit Office enforces **"one player, one path"**, so the RED permit can't just be redeemed from a BLUE identity. Two restricted incident reports hold it, and they're filtered by **identity, not role**.

### The homoglyph collision

Register a Unicode look-alike of the privileged account `expedition.lead`:

```
ｅｘｐｅｄｉｔｉｏｎ.ｌｅａｄ
```

(full-width characters). Cyrillic `а`, Greek `ο`, full-width `ｅ` and ASCII `e` render almost identically but are different code points. If registration stores raw bytes while authentication normalises (or the reverse), you get an identity collision. After logging in, you can access the restricted RED incident reports and obtain the RED base permit.

**🚩 Flag 1: `THM{peak404_base_red_9de94c726419}`**

---

## 🚩 Flag 2 — BLUE Base Permit (MD5 Length Extension)

*"The stream compiles what you feed it."*

### Confirming the vulnerable MAC

The `sess` cookie's MAC is `MD5(secret ‖ payload)`. MD5 is a Merkle-Damgård construction, so `MD5(secret || message)` can be length-extended without knowing the secret.

The application accepts the **last occurrence** of the `role` parameter. Use a length extension attack tool (such as HashPump) to append `&role=quartermaster` to the payload. Test possible secret lengths — the successful length was **16 bytes**.

### Extracting the permit from the PNG

After forgery, visit the `/quartermaster` page. It returns a PNG containing additional data after its `IEND` marker. Extract it with Python:

```python
from pathlib import Path

data = Path("permit.png").read_bytes()
marker = b"\x00\x00\x00\x00IEND\xaeB`\x82"
pos = data.find(marker)
if pos == -1:
    raise ValueError("PNG marker not found")
print(data[pos + len(marker):])
```

This reveals the BLUE base permit.

**🚩 Flag 2: `THM{peak404_base_blue_c1d196d682ce}`**

### Redeem and re-scan

```bash
curl -k -X POST https://<IP>:8443/redeem -d "token=<permit_flag>"
```

**Must use POST** — GET returns "not a summit permit". After redeeming each permit, immediately re-run nmap. The sensor (9100) and route-planner (9200) ports will open.

---

## 🚩 Flag 3 — Camp Red Permit (Integer Truncation and Heap Disclosure)

*"The stream compiles what you feed it."*

The sensor service (port 9100) speaks a custom binary protocol called **MST1**. Its banner hands you the spec and a sample capture. The header is 12 bytes: magic, op, flags, payload length, sample count, station.

### Authentication

Use the station serial and enrollment secret obtained from the BLUE path (Camp BLUE SQL injection). Token is calculated with **HMAC-SHA256**. Critical detail: **the key must be the hexadecimal text of the secret, not the raw bytes**.

### The truncation bug

Length validation uses `(uint16)(sample_count * 8)`, causing integer truncation. Sending an undersized payload bypasses the check, and the response attempts to return 8192 samples, triggering a **64 KiB out-of-bounds memory read** and leaking process memory.

**Fix**: do the length arithmetic in 32 bits, bounds-check `sample_count × 8 <= payload_len` after widening, and zero-initialise every response buffer so stale heap never leaks.

**🚩 Flag 3: `THM{peak404_camp_red_6cdb09b25060}`**

---

## 🚩 Flag 4 — Camp Blue Permit (Blind SQL Injection)

*"The socket was the skeleton key."*

The route planner (port 9200) exposes GPX upload, `/summary`, and an `/aim/*` aiming-solution API. The main vulnerability is **blind SQL injection in the GPX aggregator**.

Since the aggregator processes uploads on a timed cycle, bundle approximately **120 probes per GPX upload** to extract database schema. Retrieve the **station serial** and **enrollment secret fragment** from the `stations` table.

The SQL injection payload pattern:

```sql
SELECT ((instr('0123456789abcdef', substr(b,<pos>,1))-1) & <bit>) FROM s) > 0
```

This extracts the station data bit by bit through boolean-based blind injection.

**🚩 Flag 4: `THM{peak404_camp_blue_3485b9722120}`**

---

## 🚩 Flag 5 — High Camp Red (Symlink Abuse)

*"A shell that isn't a shell."*

After redeeming Camp permits, the two High Camp SSH ports open: **2201 (elf-red)** and **2202 (elf-blue)**.

### The symlink vulnerability

The privileged process follows symlinks. Its config directives are `#!`-style includes. Write your public key into a controllable directory, then use a **symlink** to direct the privileged process's write operation to `authorized_keys`, thereby SSHing in as `elf-red` and obtaining the flag.

**Fix**: open cache files with `O_NOFOLLOW`, write caches into a private directory the attacker can't pre-populate, and reject symlinks outright.

**🚩 Flag 5: `THM{peak404_red_rope_engineer_cb5df9b32072}`**

---

## 🚩 Flag 6 — High Camp Blue (PID Reuse Race Condition)

*"Root in a box is not root on the mountain."*

### The PID gate

The `maintctl` daemon spawns a short-lived helper every **2 seconds** and logs `helper spawned pid=<n>` to its audit log. The daemon keeps the most recent helper pid in memory and accepts a `MAINT-RUN` only when the caller's own pid equals that value.

### The maintenance MAC key

First you need the maintenance MAC key, which a note claims was "purged" from a git repo. It wasn't: an **orphaned packfile with no index** survived in `objects/pack/`. The RED path keeps `maint-tools.git`, and its README records incident MAINT-131: the key was committed by mistake in October, the history was rewritten and the objects purged, but the key was never rotated.

By racing to predict/reuse the PID, bypass the check and SSH in as `elf-blue` to obtain the flag.

**Fix**: authenticate using kernel-backed peer credentials rather than PID-only checks.

**🚩 Flag 6: `THM{peak404_blue_rope_engineer_e30359c97d46}`**

---

## 🚩 Flag 7 — Summit Flag (Key Lock UAF Race)

*"Two engineers, two slots, one simultaneous turn."*

### Key Lock architecture

Both engineers now reach a **Key Lock** with two loopback slots: **9400 (RED)** and **9401 (BLUE)**. Each slot only accepts its own path's engineer. A single turn fails: the key is held for the other, which never comes, and it expires. Command set: `SYNC`, `TURN [label]`, `ABORT`, `NOTE <hex>`, `READ`.

### Vulnerability: Use-After-Free + Forged Policy Structure

The release path applies a policy structure (`name`, `uid`, `gid`, `mode`, `path`) with `chown()`/`chmod()` on caller-influenced paths. The policy pointer lives in a heap object that is **freed when a turn is released**, and a `NOTE` payload can reclaim the freed chunk.

If the low 16 bits of the policy pointer are rewritten, the release path reads a forged policy struct out of the adjacent note-size buffer:

```
policy->name  @ +0x00
policy->uid   @ +0x08
policy->gid   @ +0x0c
policy->mode  @ +0x10
policy->path  @ +0x18   (must start with '/')
```

The fake policy pointer is the low 16 bits of `base + 0x60a8`, which only works when `((base + 0x5be0) >> 16) == ((base + 0x60a8) >> 16) - 1` (approximately 1 in 16 ASLR layouts).

### Timing coordination

Both slots must turn at the same instant. Use the `SYNC` command to get the server's nanosecond clock, then align to a shared wall-clock boundary:

```python
ns = int(sync_reply.split()[1])
target_ns = ((ns // 5_000_000_000) + 1) * 5_000_000_000  # next 5-second boundary
busy_wait_until(target_ns)
send("TURN aurora-beacon")
```

**Critical timing**: BLUE turns at epoch, RED turns at epoch, then RED immediately `ABORT` + `NOTE` (a few milliseconds later), allowing the note to reclaim the chunk just freed by BLUE's release.

The forged path needs to start with `/` and contain `BOTH` at offset 8 (indicating dual-key release). After successful exploitation, `chmod` makes `/etc/peak404/flags.json` world-readable, and the Summit Flag can be obtained.

**🚩 Flag 7: `THM{peak404_twin_anchor_released_82f673c3aa20}`**

---

## 🏁 Final Flag Summary

| # | Flag | Technique |
|---|---|---|
| 1 | `THM{peak404_base_red_9de94c726419}` | Unicode identity collision (homoglyph) |
| 2 | `THM{peak404_base_blue_c1d196d682ce}` | MD5 length extension attack |
| 3 | `THM{peak404_camp_red_6cdb09b25060}` | Integer truncation + heap memory disclosure |
| 4 | `THM{peak404_camp_blue_3485b9722120}` | Blind SQL injection in GPX aggregator |
| 5 | `THM{peak404_red_rope_engineer_cb5df9b32072}` | Symlink abuse to authorized_keys |
| 6 | `THM{peak404_blue_rope_engineer_e30359c97d46}` | PID reuse race condition |
| 7 | `THM{peak404_twin_anchor_released_82f673c3aa20}` | UAF + forged policy struct + dual-key timing |

Flags compiled from multiple sources.

---

## 🧠 Key Takeaways

- **Services are stage-gated**: Re-scan after every permit redemption. Missing ports are likely just not unlocked yet.
- **Redeem with POST**: GET returns an error.
- **HMAC key format**: Must use the hexadecimal text of the secret, not raw bytes.
- **Solo mode**: Remember `POST /mode` with `mode=solo`, otherwise RED path cannot redeem normally.
- **MD5 secret-prefix MACs are broken**: Use HMAC-SHA-256 instead.
- **Unicode normalisation must be consistent**: Apply NFKC normalisation across registration and authentication.
- **PID-only authentication is unreliable**: Use kernel-backed peer credentials.
- **Summit race**: BLUE and RED turn times must be precisely coordinated; RED's `ABORT + NOTE` must follow immediately after. The UAF exploit has approximately 1/16 success probability due to ASLR; multiple attempts may be needed.

---

*Before publishing: confirm official challenge metadata (points/difficulty) against the current TryHackMe page, and check TryHackMe's current policy on including full flag strings in public writeups for an active/recent side quest.*
