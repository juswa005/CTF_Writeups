# Where The Sun Hides — Solve Writeup

Flag: `H4G{Outer_City_4c8e91f2a7d63b05e19c4f8a2d76b31e9c50}`

## 1. I started with file identification

I got `Final.zip` (also seen as `a.png` / `Files.zip` — same file, same md5 `c92b60bf33fb90756c8f319bd52f9233`).

I ran:

```
file Final.zip output/a.png
7z l -slt Final.zip
```

I learned:
- It was a Zip archive with `Method = AES-256 Deflate`, `Encrypted = +`.
- It contained one file: `Sunset.png` (492501 bytes unpacked, 492580 packed).
- `file` said `a.png` was actually a Zip, not a PNG. That matched the `not what it seems` hint. Not what it seems.
- 7z warned: `There are data after the end of archive`, `Tail Size = 1169`. So something was appended after the End-of-Central-Directory.

## 2. I inspected the appended tail

I dumped bytes after EOCD at offset 492934:

```python
data = open("Final.zip","rb").read()
tail = data[492956:]
```

It was ASCII art (doge-style, built from `Y i ; $ M` chars) plus:

```
wow
such mystery
not what it seems
very confusing
much surprise
so wow
```

I checked trailing whitespace per line for whitespace stego. Counts varied 0–4 but line lengths were not fixed and the art was left-padded, so I treated it as flavor, not payload. No flag there.

## 3. I inspected the Zip extra fields and found the password

I parsed local and central extra fields:

```
local extra len 103
central extra: 0x000a (32B NTFS timestamps) + 0x9901 (7B WinZip AES) + 0x1337 (88B custom)
```

`0x1337` is leet — intentional. I decoded it as UTF-16LE:

```
V2hlblRoZUxhc3RMaWdodFRvdWNoZXNUaGVIb3Jpem9u
```

That looked like base64. I decoded it:

```
WhenTheLastLightTouchesTheHorizon
```

33 bytes -> 44 base64 chars, exact match, no padding. That phrase also fits the challenge name: where the sun hides = below the horizon when last light touches it.

I tested it:

```
7z t -pWhenTheLastLightTouchesTheHorizon Final.zip
# Everything is Ok
```

## 4. I extracted Sunset.png

```
7z x -pWhenTheLastLightTouchesTheHorizon Final.zip -o/tmp/opencode/sun
```

I got `Sunset.png`: `PNG image data, 1344 x 896, 8-bit colormap`, 492501 bytes.

## 5. I read the PNG metadata and found the flag

`exiftool` showed:

```
Comment : H4G{Outer_City_4c8e91f2a7d63b05e19c4f8a2d76b31e9c50}
```

Raw `tEXt` chunk parse explained why naive `grep` missed it:

```
chunk tEXt len 114: b'Comment\x00\x00H\x004\x00G\x00{...'
```

The text is stored with null high bytes (UTF-16BE-like: `00 48 00 34 00 47 ...`). So `grep -a -o 'H4G{...}'` found nothing. I had to use `exiftool` or parse the chunk and strip nulls. After stripping nulls I got the single flag.

`exiftool -b -Comment` hex:

```
0048 0034 0047 007b 004f 0075 ... 007d 0000
= H4G{Outer_City_4c8e91f2a7d63b05e19c4f8a2d76b31e9c50}
```

## 6. I verified it was not a decoy

Before claiming done, I checked for a deeper layer:

- `binwalk`: only `PNG image` + `Zlib compressed data`, no embedded files.
- PNG chunks: only `IHDR, tEXt, PLTE, IDAT, IEND`. No `tRNS`, no trailing data after `IEND`.
- `zsteg`: only the Comment meta + noise (`bbbbb44bb`, `UUU...`), no hidden text/file.
- `stegseek`: `file format not supported` (expected, PNG unsupported by steghide).
- PIL LSB: extracted RGB LSB stream (451584 bytes) and palette-index bit planes 0–7, searched UTF-8/UTF-16 for `H4G{`. Only hit was the Comment flag.
- Decompressed `IDAT` (1205120 bytes = 1345*896, correct for 8-bit palette): searched raw and null-stripped — no flag.
- Only `H4G` string in whole file after null-strip was the Comment flag.

So I concluded `Outer_City` is the real flag, not a decoy.

## Commands to reproduce

```bash
7z l -slt Final.zip
python3 -c "parse extra 0x1337 as utf-16-le -> base64 -> password"
7z x -pWhenTheLastLightTouchesTheHorizon Final.zip -o./sun
exiftool ./sun/Sunset.png
exiftool -b -Comment ./sun/Sunset.png
```

Flag: `H4G{Outer_City_4c8e91f2a7d63b05e19c4f8a2d76b31e9c50}`
