# 🐝 Cowrie Honeypot Lab (T-Pot Setup Guide)

A step-by-step tutorial for deploying a **Cowrie SSH/Telnet honeypot** using the T-Pot platform on a cloud server.

This guide is designed for beginners and students who want to:
- Learn how honeypots work  
- Capture real-world attack data  
- Visualize attacker behavior using dashboards  

---

## 📌 What is a Honeypot?

A **honeypot** is a system intentionally designed to attract attackers so their behavior can be monitored and analyzed.

> “A system designed to be attractive to intruders, like honey is attractive to bears.”

### 🔍 Why use a honeypot?

- Early threat detection  
- Intelligence gathering on attacker techniques  
- Divert malicious traffic from real systems  
- Improve security defenses  

---

## 🧠 Types of Honeypots

### Low Interaction
- Easy to deploy  
- Simulates limited services  
- Lower risk  

### High Interaction
- Real systems with deeper engagement  
- Captures more attacker behavior  
- Requires more resources and monitoring  

---

## 🛠️ What is T-Pot?

T-Pot is an all-in-one honeypot platform that includes multiple tools, such as:

- Cowrie – SSH/Telnet login honeypot  
- Dionaea – malware capture  
- Conpot – industrial control systems  
- Elastic Stack – dashboards and visualization  

### ✨ Key Features
- Multi-honeypot system  
- Docker-based deployment  
- Web dashboard (Kibana)  
- Attack logging & visualization  
- Malware collection  

---

## ☁️ Requirements

Before you begin, you’ll need:

- A cloud server (AWS, DigitalOcean, etc.)  
- Ubuntu or Debian OS  
- SSH access  
- Basic Linux knowledge  

---

## 🚀 Step-by-Step Setup

### 1. Create a Cloud Server

Spin up a new instance using your preferred provider.

Recommended:
- Ubuntu 20.04+ or Debian  
- Minimum 4GB RAM  

---

### 2. Create a Non-Root User

```bash
ssh root@<your_server_ip>
adduser newusername
```

---

### 3. Grant Sudo Privileges

```bash
usermod -aG sudo newusername
su - newusername
```

Verify:
```bash
sudo apt update
```

---

### 4. Install T-Pot

```bash
git clone https://github.com/telekom-security/tpotce
cd tpotce
./install.sh
```

The installer will automatically:
- Change SSH port  
- Configure firewall  
- Install Docker  
- Set up honeypots  

---

### 5. Reboot System

```bash
sudo reboot
```

---

### 6. Access via SSH

```bash
ssh -l newusername -p 64295 <your_server_ip>
```

---

### 7. Access Web Dashboard

Open in browser:

```
https://<your_server_ip>:64297
```

Login with your credentials.

---

## 🐍 Focus: Cowrie Honeypot

Cowrie simulates a vulnerable SSH/Telnet server and logs:

- Login attempts  
- Commands executed  
- File downloads  
- Attacker behavior  

### 📊 What You’ll See

- Brute force attacks  
- Common passwords  
- Automated bots scanning your server  
- Uploaded malware/scripts  

---

## 📈 Viewing Attack Data

T-Pot uses the ELK Stack:

- Elasticsearch → Stores logs  
- Logstash → Processes data  
- Kibana → Visual dashboards  

You can:
- Track attacker IPs  
- View timelines of attacks  
- Analyze behavior patterns  

---

## ⚠️ Security Notes

- Never deploy in your production network  
- Use isolated cloud environments  
- Monitor resource usage  
- Keep system updated  

---

## 📚 Use Cases

- Cybersecurity learning labs  
- Threat intelligence research  
- Malware collection  
- Blue team training  

---

## 🙌 Credits

Created by **Cole Zill**  
Based on T-Pot by Deutsche Telekom  

---

## 📎 Additional Resources

- https://github.com/telekom-security/tpotce  

---

## ⭐ Contribute

Feel free to fork this repo and improve the guide!
