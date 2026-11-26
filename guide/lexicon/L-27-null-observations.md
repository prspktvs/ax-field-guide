# L-27 Null Observations

> Empty results or silent successes requiring explicit scope confirmation.

In the Sherlock Holmes story "Silver Blaze," the clue that solves the case is a dog that did not bark in the night. The silence meant something only because Holmes knew two things: the dog was there, and it would have barked at a stranger. Without those, the silence would have meant nothing at all.

Agents meet silent dogs on almost every task. A search returns nothing. An update says "ok" and shows no record. A command exits cleanly with no output. A webhook never arrives. Each of these is a null observation, and each one is evidence only if the agent can tell that the check could have fired. That is the deeper question behind every empty result: could this tool have found the thing if it existed? A search whose date window excludes the target, a monitor with no rules configured, or a timeout quietly turned into an empty list are all dogs that were never in the yard.

## In practice

A monitoring agent checks a service before approving a deploy. Here are two responses from the same alert tool. Both are empty, and they mean opposite things:
{ "firing": [], "rules_evaluated": 12, "window": "15m", "service": "api" }
{ "firing": [], "rules_evaluated": 0,  "window": "15m", "service": "api" }
`

The first is a real all-clear: twelve rules looked and found nothing. The second says nobody is watching, because no alert rules exist for this service. A bare `[]` collapses both into the same two characters, and the agent approves the deploy either way.

The useful habit for tool designers is to list the kinds of nulls a tool can produce:

- **Empty reads**: `[]`, `""`, `null`, which need the scope that was searched.

- **Quiet writes**: `{}`, `200 OK`, which need the post-state, such as how many records changed.

- **Silent commands**: exit 0 with no output, which need a one-line summary of what happened.

- **Absent events**: a message or callback that never came, which needs a timeout that says how long the agent waited and for what.

## Why it matters

Null observations feed "nothing to do" decisions, and those rarely get reviewed. An agent that concludes "no alerts, service healthy" closes the loop, and nobody looks closely at a non-event. That makes nulls the quietest route from a design gap to a production incident.

## What to do about it

H-02 Affirmative Null Observations is the law for this phenomenon: every empty or quiet response states its scope, its sensitivity and its post-state. H-11 Errors as Steering Prompts makes sure a failure never arrives disguised as an empty success, so a timeout reads as a timeout.

## Related

The gulf of interpretation is widest at a null observation, because many different realities produce one identical response. Thrash traps are the other common reaction to an unexplained null: the agent retries variations of a query that was never the problem. Token scent turns a null into a direction, by pointing at where the answer might be instead.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/null-observations
