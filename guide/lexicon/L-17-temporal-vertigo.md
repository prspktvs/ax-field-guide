# L-17 Temporal Vertigo

> Disorientation from stale past states coexisting beside live state.

Look up on a clear night and the sky shows you many moments at once. The moonlight is about a second old. Light from some stars left them thousands of years ago. Every point looks equally present, and nothing in the view tells you which is which.

An agent's context window looks like that sky. A file read at turn 3 and the same file read at turn 19 both sit in the window, both formatted the same, both looking current. An edit at turn 7 changed the file between them, and the only record of that is a short "ok." Temporal vertigo is the disorientation this produces: the agent has several versions of the world in view and no reliable sense of which one is now. Each version was true when it was captured. The question the agent can't answer is which one is current.

## In practice

A coding agent is tuning a service timeout. This is roughly what its context holds, in order:
read_file("config/app.yaml")   → 60 lines ... timeout_ms: 3000 ...
edit_file("config/app.yaml", old="timeout_ms: 3000", new="timeout_ms: 5000")   → ok
read_file("config/app.yaml")   → 60 lines ... timeout_ms: 5000 ...
`

At turn 24, the agent writes in its summary that the timeout is 3,000 ms, and its next edit tries to match the string `timeout_ms: 3000`, which no longer exists. The edit fails and the agent retries twice. Nothing in the window ranked the two reads, and this time the older one won.

Here is the second read with a freshness stamp, and the first one folded away:
read_file("config/app.yaml")   → [superseded by turn 19 read]
read_file("config/app.yaml")   → read at turn 19 · after your edit at turn 7 · timeout_ms: 5000
`

The value is the same. What changed is that the agent can now tell present from past.

## Why it matters

Vertigo mistakes look like hallucinations, but the agent is quoting a real value, just an old one. That makes them harder to catch in review. They also cause mechanical failures: edits built from a stale copy fail to match, and the retries burn turns and add yet more versions to the window.

## What to do about it

H-04 Freshness & Context Half-Life is the direct fix: stamp observations with the turn or version they came from, and fold or invalidate the ones a newer read supersedes. H-01 Continuous State Anchoring goes further for state that changes often, keeping one live copy at the end of the window instead of a history of snapshots.

## Related

Context half-life describes how fast each observation goes stale, and vertigo is what happens when stale ones stay in the window unmarked. Context clash is the sharper moment when two observations disagree on a fact the agent needs right now. Vertigo often causes it, but clashes also come from flaky tools and systems that disagree. World-model drift needs no conflicting copies at all: the agent's beliefs fall behind a world that changed without telling it.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/temporal-vertigo
