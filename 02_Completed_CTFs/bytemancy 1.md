---
title: bytemancy 1
ctf: picoCTF
category: General
points: "100"
difficulty: Easy
status: Solved
host_port: nc foggy-cliff.picoctf.net 64239
tags:
  - ctf
  - writeup
  - general
date: 2026-06-30
---

# bytemancy 1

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

## 🔍 Initial Triage & Recon

### 1. Challenge Source / Attachments
- Attachment name: `[app.py]`

### 2. Basic Findings
- Running basic commands or initial observations:
```bash
# After checking the files content using the comman below
cat app.py
```


## 💡 Solution Path

### Step 1: Analysis
*Detail what you observed and what led to the solution. Use screenshots or code blocks.*

> [!info] Observations
> - In the python file there is a 'if' condition
> - There is a condition wherein if the users answer is equal to "\x65"*1751, the answer will be revealed. 

### Step 2: Implementation
*After doing some internet searching, I find out the "\x65" is equivalent to the letter "e" thus I used the command below to get 1751 letter "e"*

```python
python3 -c 'print("e"*1751)'
```

### Step 3: Connect to the netcat link
*In the netcat link, it is asking for the ASCII DECIMAL 101 1751 times*
```python
⊹──────[ BYTEMANCY-1 ]──────⊹
☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐

Send me ASCII DECIMAL 101 1751 times, side-by-side, no space.

☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐
⊹─────────────⟡─────────────⊹
==> (input here)
```

---

## 🏁 Flag
```txt
picoCTF{h0w_m4ny_e's???_0c1ad83a}
```

---
