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
- **File Name:** `[file]`
- **File Type:** (Output of `file` command)

### 2. Quick Checks
```bash
❯ file file
file: JPEG image data, JFIF standard 1.01, aspect ratio, density 1x1, segment length 16, baseline, precision 8, 800x500, components 3

```

---

##  In-Depth Investigation

### Category-Specific Analysis

#### Inspection using GHEX
```text
after inspecting the file using ghex tool, it seems like it is in JFIF file format and there are some trash in the header.
```

---

##  Solution Steps
1. **Step 1:** at first i tried changing the whole file header into the JPEG format but no luck in there.
2. **Step 2:** I then search for the magic bytes of JFIF file, and boom all of a sudden the file is fixed and in the image there is a flag.

## Alternative solution using hexedit
```bash
[amiel@kali-ctf Downloads]> mv file file.jfif #rename it first to the proper format
[amiel@kali-ctf Downloads]> hexedit file.jfif #use this to edit the header, after that click F2 to save and ctrl + x top save and exit
```
---

##  Flag
```txt
picoCTF{r3st0r1ng_th3_by73s_efd8c6c0}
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
