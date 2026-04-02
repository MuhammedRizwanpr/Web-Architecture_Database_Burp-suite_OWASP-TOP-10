# A09: Security Logging & Monitoring Failures (OWASP Top 10)

---

# 📊 Background

- This category focuses on **lack of proper logging, monitoring, and alerting**.
- Even if attacks happen, systems may **not detect or respond**.
- Very important for **incident detection and response**.

## 🧠 What this means
- Attacks happen silently
- No logs or alerts → no visibility

---

# 📚 Related CWEs (Important)

- **CWE-778** → Insufficient Logging
- **CWE-223** → Omission of Security-relevant Information
- **CWE-532** → Insertion of Sensitive Info into Log Files
- **CWE-117** → Improper Output Neutralization for Logs

---

# 🔍 What is Security Logging & Monitoring Failure?

👉 Happens when:
- Important events are not logged
- Logs are not monitored
- No alerts for suspicious activity

👉 Result:
- Attacks go unnoticed
- Delayed response to incidents

---

# 🚨 Common Vulnerabilities

## 1. No Logging of Critical Events

### Example:
- Login attempts not recorded

👉 Problem:
- Cannot detect brute force

---

## 2. No Monitoring or Alerts

### Example:
- Many failed logins but no alert

👉 Problem:
- Attack continues unnoticed

---

## 3. Incomplete Logs

### Example:
- Missing IP address or user ID

👉 Problem:
- Difficult to investigate

---

## 4. Sensitive Data in Logs

### Example:
```
password=123456
```

👉 Problem:
- Logs become security risk

---

## 5. Logs Not Protected

👉 Problem:
- Attacker can delete or modify logs

---

## 6. No Incident Response Plan

👉 Problem:
- Even if detected, no action taken

---

# 🛡️ Mitigation (How to Prevent)

## 1. Log Important Events
- Login attempts
- Failed logins
- Access control failures
- Admin actions

---

## 2. Implement Monitoring
- Continuously monitor logs

---

## 3. Set Alerts
- Notify on suspicious activity

---

## 4. Protect Logs
- Store securely
- Restrict access

---

## 5. Avoid Logging Sensitive Data
- Do not log passwords or tokens

---

## 6. Centralized Logging
- Use logging systems (SIEM)

---

## 7. Incident Response Plan
- Define actions when attack detected

---

## 🧠 Simple Rule
👉 "Log, monitor, and respond to all important events"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Brute Force Undetected

### Problem:
- No logging of failed logins

### Result:
👉 Attacker guesses password without detection

---

## Scenario 2: No Alert on Attack

### Problem:
- System logs but does not alert

### Result:
👉 Attack continues unnoticed

---

## Scenario 3: Log Tampering

### Problem:
- Logs not protected

### Result:
👉 Attacker deletes evidence

---

## Scenario 4: Sensitive Data in Logs

### Problem:
- Logs contain passwords

### Result:
👉 Data leak from logs

---

# ✅ Final Summary

- Logging Failure = No visibility into attacks
- Monitoring Failure = No detection

👉 Fix by:
- Proper logging
- Active monitoring
- Alerting system

👉 Most important rule:
**If you can’t see it, you can’t stop it**

