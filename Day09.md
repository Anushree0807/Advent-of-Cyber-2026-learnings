# Day 9: IDOR

**IDOR = Insecure Direct Object Reference**

**Core idea:** The app uses an ID from the request to fetch a record, but doesn't check that the record belongs to you.

## What I did
1. Logged in and saw my own profile at `?user_id=54`
2. Changed it to `53` and saw another user's data
3. Tried low IDs (1 to 4), often the first accounts created
4. `user_id=1` was the security account, which had the flag

Same login, same GET request, only one number changed.

## Why it worked
- **Authentication** (who are you?): passed, I was logged in
- **Authorization** (are you allowed to see this?): never checked

## Types of access gained
- **Horizontal:** another user at my level (54 to 53)
- **Vertical:** a higher-privilege account (54 to 1)

## Fix
- Check ownership or role on the server for every request
- Random IDs make guessing harder, but don't replace that check

**Takeaway:** Being logged in is not the same as being allowed.
