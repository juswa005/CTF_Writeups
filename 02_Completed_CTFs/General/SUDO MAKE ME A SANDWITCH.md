---
title: "SUDO MAKE ME A SANDWITCH"
ctf: "picoCTF"
category: "[[General]]"
points: 50
difficulty: "Easy"
status: "Solved"
host_port: "ssh -p 57103 ctf-player@green-hill.picoctf.net"
tags:
  - ctf
  - writeup
  - general
date: "2026-06-30"
---

# SUDO MAKE ME A SANDWITCH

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
- Link: [Challenge URL](http://example.com)
- Attachment name: `[filename]`

### 2. Basic Findings
- After connecting thru ssh there is a flag.txt in the home directory
```bash
> ls
flag.txt
```

---

##  Solution Path

### Step 1: Analysis
> [!info] Observations
> - Using the cat command gives an error because the current user does not have permission to use that command.
> - Using sudo command also does not allow the user since it does not have permission to access /bin/sudo

### Step 2: Implementation
*Observing these facts I now tried to know what commands or privileges  have using the uname command.*

```bash
> export TERM=xterm-256color #this just means to use the colors of my terminal since xterm-kitty itself is not supported
> sudo -l #this then shows the privileges I have
> Matching Defaults entries for ctf-player on challenge:
    env_reset, mail_badpass,
    secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin

User ctf-player may run the following commands on challenge:
    (ALL) NOPASSWD: /bin/emacs


```
### Step 2: Attack
*After knowing the apps my user can use, there is a suspicious emacs in there.*

```bash
> sudo /bin/emacs flag.txt #I tried this since i cant use emacs without sudo
> 
> picoCTF{ju57_5ud0_17_f6cc9dec}
```
---

##  Flag
```txt
picoCTF{ju57_5ud0_17_f6cc9dec}
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
