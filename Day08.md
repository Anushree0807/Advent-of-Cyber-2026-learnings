# Day 8: Directory Brute Forcing

**Core idea:** Automatically request thousands of paths from a wordlist to find pages and files the site doesn't link to.

| Attack | How it guesses |
|---|---|
| Dictionary | Short list of realistic guesses |
| Pure brute force | Every possible combination |

GoBuster's `dir` mode is a **dictionary** attack on paths.

## Tool: GoBuster
Needs a target URL and a wordlist.

```bash
gobuster dir -u http://TARGET -w wordlist.txt -x env,txt,php
```
`-x` also tries each word with these file extensions.

## Status codes
- **200**: exists and accessible
- **301**: redirects, often a real folder
- **403**: forbidden, but probably exists

## What I did
1. Ran GoBuster and found `/admin` (login page)
2. Scanned again and found `/config.env`
3. The file leaked the app name, username and password
4. Logged in, opened the dashboard, got the flag

## Fix
- Keep `.env` files out of the web root
- Block public access to them and change leaked passwords

**Takeaway:** Hidden is not the same as protected.
