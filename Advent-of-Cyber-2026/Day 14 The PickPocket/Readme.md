
# 🎄 Advent of Cyber 2026 — Day 14: The Pickpocket

| **Category** | Malware Awareness / Info Stealer |
|:---|:---|
| **Difficulty** | Beginner |
| **Time** | 30 Minutes |
| **Points** | ~60 |

---

## 📖 Overview

It's **Blackout Week** in Wareville.

McSkidy discovers a tiny, unremarkable program running quietly in the background on a recovered machine. It wasn't doing nothing — it was stealing saved passwords from people's web browsers, one machine at a time, across the entire town.

This program is an **Info Stealer**, also known as spyware.

Today's challenge introduces how information-stealing malware works, demonstrates how it extracts saved browser passwords, and explains the simple security habits that can prevent it.

The room is beginner-friendly and focuses on security awareness with a safe, hands-on demonstration rather than complex reverse engineering.

### 🎯 Learning Objectives

By completing this challenge, we learn how to:

1. Understand what malware is and recognise common malware myths.
2. Identify the main types of malware and understand how they differ.
3. Understand how an info stealer extracts saved browser passwords.
4. Learn how password managers protect credentials.
5. Understand the importance of Multi-Factor Authentication (MFA).
6. Recognise the risks of downloading cracked or untrusted software.
7. Observe a safe demonstration of an info stealer and see how a password manager prevents credential theft.

---

# 🔍 Task 1 — Introduction & Setup

Start the lab machine and wait a couple of minutes for it to boot.

The machine will be used later for the hands-on demonstration.

### Question

I'm ready to help McSkidy understand this malware!

**Answer:** Check the box and continue.

---

# 🦠 Task 2 — What Is Malware?

## 2.1 Understanding Malware

**Malware = Malicious Software**

Malware is software designed to perform harmful activities against a user, computer, or information, usually without the user's knowledge or permission.

It can steal information, damage files, monitor activity, or compromise an entire system.

## 2.2 Common Malware Myths

Many people believe malware only affects careless users or that antivirus software provides complete protection.

These assumptions are incorrect.

| Myth | Reality |
|:---|:---|
| "I'd know if my computer was infected." | The best malware is designed to remain hidden while keeping the computer working normally. |
| "It only happens if you visit dodgy websites." | Ordinary downloads, email attachments, and even advertisements on legitimate websites can carry malware. |
| "Antivirus means I'm completely safe." | Antivirus is a safety net, not a force field. Safe browsing and downloading habits matter just as much. |
| "It's only a problem for big companies." | Everyday people are targeted constantly because their accounts are valuable and often less protected. |

## 2.3 Main Types of Malware

Different types of malware have different purposes and methods of operation.

| Malware Type | Description | Analogy |
|:---|:---|:---|
| **Virus** | Hides inside a file or program and spreads when the infected file or program is executed. | A cold that spreads when people share things. |
| **Worm** | Spreads automatically across networks without requiring someone to click or execute an infected file. | A weed that spreads on its own. |
| **Trojan** | Pretends to be legitimate or harmless software to trick users into opening it. | A gift box containing something nasty. |
| **Ransomware** | Locks or encrypts files and demands payment to restore access. | A burglar who changes your locks and charges you for the key. |
| **Spyware / Info Stealer** | Secretly monitors activity and steals sensitive information. | A pickpocket going through your pockets unnoticed. |
| **Adware** | Displays unwanted advertisements and may track user activity. | Junk mail that never stops. |

The program McSkidy discovered is an **Info Stealer** — the digital pickpocket.

## 2.4 Task 2 — Answers

| Question | Answer |
|:---|:---|
| What two words is "malware" short for? | `malicious software` |
| Which type of malware pretends to be something safe so that you'll open it? | `Trojan` |
| Which type of malware quietly watches and steals your data? (One word) | `Spyware` |

---

# 🔐 Task 3 — Why Browser Passwords Are a Jackpot

## 3.1 How Browsers Store Passwords

When you tell your browser to remember a password, it stores the credentials on your computer in an encrypted or scrambled form.

However, there is a security problem:

**The key required to decrypt those passwords is also available on the same machine.**

The browser needs access to that key so it can automatically fill in saved passwords.

Consequently, when malware runs under your user account, it may be able to access the browser's password database and the associated decryption key.

It can then decrypt saved credentials into readable plaintext without needing to crack or guess the passwords.

## 3.2 Browser Passwords vs. Password Manager Vaults

There is an important difference between browser password storage and a properly protected password manager vault.

| Storage Method | What Happens When Malware Attempts to Access It? |
|:---|:---|
| **Browser Saved Passwords** | The encrypted `Login Data` database and the associated unlock key are both available on the machine. An info stealer may read both and decrypt the saved credentials. |
| **Password Manager Vault** | The vault file may be present on the machine, but the master password is not stored there. Without the master password, copying the vault file does not automatically reveal its contents. |

> **Key Lesson:** Encryption alone does not guarantee protection if the decryption key is accessible to the malware.

## 3.3 Three Habits That Shut Down Info Stealers

### 1. Use a Password Manager

Use a dedicated password manager instead of saving passwords directly in your browser.

Benefits:

- The vault is protected by a strong master password.
- The master password should not be stored on the machine.
- It can generate long, unique passwords for every website.
- A copied vault file cannot simply be opened without the required credentials.

After migrating your credentials, clear the passwords saved in your browser.

### 2. Enable Multi-Factor Authentication (MFA)

Even if an attacker obtains your password, they still need a second authentication factor.

Examples include:

- A code generated by an authentication application.
- A confirmation on your phone.
- A physical security key.

MFA adds another layer of protection to your accounts.

### 3. Be Careful What You Download

Download software only from trusted sources, such as:

- The software developer's official website.
- Official application stores.

Avoid cracked or pirated software.

If a download comes from an advertisement, an unknown link, or an unexpected email, treat it as suspicious until verified.

> **Remember:** Cracked software is a common way for malware to reach unsuspecting users.

## 3.4 Task 3 — Answers

| Question | Answer |
|:---|:---|
| According to this task, what should you use instead of your browser to store your passwords? (Two words) | `password manager` |
| What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in? | `Multi-factor authentication` or `MFA` |
| The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word) | `machine` or `computer` |
| Is a cracked copy of expensive software a safe way to save money? (Yea/Nay) | `Nay` |

---

# 🧪 Task 4 — Catch It in the Act (Hands-On)

The practice machine comes pre-loaded with fictional login credentials belonging to Wareville residents.

The demonstration tool only reads this practice data.

## 4.1 Step 1 — Navigate to the Tool Directory

Open the terminal and move into the quarantined tool directory.

```bash
cd ~/recovered-tool
ls
```

The directory contains two files:

```text
peek-passwords.sh
peek-passwords.py
```

| File | Purpose |
|:---|:---|
| `peek-passwords.sh` | Shell script used to execute the demonstration tool. |
| `peek-passwords.py` | Python script that reads and decrypts the practice browser credentials. |

## 4.2 Step 2 — Run the Safe Stand-In Info Stealer

Execute the shell script:

```bash
./peek-passwords.sh
```

### Output

The tool discovers four saved logins in the practice browser database.

```text
[*] Found 4 saved login(s) in this browser:

  [+] https://mail.wareville.thm/
      username: holly.evergreen
      password: Winter2024!

  [+] https://bank.wareville.thm/
      username: e.scrooge
      password: M0neyB4gs$

  [+] https://shop.wareville.thm/
      username: b.baubles
      password: THM{y0ur_br0ws3r_sp1lls_secr3ts}

  [+] https://forum.wareville.thm/
      username: echo
      password: h0hoho2024
```

### 4.3 Analysing the Results

Within a couple of seconds, the tool extracts all four saved logins and displays their usernames and passwords in plaintext.

One of the entries contains the challenge flag instead of a normal password.

<badge color="success">Flag Found</badge>

```text
THM{y0ur_br0ws3r_sp1lls_secr3ts}
```

**Important Observation:**

The tool did not need to crack or guess the passwords. It accessed the saved credentials and decrypted them using information available on the same machine.

## 4.4 Step 3 — See the Defence in Action

One Wareville resident, **Van Freezy**, stores her bank credentials in a password manager instead of the browser.

Now we test whether the info stealer can access her password manager vault.

Execute:

```bash
./peek-passwords.sh --target vault
```

### Output

```text
[*] Trying to steal from the password-manager vault:
    /home/ubuntu/vault/vanfreezy.kdbx

[!] The vault is LOCKED.
[!] It needs a master password that is NOT stored on this machine.
[!] Nothing was stolen.
```

### 4.5 Understanding the Result

The tool cannot access the contents of Van Freezy's password manager vault.

Why?

- The vault file exists on the machine.
- The vault is protected by a master password.
- The master password is not stored on the machine.
- The tool cannot unlock the vault without that password.

<badge color="success">Defence Successful</badge>

**Result:** Nothing was stolen.

This demonstrates how using a properly protected password manager can reduce the risk of credential theft through browser password extraction.

## 4.6 Task 4 — Answers

| Question | Answer |
|:---|:---|
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| When you pointed the tool at the password manager vault, what did it manage to steal? (One word) | `Nothing` |
| I understand what an info stealer is, and I know the habits that stop it! | Check the box and continue. |

---

# 🔬 How the Script Works — Technical Breakdown

This section explains the implementation behind the safe demonstration tool.

## 5.1 Understanding `peek-passwords.py`

The Python script accesses Chrome's saved password database.

### Database Location

```python
DB = os.path.expanduser(
    "~/.config/google-chrome/Default/Login Data"
)
```

The `Login Data` file is a SQLite database containing saved browser login information.

### Key Derivation

The script derives the encryption key using PBKDF2:

```python
KEY = PBKDF2(
    b"peanuts",
    b"saltysalt",
    dkLen=16,
    count=1,
    hmac_hash_module=SHA1
)
```

The values used are:

| Parameter | Value |
|:---|:---|
| Password | `peanuts` |
| Salt | `saltysalt` |
| Key Length | 16 bytes |
| Iterations | 1 |
| Hash Function | SHA-1 |

### How the Python Script Works

The script follows these steps:

1. **Locate the database:** Finds Chrome's `Login Data` SQLite database.
2. **Derive the encryption key:** Uses PBKDF2 with the configured password and salt.
3. **Copy the database:** Copies the database into a temporary directory so a running Chrome process cannot lock the original file.
4. **Query saved credentials:** Retrieves the website URL, username, and encrypted password.

The SQL query is:

```sql
SELECT
    origin_url,
    username_value,
    password_value
FROM logins;
```

5. **Decrypt the passwords:**
   - Strips the `v10` or `v11` prefix.
   - Uses AES-128-CBC with the derived key.
   - Uses an initialization vector (IV) consisting of 16 spaces.
   - Removes PKCS#7 padding.
   - Decodes the result into UTF-8 plaintext.

### Why Does It Work?

According to the challenge's demonstration, the key is derived from a hardcoded string and does not require a separate user-provided secret.

This allows the demonstration script to decrypt the practice browser credentials.

## 5.2 Understanding `peek-passwords.sh`

The shell script supports two execution modes.

**Normal mode:**

```bash
./peek-passwords.sh
```

Runs the Python script to extract the saved browser credentials.

**Vault mode:**

```bash
./peek-passwords.sh --target vault
```

Attempts to inspect the KeePassXC vault:

```text
/home/ubuntu/vault/vanfreezy.kdbx
```

It uses:

```bash
keepassxc-cli ls
```

with an empty password.

Since the actual master password is not stored on the machine, the vault remains locked.

**Result:**

```text
[!] The vault is LOCKED.
[!] Nothing was stolen.
```

---

# 🧠 Key Takeaways

## 🔴 Attacker Perspective

### 1. Browser Passwords Are a Jackpot

Saved browser passwords can be valuable targets because the browser and the information required to decrypt its saved credentials are available on the same machine.

### 2. Info Stealers Work Quickly and Quietly

Info stealers can extract credentials within seconds.

They do not necessarily need to crack passwords or perform complicated attacks.

### 3. Disguised Software Is a Common Threat

Malware can arrive disguised as legitimate or useful software, especially through cracked applications and untrusted downloads.

---

## 🟢 Defender Perspective

### 1. Use a Dedicated Password Manager

Store credentials in a password manager protected by a strong master password that is not stored on the machine.

### 2. Enable MFA Everywhere

Use Multi-Factor Authentication to add another layer of protection even if your password is compromised.

### 3. Download Software Carefully

Use official websites and trusted application stores. Avoid cracked or pirated software.

### 4. Remove Browser-Saved Passwords

After migrating your credentials to a password manager, clear the passwords already saved in your browser.

---

# ✅ Final Answers Summary

| # | Question | Answer |
|:---:|:---|:---|
| 1 | What two words is "malware" short for? | `malicious software` |
| 2 | Which type of malware pretends to be something safe so that you'll open it? | `Trojan` |
| 3 | Which type of malware quietly watches and steals your data? | `Spyware` |
| 4 | What should you use instead of your browser to store your passwords? | `password manager` |
| 5 | What is the security habit often called "two-step verification"? | `Multi-factor authentication` or `MFA` |
| 6 | The key that unlocks browser passwords is kept on the same [ ? ] as the passwords. | `machine` |
| 7 | Is a cracked copy of expensive software a safe way to save money? | `Nay` |
| 8 | What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| 9 | When you pointed the tool at the password manager vault, what did it manage to steal? | `Nothing` |

---

# 🏁 Final Takeaway

An info stealer does not need sophisticated techniques to compromise your accounts. Sometimes, simply accessing the browser's saved credentials is enough.

The biggest lesson from this challenge is that **where and how you store your passwords matters**.

Remember these three habits:

- 🔐 Use a dedicated password manager.
- 🛡️ Enable Multi-Factor Authentication.
- ⚠️ Download software only from trusted sources.

> **Your passwords are only as safe as the way you store and protect them.**
