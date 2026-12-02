# Advent of Cyber 2026, Day 2: Key Under the Mat

**Platform:** TryHackMe  
**Topic:** Password security, password managers, MFA  
**Time:** about 30 minutes

## Story

Someone broke into several elf accounts on SleighTrack, Wareville's gift-tracking system, and tampered with shipment routes for three regions. The cause was weak passwords such as `snowflake123`, `santa` and `wareville1`. The job is to work out why they failed and what a strong password looks like.

## What makes a password weak

A password is weak if an attacker can guess or crack it with little effort.

| Example | Problem |
|---|---|
| `123456` | Simple number sequence |
| `password` | Dictionary word |
| `sarah1990` | Name and birth year |
| `qwerty` | Keyboard walk |
| `iloveyou` | Common phrase |
| `Fluffy99` | Likely a pet name, and short |

## How attackers get in

| Attack | Method | Exploits |
|---|---|---|
| Brute force | Tries every combination | Short, simple passwords |
| Dictionary | Tries words and leaked passwords | Predictable choices |
| Credential stuffing | Replays leaked logins on other services | Password reuse |

## Building a strong password

1. **Make it long.** Length matters most, so string several words together.
2. **Make it unpredictable.** Pick random, unrelated words, ideally with a generator or dice.
3. **Add some complexity.** Use symbols or numbers as extras. Swaps like `P@ssw0rd!` are easily cracked.

Use each password in one place only.

## Password managers and MFA

A password manager (for example 1Password or KeePass) generates and stores a unique password for every account. You only need to remember the **master password**.

MFA asks for factors from different categories: something you **know**, something you **have**, or something you **are**. A stolen password alone is then not enough. Some MFA methods, such as typed one-time codes, can still be phished. Passkeys and hardware security keys resist phishing much better.

## Questions

| Question | Answer |
|---|---|
| Technique that reuses a leaked password across services | Credential stuffing |
| Error behind passwords like `qwerty` and `tyuiop` | Keyboard walk pattern |
| Most important password best practice | Length |
| The password you can't forget with a password manager | Master password |

## PassSec challenges

Flags are redacted so you can solve these yourself.

| Challenge | Flag |
|---|---|
| The Break-In | `THM{REDACTED}` |
| The Stalker's Notebook | `THM{REDACTED}` |
| The Spare Key | `THM{REDACTED}` |

## Takeaways

- Long, random and unique beats short and "complex".
- One reused password can turn a single breach into many.
- Use a password manager, and turn on MFA.
