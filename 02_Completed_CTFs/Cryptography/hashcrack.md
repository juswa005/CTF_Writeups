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
- The challenge provided a terminal accessible thru netcat, but yah, basically I just used the utils Arvy provided lol.
```bash
#MY TERMINAL
(.venv) 📦[amiel@kali-ctf arvs]> python3 hash_wrapper.py 482c811da5d5b4bc6d497ffa98491e38
Hash type: md5
Tool: hashcat
Running: hashcat -m 0 --session=ctf -a 0 /tmp/ctf-hash-ds73yvdh.txt /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
hashcat (7.1.2) starting - session [ctf]

Failed to initialize the NVIDIA main driver CUDA runtime library.

Failed to initialize NVIDIA RTC library.

* Device #1: CUDA SDK Toolkit not installed or incorrectly installed.
             CUDA SDK Toolkit required for proper device support and utilization.
             For more information, see: https://hashcat.net/faq/wrongdriver
             Falling back to OpenCL runtime.

OpenCL API (OpenCL 3.0 CUDA 13.2.87) - Platform #1 [NVIDIA Corporation]
=======================================================================
* Device #01: NVIDIA GeForce RTX 3050 Ti Laptop GPU, 3770/3770 MB (942 MB allocatable), 20MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Early-Skip
* Not-Salted
* Not-Iterated
* Single-Hash
* Single-Salt
* Raw-Hash

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Hardware monitoring interface not found on your system.
Watchdog: Temperature abort trigger disabled.

Host memory allocated for this attack: 766 MB (8565 MB free)

Dictionary cache hit:
* Filename..: /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
* Passwords.: 14344384
* Bytes.....: 139921497
* Keyspace..: 14344384

482c811da5d5b4bc6d497ffa98491e38:password123              
                                                          
Session..........: ctf
Status...........: Cracked
Hash.Mode........: 0 (MD5)
Hash.Target......: 482c811da5d5b4bc6d497ffa98491e38
Time.Started.....: Sat Sep 19 12:50:52 2026 (0 secs)
Time.Estimated...: Sat Sep 19 12:50:52 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (/home/amiel/Documents/H4G_26/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 61227.3 kH/s (2.79ms) @ Accel:742 Loops:1 Thr:64 Vec:1
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 949760/14344384 (6.62%)
Rejected.........: 0/949760 (0.00%)
Restore.Point....: 0/14344384 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: 123456 -> foreversteak

Started: Sat Sep 19 12:50:47 2026
Stopped: Sat Sep 19 12:50:53 2026

Cracked passwords:
482c811da5d5b4bc6d497ffa98491e38:password123
(.venv) 📦[amiel@kali-ctf arvs]> python3 hash_wrapper.py b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3
Hash type: sha1
Tool: hashcat
Running: hashcat -m 100 --session=ctf -a 0 /tmp/ctf-hash-5m99ztun.txt /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
hashcat (7.1.2) starting - session [ctf]

Failed to initialize the NVIDIA main driver CUDA runtime library.

Failed to initialize NVIDIA RTC library.

* Device #1: CUDA SDK Toolkit not installed or incorrectly installed.
             CUDA SDK Toolkit required for proper device support and utilization.
             For more information, see: https://hashcat.net/faq/wrongdriver
             Falling back to OpenCL runtime.

OpenCL API (OpenCL 3.0 CUDA 13.2.87) - Platform #1 [NVIDIA Corporation]
=======================================================================
* Device #01: NVIDIA GeForce RTX 3050 Ti Laptop GPU, 3770/3770 MB (942 MB allocatable), 20MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Early-Skip
* Not-Salted
* Not-Iterated
* Single-Hash
* Single-Salt
* Raw-Hash

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Hardware monitoring interface not found on your system.
Watchdog: Temperature abort trigger disabled.

Host memory allocated for this attack: 766 MB (8556 MB free)

Dictionary cache hit:
* Filename..: /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
* Passwords.: 14344384
* Bytes.....: 139921497
* Keyspace..: 14344384

b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3:letmein          
                                                          
Session..........: ctf
Status...........: Cracked
Hash.Mode........: 100 (SHA1)
Hash.Target......: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3
Time.Started.....: Sat Sep 19 12:51:16 2026 (0 secs)
Time.Estimated...: Sat Sep 19 12:51:16 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (/home/amiel/Documents/H4G_26/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 61571.4 kH/s (2.76ms) @ Accel:742 Loops:1 Thr:64 Vec:1
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 949760/14344384 (6.62%)
Rejected.........: 0/949760 (0.00%)
Restore.Point....: 0/14344384 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: 123456 -> foreversteak

Started: Sat Sep 19 12:51:11 2026
Stopped: Sat Sep 19 12:51:17 2026

Cracked passwords:
b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3:letmein
(.venv) 📦[amiel@kali-ctf arvs]> python3 hash_wrapper.py 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745
Hash type: sha256
Tool: hashcat
Running: hashcat -m 1400 --session=ctf -a 0 /tmp/ctf-hash-22rz6ve6.txt /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
hashcat (7.1.2) starting - session [ctf]

Failed to initialize the NVIDIA main driver CUDA runtime library.

Failed to initialize NVIDIA RTC library.

* Device #1: CUDA SDK Toolkit not installed or incorrectly installed.
             CUDA SDK Toolkit required for proper device support and utilization.
             For more information, see: https://hashcat.net/faq/wrongdriver
             Falling back to OpenCL runtime.

OpenCL API (OpenCL 3.0 CUDA 13.2.87) - Platform #1 [NVIDIA Corporation]
=======================================================================
* Device #01: NVIDIA GeForce RTX 3050 Ti Laptop GPU, 3770/3770 MB (942 MB allocatable), 20MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Early-Skip
* Not-Salted
* Not-Iterated
* Single-Hash
* Single-Salt
* Raw-Hash

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Hardware monitoring interface not found on your system.
Watchdog: Temperature abort trigger disabled.

Host memory allocated for this attack: 766 MB (8513 MB free)

Dictionary cache hit:
* Filename..: /home/amiel/Documents/H4G_26/wordlists/rockyou.txt
* Passwords.: 14344384
* Bytes.....: 139921497
* Keyspace..: 14344384

916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745:qwerty098
                                                          
Session..........: ctf
Status...........: Cracked
Hash.Mode........: 1400 (SHA2-256)
Hash.Target......: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad...697745
Time.Started.....: Sat Sep 19 12:51:32 2026 (0 secs)
Time.Estimated...: Sat Sep 19 12:51:32 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (/home/amiel/Documents/H4G_26/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 61438.4 kH/s (2.75ms) @ Accel:742 Loops:1 Thr:64 Vec:1
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 949760/14344384 (6.62%)
Rejected.........: 0/949760 (0.00%)
Restore.Point....: 0/14344384 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: 123456 -> foreversteak

Started: Sat Sep 19 12:51:29 2026
Stopped: Sat Sep 19 12:51:33 2026

Cracked passwords:
916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745:qwerty098
```

  ```bash
#NETCAT TERMINAL
(.venv) 📦[amiel@kali-ctf cylab_sep-19-2k26]> nc verbal-sleep.picoctf.net 49692
Welcome!! Looking For the Secret?

We have identified a hash: 482c811da5d5b4bc6d497ffa98491e38
Enter the password for identified hash: password123
Correct! You've cracked the MD5 hash with no secret found!

Flag is yet to be revealed!! Crack this hash: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3
Enter the password for the identified hash: letmein
Correct! You've cracked the SHA-1 hash with no secret found!

Almost there!! Crack this hash: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745
Enter the password for the identified hash: qwerty098
Correct! You've cracked the SHA-256 hash with a secret found. 
The flag is: picoCTF{UseStr0nG_h@shEs_&PaSswDs!_4c95d69f}
  ```
---

##  Flag
```txt
picoCTF{UseStr0nG_h@shEs_&PaSswDs!_4c95d69f}
```

---

##  Key Learnings & Tools
- [ ] Cryptographic concepts or attacks learned.
- [ ] Tools & Libraries used:
  - [PyCryptodome](https://pycryptodome.readthedocs.io/)
  - [SageMath](https://www.sagemath.org/)
  - [Factordb](https://factordb.com/)
  - [dcode.fr](https://www.dcode.fr/)
