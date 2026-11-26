# L-20 World-Model Drift

> Divergence between the agent's internal beliefs and actual environment state.

Before satellite navigation, a ship's navigator used _dead reckoning_: start from a known position, apply speed, heading and elapsed time, and mark where the ship should be. Every hour adds a little error, from a current nobody measured or a wind that shifted. The plotted position and the true one slowly separate, and nothing on board announces it. The cure was a _fix_: a star sight or a landmark that snapped the chart back to reality.

Agents navigate by dead reckoning all the time. After one look at the environment, they update their picture from their own actions: "I created the branch, so it exists," "I set three replicas, so there are three." Meanwhile other actors work on the same environment: people, cron jobs, autoscalers, other agents. World-model drift is the growing gap between the agent's picture and the real state. The agent feels no doubt while it happens, which is what makes it dangerous.

## In practice

An infrastructure agent is testing a new release of a checkout service.

Trace: An infra agent reasoning about a deployment that changed under it
- T1 get_deployment("checkout") → { "replicas": 3, "image": "v41" } (A real fix on the environment.)
- T2 set_image("checkout", "v42") → ok. Agent: Checkout now runs v42 on 3 replicas. (A reasonable inference from its own action. While the agent works, an on-call engineer rolls back to v41 after an alert, and the autoscaler moves to 8 replicas.)
- T3 run_load_test("checkout") → p95 latency 1.9 s. Agent: v42 on 3 replicas is slow. (The agent attributes the latency to a version that is no longer running.)
- T4 post_report(channel="#releases") → posted. Agent: v42 regresses checkout latency. Recommend revert. (A wrong conclusion reaches people who will act on it.)

Notice that every call succeeded and every inference was sound. The world just didn't hold still, and nothing in the trace ever told the agent so.

## Why it matters

Drift turns correct reasoning into wrong conclusions, which makes it hard to spot in review: the logic checks out. It grows with session length and with the number of other actors on the system. In shared environments, such as production infrastructure, team repositories or a CRM used by forty salespeople, drift is the default state unless something keeps correcting it.

## What to do about it

H-01 Continuous State Anchoring is the navigator's fix delivered every turn: live state in the response or a status header, so the agent re-anchors without deciding to. H-04 Freshness & Context Half-Life stamps observations with their age, so the agent knows which beliefs are old enough to re-check before it acts on them.

## Related

Grounding debt counts what the agent never checked, while drift measures how wrong its picture has actually become. Temporal vertigo is confusion between old and new copies in the window, whereas drift needs no conflicting copy at all. Workspace contention is a major cause of drift in multi-agent systems, where parallel agents change shared state under each other.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/world-model-drift
