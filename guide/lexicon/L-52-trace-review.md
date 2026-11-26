# L-52 Trace Review

> Inspecting reasoning and tool logs to uncover interface friction.

A football coach doesn't learn much from the final score. On Monday morning she watches the game tape, pausing on the play where the left side of the defense drifted the wrong way. Most of the time the cause is something the players couldn't see: a signal from the sideline that looked like a different call.

Agent teams have their own game tape. Every session leaves a log of tool calls, results and the agent's reasoning between them. A trace review means reading that log turn by turn and asking, at each step, what the agent knew and why it did what it did. Usability researchers will recognize the method. In _think-aloud testing_, a participant narrates their thoughts while using a product, and the researcher notes where they hesitate or misread the screen. An agent's reasoning is a think-aloud transcript it writes for free, on every run.

## In practice

A review has four steps:

- **Sample.** Pull 10 to 20 traces, including successes, since many failures pass as success.

- **Map.** Tag each turn with its phase: orient, explore, act, verify or report.

- **Mark breakdowns.** Flag every turn where the agent guessed, retried, re-read something it already had, or drew a conclusion the result didn't support.

- **Attribute.** For each breakdown, ask whether a better tool response would have prevented it. If yes, it is an interface finding.

Here is a short excerpt from an illustrative scheduling agent, annotated the way a reviewer would:

Trace: Booking a room for a team meeting
- T1 find_rooms(capacity=8, date="2026-12-03") → [{ "id": "R12" }, { "id": "R14" }]. Agent: Two rooms are free. Book the first one. (The rooms come back without times. The agent can't tell whether they are free all afternoon or only in the morning.)
- T2 book_room(room="R12", start="14:00") → { "error": "conflict" }. Agent: Try the other room. (The error doesn't say what conflicts, so the next call is a guess.)
- T3 book_room(room="R14", start="14:00") → { "status": "booked" } (Success on the second try. The session passed, but it cost a wasted turn.)

The final booking succeeded, so a success-rate dashboard shows nothing wrong. The review found two interface findings in three turns: a search result missing the field the agent needed, and an error that gave no next step.

## Why it matters

Aggregate metrics tell you that something got worse. Only traces tell you why. A trace review also separates model problems from interface problems, which decides whether the fix is a new model, a new prompt, or a better tool response. Of the three, the tool response is usually the cheapest to change.

## What to do about it

Every heuristic page in this Guide ends with a "Spot it in your traces" section, which works as a tagging guide for reviewers. Breakdowns after errors map to H-11 Errors as Steering Prompts. Breakdowns after empty or partial results map to H-02 Affirmative Null Observations.

## Related

The trajectory map gives every review its skeleton of five phases. Reviewers measure orientation cost and momentum directly from the turns they tag. Success that quietly skipped a check, called silent corner-cutting, is the failure most often found only by reading the trace.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/trace-review
