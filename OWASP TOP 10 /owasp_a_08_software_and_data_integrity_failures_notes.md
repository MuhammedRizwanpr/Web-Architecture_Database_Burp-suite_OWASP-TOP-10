# A08: Software and Data Integrity Failures (OWASP Top 10)

---

# 📊 Background

- This category focuses on **trust in software updates, code, and data**.
- Applications often rely on **external sources, updates, and automation (CI/CD)**.
- If integrity is not verified → attackers can inject malicious code or data.

## 🧠 What this means
- System blindly trusts code/data
- No verification → high risk of compromise

---

# 📚 Related CWEs (Important)

- **CWE-829** → Inclusion of Functionality from Untrusted Source
- **CWE-494** → Download of Code Without Integrity Check
- **CWE-353** → Missing Integrity Check
- **CWE-345** → Insufficient Verification of Data Authenticity
- **CWE-502** → Deserialization of Untrusted Data

---

# 🔍 What is Software and Data Integrity Failure?

👉 Happens when:
- Software or data is used without verifying integrity or authenticity

👉 Result:
- Attackers inject malicious code or manipulate data

---

# 🚨 Common Vulnerabilities

## 1. Untrusted Software Updates

👉 Application auto-updates without verification

👉 Problem:
- Attacker injects malicious update

---

## 2. Insecure CI/CD Pipeline

👉 Build/deployment process is not secured

👉 Problem:
- Attacker modifies code before deployment

---

## 3. Missing Integrity Checks

👉 No hash/signature verification

👉 Problem:
- Modified code executed

---

## 4. Insecure Deserialization

👉 Application accepts serialized data from user

👉 Problem:
- Attacker sends malicious object

---

## 5. Trusting External Data Sources

👉 Data from APIs/files not validated

👉 Problem:
- Data manipulation attack

---

# 🛡️ Mitigation (How to Prevent)

## 1. Verify Software Integrity
- Use digital signatures
- Validate hashes

---

## 2. Secure CI/CD Pipeline
- Restrict access
- Monitor changes

---

## 3. Use Trusted Sources Only
- Download from official repositories

---

## 4. Validate All Data
- Check authenticity and integrity

---

## 5. Secure Deserialization
- Avoid unsafe deserialization
- Use safe formats (JSON)

---

## 6. Implement Code Signing
- Ensure code is not tampered

---

## 🧠 Simple Rule
👉 "Always verify code and data before using it"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Malicious Update

### Problem:
- No signature verification

### Result:
👉 Malicious code installed

---

## Scenario 2: CI/CD Compromise

### Problem:
- Pipeline not secured

### Result:
👉 Attacker injects code

---

## Scenario 3: Insecure Deserialization

### Input:
```
malicious object
```

### Result:
👉 Remote code execution

---

## Scenario 4: Tampered Data

### Problem:
- No validation

### Result:
👉 Data manipulation attack

---

# ✅ Final Summary

- Integrity Failure = No verification of code/data
- Leads to code injection and system compromise

👉 Fix by:
- Verifying integrity
- Securing pipelines
- Validating data

👉 Most important rule:
**Never trust external code or data without verification**

