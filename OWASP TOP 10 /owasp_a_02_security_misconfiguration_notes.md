# A05: Security Misconfiguration (OWASP Top 10)

---

# 📊 Background

- Security Misconfiguration is a **very common vulnerability**.
- Happens when systems are **not securely configured**.
- Found in servers, applications, databases, APIs, and cloud services.
- Often caused by **default settings, incomplete setup, or human error**.

## 🧠 What this means
- Security is not broken by code, but by **wrong setup**.
- Attackers look for easy mistakes instead of complex attacks.

---

# 📚 Related CWEs (Important)

- **CWE-16** → Configuration
- **CWE-611** → XML External Entity (XXE)
- **CWE-209** → Information Exposure Through Error Messages
- **CWE-522** → Insufficiently Protected Credentials
- **CWE-276** → Incorrect Default Permissions

---

# 📈 Key Idea

👉 **Misconfiguration = System is not hardened properly**

- Easy to find
- Easy to exploit
- Can lead to full system compromise

---

# 🔍 What is Security Misconfiguration?

👉 Happens when:
- Default or unsafe settings are used
- Unnecessary features are enabled
- Sensitive data is exposed

👉 Result:
- Attackers gain access without complex hacking

---

# 🚨 Common Types of Misconfiguration

## 1. Default Credentials

### Example:
```
username: admin
password: admin
```

👉 Problem:
- Easy login for attacker

---

## 2. Directory Listing Enabled

### Example:
```
https://example.com/uploads/
```

👉 Shows all files

👉 Problem:
- Attacker downloads sensitive files

---

## 3. Debug Mode / Error Messages

### Example:
```
SQL Error: password=root123
```

👉 Problem:
- Reveals internal details

---

## 4. Unused Features Enabled

### Example:
- Sample apps
- Test APIs

👉 Problem:
- Contains vulnerabilities

---

## 5. Exposed Configuration Files

### Example:
```
/config
/.env
```

👉 Problem:
- Contains secrets

---

## 6. Missing Security Headers

👉 Problem:
- Browser protection disabled

---

## 7. Open Cloud Storage / Permissions

👉 Problem:
- Public access to private data

---

## 8. XML External Entity (XXE)

### Example XML:
```xml
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<data>&xxe;</data>
```

👉 Problem:
- Reads server files

---

# 🛡️ Mitigation (How to Prevent)

## 1. Remove Unnecessary Components
- Delete sample apps
- Disable unused APIs

---

## 2. Change Default Credentials
- Use strong passwords

---

## 3. Disable Directory Listing
- Prevent file exposure

---

## 4. Turn Off Debug Mode
- Show generic errors only

---

## 5. Secure Configuration Files
- Restrict access
- Do not expose secrets

---

## 6. Use Security Headers
- Protect browser interactions

---

## 7. Restrict Permissions
- Follow least privilege

---

## 8. Secure XML Processing (Prevent XXE)
- Disable external entities
- Use secure parsers

---

## 🧠 Simple Rule
👉 "Remove what you don’t need and secure what you keep"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Default Credentials

### Attacker tries:
```
/admin
```

### Login:
```
admin / admin
```

👉 Gains admin access

---

## Scenario 2: Directory Listing

### Access:
```
/uploads/
```

👉 Downloads files → reverse engineer → finds bugs

---

## Scenario 3: Debug Information Leak

### Error:
```
SQL Error: password=root123
```

👉 Attacker gets sensitive info

---

## Scenario 4: XXE Attack

### Input:
```xml
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<data>&xxe;</data>
```

👉 Server returns system file

---

# ✅ Final Summary

- Security Misconfiguration = Wrong setup
- Very common and easy to exploit
- Includes many simple mistakes

👉 Fix by:
- Proper configuration
- Removing unnecessary components
- Securing all settings

👉 Most important rule:
**Secure everything before going live**

