# Day 15: Who Turned Out the Lights?

**Core idea:** Wireshark shows the exact request that cut the power, the credentials used, and the suspicious client behind it.

## Key terms

| Term | Meaning |
|---|---|
| Packet | Small chunk of data. One request can be many packets |
| Source IP | Device that sent the data |
| Destination IP | Device that receives it |
| Protocol | The language two devices use (e.g. HTTP) |
| User agent | Client info sent with each request. Odd values can expose attackers |

## Tools
- Wireshark
- Filters: `http`, `http.request.uri == "/login"`, `http.user_agent contains "get bandits"`
- Right-click > Follow > HTTP Stream

## What I did
1. **training.pcap:** Filtered `http.request.uri == "/login"`, got 2 HTTP streams, followed one
2. Opened the Authorization header and got the credentials (Basic auth is only Base64-encoded, so decode it to read)
3. **Blackout.pcap:** Filtered `http`, found 1 unauthorized request, checked its user agent (suspicious)
4. Followed the login request and found `/admin/blackout`, the request that cut the power
5. Pulled the attacker's credentials from the Authorization header
6. Filtered `http.user_agent contains "get bandits"`, followed the stream, found the flag

## Fix
- Require authentication and authorization on admin endpoints
- Use HTTPS so credentials and requests aren't sent in plain text
- Monitor for unusual user agents and admin requests

**Takeaway:** Plain HTTP exposes both credentials and attacker requests, and Wireshark can show both.
