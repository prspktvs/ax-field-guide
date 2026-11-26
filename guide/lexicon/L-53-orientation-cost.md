# L-53 Orientation Cost

> Turns and tokens spent before the first productive action.

Pick up a rental car at the airport and you don't drive off right away. You move the seat, fix the mirrors, find the headlight switch, and pair your phone. Five minutes later you're ready to go, and you haven't moved a meter. Next week, in your own car, the same trip starts in five seconds.

An agent is in the rental car every session. It has no memory of the workspace from yesterday, so before it can do anything useful it lists what exists, reads the docs, and inspects schemas. Orientation cost is the bill for that warm-up, counted in turns and tokens, up to the moment the real work starts.

## In practice

To compute it from a trace, you need two markers.

- **The clock starts** at the first turn of the session. A turn is one tool call and its result.

- **The clock stops** at the first productive action: the first call whose effect or result the final answer actually depends on. For a task that writes, that is usually the first write toward the goal. For a read-only task, it is the first read that returns data used in the answer.

Orientation cost is the turns before that stop, plus the tokens those turns returned. Count the system prompt and tool schemas separately, since they are paid before turn one and are a different problem.

Here is an illustrative analytics session, asked "How many people signed up last week?":

| Turn | Call | Tokens returned |
| T1 | `list_databases()` | ~150 |
| T2 | `list_tables(db="prod")` | ~1,800 |
| T3 | `describe_table("users")` | ~900 |
| T4 | `describe_table("events")` | ~1,100 |
| T5 | `query("SELECT count(*) FROM users WHERE …")` | first productive action |

Orientation cost here is 4 turns and about 3,950 tokens. Notice that T4 was a dead end. The answer came from `users`, but the agent couldn't know that without looking.

## Why it matters

Orientation cost is paid on every session, so it multiplies with volume. A team running thousands of short sessions a day may spend more on warm-up than on the work itself. Long orientation also crowds the context window with schemas before the agent has read a single line about the task.

## What to do about it

H-09 Executable, Just-in-Time Micro-Docs puts a short, canonical example at the point of first use, so the agent skips reading docs to learn a call. H-07 Local Handles & Progressive Disclosure keeps upfront catalogs small and lets the agent load details on demand. Both shrink the turns before T5 without hiding anything the agent needs.

## Related

The agent pays this cost because it is a perpetual novice, a first-time user in every session. A short orientation summary supplied at the start, called cold-start grounding, is the most direct way to cut it. Bespoke interfaces raise it, a recurring charge the Guide calls the teaching cost law.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/orientation-cost
