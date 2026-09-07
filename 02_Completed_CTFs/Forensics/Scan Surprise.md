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

```bash 
~/Downloads 
❯ unzip challenge.zip 
Archive:  challenge.zip
   creating: home/ctf-player/drop-in/
 extracting: home/ctf-player/drop-in/flag.png  
~/Downloads 
❯ l
.rw-r--r-- 878k amiel  7 Sep 23:33  cat.jpg
.rw-r--r--  736 amiel  8 Sep 00:08  challenge.zip
.rw-r--r-- 1.2M amiel  7 Sep 23:28  download.png
.rw-r--r-- 8.8k amiel  7 Sep 23:12 󰡯 file
.rw-r--r--  37k amiel  7 Sep 23:06 󱊧 file.hex
.rw-r--r-- 3.4k amiel  8 Sep 00:01  flag2of2-final.pdf
.rw-r--r-- 2.3M amiel  7 Sep 23:55  garden.jpg
drwxr-xr-x    - amiel  8 Sep 00:08 󱂵 home
.rw-r--r-- 1.6M amiel  7 Sep 23:25  logs.txt
.rw-r--r--  796 amiel  7 Sep 23:40  red.png
.rw-r--r-- 2.3M amiel 12 Mar  2024  ukn_reality.jpg
.rw-r--r-- 2.3M amiel  7 Sep 23:53  unknown.zip
~/Downloads 
❯ cd home
~/Downloads/home 
❯ l
drwxr-xr-x - amiel  8 Sep 00:08  ctf-player
~/Downloads/home 
❯ cd ctf-player/
Downloads/home/ctf-player 
❯ l
drwxr-xr-x - amiel 12 Mar  2024  drop-in
Downloads/home/ctf-player 
❯ cd drop-in/
home/ctf-player/drop-in 
❯ l
.rw-r--r-- 346 amiel 12 Mar  2024  flag.png
home/ctf-player/drop-in 
❯ exiftool flag.png 
ExifTool Version Number         : 13.59
File Name                       : flag.png
Directory                       : .
File Size                       : 346 bytes
File Modification Date/Time     : 2024:03:12 08:10:59+08:00
File Access Date/Time           : 2024:03:12 08:10:59+08:00
File Inode Change Date/Time     : 2026:09:08 00:08:21+08:00
File Permissions                : -rw-r--r--
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 99
Image Height                    : 99
Bit Depth                       : 1
Color Type                      : Palette
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
Palette                         : (Binary data 6 bytes, use -b option to extract)
Transparency                    : 255 255
Pixels Per Unit X               : 2834
Pixels Per Unit Y               : 2834
Pixel Units                     : meters
Image Size                      : 99x99
Megapixels                      : 0.010
home/ctf-player/drop-in 
❯ feh flag.png 
```

##  Solution Steps
1. **Step 1:** basically the flag is hidden inside a qr, i used an online qr scanner to find it.

---

##  Flag
```txt
picoCTF{p33k_@_b00_7843f77c}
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
