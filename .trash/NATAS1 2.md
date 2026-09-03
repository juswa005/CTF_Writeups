--
title: "{{title}}"
ctf: overthewire
category: "[[04_Templates/Web Exploitation]]"
points:
difficulty: Easy
status: Solved
target_url: http://natas1.natas.labs.overthewire.org
vulnerability: SQLi/XSS/SSRF/LFI/JWT/SSTI
tags:
  - ctf
  - writeup
  - web
  - web-exploitation
date: "{{date}}"
---

# {{title}}

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Target Link:** `=this.target_url`
> **Vulnerability/Theme:** `=this.vulnerability`
> 
> *Brief description of the challenge.*

---

## 🛠️ Reconnaissance & Tech Stack

### 1. Technology Stack
- **Frontend:** [e.g., React, Vue, Vanilla HTML/JS]
- **Backend:** [e.g., Node.js (Express), Python (Flask/Django), PHP, Go]
- **Database:** [e.g., SQLite, PostgreSQL, MongoDB, MySQL]
- **Web Server/Proxy:** [e.g., Nginx, Apache, Caddy]


---

## 🚀 Exploitation

### Step 1: Crafting the Payload
- Explain the payload formulation:
  - **Reasoning:** its not a vulnerability, its just like natas0 but right clicking the website does not work. thus, we use f12 to inspect the website

---

## 🏁 Flag
```txt
vsDOxoXyq3wckCP1ZmTZ71ngIA606odB
```

---

## 🧠 Key Learnings & Tools
- [ ] Vulnerability behavior or bypass techniques discovered.
- [ ] Tools used:
  - [Burp Suite](https://portswigger.net/burp)
  - [CyberChef](https://gchq.github.io/CyberChef/)
  - [ffuf / gobuster](https://github.com/ffuf/ffuf)
  - [sqlmap](https://github.com/sqlmapproject/sqlmap)
