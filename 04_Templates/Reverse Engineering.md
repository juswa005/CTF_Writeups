---
title: "{{title}}"
ctf: "CTF Name"
category: "Reverse Engineering"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
language: "C/C++/Go/Rust/.NET/Java/APK"
vulnerability: "Custom XOR/VM-Obfuscation/Anti-Debugging"
tags:
  - ctf
  - writeup
  - rev
  - reverse-engineering
date: "{{date}}"
---

# {{title}}

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Language/Platform:** `=this.language`
> **Vulnerability/Theme:** `=this.vulnerability`
> 
> *Brief description of the challenge.*

---

## 🔍 Initial Inspection

### 1. File Properties
```bash
file [filename]
# Arch / Target: [e.g., x86_64 PE/ELF, Java class, .NET assembly]
# Stripped: [Yes/No]
# Packing/Obfuscation: [None / UPX / ConfuserEx / custom]
```

### 2. High-Level Recon
- **Important Strings:** Run `strings` or look at Ghidra / IDA string window.
- **Imports / APIs:** Highlight key API calls (e.g., `IsDebuggerPresent`, crypt APIs).

---

## 🧠 Static Analysis

### Program Workflow
- **Entry Point:** Describe entry point behaviors.
- **Main Logic:** Describe how the binary processes input and generates output.

> [!info] Algorithm / Logic Walkthrough
> Describe key cryptographic or logical loops (e.g., Custom XOR block cipher, RC4 initialization, matrix multiplication).

```c
// Paste pseudocode or decompiled snippets (Ghidra/IDA/ILSpy/dnSpy) here
```

---

## ⚙️ Dynamic Analysis & Debugging
*Describe dynamic investigations (e.g., GDB, x64dbg, Frida, IDA Debugger).*

- **Breakpoints set at:**
  - `0x...` (Verification loop check)
- **Observed Behavior:**
  - When inputting `AAAA`, memory location `0x...` holds value `0x...`.
- **Anti-Debugging bypassed via:**
  - [e.g., Patching the jumps, setting GDB flags, dynamic patching via ScyllaHide]

---

## 🐍 Solver Script

> [!tip] Solution Strategy
> - [ ] Reverse the key operations mathematically
> - [ ] Use **Z3 Theorem Prover** for SAT constraint solving
> - [ ] Bruteforce the keyspace (if small)
> - [ ] Emulate code execution using **Triton** or **Unicorn** or **Angr**

```python
# Insert your decryption script / Z3 solver code here
from z3 import *

# s = Solver()
# ...
```

---

## 🏁 Flag
```txt
FLAG{your_flag_here}
```

---

## 🧠 Key Learnings & Tools
- [ ] New reversing tricks or obfuscation techniques bypassed.
- [ ] Tools used:
  - [Ghidra](https://github.com/NationalSecurityAgency/ghidra) / [IDA Pro](https://hex-rays.com/)
  - [dnSpy](https://github.com/dnSpy/dnSpy) (for .NET)
  - [Z3 API](https://github.com/Z3Prover/z3)
  - [Angr](https://angr.io/)
