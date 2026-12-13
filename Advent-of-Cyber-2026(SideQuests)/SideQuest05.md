🌙 Advent of Cyber 2026 — SQ5: Silent Night
Category: Network Forensics / Memory Analysis / Reverse Engineering
Difficulty: Medium
Points: 60

📖 Overview
The challenge provides a packet capture (.pcapng) and a memory image (.mem) from a Windows laptop (CLARA-LAPTOP). At first glance, the network traffic looks like a normal Windows boot sequence (NBNS registrations, Microsoft telemetry, a large QUIC download), which often points investigators toward DNS poisoning or rogue machine accounts.

Spoiler: Both of those are red herrings. The real attack involves a single, isolated TLS session with no DNS lookup, a catastrophically weak RSA key, a static RSA cipher suite, and a DLL side-loading attack to reconstruct a decryption token from memory.

🛑 Step 1: PCAP Triage & Avoiding Red Herrings
First, we analyze the provided capture.pcapng.

bash
capinfos capture.pcapng
tshark -r capture.pcapng -q -z io,phs
NBNS / LLMNR / mDNS: We see frames where CLARA-LAPTOP registers itself (NBNS Registration NB CLARA-LAPTOP<00>). This is standard Windows boot behavior. There are no responses from other hosts, meaning no Responder-style poisoning is occurring.

DNS: 260 DNS frames, all going to the standard gateway 192.168.1.1, resolving normal domains. No Kerberos, LDAP, or SMB traffic. The host is in a WORKGROUP, not a domain.

The Anomaly: A single, short TLS session (16 packets in ~8 ms) to 192.168.1.141 with the SNI (Server Name Indication) silent-night.thm. Crucially, there is no DNS query for silent-night.thm anywhere in the capture. The IP was likely resolved locally (e.g., via the hosts file).

🔐 Step 2: TLS Analysis & Fermat Factoring
We extract the server's certificate from the TLS handshake (Packet 14240) and inspect it:

bash
openssl x509 -inform der -in srv.der -noout -text
Two fatal flaws emerge:

Weak Key: It's a self-signed, 1024-bit RSA certificate.

Static RSA: The ServerHello selects cipher 0x009c (TLS_RSA_WITH_AES_128_GCM_SHA256). This means there is no Perfect Forward Secrecy (PFS). The client encrypts the pre-master secret directly with the server's public key. If we can factor the private key, we can decrypt the whole session.

Because the challenge hints at "near-identical primes" (a common flaw in hand-rolled crypto), we use Fermat's Factorization Method:

python
from math import isqrt
from cryptography import x509

c = x509.load_der_x509_certificate(open("srv.der", "rb").read())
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
This factors almost instantly because the primes p and q are extremely close together.

We then calculate the private exponent d, construct a PEM private key, and load it into Wireshark (Edit -> Preferences -> Protocols -> TLS -> RSA keys list).

Decrypting the Traffic
After following the decrypted TCP stream, we see an HTTP GET request and response:

http
GET /manifest/latest HTTP/1.1
Host: silent-night.thm
json
{"depot": "Cypher Creek Supply Depot", "manifest": "2.3", "cipher": "rc4",
 "key": "depot token", "encoding": "hex",
 "sealed": "dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190"}
The payload (sealed) is encrypted with RC4 using a "depot token" as the key. Trying obvious strings (like depot token or the hostname) fails. The token must be hidden in the memory image.

🧠 Step 3: Memory Analysis & DLL Side-Loading
We load the memory image into Volatility 3.

bash
vol -f memory.mem windows.pslist
vol -f memory.mem windows.cmdline --pid 8844
vol -f memory.mem windows.envars --pid 8844
We find a process named DepotView.exe (PID 8844) running from C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\.
Checking its environment variables reveals a non-standard variable:
DEPOT_SESSION = CC7F-4E2A-91D3

If we try to use CC7F-4E2A-91D3 directly as the RC4 key, it fails. It is an input, not the final key.

Checking the loaded DLLs reveals a classic DLL Side-Loading attack:

bash
vol -f memory.mem windows.dlllist --pid 8844 | grep -i version
Two version.dll files are loaded: the legitimate one from System32, and a malicious one planted right next to DepotView.exe. Because of Windows' DLL search order, the app loads the malicious one first.

🛠️ Step 4: Reverse Engineering the Malicious DLL
We dump the malicious version.dll from memory and inspect its strings. We find it intercepts a specific version-resource query: \StringFileInfo\040904b0\DepotToken.

Disassembling the DLL reveals the hook logic for VerQueryValueW:

assembly
; ...
mov  eax, ecx        ; loop counter i
idiv r8d             ; i % len(env)
movzx eax, BYTE PTR [rsp+rdx+0x20]   ; env[i % len(env)]
xor  al, BYTE PTR [r10+rcx]          ; ^ blob[i]
mov  BYTE PTR [r9+rcx], al           ; token[i]
; ...
The DLL constructs the DepotToken at runtime by XORing an embedded 23-byte blob against the DEPOT_SESSION environment variable.

We can replicate this in Python:

python
env  = b"CC7F-4E2A-91D3"
blob = bytes.fromhex("170b7a3d795c766d0f1c5e59306c0b0344196a042b011e")
token = bytes(env[i % len(env)] ^ blob[i] for i in range(23))
print(token)
# Output: b'THM{Th3_N1ght_H@s_G0n3_'
The token is not only the key but also the first half of the flag!

🏁 Step 5: Decrypting the Final Flag
Now we take the derived token, use it as the RC4 key, and decrypt the sealed hex payload from the PCAP:

python
def rc4(key, data):
    S = list(range(256)); j = 0
    for i in range(256):
        j = (j + S[i] + key[i % len(key)]) % 256
        S[i], S[j] = S[j], S[i]
    i = j = 0; out = bytearray()
    for b in data:
        i = (i + 1) % 256
        j = (j + S[i]) % 256
        S[i], S[j] = S[j], S[i]
        out.append(b ^ S[(S[i] + S[j]) % 256])
    return bytes(out)

sealed = bytes.fromhex("dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190")
print(rc4(token, sealed))
# Output: b'S1l3nt_Th1s_TiMe_Ar0unD}'
Combine both halves to get the final flag:
🚩 Flag: THM{Th3_N1ght_H@s_G0n3_S1l3nt_Th1s_TiMe_Ar0unD}

🧠 Key Takeaways
Attacker View:

Live off the Land: The attacker used curl and a planted version.dll to hide their tracks. The traffic looked like a normal API call, but the key was derived dynamically in memory.

Hand-rolled Crypto is Dangerous: The server generated its own 1024-bit RSA keys using primes that were too close together, allowing Fermat's method to break the encryption instantly.

No PFS = Retroactive Decryption: Because the server used TLS_RSA_WITH_AES_128_GCM_SHA256, all an attacker (or investigator) needs is the private key to decrypt saved PCAPs, even years later.

Defender View:

Enforce Forward Secrecy: Disable TLS_RSA_* cipher suites entirely. Force ECDHE for key exchange.

Key Size: Never use 1024-bit RSA in 2026. Use 2048-bit+ or ECDSA.

DLL Hijacking Mitigations: Applications running from user-writable directories (like AppData\Local) are prime targets for DLL side-loading. Enforce WDAC/AppLocker or use LOAD_LIBRARY_SEARCH_SYSTEM32 to prevent loading DLLs from the application's directory.

Endpoint Monitoring: Alert on unsigned DLLs named after common system DLLs (version.dll, wininet.dll, etc.) loading from user directories.
