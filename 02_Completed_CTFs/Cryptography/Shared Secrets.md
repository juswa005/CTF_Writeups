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
- The challenge gave me 2 files, now the files it gave are encryption.py and message.txt, in the encryption.py, i think it gave that so that i can decrypt it somehow, but yeah, since i dont know how things work, i tried to use cyberchef to decrypt the "enc" in the message.txt and boom it gave the flag right away, i just used the magic tool and XOR bruteforce
- ![[Shared Secrets.png]]


---

##  Flag
```txt
picoCTF{dh_s3cr3t_97db8f37}
```

---

##  Key Learnings & Tools
- [ ] Cryptographic concepts or attacks learned.
- [ ] Tools & Libraries used:
  - [PyCryptodome](https://pycryptodome.readthedocs.io/)
  - [SageMath](https://www.sagemath.org/)
  - [Factordb](https://factordb.com/)
  - [dcode.fr](https://www.dcode.fr/)
