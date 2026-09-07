---
title: "{{title}}"
ctf: "CTF Name"
category: "[[Forensics]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
artifact_type: "PCAP/Memory/Disk/Stego/Logs"
tags:
  - ctf
  - writeup
  - forensics
date: "{{date}}"
---

# {{title}}

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Artifact Type:** `=this.artifact_type`
> 
> *Brief description of the challenge.*

---

##  Initial Triage & Metadata

### 1. File Details
- **File Name:** `[garden.jpg]`
- **SHA256 Hash:** `[hash]`
- **File Type:** (Output of `file` command)

### 2. Quick Checks
```bash
❯ strings garden.jpg | grep "picoCTF"
Here is a flag: picoCTF{more_than_m33ts_the_3y398ee229a}
```

---

##  Solution Steps
1. **Step 1:** i am supposed to use a hexeditor to solve this but strings command works just fine so yeah.

---

##  Flag
```txt
picoCTF{more_than_m33ts_the_3y398ee229a}
```

---

##  Key Learnings & Tools
- [ ] What metadata field or artifact behavior did I learn?
- [ ] Tools used:
  - [Volatility 3](https://github.com/volatilityfoundation/volatility3)
  - [Wireshark](https://www.wireshark.org/)
  - [zsteg](https://github.com/zed-0xff/zsteg)
  - [CyberChef](https://gchq.github.io/CyberChef/)
  - [Autopsy](https://www.autopsy.com/)
