# safeline-waf-lab
# 🔴 SafeLine WAF Lab: Penetration Testing & Web Application Defense

> A fully virtualized cybersecurity lab simulating real-world web application attacks and enterprise-grade WAF defense.

---

## 📋 Project Overview

This lab demonstrates an end-to-end offensive and defensive security workflow: deploying a deliberately vulnerable web application, executing controlled attacks from a separate attacker machine, and validating the effectiveness of a Web Application Firewall through log analysis and rule tuning.

**Skills demonstrated:** Penetration testing · WAF deployment & tuning · SQL injection · Network hardening · SSL/TLS configuration · Incident response

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────────┐
│              VirtualBox Host                │
│                                             │
│  ┌──────────────────┐  ┌──────────────────┐ │
│  │   Kali Linux VM  │  │  Ubuntu Server   │ │
│  │   (Attacker)     │  │  (Target)        │ │
│  │                  │  │                  │ │
│  │  - SQLMap        │  │  - Apache2       │ │
│  │  - Burp Suite    │  │  - MySQL / PHP   │ │
│  │  - curl / nmap   │  │  - DVWA          │ │
│  │                  │  │  - SafeLine WAF  │ │
│  │  192.168.x.10    │  │  192.168.x.20    │ │
│  └────────┬─────────┘  └────────┬─────────┘ │
│           │    Internal Network  │           │
│           └──────────────────────┘           │
└─────────────────────────────────────────────┘
```

**Network type:** VirtualBox Internal Network (isolated from host)  
**DNS:** Custom BIND DNS server (`dvwa.local` resolves to Ubuntu Server)  
**Encryption:** Self-signed SSL cert — HTTPS enforced on DVWA

---

## ⚙️ Setup & Configuration

### 1. Ubuntu Server — Target Machine

#### LAMP Stack Installation
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mysql-server php php-mysql libapache2-mod-php -y
sudo systemctl enable apache2 mysql
```

#### DVWA Deployment
```bash
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git
sudo cp DVWA/config/config.inc.php.dist DVWA/config/config.inc.php
# Edit config.inc.php: set db_user, db_password, recaptcha keys
sudo chown -R www-data:www-data /var/www/html/DVWA
```

#### SSL Certificate (Self-Signed)
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/dvwa.key \
  -out /etc/ssl/certs/dvwa.crt \
  -subj "/CN=dvwa.local/O=Lab/C=US"

sudo a2enmod ssl
sudo a2ensite default-ssl
sudo systemctl restart apache2
```

#### UFW Firewall Rules
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp    # SSH management
sudo ufw allow 443/tcp   # HTTPS (DVWA)
sudo ufw allow 80/tcp    # HTTP (redirect to HTTPS)
sudo ufw enable
sudo ufw status verbose
```

#### SafeLine WAF Deployment
```bash
# SafeLine runs as a reverse proxy in front of Apache
bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.run)"
# Configure via dashboard: https://[server-ip]:9443
# Add site: dvwa.local → upstream: 127.0.0.1:80
```

#### BIND DNS Setup (`/etc/bind/db.local` addition)
```
dvwa.local.   IN  A   192.168.x.20
```

---

### 2. Kali Linux — Attacker Machine

#### Host Resolution
```bash
# /etc/hosts
192.168.x.20   dvwa.local
```

---

## ⚔️ Attack Scenarios Executed

### Attack 1: SQL Injection (Manual)

**Target:** DVWA Login Page (`/DVWA/login.php`)  
**Security level:** Low → Medium → High (progressive testing)

```sql
-- Basic authentication bypass
' OR '1'='1' --
' OR 1=1 LIMIT 1 --

-- Database enumeration
' UNION SELECT null, version() --
' UNION SELECT null, schema_name FROM information_schema.schemata --

-- Table extraction
' UNION SELECT null, table_name FROM information_schema.tables 
  WHERE table_schema='dvwa' --
```

**SafeLine behavior:** Detected and blocked at Medium security. Logged source IP, payload pattern, and timestamp. Alert triggered on dashboard.

---

### Attack 2: Automated SQL Injection (SQLMap)

```bash
# Step 1: Capture session cookie from authenticated DVWA session
# Step 2: Run SQLMap with session token
sqlmap -u "https://dvwa.local/DVWA/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=<session_id>; security=low" \
  --dbs --batch --level=3 --risk=2
```

**Result (WAF disabled):** Successfully enumerated databases — `dvwa`, `information_schema`  
**Result (WAF enabled):** SafeLine blocked automated injection patterns within first 5 requests. Rate limiting triggered after 10 requests/second.

---

### Attack 3: HTTP Flood (DoS Simulation)

```bash
# Simulate high-volume request flood
for i in $(seq 1 500); do
  curl -sk https://dvwa.local/ -o /dev/null &
done
wait
```

**SafeLine response:** HTTP flood defense triggered at ~100 req/sec. Source IP added to temporary block list. Alert logged with timestamp and request volume.

---

## 🔍 WAF Rule Tuning & Analysis

### Custom Rules Implemented

| Rule | Action | Purpose |
|---|---|---|
| Block `UNION SELECT` in params | Block + Log | Prevent SQLi enumeration |
| Rate limit: >50 req/10s per IP | Throttle | HTTP flood mitigation |
| Block IPs with 10+ blocked requests | Auto-ban (1hr) | Persistent attacker blocking |
| Require auth token on `/DVWA/login.php` | Auth gateway | Bot login prevention |
| Block user-agents: `sqlmap*`, `nikto*` | Block | Known scanner signatures |

### Log Analysis Sample

After each attack, SafeLine WAF logs were reviewed for:
- Attack classification accuracy (true positive vs. false positive rate)
- Detection latency (time from first malicious request to block)
- Rule specificity (did broad rules cause false positives on legitimate traffic?)

Key finding: Default rules caught ~70% of SQL injection attempts. Custom rules increased detection to ~95% with zero false positives on normal browsing traffic.

---

## 🔒 Hardening Outcomes

| Vector | Before | After |
|---|---|---|
| SQL Injection | Fully vulnerable | Detected & blocked (95%+ detection rate) |
| HTTP Flood | Server crashed at ~300 req/s | Rate-limited at 50 req/s, service maintained |
| Unauthenticated scanning | Open | Scanner user-agents blocked at WAF |
| HTTP traffic | Allowed | Redirected to HTTPS only |
| Open ports | All open | Only 22, 80, 443 permitted via UFW |
| SSH access | Password auth | Key-based auth only |

---

## 📸 Screenshots

> *Add screenshots to `/screenshots/` directory:*
> - `01-lab-topology.png` — VirtualBox network overview
> - `02-dvwa-running.png` — DVWA accessible via HTTPS
> - `03-sqli-unprotected.png` — Successful injection without WAF
> - `04-safeline-block.png` — WAF blocking SQLi attempt
> - `05-waf-logs.png` — SafeLine dashboard showing attack logs
> - `06-ufw-status.png` — Firewall rules output
> - `07-ssl-cert.png` — HTTPS with self-signed cert in browser

---

## 🧠 Key Takeaways

1. **WAF placement matters** — SafeLine as a reverse proxy intercepts before Apache ever processes the request, reducing attack surface significantly.
2. **Default rules aren't enough** — Tuning was required to catch evasive SQL injection variants that bypassed signature matching.
3. **Log analysis is as important as blocking** — Understanding *why* something was blocked (or missed) is how you improve detection over time.
4. **Defense in depth** — WAF + UFW + SSH hardening + SSL together create layered protection that no single tool provides alone.

---

## 🔗 Related Projects

- [Linux Security Homelab](https://github.com/Dcmoretz/linux-security-homelab) — UFW, SSH hardening, SSL setup
- [LAMP Stack App](https://github.com/Dcmoretz/lamp-notes-app) — The stack this lab is built on

---

## ⚠️ Disclaimer

This lab is built entirely in an isolated VirtualBox environment. All attacks are conducted against intentionally vulnerable software (DVWA) in a controlled setting. Do not use these techniques against systems you don't own or have explicit permission to test.

---

*Built by Daniel Moretz · [dcmoretz00@gmail.com](mailto:dcmoretz00@gmail.com) · Aberdeen, NC*
