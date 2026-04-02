# A03: Injection (OWASP Top 10)

---

# 📊 Background

- Injection is one of the **most critical and common vulnerabilities**.
- Occurs when applications **send untrusted data to an interpreter**.
- Attackers can manipulate queries or commands.

## 🧠 What this means
- Application trusts user input
- Executes it without proper validation

---

# 📚 Related CWEs (Important)

- **CWE-89** → SQL Injection
- **CWE-79** → Cross-Site Scripting (XSS)
- **CWE-77** → Command Injection
- **CWE-78** → OS Command Injection
- **CWE-943** → Improper Neutralization in Data Query

---

# 🔍 What is Injection?

👉 Happens when:
- User input is executed as code/query

👉 Result:
- Attacker controls application behavior

---

# 🚨 Types of Injection

## 1. SQL Injection

### Example Input:
```
' OR '1'='1
```

### Vulnerable Code:
```java
String query = "SELECT * FROM users WHERE name = '" + input + "'";
```

### Result:
👉 Login bypass / data extraction

---

## 2. Cross-Site Scripting (XSS)

### Example:
```html
<script>alert(1)</script>
```

### Result:
👉 Cookie theft / session hijack

---

## 3. Command Injection

### Example:
```bash
; ls
```

### Result:
👉 Execute system commands

---

## 4. OS Injection

### Example:
```bash
&& cat /etc/passwd
```

### Result:
👉 Access system files

---

## 5. NoSQL Injection

### Example:
```json
{ "$ne": null }
```

### Result:
👉 Bypass authentication

---

# 🛡️ Mitigation (How to Prevent)

## 1. Use Parameterized Queries

### Secure Code:
```java
PreparedStatement stmt = conn.prepareStatement(
  "SELECT * FROM users WHERE name = ?"
);
```

---

## 2. Input Validation
- Validate type, length, format

---

## 3. Escape Input
- Neutralize special characters

---

## 4. Use ORM Frameworks
- Example: Hibernate, Sequelize

---

## 5. Least Privilege
- Limit database permissions

---

## 6. Output Encoding (XSS Prevention)
- Encode HTML/JS output

---

## 7. Security Testing
- Use tools like Burp Suite, OWASP ZAP

---

## 🧠 Simple Rule
👉 "Never trust user input"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: SQL Injection

### Input:
```
' OR '1'='1
```

### Result:
👉 Login bypass

---

## Scenario 2: XSS

### Input:
```html
<script>alert(1)</script>
```

### Result:
👉 Script executes in browser

---

## Scenario 3: Command Injection

### Input:
```bash
; cat /etc/passwd
```

### Result:
👉 Server command executed

---

# ✅ Final Summary

- Injection = executing malicious input
- Very common and dangerous

👉 Fix by:
- Parameterized queries
- Input validation
- Proper encoding

👉 Most important rule:
**Never execute user input directly**

