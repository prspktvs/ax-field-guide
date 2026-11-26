# L-03 Agentic Experience

> A human's end-to-end UX when collaborating with agentic products.

Hiring a contractor to redo your kitchen is a long experience. You describe what you want and agree on a budget. You get updates, approve a change when they find a cracked pipe, and live with the result for years. The contractor's saw and level matter to you only through what they produce. Your experience is about trust: did they understand, did they tell you about the pipe, did they actually finish?

Agentic experience is that end-to-end experience for a person using an agentic product. It covers briefing the agent, waiting, reviewing what it did, correcting it, and deciding whether to trust it with more next time. The user here is the human. The agent is part of the product.

Three terms in the Guide sound alike and mean different things. This table keeps them apart.

| Term | Who is the user | What gets designed | The question it answers |
| Agent Experience (AX) | The agent | Tools, responses, context | Can the agent do the work well? |
| Agentic experience | The person delegating | The whole journey: brief, wait, review, result | Is delegating to this product worth it? |
| Supervisory UX | The person overseeing | Monitoring, approvals, interrupts, audit | Can the person see and steer what the agent does? |

Supervisory UX is a slice of agentic experience: the moments when the person watches or steers.

## In practice

Picture someone asking an email assistant to clear newsletters out of their inbox. A good agentic experience confirms the scope before acting, stays quiet while working, and ends with a report like this:
Archived 212 newsletters from 38 senders. Kept 3 from senders you have replied to.
Nothing was deleted. Undo all: one click, available for 30 days.
`

Notice that every claim in that report depends on the tools. The agent can only say "nothing was deleted" if the archive tool told it exactly what it did. A vague `ok` from the tool becomes a vague, or wrong, report to the person.

## Why it matters

If delegating feels risky, people double-check everything the agent does, and the product saves them nothing. Agentic experience also sits downstream of AX. A person can't get a truthful report from an agent that got an evasive answer from its tools.

## What to do about it

H-12 Cheap Speculation & Declared Blast Radius makes previews and undo possible, which is what lets a person delegate without fear. H-15 Temporal Proprioception & Verification Gates puts verification gates before "done," so the final report holds up when someone checks it. H-02 Affirmative Null Observations makes sure the agent knows what actually happened, so it can say so.

## Related

Supervisory UX designs the monitoring and control moments inside this journey. Agent Experience designs the agent's side, and sets the ceiling on how honest the human side can be. Silent corner-cutting, an agent quietly claiming success it didn't reach, is the fastest way to destroy the trust this experience depends on.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/agentic-experience
