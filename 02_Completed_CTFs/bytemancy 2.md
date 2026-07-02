---
title: "bytemancy 2"
ctf: "picoCTF"
category: "General"
points: 
difficulty: "Easy"
status: "Solved"
host_port: "nc lonely-island.picoctf.net 55082"
tags:
  - ctf
  - writeup
  - general
date: "2026-07-01"
---

# bytemancy 2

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
- After inspecting the file, it says it needs a \xff\xff\xff input.
```python
> cat app.py 
import sys

while(True):
  try:
    print('⊹──────[ BYTEMANCY-2 ]──────⊹')
    print("☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐")
    print()
    print('Send me the HEX BYTE 0xFF 3 times, side-by-side, no space.')
    print()
    print("☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐")
    print('⊹─────────────⟡─────────────⊹')
    print('==> ', end='', flush=True)
    user_input = sys.stdin.buffer.readline().rstrip(b"\n")
    if user_input == b"\xff\xff\xff":
      print(open("./flag.txt", "r").read())
      break
    else:
      print("That wasn't it. I got: " + str(user_input))
      print()
      print()
      print()
  except Exception as e:
    print(e)
    break
```

---

## 💡 Solution Path

### Step 1: Analysis

> [!info] Observations
> - After trying to convert xff into many format I still havent gotten the flag

### Step 2: Implementation
*I opted to use a script to directly insert the needed value into the server lol.*

```bash
> python3 -c 'import sys; sys.stdout.buffer.write(b"\xff\xff\xff\n")' | nc <host> <port>
```

---

## 🏁 Flag
```txt
picoCTF{3ff5_4_d4yz_fa2f490f}
```

---