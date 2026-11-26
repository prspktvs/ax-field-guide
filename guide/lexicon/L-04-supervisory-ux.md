# L-04 Supervisory UX

> The human principal's interface for monitoring, steering and auditing agents.

A driving instructor's car has a second brake pedal on the passenger side. The student drives. The instructor watches the road, says "left at the lights," and keeps a foot near that pedal. Good instructors rarely press it. They need to know it works, and they need to see trouble early enough to use it in time.

Supervisory UX is the instructor's side of the car in an agentic product. It's the set of views and controls a person uses to monitor an agent's work, steer it mid-task, approve risky steps and audit what happened afterwards. The Guide calls that person the human principal: the one the agent acts for, and who answers for the outcome.

Supervisory UX is a part of the broader agentic experience, the whole journey of delegating to an agent. It's the part where the person is watching or holding the brake. AX, by contrast, designs the student's controls: the tools the agent itself uses.

## In practice

The approval prompt is where supervisory UX most often goes wrong. Here is a common version:
The agent wants to run run_sql. Allow?   [Yes] [No]
`

The person has no idea what they're approving, so they either refuse everything or approve everything. Here is a version that lets them decide in a few seconds:
run_sql on production / orders
DELETE FROM orders WHERE status = 'test'
Dry run matched 1,204 rows. Not reversible.
[Approve]  [Edit query]  [Deny]
`

Notice where the useful parts come from. The target, the dry-run count and "not reversible" all have to be declared by the tool. Good supervisory UX needs tools that report their own risk.

## Why it matters

The supervisor's attention is the scarcest resource in the system. Ask for approval on every harmless read and people learn to click Yes without reading, which is worse than no gate at all. Ask for nothing and the first surprise is a production incident. Supervisory UX is how you spend that attention only where it counts, and how you make an agent's work auditable after the fact.

## What to do about it

H-12 Cheap Speculation & Declared Blast Radius has each tool declare its risk and reversibility and offer a dry run, so the harness can ask for approval only on actions that deserve it. H-15 Temporal Proprioception & Verification Gates tracks turns, budget and retry loops, which are also exactly the signals a person wants on a monitoring screen.

## Related

Agentic experience is the full human journey that supervisory UX is one part of. The Triad explains why a terse response that helps the agent can starve the supervisor of detail. Productive vs. dead friction is the line between an approval that protects something and one that only trains people to click Yes. Trace review is the audit half of supervision, done systematically.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/supervisory-ux
