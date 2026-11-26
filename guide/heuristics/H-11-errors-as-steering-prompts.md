# H-11 Errors as Steering Prompts

> Treat every error payload as a prompt: say what failed, the actual observed state, and the exact next valid affordance.

Human UX parallel: Help users recognize, diagnose and recover from errors

Seven calls. Seven identical errors. And a pallet of mugs that never went on sale.

Here's how an inventory agent gets there, closing out a Thursday shift for an online homeware shop. A pallet of blue ceramic mugs has just been checked into the warehouse, and the task is simple: put the mug back on sale with 140 units at $18, in time for the weekend sale.

The agent calls `update_product(sku="MUG-BLU-12", price=18.00, stock=140)`. Back comes `400 Bad Request` and a body that reads, _in full_, `{"error": "invalid input"}`.

So the agent starts guessing. Maybe the price should be a string: `price="18.00"`. Same error. Maybe a whole number: `price=18`. Same error. Maybe the SKU is case-sensitive. Maybe price is the problem, so it drops it and sends stock alone. Maybe stock wants quotes. Then it tries the original call once more, in case the first failure was a blip. Seven calls later, all returning the same 400, it writes a note for the morning: _"The product API is rejecting all updates for MUG-BLU-12. Please update manually."_

There were two problems, and the agent could _never_ have found them by guessing. The `price` field wants integer cents, so `1800`. And the mug was archived back in September, when the last batch sold out, and archived products reject stock changes until someone restores them. Fix one by luck and the other still fails. The 140 mugs sit in the warehouse all weekend while the storefront says _"sold out."_

The tool knew both facts the moment it rejected the call. It checked the price type and it read the product's status. Then it threw that knowledge away and returned _two words_.

## Why it happens

Now give the same edit to a person in the shop's admin panel. The form would never say only _"invalid input."_ The price box would turn red with _"Enter the price in cents."_ A yellow banner across the top would say _"This product is archived. Restore it to edit stock,"_ with a Restore button right next to it. Jakob Nielsen's ninth usability heuristic asks exactly this of every interface: help users recognize, diagnose and recover from errors. A good error message says what went wrong, in plain language, and suggests a way forward.

The agent gets none of the form. **For an agent, the error payload is the whole screen.** And `{"error": "invalid input"}` is the equivalent of a form that turns every field red at once and says nothing else.

Don Norman called the distance between what you want to do and the actions a system lets you take the _gulf of execution_. Agents cross the same gap on every call, and the Guide calls it the gulf of invocation: the distance between the agent's intent and a call the tool will accept. The agent's intent here was clear and correct. What it couldn't do was turn that intent into a valid call, and the error was the _only_ place the tool could have shown it how.

A person also has a second advantage: memory. The merchandiser who hits _"price must be in cents"_ once remembers it for years. An agent starts every session as a _first-time user_ of your tools. It has no memory of last week's errors, so the lesson must be taught again every session, and the error message is where that teaching happens. The Guide calls this condition the perpetual novice.

The agent's guesses also stay in tight circles. The failed call is now the most prominent thing in its context, and it pulls every next attempt toward itself. Instead of stepping back to ask what else could be wrong, the agent edits _one character_ of the call it already wrote. Large or salient blocks of text bending the agent's next output toward them is what the Guide calls token gravity. A bare error gives the agent nothing heavier to pull against, so the old call wins.

The figure below shows the mug update in both forms, step by step. In the top row, the bare 400 leaves the agent changing one argument at a time, and none of its guesses can get past two problems it can't see. In the bottom row, each part of the steering error answers one of those problems.

[Figure 11.1: Random mutation stays close to the failed call. A bare 400 leaves the agent changing one argument at a time: seven calls, seven identical errors, then a hand-off to a human. A steering error names the bad field, the product's real state and the next valid calls, and the agent follows them to the goal in three calls.]

Notice what changes between the two rows. The agent is the same, and so is the model. The only difference is what the tool chose to _say_ when it said no.

Repeated, nearly identical calls that make no progress have a name: a thrash trap. The mug session is a textbook case. Seven calls, seven identical responses, _zero_ change in the world. An agent has no frustration to tell it the approach is wrong, so it loops until a turn budget or its own caution stops it.

## What it costs

**Turns and tokens.** Each retry costs a full round trip: a call, a response and a paragraph of reasoning about what to try next. In this example, that is seven calls instead of three. That seems minor until you remember the agent pays it for every product, every rejected call, and every session.

**Abandoned work, which is the expensive part.** The mugs didn't go on sale. A two-word error turned a five-second task into a human ticket and a weekend of lost sales on a product that was sitting on the shelf. An agent that gives up _politely_ is still a failed automation.

**Workarounds that do damage.** A more determined agent may not give up. It may notice that `create_product` works and list a brand-new "Blue Ceramic Mug" under a fresh SKU. Now the shop has two listings, split reviews, and stock counted in two places. Nothing in the error steered the agent away from that detour, because nothing in the error said _"restore the old one."_

**Supervision and trust.** Once a merchandiser has done the agent's job by hand on a Monday morning, they stop trusting it with product updates. Someone has to check its notes every day. The engineers, meanwhile, read traces full of `invalid input` and can't tell which field was wrong either, so the bug report takes as long as the bug.

## The fix

In plain words: every error is the _next prompt_ the agent will read, so write it like one. An error payload must say three things.

- **What failed**: the exact field, the value received, and the value expected, with an example.

- **The actual state**: the facts about the world the tool checked and the agent got wrong.

- **The next valid move**: the exact call, or sequence of calls, that will succeed from here.

Here is the mug update from the hook, before and after.

Before (update_product, ~15 tokens):

```
HTTP 400 Bad Request
{ "error": "invalid input" } (1)
```

(1) Two words for two unrelated problems. The agent can't tell which argument is wrong, or that the product's status blocks the call no matter what arguments it sends.

After (update_product, ~120 tokens):

```
HTTP 422 Unprocessable Entity
{
  "error": "invalid_arguments",
  "failed": [{ (1)
    "field": "price",
    "got": 18.0,
    "expected": "integer, minor units (cents)",
    "example": 1800
  }],
  "state": { (2)
    "sku": "MUG-BLU-12",
    "status": "archived",
    "rule": "archived products reject stock changes"
  },
  "next": [ (3)
    "restore_product(sku=\"MUG-BLU-12\")",
    "update_product(sku=\"MUG-BLU-12\", price=1800, stock=140)"
  ],
  "retry_same_call": false (4)
}
```

(1) The failing field, the value received, the expected type and a correct example. The agent copies `1800` instead of guessing at formats.

(2) The product's real status, read by the tool during validation. This is the fact the agent had wrong, and no change to the arguments could have fixed it.

(3) The exact calls that will succeed, in order, with the corrected arguments filled in. The agent's next two turns need no reasoning about what to try.

(4) An explicit signal that retrying the same call is pointless. It costs a few tokens on every error, and it is what breaks the loop when an agent is inclined to try once more.

Calls to the product API: 7 → 3 calls

The "before" count of seven is the number of calls the agent made before it gave up, with the mug still off sale. The "after" count is the failed call, the restore and the update.

Walk through the pins. Pin 1 answers "what failed" at the level of a single field. The `failed` field is a list because validation should report every failing field at once. An error that reports one problem per call turns three mistakes into three round trips.

Pin 2 is the part most error payloads leave out. The agent believed the mug was a live product with the wrong price format. In fact it was an archived product, which is a different problem with a different fix. When the agent's beliefs and the real world drift apart like this, the Guide calls it world-model drift. Many errors come from drift like this, and the tool usually holds the fact that would correct it. Here the tool had already read the product's status to reject the call. Returning that status costs _one line_.

Pin 3 is the steering wheel. The agent doesn't have to work out that `restore_product` exists, what it takes, or that it must run first. The response hands over the path, with `price=1800` already filled in.

Pin 4 tells the agent which kind of error this is. Some errors are worth retrying unchanged, like a timeout or a rate limit. Others _never_ will be. Saying so explicitly is the cheapest loop-breaker there is.

The HTTP status changed too. A 400 says only _"your request was bad."_ A 422 says the request was well-formed but broke a _rule_. That is a small signal, but it is one more thing the agent doesn't have to guess.

> An error message is the only prompt you get to write at the exact moment the agent is wrong.

### The same pattern on other tools

Every tool that can say no has a vague version and a steering version. Here are the common shapes:

| Failure | Vague error | Steering error |
| Unknown enum value | `invalid status` | `status "in_stock" not allowed; valid: active, draft, archived` |
| Missing record | `404 Not Found` | `no SKU "MUG-BLU-21"; closest: MUG-BLU-12, MUG-BLU-16` |
| Wrong state | `409 Conflict` | `order is "shipped"; cancel needs "pending"; use create_return(order_id=…)` |
| Permission | `403 Forbidden` | `role "agent" can't set prices over $500; request_approval(…) or ask a manager` |
| Rate limit | `429` | `retry after 30 s; 12 of 60 calls left this minute; use bulk_update for batches` |
| Shell command | `exit 1` | `error: unknown flag --force-all; did you mean --force? See: cmd --help` |

Read the right-hand column as a set. Each entry names what broke, states one fact about the world, and points to a move that works. That third part is what turns an error from a dead end into a turn signal.

## In MCP terms

If `update_product` lives in an MCP server, the steering error has a _standard_ place to go. The protocol sorts failures into two kinds, and only one is meant for the model.

- **Tool execution errors** (`isError`). Return the mug rejection as an ordinary tool result with `isError: true`. The MCP spec says errors from the tool belong there, "Otherwise, the LLM would not be able to see that an error occurred and self-correct." The field defaults to false, so a server that leaves it out reports a failed update as a success.

- **Protocol errors** (JSON-RPC `error`). Save these for calls the server can't handle at all, such as an unknown tool name. The spec expects them to be "less likely to result in successful recovery." A price in the wrong format doesn't belong here: the spec files input validation errors under tool execution errors.

- **Result content** (`content`, `structuredContent`). Put the fix in plain words in a text block, and the `failed`, `state` and `next` fields in `structuredContent`.

- **Not in the protocol.** MCP defines no error code, cause, suggested fix or retry field. Those are yours to design.

Here is the mug rejection from the hook as an MCP tool result.
{
  "isError": true,
  "content": [{ "type": "text", "text": "price must be integer cents, e.g. 1800. MUG-BLU-12 is archived: call restore_product first." }],
  "structuredContent": {
    "failed": [{ "field": "price", "got": 18.0, "example": 1800 }],
    "state": { "status": "archived" },
    "next": ["restore_product(sku=\"MUG-BLU-12\")"],
    "retry_same_call": false
  }
}
`

The two flags do different jobs. `isError` tells the client the call failed. `retry_same_call` tells the agent that trying again _unchanged_ can't help.

## Spot it in your traces

Here is the session from the hook as it would appear in a trace log. Watch how little changes from one call to the next.

Trace: An inventory agent restocking a product
- T1 update_product(sku="MUG-BLU-12", price=18.00, stock=140) → 400 { "error": "invalid input" }. Agent: Something is off with the arguments. Maybe price should be a string. (The tool checked both the price type and the product status, then reported neither.)
- T2 update_product(sku="MUG-BLU-12", price="18.00", stock=140) → 400 { "error": "invalid input" }. Agent: Not that. Try a whole number. (One-character edits to the previous call. This is token gravity at work.)
- T3 update_product(sku="mug-blu-12", price=18, stock=140) → 400 { "error": "invalid input" }. Agent: Maybe the SKU is case-sensitive. (The agent has started mutating arguments that were already correct.)
- T4 update_product(sku="MUG-BLU-12", stock=140) → 400 { "error": "invalid input" }. Agent: Even stock alone fails. Price wasn't the only problem. (The agent dropped the bad field and still failed, which is the only clue it got. The archived status was never mentioned.)
- T5 write_note(text="API rejecting all updates for MUG-BLU-12") → { "status": "saved" }. Agent: Escalate to a human. (Three more retries later, the agent gives up. A five-second task becomes a Monday-morning ticket.)

None of the calls in that trace were _unreasonable_. To find the same pattern in your own logs, look for these signals:

- **The same tool, same error, three times in a row.** Group consecutive calls by tool name and error body. Three or more identical errors with small argument changes is a thrash trap, and the error body tells you which tool to fix first.

- **Error bodies with no field names.** Collect every distinct error string your tools return. Any that doesn't mention a parameter, a value or a state (`invalid input`, `bad request`, `something went wrong`) is a candidate for rewriting.

- **Arguments that were right getting changed.** Diff each retry against the previous call. When the agent edits an argument that was correct, like the SKU's case, it is guessing blind.

- **Escalations that follow errors.** Search for notes, handoffs or "please do this manually" messages, and look at the three calls before each one. Errors that end in escalation are the most expensive ones you have.

- **Creates after a failed update.** A `create_*` call on the same entity soon after an `update_*` error often means the agent routed around a state it couldn't see.

## Review checklist

Run these against every tool that can return an error. Each check takes one or two calls, and the list pastes straight into a pull request template.

- [ ] Name the failing field, the value received and the value expected in every validation error, with a correct example. Check: Call the tool with a wrong type in one argument. The error should name that argument, echo the bad value and show a valid one.
- [ ] Report all validation failures in one response, not one per call. Check: Send a call with two different invalid arguments. Both should appear in a single error.
- [ ] Include the state that caused a rejection: status, owner, lock or version, whatever the tool checked. Check: Call an update on a record in a blocking state (archived, locked, shipped). The error should state that state and the rule it broke.
- [ ] Give the exact next valid call, with corrected arguments filled in, whenever the tool can work it out. Check: Trigger each error your tool can return. Each one should include a `next` call that succeeds when you copy it unchanged.
- [ ] Say whether retrying the same call can ever work. Check: Compare a validation error with a timeout. The first should say the retry is pointless, the second should say when to retry.
- [ ] Suggest the closest valid values for unknown IDs and enum values. Check: Call the tool with a misspelled ID or enum value. The error should list the nearest valid matches.
- [ ] Keep stack traces and internal codes out of the agent's error, and log them on the server instead. Check: Force an internal failure. The error should say what failed and what to do, in under about 150 tokens, with no stack frames.

## When laws collide

A steering error adds information to every failure, and that pulls against some laws while reinforcing others.

- Pulls against H-03 Token Hygiene & High Observation Yield. Token Hygiene asks every response to carry only what helps the next decision. An error that lists every valid enum value, the full record and a page of docs can cost more tokens than the call was worth, and a raw stack trace is pure noise to the agent. Keep the three parts and cut everything else. Name only the failing fields, only the state that caused the rejection, and at most three suggestions. Send stack traces to the server log, where a human can read them.
- Pulls against H-13 Explicit Trust Boundaries. Reporting observed state helps the agent, but it can also leak. "SKU MUG-BLU-12 belongs to another store" confirms that the SKU exists, and closest-match suggestions can reveal records the caller isn't allowed to see. Report state and suggestions only from records the caller can already read. When permissions block a call, say which permission or role is missing and how to request it, without describing the record.
- Works with H-10 Poka-Yoke Boundaries. Poka-Yoke Boundaries moves checks into the tool call, so bad arguments are caught before they touch anything. This heuristic decides what those checks say when they fire. Validation that runs early and speaks clearly. The tool catches the mistake before any damage is done, and the error turns the catch into a correction in the next turn.

Model size changes how the failure looks. A strong model may eventually work out the cents rule from a terse error, at the cost of several turns. A small, fast model is more likely to loop until its budget runs out. A steering error works for _both_, which is the point of fixing the interface instead of the prompt.

## Terms from this page

Terms: Gulf of Invocation, The Perpetual Novice, Token Gravity, Thrash & Loop Traps, World-Model Drift

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/heuristics/errors-as-steering-prompts
