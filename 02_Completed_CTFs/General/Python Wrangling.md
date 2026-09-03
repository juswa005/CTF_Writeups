---
title: "Python Wrangling"
ctf: "picoCTF"
category: "[[General]]"
points: 
difficulty: "Easy"
status: "Solved"
tags:
  - ctf
  - writeup
  - general
date: "2026-07-01"
---

# Python Wrangling

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Host/Port:** `=this.host_port`
> 
> *Provide a brief summary of the challenge description here.*

---

##  Initial Triage & Recon

### 1. Challenge Source / Attachments
- Attachment name: `[ende.py, flag.txt.en, password.txt]`

### 2. Basic Findings
- After running the python file included it says it needs the -e or -d Im guessing thats encrypt and decrypt? 
```bash
> python ende.py
Usage: ende.py (-e/-d) [file]
```

---

##  Solution Path

### Step 1: Analysis

> [!info] Observations
> - After opening the code using the cat command, it says to run the code "python -d [filename]"

### Step 2: Implementation
*After knowing that I need to run the python script like that, I immediately got the flag.*

```python
> python ende.py -d flag.txt.en
Please enter the password:720b6ad346f84cd483c60c7464dd95d4
```

---

##  Flag
```txt
picoCTF{4p0110_1n_7h3_h0us3_9c5f9bcf}
```

---