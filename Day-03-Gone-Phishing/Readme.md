# Advent of Cyber 2026, Day 3: Home Alone in Wareville

**Platform:** TryHackMe
**Topic:** Phishing awareness and email analysis

## Story

McSkidy wakes up to an empty Wareville while her SOC is flooded with alerts. The day before, everyone received a personalised email offering a fully paid December off. They believed it and left town. No firewall was breached and no password was cracked to empty the town: one convincing email was enough.

## Task 1: The Prize Draw

A "You've won a prize!" button opens a fake draw offering an iPhone 17 Pro Max. The right move is **Mark as spam**.

- **Source:** real TryHackMe prizes appear in your dashboard, not inside a task
- **Urgency:** a countdown timer pushes you to act before thinking
- **Ask:** a prize that needs you to "confirm your details" is a red flag

## Task 3: Reading the Red Flags

Phishing leans on **authority**, **tempting offers** and **urgency**. These leave visible traces:

| Red flag | What to check |
|---|---|
| Display name vs real sender | Expand the name and read the actual address |
| Lookalike domain | `wareviIle.thm` (capital I) or `warevile.thm` (missing l) |
| Masked link | Hover (desktop) or long-press (mobile) to see the destination |
| Urgency and pressure | Slow down when a message rushes you |
| Generic greeting | "Dear Customer" suggests a mass mailing |

Good grammar no longer proves anything, since AI can write clean, personalised phishing.

**Method:** verify the source, then the destination, then the request.

The room's 2016 campaign example shows why the link matters: the sender, greeting and grammar looked fine, but the button used a `bit.ly` shortener.

### Answers

| Question | Answer |
|---|---|
| Action to preview a link on desktop | `hover` |
| Type of domain in `@wareviIle.thm` | `lookalike domain` |
| Separate, known-good route to confirm a request | `second channel` |

## Task 4: The Verdict

You play McSkidy and classify her inbox, with two lives. The rule given: real TBFC emails and links end in `wareville.thm`.

| Email | Verdict | Why |
|---|---|---|
| Missed Delivery: redelivery fee | Phishing | `warevile-post.thm` lookalike, "Dear Customer", asks for payment |
| Free World Cup 2026 Fan Bundle | Phishing | Unrelated `fanbundle-rewards.info` domain, generic greeting, closing-tonight pressure |
| Scheduled Maintenance This Weekend | Legitimate | Link on `wareville.thm`, no action required |
| Stay Alert for Phishing | Legitimate | Safe advice, no link, no request for data |
| Office Supplies Delivery Confirmation | Legitimate | Link on `wareville.thm`, routine and low pressure |
| Quick Favor, Need This Handled Today | Phishing | Gift card request, urgency, secrecy, no name in greeting |
| TBFC Cloud Drive Account Blocked | Phishing | Deceptive domain, 24-hour deletion threat, "Dear Customer" |
| A Fully Paid December Off | Phishing | `tbfc-holiday-2026.thm` is not `wareville.thm`, too good to be true, deadline |

### Two worth a closer look

**Cloud Drive:** in `wareviIle.thm-file-restore.net`, the registered domain is `thm-file-restore.net`. `wareviIle` is only a subdomain, with a capital I posing as an l.

**Gift cards:** there is no link or attachment to inspect. The request itself is the red flag, so confirm it through a second channel.

## Flag

`THM{REDACTED}`

## Takeaways

- Read the real address, not just the display name
- Read a domain from the right: the end shows who owns it
- A personalised greeting does not make an email safe
- No link does not mean no threat
