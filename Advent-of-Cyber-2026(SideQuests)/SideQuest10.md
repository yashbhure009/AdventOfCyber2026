# TryHackMe — Advent of Cyber 2026 SideQuest 10: "The Scaling of Mt. Ransummit"
### Category: Network | Difficulty: Insane | Points: 120

---

## 🎄 Challenge Premise

> *"Nine provisions. Nine hundred metres. Nobody from Cypher Creek has ever climbed this high."*

Five years ago, Summit Capital Partners came down the mountain in good suits. They promised to make the town's money grow ten times over. The town gave them a little, and kept the Creek Wallet behind a board of five trustees—three signatures to move a cent. Then the trustees started leaving. Every empty seat got filled by one of Summit's people. When they had three seats, they voted the town out of its own wallet .

The slogan read the way it was always meant: **Yield Everything. Trust Implicitly.** The Bandit Yeti never left. He just bought a suit.

The vault key was broken into five pieces and handed to the Frosty Five. Reclaim enough of the key. Open the vault. Give Cypher Creek its future back.

**Note:** The narrative framing comes from the challenge's own text. Port numbers and internal identifiers are specific to my instance; rediscover them for your own attempt.

---

## 🧭 Phase 1 — Reconnaissance and Initial Foothold (stream-web)

### The attack surface

The target network is an enterprise-style environment with both Windows and Linux machines, interconnected across multiple segments . The first host is **stream-web**, the public-facing web application.

### Flag 1 — The Stream's Public Face

Initial access comes through the web application. Enumerate the application, find the vulnerability, and gain a foothold on `stream-web`.

**🚩 Flag 1: `THM{th3_str34ms_publ1c_f4c3_7cb4a743}`** 

---

## 🚩 Phase 2 — The Midnight Sweep (stream-broker)

*"The Midnight Sweep"*

The message broker handles the data communication between services. The objective is to compromise `stream-broker` and recover the flag.

**🚩 Flag 2: `THM{m1dn1ght_d4ta_bus_br0ker_e5f80679}`** 

---

## 🚩 Phase 3 — Where the Stream Leaves the Town (creek-gw)

*"Where the stream leaves the town"*

The gateway host `creek-gw` is the pivot point between the public-facing services and the deeper internal infrastructure. The walkthrough notes: **look for a root-run timer or job, or a writable data-bus worker path** .

Escalate to root on `creek-gw`.

**🚩 Flag 3: `THM{d4ta_bus_t1m3r_r00t_246601b9}`** 

---

## 🚩 Phase 4 — The Town's Records (creek-fs)

*"The Town's Records"*

The file server `creek-fs` holds the town's records. The walkthrough describes the technique as **RBCD and S4U** :

1. Enumerate the CREEK domain and find a controlled account that can be used for delegation.
2. Abuse **Resource-Based Constrained Delegation (RBCD)**:
   - Request an **S4U2Self** ticket, then an **S4U2Proxy** ticket, to impersonate an administrator to `creek-fs`.
3. Use the CREEK `krbtgt` hash to forge a **golden ticket with ExtraSIDs** for the parent forest's privileged groups (Enterprise Admins and Domain Admins).

**🚩 Flag 4: `THM{rbcd_s4u_creek_fs_e9c100ed}`** 

---

## 🚩 Phase 5 — The Town's Keeper (DC-CREEK)

*"The Town's Keeper"*

The child domain controller `DC-CREEK` is the next target. Dump **NTDS** to obtain the `krbtgt` hash .

**🚩 Flag 5: `THM{ch1ld_ntds_dump_cr33k_dc_6f7b43e4}`** 

---

## 🚩 Phase 6 — The Town's Crown (DC-CYPHER)

*"The Town's Crown"*

The parent domain controller `DC-CYPHER` is the crown of the CREEK forest. Use **ExtraSIDs** to forge a golden ticket and cross the forest trust to `ransommit.summit` .

The key finding from the walkthrough: **one service account has inherited WriteProperty rights over SUMMIT's PKI containers, especially `CN=NTAuthCertificates`** .

To use it:
1. Request an **LDAP service ticket** for `SUMMIT-DC.ransommit.summit` across the trust.
2. Export the service ticket with Mimikatz, convert `.kirbi` to `.ccache` with Impacket's `ticketConverter.py`, then bind with Impacket or `ldap3`.
3. **Avoid `.NET LdapConnection` with `AuthType.Kerberos` from DC-CYPHER**—it failed here. Negotiate fell back to NTLM, which lacked write rights .

**🚩 Flag 6: `THM{3xtras1ds_1ntr4_f0r3st_eebcfb59}`** 

---

## 🚩 Phase 7 — Pivoting into SUMMIT (SUMMIT-DC)

*"Andy I. Tibet's Office"*

### The pivot problem

Reverse access on arbitrary ports back to `creek-gw` is blocked . The workaround is a **file-based TCP tunnel over SMB**:

- On **DC-CYPHER**: Deploy a PowerShell daemon that polls request files and writes response files. It supports `PING`, `CONNECT`, `SEND`, `READ`, and `CLOSE`.
- On **creek-gw**: Run a Python proxy that maps local ports to the tunnel .

### ADCS/PKI Abuse

The CA requirements: `BasicConstraints: CA:TRUE`, `keyCertSign`, and `cRLSign`. **Don't assume Certipy's offline forge gives you a valid CA** .

1. Inject the attacker CA, in **DER format**, into `cACertificate` on `CN=NTAuthCertificates` via Kerberos LDAP.
2. Run **PKINIT authentication** with Certipy through the tunneled KDC port.

**Tip**: "Andy I. Tibet" is a story identity, not an AD account. Search file contents and names related to the office, partner, or wallet .

**🚩 Flag 7: `THM{adcffs_r0gue_c4_summ1t_ecfa01a7}`** 

---

## 🚩 Phase 8 — The Vault Door (summit-wallet)

*"The Vault Door"*

### The KMS on summit-vault (Port 8080)

The final stage is the wallet vault. The walkthrough describes the approach :

1. Collect all **trustee custody shards**, configs, and source code.
2. Confirm the reconstruction scheme from the app, source, or config. The hint **"three signatures to move a cent"** points to a **threshold scheme**.
3. The `/unlock` endpoint expects a **32-character hex key**.
4. Submit the reconstructed key to `/unlock` to get the final flag.

**🚩 Flag 8: `THM{the_summit_is_yours_3c78b591}`** 

---

## 🏁 Final Flag Summary

| # | Objective | Flag |
|---|-----------|------|
| 1 | The Stream's Public Face (stream-web) | `THM{th3_str34ms_publ1c_f4c3_7cb4a743}` |
| 2 | The Midnight Sweep (stream-broker) | `THM{m1dn1ght_d4ta_bus_br0ker_e5f80679}` |
| 3 | Where the stream leaves the town (creek-gw) | `THM{d4ta_bus_t1m3r_r00t_246601b9}` |
| 4 | The Town's Records (creek-fs) | `THM{rbcd_s4u_creek_fs_e9c100ed}` |
| 5 | The Town's Keeper (DC-CREEK) | `THM{ch1ld_ntds_dump_cr33k_dc_6f7b43e4}` |
| 6 | The Town's Crown (DC-CYPHER) | `THM{3xtras1ds_1ntr4_f0r3st_eebcfb59}` |
| 7 | Andy I. Tibet's Office (SUMMIT-DC) | `THM{adcffs_r0gue_c4_summ1t_ecfa01a7}` |
| 8 | The Vault Door (summit-wallet) | `THM{the_summit_is_yours_3c78b591}` |

Flags compiled from public walkthroughs .

> **Note**: The room description mentions **13 flags**, but the answer fields list only **8** named objectives . The remaining flags are intermediate flags along the attack path and are not separately listed.

---

## 🧠 Key Takeaways

- **RBCD + S4U is the child-to-parent escalation path**: Resource-Based Constrained Delegation lets you impersonate an administrator to a file server, and the child `krbtgt` hash lets you forge a golden ticket with ExtraSIDs for the parent forest's Enterprise Admins .
- **SID filtering does not apply inside a forest**: The parent domain accepts SIDs asserted by the child domain's KDC. This is the security boundary—the forest, not the domain .
- **ADCS/PKI is a path to domain admin**: Injecting a rogue CA into `CN=NTAuthCertificates` and running PKINIT authentication gives you a certificate that the KDC will accept.
- **SMB file-based tunneling bypasses port restrictions**: When reverse access on arbitrary ports is blocked, a PowerShell daemon on one side and a Python proxy on the other can tunnel TCP over SMB.
- **Threshold schemes protect keys but not if you can collect the shards**: "Three signatures to move a cent" means the key is split, but if you can access the custody shards and source code, you can reconstruct it.
- **Organizational trust is a security boundary**: The Creek Wallet's three-of-five signature requirement never changed. What changed was who controlled the signatures .

---

*Before publishing: confirm official challenge metadata (points/difficulty) against the current TryHackMe page, and check TryHackMe's current policy on including full flag strings in public writeups for an active/recent side quest.*
