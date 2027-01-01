# Day 18: Homemade (Living Off the Land)

**Core idea:** Attackers use trusted, built-in Windows tools (LOLBins) to run malicious code, so it looks normal.

| Term | Meaning |
|---|---|
| LOLBin | Trusted, pre-installed program misused for attacks |
| ClickFix | Fake CAPTCHA that tells you to press Win+R, Ctrl+V, Enter, which pastes and runs a malicious command |
| IEX | Invoke-Expression. Runs downloaded code straight from memory |
| `-w hidden` | Hides the PowerShell window |
| `-ec` | `-EncodedCommand`. Hides the real command in Base64 |

## Sysmon event IDs
- **Event 1:** Process created
- **Event 3:** Network connection made
- **Event 11:** File created

## Log evidence (Task 4)
- Parent process is `explorer.exe`, which is normal for Run and shortcuts, so check the command line
- PowerShell (`-nop -w hidden -ec ...`) connected from `10.82.79.212` to `179.197.236.7:80` (`srv1849555.hstgr.cloud`)
- Event 11 shows a file written to disk

## Download LOLBins
- `certutil.exe`
- `bitsadmin.exe`
- `curl.exe`
- `mshta.exe`

## Part 8: Keeping access with LOLBins
1. Attacker needs to survive reboots and logouts
2. Common methods: scheduled tasks (`schtasks`), Run registry keys (`reg.exe`), and WMI event subscriptions
3. Each one runs trusted tools to re-launch the payload
4. Detect with Sysmon event 1 (new `schtasks` or `reg` process) and event 13 (registry value set)

## Fix
- Block PowerShell and LOLBin execution where not needed
- Monitor command lines, not just process names
- Restrict who can create scheduled tasks and change Run keys
- Train users not to paste commands from web pages

**Takeaway:** Trusted tools are the attack. Watch what they run and where they connect.
