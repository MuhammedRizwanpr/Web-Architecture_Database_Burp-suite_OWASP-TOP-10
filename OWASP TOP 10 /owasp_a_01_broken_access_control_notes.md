# A01: Broken Access Control (OWASP Top 10)

---

# 📊 Background

- Broken Access Control is ranked **#1 risk** in OWASP Top 10.
- Found in **almost 100% of tested applications**.
- It has the **highest number of occurrences** among all vulnerabilities.
- Also has a **very high number of real-world CVEs (reported vulnerabilities)**.

## 🧠 What this means
- Almost every application has some **permission-related mistake**.
- Attackers commonly exploit these issues.

---

## 📚 Related CWEs (Important)

These are common weaknesses under Broken Access Control:

- **CWE-200** → Exposure of Sensitive Information
- **CWE-201** → Exposure of Sensitive Information Through Sent Data
- **CWE-352** → Cross-Site Request Forgery (CSRF)
- **CWE-639** → Authorization Bypass (IDOR)
- **CWE-284** → Improper Access Control
- **CWE-285** → Improper Authorization
- **CWE-918** → Server-Side Request Forgery (SSRF)

👉 These are all different ways access control can fail

---

# 📈 Key Data (Simplified Understanding)

- **Incidence Rate** → How often it appears in apps
- **Exploitability** → Easy to exploit
- **Impact** → Can lead to data theft, account takeover, admin access

👉 Conclusion:
**Very common + easy to exploit + high impact = Top risk**

---

# 🔍 What is Broken Access Control?

👉 It happens when:
- Application does NOT properly check user permissions

👉 Result:
- Users can access data or actions they are NOT allowed to

---

# 🚨 Common Types of Issues

- Accessing other users' data (IDOR)
- Accessing admin pages as normal user
- Performing actions without permission
- Viewing sensitive data without authorization

---

# 🛡️ Mitigation (How to Prevent)

## 1. Enforce Server-Side Authorization
- Always check permissions on backend
- Never trust user input

```java
if (user.id != requestedAccount.ownerId) {
    denyAccess();
}
```

---

## 2. Deny by Default
- If access is not explicitly allowed → deny it

---

## 3. Use Role-Based Access Control (RBAC)
- Define roles like:
  - Admin
  - User
- Restrict access based on roles

---

## 4. Validate Every Request
- Do not check only during login
- Check permissions on every request/API call

---

## 5. Avoid Predictable IDs
- Do not use simple IDs like:
  - /user?id=123
- Use random or indirect references

---

## 6. Do NOT Rely on Frontend Security
- Hiding buttons is NOT security
- Backend must enforce access rules

---

## 7. Limit Data Access
- Users should only access their own data

---

## 8. Logging and Monitoring
- Track unauthorized access attempts

---

## 🧠 Simple Rule
👉 "Check permission for every request, every time"

---

# ⚠️ Common Attack Scenarios

## Scenario 1: IDOR (Accessing Other User Data)

### Request:
```
https://example.com/account?acct=123
```

### Attacker changes:
```
https://example.com/account?acct=456
```

### Backend Code:
```java
pstmt.setString(1, request.getParameter("acct"));
ResultSet results = pstmt.executeQuery();
```

### Problem:
- App takes `acct` from user
- No ownership check

### Result:
👉 Attacker sees another user’s account data

---

## Scenario 2: Force Browsing

### Attacker tries:
```
https://example.com/admin
```

### Problem:
- No authentication check on backend

### Result:
👉 Unauthorized user accesses admin page

---

## Scenario 3: Privilege Escalation

### Normal user accesses:
```
https://example.com/admin/deleteUser
```

### Backend Code (bad):
```java
if (user != null) {
    allowAccess();
}
```

### Problem:
- Only checks login
- Does NOT check role

### Result:
👉 Normal user performs admin actions

---

## Scenario 4: Missing Authorization Check (API)

### API Request:
```json
GET /api/user/102
```

### Backend Code:
```python
user = get_user(request.user_id)
return get_user_data(request.params['id'])
```

### Problem:
- Returns data based on input ID
- No check if user owns that data

### Result:
👉 Access to other users’ data

---

# ✅ Final Summary

- Broken Access Control = Permission failure
- Very common and dangerous
- Easy to exploit
- Prevent by strict backend checks

👉 Most important rule:
**Never trust user, always verify access**
