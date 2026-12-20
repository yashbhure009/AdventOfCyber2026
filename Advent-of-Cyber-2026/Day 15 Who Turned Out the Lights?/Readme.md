# 🎄 Advent of Cyber 2026 — Day 15: Who Turned Out the Lights?

> **Category:** Network Traffic Analysis / Wireshark  
> **Difficulty:** Beginner  
> **Tools:** Wireshark (GUI only — no terminal required)  
> **Theme:** Blackout Week — following the GET Bandits through packet captures

---

## 📖 Overview

The lights are out across Wareville. The GET Bandits cut the power, believing the darkness hides them. It does not — McSkidy's SOC captured every packet in the final minutes before the blackout. Your job is to open that capture in Wireshark, filter out the noise, follow the attacker's conversation, and recover the trail back to their hideout.

This room teaches the core SOC analyst workflow: **filter → follow stream → read plaintext → spot a repeated signature**.

---

## 🎯 Learning Objectives

- Explain what a packet is and what a packet capture contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to what matters
- Follow a single conversation and read what was sent, including decoded credentials
- Spot an attacker's signature repeated across many packets

---

## 🖥️ Setup

1. Click **Start Lab Machine** and wait for the full desktop to boot in Split View.
2. On the desktop, open the `artefacts` folder. It contains:
   - `training.pcapng` — a practice capture
   - `blackout.pcapng` — the real capture from the night of the blackout
3. Wireshark is pinned to the desktop. No installation or terminal is needed.

---

## 📦 Task 2: Network Traffic Fundamentals

### Key Concepts

| Term | Meaning |
|---|---|
| **Packet** | A single "envelope" of data. Large transfers are split across many packets and reassembled at the destination. |
| **IP address** | The "from" and "to" postal address on each packet (source IP and destination IP). |
| **Protocol** | The shared language computers agree on (HTTP, DNS, TCP, etc.). Wireshark tags every packet with its protocol. |
| **PCAP** | A packet capture — a raw recording of every packet that crossed the network during a time window. The network equivalent of CCTV footage. |

### Why This Matters

If the GET Bandits told the Power Grid to switch off, that instruction **physically travelled across the network as one or more packets**. It is sitting in McSkidy's capture right now. We do not need to guess — we can read it directly.

### Answers

| Question | Answer |
|---|---|
| What do we call a single "envelope" of data sent across a network? | **packet** |
| What piece of information acts like the "from" and "to" address on that envelope? | **IP address** |
| What is the name for a saved recording of network traffic? (Four-letter term) | **PCAP** |

---

## 🧪 Task 3: Practice with `training.pcapng`

Open `training.pcapng` in Wireshark.

### Step 1: Filter to web traffic

Type `http` in the display filter bar and press Enter. This hides all non-web noise and leaves only HTTP requests and responses.

**Question:** Which display filter shows only web (website) traffic?  
✅ **http**

### Step 2: Read the packet list

The packet list columns show Source, Destination, Protocol, Length, and Info. The **Destination** column tells you which computer a packet was sent to.

**Question:** Which column tells us which computer a packet was sent to?  
✅ **Destination**

### Step 3: Follow the HTTP stream

Right-click any HTTP packet → **Follow** → **HTTP Stream**. This reassembles the full conversation into readable text.

In the response HTML, the page title appears:

```html
<title>welcome</title>
```

**Question:** Using Follow HTTP Stream on the training file, what single word appears in the page title?  
✅ **welcome**

### Step 4: Read the decoded credentials

The staff login page rejects one request and accepts the next. Look at the accepted request's headers:

```http
Authorization: Basic dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
```

Wireshark decodes Basic auth automatically. The Base64 string decodes to `townhall:gingerbread`.

**Question:** What credentials does the accepted request use to log in?  
✅ **townhall:gingerbread**

---

## 🔍 Task 4: The Real Incident — `blackout.pcapng`

Open `blackout.pcapng` and apply the same `http` filter. The attacker's traffic stands out because their User-Agent does not pretend to be a browser.

### Step 1: Identify the attacker's signature

Filter for `http` and scan the Info column. The attacker's requests use a custom User-Agent:

```http
User-Agent: GET-Bandits/1.0
```

**Question:** What User-Agent is the attacker using on their requests?  
✅ **GET-Bandits/1.0**

### Step 2: Find the power-cut request

Follow the attacker's stream. They send a `POST` request to the admin endpoint that cuts the grid:

```http
POST /admin/blackout HTTP/1.1
```

**Question:** What page did the attacker request to cut the power?  
✅ **/admin/blackout**

### Step 3: Read the admin credentials

The `Authorization: Basic` header on the `/admin/blackout` request decodes to:

```
gridops:black0ut
```

**Question:** What credentials did the attacker use to log into the Wareville Power Grid admin page?  
✅ **gridops:black0ut**

### Step 4: Find the flag

Follow the streams further. In the response to the `GET /checkin?id=6` request, the server returns JSON:

```json
{"flag":"THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}","status":"ack"}
```

**Question:** Following the streams, what flag did you find?  
✅ **THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}**

---

## 🧠 Key Takeaways

**Attacker view:**
- The attack did not exploit a vulnerability. The attacker used **valid credentials** (`gridops:black0ut`) and sent a single `POST /admin/blackout`.
- The credentials travelled over **plaintext HTTP**. Basic auth is Base64 encoding, not encryption — anyone capturing the traffic can read it instantly.
- The repeated signature is the **`GET-Bandits/1.0`** User-Agent. Pivoting on that single header isolates the entire attack chain.

**Defender view:**
- **Encrypt admin traffic with HTTPS/TLS.** Plaintext HTTP exposes credentials to anyone on the wire.
- **Do not rely on obscurity.** A custom User-Agent is not stealth; it is a fingerprint.
- **Capture before the lights go out.** McSkidy's SOC recorded the traffic before the blackout, which is why the trail exists at all.
- **Filter, follow, read.** The core Wireshark workflow — display filter, Follow HTTP Stream, read decoded headers — is the same on day one and day one thousand.

---

## ✅ Final Answer Summary

| Task | Question | Answer |
|---|---|---|
| 2 | Single "envelope" of data | **packet** |
| 2 | "From" and "to" address | **IP address** |
| 2 | Saved recording of network traffic | **PCAP** |
| 3 | Filter for web traffic only | **http** |
| 3 | Column showing destination | **Destination** |
| 3 | Page title in training capture | **welcome** |
| 3 | Accepted login credentials | **townhall:gingerbread** |
| 4 | Attacker User-Agent | **GET-Bandits/1.0** |
| 4 | Page requested to cut power | **/admin/blackout** |
| 4 | Admin credentials | **gridops:black0ut** |
| 4 | Flag | **THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}** |
