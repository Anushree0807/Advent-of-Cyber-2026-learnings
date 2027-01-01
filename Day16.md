# Day 16: Footprints in the Snow (SSH)

**Core idea:** SSH is an encrypted remote login. It proves who you are, then gives you a shell on the server.

| Term | Meaning |
|---|---|
| SSH | Secure Shell. Encrypted remote access, usually port 22 |
| Password auth | You send a password, which the server checks |
| Key auth | You prove you hold a private key. The server checks it against a public key |
| Public key | Stored on the server. Safe to share |
| Private key | Stays on your machine. Never share it |

## How login works
1. Connection is encrypted
2. Server checks your identity (password or key)
3. If the check passes, access is granted

**Takeaway:** SSH protects the connection and the login. Keep private keys secret, and prefer keys over passwords.
