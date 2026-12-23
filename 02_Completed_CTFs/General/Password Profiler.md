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
- The challenge gave me 3 files, userinfo.txt checkpassword.py and hash.txt

### Step 2: Implementation
*Details of your solution (e.g., scripting, manual input).*

```bash
#I used a CUPP generator from the internet
cupp on  master via 🐍 v3.14.7 took 7m58s 
❯ python3 cupp.py -i

# I used the -i option so that i will be the one to input the infos from the userinfo.txt

#After generating, it says that 
> Hyperspeed Print? (Y/n) : Y
[+] Now load your pistolero with alice.txt and shoot! Good luck!

#After that I modified the checkpassword.py to change the file to use the alice.txt it generated

>python3 check_password.py 
Password found: picoCTF{Aj_15901990}
```

---

##  Flag
```txt
picoCTF{Aj_15901990}
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
