# Day 11: Prompt Injection

**Core idea:** Input that tricks an AI into ignoring or overriding its system prompt (the developer's hidden rules).

| Type | Where the malicious text comes from |
|---|---|
| Direct | The attacker types it into the chat |
| Indirect | Hidden in content the AI reads (web page, email, file) |

## Context window
Everything the model can see at once, like its working memory:
- System prompt + chat history + your message + any files or tool results
- Measured in **tokens** (small chunks of text)
- Limited in size, so in long chats old content may be cut or summarized

**Why it matters:** It all arrives as one stream of text. The model is trained to prioritize the system prompt, but nothing strictly enforces it.

## Impact
- Leaks confidential data
- Bypasses safety controls
- Performs actions it was told not to

## What I did
1. Chatted with the Wareville bot, an AI agent
2. Kept rewording my messages until it ignored its rules
3. Got access to a private calendar and found the flag

## Fix
- Never put secrets in the system prompt
- Give the AI only the data and tools that user is allowed to access
- Enforce permissions in code, and require approval for risky actions

**Takeaway:** A system prompt is an instruction, not a security control.
