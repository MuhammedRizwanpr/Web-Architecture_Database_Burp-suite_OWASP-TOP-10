# A07: Identification and Authentication Failures (OWASP Top 10)

---

# 📊 Background

- Authentication Failures occur when **login and identity mechanisms are weak or broken**.
- Attackers can **take over accounts** or impersonate users.
- Common in login systems, password reset flows, and session management.

## 🧠 What this means
- System fails to properly verify who the user is
- Attackers can guess, bypass, or steal credentials

---

# 📚 Related CWEs (Important)

- **CWE-287** → Improper Authentication
- **CWE-307** → Improper Restriction of Excessive Authentication Attempts (No rate limiting)
- **CWE-384** → Session Fixation
- **CWE-522** → Insufficiently Protected Credentials
- **CWE-613** → Insufficient Session Expiration

---

# 🔍 What is Authentication Failure?

👉 Happens when:
- Login, password, or session handling is weak or incorrect

👉 Result:
- Unauthorized users gain access to accounts

---

# 🚨 Common Vulnerabilities

## 1. Weak Password Policy

### Example:
- password = 123456

👉 Problem:
- Easy to guess

---

## 2. No Rate Limiting (Brute Force)

### Example:
- Unlimited login attempts

👉 Problem:
- Attacker tries many passwords

---

## 3. Credential Stuffing

👉 Using leaked username/passwords from other sites

👉 Problem:
- Users reuse passwords

---

## 4. Session Fixation

👉 Attacker sets session ID before login

👉 Problem:
- Same session used after login

---

## 5. Poor Session Management

### Example:
- Session never expires

👉 Problem:
- Attacker can reuse session

---

## 6. Insecure Password Reset

### Example:
- Reset token never expires

👉 Problem:
- Token reuse

---

## 7. Credentials in URL / Logs

### Example:
- /login?user=admin&pass=123

👉 Problem:
- Exposed in history and logs

---

# 🛡️ Mitigation (How to Prevent)

## 1. Strong Password Policy
- Enforce complexity and length

---

## 2. Implement Rate Limiting
- Limit login attempts
- Use account lockout or CAPTCHA

---

## 3. Multi-Factor Authentication (MFA)
- Add second verification step

---

## 4. Secure Session Management
- Use secure cookies (HttpOnly, Secure)
- Rotate session IDs after login
- Set proper expiration

---

## 5. Secure Password Storage
- Use bcrypt / Argon2 with salt

---

## 6. Secure Password Reset Flow
- Short-lived tokens
- One-time use

---

## 7. Avoid Sensitive Data Exposure
- Do not send credentials in URLs

---

## 🧠 Simple Rule
👉 "Verify identity strongly and manage sessions securely"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Brute Force Login

### Problem:
- No rate limiting

### Result:
👉 Attacker guesses password

---

## Scenario 2: Credential Stuffing

### Problem:
- Users reuse passwords

### Result:
👉 Attacker logs in using leaked credentials

---

## Scenario 3: Session Fixation

### Flow:
- Attacker sets session ID
- Victim logs in

### Result:
👉 Attacker uses same session

---

## Scenario 4: Insecure Reset Token

### Problem:
- Token does not expire

### Result:
👉 Account takeover

---

# ✅ Final Summary

- Authentication Failure = Weak login and session handling
- Leads to account takeover

👉 Fix by:
- Strong authentication
- Secure session handling
- Proper controls

👉 Most important rule:
**Ensure only the right user can log in and stay authenticated securely**

