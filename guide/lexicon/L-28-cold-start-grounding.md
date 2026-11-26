# L-28 Cold-Start Grounding

> Opening orientation context establishing workspace reality at session start.

A substitute teacher walks into a classroom at 8:55. On the desk is a note: which class this is, the page they reached in the textbook, two students who shouldn't sit together, where the fire exit is. Five minutes of reading and the day works. Without the note, the first hour goes to discovering what everyone else in the room already knows.

Every agent session starts with a substitute teacher. The agent has no memory of yesterday's session, so it has to learn the workspace again: what this is, what state it is in, which tools matter and what the local conventions are. Cold-start grounding is that opening orientation. Done well, it is short, true and points to more. Done badly, it fails in one of two ways. Either it is missing, and the agent spends its first ten turns running `ls` and reading the README, or it is bloated, with everything pushed in at turn 0 and much of it stale by turn 10.

## In practice

Here is an opening briefing for an analytics agent working in a data warehouse, at about 100 tokens:
workspace: analytics-prod (read-only role)
schemas: sales (41 tables) · product (18) · finance (restricted)
freshness: sales loaded 2026-11-26 06:00 UTC · product 2026-11-25 23:00 UTC
conventions: money in cents · timestamps in UTC · query fct_ and dim_ tables, never raw_
start here: search_tables(query) · describe_table(name) · get_guide("metrics")
`

Notice that each line prevents a specific wasted turn or a specific wrong answer. The read-only role stops attempted writes. "Money in cents" stops a revenue report that is off by a factor of 100. The `raw_` rule keeps the agent away from unclean source tables. The freshness line tells the agent how old the data is, so it doesn't promise numbers from this morning. The last line is a map to everything else.

## Why it matters

Orientation is paid at the start of every session, by every agent, for the life of the system. A cold start that takes ten turns instead of one repeats that cost thousands of times. Mistakes made before grounding matter even more, because the rest of the session builds on them: a report computed from a raw table stays wrong no matter how carefully the agent formats it.

## What to do about it

H-09 Executable, Just-in-Time Micro-Docs puts conventions and one canonical example in the critical path, and keeps deep playbooks one call away. H-07 Local Handles & Progressive Disclosure keeps the briefing a map instead of the territory. H-01 Continuous State Anchoring carries the volatile parts of the briefing, such as freshness and budget, forward on every turn, so the opening snapshot doesn't quietly go stale.

## Related

The perpetual novice is why cold-start grounding is needed at all: the agent is a first-time user in every session. Orientation cost is the metric it exists to lower. Push vs. pull context explains the balance it strikes: push a small map, then pull the territory. Grounding debt is where a stale or wrong briefing leaves the agent, in debt from turn one.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/cold-start-grounding
