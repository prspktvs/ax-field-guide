# L-46 Handoff Loss

> Disappearance of verified facts and rationale across compaction or delegation.

At 7 a.m. the night nurse tells the day nurse that the patient in bed 4 is stable. She doesn't mention that she held his 6 a.m. dose because his blood pressure dipped. The day nurse sees a missed dose on the chart and gives it. Both did their jobs well. The reason behind a decision didn't survive the shift change.

Agents change shifts constantly. An orchestrator hands a task to a sub-agent, and the sub-agent hands findings back. A long session compacts into a summary. At each boundary, what crosses is a short message, and whatever isn't in it is gone for the receiver.

What gets lost is rarely the task. It is the knowledge around it: what was checked, what was ruled out, and why a decision went the way it did. Those don't look like part of the task, so a summary leaves them out first.

## In practice

An orchestrator agent has spent twelve turns on a failing nightly backup job. It delegates the rest:
delegate(task="Find out why the nightly backup job fails.")
`

Here is what it knew but didn't send:
- the job fails only on the Sunday run
- disk space checked at turn 7: 61% free, not the cause
- storage credentials were rotated on Friday
- retries disabled on purpose: they filled the disk last month
`

Notice which lines matter most. The first and third point at the answer. The second saves a pointless re-check. The fourth is a reason, and reasons are the most dangerous thing to lose: a sub-agent that finds retries switched off may helpfully switch them back on.

## Why it matters

The mild cost is repeated work: the receiver re-checks the disk and rebuilds what was already known. Hospitals use structured handoff formats such as _SBAR_ (situation, background, assessment, recommendation) for this reason: memory and goodwill are not a protocol.

The serious cost is reversed decisions. A receiver that doesn't know why something was done sees only an odd state, and agents tend to fix odd states. Every guessed fact is an unchecked assumption, and the Guide calls their running balance grounding debt, and a handoff can turn a verified fact back into debt.

## What to do about it

H-14 Memory Metabolism asks for handoff contracts: a typed shape with fields for the goal, verified facts, ruled-out paths, open hypotheses and decisions with reasons, so an omission is visible. H-01 Continuous State Anchoring shrinks what must be handed over, because state the tools report live doesn't need remembering. For the return trip, H-02 Affirmative Null Observations applies: a sub-agent should report what it checked and found empty, not only what it found.

## Related

Inside one session, the most common source is context compaction, a handoff to the agent's own summarized future self. Boundaries multiply when an agent forks into parallel selves, each with a partial picture. A receiver that retries paths the sender already ruled out can fall into a thrash trap, repeating failed calls without progress.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/handoff-loss
