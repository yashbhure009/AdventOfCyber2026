# 🎄 Advent of Cyber 2026: Day 9, One Number Away

> Next Door Neighbour: how changing one number in a web address exposed other people's private accounts.

**Topics:** IDOR (Insecure Direct Object Reference) · URL parameters · Enumeration · Authentication vs authorisation · Broken access control

---

## 📖 Overview

McSkidy now knows she is dealing with the **GET Bandits**. The Gazette's subscriber portal holds the names, addresses and payment details of thousands of Wareville residents, and she is worried about how much damage they have already done. Using her own subscriber login, she tries the first thing the bandits would have tried.

**Learning objectives**

- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

## 🧰 Setup

| Component | Purpose |
|---|---|
| Target VM (Start Lab Machine) | The Gazette subscriber portal, ready after about 2 minutes |
| AttackBox | Browser-based attacking machine, used to open `http://MACHINE_IP/` |

The room supplies McSkidy's own subscriber login for the portal. IPs in this writeup are placeholders because they change every session.

> ⚠️ Only test systems you own or are explicitly authorised to test, such as this lab.

---

## 🧥 Task 2: The coat check

### The analogy

At a hotel coat check you hand over your coat and get ticket **42**. If the attendant never looks at your face, you can ask for ticket **43** and get someone else's coat. You didn't pick a lock. You asked, and nobody checked.

Websites do this constantly.

### What an IDOR is

**IDOR** stands for **Insecure Direct Object Reference**. Websites store data in numbered slots and often put that number straight into the address so the site knows what to fetch. It becomes an IDOR when the site returns whatever number you ask for **without checking that it is yours**.

### Step 1: Look at your own account first

I signed in as McSkidy and landed on her account page. The address ended with:

```text
http://MACHINE_IP/account.php?user_id=54
```

A web address carries instructions as well as a location:

| Part | Meaning |
|---|---|
| Before `?` | Which page you want (`account.php`) |
| After `?` | Instructions for that page, as `name=value` pairs called **parameters** |
| `user_id=54` | The parameter name is `user_id` and the value is `54`, McSkidy's slot number |

The page shows her account because **the address says 54**, not because she is logged in as herself.

### Step 2: Change one number

I changed `54` to a different number and pressed Enter. Another subscriber's account loaded, with their name, address and private account notes. No tools, no payload, and nothing unusual in the logs.

### Step 3: See how far it goes

Every subscriber is behind one of these numbers. Accounts are created in order, so the smallest numbers are the oldest accounts, which tend to belong to the people who set the whole thing up. I worked down to:

```text
http://MACHINE_IP/account.php?user_id=1
```

This was the Gazette's **Head of Security** (Wendell Barlowe). His account notes held the flag and a note about what has been happening in Wareville, suggesting the attacker read the town before writing to it.

### Enumeration

Trying every number in turn is called **enumeration**. By hand it works for a few accounts. An attacker would script it to request every number from 1 upwards and save the results, which could empty a site with fifty thousand subscribers in minutes. Real breaches of millions of customer records have happened this way.

---

## 🔐 Why did it work?

McSkidy logged in with her own real password, yet the site let her read someone else's account.

| Check | Question it answers | Did the portal do it? |
|---|---|---|
| **Authentication** | Who are you? | ✅ Yes, via login |
| **Authorisation** | Are you allowed to have *this specific thing*? | ❌ No |

The portal confirms you are logged in as *somebody*, then trusts the number in the address bar. Being logged in as a user gets treated as permission to see **any** user.

The missing check was there in **both** requests, including the one for her own account (54). It simply wasn't visible until she asked for something that wasn't hers.

> "They checked my ticket. They never checked my face."

---

## 🩹 Hiding the number is not a fix

| Attempt | Why it fails |
|---|---|
| **Disguise the number.** `user_id=54` becomes `user_id=NTQ=` | `NTQ=` is just 54 in **Base64**, a reversible encoding and not encryption. Anyone can decode it with `base64 -d` or CyberChef, change it, and re-encode it. This costs the attacker seconds. |
| **Long random identifiers** instead of 1, 2, 3 | This genuinely helps and is worth doing, because there is no next number to guess. But if an attacker gets a valid ID some other way, such as a shared link or a forwarded email, the site still hands over the account. Guessing got harder, but asking didn't. |
| **The real fix** | The server checks **every time** that the requested account belongs to the logged-in user before sending anything back. It must happen on the server, because anything the browser is trusted to enforce can be ignored. |

---

## ✅ Answers

<details>
<summary>⚠️ Spoilers: click to reveal</summary>

| Question | Answer |
|---|---|
| Name of the parameter that decides which account is displayed | `user_id` |
| Flag stored in the head of security's account notes | `THM{REDACTED}` |

</details>

---

## 🧠 Key Takeaways

**Attacker view**

- **Check the address bar.** Any number or ID you can change is worth testing.
- **Test with your own account first** to understand the pattern, then change the value.
- **Low IDs often belong to privileged users,** such as admins and staff.
- **Enumeration scales.** What takes a person a few minutes by hand takes a script seconds.

**Defender view**

- **Authentication is not authorisation.** Logging in proves who you are, not what you may see.
- **Check ownership on the server for every request,** not just at login.
- **Encoding is not protection.** Base64 and similar tricks are reversible.
- **Unpredictable IDs are defence in depth,** not a fix on their own.
- **Test for it.** Request another user's resource with your own session and confirm it is refused.
- **Watch the logs** for a single user requesting many sequential IDs.

## 🔗 What's Next

> "If the portal was this easy, what about everything else in this town?"

For more practice, the room points to TryHackMe's dedicated **IDOR** room.

---

*Writeup for learning purposes, based on a TryHackMe Advent of Cyber 2026 lab. The flag is redacted on purpose.*
