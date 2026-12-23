---
title: "{{title}}"
ctf: "CTF Name"
category: "[[Cryptography]]"
points: 
difficulty: "Easy/Medium/Hard"
status: "Solved/Unsolved"
cipher: "RSA/AES-CBC/ECC/Custom"
vulnerability: "Weak Modulus/Padding Oracle/Key Reuse"
tags:
  - ctf
  - writeup
  - crypto
  - cryptography
date: "{{date}}"
---

# {{title}}

> [!summary] Challenge Description
> **CTF:** `=this.ctf`
> **Category:** `=this.category`
> **Points:** `=this.points`
> **Difficulty:** `=this.difficulty`
> **Status:** `=this.status`
> **Cipher/Cryptosystem:** `=this.cipher`
> **Vulnerability/Theme:** `=this.vulnerability`
> 
> *Brief description of the challenge.*

---

##  Mathematical Analysis & Vulnerability
### Analysis
- The challenge gave me a file that is said to be encrypted using vigenere and the password is CYLAB
![[Vigenere.png]]
---

##  Flag
```txt
picoCTF{D0NT_US3_V1G3N3R3_C1PH3R_ae82272q}
```

---

##  Key Learnings & Tools
- [ ] Cryptographic concepts or attacks learned.
- [ ] Tools & Libraries used:
  - [PyCryptodome](https://pycryptodome.readthedocs.io/)
  - [SageMath](https://www.sagemath.org/)
  - [Factordb](https://factordb.com/)
  - [dcode.fr](https://www.dcode.fr/)
