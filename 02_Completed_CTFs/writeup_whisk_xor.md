# CTF Writeup: Uncovering the WHISK Flag
**Target File:** `my_golisden_matischa_laistte_raistio.jpg`

## Challenge Overview
We were presented with an image file (`my_golisden_matischa_laistte_raistio.jpg`) and tasked with finding a hidden flag. Since steganography challenges often hide data within image metadata, the first logical step was to analyze the file's EXIF properties.

---

## Step 1: Metadata Extraction
Using `exiftool`, we dumped the complete metadata profile of the image:
```bash
exiftool my_golisden_matischa_laistte_raistio.jpg
```

Scanning through the output, three specific fields immediately stood out as highly anomalous and artificially injected by the challenge creator:

1. **Image Description**: `My Melody's Secret to Golden Matcha Latte Ratio:..3g matcha.30g hot water.80g milk.5g sweetener (optional).1 bamboo whisk`
2. **Software**: `WHISK--cam v1.0`
3. **User Comment**: `1f7c0e281c3f793a381403207a0c06633c2a3b7f08783b0c07673b7a0c1f3f7b160078343a7a276a2a`

## Step 2: Analyzing the Clues
The `User Comment` field contained a long hexadecimal string. This is a classic hallmark of encrypted or obfuscated text hidden in metadata. 

However, to decrypt a hex string, we usually need a key. 
Looking at the other two anomalous fields (`Image Description` and `Software`), the word **"whisk"** and **"WHISK"** were prominently featured. The capitalization of `WHISK` in the fake software name (`WHISK--cam v1.0`) strongly hinted that this was the encryption key.

Given the simplicity of the clues, the most likely encryption method was a repeating-key XOR cipher.

---

## Step 3: XOR Decryption
With the encrypted hex payload and our suspected key (`WHISK`), we wrote a quick Python script to automate the byte-wise XOR decryption:

```python
import binascii

# The encrypted payload from the EXIF User Comment
hex_str = "1f7c0e281c3f793a381403207a0c06633c2a3b7f08783b0c07673b7a0c1f3f7b160078343a7a276a2a"
data = bytes.fromhex(hex_str)

# The suspected key derived from the EXIF Software tag
key = b"WHISK"

out = bytearray()
for i in range(len(data)):
    # XOR each byte of the payload with the corresponding byte of the repeating key
    out.append(data[i] ^ key[i % len(key)])

print("Decrypted Flag:", out.decode('utf-8'))
```

## Step 4: Execution & Flag Retrieval
Running the Python script successfully applied the XOR transformation, completely decrypting the hex string into readable plaintext. 

```bash
$ python3 solve_xor.py
Decrypted Flag: H4G{Wh1sk_Th3_M4tch4_0r_L0s3_Th3_S3cr3t!}
```

**Flag:** `H4G{Wh1sk_Th3_M4tch4_0r_L0s3_Th3_S3cr3t!}`

### Summary
1. Used `exiftool` to discover a hidden hex payload in the `UserComment` tag.
2. Correlated the anomaly in the `Software` tag (`WHISK--cam v1.0`) to identify the encryption key.
3. Wrote a Python script to perform a repeating-key XOR decryption against the payload.
4. Successfully retrieved the flag.
