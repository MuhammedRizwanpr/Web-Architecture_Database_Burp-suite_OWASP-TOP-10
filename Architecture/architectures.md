# 🌐 Web Application Architectures Notes

## 📌 Covered Topics

* Monolithic Architecture
* Single Page Application (SPA)
* Microservices Architecture

---

# 🧱 1. Monolithic Architecture

## 🔹 What is it?

Monolithic architecture is a design where the entire application is built as **one single application (codebase + deployment)**.

👉 Frontend + Backend + Database logic are tightly connected.

---

## 🔹 How it works

```
Browser → One Application → Database → Same Application → Browser
```

### Step-by-step:

1. User sends request (login, form, etc.)
2. Request goes to one backend application
3. Backend processes logic
4. Backend communicates with database
5. Backend sends response to browser

---

## 🔹 Why it is used

* Simple to develop
* Easy to deploy
* Good for small projects

---

## ✅ Pros

### 1. Simple Development

All code in one place → easy to understand

### 2. Easy Deployment

Only one application to run

### 3. Easy Debugging (small apps)

No need to track multiple services

---

## ❌ Cons

### 1. Hard to Scale

Must scale entire app even if only one part needs it

### 2. Single Point of Failure

One bug can crash the whole system

### 3. Hard to Maintain (large apps)

Code becomes large and complex

---

## 🧠 Summary

👉 One big application handles everything

---

# ⚡ 2. Single Page Application (SPA)

## 🔹 What is it?

SPA is a frontend architecture where **only one HTML page loads**, and content is updated dynamically using JavaScript.

---

## 🔹 How it works

```
index.html → JavaScript → API → Update DOM
```

### Step-by-step:

1. Browser loads index.html once
2. JavaScript handles user actions
3. JS sends API request to backend
4. Backend returns data (JSON)
5. JS updates page content (no reload)

---

## 🔹 Why it is used

* Fast user experience
* Smooth navigation
* Modern UI

---

## ✅ Pros

### 1. Fast Performance

No full page reload

### 2. Smooth UX

Feels like mobile app

### 3. Reduced Server Load

Only data is transferred

---

## ❌ Cons

### 1. Complex Frontend

Heavy JavaScript required

### 2. Security Risks

APIs exposed, token handling needed

### 3. Slow Initial Load

Large JS files loaded first

---

## 🧠 Summary

👉 One page + JavaScript controls everything

---

# 🧩 3. Microservices Architecture

## 🔹 What is it?

Microservices architecture splits an application into **small independent services**, each handling a specific task.

---

## 🔹 How it works

```
Browser → API Gateway → Services → Databases → Response
```

### Example Services:

* Auth Service
* Payment Service
* User Service

---

### Step-by-step:

1. Request comes from browser
2. API Gateway receives it
3. Gateway routes to correct service
4. Service processes request
5. Service interacts with database
6. Response sent back

---

## 🔹 Why it is used

* Handles large systems
* Better scalability
* Independent development

---

## ✅ Pros

### 1. Scalability

Scale only required service

### 2. Fault Isolation

One service fails → others still work

### 3. Independent Development

Teams work separately

### 4. Technology Flexibility

Different tech for each service

---

## ❌ Cons

### 1. Complex Architecture

Many services to manage

### 2. Network Dependency

Service communication causes latency

### 3. Difficult Debugging

Issues spread across services

### 4. Security Complexity

More APIs → more attack surface

---

## 🧠 Summary

👉 Many small independent services

---

# 🔥 Final Comparison

| Feature     | Monolithic       | SPA            | Microservices     |
| ----------- | ---------------- | -------------- | ----------------- |
| Structure   | One app          | Frontend style | Multiple services |
| Reload      | Yes              | No             | Depends           |
| Complexity  | Low → High       | Medium         | High              |
| Scalability | Hard             | Medium         | Easy              |
| Security    | Centralized risk | API risk       | Distributed risk  |

---

# 🔐 Cybersecurity Notes

## Monolithic:

* One vulnerability = full system compromise
* SQL Injection highly impactful

## SPA:

* Focus on API security
* Token handling important

## Microservices:

* Many APIs → larger attack surface
* Service-to-service communication risks

---

# 🎯 Final Summary

* Monolithic → Simple but rigid
* SPA → Fast but JS-heavy
* Microservices → Scalable but complex

---

# 🧠 Memory Trick

* 🧱 Monolithic = One big block
* ⚡ SPA = One page, dynamic
* 🧩 Microservices = Many small blocks
