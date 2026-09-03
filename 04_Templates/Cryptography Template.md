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

### Given Parameters
- $N$ (Modulus) = `value`
- $e$ (Public Exponent) = `value`
- $c$ (Ciphertext) = `value`
- Other parameters (e.g., $g$, $p$, $y$, $IV$, ciphertext tag, etc.)

### Vulnerability / Mathematical Weakness
> [!warning] Mathematical Flaw
> Describe the mathematical flaw (e.g., $p$ and $q$ are too close, $e = 3$ and no padding, $IV$ is reused in AES-GCM/CBC, LSB Oracle).
> 
> **Attack Vector:** [e.g., Wiener's Attack / Fermat's Factorization / LLL / Coppersmith]

---

##  Solver Script

> [!tip] Solution Strategy
> 1. Factorize $N$ using [factordb.com](https://factordb.com) or custom methods.
> 2. Calculate $\phi(N) = (p-1)(q-1)$.
> 3. Calculate $d = e^{-1} \pmod{\phi(N)}$.
> 4. Decrypt ciphertext: $m = c^d \pmod N$.

```python
# Solver script (Python / SageMath)
from Crypto.Util.number import long_to_bytes, inverse

n = ...
e = ...
c = ...

# If factors are found:
# p = ...
# q = ...
# phi = (p - 1) * (q - 1)
# d = inverse(e, phi)
# m = pow(c, d, n)
# print(long_to_bytes(m))
```

### SageMath (if applicable)
```python
# SageMath script snippet
# R.<x> = PolynomialRing(Zmod(N))
# ...
```

---

##  Flag
```txt
FLAG{your_flag_here}
```

---

##  Key Learnings & Tools
- [ ] Cryptographic concepts or attacks learned.
- [ ] Tools & Libraries used:
  - [PyCryptodome](https://pycryptodome.readthedocs.io/)
  - [SageMath](https://www.sagemath.org/)
  - [Factordb](https://factordb.com/)
  - [dcode.fr](https://www.dcode.fr/)
