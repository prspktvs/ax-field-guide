# L-63 Calibration Gate

> A task counts only if its own reference solution passes its checks.

Before a bathroom scale leaves the factory, someone sets a test weight on it. It's labeled 10 kilograms. If the scale reads 10, it ships. If it reads 9.6, it goes back. Nobody debates the reading. They compare it with something whose answer is already known.

A calibration gate does the same for eval tasks. Before a task can count toward any score, its own reference solution runs against the environment the agent will see, and the task's checks grade that answer. If the reference fails its own checks, the task is broken: a fixture that didn't load, a check that reads the wrong field, a question the data can't answer. The gate drops the task before any agent is charged for it.

## In practice

The gate is a short loop that runs before the real eval:
for each task:
  load the task's seed state into the environment
  run the reference solution and record its answer
  apply the task's checks to that answer
  if any check fails: exclude the task and list it in the run report
`

In the harness behind Nearly Half Our Agent Failures Were Our Fault, this gate rejected 1 of 20 tasks in the GitHub short-task suite and passed all 20 for Stripe. That one rejection is a failure that never got charged to an agent.

Now the catch. In the same harness, a task about failed top-ups _passed_ its gate. Its seed state had never been applied, and its reference simply took the first failed top-up instead of the one the user had started. Its checks read their expected answer from that same reference run. The reference agreed with itself, so the gate saw nothing wrong, and 12 agent attempts that picked the right row were graded wrong.

Back at the factory, that's a test weight cast at 9.6 kilograms and labeled 10. Every scale calibrated against it passes, and every one is wrong.

## Why it matters

A gate is cheap, and it catches a whole class of broken tasks without anyone reading a transcript. But a gate proves a task is _consistent_, not that it's right. It tells you the reference and the checks agree, not whether either one matches what the prompt asks. A team that reads a passed gate as proof of a correct task stops reading failures, and that is when wrong tasks pile up unseen.

## What to do about it

Keep the gate, and close the loop it leaves open. Derive expected values independently of the reference run, from the fixture or by hand. Read back one seeded record before the run starts. Still re-derive a sample of failures from what the agent actually saw. The idea is the verification gate in H-15 Temporal Proprioception & Verification Gates turned on the test: an agent's "done" needs evidence, and so does a task's claim that it can be graded.

## Related

A gate exists to stop phantom agent errors, failures charged to the agent that really come from a broken task or grader. Whatever the gate misses, trace review can still catch, by reading failed sessions turn by turn. The top-up task shows grounding debt inside a harness: an unchecked assumption, here that the seed was applied, that every later step quietly built on.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/calibration-gate
