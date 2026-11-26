# L-55 Momentum

> Consecutive streaks of productive, state-advancing turns without friction breaks.

Some city avenues time their traffic lights as a _green wave_. Drive at the posted speed and every light turns green just as you reach it, block after block. Miss the timing once and you stop at every light for the next mile.

Agent sessions have a rhythm too. In a good stretch, each turn uses the last result and moves the task forward: read the record, update it, confirm the update. Then an error arrives, or a confusing result, and the agent spends turns re-reading, retrying or looking up how a tool works. Momentum measures the good stretches: how many productive turns the agent strings together before something breaks the run.

## In practice

Compute it after the session ends, when you know what mattered. Classify each turn, meaning each tool call and its result, as one of two kinds:

- **Productive (P):** a write that succeeded and was kept, or a read whose result a later turn actually used.

- **Break (B):** an error, a retry, a re-read of something already in context, a docs or schema lookup mid-task, or a read whose result nobody used.

Then read off the streaks of consecutive P turns. Report three numbers: the longest streak, the average streak, and the count of break episodes, where a run of adjacent B turns counts as one.

Here is a 12-turn illustrative session from an agent updating customer records:
T1 T2 T3 T4 T5 T6 T7 T8 T9 T10 T11 T12
P  P  P  B  B  P  P  P  P  P   B   P
`

The streaks are 3, 5 and 1. The longest is 5, the average is 3, and there are 2 break episodes. Notice T4 and T5: one error led to a second wasted turn. A single unhelpful error often costs two or three turns like this.

## Why it matters

Breaks cost more than the turn they occur in. Each one adds an error payload to the context, and the agent has to rebuild its plan around it. A session made of short streaks runs longer and costs more for the same work. For a supervisor, a falling longest-streak number is an early warning that a tool change made the interface harder to use, often before success rates move.

## What to do about it

H-11 Errors as Steering Prompts makes each break shorter, because an error that names the next valid call turns a two-turn break into one. H-10 Poka-Yoke Boundaries removes breaks before they happen by catching bad arguments inside the call. H-06 Deterministic Envelopes & Schema Uniformity cuts the mid-task schema lookups that a surprising response format invites.

## Related

A break that never ends, the same failing call repeated, is a thrash trap. Streaks can also be short for a different reason: tools so atomic that every step takes several calls, a cost the Guide calls the round-trip tax. Classifying turns as productive or broken is part of a trace review.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/momentum
