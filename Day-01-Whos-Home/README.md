# Advent of Cyber 2026: Day 1, Who's Home?

> McSkidy isn't alone in Wareville. Can she find out who's home by assessing user accounts?

**Topics:** Account auditing · Windows Event Logs · Incident investigation

---

## Overview

The goal is to find an account on the Wareville Workstation that shouldn't be there, and disable it. The workstation runs **ElfOS**, which works like Windows and uses the same Event IDs.

The investigation answers these questions:

1. Which accounts exist?
2. Which of them have admin rights?
3. Which accounts were created, and by whom?
4. Which accounts logged in while Wareville was empty?
5. Which of these have no legitimate explanation?

## Tools Used

| Tool | Purpose |
|---|---|
| Local Users and Groups | List accounts and group members, disable accounts |
| Event Viewer | Review the Security log |
| Notice Board and Mail | Check whether each suspect has a reason to be there |

## Setup

Click **View Site** to open the Wareville Workstation, then click **Power On**. McSkidy logs in to her admin account.

---

## Investigation

### Step 1: Who has access?

Open **Local Users and Groups** and check the **Users** folder, which lists every account on the machine.

This gives a list of what exists. An unfamiliar name is worth noting, but is not proof of anything by itself.

### Step 2: Who are the admins?

Open **Groups → Administrators** to see its members.

Administrator accounts hold the "master key" to the machine, so every member should have a reason to be there.

### Step 3: Who's new?

1. Open **Event Viewer**. The **Security** log opens by default.
2. Click **Filter Current Log...**
3. Enter Event ID `4720` (a user account was created).
4. Click **OK**.
5. Open each event and note **who** created **which** account.

### Step 4: Who was active last night?

1. Click **Filter Current Log...** again.
2. Change the Event ID to `4624` (an account successfully logged on).
3. Note the account name for each login in the window below.

| Window | Time |
|---|---|
| Wareville emptied | 30 Nov 2026, 18:00 |
| McSkidy logged in | 1 Dec 2026, 08:00 |

Any login between these two times happened overnight.

> The lab shows dates as **day/month**, so `01/12/2026` means 1 December 2026.

### Step 5: Check the alibis

Every account noted in Steps 3 and 4 is a suspect. Check the **Notice Board** and **Mail** for a legitimate reason for each one.

A new account or an overnight login is not automatically malicious. It has to be compared with what the organisation expected to happen. The suspect with **no explanation at all** is the unwanted guest.

### Step 6: Lock them out

1. Return to **Local Users and Groups**.
2. Double-click the suspicious account.
3. On the **General** tab, tick **Account is disabled**.
4. Click **Apply**.

Disabling the correct account reveals the flag. In the lab, choosing the wrong one shows a warning and re-enables it.

---

## Answers

| Question | Answer |
|---|---|
| Who is the Employee of the Month? | `<add your answer>` |
| Who is the new intern? | `<add your answer>` |
| What is the flag after disabling the imposter's account? | `THM{REDACTED}` |

---

## Key Takeaways

- **Audit accounts regularly.** You can't spot an intruder without knowing who should have access.
- **Watch privileged groups.** An unexpected administrator is a high-priority finding.
- **Know your Event IDs:**

| Event ID | Meaning |
|---|---|
| `4720` | A user account was created |
| `4624` | An account was successfully logged on |

- **Context matters.** Logs show what happened. Other records help show whether it was expected.
- **On real Windows systems,** also check the Logon Type in `4624` events. Many are routine service or system logons. Event ID `4732` is useful too, as it records a member being added to a security-enabled local group.
- **During real incidents,** disabling an account is only one containment step. Follow the response process, preserve the logs, and check what else the account did.

## What's Next

The room hints that the root cause of the malicious user's admin access is related to **passwords**. The next day's topic is password security.

---

*Writeup for learning purposes, based on a TryHackMe Advent of Cyber 2026 lab.*
