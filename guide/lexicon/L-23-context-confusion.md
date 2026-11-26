# L-23 Context Confusion

> Irrelevant schemas or documents misleading the agent's tool selection.

You need a drywall screw, and the hardware store aisle has forty kinds. The boxes for drywall screws and wood screws use the same font, the same blue and nearly the same photo. You walk out with the wrong box. More choice made the right one harder to pick.

Context confusion is the agent version of that aisle. Every tool definition in the window is an option the agent weighs, and every document pasted in is a candidate source. When options look alike, or a loaded document describes a different system than the one at hand, the agent picks the wrong one. It knows exactly what it wants to do. It chooses the wrong means.

## In practice

A support agent has three servers connected: the helpdesk, the engineering issue tracker and the internal wiki. Here is part of its tool catalog:
search_tickets   Search tickets by keyword.
search_issues    Search issues by keyword.
search           Search pages.
create_ticket    Create a ticket.
create_issue     Create an issue.
`

A customer reports a bug. The agent should log a helpdesk ticket with the customer's contact details. It calls `create_issue` instead, and the customer's name and email land in the engineering tracker, which by company policy must never hold customer data. Nothing in the catalog told the two tools apart, so the agent picked one.

Here are the same two tools with descriptions that say when to use them, and when not to:
create_ticket   Log a problem reported by a customer. Stores customer contact details.
create_issue    Engineering backlog only. Never include customer data; pass ticket_id instead.
`

The tracker tools could also stay unloaded until the task actually involves engineering work, which removes the near-twin entirely.

## Why it matters

Wrong picks usually succeed. The call is valid, so no error fires, and the result lands in the wrong system: a ticket in the tracker, a refund issued through the test account, an answer quoted from last year's policy document. Each new server or document makes this more likely, because it adds near-neighbors to every choice the agent makes.

## What to do about it

H-07 Local Handles & Progressive Disclosure keeps toolsets and documents out of the window until the task enters their territory, so there are fewer wrong options to pick. H-05 Align with Interface Priors asks for names and descriptions that cue the right expectation, with explicit "use this when" and "not for" lines where two tools sit close together.

## Related

Tool-schema bloat is the usual source, since a big catalog adds confusable options as well as tokens. Norman tools mislead on their own, whereas confusion can arise from tools that are each fine but too alike together. Context distraction loses the goal, while confusion keeps the goal and picks the wrong means. Context poisoning works through a false fact, and confusion works through true but irrelevant material.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/context-confusion
