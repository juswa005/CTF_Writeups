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
- **File Name:** `[filename]`
- **SHA256 Hash:** `[hash]`
- **File Type:** (Output of `file` command)

### 2. Quick Checks
```bash
~/Downloads 
❯ unzip unknown.zip 
Archive:  unknown.zip
  inflating: ukn_reality.jpg         
~/Downloads 
❯ l
.rw-r--r-- 878k amiel  7 Sep 23:33  cat.jpg
.rw-r--r-- 1.2M amiel  7 Sep 23:28  download.png
.rw-r--r-- 8.8k amiel  7 Sep 23:12 󰡯 file
.rw-r--r--  37k amiel  7 Sep 23:06 󱊧 file.hex
.rw-r--r-- 1.6M amiel  7 Sep 23:25  logs.txt
.rw-r--r--  796 amiel  7 Sep 23:40  red.png
.rw-r--r-- 2.3M amiel 12 Mar  2024  ukn_reality.jpg
.rw-r--r-- 2.3M amiel  7 Sep 23:53  unknown.zip
~/Downloads 
❯ exiftool ukn_reality.jpg 
ExifTool Version Number         : 13.59
File Name                       : ukn_reality.jpg
Directory                       : .
File Size                       : 2.3 MB
File Modification Date/Time     : 2024:03:12 08:05:51+08:00
File Access Date/Time           : 2024:03:12 08:05:51+08:00
File Inode Change Date/Time     : 2026:09:07 23:53:29+08:00
File Permissions                : -rw-r--r--
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.01
Resolution Unit                 : inches
X Resolution                    : 72
Y Resolution                    : 72
XMP Toolkit                     : Image::ExifTool 11.88
Attribution URL                 : cGljb0NURntNRTc0RDQ3QV9ISUREM05fM2I5MjA5YTJ9Cg==
Image Width                     : 4308
Image Height                    : 2875
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 4308x2875
Megapixels                      : 12.4
~/Downloads 
❯ echo "cGljb0NURntNRTc0RDQ3QV9ISUREM05fM2I5MjA5YTJ9Cg==" | base64 -d
```

---

##  Flag
```txt
picoCTF{ME74D47A_HIDD3N_3b9209a2}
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
