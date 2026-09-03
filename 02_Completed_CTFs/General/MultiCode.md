---
title: "MultiCode"
ctf: "picoCTF"
category: "[[General]]"
points: 200
difficulty: "Easy"
status: "Solved"
tags:
  - ctf
  - writeup
  - general
date: "2026-06-30"
---

# MultiCode

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> 
> *Provide a brief summary of the challenge description here.*

---

##  Initial Triage & Recon

### 1. Challenge Source / Attachments
- Attachment name: `[message.txt]`

### 2. Basic Findings
- Since the given file is only a txt file, I opened it using my terminal with the 'cat' command.
```bash
cat message.txt
```

---

##  Solution Path

### Step 1: Analysis

> [!info] Observations
> - After analyzing the output of the file, I'm pretty sure it was a message that is encrypted in base64 because of the equal sign at the end. 

### Step 2: Implementation


```text
I used cyberchef to decrypt the layered encryption following this order:

- base64
- hex
- url
- rot13
```

---

##  Flag
```txt
picoCTF{nested_enc0ding_ffbbbf57}
```

---
