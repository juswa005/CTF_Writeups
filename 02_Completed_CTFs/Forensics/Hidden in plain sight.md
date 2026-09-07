---
title: "{{title}}"
ctf: "CTF Name"
category: "[[Forensics]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved"
tags:
  - ctf
  - writeup
  - pwn
  - binary-exploitation
date: "{{date}}"
---

# {{title}}

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Host/Port:** `=this.host_port`
> **Vulnerability/Theme:** `=this.vulnerability`
> 
> *Brief description of the challenge.*

---

##  Binary Analysis (Checksec & File Info)

### 1. File Type & Architecture
```bash
❯ file img.jpg 
img.jpg: JPEG image data, JFIF standard 1.01, aspect ratio, density 1x1, segment length 16, comment: "c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9", baseline, precision 8, 640x640, components 3
```
---

##  Exploitation Strategy

### 1. Offset Calculation
- Instruction/method to find the RIP offset (e.g., `gdb-pwndbg` pattern create/offset):
```text
After knowing the file type, there is a comment in there that i then decoded using cyberchef

c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9 this means steghide:cEF6endvcmQ=

since the text besife the steghide looks like a base64 because of that equal sign in there, i tried to use cyberchef again and it is indeed another encryption

what is written is "pAzzword" I assume that this is the password when trying to extract a data from steghide. 

we clearly can see that it needs to use the steghide command.
```


### 2. Payload Layout

---

##  Exploit Script (`solve.py`)
```bash
❯ steghide extract -sf img.jpg
Enter passphrase: 
wrote extracted data to "flag.txt".

❯ cat flag.txt 
picoCTF{h1dd3n_1n_1m4g3_1c55ccd0}

```
---

##  Flag
```txt
picoCTF{h1dd3n_1n_1m4g3_1c55ccd0}
```

---

##  Key Learnings
- [ ] Technical concepts learned (e.g., stack alignment, heap layout, format string specifiers).
- [ ] Commands/Tools used:
  - `one_gadget [libc]`
  - `ropper --file [binary] --search "pop rdi"`
