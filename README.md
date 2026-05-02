# 🔍 Shodan Queries Cheat Sheet (Top 20)

A practical and ethical guide to using **Shodan** for learning, security research, and authorized testing.

---

## 🚀 What is Shodan?

**Shodan** is a search engine for internet-connected devices.
Unlike Google, which indexes websites, Shodan indexes:

* Servers
* Routers
* IoT devices
* Databases
* Industrial systems

---

## ⚙️ How to Use

1. Create an account on Shodan
2. Use the search bar to enter queries
3. Combine filters for precise results

---

## 🔝 Top 20 Powerful Queries

### 🌐 Web Servers & Technology Discovery

```
apache
nginx port:80
iis port:443
http.title:"index of /"
```

---

### 🔐 Remote Access Services (High Risk if Exposed)

```
port:22 country:IN
port:3389
port:5900
port:21 "login successful"
```

---

### 📷 IoT & Cameras

```
webcam
ip camera port:80
has_screenshot:true webcam
title:"live view / - axis"
```

---

### 🗄️ Databases (Should NOT Be Public)

```
port:27017
port:3306 mysql
port:6379 redis
port:5432 postgres
```

---

### ☁️ Cloud & Storage Exposure

```
"AmazonS3" "index of"
html:"list of objects" "bucket"
```

---

### ⚙️ Industrial / IoT Systems

```
port:502
port:1883 mqtt
```

---

## 🧠 Advanced Filter Usage

Combine filters to refine results:

```
nginx country:IN port:80
webcam has_screenshot:true country:US
port:22 os:Linux
mysql port:3306 country:IN
```

---

## ⚖️ Legal & Ethical Usage

### ✅ Allowed

* Learning and research
* Testing your own systems
* Authorized penetration testing
* Bug bounty (within scope)

### ❌ Not Allowed

* Unauthorized access attempts
* Exploiting vulnerabilities
* Scanning targets without permission

⚠️ Misuse may be punishable under cyber laws.

---

## 🔐 Best Practices

* Always have permission before testing
* Use labs or virtual environments
* Focus on defense, not exploitation
* Learn how to secure systems, not break them

---

## 📌 Pro Tip

Use Shodan to:

* Understand real-world misconfigurations
* Improve your cybersecurity skills
* Audit your own infrastructure

---

## ⭐ Disclaimer

This guide is for **educational purposes only**.
Always follow ethical guidelines and local laws while using Shodan.

---
