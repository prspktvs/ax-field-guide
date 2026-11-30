# L-58 Silent Cap

> A limit in a tool or any layer that cuts results without saying so.

Eighty pages in. Thirty pages out. A cover sheet that says _Job complete_. The office copier ran out of memory, dropped the rest, and stamped the job finished anyway. Nobody notices until the client asks where the appendix went.

Agents meet that copier all the time, rarely where anyone looks. A tool may cap its page size. So can a gateway, a proxy, an SDK helper that stops paging at a round number, or a step that trims responses to a size budget. The trouble starts when a limit cuts results and _says nothing_. The agent sees only what reaches it, so it can't know that a layer it has never heard of threw part of the answer away.

The worst silent caps also pass along the upstream API's own metadata, such as "no more pages" or a total, which no longer matches what the agent received.

## In practice

A Research diary audit found this response in a gateway. The agent called `get_topups(limit=100)` on an account with 20 top-ups. The gateway's 8 KB size budget fit only 5. Here is what came back, trimmed to the fields that matter:
{
  "data": { "data": [ "…5 top-ups…" ], "has_more": false, "total_count": 20 },
  "page": { "count": 5, "has_more": true, "scope": { "limit": 100 } }
}
`

Count the disagreements. The agent asked for 100 and got 5. The upstream's `has_more: false` and `total_count: 20` passed through untouched. The gateway's own `page` said `has_more: true`. Nothing said a layer had cut the list. In one run the agent paged the same tool 4 times. In a later run, attempts without the fix paged until their call budget ran out.

## Why it matters

A silent cap leaves the agent two bad options. It can trust the partial list and answer from a fraction of the data, or distrust it and spend trips paging. An earlier diary entry measured the second kind: tools that showed at most 15 rows, even when asked for 100, cost the agent roughly 27 minutes of a 2 h 19 min deadline in extra paging. Returning what was asked lifted overall success from 59% to 68%.

Silent caps survive careful design, too. That gateway had just been redesigned against this Guide, and still 5 of its 12 limits cut results without saying so.

## What to do about it

H-06 Deterministic Envelopes & Schema Uniformity asks for one truncation marker, reported the same way everywhere, an audit of every layer between the source and the agent, and no forwarded totals that contradict a cut. H-03 Token Hygiene & High Observation Yield covers the content of the marker: report what was omitted, such as the dropped fields and one call that returns the rest. H-08 Compositional Accelerators puts the rule in one line: let the caller's `limit` win up to a stated budget, and if you must cap, say so.

## Related

A silent cap often produces a null observation, an empty or partial result that doesn't say what was checked. It is the tool-side twin of silent corner-cutting: there, an agent quietly narrows its task and reports success. Here, the tool quietly narrows its answer. Size budgets exist for a good reason, literal exhaustive reading, the agent's habit of reading every token it gets, so the goal is caps that speak, not no caps.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/silent-cap
