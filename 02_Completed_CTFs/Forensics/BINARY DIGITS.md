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
❯ file digits.bin 
digits.bin: ASCII text, with very long lines (65536), with no line terminators
```
---

##  Exploitation Strategy

### 1. Offset Calculation
- Instruction/method to find the RIP offset (e.g., `gdb-pwndbg` pattern create/offset):
```text
I used cyberchef to find the flag inside this, first i used the "From Binary" and then the pen tool so that it reveals an image, the flag is then printed in the image.
```
---

##  Flag
```txt
picoCTF{h1dd3n_1n_th3_b1n4ry_67bd9b59}
```

---

##  Key Learnings
- [ ] Technical concepts learned (e.g., stack alignment, heap layout, format string specifiers).
- [ ] Commands/Tools used:
  - `one_gadget [libc]`
  - `ropper --file [binary] --search "pop rdi"`
