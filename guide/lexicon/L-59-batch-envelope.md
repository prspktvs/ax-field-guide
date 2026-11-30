# L-59 Batch Envelope

> One call carrying several independent calls to any tools, with a result or error per item, in order.

Think about the last time you ordered for a table of four. You didn't call the waiter over four times. You gave one order, and the dishes came back one by one, each to the right seat. If the kitchen was out of the sea bass, the waiter told you about that dish, and the other three still arrived.

Many agent tools only take the four-trips version. Each call carries one request, and every call costs the agent a full turn: write the call, wait, reread the growing context, decide again. The Guide calls that overhead the round-trip tax. When the agent already knows its next four reads, paying it four times buys nothing.

A batch envelope is the table order. One call wraps several independent calls, to any tools, and the response returns one result or one error per item, in the order sent. It differs from a batch form of a single tool, like `get_invoices(ids=[…])`, which covers only that tool. It also differs from a packaged routine, one call that runs a whole multi-step task. A routine supplies the plan. An envelope carries the plan the agent already made.

## In practice

An agent is asked whether four coupons are still valid. Here is part of a real batched result from a Research diary test, abbreviated: two coupon reads in one call, one of which doesn't exist.
{
  "results": [
    { "name": "get_coupons_coupon", "ok": true, "data": { … } },
    { "name": "get_coupons_coupon", "ok": false, "error": { "code": "not_found", … } }
  ],
  "hint": "1 of 2 calls ok; 1 failed (see each result's error; not_found = no such item)."
}
`

Notice that each item keeps its own `ok` and its own error. One missing coupon doesn't sink the batch, and because results come back in order, the agent knows exactly which coupon failed.

## Why it matters

Agents use an envelope without being told. In that test, both models batched unprompted. On the two tasks built from independent reads, calls per task fell from 3.42 to 2.17, success rose from 0.92 to 1.00, and attempts that ran out of call budget fell from 8% to 0%. Those figures sit inside a bundle of four changes, so they have no interval of their own. They point the same way as the bundle's headline result.

## What to do about it

H-08 Compositional Accelerators is the law for this: give agents the composite moves they keep making by hand, and a generic envelope covers every tool at once. H-12 Cheap Speculation & Declared Blast Radius sets the limit. The evidence covers reads only, and a batch of writes multiplies what one bad call can break. Start with reads, and treat a batched write like any other risky action, with a preview and a declared scope.

## Related

The envelope exists to cut the round-trip tax: same work, fewer stops. Trip count, the number of calls an agent makes per task with a batch counted as one, is the metric that shows the saving, even when tokens stay flat. Semantic impedance is the gap the envelope closes: the agent thinks "check these four coupons," and the tool only speaks "read one coupon."

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/batch-envelope
