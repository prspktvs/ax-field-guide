# L-39 Round-Trip Tax

> Turn latency and overhead from chaining overly atomic tool calls.

At a library with closed stacks, you fill out a slip for one book, hand it over, and wait ten minutes while a clerk fetches it. You read the index, find a reference, and fill out another slip. By lunch you've seen six books and spent most of the morning waiting at the counter. The books were never the slow part. The trips were.

For an agent, every tool call is a trip. The model writes a call, stops, waits for the tool to run, then reads the result and the context it builds on before writing the next call. Each round trip costs a full model turn: latency, a fresh pass over the growing context, and another chance to drift off course. When a task is split into many tiny calls, those costs add up. The Guide calls the total the round-trip tax.

## In practice

An agent is asked for the total open balance on a customer account. The tools only let it read one invoice at a time:

Trace: Summing 30 invoices one call at a time
- T1 list_invoices(customer="c_204", status="open") → 30 invoice IDs. Agent: I need each balance. I'll fetch them one by one. (The tool has every balance and returns only IDs.)
- T2 get_invoice(id="inv_7710") → { "balance": 412.50, ... 40 more fields } (One number the agent needs, wrapped in a full record. This turn repeats 30 times.)
- T3 get_invoice(id="inv_7739") → { "balance": 0.00, ... }. Agent: Running total so far: 412.50. (The agent is doing arithmetic across turns, in its own context, where one slip is invisible.)
- T4 (28 more calls) → a total the agent computed by hand (If each turn takes a few seconds, this is minutes of latency for a number one query returns instantly.)

Notice where the time goes. None of the 31 calls is hard. The cost is the 31 times the agent has to stop, wait and reread. A single `sum_invoices(customer="c_204", status="open")` returns the same answer in one trip.

## Why it matters

The tax shows up three ways. Users wait, since latency grows with every turn. Cost grows faster than the call count, because each turn processes a context that the previous results made longer. And reliability drops, because every hop is a chance to lose count, skip an item, or wander into an unrelated subtask. Long, chatty traces are also harder for a human to review.

## What to do about it

H-08 Compositional Accelerators is the main fix: give the agent tools that filter, batch and aggregate on the computer's side, so a loop becomes one call. H-03 Token Hygiene & High Observation Yield keeps the remaining trips light, returning the field the agent needs instead of the 40 it didn't ask for.

## Related

- Semantic impedance is the usual cause: the agent thinks "sum the balances," and the tools only speak "fetch one invoice."

- Tool-schema bloat pulls the other way. Adding a new tool for every question trades one tax for another, so the fix is a few expressive tools.

- Momentum counts streaks of turns that move the task forward. A run of fetch-one-record calls moves it only a sliver per turn, so the trace looks busy while progress crawls.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/round-trip-tax
