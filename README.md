# 🍯 Project: Canary Honeypot (Cowrie SSH/Telnet Trap)

> **Overview:** A containerized deployment of the Cowrie honeypot designed to silently log unauthorized access attempts, capture malicious payloads, and analyze brute-force attack vectors in a highly isolated sandbox.

---

## 📖 Operational Summary
To understand the localized threat landscape, I deployed an interactive medium-interaction honeypot. By redirecting standard remote management ports (Port 22) to a monitored sandbox (Port 2222), this node successfully tricks automated botnets and unauthorized users into believing they have compromised a real server. All telemetry, including captured passwords and executed terminal commands, is logged for threat intelligence analysis.

**Key Capabilities:**
* **Interactive Sandbox:** Provides a fake Linux filesystem where attackers are contained while their keystrokes are recorded.
* **Malware Capture:** Safely intercepts and stores malicious payloads attempted to be downloaded by attackers via `wget` or `curl`.
* **Containerized Isolation:** Deployed via Docker/Portainer to ensure the host machine remains completely insulated from the trapped attackers.

## 🏗️ Architecture & Tech Stack
* **Deployment Platform:** Docker / Portainer CE
* **Core Application:** Cowrie (Medium-Interaction SSH and Telnet Honeypot)
* **Networking:** Port Forwarding & `iptables`
* **Data Storage:** Persistent Docker Volumes for log retention

## ⚠️ Disclaimer
This node is deployed strictly on a controlled, segmented environment for educational cyber-threat analysis.
# Silent-Canary
