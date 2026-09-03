---
title: "{{title}}"
ctf: "CTF Name"
category: "[[Web Exploitation]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
target_url: "http://example.com"
vulnerability: "SQLi/XSS/SSRF/LFI/JWT/SSTI"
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

##  Reconnaissance & Tech Stack

### 1. Technology Stack
- **Frontend:** [e.g., React, Vue, Vanilla HTML/JS]
- **Backend:** [e.g., Node.js (Express), Python (Flask/Django), PHP, Go]
- **Database:** [e.g., SQLite, PostgreSQL, MongoDB, MySQL]
- **Web Server/Proxy:** [e.g., Nginx, Apache, Caddy]

### 2. Information Gathering
- **Directory Brute-forcing (`ffuf` / `gobuster`):**
```bash
ffuf -u http://[target]/FUZZ -w /path/to/wordlist -mc 200,301,302
```
- **Interesting files / endpoints discovered:**
  - `/robots.txt`
  - `/.git/` (Git repository leak)
  - `/debug`

---

##  Code Review & Vulnerability Analysis

> [!info] Code Snippet
> Paste the vulnerable part of the source code (if source is provided).

```javascript
// Example vulnerable Node.js / PHP / Python snippet
```

### Exploit Concept
- **Vulnerability Type:** [Name of vulnerability]
- **Mechanism:** Explain how the input is handled unsafely (e.g., lack of sanitization, `eval()`, direct string concatenation in SQL query).

---

##  Exploitation

### Step 1: Crafting the Payload
- Explain the payload formulation:
  - **Payload:** `your_payload_here`
  - **Reasoning:** Why this payload bypasses the filters/WAF or triggers the exploit.

### Step 2: Running the Exploit
- Manual HTTP request (via Burp Suite or `curl`):
```http
POST /api/endpoint HTTP/1.1
Host: target.com
Content-Type: application/json

{
  "parameter": "PAYLOAD_HERE"
}
```

- **Automation Script:**
```python
import requests

url = "http://target.com/api/endpoint"
payload = {"parameter": "PAYLOAD"}
r = requests.post(url, json=payload)
print(r.text)
```

---

##  Flag
```txt
FLAG{your_flag_here}
```

---

##  Remediation
- How to fix the vulnerability (e.g., use parameterized queries, sanitize inputs, use secure libraries):
```javascript
// Secure Code Example
```

---

##  Key Learnings & Tools
- [ ] Vulnerability behavior or bypass techniques discovered.
- [ ] Tools used:
  - [Burp Suite](https://portswigger.net/burp)
  - [CyberChef](https://gchq.github.io/CyberChef/)
  - [ffuf / gobuster](https://github.com/ffuf/ffuf)
  - [sqlmap](https://github.com/sqlmapproject/sqlmap)
