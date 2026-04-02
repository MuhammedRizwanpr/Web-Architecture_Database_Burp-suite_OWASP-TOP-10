# A08: Software and Data Integrity Failures (Supply Chain)

---

# 📊 Background

- This category focuses on **trusting external code and updates**.
- Modern applications depend heavily on **third-party libraries and services**.
- If any component in the supply chain is compromised → entire application becomes vulnerable.

## 🧠 What this means
- Developers rely on external code
- If that code is insecure → your app is insecure

---

# 📦 What is Supply Chain?

👉 Supply chain = all components used to build software

## Includes:
- Libraries (npm, pip, etc.)
- Frameworks
- Third-party APIs
- Plugins
- Open-source code

👉 Your app = combination of your code + external code

---

# ⚠️ What is Software Supply Chain Failure?

👉 Happens when:
- External components are vulnerable or malicious

👉 Result:
- Attackers can compromise your application indirectly

---

# 📚 Related CWEs (Important)

- **CWE-829** → Inclusion of Functionality from Untrusted Source
- **CWE-494** → Download of Code Without Integrity Check
- **CWE-353** → Missing Integrity Check
- **CWE-502** → Deserialization of Untrusted Data

---

# 🚨 Common Types of Supply Chain Issues

## 1. Vulnerable Dependencies

👉 Using outdated libraries with known bugs

Example:
- Old version of package with known CVE

---

## 2. Malicious Packages

👉 Fake or modified package contains harmful code

Example:
```bash
npm install fake-login-lib
```

👉 Sends user data to attacker

---

## 3. Compromised Updates

👉 Trusted library gets hacked
👉 Update includes malicious code

---

## 4. Dependency Confusion

👉 Application installs wrong package from public repo

Example:
- Private package name exists publicly

---

## 5. No Integrity Verification

👉 Code downloaded without verification

👉 Attacker can modify it

---

# 🛡️ Mitigation (How to Prevent)

## 1. Use Trusted Sources
- Download libraries from official repositories

---

## 2. Keep Dependencies Updated
- Regularly update packages
- Fix known vulnerabilities

---

## 3. Dependency Scanning
- Use tools like:
  - npm audit
  - Snyk

---

## 4. Verify Integrity
- Use hashes or signatures
- Ensure code is not tampered

---

## 5. Limit Dependencies
- Only use necessary libraries

---

## 6. Secure CI/CD Pipeline
- Protect build and deployment process

---

## 🧠 Simple Rule
👉 "Trust but verify external code"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Malicious Package

### Developer installs:
```bash
npm install login-helper
```

### Problem:
- Package contains hidden malware

### Result:
👉 User data is stolen

---

## Scenario 2: Vulnerable Library

### Application uses:
- Old library version

### Problem:
- Known vulnerability exists

### Result:
👉 Attacker exploits it

---

## Scenario 3: Dependency Confusion

### App requests:
```
internal-lib
```

### Attacker uploads same name publicly

### Result:
👉 Malicious package installed

---

## Scenario 4: No Integrity Check

### Code downloaded from:
- External source

### Problem:
- Not verified

### Result:
👉 Modified code executed

---

# ✅ Final Summary

- Supply chain = external components
- Failure = insecure or compromised dependency
- Very dangerous because it affects entire system

👉 Fix by:
- Verifying sources
- Updating dependencies
- Scanning regularly

👉 Most important rule:
**Do not blindly trust third-party code**

