# H-06 Deterministic Envelopes & Schema Uniformity

> Enforce uniform naming, pagination cursors, truncation markers and response envelopes across the entire tool surface.

Human UX parallel: Consistency and standards

Let's take a look at a clean, boring task. A revenue operations lead hands a CRM agent a Monday-morning job: find every contact at our 40 enterprise accounts who hasn't heard from us in 90 days, and enroll them in the Q1 win-back sequence. Three tools from the same CRM cover it: `list_accounts`, `list_contacts` and `enroll_in_sequence`.

The agent starts well. `list_accounts(tier="enterprise")` returns 25 accounts and a `next_cursor`. The agent passes the cursor back, gets the remaining 15, and sees `next_cursor: null`. Forty accounts, _exactly_ as expected.

Then it calls `list_contacts` for each account. Northwind, the biggest, comes back with 25 contacts in a field called `data` and a small `meta` object at the bottom holding a `page_token`. There is no `next_cursor` _anywhere_. The agent has just learned what "more pages" looks like in this CRM, and this isn't it. It takes the 25 contacts as the whole account and moves on.

An hour later it reports: _"Enrolled 312 dormant contacts across 40 accounts."_ The real number was closer to 740. Northwind alone has 212 contacts on nine pages, and the agent read _one_. The campaign launches to well under half of its list, and nobody finds out until the Northwind account executive asks why her dormant contacts never got the email.

No tool failed, and no response was wrong. Each tool described its own pagination accurately, in its own dialect. The failure lives in the gap _between_ those dialects.

## Why it happens

Now give the same job to a sales ops person in the CRM's web app. Every list screen ends in the same pagination bar: "1–25 of 212," with a Next button in the same corner. The design system draws it the same way on every page, so nobody has to think about it. Jakob Nielsen put this on his list of ten usability heuristics as _consistency and standards_: people should never have to wonder whether different words or layouts mean the same thing.

**Agents get no pagination bar.** They get keys in a JSON object, and they read those keys as instructions. The cues a tool sends through its names, parameters and types are what the Guide calls schema affordances. `next_cursor` on the first tool told the agent, correctly, _"there is more, and here is how to get it."_ On the second tool the same message was spelled `meta.page_token`, and the agent never matched it to the first.

That mistake is _reasonable_. Faced with a new tool, an agent does what any of us would do: it applies the rule it learned a minute ago on a sibling. A human ops person would hit the Northwind quirk once, grumble, and remember it for the next five years. The agent starts every session from zero, with nothing carried over but the prompt. The Guide calls this user the perpetual novice. For a perpetual novice, the only knowledge that reliably transfers between tools is the knowledge the tools themselves keep consistent.

> Every inconsistency is a lesson the agent has to relearn, and a test it can fail silently.

The figure shows the three list tools in this CRM side by side. Start with the mixed version, where one rule learned on `list_accounts` is carried down through its siblings, then switch to the uniform envelope.

[Figure 6.1: One rule, three dialects. The agent learns what 'more pages' looks like on the first tool and applies it to the rest. Where a sibling spells it differently, or not at all, the rule misses and the agent stops early with no error. A uniform envelope makes the same rule correct on every tool.]

Notice that the rule never throws an error. It misses quietly. On `list_contacts` the marker exists but lives somewhere else. On `list_activities` there is no marker at all: the tool caps its array at 100 items, and a capped array looks _exactly_ like a complete one.

Pagination is only the most expensive dialect. The same CRM names IDs `id` in one response and `contactId` in the next, while the enroll tool wants `contact_ids`. The agent copies the key it saw and gets a validation error. Each mismatch between what the agent means to do and the exact call the tool accepts widens the gulf of invocation, the distance from intent to a valid call. Here it costs one wasted turn. On a tool that silently ignores unknown parameters, it costs a write that did _nothing_.

## What it costs

**Silent partial work.** This is the expensive one. An agent that stops at page 1 doesn't _fail_. It succeeds on a fraction of the data and reports the fraction as the whole. Reports undercount, migrations skip records, cleanup jobs leave most of the mess behind. A confident summary like _"Enrolled 312"_ is the hardest kind of wrong to catch, because it looks finished.

**Turns and tokens.** Each dialect has to be learned, and learning costs calls: an error and a retry for `contactId`, a turn of reasoning about a strange `meta` block. Across 40 accounts and a dozen tools, those detours add up.

**A tax on every session, forever.** Tool descriptions can paper over the dialects ("note: this tool paginates with `meta.page_token`"). That works, and it has to be paid _again_ in every session, by every agent, on every model. The Guide calls this recurring onboarding fee the teaching cost law: any tool that departs from what the agent already expects charges a per-session tax to explain itself. A dozen tools with a dozen conventions means a dozen footnotes in the context window before the agent does any work.

**Trust in the numbers.** Once one campaign has gone out to half its list, someone has to check every count the agent reports. For a decision maker, that turns an automation into a reporting tool that needs a reviewer. The cheaper fix lives in the tool surface, not in the review process.

## The fix

In plain words: every tool on the surface answers in the same shape, with the same names for the same things.

- **One envelope.** Every response has the same top-level keys in the same order: `status`, `data`, `page`, `truncated`. The keys are present whether the call found 0 items, 25 or an error.

- **One pagination contract.** Every list tool reports `has_more` and `next_cursor` inside `page`, and every list tool accepts that value back as `cursor`.

- **One truncation marker.** Anything the tool cut short says so, in the same field, with a way to get the rest.

- **One name per thing.** An entity's ID has one key everywhere it appears, in outputs and inputs alike: `contact_id` in `list_contacts`, `contact_id` on an activity, `contact_ids` on the enroll tool.

That is what _deterministic_ means here: the shape of a response never depends on the result, or on which team wrote the tool.

Here is the Northwind call from the hook, before and after.

Before (list_contacts, ~43 tokens):

```
{
  "data": [
    { "contactId": "C-1182", "name": "Mia Lund", (1)
      "lastActivity": 1758844800000 },
    … 24 more
  ],
  "meta": { "page_token": "eyJvZmZzZXQiOjI1fQ" } (2)
}
```

(1) The ID is `contactId` here, `id` on accounts and `contact_ids` on the enroll tool. The timestamp is epoch milliseconds, while accounts use ISO dates. The agent has to translate every name it copies between tools.

(2) The only sign of more pages is a token nested in `meta`, under a name no sibling tool uses. An agent that learned `next_cursor` on `list_accounts` reads this as the last page.

After (list_contacts, ~69 tokens):

```
{
  "status": "ok",
  "data": [
    { "contact_id": "C-1182", "name": "Mia Lund", (1)
      "last_activity_at": "2025-09-26T00:00:00Z" },
    … 24 more
  ],
  "page": {
    "returned": 25,
    "total": 212, (2)
    "has_more": true,
    "next_cursor": "c_25" (3)
  },
  "truncated": null (4)
}
```

(1) `contact_id` is the same key the enroll tool accepts, and the timestamp uses the same ISO 8601 format as every other tool. The agent can pass values between tools without renaming anything.

(2) `total: 212` turns "25 contacts" into "25 of 212." Even an agent that ignored the cursor would see that its count can't be the whole account.

(3) `has_more` and `next_cursor` sit in the same place, under the same names, on every list tool. The rule the agent learned on `list_accounts` now works here without any extra explanation.

(4) `truncated` is present even when nothing was cut, which costs a few tokens on every call. The constant key is the point: a missing marker can never be mistaken for "nothing was cut."

Northwind contacts missed: 187 → 0 contacts

Walk through the pins in order. Pin 1 is about names. Renaming `contactId` to `contact_id` looks cosmetic, but the agent is a copier: it moves values from one tool's output into another tool's input. When both sides use the same key, the copy is correct _by construction_.

Pins 2 and 3 carry the main fix. `has_more` is an explicit yes or no, so an agent never has to infer "done" from a key it didn't find. `total` adds a second check: if the count and the total disagree, the agent knows to keep reading. Not every backend can count cheaply. When yours can't, leave out `total` or report an estimate, but _never_ leave out `has_more`.

Pin 4 covers data cut short inside one response: a list capped at 100, a call note clipped to 500 characters. When something was cut, the field says what and how to get the rest, for example `"truncated": { "field": "data", "omitted": 240, "full": "list_activities(contact_id=\"C-1182\", cursor=\"c_100\")" }`.

About 26 extra tokens buy back 187 missing contacts from one account. They also remove the pagination footnote from the tool description.

The marker has to hold in _every_ layer, not only in the tool. A gateway, a response-size budget or an SDK paging helper can cut a list on its way to the agent, and the tool's honest envelope arrives with a hole in it. A limit anywhere in that chain that cuts results without saying so is a silent cap.

A Research diary audit of one MCP gateway found 12 caps between the API and the agent, and 5 of them were silent, shortly after a redesign against this Guide. In the worst, `get_topups(limit=100)` returned 5 of 20 top-ups to fit an 8 KB budget. The upstream's own `has_more: false` and `total_count: 20` passed through untouched, beside a gateway `page` that said `has_more: true`. Agents paged the same short list again and again, in some attempts until their call budget ran out.

The audit ends in three rules:

- **The caller's `limit` wins**, up to a stated size budget. If a cap still overrides it, the response says so.

- **Bulky fields go before items.** To fit the budget, drop the largest nested fields from every item, keep every item, and name the dropped fields in `truncated`.

- **Nothing contradicts what is shown.** A cut list never forwards an upstream `has_more: false` or a total that hides the cut.

The first two shipped as one fix, tested inside a bundle of four changes, where list-then-filter tasks rose from 0.72 to 0.94 success. The bundle ran together, so the fix's own share isn't separated.

### Pick conventions the model already knows

When you choose the single convention, don't invent one. Models have read a great many public APIs, and some shapes are already familiar: snake_case keys, `next_cursor`, `has_more`, ISO 8601 timestamps, `<entity>_id`. How fluently a model knows a convention from its training data is its interface prior. A convention with a strong prior is guessed correctly before the agent reads a word of documentation. H-05 Align with Interface Priors covers how to choose them. This heuristic adds one demand: once chosen, use them everywhere.

### One convention per concern

Tool surfaces drift into dialects one team at a time. These concerns drift most:

| Concern | Dialects found on one surface | One convention |
| More pages | `next_cursor`, `meta.page_token`, `nextPageToken`, `offset` + `limit`, nothing | `page.has_more` and `page.next_cursor`; input `cursor` |
| Cut-off data | a silent cap, a trailing `…`, `partial: true` | `truncated: null`, or what was cut and how to get the rest |
| IDs | `id`, `contactId`, `ContactID`, `contact` | `<entity>_id` in every output and every input |
| Outcome | HTTP code only, `ok: true`, `success: 1`, an `error` string | `status: "ok"` or `"error"`, same envelope either way |
| Time | epoch milliseconds, local time, "3 days ago" | ISO 8601 in UTC |

A shared response type and a lint rule in CI enforce this better than any style guide. The cheapest moment to fix a dialect is before the _second_ tool copies it.

## In MCP terms

MCP already wraps every tool result in one fixed outer shape: `content`, plus an optional `structuredContent` and `isError`. That shape stops where your data begins, so keeping `status`, `data`, `page` and `truncated` uniform across every tool is still _your_ job.

- **Output schema** (`outputSchema`). Declare the envelope once and attach the same schema to every list tool. Servers must return structured results that conform to it, and clients should validate them, so a tool that drifts back to `meta.page_token` breaks a check instead of shipping.

- **Structured content** (`structuredContent`). Return the envelope here. The spec says a tool that does this should also put the serialized JSON in a text block in `content`, for backward compatibility.

- **Errors** (`isError`). A failed call still comes back as a result, with `isError: true`. Keep the envelope on it, with `status: "error"`.

- **Pagination** (`cursor`, `nextCursor`). The protocol pages its own lists, such as `tools/list`, with opaque cursors and a page size the server chooses. Only a missing `nextCursor` means the end. Give your `next_cursor` the same rules.

- **Not in the protocol.** Tool results have no built-in pagination and no truncation flag. `page` and `truncated` live in your payload, under the same keys on every tool.

Here is the part of the shared schema that makes "more pages" impossible to leave out:
"outputSchema": {
  "type": "object",
  "required": ["status", "data", "page", "truncated"],
  "properties": {
    "status": { "enum": ["ok", "error"] },
    "page": { "type": "object", "required": ["has_more", "next_cursor"] }
  }
}
`

A `list_contacts` response without `has_more` now fails validation, _before_ an agent can read its silence as "done."

## Spot it in your traces

Here is the session from the hook as it would appear in a trace log. Turn 3 is the turn that cost the campaign. Turn 4 is the one place the agent could have noticed.

Trace: A CRM agent building a win-back list
- T1 list_accounts(tier="enterprise") → { "items": [25 accounts], "next_cursor": "c_25" }. Agent: There is a next_cursor, so there are more accounts. Follow it. (The agent pages correctly. It has also just learned this CRM's pagination rule, from one tool.)
- T2 list_accounts(tier="enterprise", cursor="c_25") → { "items": [15 accounts], "next_cursor": null }. Agent: 40 accounts in total. Now list contacts for each.
- T3 list_contacts(accountId="A-204") → { "data": [25 contacts], "meta": { "page_token": "eyJv…" } }. Agent: No next_cursor, so these are all of Northwind's contacts. (The sibling tool spells "more pages" differently. The agent's rule misses, and it stops at page 1 of 9.)
- T4 list_contacts(accountId="A-311") … 38 more calls → each returns at most 25 contacts. Agent: 31 accounts have exactly 25 contacts. Moving on. (The same round number on most accounts is the classic sign of a page limit. Nothing in the responses asks the agent to look twice.)
- T5 enroll_in_sequence(sequence="q1-winback", contactId=[…]) → { "error": "unknown parameter contactId" } (The ID is named three ways across three tools. The agent copied the one it saw last and lost a turn.)
- T6 enroll_in_sequence(sequence="q1-winback", contact_ids=[312 ids]) → { "enrolled": 312 }. Agent: Done. 312 dormant contacts enrolled. (A complete-sounding report built on partial reads. The real list was about 740.)

To find the same failure in your own logs, look for these signals:

- **Counts that equal the page size.** Find list calls that returned exactly 10, 25, 50 or 100 items and were not followed by another call to the same tool. Each one is a likely early stop.

- **Pagination tokens that were never used.** Search responses for `cursor`, `token`, `next` and `offset`. For each value, check whether any later call passed it back. A token that never returns is a page the agent never read.

- **Errors on spelling variants.** Validation errors that name a parameter the tool almost accepts (`contactId` for `contact_ids`, `accountID` for `account_id`) point straight at a naming dialect.

- **Reasoning that infers "done" from a missing key.** Search the agent's reasoning for "no next", "no more pages", "that's all" and "these are all". Then check whether the tool actually paginates.

- **An inventory of your own envelopes.** Dump one sample response per tool and list the top-level keys. If the same concern (more pages, IDs, errors, time) is spelled two ways, you have a dialect, whether or not a trace has caught it yet.

## Review checklist

Run these across the whole tool surface, not one tool at a time: uniformity is a property of the set. The list pastes into a pull request template for any new tool.

- [ ] Give every tool the same response envelope: the same top-level keys, in the same order, for success, empty results and errors. Check: Call three different tools once each, including one call that fails. Compare the top-level key sets; they should be identical.
- [ ] Use one pagination contract on every list tool: `page.has_more`, `page.next_cursor`, and an input parameter named `cursor`. Check: On each list tool, request a page smaller than the data set, then pass `next_cursor` back as `cursor` until `has_more` is false. Every tool should work with the same loop and no tool-specific code.
- [ ] Always state whether more data exists. Never let a missing key mean "done." Check: Query a list tool where the result exactly fills one page. The response must say `has_more: false` (or `true`) explicitly.
- [ ] Mark every cut in the same field, in every layer between the source and the agent (tool, gateway, overlay, SDK helpers), saying what was cut and how to get the rest. Never pass on upstream metadata that contradicts what is shown. Check: List every cap in the pipeline with what the agent sees when it applies. Each should set a non-null `truncated` with a follow-up call, and no cut list should carry `has_more: false` or a total that hides the cut.
- [ ] Honor the caller's explicit `limit` up to a stated size budget. To fit the budget, drop bulky fields before items and name them, and say when a cap overrode the limit. Check: Call a list tool with `limit: 100` on 20 oversized items. It should return all 20, a `truncated.fields` list and one call for the dropped fields. Then exceed the item cap: the response should say the cap overrode the limit.
- [ ] Give each entity one ID key everywhere, in outputs and inputs. Check: Search all tool schemas for the entity name (`contact`, `account`). Every ID key should match `<entity>_id` or `<entity>_ids`, with no camelCase or bare `id` variants.
- [ ] Use one casing convention and one timestamp format across all tools. Check: Run a lint over every input and output schema that flags camelCase keys and non-ISO 8601 date values. It should report zero findings.
- [ ] Enforce the envelope in code, not in a style guide. Check: Look for a shared response type or wrapper that every tool returns through. Adding a tool that skips it should fail a test or a CI check.

## When laws collide

A uniform envelope adds structure to every call. That pulls against laws that want each response lean or familiar, and it reinforces the laws that need a predictable place to put information.

- Pulls against H-03 Token Hygiene & High Observation Yield. Token Hygiene wants every token to help the next decision. A fixed envelope puts `status`, `page` and `truncated` on every response, including a tiny lookup that returns one record and will never paginate. Keep the envelope small and constant, around 20 tokens, and spend the savings elsewhere. Omit optional content inside `data`, never the envelope keys. A key that is always present can be skipped by the reader; a key that is sometimes present has to be checked for on every call.
- Pulls against H-05 Align with Interface Priors. Some outputs are already in a format the model knows deeply: a unified diff, `git log`, CSV, SQL rows. Rewriting them into custom JSON fields to fit the envelope throws away a strong prior. Wrap, don't rewrite. The envelope carries `status`, `page` and `truncated`; the familiar format travels untouched as a string inside `data`. The agent gets a uniform frame around content it already knows how to read.
- Works with H-02 Affirmative Null Observations. Affirmative Null Observations asks empty results to state their scope and count. A uniform envelope gives those statements a fixed home: the same `status`, `page` and count fields whether the result is empty, full or partial. Zero results, one page of many and a truncated list all look alike in shape and differ only in values. The agent reads one structure and never has to treat empty, partial or complete as special cases.

Model size changes how the failure shows up. A larger model is more likely to notice that 31 accounts returned exactly 25 contacts and go back to check, at the cost of extra turns. A smaller model is more likely to trust the rule it learned and stop. A uniform envelope helps both, because it removes the need to notice _anything at all_.

## Terms from this page

Terms: Schema Affordances, The Perpetual Novice, Gulf of Invocation, The Teaching Cost Law, Silent Cap, Interface Prior

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/heuristics/deterministic-envelopes
