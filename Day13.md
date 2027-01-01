# Day 13: Neighborhood Watch (SIEM)

**Core idea:** A SIEM (Security Information and Event Management) collects logs from across a company and flags what needs a human's attention, so no one has to read every log by hand.

## Key terms
- **Event:** Any recorded access or action
- **Source:** Where the event comes from
- **Destination:** Where the event goes
- **Alert:** A question, not a verdict. It flags something to investigate.
- **Incident:** An alert that has been investigated and confirmed

## Workflow
1. **Events:** Review all events and mark each one as alert or normal
2. **Alert queue:** Pin the suspicious items and escalate them to investigation
3. **Investigation:** Set the affected asset, the unapproved destination, and the next action, then submit the handoff

## What I did
1. In the alert queue, found suspicious logins: Grid Train 01 tried to access a random IP address 3 times, and then its heartbeat stopped
2. Pinned both items and escalated them to investigation
3. In investigation, set the affected asset to Grid Train 01, marked the unapproved destination (accessed 3 times), and chose "escalate for further investigation"
4. Submitted the handoff and got the flag

**Takeaway:** An alert is a question. It becomes an incident only after investigation confirms it.
