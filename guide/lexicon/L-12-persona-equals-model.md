# L-12 Persona = Model

> Treating model family, scale and training as the user persona.

A recipe that says "make a blond roux and mount the sauce with butter" is perfect for a line cook and useless for a teenager cooking dinner for the first time. It's the same dish with a different reader.

UX teams make that decision with _personas_: a sketch of a typical user, with their goals, skills and circumstances. For agent tools, the closest thing to a persona is the model itself. Its family and training decide which conventions it already knows. Its size affects how much ambiguity it can handle and how reliably it can copy a detail from far back in the session. Its context window decides how much you can show it at once. The Guide's shorthand for this is Persona = Model: the model is the user persona.

So an interface is good or bad for a given model. A tool surface that a frontier reasoning model navigates easily can trip a small, fast model on every other call.

## In practice

Here is how the same interface choices tend to land with two personas. These are typical tendencies, not benchmark results, and your own models are the only reliable test.

| Interface choice | Large reasoning model | Small, fast model |
| A bare `[]` from a search | may doubt it and spend turns checking | more likely to take it as "nothing exists" |
| A 36-character ID from 30 turns back | usually copies it correctly | more likely to garble a character |
| A custom query syntax with one example | often adapts | often falls back to SQL it already knows |

Notice that the right column is where interface fixes pay off most. The large model hides design flaws by spending turns and tokens. The small model shows them as outright errors.

## Why it matters

Changing models changes your user. Teams often prototype on the largest model and then move to a smaller one to cut cost or latency, and an interface that leaned on the big model's slack starts failing. A useful rule is to design for the weakest model you plan to run, then test with each one.

## What to do about it

Change the interface before you add inference. In a Research diary test of tool search, a small local model added to filter results kept exactly the needed tools on 0.74–0.76 of queries, at seconds per search on cloud CPUs. Splitting the request into one query per operation let a free rule reach 0.84, with no added latency.

H-05 Align with Interface Priors sticks to conventions most models learned in pretraining, the common ground across personas. H-07 Local Handles & Progressive Disclosure replaces long IDs with short handles and keeps tool catalogs small, which helps smaller models most. H-10 Poka-Yoke Boundaries catches malformed arguments inside the call, where any model can recover from them in one turn.

## Related

An interface prior is how well a particular model already knows an interface, and it differs from one model family to the next. Inference distance is one of the dimensions where personas differ most: how hard it is to reproduce an argument accurately from far back in context. The Teaching Cost Law charges each persona a different price for the same unfamiliar tool.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/persona-equals-model
