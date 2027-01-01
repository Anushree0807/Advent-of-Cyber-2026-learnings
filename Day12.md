# Day 12: Last Cookie Standing (Race Conditions)

**Core idea:** A race condition is when an action meant to happen **once** is hit by many requests *at the same instant*. If the backend checks, then updates, without locking, several requests all pass the check before any finishes, so the "once" runs many times.

| Term | Meaning |
|---|---|
| Race condition | Concurrent requests slip through a check before state updates |
| Exploit | Fire many identical requests simultaneously, in the tiny gap |
| Root cause | Backend action not isolated/locked |

## Tool
Python with `concurrent.futures` and `requests`

## What I did
1. Issued a token on the site: only **one** token allowed per report
2. Ran a Python script that sent 10 requests to the `issue-token` endpoint at once
3. Got **all 10 user tokens/details** back, so one report can issue many tokens when hit concurrently

## Fix (backend side)
- **Atomic operations:** the whole check-and-issue runs as one indivisible step, and no one else touches it mid-process
- **Database locking:** coordinates concurrent access so two requests can't process the same report at once
- **Transaction constraints:** enforce "one token per report" in the database, keeping records consistent
- **Idempotency controls:** repeated requests for the same logical action produce no extra tokens

**Takeaway:** AI can *recommend* an action, but the **backend must enforce** security rules consistently. The AI is just a classifier. The root cause of this vulnerability is the backend.
