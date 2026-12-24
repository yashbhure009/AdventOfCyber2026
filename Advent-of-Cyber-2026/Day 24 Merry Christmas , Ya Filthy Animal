# Advent of Cyber 2026 — Day 24: The Final Showdown

**Flag:** `THM{A0C_2026_C0mpl3t3}`

## Overview

Day 24 is a boss-level revision game rather than a typical guided room. Techo (the rogue pentester) has four escape routes, and each route is a Peggle-style board that tests one week of the month's content:

| Level | Route | Revision |
|---|---|---|
| 1 | The Phishing Pier | Week 1 |
| 2 | The Web Portal Tunnel | Week 2 |
| 3 | The SOC Blind Spot | Week 3 |
| 4 | The Cloud Uplink | Week 4 |

You aim with the mouse, click to fire, and clear every peg to lock the route. Every second shot is a **question shot** — three pegs are labelled A/B/C, all other pegs go see-through, and you answer by hitting the peg you believe is correct. A correct answer detonates that peg plus its neighbours (fastest way to clear a board); a wrong answer reveals the correct one. If you run out of balls, a correct bonus question earns another ball — there's no game over, so you can keep going.

## Approach

**Mechanics, not memorisation.** The room explicitly warns that questions are randomised, so the walkthrough video won't match your order. The winning strategy is to treat each board as a physics puzzle first and a quiz second:

1. **Clear the field with normal shots** — bank off the walls to reach awkward pegs, and prioritise clusters where one bounce can tag several pegs.
2. **Use question shots as board-clearers** — a correct answer wipes the target peg and its neighbours, so aim for the peg in the densest cluster among A/B/C when you're confident, and use the reveal on a wrong answer as a free correction (you still get the info for next time).
3. **Don't panic on empty** — bonus questions are the safety net; answer one correctly and you're back in business.
4. **Read the question, not the peg** — the pegs are just A/B/C labels; the actual revision content is what Week 1–4 covered (phishing, web exploitation, SOC/blue-team detection, cloud security).

**My run:** 4/4 routes locked, 27/31 questions right, final score 4,480. The four misses were all on question shots where I gambled on a cluster instead of reading the prompt carefully — a good reminder that the "fast" play is only fast if the answer is right.

## Key takeaways

- The room is a **cumulative revision checkpoint** — it doesn't teach anything new, it tests whether the month's concepts stuck.
- Randomised questions mean **no answer key exists**; the intended skill is applying Week 1–4 knowledge under time/physics pressure.
- The "no game over" design is deliberate: the room wants completion and reinforcement, not punishment.
- Completing all four routes awards the final flag and wraps the event: **`THM{A0C_2026_C0mpl3t3}`**.

## Closing

That's Advent of Cyber 2026 done — 24 days of phishing, web, SOC, and cloud fundamentals, capped with a boss fight that made you use all of it. Happy holidays from team THM, and see you next year. 🎄
