---

# 🧾 Understanding Shodan Result Cards

When you search on Shodan, each result appears as a **device “card”**.
Each card contains technical data collected during Shodan scans.

---

## 📦 1. IP Address & Port

Example:

```
192.168.1.1:80
```

* **IP Address** → Unique identifier of the device
* **Port** → Service running on the device

  * `80` → HTTP
  * `443` → HTTPS
  * `22` → SSH
  * `3389` → RDP

---

## 🌍 2. Location Information

* Country
* City
* ISP / Organization

👉 Shows where the device is hosted (approximate location)

---

## 🏷️ 3. Tags (Very Important)

Shodan automatically assigns tags:

### 🐝 honeypot

* A decoy system used by security researchers
* Designed to attract attackers
* ⚠️ Interaction is monitored

---

### ☁️ cloud

* Hosted on cloud providers (AWS, Azure, GCP)
* Usually not personal devices

---

### 🔒 https / ssl

* Secure communication enabled
* Uses SSL/TLS certificates

---

### 📷 webcam / iot

* Indicates IoT devices or cameras

---

### ⚠️ vulnerable

* Possible known vulnerability detected

---

## 🧠 4. HTTP Headers

Example:

```
Server: nginx
X-Powered-By: PHP/7.4
```

👉 Shows backend technologies:

* `Server` → nginx / Apache / IIS
* `X-Powered-By` → PHP / ASP.NET
* `Set-Cookie` → session handling
* `Content-Type` → response format

---

## 🖥️ 5. Banner Data (Most Important)

Raw response from the service.

Example:

```
SSH-2.0-OpenSSH_7.4
```

👉 Helps identify:

* Service type
* Version
* Potential outdated software

---

## 🏢 6. Organization / ISP

* Company owning the IP
* Example: Airtel, Jio, AWS

---

## 🕒 7. Last Seen

* Last time Shodan scanned the device
* ⚠️ Not real-time data

---

## 🔢 8. Open Ports

Example:

```
22, 80, 443
```

👉 Each open port = exposed service

---

## 🖼️ 9. Screenshot

* Preview of web interface
* Use filter: `has_screenshot:true`

---

## 🧩 10. Hostnames & Domains

Example:

```
example.com
mail.example.com
```

👉 Domains linked to the IP

---

## ⚠️ 11. Vulnerabilities (CVE)

Example:

```
CVE-2021-12345
```

👉 Indicates known security issues

---

# 🧠 How to Read a Card

Ask yourself:

* What service is running?
* Is anything unnecessarily exposed?
* Is the version outdated?

👉 Goal: **Understand exposure, not exploit**

---

# ⚠️ Safety Note

* Avoid interacting with unknown systems
* Do not attempt unauthorized access
* Use only for learning or permitted testing

---

# 📌 Final Tip

Understanding Shodan cards helps you:

* Identify misconfigurations
* Improve security awareness
* Think like a defender

---
