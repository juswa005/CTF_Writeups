---
title: MY GIT
ctf: picoCTF
category: General
points: "50"
difficulty: Easy
status: Solved
tags:
  - ctf
  - writeup
  - general
date: 2026-06-30
---

# MY GIT

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> 
> *Provide a brief summary of the challenge description here.*

---

## 🔍 Initial Triage & Recon

### 1. Challenge Source / Attachments
- Link: [Challenge URL](https://learn.cylabacademy.org/library)
- Attachment name: `[filename]`

### 2. Basic Findings
- Running basic commands or initial observations:
```bash
# The repo only have 1 file, and its only the README
❯ ls
README.md

```

---

## 💡 Solution Path

### Step 1: Analysis
*Detail what you observed and what led to the solution. Use screenshots or code blocks.*

> [!info] Observations
> - After using 'cat' command to read the README.md, there is a clue inside.
```bash

❯ cat README.md

If you want the flag, make sure to push the flag!

Only flag.txt pushed by ```root:root@picoctf``` will be updated with the flag.

GOOD LUCK!
```

### Step 2: Implementation
> [!info] Observations
> - Knowing that only a specific username and email address can push to show the flag I did the command below.

```bash
❯ git commit --author="root <root@picoctf>" -m "ctf commit message"
```

---

## 🏁 Flag
```txt
picoCTF{1mp3rs0n4t4_g17_345y_06835333}
```

---

