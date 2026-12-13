
# 🎄 Advent of Cyber 2026: Sneaking Past the Front Door

**Bank of Wareville:** How a single quote in a login form bypassed authentication entirely via SQL injection.

**Topics:** Authentication Bypass · SQL Injection (SQLi) · Tautologies · SQL Comments · Parameterised Queries

---

## 📖 Overview

With Wareville empty for December, McSkidy monitors the SOC hall alone. An alert flags the **GET Bandits** hitting the **Bank of Wareville Admin Portal** with their signature move: slipping straight past a login screen without a valid password.

Seeing that they left a stash of operation files behind the dashboard, McSkidy recreates their exact attack to recover the intel.

### Learning Objectives

- Understand what an authentication bypass is and why login pages are prime targets.
- Understand what SQL injection is and why it happens.
- Bypass a login form using a classic SQLi payload.
- Understand how parameterised queries eliminate the vulnerability.

---

## 🧰 Setup

| Component | Purpose |
| :--- | :--- |
| **Target Site (View Site)** | Bank of Wareville Admin Portal (browser-based, split-screen) |
| **Query Preview Panel** | Exposed debug view rendering the live SQL query as you type |

> ⚠️ **Only test systems you own or are explicitly authorised to test, such as this lab.**

---

## 🚪 Task: Picking the Lock

### The Concept

An **authentication bypass** gets an attacker through a login gate without valid credentials.

When an application builds a database query by concatenating raw user input directly into SQL, it cannot tell the difference between **data** and **code**.

A normal login query looks like this:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

If the database returns a matching row, access is granted.

---

### Step 1: Observe the Live Query

The portal ships with a Query Preview panel—effectively an unlocked window for an attacker.

Testing ordinary input (`admin` / `admin`) shows exactly where our input lands inside single quotes:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = 'admin';
```

### Step 2: Inject the Payload

Entering the following payload into the Username field rewrites the query's logic:

**Payload (Plaintext):**

```text
' OR 1=1 --
```

**Resulting query interpreted by the database:**

```sql
SELECT * FROM users
WHERE username = '' OR 1=1 -- '
AND password = '';
```

### Step 3: Why It Works

| Fragment | Effect |
| :--- | :--- |
| `'` | Closes the username string literal early, leaving it empty. |
| `OR 1=1` | Adds a tautology (always true), making the WHERE clause match every row. |
| `--` | Starts a SQL comment, instructing the database to ignore the password check entirely. |

Because `1=1` always evaluates to true, the query returns rows from the users table regardless of the password.

The application checks if rows exist, assumes authentication succeeded, and opens the Admin Dashboard.

### Step 4: Intel Recovered

Inside the dashboard, the GET Bandits: Operation Files reveal their recent activity across Wareville:

| Date | Target | Method | Status |
| :--- | :--- | :--- | :--- |
| 2026-12-03 | Town Hall Records | SQLi (login) | ✅ Success |
| 2026-12-05 | TBFC HR Portal | SQLi (search) | ✅ Success |
| 2026-12-08 | Bank of Wareville | SQLi (login) | ⏳ Attempted |

> "No stolen password, no leaked key—just a quote dropped in the right place."

---

## 🛡️ Remediation: Parameterised Queries

Input sanitisation alone is easy to miss or bypass.

The real fix is **parameterised queries (prepared statements)**, which force the database engine to treat user input strictly as literal data—never executable SQL.

### ❌ Vulnerable (String Concatenation)

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

### ✅ Secure (Parameterised Query)

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

With prepared statements, entering `' OR 1=1 --` simply searches for a user whose literal username is `' OR 1=1 --`.

---

## ✅ Answers

⚠️ **Spoilers**

| Question | Answer |
| :--- | :--- |
| What type of vulnerability allows an attacker to manipulate SQL queries through user input? | SQL Injection |
| What is the flag displayed on the admin dashboard after successfully bypassing the login? | `THM{REDACTED}` |
| What type of SQL query defence treats user input as data rather than executable code? | Parameterised Queries |
| In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line? | Comment |

---

## 🧠 Key Takeaways

### Attacker View

**1. Look for reflection and syntax**

Any error message or query preview exposing how input is embedded tells you immediately how to break out.

**2. Tautologies + comments bypass checks**

Quotes break context; `OR 1=1` forces true; `--` drops trailing conditions like password verification.

**3. Real-world impact**

SQLi isn't limited to labs—it remains a staple of real breaches alongside logic and authentication bypass vulnerabilities (e.g., CVE-2022-1388).

### Defender View

**1. Use parameterised queries everywhere**

Never concatenate untrusted input into SQL strings.

**2. Remove debug views in production**

Shipping a live Query Preview hands attackers free reconnaissance.

**3. Enforce least privilege**

The database account used by a login form should not have broad read/write permissions across the entire server.

**4. Monitor for anomalies**

Alert on SQL syntax characters (`'`, `--`, `OR 1=1`) in authentication endpoints and repeated failed or unusual login patterns.

---

## 🎯 Final Takeaway

A single quote can change the meaning of an SQL query when user input is improperly concatenated into database commands.

**The fundamental lesson: Never trust user input. Use parameterised queries to separate SQL code from user-provided data.**
