# L-30 Gulf of Interpretation

> Difficulty judging from tool output whether an action succeeded.

You drop a letter into a mailbox. Did it land in the box or slip behind the flap? Will it be picked up today? The mailbox says nothing, so you trust it and walk away. Most of the time that works. For a tax return due tomorrow, you'd rather have a receipt.

Don Norman called this the _gulf of evaluation_: the effort it takes to work out, from what a system shows, whether your action did what you meant. The Guide calls the agent version the gulf of interpretation. It is the distance between what a tool returned and what the agent can safely conclude from it. Empty results are the famous case. Results that look like success and aren't quite are the subtler one.

## In practice

An agent deploys a fix and checks the response:
{ "status": "accepted", "deployment_id": "dep_5521" }
`

"Accepted" means the request was queued. It says nothing about whether the build passed, whether the new version is serving traffic, or whether it rolled back two minutes later. An agent that reads "accepted" as "deployed" tells the user the fix is live.

The same gap shows up in other shapes:

| Response | What the agent tends to conclude | What may be true |
| `{ "status": "accepted" }` | It's done | It's queued |
| exit 0 with warnings on stderr | It worked | It worked, with half the files skipped |
| `{ "updated": 48 }` on a 50-row batch | All rows updated | Two rows failed and nobody said which |
| `"ok"` | Something good happened | Nothing happened |

Each row answers "did the call return?" and leaves "did the world change the way I wanted?" open.

## Why it matters

A wide gulf doesn't stop the agent. It picks the most hopeful reading and builds on it. The Guide calls that pile of unchecked assumptions grounding debt. When the debt is finally called in, the agent's picture of the system and the real system have already parted ways, which the Guide calls world-model drift. For supervisors, it means the agent's "done" needs a manual check, which erases much of the time saved.

## What to do about it

A narrow gulf comes from responses that state the post-state, the condition of the world after the call. H-01 Continuous State Anchoring asks tools to report that post-state directly (`"serving": "v42"`, `"live_since": "14:02Z"`), so the agent doesn't infer it. H-02 Affirmative Null Observations covers the empty and quiet cases. H-11 Errors as Steering Prompts handles partial failure by naming what failed and the next valid call.

## Related

- The gulf of invocation is the outbound half of the same loop: turning intent into a valid call.

- Null observations are the response type where this gulf is widest, since several realities produce the same empty answer.

- Context half-life limits how long a crossing stays valid: a post-state the agent read ten turns ago may no longer be true.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/gulf-of-interpretation
