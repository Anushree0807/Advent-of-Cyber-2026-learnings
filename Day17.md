# Day 17: Forensics (Corrupted Files and Hidden Data)

## Core idea

Attackers hide data by corrupting files, or by hiding files inside other files.  
Forensics: repair the file, read its metadata, and look for hidden content.

## Tool

- `exiftool`: metadata
- `file`: true file type
- `xxd`: raw bytes
- `hexedit`: byte repair
- `strings`: readable text
- `binwalk`: hidden files
- `unzip`: extract

## Key terms

- Metadata: data about data. For photos, EXIF stores time, device, and GPS.
- Magic bytes: the first bytes of a file that identify its type.
- File extension: just a label. Anyone can rename it.

## Table

| File type | Magic bytes | Readable marker |
|---|---|---|
| JPEG | `FF D8 FF` | JFIF / Exif |
| PNG | `89 50 4E 47` | PNG |
| PDF | `25 50 44 46` | %PDF |
| ZIP | `50 4B 03 04` | PK |

## What I did (conceptual walkthrough)

1. Metadata: `exiftool` for the capture time and GPS; `-c "%.6f"` for decimal coordinates; converted West/South to negative numbers for a map.
2. Corrupt header: `file` reported "data". `xxd` showed the first byte wiped.
3. Matched surviving bytes or the readable marker to the table to find the true type.
4. Restored the bytes with `hexedit`, then confirmed with `file`.
5. Hidden content: `strings` showed a hidden file name inside an image.
6. `binwalk` found the hidden file's true type (Zip archive) and its offset.
7. `unzip` extracted it. If locked, `binwalk` reports it as encrypted and a password is needed.

## Fix (defender view)

- Strip metadata (EXIF, GPS) before sharing images.
- Check file type by content, not extension.
- Scan uploads for embedded files.
- Log and alert on corrupted or mismatched file types.

## Takeaway

A corrupted file is often still readable. Check the header, match the type, repair it.  
Files can hide other files. `binwalk` finds them.  
Metadata can reveal time and place.
