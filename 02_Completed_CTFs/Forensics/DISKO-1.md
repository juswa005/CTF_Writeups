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
- **File Name:** `[disko-1.dd.gz]`
---

##  Solution Steps
1. **Step 1:** Describe how the clue was discovered.
```bash
[amiel@kali-ctf Downloads]> file disko-1.dd 
disko-1.dd: DOS/MBR boot sector, code offset 0x58+2, OEM-ID "mkfs.fat", Media descriptor 0xf8, sectors/track 32, heads 8, sectors 102400 (volumes > 32 MB), FAT (32 bit), sectors/FAT 788, serial number 0x241a4420, unlabeled

```

2. **Step 2:** Clearly, the file is a disk image, we can use strings for this case
```bash 
[amiel@kali-ctf Downloads]> strings disko-1.dd | grep "picoCTF"
picoCTF{1t5_ju5t_4_5tr1n9_be6031da}
```

---

##  Flag
```txt
picoCTF{1t5_ju5t_4_5tr1n9_be6031da}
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
