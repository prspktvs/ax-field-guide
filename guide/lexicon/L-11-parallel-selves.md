# L-11 Parallel Selves

> A single agent user forking into multiple concurrent sub-agents.

Imagine you could split into four copies of yourself to get the weekly shopping done faster. Each copy takes the same list to a different store. It sounds efficient until all four come home with milk, because nobody crossed it off. Two of them also used the same card and hit its limit at the checkout.

Agents can actually do this. An orchestrating agent can fork into several sub-agents, each with its own fresh context, all working at the same time on the same system. For a while, one user becomes several. The Guide calls them parallel selves.

Human software rarely plans for this. A person has one cursor and one tab in focus, and doesn't edit the same document from four laptops at once. Parallel selves share the environment and share nothing else. Each one has its own memory of the session, and none of them knows what the others just did.

## In practice

Here are two sub-agents asked to update different prices in the same file:

Trace: Two sub-agents editing one pricing file
- T1 [A] read_file("pricing.ts") → version 41
- T2 [B] read_file("pricing.ts") → version 41 (Both selves now hold the same snapshot. Neither knows the other exists.)
- T3 [A] write_file("pricing.ts", …) → ok, version 42
- T4 [B] write_file("pricing.ts", …) → ok, version 43 (B writes its whole copy over A's change. Every call succeeded, and A's price update is gone.)

Notice that nothing failed. The fix belongs in the tool: a write that takes `expected_version=41` can refuse B's call with "file is at version 42, changed by another session; re-read and merge." That turns a silent overwrite into a visible conflict.

## Why it matters

Parallelism multiplies speed, and it multiplies mistakes just as readily. Conflicting writes look like success, so they surface later as lost work. Results also have to come back to the orchestrator, usually as a short summary, and whatever a sub-agent verified but left out of its summary is lost. Tools designed for one careful user assume a single writer, and parallel selves break that assumption without anyone noticing.

## What to do about it

H-10 Poka-Yoke Boundaries checks preconditions such as the expected version inside the call, so conflicts are caught before they land. H-14 Memory Metabolism treats sub-agents as isolated workspaces that hand back structured results, which keeps forking useful and limits what gets lost on the way back. H-02 Affirmative Null Observations makes every write report what it changed, so an overwrite is visible in the response.

## Related

Workspace contention is the conflict that arises when parallel selves change shared state at the same time. Handoff loss is what disappears when a sub-agent's work is summarized back to the orchestrator. The 1D temporal ribbon explains why each self is blind to the others: it only knows what is in its own stream.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/parallel-selves
