# A04: Insecure Design (OWASP Top 10)

---

# 📊 Background

- Insecure Design focuses on **flaws in system design and architecture**.
- These are not coding bugs but **problems in how the application is planned**.
- Even perfectly written code can be insecure if the design is weak.

## 🧠 What this means
- Security was not considered during design
- Application logic itself is vulnerable

---

# 📚 Related CWEs (Important)

- **CWE-840** → Business Logic Errors
- **CWE-602** → Client-Side Enforcement of Server-Side Security
- **CWE-799** → Improper Control of Interaction Frequency (No Rate Limiting)
- **CWE-522** → Insufficiently Protected Credentials

---

# 🔍 What is Insecure Design?

👉 Happens when:
- Application is designed without proper security thinking

👉 Result:
- Logical flaws that attackers can exploit

---

# 🚨 Common Types of Insecure Design

## 1. Missing Rate Limiting

### Example:
- Unlimited login attempts

👉 Problem:
- Brute force attack possible

---

## 2. Weak Password Reset Logic

### Example:
- Reset link never expires

👉 Problem:
- Anyone can reuse link

---

## 3. Business Logic Flaws

### Example:
```http
POST /buy
price=10
```

👉 Attacker changes:
```http
price=1
```

👉 Problem:
- Server trusts user input

---

## 4. Skipping Steps in Workflow

### Example:
- Access product without payment

👉 Problem:
- No step validation

---

## 5. Trusting Client-Side Data

👉 Problem:
- Important checks done only in frontend

---

# 🛡️ Mitigation (How to Prevent)

## 1. Threat Modeling
- Identify possible attacker actions

---

## 2. Secure Design Principles
- Least privilege
- Defense in depth

---

## 3. Validate Business Logic
- Ensure workflow cannot be bypassed

---

## 4. Implement Rate Limiting
- Prevent brute force attacks

---

## 5. Do NOT Trust Client Input
- Validate everything on backend

---

## 6. Define Security Requirements Early
- Include security in design phase

---

## 🧠 Simple Rule
👉 "Design securely before coding"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: Brute Force Attack

### Problem:
- No rate limiting

### Result:
👉 Attacker tries unlimited passwords

---

## Scenario 2: Price Manipulation

### Request:
```http
POST /buy
price=10
```

### Attacker changes:
```http
price=1
```

### Result:
👉 Buys product at lower price

---

## Scenario 3: Skipping Workflow

### Problem:
- No validation of steps

### Result:
👉 Access without completing required process

---

# ✅ Final Summary

- Insecure Design = flaws in planning
- Not a coding bug but a logic problem

👉 Fix by:
- Secure design
- Threat modeling
- Proper validation

👉 Most important rule:
**Think about security before building the system**

