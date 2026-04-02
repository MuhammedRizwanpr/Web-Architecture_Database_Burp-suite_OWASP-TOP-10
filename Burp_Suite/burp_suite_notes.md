# 🛠️ Burp Suite Notes

---

## 📌 What is Burp Suite?

Burp Suite is a tool used for **testing the security of web applications**.  
It works as a **proxy (middleman)** between your browser and the server.

👉 It allows you to:
- Intercept requests
- Modify data
- Analyze responses
- Find vulnerabilities

---

## ❓ Why do we need Burp Suite?

We need Burp Suite to:
- Understand how websites communicate
- Test for vulnerabilities (IDOR, SQLi, XSS)
- Modify requests before they reach server
- Analyze backend behavior

---

## 🔁 How Burp Works

Browser ⇄ Burp ⇄ Server

---

# 📂 Main Tabs in Burp Suite

---

## 📊 Dashboard
Use: Overview of activity and scan results  

📸 Screenshot:
![Alt text ](screenshot/dashboard.png)

---

## 🎯 Target

### Scope
Define which domain to test  

📸 Screenshot:
![Alt text ](screenshot/target_scope.png)

### Site Map
View all discovered URLs  

📸 Screenshot:
![Alt text ](screenshot/target_site_map.png)

### Issues
Shows vulnerabilities (Pro only)

---

## 🌐 Proxy
Intercept and modify requests  

📸 Screenshot:
![Alt text ](screenshot/proxy.png)

---

## 🔁 Repeater
Manually resend and test requests  

📸 Screenshot:
![Alt text ](screenshot/repeater.png)

---

## 💣 Intruder
Automate attacks (brute force / fuzzing)

Attack Types:
- Sniper
- Battering Ram
- Pitchfork
- Cluster Bomb

📸 Screenshot:
![Alt text ](screenshot/intruder)

---

## 🔐 Sequencer
Check randomness of tokens  

📸 Screenshot:
![Alt text ](screenshot/sequencer.png)

---

## 🔄 Decoder
Encode / Decode data  

📸 Screenshot:
![Alt text ](screenshot/decoder.png)

---

## 🔍 Comparer
Compare two requests/responses  

📸 Screenshot:
![Alt text ](screenshot/comparer.png)

---

## 📂 Organizer
Save important requests  

📸 Screenshot:
![Alt text ](screenshot/organizer.png)

---

## 🌐 Collaborator
Detect out-of-band vulnerabilities  

---

## 📝 Logger
View logs and debug issues  

📸 Screenshot:
![Alt text ](screenshot/logger.png)

---

# 🔐 Sessions

Session Handling Rules – Define actions before request  
Cookie Jar – Stores cookies  
Macros – Automate login/token  

---

# 🔄 Key Concepts

Intercept = capture  
Repeater = test  

Query Param = /products?id=1  
Path Param = /products/1  

Status Codes:
200 = OK  
404 = Not Found  
500 = Server Error  

---

# 🔥 Workflow

1. Intercept request  
2. Send to Repeater  
3. Modify parameters  
4. Analyze response  
5. Use Intruder  

---

