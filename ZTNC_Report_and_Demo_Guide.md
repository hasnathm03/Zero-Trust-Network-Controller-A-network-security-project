# Zero Trust Network Controller (ZTNC)
## Project Report & Demo Guide

**Hasnat Haider Mir — 241518**  
**Noshaba Sajjad — 241560**

---

## 1. What Is This Project?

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

---

## 3. How the Three Tools Are Connected

This is the most important part. Here is exactly what happens step by step:

```
STEP 1: Kali runs Hydra
        → Tries hundreds of passwords against SSH on Ubuntu (192.168.1.40)

STEP 2: Ubuntu logs the failed SSH attempts
        → /var/log/auth.log records every failure

STEP 3: Wazuh reads auth.log in real time
        → After enough failures, it fires Rule 5712 (brute force detected)

STEP 4: Wazuh triggers Active Response
        → Automatically runs /var/ossec/active-response/bin/disable-keycloak-user.sh

STEP 5: The script calls Keycloak's REST API
        → Gets an admin token from Keycloak
        → Finds hr_user's ID
        → Sends a PUT request to disable the account

STEP 6: hr_user is now disabled in Keycloak
        → Any login attempt returns "Account is disabled"
        → The attacker is locked out — even if they have the correct password

STEP 7: The whole action is logged
        → /var/log/keycloak-autoblock.log records the timestamp and action
```

**The key point:** No human pressed any button. Wazuh detected the attack and Keycloak locked the account — all automatically in seconds.

---

## 4. What We Built Step by Step

### Phase 1 — Keycloak Installation
- Installed Java on Ubuntu
- Downloaded and ran Keycloak 24.0.4
- Created admin account
- Created three users: hr_user, finance_user, admin_user
- Set passwords for each user
- Created three roles: HR, Finance, Admin
- Assigned each user their matching role

### Phase 2 — Wazuh Installation
- Ran the Wazuh install script with `-i` flag (to bypass OS version check)
- Installation took ~20 minutes and set up three components automatically:
  - Wazuh Manager (processes logs and rules)
  - Wazuh Indexer (stores alert data)
  - Wazuh Dashboard (web interface at https://192.168.1.40)
- Logged in with credentials provided at end of installation

### Phase 3 — Kali Linux Setup
- Imported Kali Linux .ova file into VirtualBox
- Default credentials: kali/kali
- Extracted rockyou.txt wordlist: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz`

### Phase 4 — SSH Setup on Ubuntu
- Installed OpenSSH: `sudo apt install openssh-server -y`
- Created system user hr_user: `sudo useradd -m hr_user && sudo passwd hr_user`
- This gives Hydra a real SSH target to attack

### Phase 5 — Automation Script
Created `/var/ossec/active-response/bin/disable-keycloak-user.sh`:
- Gets admin token from Keycloak API
- Finds hr_user's UUID
- Sends API call to disable the account
- Logs the action with timestamp

### Phase 6 — Wazuh Configuration
- Added `<command>` and `<active-response>` blocks to `/var/ossec/etc/ossec.conf`
- Linked rules 5503, 5710, 5712 to trigger our script
- Restarted Wazuh manager to apply changes

---

## 5. Key Technical Concepts

| Term | Simple Explanation |
|------|-------------------|
| Zero Trust | Security model where nothing is trusted automatically |
| PDP (Policy Decision Point) | The brain — decides who can access what (Keycloak) |
| PEP (Policy Enforcement Point) | The guard — enforces those decisions (Wazuh Active Response) |
| RBAC | Role-Based Access Control — each user gets only the access their role allows |
| Least Privilege | Users only get the minimum access they need to do their job |
| Brute Force Attack | Trying thousands of passwords until one works |
| Active Response | Wazuh's ability to automatically take action when it detects a threat |
| REST API | A way for programs to talk to each other over HTTP — how our script controls Keycloak |
| MITRE ATT&CK | A framework that classifies types of cyber attacks — Wazuh maps alerts to it |

---

## 6. Demo Guide — Exact Steps to Show Your Supervisor

> Run these in this exact order. Each step takes 1-2 minutes.

### Before the Demo Starts
Make sure these are running:
1. Ubuntu VM is open (Keycloak should be running)
2. Kali VM is open
3. Wazuh dashboard is open in browser: `https://192.168.1.40`
4. Keycloak admin panel is open: `http://localhost:8080`

### DEMO STEP 1 — Show the Keycloak Users (2 minutes)
**What to do:**
- Open `http://localhost:8080` in browser on Ubuntu
- Login as admin
- Click "Users" on the left
- Show hr_user, finance_user, admin_user listed

**What to say:**
> "This is Keycloak, our Policy Decision Point. We have created three users representing three departments. Each user has a specific role assigned."

- Click on hr_user → go to Role Mapping tab → show HR role assigned

**What to say:**
> "hr_user only has the HR role. This means they can only access HR resources — not Finance, not Admin. This is the Zero Trust principle of Least Privilege."

### DEMO STEP 2 — Show hr_user is Currently Enabled (30 seconds)
**What to do:**
- While on hr_user's page, show that "Enabled" is toggled ON

**What to say:**
> "Right now hr_user is active and enabled. Watch what happens after the attack."

### DEMO STEP 3 — Show the Wazuh Dashboard (1 minute)
**What to do:**
- Open `https://192.168.1.40` in browser
- Show the Security Events dashboard
- Note the current alert count

**What to say:**
> "This is Wazuh — our security monitoring system. It is watching all network activity in real time. I'll note the current alert count before we launch the attack."

### DEMO STEP 4 — Launch the Attack from Kali (main demo)
**What to do:**
- Switch to Kali Linux VM
- Open a terminal
- Run:
```bash
hydra -l hr_user -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.40 -t 4 -V
```

**What to say:**
> "I am now running Hydra from Kali Linux. This is a brute force tool that will try hundreds of passwords against the hr_user account on our Ubuntu server. This simulates a real attacker who has identified a valid username and is trying to crack the password."

- Let it run for 60-90 seconds. You will see lines like:
```
[ATTEMPT] target 192.168.1.40 - login "hr_user" - pass "123456"
[ATTEMPT] target 192.168.1.40 - login "hr_user" - pass "password"
```

### DEMO STEP 5 — Show Wazuh Detecting the Attack (while Hydra runs)
**What to do:**
- Switch back to the Wazuh browser tab
- Refresh the dashboard
- Show the authentication failure count going up

**What to say:**
> "You can see Wazuh is detecting the brute force attack in real time. The authentication failure count is increasing. Wazuh is applying Rule 5712 — Multiple Failed Logins — and preparing to respond."

### DEMO STEP 6 — Show Automatic Response (the key moment)
**What to do:**
- Switch to Ubuntu terminal
- Run: `cat /var/log/keycloak-autoblock.log`
- You will see:
```
hr_user has been disabled in Keycloak
Thu May 21 03:xx:xx UTC 2026
```

**What to say:**
> "This log file proves that Wazuh automatically called our script. The script used the Keycloak REST API to disable hr_user — without any human intervention. Zero Trust responded automatically."

### DEMO STEP 7 — Show hr_user is Now Disabled in Keycloak
**What to do:**
- Go to Keycloak → Users → hr_user
- Show that "Enabled" is now OFF

**What to say:**
> "hr_user's account has been automatically disabled in Keycloak. No human pressed any button — Wazuh detected the attack and the system responded by itself."

### DEMO STEP 8 — Prove the Attacker is Locked Out
**What to do:**
- In Kali, open browser and go to: `http://192.168.1.40:8080/realms/master/account`
- Try to login with hr_user / hr123
- Show the "Account is disabled" error

**What to say:**
> "Even though Hydra found the correct password, the attacker cannot login. The account is disabled. This is Zero Trust in action — detect, respond, and block, all automatically."

---

## 7. What to Say If Your Supervisor Asks Questions

**Q: Is nmap a real attack?**  
A: "nmap is a reconnaissance tool — it scans for open ports. This represents Stage 1 of the MITRE ATT&CK framework: Discovery. No real attacker launches an attack blind — they always scan first. Wazuh detected even this early reconnaissance activity."

**Q: Why isn't Keycloak directly connected to Wazuh?**  
A: "They are connected through our active response script. When Wazuh detects a threat, it automatically runs a bash script that calls the Keycloak REST API. This is how enterprise security tools integrate — through APIs rather than direct connections."

**Q: What is the role of PDP and PEP here?**  
A: "Keycloak is our PDP — the Policy Decision Point. It stores the rules about who can access what and makes access decisions. Wazuh's active response acts as our PEP — the Policy Enforcement Point. It enforces those policies by automatically revoking access when a threat is detected."

**Q: What happens if a Finance user tries to access HR resources?**  
A: "In a full deployment, Keycloak would deny the token for the HR resource because the Finance role doesn't include HR access. In our demo we show the user/role structure in Keycloak which enforces this separation."

**Q: Why is this better than a normal firewall?**  
A: "A firewall only checks where traffic is coming from. Zero Trust checks WHO is making the request, WHAT they are allowed to do, and CONTINUOUSLY monitors for threats. Even if an attacker gets inside the network, Zero Trust still blocks them."

---

## 8. Screenshot Checklist for Submission

| Screenshot | Where to Take It | What It Proves |
|-----------|-----------------|----------------|
| Keycloak users list | Keycloak → Users | Identity management |
| Keycloak role mapping | hr_user → Role Mapping tab | Least privilege |
| Wazuh dashboard with alerts | https://192.168.1.40 | Monitoring active |
| Hydra running in Kali | Kali terminal | Attack simulation |
| Wazuh alert spike | Dashboard after attack | Attack detected |
| keycloak-autoblock.log | Ubuntu terminal | Automated response proof |
| hr_user disabled | Keycloak → hr_user | Account auto-disabled |
| Login blocked error | Kali browser | Attacker locked out |

---

## 9. Project Summary in One Paragraph

This project implements a Zero Trust Network Controller using three integrated tools. Keycloak serves as the Policy Decision Point — managing user identities and enforcing role-based access control so that each user can only access resources appropriate to their role. Wazuh serves as the security monitoring and enforcement layer — detecting threats in real time through log analysis and automatically responding to attacks via an active response mechanism. Kali Linux simulates a real-world attacker performing a brute force attack. When the attack was launched, Wazuh detected the multiple failed authentication attempts, automatically called the Keycloak REST API, and disabled the compromised user account — all without human intervention. The attacker was locked out even after finding the correct password, demonstrating that Zero Trust architecture successfully limits the impact of credential compromise.
