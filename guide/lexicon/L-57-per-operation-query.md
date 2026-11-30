# L-57 Per-Operation Query

> A discovery request split into one query per operation the task needs.

_"I need to return this drill and pick up some masonry bits."_ The clerk at the information desk catches "return," points you to the returns counter, and you're halfway there before you notice that nobody said where the bits are. The clerk wasn't wrong. They answered the _louder_ half of the sentence.

Tool search does the same. Big APIs don't load every tool into the agent's context, because a full catalog costs tokens before any work starts. Instead the agent searches for the tools it needs. Agents tend to send the whole request as one query, and a ranking scores that query as one thing. Whichever operation dominates the wording takes the top hits, and the quieter operation gets crowded out.

The fix is on the asking side. Let the agent send a list of queries, one per operation the task needs, and rank each one on its own. That split request is a per-operation query.

## In practice

An agent is asked to refund an order and show the refunds that already exist. Here are the two ways it can ask, illustrative but typical in shape:
{ "query": "refund an order and list existing refunds" }
`
{ "queries": ["create a refund", "list refunds"] }
`

The first asks one ranking to serve two jobs, so the top hit fits one of them at best. The second gives each job its own ranking and its own top hit. In a Research diary test on 107 answerable queries, the share where the top hit was exactly right rose from 0.59 with one query per request to 0.82 with one query per operation. The split cost little: about 1.29 searches per request.

## Why it matters

A search that returns tools for half the task fails quietly. The agent finds a refund tool, does the refund, and either searches again for the listing tool or improvises one. Each extra search is another turn, and an improvised step is a guess the agent builds on.

The split doesn't teach itself, though. In the same test, one model split requests by operation, as intended. Another sent synonym lists like `["terminal","location"]`, which multiplied the output and added nothing. The live run couldn't show a success gain either way, because its test catalogs never needed the split.

## What to do about it

H-16 Calibrated Discovery asks discovery tools to accept one query per operation and rank each separately. H-09 Executable, Just-in-Time Micro-Docs makes the split happen: show one example of a split request in the tool description, because a model copies a shape it can see far more reliably than one it is told about. Then read a few transcripts to see how each model uses it.

## Related

A weak-match signal is the other half of calibrated discovery: the split fixes what the agent asks, and the flag fixes what the search says back. Search-based discovery exists because of tool-schema bloat, the token cost of loading every tool description up front. The two models that used the same feature in opposite ways are a clean case of persona = model: the model's family, scale and training are the user you design for.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/per-operation-query
