# L-51 Trajectory Map

> Five-phase session arc: orient, explore, act, verify, report.

A good line cook works every ticket in the same order. Read the ticket, check the station, cook, taste, plate. Skip the tasting and a salty sauce goes out. The order of the steps tells the chef where a dish went wrong before anyone tastes it.

Agent sessions have the same shape. The agent first works out where it is (orient), then looks for what the task needs (explore), changes something (act), checks that the change took (verify), and tells its human what happened (report). The Trajectory Map is that five-phase arc, used as a ruler. Lay a real session against it and the places where it bent, stalled or skipped a step become visible.

## In practice

To map a trace, tag every turn with one phase. A turn here is one tool call plus its result. Tag by what the call does for the task:

- **Orient:** reads about the workspace in general, such as listing projects, reading a README, or checking who the agent is logged in as.

- **Explore:** reads aimed at this task, such as opening the failing test or searching for the function it calls.

- **Act:** any call that changes state.

- **Verify:** a read or a run that checks the result of an earlier act.

- **Report:** the final message to the human.

Here is an illustrative coding session, asked to fix one failing test, mapped turn by turn:

| Turn | Call | Phase |
| T1 | `list_files(".")` | orient |
| T2 | `read_file("CONTRIBUTING.md")` | orient |
| T3 | `run_tests("tests/test_invoice.py")` | explore |
| T4 | `read_file("billing/invoice.py")` | explore |
| T5 | `edit_file("billing/invoice.py", …)` | act |
| T6 | report: "Fixed the rounding bug." | report |

Notice what is missing. The session goes straight from act to report, and nobody re-ran the test. The map makes that gap obvious.

## Why it matters

Each phase fails in its own way. A long orient phase means the workspace is hard to read on arrival. Explore that keeps circling means search results give poor hints. A missing verify phase means the agent declared success without checking, the habit the Guide calls silent corner-cutting. Fixing the right thing starts with knowing which phase broke.

## What to do about it

Use the map as the skeleton of every trace review. For a missing or weak verify phase, H-15 Temporal Proprioception & Verification Gates adds explicit verification gates so the agent can't report until it has checked. For a bloated orient phase, H-09 Executable, Just-in-Time Micro-Docs puts the essentials where the agent needs them on its first turn.

## Related

The time spent in the orient phase is measured as orientation cost. Long unbroken runs through explore, act and verify are what momentum counts. Tagging turns with phases is the first step of a trace review. A trace that loops inside one phase without progress is usually a thrash trap.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/trajectory-map
