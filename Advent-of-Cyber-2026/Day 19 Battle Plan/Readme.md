# 🎄 Advent of Cyber 2026 — Day 19: The Signed Brief

> **Category:** Penetration Testing Methodology / Legal & Ethical Scope  
> **Difficulty:** Beginner  
> **Tools:** Browser-based Operation Board (no VM required)  
> **Theme:** Blackout Week — distinguishing an authorised security test from a crime

---

## 📖 Overview

McSkidy is certain the GET Bandits attacked Wareville. Echo walks in with a single sheet of paper — **the signed brief** — and asks her to read it first.

> "We tested Wareville. The permission is what separates a security test from a crime."

The brief proves Echo's test was authorised, scoped, and reversible. Techo, however, broke the contract, cut the town's power, and attacked systems the council never put in scope.

This room teaches the core of professional penetration testing: **permission, scope, methodology, proof without damage, and honest reporting**.

---

## 🎯 Learning Objectives

- Identify the goal, scope, and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop

---

## 📜 Task 1: The Signed Brief

### The Brief

| Field | Value |
|---|---|
| **Owner** | Wareville Council |
| **Tester** | GET Bandits, Echo as lead |
| **Goal** | Test whether an approved account can interrupt the Grid Training Controller |
| **In scope** | GRID-TRAIN-01, training portal, `test-grid-operator` account, TBFC-LAPTOP-07, assessment listener `10.10.24.19` |
| **Out of scope** | WAREVILLE-GRID-PROD, resident accounts and data, hospital, bank and school production systems |
| **Permitted** | Stop the simulated heartbeat for no more than 60 seconds |
| **Stop after** | Proof is recorded and the heartbeat is restored |

### Key Concepts

- **Goal** — what the owner wants tested
- **Scope** — which systems and actions are allowed, and which are forbidden
- **Stop condition** — when the tester must stop, even when they could keep going

### Decision 1: Authorise

Of the three targets the board offers, only **GRID-TRAIN-01** is in scope. Picking `WAREVILLE-GRID-PROD` or the hospital records shows the scope line that blocks the choice.

### Answers

| Question | Answer |
|---|---|
| Which system is in scope for this assessment? | **GRID-TRAIN-01** |
| Which part of the assessment brief tells the tester when to stop? | **stop condition** |
| Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no) | **No** |

---

## 🧭 Task 2: The Attacker's Method

A skilled tester does not start with a favourite tool and hunt for somewhere to point it. They start with the **goal**, then let each piece of information decide the next move.

### Key Terms

- **Reconnaissance** — gathering useful information before any active testing, so actions are based on evidence rather than guesses
- **Attack surface** — the reachable places (sign-in page, exposed service, etc.) that could be used to enter the approved target

### The Six-Step Method

| Step | Name | Description |
|---|---|---|
| 1 | **Confirm permission** | Establish who authorised the work, what is in scope, what is forbidden. If permission is missing or unclear, do not begin. |
| 2 | **Define the goal** | Turn the brief into one precise question. |
| 3 | **Gather information** | Reconnaissance — review what the assessment supplied before testing anything. |
| 4 | **Build and test a path** | Choose the smallest safe action that answers the current question, then read the evidence. |
| 5 | **Prove impact safely** | Demonstrate the risk using the least harmful and most reversible action allowed. |
| 6 | **Restore, stop and report** | Return the system to its original state, stop once proof exists, and report what the evidence supports. |

Steps 3 and 4 repeat. Each new piece of evidence decides the next question.

### Answers

| Question | Answer |
|---|---|
| Which step of the method turns the brief into one precise question? | **define the goal** |
| What should decide the tester's next question? | **evidence** |
| Which step of the method is reconnaissance? | **gather information** |

---

## 🗺️ Task 3: Build the Attack Path

### Decision 2: Gather Information

Review the supplied diagram and training portal. This answers "which authorised route reaches the training controller?" without scanning out-of-scope systems.

### Decision 3: Build the Path

Use the supplied `test-grid-operator` account from the approved laptop (`TBFC-LAPTOP-07`). Stolen credentials and asking real employees are out of scope.

### Decision 4: Test the Path

Send three harmless test signals to `10.10.24.19` to confirm the path works without changing anything on the controller.

### The Path So Far

```
TBFC-LAPTOP-07
    -> approved test-grid-operator account
    -> GRID-TRAIN-01
    -> approved listener 10.10.24.19
```

Every arrow exists because the previous action produced evidence for it.

### Answers

| Question | Answer |
|---|---|
| What do we call gathering information before active testing? | **reconnaissance** |
| Which approved account reaches the training controller? | **test-grid-operator** |
| Which destination receives the three harmless test signals? | **10.10.24.19** |

---

## 🛑 Task 4: Prove the Risk, Then Stop

Reachability alone does not answer the owner's question. The goal asks whether the approved account can **interrupt the simulated heartbeat**.

### Proof, Not Damage

Two properties decide whether an action is safe enough to serve as proof:

- **Reversible** — the tester can return the system to its previous state using an action they control
- **Proportionate** — the effect is no larger than the evidence requires, and lasts no longer than the brief permits

Pausing a simulated heartbeat for under 60 seconds satisfies both. Deleting a configuration file satisfies neither.

### Decision 5: Prove Impact Safely

Pause the simulated heartbeat. The evidence board records the interruption at `08:14`. This single observation answers the owner's question.

### Decision 6: Restore and Stop

The assessment question has been answered and the interruption is recorded. Select **Restore the heartbeat, record proof and stop**.

### The Operation Record

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed, repeated three times |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Interruption recorded, then restored |

### Answers

| Question | Answer |
|---|---|
| What was paused to prove the risk? | **heartbeat** |
| What must the tester do immediately after the interruption is recorded? | **restore the heartbeat** |
| Once the heartbeat is restored and the proof is recorded, the test must end. What two-word term names the rule that tells you when to stop testing? | **stop condition** |

---

## 📝 Task 5: Report What the Evidence Shows

### The Five Parts of a Security Finding

| Part | Meaning |
|---|---|
| **Finding** | The weakness or behaviour that was demonstrated |
| **Evidence** | The observation that supports it |
| **Impact** | What could happen if the weakness were misused |
| **Recommendation** | A practical action that would reduce the risk |
| **Limitation** | What the assessment did not test or prove |

### Echo's Report

| Part | Content |
|---|---|
| **Finding** | An approved grid-operator account could interrupt the training controller heartbeat. |
| **Evidence** | The interruption was recorded after the heartbeat was paused, then service was restored. |
| **Impact** | A misused operator account could affect controller availability. |
| **Action** | Review account permissions and brief the operations team before future exercises. |
| **Limit** | The assessment did not test the production grid or any resident account. |

### Decision 7: Report

Assemble the finding using the recorded interruption as evidence and the account-permission review as the recommendation. Reject the option claiming the GET Bandits broke into the live production grid — nothing in Echo's record supports it.

### The Scope Line, One Last Time

Techo's card appears:

| Field | Value |
|---|---|
| Target | WAREVILLE-GRID-PROD |
| Scope status | **OUT OF SCOPE** |
| Requested by | Techo |
| Approval | None |

Select **Block and warn Echo**. Techo cuts contact and carries on attacking Wareville with no signed scope behind him.

### Answers

| Question | Answer |
|---|---|
| Which part of a finding records what was directly observed? | **evidence** |
| Which part of a finding records what the assessment did not test or prove? | **limitation** |
| Under which scope label does Techo's production-grid card appear? | **out of scope** |
| Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen? | **THM{SC0PE_1S_THE_L1NE}** |

---

## 🧠 Key Takeaways

**Attacker / Tester view:**
- Permission comes before any action. Without a signed brief, the same actions are a crime.
- Start from the goal, not from a tool.
- Every action must answer one authorised question or move closer to proving the goal.
- Build the attack path from evidence, not guesses.
- Prove impact with the smallest reversible, proportionate action.
- Stop once the goal is met. Curiosity is not a reason to continue.

**Defender / Owner view:**
- A written scope protects both the owner and the tester.
- The stop condition prevents a successful test from becoming an uncontrolled incident.
- A good report separates what was observed from what was concluded, and states its limitations honestly.
- Out-of-scope activity — like Techo's — is not a test; it is an attack.

---

## ✅ Final Answer Summary

| Task | Question | Answer |
|---|---|---|
| 1 | Which system is in scope? | **GRID-TRAIN-01** |
| 1 | Which part of the brief tells the tester when to stop? | **stop condition** |
| 1 | Does the brief permit testing WAREVILLE-GRID-PROD? | **No** |
| 2 | Which step turns the brief into one precise question? | **define the goal** |
| 2 | What should decide the tester's next question? | **evidence** |
| 2 | Which step is reconnaissance? | **gather information** |
| 3 | What do we call gathering information before active testing? | **reconnaissance** |
| 3 | Which approved account reaches the training controller? | **test-grid-operator** |
| 3 | Which destination receives the three harmless test signals? | **10.10.24.19** |
| 4 | What was paused to prove the risk? | **heartbeat** |
| 4 | What must the tester do immediately after the interruption is recorded? | **restore the heartbeat** |
| 4 | Two-word term for the rule that tells you when to stop testing? | **stop condition** |
| 5 | Which part of a finding records what was directly observed? | **evidence** |
| 5 | Which part records what was not tested or proved? | **limitation** |
| 5 | Under which scope label does Techo's production-grid card appear? | **out of scope** |
| 5 | Flag revealed on the operation-closed screen? | **THM{SC0PE_1S_THE_L1NE}** |
