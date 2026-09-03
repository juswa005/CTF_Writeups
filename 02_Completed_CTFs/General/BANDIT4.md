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

### 1. Basic Findings
- Running basic commands or initial observations:
```bash
# the current files in the directory have many -file0* now the problem is, some of them cant be displayed using the cat command. 

bandit4@bandit:~/inhere$ ll
total 48
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file00
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file01
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file02
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file03
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file04
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file05
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file06
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file07
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file08
-rw-r----- 1 bandit5 bandit4   33 Jun 24 14:59 -file09
drwxr-xr-x 2 root    root    4096 Jun 24 14:59 ./
drwxr-xr-x 3 root    root    4096 Jun 24 14:59 ../
```

---

##  Solution Path

### Step 1: Analysis
*Detail what you observed and what led to the solution. Use screenshots or code blocks.*

```bash
#after some thorough investigation, in the challenge proper it says there to use the find command. thus, i filtered all the files in the directory using it and this is the output 

bandit4@bandit:~/inhere$ find . -type f -exec file {} + | grep 'text'
./-file09: Motorola S-Record; binary data in text format
./-file07: ASCII text

#we then know now that the ./-file07 have a "human readable" or ascii texts. we will then use the cat command in that specific file

bandit4@bandit:~/inhere$ cat ./-file07
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```
---

##  Flag
```txt
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
