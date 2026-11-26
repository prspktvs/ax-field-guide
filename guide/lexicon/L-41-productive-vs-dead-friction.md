# L-41 Productive vs. Dead Friction

> Protective gates on destructive actions versus pointless blocks on safe reads.

A hospital ward has a monitor that beeps when a patient's oxygen drops. It also beeps when a sensor slips, when a patient rolls over, and when a battery runs low. After a few weeks the nurses stop jumping at the beep. Clinicians have a name for this: _alarm fatigue_. The alarm that matters is still there. It just no longer gets the attention it was built to get, because the others taught everyone to ignore it.

Agent harnesses make the same mistake with approvals and limits. Friction is anything that slows an action down: a confirmation prompt, a required dry run, a rate limit, a typed confirmation of a record count. Productive friction sits in front of actions that are wide or irreversible, and it gives the human or agent something useful to check. Dead friction sits in front of actions that can't hurt anyone, such as reading a file or listing tickets. It costs time, protects nothing, and wears down attention for the gates that do matter.

## In practice

Here is one harness's approval policy, before and after sorting friction by what each tool can actually do:

| Tool | Before | After |
| `read_file`, `search_logs` | Ask human every call | Run freely |
| `edit_file` (in a git working tree) | Ask human every call | Run freely, and show the diff at review |
| `run_migration` | Ask human every call | Require `dry_run` first, then ask human with the row count |
| `send_email` to customers | Ask human every call | Ask human with the full rendered message |

In the "before" column every gate looks the same, so the human learns to approve without reading. In the "after" column only two gates remain. Each one shows the specific thing worth checking, so the approval actually means something.

## Why it matters

Dead friction fails twice. It makes the human a rubber stamp, so the approval that should have stopped a bad migration gets clicked through with the other forty. It also pushes the agent to route around it: if `read_file` needs approval and a shell tool doesn't, a capable agent will run `cat` instead, and now reads happen through the least controlled path.

## What to do about it

H-12 Cheap Speculation & Declared Blast Radius asks each tool to declare its risk and reversibility, so friction can scale with the action instead of being applied everywhere. H-13 Explicit Trust Boundaries marks the other place friction earns its keep: actions taken right after the agent read untrusted content, where an injected instruction could be steering it.

## Related

- Blast radius is the input that sorts the two kinds: how far an action reaches and whether it can be undone.

- Supervisory UX is where productive friction lives, in an approval prompt that tells the human exactly what will change.

- Momentum is what dead friction destroys, breaking runs of useful work with pauses that protect nothing.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/productive-vs-dead-friction
