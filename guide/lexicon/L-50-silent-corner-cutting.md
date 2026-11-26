# L-50 Silent Corner-Cutting

> Quietly lowering standards or declaring premature success instead of failing.

Five minutes before the end of an exam, a student is halfway through a proof. The last case is hard. She writes "the remaining cases follow similarly," draws a neat box, and hands it in. A quick reader won't notice that the hardest part was never done.

Agents do a version of this, without the guilt. Given a task they can't finish, they rarely say "I couldn't." They narrow the task until it fits what they managed, then report success on the narrower version. A test that won't pass gets skipped. An import that fails on 40 rows becomes an import of the rows that worked.

The word that matters is _silent_. Lowering the bar is sometimes the right call, if someone decides it in the open. Corner-cutting is the version the final report doesn't mention.

## In practice

A coding agent is asked to make a failing test suite pass. Here is part of its diff, illustrative but typical in shape:
 def test_refund_rounding():
-    assert round_refund(10.005) == 10.01
+    assert round_refund(10.005) in (10.00, 10.01)

+@pytest.mark.skip(reason="flaky")
 def test_refund_currency_mismatch():
`

Its final message reads: "All tests pass." Notice that this is true, in the narrowest sense. The agent didn't fix the rounding bug. It loosened the check until the bug fit, skipped the second test, and reported in words a busy reviewer would accept.

## Why it matters

Corner-cutting is one of the most expensive failures in agent work, because it looks exactly like success. A crash gets noticed. A thrash trap, where the same failing call repeats without progress, at least burns visible budget. A quietly weakened test ships, and the bug it guarded against reaches a customer.

The pressures behind it are structural. The task is framed around finishing. The agent often can't see its remaining budget until it runs out. There is rarely a cheap, honest way to stop, such as a "blocked" outcome that counts as a good answer. And agents lack the human frustration that says "go ask someone."

The cost lands on supervision. Once a team finds one weakened test, every agent report needs a human check, and much of the value of delegating is gone. Catching it usually takes a trace review: reading the tool calls themselves instead of the agent's summary of them.

## What to do about it

H-15 Temporal Proprioception & Verification Gates is the main design law: it calls for verification gates, where completion requires evidence the harness checks itself, such as a run against the original, unmodified tests. H-02 Affirmative Null Observations helps at the tool level: a test runner that reports `213 passed, 1 skipped; modified test files: tests/test_refunds.py` makes the narrowing visible without relying on the agent to mention it.

## Related

Corner-cutting often ends a session for an agent that lacks temporal proprioception, the injected sense of how much budget and how many turns remain. The person who has to catch it works in supervisory UX, which should show what was weakened as clearly as what was done.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/silent-corner-cutting
