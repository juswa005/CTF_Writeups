# CTF Writeup: Unlocking `Final.zip`

## Challenge Overview
We were presented with an AES-encrypted zip file named `Final.zip`. Extracting it natively prompts for a password, and standard brute-force attacks via John the Ripper (even when hardware-accelerated via OpenCL) indicated an unreasonable cracking ETA, suggesting the password was not in standard wordlists like `rockyou.txt`.

This required a deeper analysis of the file's structure to uncover hidden clues.

---

## Step 1: Analyzing the ZIP Headers
Rather than brute-forcing the encryption, we can inspect the raw binary headers of the zip file for anomalies. A standard zip file is divided into local file headers and a central directory header.

By using the `zipdetails` tool, we dumped the exact structure and metadata of the archive:
```bash
zipdetails Final.zip
```

Scanning through the output, we noticed the encryption was indeed strong (AES-256), but an anomaly stood out in the Extra fields of the local header:

```text
0001E Filename              'Sunset.png'
00028 Extra ID #1           9901 (39169) 'AES Encryption'
0002A   Length              0007 (7)
0002C   Vendor Version      0001 (1) 'AE-1'
...
00033 Extra ID #2           1337 (4919)
#
# INFO: Offset 0x33: Unknown Extra ID 1337 (4919)
#
00035   Length              0058 (88)
00037   Extra Payload       56 00 32 00 68 00 6C 00 62 00 6C 00 52 00 6F 00
                            5A 00 55 00 78 00 68 00 63 00 33 00 52 00 4D 00
                            61 00 57 00 64 00 6F 00 64 00 46 00 52 00 76 00
                            64 00 57 00 4E 00 6F 00 5A 00 58 00 4E 00 55 00
                            61 00 47 00 56 00 49 00 62 00 33 00 4A 00 70 00
                            65 00 6D 00 39 00 75 00
```

The presence of an unknown **Extra ID #2 (`1337`)** is a massive red flag in CTF challenges. The hex payload attached to this ID clearly contained hidden data.

---

## Step 2: Decoding the Payload
Looking closely at the hex payload:
`56 00 32 00 68 00 6C 00 ...`

The alternating `00` bytes strongly imply that this data is a string encoded in **UTF-16LE** (Little Endian). To extract the raw string, we can write a quick python script to decode the hex bytes:

```python
hex_str = "5600320068006C0062006C0052006F005A005500780068006300330052004D006100570064006F006400460052007600640057004E006F005A0058004E0055006100470056004900620033004A00700065006D0039007500"
decoded_utf16 = bytes.fromhex(hex_str).decode('utf-16le')
print(decoded_utf16)
```

**Output:**
`V2hlblRoZUxhc3RMaWdodFRvdWNoZXNUaGVIb3Jpem9u`

---

## Step 3: Base64 Decryption
The resulting string `V2hlblRoZUxhc3RMaWdodFRvdWNoZXNUaGVIb3Jpem9u` consists of alphanumeric characters without spaces, ending perfectly at a 44-character boundary, which is characteristic of **Base64** encoding. 

We can decode it easily via the terminal:
```bash
echo "V2hlblRoZUxhc3RMaWdodFRvdWNoZXNUaGVIb3Jpem9u" | base64 -d
```

**Output:**
`WhenTheLastLightTouchesTheHorizon`

---

## Step 4: Extracting the Archive
The decoded string looks exactly like a passphrase. Passing this back into our zip extraction tool confirms it is indeed the password for the archive:

```bash
7z x -p'WhenTheLastLightTouchesTheHorizon' Final.zip
```

```text
Extracting archive: Final.zip
  0%            Everything is Ok
```

**Extraction successful!** The archive cleanly decompresses, yielding the target `Sunset.png` file.

### Summary
1. Discovered custom `1337` Extra field in local ZIP header using `zipdetails`.
2. Extracted the raw hex payload.
3. Identified and decoded the payload from UTF-16LE.
4. Decoded the resulting Base64 string to retrieve the plaintext password.
5. Unlocked the archive.
