```markdown
# 🔐 Password Security Audit & Authentication Analysis

**Intern Name:** Yuvaraj
**Date:** January 20, 2026
**Task ID:** Task 4 - Password Cracking & Defense Strategies
**Tools Used:** John the Ripper (Jumbo), MD5 Hashing Algorithms, Wordlists

---

## 1. Executive Summary
This report documents a security assessment of password storage mechanisms. The objective was to understand the vulnerabilities of weak hashing algorithms (like MD5) and simple passwords. By performing a controlled **Dictionary Attack**, I demonstrated that weak passwords hashed with obsolete algorithms can be compromised in milliseconds. The report concludes with recommendations for **Bcrypt/Argon2** hashing and **Multi-Factor Authentication (MFA)**.

---

## 2. Technical Concepts: Hashing vs. Encryption
A fundamental misunderstanding in security is the difference between these two concepts.

| Feature | Hashing | Encryption |
| :--- | :--- | :--- |
| **Direction** | **One-way (Irreversible).** You cannot "un-hash" data to get the original text. | **Two-way (Reversible).** You can decrypt data if you have the key. |
| **Purpose** | Verifying data integrity (e.g., Passwords, File Checksums). | Protecting data confidentiality (e.g., Email contents, Chat logs). |
| **Length** | Fixed length (e.g., MD5 is always 32 chars). | Variable length (depends on input size). |
| **Examples** | MD5, SHA-256, bcrypt. | AES, RSA, PGP. |

**Key Takeaway:** Passwords are stored as hashes. When a user logs in, the system hashes their input and compares it to the stored hash. If they match, access is granted.

---

## 3. Vulnerability Assessment: The "Dictionary Attack"


**Objective:** To demonstrate the speed at which weak hashes can be cracked.

### **Methodology**
* **Target:** Two MD5 hashes representing "stolen" user credentials.
* **Hashes:**
    1.  `da443a0ad979d5530df38ca1a74e4f80`
    2.  `0192023a7bbd73250516f069df18b500`
* **Tool:** John the Ripper (v1.9.0-jumbo-1).
* **Attack Type:** Dictionary Attack (Comparing hashes against a pre-defined list of common words).

### **Execution Log**
```cmd
C:\John\run> john --format=Raw-MD5 hashes.txt
Using default input encoding: UTF-8
Loaded 2 password hashes with no different salts (Raw-MD5 [MD5 128/128 AVX 512BW])
soccer           (?)
admin123         (?)
2g 0:00:00:00 DONE (2026-01-20 11:05) 50.00g/s 19200p/s 19200c/s 19200C/s 123456..google

```

### **Results Analysis**

* **Time to Crack:** < 1 Second.
* **Recovered Credentials:** `soccer`, `admin123`.
* **Conclusion:** The speed of the crack is due to two factors:
1. **Algorithm Weakness:** MD5 is mathematically fast, allowing an attacker to guess millions of times per second.
2. **Password Weakness:** Both passwords were in the standard wordlist.



---

## 4. Remediation & Defense Recommendations

### **A. Implement Strong Hashing (Slow Hashes)**

Do not use MD5 or SHA-1. Use algorithms designed to be computationally expensive (slow).

* **Recommended:** `bcrypt`, `Argon2id`, or `PBKDF2`.
* **Why?** These algorithms can be tuned to take 0.5 seconds to verify one password. This slows down an attacker from testing 100,000,000 passwords/second to just 2 passwords/second.

### **B. Salting**

* **Vulnerability:** Without salt, the password `password123` always results in the same hash. Attackers use "Rainbow Tables" (pre-computed hash lists) to find these instantly.
* **Solution:** A **Salt** is a random string added to the password *before* hashing.
* `Hash("password123" + "RandomSaltX")`
* Result: Unique hashes for identical passwords.



### **C. Multi-Factor Authentication (MFA)**

MFA is the single most effective defense against password theft.

* **Mechanism:** Requires "Something you know" (Password) + "Something you have" (TOTP Code/YubiKey).
* **Impact:** Even if the password hash is cracked, the attacker cannot login without the second factor.

---
