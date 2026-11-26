# L-18 Context Half-Life

> How quickly an observation decays into staleness relative to reality.

Open the fridge and you are juggling clocks without thinking about it. The milk is good for a week. The mustard is good for a year. The half avocado from lunch is good for about an hour. You don't throw everything out on the same day, because you roughly know how fast each thing spoils.

Tool results spoil too, each at its own rate. A repository's license will be the same next month. Its CI status might change in minutes. A queue's depth changes by the second. Context half-life is the name for that rate: how long an observation stays trustworthy before reality has probably moved on. The term comes from physics, where it means the time for half of a decaying substance to be gone. The agent's problem is that it can't see any of these clocks. Every result in the window looks equally fresh, whether it arrived two turns ago or forty.

## In practice

Picture an incident-response agent working a payments outage. Its context holds observations with very different shelf lives:

| Observation | Typical half-life | Safe to reuse 20 turns later? |
| `get_service_owner("payments")` | Months | Yes |
| `get_deploy_version("payments")` | Hours | Usually |
| `get_error_rate("payments")` | Minutes | No |
| `get_queue_depth("payments")` | Seconds | No |

A tool can carry its own clock, so the agent doesn't have to guess:
{
  "error_rate": 0.042,
  "observed_at": "2026-11-26T14:02:10Z",
  "volatility": "high",
  "refresh": "get_error_rate(service=\"payments\")"
}
`

The timestamp says how old the reading is, the volatility label says how fast this kind of value decays, and the refresh call makes re-checking a copy-paste.

## Why it matters

Short-lived observations used as long-lived facts are the main source of stale beliefs. An agent that reads the error rate, ships a fix, and then declares the incident resolved without reading it again is reasoning from a number older than its own change. Every decision built on an expired observation is a guess that looks like a fact.

## What to do about it

H-04 Freshness & Context Half-Life is named for this term: tag volatile observations with when they were taken, and invalidate them when newer state supersedes them. H-01 Continuous State Anchoring handles the fastest-decaying values by re-rendering them every turn, so the agent never has to remember to re-check.

## Related

Temporal vertigo is what the agent feels when decayed observations sit unmarked next to fresh ones. Grounding debt grows quietly as observations pass their half-life, because a fact that was verified becomes an assumption again. World-model drift is the resulting gap between what the agent believes and what is true.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/context-half-life
