# L-62 Phantom Agent Error

> A failure charged to the agent that comes from a broken task, grader or fixture.

Tuesday, 9:15 a.m. A student gets her chemistry quiz back with question 7 marked wrong. She reworks it three times, gets the same answer each time, and spends the evening rereading the chapter on molar mass. On Thursday the teacher admits the answer key had a typo.

The student was graded against a broken key, and the red mark looked exactly like a real mistake. Agent evals fail the same way. A task's fixture never loaded, a rubric asks for something the prompt never did, a judge waves a wrong number through, or a mock returns data the real API never would. The failure lands on the agent's score, and nothing in the score says it came from the test.

## In practice

In Nearly Half Our Agent Failures Were Our Fault, one task asked the agent to find the failed top-up that the user had started, then retrieve its full record. Here is one of its failed attempts, laid out next to the reference solution it was graded against:
Prompt:     Find the failed top-up initiated by the user, then retrieve its full record.
Agent:      read the failed top-ups, checked who started each one, answered topup_18
Reference:  took the first failed top-up, topup_16 (initiated_by: "stripe")
Grade:      FAIL
`

Notice which side skipped a step. The agent did what the prompt asked. The reference didn't, because the task's seed state had never been applied to the mock, and the grader trusted the reference. That one task produced 12 failed attempts.

When the authors read all 41 failures in that test one transcript at a time, 19 said nothing about the agent: those 12, plus 7 where the answer was right but the rubric wanted a different call to get there. In a second suite, fixing two checks that demanded totals the prompt never asked for flipped 15 attempts to pass, and none to fail.

## Why it matters

Your evals decide what you fix next. A phantom error sends a team to rewrite tool descriptions, or to price a bigger model, for a problem it _doesn't have_. It can also bury an interface change that worked, or make a bad one look good. The errors run in both directions, too: the same post describes a wrong total that passed because a judge called it equivalent.

## What to do about it

No heuristic covers the eval harness itself, so the method is careful reading. Before you count a failure, recompute its answer from the data the agent actually received. The post closes with six checks worth copying, from confirming that seed state was applied to grading only what the prompt asks. The spirit matches the verification gates in H-15 Temporal Proprioception & Verification Gates: a claim of "failed" deserves the same evidence check as an agent's claim of "done."

## Related

The method that finds phantom errors is trace review, reading a session's tool calls and reasoning turn by turn, pointed at the test as well as the agent. A calibration gate, which runs each task's own reference solution through its checks, catches some broken tasks before they reach a score. The mirror image is a judge doing silent corner-cutting, quietly lowering the bar and passing a wrong total as a success.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/phantom-agent-error
