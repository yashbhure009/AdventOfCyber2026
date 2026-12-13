
# 🌙 Advent of Cyber 2026 — SQ5: Silent Night

| **Category** | Network Forensics / Memory Analysis / Reverse Engineering |
|:---|:---|
| **Difficulty** | Medium |
| **Points** | 60 |

---

## 📖 Overview

The challenge provides a packet capture (`.pcapng`) and a memory image (`.mem`) from a Windows laptop named `CLARA-LAPTOP`.

At first glance, the network traffic looks like a normal Windows boot sequence, including NBNS registrations, Microsoft telemetry, and a large QUIC download. These may initially point investigators toward DNS poisoning or rogue machine accounts.

> **Spoiler:** Both are red herrings. The real attack involves a single, isolated TLS session with no DNS lookup, a catastrophically weak RSA key, a static RSA cipher suite, and a DLL side-loading attack used to reconstruct a decryption token from memory.

The investigation follows five stages:

1. PCAP triage and identification of suspicious traffic.
2. TLS analysis and RSA key recovery using Fermat factorization.
3. Memory analysis to identify the target process and environment variable.
4. Reverse engineering the malicious DLL to reconstruct the token.
5. RC4 decryption to recover the final flag.

---

## 🛑 Step 1 — PCAP Triage & Avoiding Red Herrings

We begin by analyzing the provided `capture.pcapng` file.

### 1.1 Initial PCAP Analysis

```bash
capinfos capture.pcapng
tshark -r capture.pcapng -q -z io,phs
```

### 1.2 Investigating the Traffic

**NBNS / LLMNR / mDNS**

We see frames where `CLARA-LAPTOP` registers itself:

```text
NBNS Registration NB CLARA-LAPTOP<00>
```

This is standard Windows boot behavior. There are no responses from other hosts, meaning no Responder-style poisoning is occurring.

**DNS**

- 260 DNS frames are present.
- All requests go to the standard gateway: `192.168.1.1`.
- The domains being resolved appear normal.
- No Kerberos, LDAP, or SMB traffic is observed.
- The host is part of a `WORKGROUP`, not a domain.

### 1.3 Identifying the Anomaly

One suspicious connection stands out:

| Property | Observation |
|:---|:---|
| Destination IP | `192.168.1.141` |
| SNI | `silent-night.thm` |
| Session size | 16 packets |
| Duration | Approximately 8 ms |
| DNS lookup | None |

The most important clue is that **there is no DNS query for `silent-night.thm` anywhere in the capture**.

This suggests that the IP address may have been resolved locally, for example through the Windows hosts file.

---

## 🔐 Step 2 — TLS Analysis & Fermat Factoring

### 2.1 Extracting the Server Certificate

We extract the server certificate from the TLS handshake (Packet 14240) and inspect it.

```bash
openssl x509 -inform der -in srv.der -noout -text
```

Two critical cryptographic weaknesses emerge.

### 2.2 Identifying the Cryptographic Weaknesses

**1. Weak RSA Key**

The server uses a self-signed RSA certificate with a 1024-bit public key.

**2. Static RSA Cipher Suite**

The ServerHello selects:

```text
0x009c — TLS_RSA_WITH_AES_128_GCM_SHA256
```

This cipher suite uses static RSA key exchange and does not provide Perfect Forward Secrecy (PFS).

The client encrypts the pre-master secret directly using the server's public key. If we recover the corresponding private key, we can decrypt the captured TLS session.

### 2.3 Factoring the RSA Modulus Using Fermat's Method

The challenge hints at near-identical prime factors, a weakness commonly associated with poorly generated RSA keys.

Fermat's Factorization Method is effective when the two prime factors, `p` and `q`, are close together.

We can use Python to factor the RSA modulus:

```python
from math import isqrt
from cryptography import x509

c = x509.load_der_x509_certificate(
    open("srv.der", "rb").read()
)

n = c.public_key().public_numbers().n

a = isqrt(n) + 1

while True:
    b2 = a * a - n
    b = isqrt(b2)

    if b * b == b2:
        p, q = a - b, a + b
        break

    a += 1

print(p, q)
```

The factorization completes almost instantly because the primes `p` and `q` are extremely close together.

### 2.4 Recovering the Private Key

After obtaining `p` and `q`:

1. Calculate the RSA private exponent `d`.
2. Construct a PEM-format private key.
3. Load the private key into Wireshark.

**Wireshark configuration:**

```text
Edit → Preferences → Protocols → TLS → RSA keys list
```

Add the recovered private key to decrypt the captured TLS traffic.

### 2.5 Decrypting the TLS Session

After decrypting the traffic and following the TCP stream, we discover an HTTP request and response.

**HTTP Request**

```http
GET /manifest/latest HTTP/1.1
Host: silent-night.thm
```

**HTTP Response**

```json
{
  "depot": "Cypher Creek Supply Depot",
  "manifest": "2.3",
  "cipher": "rc4",
  "key": "depot token",
  "encoding": "hex",
  "sealed": "dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190"
}
```

The `sealed` value is encrypted using RC4, with the **depot token** as the key.

Trying obvious strings such as `depot token` or the hostname does not work.

This tells us that the actual token must be hidden somewhere in the memory image.

---

## 🧠 Step 3 — Memory Analysis & DLL Side-Loading

We now move to the provided Windows memory image.

### 3.1 Analyzing Running Processes

Load the memory image into Volatility 3 and inspect the running processes.

```bash
vol -f memory.mem windows.pslist
```

We identify a suspicious process:

| Property | Value |
|:---|:---|
| Process | `DepotView.exe` |
| PID | `8844` |
| Installation Path | `C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\` |

Next, inspect its command line and environment variables.

```bash
vol -f memory.mem windows.cmdline --pid 8844

vol -f memory.mem windows.envars --pid 8844
```

### 3.2 Finding the Environment Variable

The environment variable output reveals a non-standard variable:

```text
DEPOT_SESSION = CC7F-4E2A-91D3
```

However, directly using `CC7F-4E2A-91D3` as the RC4 key does not work.

This value is only an **input used to generate the final key**, not the key itself.

### 3.3 Detecting DLL Side-Loading

Next, inspect the DLLs loaded by `DepotView.exe`.

```bash
vol -f memory.mem windows.dlllist --pid 8844 | grep -i version
```

We discover two `version.dll` files:

- A legitimate DLL loaded from `System32`.
- A malicious DLL planted alongside `DepotView.exe`.

Because of Windows DLL search-order behavior, the application loads the malicious DLL first.

> **Key Finding:** This is a classic DLL side-loading attack. A legitimate application is tricked into loading a malicious library placed in its application directory.

---

## 🛠️ Step 4 — Reverse Engineering the Malicious DLL

### 4.1 Identifying the Hidden Token

We dump the malicious `version.dll` from memory and inspect its strings.

One interesting string appears:

```text
\StringFileInfo\040904b0\DepotToken
```

This indicates that the DLL intercepts a specific version-resource query.

### 4.2 Understanding the Hook Logic

Disassembling the DLL reveals the following logic associated with the `VerQueryValueW` hook:

```assembly
; ...
mov  eax, ecx
idiv r8d
movzx eax, BYTE PTR [rsp+rdx+0x20]
xor  al, BYTE PTR [r10+rcx]
mov  BYTE PTR [r9+rcx], al
; ...
```

The instructions reveal the token reconstruction process:

| Instruction | Purpose |
|:---|:---|
| `mov eax, ecx` | Loads the loop counter `i`. |
| `idiv r8d` | Calculates `i % len(env)`. |
| `movzx` | Retrieves a byte from the environment variable. |
| `xor al, ...` | XORs the environment byte with the corresponding blob byte. |
| `mov ...` | Stores the resulting token byte. |

The malicious DLL constructs the `DepotToken` dynamically by XORing an embedded 23-byte blob against the `DEPOT_SESSION` environment variable.

### 4.3 Reconstructing the Token in Python

We can replicate the DLL's XOR logic using Python.

```python
env = b"CC7F-4E2A-91D3"

blob = bytes.fromhex(
    "170b7a3d795c766d0f1c5e59306c0b0344196a042b011e"
)

token = bytes(
    env[i % len(env)] ^ blob[i]
    for i in range(23)
)

print(token)
```

**Output:**

```text
b'THM{Th3_N1ght_H@s_G0n3_'
```

<badge color="success">Token Recovered</badge>

The reconstructed token is not only the RC4 key but also the **first half of the final flag**.

---

## 🏁 Step 5 — Decrypting the Final Flag

Now that we have recovered the token, we can use it as the RC4 key to decrypt the `sealed` payload extracted from the PCAP.

### 5.1 RC4 Decryption Script

```python
def rc4(key, data):
    S = list(range(256))
    j = 0

    # Key Scheduling Algorithm (KSA)
    for i in range(256):
        j = (j + S[i] + key[i % len(key)]) % 256
        S[i], S[j] = S[j], S[i]

    # Pseudo-Random Generation Algorithm (PRGA)
    i = j = 0
    out = bytearray()

    for b in data:
        i = (i + 1) % 256
        j = (j + S[i]) % 256

        S[i], S[j] = S[j], S[i]

        out.append(
            b ^ S[(S[i] + S[j]) % 256]
        )

    return bytes(out)


sealed = bytes.fromhex(
    "dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190"
)

print(rc4(token, sealed))
```

**Output:**

```text
b'S1l3nt_Th1s_TiMe_Ar0unD}'
```

### 5.2 Combining Both Halves

We now combine the token recovered from memory with the decrypted payload.

<box>
  <badge color="success">Final Flag</badge>

  ```text
  THM{Th3_N1ght_H@s_G0n3_S1l3nt_Th1s_TiMe_Ar0unD}
  ```
</box>

---

## 🧠 Key Takeaways

### 🔴 Attacker Perspective

**1. Living off the Land**

The attacker used `curl` and a planted `version.dll` to hide their activity. The traffic appeared to be a normal API call, while the decryption key was generated dynamically in memory.

**2. Hand-Rolled Cryptography Is Dangerous**

The server generated its own 1024-bit RSA keys using primes that were too close together. This allowed Fermat's factorization method to recover the private key.

**3. No Perfect Forward Secrecy**

Because the server used:

```text
TLS_RSA_WITH_AES_128_GCM_SHA256
```

an investigator who recovers the server's private key can decrypt previously captured sessions. This is why static RSA key exchange is dangerous.

### 🟢 Defender Perspective

**1. Enforce Forward Secrecy**

Disable `TLS_RSA_*` cipher suites entirely and require ECDHE-based key exchange.

**2. Use Strong Cryptographic Keys**

Never use 1024-bit RSA keys in modern deployments. Use RSA with at least 2048 bits or suitable elliptic-curve cryptography.

**3. Mitigate DLL Side-Loading**

Applications running from user-writable directories, such as `AppData\Local`, are potential targets for DLL side-loading.

Recommended mitigations:

- Enforce WDAC or AppLocker.
- Use `LOAD_LIBRARY_SEARCH_SYSTEM32` when loading system libraries.
- Apply strict permissions to application directories.

**4. Monitor Suspicious DLL Loading**

Alert on unsigned DLLs with common system-library names being loaded from user-writable directories.

Examples include:

```text
version.dll
wininet.dll
```

---

## 🎯 Final Takeaway

A single TLS session, a weak RSA key, and a malicious DLL were enough to turn an ordinary-looking Windows network capture into a complete forensic investigation.

The fundamental lesson:

> **Protect sensitive memory, use secure cryptographic configurations, enforce strict filesystem permissions, and never allow privileged or trusted applications to load untrusted DLLs.**
