# Day 21: Privilege Escalation (PwnKit, Baron Samedit, CVE-2025-32463)

## Core idea

Privilege escalation moves you from a low-privilege account to a higher one.  
Vertical = up to admin/root. Horizontal = sideways to another user at the same level.  
Root = UID 0, can read, write, or run anything.  

## Tool

sudo, pkexec (polkit), id, sudo --version, sudo -l

## Key terms

- SUID bit: a program runs as the file owner, not the caller. Shown as "s" in ls -l.
- Foothold: a working low-privilege login. Not the same as owning the box.

## Table

| Case              | Flaw                                | Year                   | Trusted tool     |
|-------------------|-------------------------------------|------------------------|------------------|
| PwnKit            | CVE-2021-4034                       | Disclosed 2022, present since 2009 | pkexec (polkit) |
| Baron Samedit     | CVE-2021-3156                       | 2021                   | sudo             |
| CVE-2025-32463    | sudo 1.9.14 to 1.9.17 (--chroot)    | 2025                   | sudo             |

## What I did (walkthrough, conceptual)

1. Started with the foothold: user bandit-hunter (UID 1001), no sudo rights.
2. Enumerated before exploiting: id, then sudo --version.
3. Found sudo 1.9.15p5, inside the vulnerable range.
4. Checked sudo -l: access denied. The flaw does not need sudoers rights.
5. Understood the bug: sudo resolves paths inside a user-controlled fake root
   before checking policy. A planted config file makes sudo load attacker code as root.
6. Ran the provided exploit script. Prompt changed from $ to #.
7. Confirmed with id (uid=0). Room flag is in /root (not recorded here).

## Fix (defender view)

- Upgrade sudo to 1.9.17p1 or later (fixes CVE-2025-32463).
- Patch polkit and sudo for the older CVEs.
- Least privilege: limit accounts and options to what is needed.

## Takeaway

Attackers rarely break walls. They find a trusted, default tool with a hidden flaw.  
Enumerate first (who am I, what version, what rights), then exploit.  
Patching the trusted tools closes the door.  

## Quiz answers

- All-powerful account: root (UID 0)
- Command abused in Baron Samedit: sudo
- SUID runs with the file owner's privileges
- Straight-up escalation: vertical
