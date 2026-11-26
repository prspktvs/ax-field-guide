# L-25 Observation Yield

> Useful, decision-relevant signal per token returned by a tool.

Telegrams were billed by the word, so people wrote them like this: ARRIVING TUESDAY STOP BRING COAT STOP. Every word carried weight, because every word cost money.

Agents pay per token too, in money, in latency and in attention. Yet most tool output is written like a long letter. Observation yield is the measure that captures this: the share of a tool response that actually helps the agent's next decision. It is a ratio. A 2,000-token response with three useful fields has low yield. A 60-token response with the same three fields has high yield. And the same response can be high-yield for one question and low-yield for another, which is why yield is always judged against the decision at hand.

## In practice

A shopping assistant needs to tell a customer whether a pair of shoes can ship by Friday. It calls a product endpoint that was built for the storefront. The full response in this example is roughly 1,100 tokens. Here is its shape, abbreviated:
{
  "id": "sku_20931",
  "title": "Trail Runner 4 (Men's)",
  "description_html": "<div class=\"pdp\"><p>Built for long miles...</p>...</div>",
  "images": ["https://cdn.example.com/p/20931/1.jpg", "... 38 more"],
  "seo": { "slug": "trail-runner-4-mens", "keywords": ["..."] },
  "inventory": [{ "wh": "RNO", "qty": 0 }, { "wh": "ATL", "qty": 14 }, "... 9 more"],
  "created_at": "2024-03-02T10:11:00Z",
  "updated_at": "2026-11-25T22:40:00Z"
}
`

The decision needs three facts: whether the shoe is in stock, where it ships from, and when it can ship. The first two are buried in one line of `inventory`. The third isn't in the response at all, so the agent would have to work it out. The rest serves other readers, such as the product page and search crawlers.

Here is a response shaped for the decision, at about 50 tokens:
{
  "sku": "sku_20931",
  "in_stock": 14,
  "ships_from": "ATL",
  "ships_by": "2026-11-28",
  "more": "get_product(sku=\"sku_20931\", fields=[\"description\", \"images\"])"
}
`

Notice the last line. A high-yield response still accounts for everything it left out: it names where the rest lives, so the agent can fetch it when a later decision needs it.

## Why it matters

Low yield is paid three times. Once in the tokens of the call. Again on every later turn, because the response stays in the window and adds to the load. And a third time in accuracy, because the filler competes with the facts for the agent's attention. That makes yield one of the cheapest places to improve an agent system: the whole fix lives in the tool.

## What to do about it

H-03 Token Hygiene & High Observation Yield is the law built around this measure: strip boilerplate and return summaries with drill-down pointers. H-08 Compositional Accelerators lets the agent ask the tool to filter, select fields and aggregate on its side of the boundary, so the low-yield data never crosses it.

## Related

Literal exhaustive reading is why yield matters: the agent reads every token and can't skim past the filler. Context load is the running total that low-yield responses inflate turn after turn. Token scent is what keeps a lean response complete, because it points to what was left out.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/observation-yield
