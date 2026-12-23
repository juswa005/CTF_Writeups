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

> [!info] Observations
> - its a zip file, common sense HAHA so i guess unzip it first?

### Step 2: Implementation
*Details of your solution (e.g., scripting, manual input).*

```bash
[amiel@kali-ctf Downloads]> strings big-zip-files/ | grep -r "picoCTF"
strings: Warning: 'big-zip-files/' is a directory
big-zip-files/folder_pmbymkjcya/folder_cawigcwvgv/folder_ltdayfmktr/folder_fnpfclfyee/whzxrpivpqld.txt:information on the record will last a billion years. Genes and brains and books encode picoCTF{gr3p_15_m4g1c_ef8790dc}
grep: disko-1.dd: binary file matches
```

---

##  Flag
```txt
picoCTF{gr3p_15_m4g1c_ef8790dc}
```

---

##  Key Learnings & Takeaways
- [ ] What did I learn from this challenge?
- [ ] Are there specific tools/commands to remember?
  - `tool --flag` (brief description of command)
