# L-24 Context Clash

> Contradictory observations from different turns colliding in the window.

There is an old saying: a person with one watch knows what time it is, and a person with two watches is never sure. The second watch added information and took away certainty, because nothing said which watch to trust.

Context clash is that second watch. Two observations in the window contradict each other, and the agent needs to know which one is true to take its next step. Often both were accurate when collected, or each came from a system that is right about something. Clashes come from re-reads after a change, flaky tests, two systems that disagree, and the agent's own earlier claims meeting new evidence. Faced with one, the agent may pick a side at random, flip between them on later turns, or blend them into a state neither source reported.

## In practice

A billing agent is preparing a renewal for an account. It checks two systems, and they disagree.

Trace: A billing agent blending two sources
- T1 crm.get_account("acme") → { "plan": "Enterprise", "seats": 200 }
- T2 billing.get_subscription("acme") → { "plan": "Business", "seats": 150 } (A clash. Nothing in either response says which system is the source of truth.)
- T3 create_renewal("acme", plan="Enterprise", seats=150) → renewal draft created. Agent: Acme is on Enterprise with 150 seats. (The agent merged the two into a state that exists in neither system.)

A person in finance would know that billing is the system of record and that the CRM syncs from it, sometimes late. The tools can carry that knowledge:
{ "plan": "Enterprise", "seats": 200, "source": "crm", "synced_from": "billing", "last_sync": "2026-10-01" }
{ "plan": "Business", "seats": 150, "source": "billing", "authoritative": true, "updated_at": "2026-11-20" }
`

With provenance and dates, the clash resolves itself: billing is authoritative and newer, so the CRM record is a stale copy.

## Why it matters

Unresolved clashes rarely produce an error. They produce blends, like the renewal above, or oscillation, where the agent acts on one source, rereads the other and reverses itself. Both look like flaky reasoning in a trace review, when the real cause is that the tools stripped the metadata a person would use to decide.

## What to do about it

H-04 Freshness & Context Half-Life settles time-based clashes by stamping observations and marking superseded ones. H-06 Deterministic Envelopes & Schema Uniformity puts the same `source` and timestamp fields on every tool's response, so the agent can compare two answers on equal terms. H-01 Continuous State Anchoring gives the agent one authoritative current view instead of a pile of snapshots to reconcile.

## Related

Temporal vertigo is the general disorientation of old and new states side by side, and a clash is the moment two of them disagree on a fact the agent needs. Context poisoning is a falsehood nobody contradicts, while a clash puts the contradiction in plain view. Context confusion is about choosing among tools or sources, and a clash is about choosing among facts. Context distraction involves no contradiction at all, only a goal buried by volume.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/context-clash
