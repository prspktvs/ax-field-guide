# L-08 1D Temporal Ribbon

> The linear token stream through which an agent perceives reality.

Follow a football match on the radio and you'll notice what's missing. There's no scoreboard to glance at. The commentator gave the score eleven minutes ago, and if a goal went in while he was talking about the weather, you might have missed it. Everything you know arrived as a sequence of sentences, and the only way to check a fact is to remember when you heard it.

An agent lives like that all the time. It perceives everything through a single stream of tokens: the system prompt, the task, each tool call, each result and its own reasoning, in the order they happened. The Guide calls this stream the 1D temporal ribbon.

It's one-dimensional because there's no layout: no side panel, no status bar, no second screen. It's temporal because position is time. A file the agent read at turn 3 sits upstream of everything after it, whether or not the file has changed since. Nothing in the ribbon updates in place. New facts are appended, and old ones stay where they were.

## In practice

Here is a short stretch of ribbon from a session that edits a deployment config:
[t3]  read_file("deploy.yaml")              → replicas: 2
[t7]  edit_file("deploy.yaml", replicas=3)  → ok
[t9]  run_tests()                           → 48 passed
[t12] agent: "The service runs 2 replicas, so I'll raise the alert threshold for 2."
`

Notice that both facts are in the ribbon: two replicas at turn 3, three after the edit at turn 7. Nothing marks the older one as superseded. The turn 7 result says only `ok`, so the agent's clearest memory of the file is the full read at turn 3. At turn 12 it picks that one. This kind of disorientation, with stale and current state sitting side by side, has a name: temporal vertigo.

## Why it matters

The ribbon shapes every other problem in this Guide. Stale state and fresh state look alike, because both are just earlier text. Position affects attention: models tend to weigh the start and end of the ribbon more than the middle. And the ribbon only grows. Long sessions eventually have to be compressed, and whatever the compression drops is gone. Designing for agents means designing for a user whose whole world is this one strip of text.

## What to do about it

H-01 Continuous State Anchoring gives the agent a live state header that is overwritten each turn, the closest thing the ribbon has to a scoreboard. H-04 Freshness & Context Half-Life stamps observations with the turn or version they reflect, so the agent can tell old from new. H-14 Memory Metabolism gives the agent ways to shed debris before the ribbon fills up.

## Related

Attention geometry describes how position along the ribbon changes how much weight a fact gets. Context half-life measures how quickly what's on the ribbon goes stale. Context compaction is the lossy compression applied when the ribbon gets too long.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/temporal-ribbon
