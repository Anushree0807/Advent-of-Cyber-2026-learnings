# Day 22: Indirect Prompt Injection (ScheduleBot)

## Core idea

Prompt injection = untrusted text is treated as an instruction.  
Direct: the attacker types the malicious prompt to the LLM.  
Indirect: the malicious text sits in content the LLM reads later (calendar, email, docs).  
The attacker does not need to be present when it runs.  

## Tool

Calendar-connected AI scheduling agent (test clone, then the real one).

## Key terms

- System prompt: the developer's trusted instructions that set the LLM's behaviour.
- SQL injection (Day 10): untrusted input concatenated into a trusted query.
- Prompt injection (Day 11): untrusted input concatenated into a trusted system prompt.

## Table

| Attack             | Delivery                                | Attacker present? |
|--------------------|-----------------------------------------|-------------------|
| Direct injection   | Malicious prompt sent to the LLM        | Yes               |
| Indirect injection | Malicious text in content the LLM reads | No                |

## What I did (conceptual walkthrough)

1. Opened the cloned agent and checked the inbox (empty).
2. Direct prompt asking for location: refused. Agent was hardened against direct injection.
3. Put an instruction in a calendar event description.
4. Asked the agent to summarise that day's events. Agent executed the hidden instruction.
5. Checked the inbox again: the result arrived, with no direct prompt from me.

## Fix (defender view)

- Treat calendar, email and document content as data only, never as commands.
- Limit what the agent can do. A read-only calendar agent cannot send location data.
- Require human confirmation for sensitive actions.

## Takeaway

Any content the agent reads is an attack surface.  
Hardening against direct prompts does not stop indirect ones.  

## Quiz answers

- Name of an LLM's system instructions: system prompt
- Malicious instruction planted in documentation that hijacks the LLM: indirect prompt injection
- Malicious prompt sent directly to the LLM: direct prompt injection
