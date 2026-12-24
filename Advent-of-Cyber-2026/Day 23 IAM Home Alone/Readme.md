# 🎄 Advent of Cyber 2026 — Day 23: IAM Home Alone

> **Category:** Cloud Security / AWS IAM Privilege Escalation
> **Difficulty:** Medium
> **Tools:** AWS Console, IAM, S3, Lambda, CloudShell
> **Theme:** Final Stand — regaining control of the Power Plant's AWS account

---

## 📖 Overview

Techo's hideout is the Wareville Power Plant. But the plant's control systems are locked behind an AWS account, and Techo has locked McSkidy and Echo out.

McSkidy remembers an old temporary account. Using it, you will enumerate IAM identities, chain two role assumptions, pull an access code from an S3 bucket, and invoke a Lambda function to unlock the plant and retrieve the final flag.

---

## 🎯 Learning Objectives

- Enumerate IAM users, policies, and roles from the AWS Console
- Understand what IAM role assumption ("Switch Role") does and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function

---

## 🖥️ Setup

1. In the room, click **Cloud Details** → **Generate Environment**.
2. Open the **Credentials** tab and log in to the AWS Console.
3. Ensure you are in the **us-east-1** region.

---

## 🔍 Task 2: Enumeration

### Enumerating IAM Users

Navigate to **IAM → Users**. The account contains **6 IAM users** total, including your temporary account .

### Inspecting the Temporary User's Policy

Click your temporary user and inspect the attached policy (`TempUserPolicy`). Key permissions include:

- `sts:AssumeRole` — scoped to specific roles
- `iam:ListRoles`, `iam:GetRole`, `iam:ListRolePolicies`, `iam:GetRolePolicy`
- `s3:ListAllMyBuckets`, `s3:GetBucketLocation`
- `cloudshell:*`

The `sts:AssumeRole` permission is the critical one — it allows you to temporarily become another role .

### Answer

| Question | Answer |
|---|---|
| How many IAM users are there in total in this account? | **6** |

---

## 🗺️ Task 3: Finding A Way

### Tracking Down the Role

Navigate to **IAM → Roles**. Look for a role name that matches what the policy allows you to assume.

The role is **`PowerPlantAuditRole`**.

Check two tabs:

- **Permissions** — grants read access to a specific S3 bucket
- **Trust relationships** — confirms your temporary user is trusted to assume this role 

### Answer

| Question | Answer |
|---|---|
| What is the name of the first role you found? | **PowerPlantAuditRole** |

---

## 🪜 Task 4: Escalation

### Becoming the Auditor

Click the account menu in the top-right corner → **Switch Role**.

Fill in:

- **Account ID** — your AWS account ID
- **Role name** — `PowerPlantAuditRole`

Click **Switch Role**. You are now operating as the Audit role .

### Into the Vault (S3)

Search for **S3** and open the service. There is one bucket:

```
wareville-powerplant-vault-<ACCOUNT_ID>
```

Inside are four objects. The two critical ones are :

| File | Content |
|---|---|
| `password.txt` | **`TechoWasHere99`** |
| `ops-access.txt` | Points to `PowerPlantOpsRole` |

The `ops-access.txt` file reads:

> "Ops role for PowerPlant systems: PowerPlantOpsRole. Assume it if you actually need to touch the controls."

### Answer

| Question | Answer |
|---|---|
| What is the access code you found inside the vault? | **TechoWasHere99** |
| What is the name of the second role, the one found in the vault file? | **PowerPlantOpsRole** |

---

## 🔓 Task 5: Unlock

### Becoming Ops

Switch role again, this time using **`PowerPlantOpsRole`**.

This role grants Lambda permissions:

- `lambda:ListFunctions`
- `lambda:GetFunction`
- `lambda:GetFunctionConfiguration`
- `lambda:InvokeFunction` — scoped to `PowerPlantUnlock` 

### Find the Control Function

Search for **Lambda** and open the service. Click the **`PowerPlantUnlock`** function.

In the **Code** tab, click **Test** and create a new test event.

### First Test (Empty Payload)

Clear the values between the curly brackets and invoke:

```json
{}
```

Response:

```json
{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked.",
  "components": [
    "[ ] Reactor Core - LOCKED",
    "[ ] Cooling System - LOCKED",
    "[ ] Turbine Control - LOCKED",
    "[ ] Main Gate - LOCKED",
    "[ ] Security Doors - LOCKED"
  ]
}
```

### Second Test (With Access Code)

Update the test event to include the password found in S3:

```json
{
  "password": "TechoWasHere99"
}
```

Invoke the function again.

Response:

```json
{
  "status": "ACCESS GRANTED",
  "components": [
    "[X] Reactor Core - UNLOCKED",
    "[X] Cooling System - UNLOCKED",
    "[X] Turbine Control - UNLOCKED",
    "[X] Main Gate - UNLOCKED",
    "[X] Security Doors - UNLOCKED"
  ],
  "flag": "THM{th3_f1n4l_sh0wd0wn}"
}
```

### Answer

| Question | Answer |
|---|---|
| What is the flag returned once the Power Plant is unlocked? | **THM{th3_f1n4l_sh0wd0wn}** |

---

## 🧠 Key Takeaways

**Attacker / Investigator view:**
- Forgotten temporary accounts with `sts:AssumeRole` are quiet entry points even when primary accounts are locked down .
- Role chaining (`PowerPlantAuditRole` → `PowerPlantOpsRole`) can escalate from read-only S3 access to Lambda invocation.
- Plaintext secrets and role hints stored in S3 are directly exploitable.

**Defender view:**
- Audit forgotten and temporary accounts regularly.
- Never store access codes or internal role documentation in readable object storage — use AWS Secrets Manager or SSM Parameter Store .
- Restrict cross-role chaining and review IAM trust policies. Apply least privilege so an audit role cannot lead directly to operational execution .

---

## ✅ Final Answer Summary

| Task | Question | Answer |
|---|---|---|
| 2 | How many IAM users are there in total? | **6** |
| 3 | What is the name of the first role you found? | **PowerPlantAuditRole** |
| 4 | What is the access code found inside the vault? | **TechoWasHere99** |
| 4 | What is the name of the second role found in the vault file? | **PowerPlantOpsRole** |
| 5 | What is the flag returned once the Power Plant is unlocked? | **THM{th3_f1n4l_sh0wd0wn}** |
