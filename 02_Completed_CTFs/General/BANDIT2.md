---
title: "{{title}}"
ctf: "CTF Name"
category: "[[General]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
host_port: "nc host port"
tags:
  - ctf
  - writeup
  - general
date: "{{date}}"
---

# {{title}}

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

##  Solution Path

### Step 1: Analysis
*Detail what you observed and what led to the solution. Use screenshots or code blocks.*

```bash
#same with bandit1 but in this challenge, the file name have spaces, thus u need to make some changes in your command

bandit2@bandit:~$ cat ./'--spaces in this filename--'    
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```
---

##  Flag
```txt
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
