---
title: "Piece by Piece"
ctf: "picoCTF"
category: "[[General]]"
points: 50
difficulty: "Easy"
status: "Solved/Unsolved"
host_port: "ssh ctf-player@dolphin-cove.picoctf.net -p 49402"
tags:
  - ctf
  - writeup
  - general
date: "2026-06-30"
---

# Piece by Piece

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Host/Port:** `=this.host_port`
> 
> *Provide a brief summary of the challenge description here.*

---

##  Initial Triage & Recon

### 1. Challenge Source / Attachments
- Attachment name: `[part_aa, part_ab, part_ac, part_ad, part_ae]`

### 2. Basic Findings
- After connecting in the server thru ssh, I used 'ls' command. 
```bash
> ls
instructions.txt part_aa part_ab part_ac part_ad part_ae

> cat instructions.txt #The text below is the output of the cat command

Hint:

- The flag is split into multiple parts as a zipped file.
- Use Linux commands to combine the parts into one file.
- The zip file is password protected. Use this "supersecret" password to extract the zip file.
- After unzipping, check the extracted text file for the flag.
```

---

##  Solution Path

### Step 1: Analysis

> [!info] Observations
> - After reading the hint given, it said that the files are scattered into different zip folders.
> - Unzipping one of them does not work, because they are scattered(duh).

### Step 2: Implementation
*I combined all the zip files. *

```bash
> cat part_aa part_ab part_ac part_ad part_ae > combined #after this command, the zip files are then combined into on zip file named 'combine'
> 
> unzip combined #after doing this and entering the right password, a 'flag.txt' file is unzipped.
> cat flag.txt

```

---

##  Flag
```txt
picoCTF{z1p_and_spl1t_f1l3s_4r3_fun_4e5c49a8}
```

---




