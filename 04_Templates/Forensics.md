---
title: "{{title}}"
ctf: "CTF Name"
category: "Forensics"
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

## 🔍 Initial Triage & Metadata

### 1. File Details
- **File Name:** `[filename]`
- **SHA256 Hash:** `[hash]`
- **File Type:** (Output of `file` command)

### 2. Quick Checks
```bash
# Check EXIF Metadata
exiftool [filename]

# Carve embedded files
binwalk -e [filename]

# Check strings for obvious flags
strings [filename] | grep -iE "flag|ctf"
```

---

## 🔬 In-Depth Investigation

### Category-Specific Analysis

#### Option A: Network Capture (PCAP)
- **Protocol Hierarchy:** Describe protocols present (HTTP, DNS, SMB, TCP, UDP).
- **Wireshark Filters used:**
  - `http.request.method == "POST"`
  - `dns.flags.response == 0`
- **Objects Extracted:** (File -> Export Objects -> HTTP/SMB/TFTP)

#### Option B: Memory Forensics (Volatility)
- Identify OS profile/symbol table:
```bash
vol -f memory.raw windows.info
```
- List running processes:
```bash
vol -f memory.raw windows.pslist
```
- Other plugins used (e.g., `windows.filescan`, `windows.cmdline`, `windows.dumpfiles`).

#### Option C: Steganography (Images/Audio)
- Hidden data checks:
```bash
# LSB analysis
zsteg -a [image.png]
# Password protected stego
steghide extract -sf [image.jpg]
# Color plane analysis
# (Describe Stegsolve / CyberChef bit plane results)
```

#### Option D: Disk & Log Analysis
- Mount instructions: `mount -o loop,ro ...`
- Key registry keys or Event Logs (.evtx) parsed.

---

## 💡 Solution Steps
1. **Step 1:** Describe how the clue was discovered.
2. **Step 2:** Describe how the artifact was extracted/decrypted.
3. **Step 3:** Show the final command/script used.

---

## 🏁 Flag
```txt
FLAG{your_flag_here}
```

---

## 🧠 Key Learnings & Tools
- [ ] What metadata field or artifact behavior did I learn?
- [ ] Tools used:
  - [Volatility 3](https://github.com/volatilityfoundation/volatility3)
  - [Wireshark](https://www.wireshark.org/)
  - [zsteg](https://github.com/zed-0xff/zsteg)
  - [CyberChef](https://gchq.github.io/CyberChef/)
  - [Autopsy](https://www.autopsy.com/)
