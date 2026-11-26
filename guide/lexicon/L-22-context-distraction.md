# L-22 Context Distraction

> Accumulated history drowning out the core objective and instructions.

You walk into the kitchen to get scissors. On the way you notice the dishwasher has finished, so you unload it. Under a plate is a bill, so you pay it on your phone. Then a text comes in. Twenty minutes later you are back at your desk without scissors. Every step was reasonable. The errand got buried under everything you saw along the way.

Context distraction is the agent version. The history in the window is real and mostly relevant, but there is so much of it that it overshadows the goal and the standing instructions. The agent starts responding to the history instead of the task: it repeats the pattern of recent turns, or keeps polishing a side thread because the last ten results were about it. Long sessions are the most exposed, because the goal was stated once and the history grows every turn.

## In practice

A research agent gets a clear brief at turn 1:
Find 3 SOC 2 audit vendors under $30k per year. Output: a comparison table.
`

By turn 40, the window holds dozens of vendor pages. Several of the recent ones discuss penetration testing, an add-on many audit firms sell. Here is the agent's reasoning at turn 41:
Vendor B's pentest bundle is cheaper per test than Vendor D's.
Next: check Vendor F's pentest pricing for a fair comparison.
`

Notice that nothing here is false. The pentest pricing is real and the comparison is careful. But the brief is one line, the pentest material is thousands of tokens and all of it recent, and the table the user asked for still has zero rows.

## Why it matters

Distraction produces work that looks productive. It burns budget, and the final deliverable often answers a nearby question nobody asked. A supervisor tends to catch it late, because each turn looks sensible on its own. The failure only shows when you compare the last ten turns with the first message.

## What to do about it

H-01 Continuous State Anchoring re-renders the goal and its done criteria in a short state block at the end of every turn, so the brief stays as loud as the latest result. H-15 Temporal Proprioception & Verification Gates shows elapsed turns and budget next to progress ("turn 41 · 0 of 3 vendors in the table"), which makes the drift visible to the agent itself. H-14 Memory Metabolism compacts old exploration into findings, so the pile that does the drowning gets smaller.

## Related

Attention entropy is the general decay of a long session, and distraction is the specific symptom where the goal fades. Context poisoning needs something false in the window, while distraction happens with everything true. Context confusion keeps the goal and picks the wrong tool or source, whereas distraction loses the goal itself. Context clash involves a contradiction, and distraction involves none.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/context-distraction
