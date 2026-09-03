---
title: "bytemancy 0"
ctf: "picoCTF"
category: "[[General]]"
points: 50
difficulty: "Easy"
status: "Solved"
host_port: "nc candy-mountain.picoctf.net 59693"
tags:
  - ctf
  - writeup
  - general
date: "2026-06-30"
---

# bytemancy 0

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
- Attachment name: `[app.py]`

### 2. Basic Findings
- Running basic commands or initial observations:
```bash
cat app.py
```

---

##  Solution Path

### Step 1: Analysis

> [!info] Observations
> - The challenge gave me a downloadable python file, after inspecting the python file it have a conditional statement asking for an answer from the user. 

### Step 2: Implementation
The conditional statement asks the user for something about "\x65\x65\x65", now the value of "\x65" is the letter "e", thus the answer is just 3 letter "e".

```python
python -c "print('\x65'*3)"
```

---

##  Flag
```txt
picoCTF{pr1n74813_ch4r5_62006ed0}
```

---

