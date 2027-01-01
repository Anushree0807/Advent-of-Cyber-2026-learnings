# Day 14: Malware and Password Theft

**Core idea:** Malware (malicious software) sneaks in, steals data and passwords, and often runs without you noticing until damage is done.

**Antivirus:** It is not a myth that antivirus helps. It catches known malware, but it is not a guarantee. Use it together with the steps below.

## Types of malware
- **Virus:** Hides inside a file. It runs when you open the file.
- **Worm:** Spreads on its own across systems, without needing to be run.
- **Trojan:** Looks harmless, like a gift box, but runs malware once opened.
- **Ransomware:** Encrypts your files and demands payment to restore them.
- **Spyware:** Runs silently and secretly collects your data.
- **Adware:** Floods you with unwanted ads.

## If you downloaded something sketchy
1. **Not opened yet:** Delete it. Do not run it.
2. **Already run it:** Disconnect from the internet immediately, remove the suspicious download, run a full scan with a reputable antivirus, change important passwords (email and banking first), and turn on multi-factor authentication.

**Why browser-saved passwords are unsafe:** The encryption key is stored on the same computer, so spyware can find the key and decrypt the passwords. Use a password manager instead. Its vault key is not stored on the computer, so stolen data stays locked.

## What I did
1. Used the default remote virtual machine
2. Ran the passwords script and retrieved all the saved passwords
3. Tried to open the password vault, which was locked because its key was not on the machine

**Takeaway:** Stored passwords are only as safe as the key next to them. Keep the vault key off the device that could be compromised.
