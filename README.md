# 🛡️ Penetration Testing Report – Breach 1.0.1

A hands-on penetration testing assessment conducted on **Breach 1.0.1**, a vulnerable virtual machine from **VulnHub**, following a structured and ethical penetration testing methodology.

---

## 📌 Overview
This project demonstrates a full **end-to-end penetration testing lifecycle**, from reconnaissance to privilege escalation, within a controlled lab environment. The assessment highlights common web and system misconfigurations and shows how chained vulnerabilities can lead to full system compromise.

---

## 🎯 Target
- **Machine:** Breach 1.0.1  
- **Platform:** VulnHub  
- **Environment:** Local lab (Kali Linux + VMware)

---

## 🔍 Methodology
The assessment followed a standard five-phase approach:

1. **Reconnaissance** (Passive & Active)
2. **Scanning & Enumeration**
3. **Gaining Access**
4. **Maintaining Access**
5. **Reporting & Documentation**

---

## 🧰 Tools Used
- Nmap  
- Gobuster & DirBuster  
- Wireshark  
- Burp Suite  
- Metasploit / msfvenom  
- Netcat  

---

## 🚩 Key Highlights
- Credential discovery through source code inspection and traffic analysis  
- Decryption of SSL traffic using a leaked keystore  
- Unauthorized access via Tomcat Manager  
- Reverse shell deployment and **root privilege escalation**  
- Persistence mechanisms using cronjobs and user creation  

---

## 📄 Report
The complete penetration testing report is available here:

📘 **[PentestReport.pdf](./PentestReport.pdf)**

---

## ⚠️ Disclaimer
This project was conducted **strictly for educational purposes** in a controlled lab environment.  
Do **not** attempt these techniques on systems without explicit authorization.

---

## 👤 Author
**Suraag Baniya**  
Computer Science Student  

---

⭐ If you find this project useful, feel free to star the repository!
