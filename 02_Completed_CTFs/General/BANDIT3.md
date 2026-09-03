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
#the usual linux basics but this time the file is located somewhere inside a folder and is hidden using three dots

bandit3@bandit:~$ ls
inhere
bandit3@bandit:~$ cd inhere
bandit3@bandit:~/inhere$ ls
bandit3@bandit:~/inhere$ ll
total 12
drwxr-xr-x 2 root    root    4096 Jun 24 14:59 ./
drwxr-xr-x 3 root    root    4096 Jun 24 14:59 ../
-rw-r----- 1 bandit4 bandit3   33 Jun 24 14:59 ...Hiding-From-You
bandit3@bandit:~/inhere$ cat ./...Hiding-From-You 
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```
---

##  Flag
```txt
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
