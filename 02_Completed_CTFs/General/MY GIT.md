---
title: MY GIT
ctf: picoCTF
category: "[[General]]"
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

##  Initial Triage & Recon

### 1. Challenge Source / Attachments
- Link: [Challenge URL](https://learn.cylabacademy.org/library)
- Attachment name: `[filename]`

### 2. Basic Findings
- Running basic commands or initial observations:
```bash
# The repo only have 1 file, and its only the README
 ls
README.md

```

---

##  Solution Path

### Step 1: Analysis
*Detail what you observed and what led to the solution. Use screenshots or code blocks.*

> [!info] Observations
> - After using 'cat' command to read the README.md, there is a clue inside.
```bash

 cat README.md

If you want the flag, make sure to push the flag!

Only flag.txt pushed by ```root:root@picoctf``` will be updated with the flag.

GOOD LUCK!
```

### Step 2: Implementation
> [!info] Observations
> - Knowing that only a specific username and email address can push to show the flag I did the command below.
> - 

```bash
> touch flag.txt
> git add .
> 
> git commit --author="root <root@picoctf>" -m "ctf commit message"
> git push
```

```bash
challenge on  master [⇡] 
❯ git push
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
git@foggy-cliff.picoctf.net's password: 
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 292 bytes | 292.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Author matched and flag.txt found in commit...
remote: Congratulations! You have successfully impersonated the root user
remote: Here's your flag: picoCTF{1mp3rs0n4t4_g17_345y_06835333}
To ssh://foggy-cliff.picoctf.net:56316/git/challenge.git
   293d811..4a8d0fd  master -> master
```

---

##  Flag
```txt
picoCTF{1mp3rs0n4t4_g17_345y_06835333}
```

---

