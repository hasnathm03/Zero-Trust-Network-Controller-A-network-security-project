# Zero-Trust-Network-Controller-A-network-security-project

This project builds a **Zero Trust Network Controller** — a security system that assumes no user or device is automatically trusted, even if they are inside the network. Every user must prove who they are, and if suspicious activity is detected, the system automatically responds without waiting for a human.

**The old way of thinking:** "You are inside our network, so I trust you."  
**Zero Trust thinking:** "I don't trust anyone automatically. Prove who you are. Every single time."

---

## 2. The Three Tools and What Each One Does

### 🔑 Keycloak — The Gatekeeper (PDP)
**Full name:** Policy Decision Point  
**What it does:** Manages users, passwords, and roles. Decides who is allowed to access what.

In our project:
- We created three users: `hr_user`, `finance_user`, `admin_user`
- Each user has a role: HR, Finance, or Admin
- Each role limits what the user can access (Least Privilege principle)
- Keycloak also has a REST API — this means other programs can talk to it and control it automatically

### 🛡️ Wazuh — The Security Monitor (SIEM)
**Full name:** Security Information and Event Management  
**What it does:** Watches everything happening on the system in real time. When it sees something suspicious, it raises an alert and can automatically respond.

In our project:
- Wazuh watches all login attempts on the Ubuntu server
- When it sees too many failed SSH logins (brute force attack), it fires an alert
- It then automatically runs a script we wrote that disables the attacker's target account in Keycloak

### ⚔️ Kali Linux — The Attacker
**What it does:** A penetration testing operating system used to simulate real attacks.

In our project:
- We used `Hydra` — a tool that tries thousands of passwords automatically (brute force)
- We also used `nmap` — a tool that scans a network to find open ports
- These simulate what a real attacker would do
