# L-61 Trip Count

> Agent-issued tool calls per task, where a batch counts as one.

Why does a Saturday of errands eat the whole day? The pharmacy, the hardware store and the post office each take two minutes inside. Getting to each one, parking and walking back takes fifteen. A lighter shopping bag wouldn't give you a shorter Saturday. Fewer stops would.

An agent's stops are its tool calls. Each one means the model writes a call, waits for the result, rereads its whole growing context, and decides again. Trip count is the number of those stops a task takes. A batch that carries four reads in one call counts as _one_ trip, because the agent wrote it in one turn and paid the wait once. It's the first number to report whenever you change an interface.

## In practice

The coupon task in Count Trips, Not Tokens asks whether four coupons are currently valid, and the payments API reads one coupon per call. Here is how you would count the trips with and without a batch tool:

| Version | What the agent sends | Trips |
| One read per call | `search_tools`, then `get_coupon` four times | 5 |
| With batching | `search_tools`, then one batch holding all four reads | 2 |

Notice that the tool search counts, since discovery is a stop too, while the four reads inside the batch cost one wait. On this task the post's stronger model averaged 5.0 calls before the change and 2.0 after.

Across all 14 tasks, the change cut calls per task from 2.99 to 2.36 and lifted success from 0.70 to 0.83. Tokens per attempt went from 14.0k to 14.3k, with an interval that straddles zero. A token dashboard would have called the change a wash.

## Why it matters

Every trip costs latency, a slice of the call budget, and one more chance to go wrong. In that run, the share of attempts that ended at their call limit fell from 12% to zero.

The Guide's rule follows: rank changes by trips saved first and tokens saved second. A change that trims tokens but adds trips is a _regression_, however good the token bill looks. Splitting one rich list into a slim list plus a detail call per item is the classic example.

## What to do about it

H-08 Compositional Accelerators cuts trips directly, with batched reads, server-side filters and totals. H-15 Temporal Proprioception & Verification Gates makes the count visible to the agent by announcing its call budget up front. The evidence for that one is thin. With one run per cell, telling the agent its budget took three baseline tasks from 12 calls to 4, 8 to 1 and 7 to 3. A smaller follow-up run was inconclusive. Treat it as promising, not proven.

## Related

Trip count is the meter for the round-trip tax, the latency and overhead of chaining many small tool calls. A batch envelope, one call carrying several independent calls with a result or error for each, is the shape that lets several reads count as one trip. The trips an agent spends warming up before its first useful call are its orientation cost, measured in the same unit.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/trip-count
