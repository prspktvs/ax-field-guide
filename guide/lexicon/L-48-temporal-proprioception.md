# L-48 Temporal Proprioception

> Injected awareness of elapsed turns, budget consumed and retry counts.

Close your eyes and touch your nose. You can, because your body keeps reporting where your arm is without you looking. That sense is called _proprioception_. People have a similar sense for effort over time. Twenty minutes on hold, you know it has been too long without checking a clock. On the fourth try at a jammed key, you already feel that a fifth won't help.

An agent has none of this by default. It perceives its session as a stream of text, and turn 40 looks much like turn 4. Nothing in that history says "this is the fourth identical failure" or "you've spent 80% of the budget." The agent would have to count back through its own window, which models do unreliably. Some facts aren't in the window at all: tokens, dollars and minutes spent live in the harness.

Temporal proprioception is that missing sense, supplied from outside. The harness or the tools tell the agent where it stands in time, effort and repetition.

## In practice

Here is an illustrative status block a harness injects at the top of each turn, replacing the previous one:
[session] turn 38 of ~50 · tokens 412k of 500k · 26 min elapsed
[repeats] run_tests: 4 calls, same failure (test_refund_rounding)
[task]    3 of 5 acceptance checks passed
`

Notice that the agent couldn't reliably produce any of these lines itself. The first is invisible from inside the session. The second turns a loop the agent is stuck in into a fact on the page. The third measures progress by checks, not by the agent's impression.

## Why it matters

Without a sense of time, agents fail in two opposite directions. Some keep trying the same thing, repeating near-identical calls that make no progress: a thrash trap. Others run until a hard limit, then wrap up in a hurry and report success on unfinished work. That quiet lowering of the bar is silent corner-cutting.

Both come from the same gap. A person feels frustration and fatigue, and those feelings prompt them to stop, step back or ask for help. An agent needs the same signal as data. A budget only works if the agent can see it.

## What to do about it

This entry describes the sense. H-15 Temporal Proprioception & Verification Gates is the design law for building it: inject turn, budget and repetition counters, and pair them with verification gates so that running low on budget can't turn into declaring victory. H-01 Continuous State Anchoring supplies the delivery mechanism: a status block overwritten each turn instead of appended, so the current numbers are always in one place.

## Related

Agents lack this sense because of the 1D temporal ribbon: a single stream of tokens with no clock attached. Don't confuse it with temporal vertigo, which is confusion about which past state is current, not about how much has elapsed. The positive counterpart is momentum, a streak of productive turns, and proprioception is how an agent notices that streak breaking.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/temporal-proprioception
