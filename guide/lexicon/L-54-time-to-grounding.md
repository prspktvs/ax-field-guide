# L-54 Time-to-Grounding

> Turns required for agent beliefs to align with live reality.

Before satellite navigation, a ship's navigator worked by _dead reckoning_: last known position, plus speed, heading and time elapsed. The estimate drifted with every hour of current and wind nobody measured. Then the navigator took a star sight, and the ship's position on the chart jumped to where it really was. Everything plotted between the drift and the fix was built on the wrong spot.

Agents navigate the same way. They read a fact, then carry it forward in context as if it stays true. When the world changes underneath them, a deploy fails or a colleague edits the file, the agent keeps reckoning from the old reading. Time-to-grounding is the number of turns between reality changing and the agent's beliefs catching up.

## In practice

You need the trace and a log of what happened in the environment, with timestamps. Then:

- **Pick the fact.** Choose one fact the task depends on, such as a deploy status, a file's contents, or an account balance.

- **Start the clock** at the first turn after that fact became true. For facts that were already true at session start, that is turn one.

- **Stop the clock** at the first turn whose tool result shows the agent the live value and whose next move is consistent with it.

Count the turns in between. Also count the stale actions: turns in that window where the agent acted on the old belief.

Here is an illustrative release session. The environment log shows the deploy failed just after T2.

Trace: A release agent watching a deploy
- T1 get_deploy(id="d-311") → { "status": "rolling" }. Agent: The deploy is rolling out.
- T2 wait(seconds=60) → { "ok": true } (The deploy fails during this wait. The clock starts at the next turn.)
- T3 run_smoke_tests(env="prod") → { "passed": 41, "failed": 0 }. Agent: The new version passes. (Stale action 1. The tests ran against the old version, which was still serving.)
- T4 post_status(channel="#release", text="v2.4 live, smoke green") → { "sent": true } (Stale action 2. A wrong claim reaches the team.)
- T5 get_deploy(id="d-311") → { "status": "failed", "rolled_back": true }. Agent: The deploy failed. Correct the status post. (The clock stops here.)

Time-to-grounding is 3 turns (T3 through T5), with 2 stale actions. Notice that no tool lied. The smoke-test response simply didn't say which version it tested.

## Why it matters

Every turn spent on a stale belief can produce a wrong action, and the wrong actions are what you pay for. A short time-to-grounding with zero stale actions is fine. A long one with a write in the window is an incident.

## What to do about it

H-01 Continuous State Anchoring has every response carry the live state it touched, so the smoke-test result would have said `version: v2.3` and the clock would have stopped at T3. H-04 Freshness & Context Half-Life tags volatile observations with their age, so the agent knows when a reading needs refreshing.

## Related

The gap being measured is world-model drift, and the stale actions built on it add to grounding debt. How fast a given fact goes stale is its context half-life.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/time-to-grounding
