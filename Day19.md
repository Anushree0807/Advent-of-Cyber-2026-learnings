# Day 19: Battle Plan (Authorised Testing)

**Core idea:** An authorised test answers one owner question, using the smallest safe, reversible action. Every action must serve the goal or be dropped.

## Six steps
1. **Confirm permission:** Who approved it and what is in scope
2. **Define the goal:** Turn the brief into one precise question
3. **Gather information:** Review what the assessment supplied
4. **Build and test a path:** Take the smallest safe next action
5. **Prove impact safely:** Least harmful, reversible action
6. **Restore, stop, and report:** Undo the effect and tell the owner

Steps 3 and 4 repeat when new evidence changes the question.

## Key terms
- **Reconnaissance:** Gather useful information before any active testing
- **Attack surface:** All the reasonable places an attacker could reach

## Proof, not damage
A test is good when it proves impact without causing damage. Two tests decide if an action is safe:
- **Reversible:** You can undo it yourself
- **Proportionate:** Effect is no bigger than needed, and lasts no longer than the brief allows

**Example:** Pausing a heartbeat for under 60 seconds is safe. Deleting a config file is not.

## What I did (Task)
1. Confirmed `GRID-TRAIN-01` was in scope
2. Reviewed the supplied portal and diagram
3. Used the approved test account
4. Sent test signals to the approved listener
5. Paused the heartbeat for under 60 seconds, then restored it
6. Recorded proof and stopped

## Finding format (five parts)
- **Finding:** The weakness demonstrated
- **Evidence:** The observation that supports it
- **Impact:** What could happen if misused
- **Recommendation:** Practical fix
- **Limitation:** What was not tested or proven

**Takeaway:** Stay in scope, prove with the smallest reversible action, restore, stop, and report what you did not test.
