# Advent of Cyber 2026 Learnings

My short notes from [TryHackMe's Advent of Cyber 2026](https://tryhackme.com/adventofcyber26): 24 days, one security topic a day. The notes cover the method only. Flags and passwords are left out.

## The theme: 127.0.0.1 Alone

This year's title is a play on the film *Home Alone*.

- An **IP address** is the address a device uses on a network, so data knows where to go.
- **127.0.0.1** is a special one. It always means "this same device", and is also called **localhost**. In networking, it is "home".
- So **127.0.0.1 Alone = Home Alone**. McSkidy is the one left at home, defending the town.

## The storyline

1. An AI-powered phishing campaign tricks everyone in Wareville into taking December off. Everyone except McSkidy, who defends the town alone from her SOC (Security Operations Center).
2. The attackers, the GET Bandits, cut the town's power. Malware is also quietly stealing saved passwords from people's browsers.
3. McSkidy investigates using logs and network traffic, and later teams up with Echo to go after Techo, the one holding the power grid.
4. They get into Techo's relay box, then trick his AI scheduling agent into revealing his location: the Wareville Power Plant.
5. They unlock the plant, corner Techo and win the final showdown.

## Networking basics

| Term | Meaning |
|---|---|
| IP address | The address of a device on a network |
| Source IP | The device sending the data |
| Destination IP | The device receiving the data |
| Packet | A small chunk of data. One request can be split into many packets |
| Protocol | The language two devices use to talk, such as HTTP |
| User agent | Text that says which browser or tool sent a request. Odd values can expose an attacker |
| Wireshark | A tool to capture, filter and read packets |

**Example:** your laptop asks for a website. The request travels in packets from your IP (source) to the server's IP (destination). The server sends the page back in packets too, with source and destination swapped.

## Daily notes

- [Day 8: Directory Brute Forcing](Day08.md)
- [Day 9: IDOR](Day09.md)
- [Day 10: SQL Injection (Bank of Wareville login)](Day10.md)
- [Day 11: Prompt Injection](Day11.md)
- [Day 12: Last Cookie Standing (Race Conditions)](Day12.md)
- [Day 13: Neighborhood Watch (SIEM)](Day13.md)
- [Day 14: Malware and Password Theft](Day14.md)
- [Day 15: Who Turned Out the Lights?](Day15.md)
- [Day 16: Footprints in the Snow (SSH)](Day16.md)
- [Day 17: Forensics (Corrupted Files and Hidden Data)](Day17.md)
- [Day 18: Homemade (Living Off the Land)](Day18.md)
- [Day 19: Battle Plan (Authorised Testing)](Day19.md)
- [Day 20: Casing the Joint (Nmap)](Day20.md)
- [Day 21: Privilege Escalation (PwnKit, Baron Samedit, CVE-2025-32463)](Day21.md)
- [Day 22: Indirect Prompt Injection (ScheduleBot)](Day22.md)
- [Day 23: Cloud Privilege Escalation (AWS IAM)](Day23.md)
- [Day 24: Final Showdown (AoC 2026 finale)](Day24.md)
