---
title: "{{title}}"
ctf: "CTF Name"
category: "[[Binary Exploitation]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
host_port: "nc host port"
vulnerability: "ROP/Ret2Win/Format String/Heap"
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
file {{title}}
# Arch: [e.g., x86-64, ARM]
# Linking: [e.g., Dynamically linked, Statically linked]
# Stripped: [Yes/No]
```

### 2. Mitigation Check (Checksec)
```text
    Arch:     amd64-64-little
    RELRO:    Full RELRO / Partial RELRO / No RELRO
    Stack:    Canary found / No canary found
    NX:       NX enabled / NX disabled
    PIE:      PIE enabled / No PIE (0x400000)
```

---

##  Code Auditing & Decompilation

### Key Functions
- `main()`: [Description]
- `vuln()`: [Description]
- `win()`: [Description, if any]

### Vulnerability Identified
> [!danger] Vulnerability details
> **Type:** [e.g., Buffer Overflow / Format String]
> **Location:** Line X of source code / Address `0x...`
> **Details:** Describe how the bug is triggered (e.g., unsafe `gets()` call, `printf(user_input)`).

---

##  Exploitation Strategy

### 1. Offset Calculation
- Instruction/method to find the RIP offset (e.g., `gdb-pwndbg` pattern create/offset):
```bash
# GDB pattern calculation
pwndbg> pattern create 100
pwndbg> pattern offset 0x...
```
- **Offset to RIP / EIP:** `[Offset]`

### 2. Payload Layout
- [ ] Leak libc address (if ASLR/PIE is enabled)
- [ ] Calculate libc base & resolve symbols (`system`, `/bin/sh`)
- [ ] Craft ROP chain (adjusting for stack alignment / 16-byte ret slide)
- [ ] Ret2libc / Shellcode injection / Heap exploit

---

##  Exploit Script (`solve.py`)

```python
#!/usr/bin/env python3
from pwn import *

# Context setup
elf = context.binary = ELF('./[binary_name]')
libc = ELF('./[libc_name]') # Update if libc is provided

# Execution configurations
def start(argv=[], *a, **kw):
    if args.GDB:
        return gdb.debug([elf.path] + argv, gdbscript=gdbscript, *a, **kw)
    elif args.REMOTE:
        return remote('[host]', 1337)
    else:
        return process([elf.path] + argv, *a, **kw)

gdbscript = '''
init-gef
b *main
continue
'''.format(**locals())

# =========================================================
#                         EXPLOIT
# =========================================================

io = start()

# 1. Leak Address
# io.recvuntil(b"...")

# 2. Craft Payload
# payload = flat({
#     offset: [ROP chain]
# })

# 3. Send Payload
# io.sendline(payload)

io.interactive()
```

---

##  Flag
```txt
FLAG{your_flag_here}
```

---

##  Key Learnings
- [ ] Technical concepts learned (e.g., stack alignment, heap layout, format string specifiers).
- [ ] Commands/Tools used:
  - `one_gadget [libc]`
  - `ropper --file [binary] --search "pop rdi"`
