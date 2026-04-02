# A02: Cryptographic Failures (OWASP Top 10)

---

# 📊 Background

- Cryptographic Failures occur when **sensitive data is not properly protected**.
- It replaced “Sensitive Data Exposure” in OWASP Top 10.
- Focuses on failures in **encryption, hashing, and data protection**.
- Affects data in:
  - Transit (network)
  - Storage (database, files)

## 🧠 What this means
- Data protection is weak or missing
- Attackers can read or steal sensitive information

---

# 📚 Related CWEs (Important)

- **CWE-310** → Cryptographic Issues
- **CWE-326** → Weak Encryption
- **CWE-327** → Broken or Risky Algorithm
- **CWE-522** → Insufficiently Protected Credentials
- **CWE-759** → Weak Hashing

---

# 🔍 What is Cryptographic Failure?

👉 Happens when:
- Data is not encrypted properly
- Weak algorithms are used
- Keys are poorly managed

👉 Result:
- Sensitive data becomes exposed

---

# 🚨 Common Vulnerabilities

## 1. Sensitive Data Not Encrypted

### Example:
```
password = 123456
```

👉 Problem:
- Anyone can read data directly

---

## 2. Weak Encryption Algorithms

### Example:
- MD5
- SHA1

👉 Problem:
- Easy to crack

---

## 3. Hardcoded Keys

### Example:
```java
String key = "secret123";
```

👉 Problem:
- Attacker can find key in code

---

## 4. Poor Key Management

👉 Problem:
- Keys not rotated
- Stored insecurely

---

## 5. No HTTPS (Data in Transit Not Protected)

### Example:
```
http://example.com/login
```

👉 Problem:
- Data can be intercepted

---

## 6. Weak Password Storage

### Example:
```
MD5(password)
```

👉 Problem:
- Easy to crack

---

## 7. Sensitive Data in URLs

### Example:
```
https://example.com/reset?token=abc123
```

👉 Problem:
- Stored in logs, history

---

# 🛡️ Mitigation (How to Prevent)

## 1. Use Strong Encryption
- Use modern algorithms:
  - AES
  - SHA-256

---

## 2. Always Use HTTPS
- Protect data during transmission

---

## 3. Secure Key Management
- Do not hardcode keys
- Store in secure vaults
- Rotate keys regularly

---

## 4. Use Strong Password Hashing
- Use:
  - bcrypt
  - Argon2
- Add salt

---

## 5. Encrypt Data at Rest
- Protect database and files

---

## 6. Avoid Exposing Sensitive Data
- Do not send sensitive data in URLs
- Limit data exposure

---

## 7. Regular Security Review
- Check algorithms and configurations

---

## 🧠 Simple Rule
👉 "Encrypt sensitive data and manage keys securely"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: No HTTPS

### User sends:
```
username=admin&password=1234
```

### Problem:
- Data sent over HTTP

### Result:
👉 Attacker intercepts credentials

---

## Scenario 2: Weak Hashing

### Stored:
```
MD5(password)
```

### Problem:
- Easily cracked

### Result:
👉 Password recovered

---

## Scenario 3: Hardcoded Key

### Code:
```java
String key = "secret123";
```

### Problem:
- Key exposed in code

### Result:
👉 Attacker decrypts data

---

## Scenario 4: Sensitive Data Exposure

### API Response:
```json
{
  "name": "Bilu",
  "password": "123456"
}
```

### Problem:
- Sensitive data exposed

### Result:
👉 Data leakage

---

# ✅ Final Summary

- Cryptographic Failure = Weak data protection
- Leads to data theft and exposure

👉 Fix by:
- Strong encryption
- Secure key management
- Proper hashing

👉 Most important rule:
**Protect all sensitive data using strong cryptography**

