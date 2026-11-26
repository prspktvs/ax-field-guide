# L-32 Norman Tools

> Misleading tool names or schemas that trigger the wrong prior.

You walk up to a glass door with a long vertical bar handle. Everything about that bar says "pull." You pull. The door doesn't move, because it only opens by pushing. Designers call this a _Norman door_, after Don Norman, whose _The Design of Everyday Things_ opens with exactly this kind of door. The fault isn't yours. The handle made a promise the door didn't keep.

A Norman tool is the agent version. Its name, parameters or shape strongly suggest a behavior the model already knows, and the tool does something else. The agent isn't careless when it gets this wrong. It is following the strongest cue it was given.

## In practice

A code-search tool is exposed to the agent as `grep`:
{
  "name": "grep",
  "description": "Search files.",
  "parameters": { "pattern": { "type": "string" }, "path": { "type": "string" } }
}
`

Internally, it does a case-insensitive plain substring match. The agent, looking for unfinished work, calls it the way every `grep` it has ever seen works:
grep(pattern="TODO|FIXME", path="src/")   →   0 matches
`

The tool searched for the literal text `TODO|FIXME`, pipe included, and found none. The agent concludes the codebase has no open TODOs and reports that to the user. Nothing errored. The name triggered a strong prior, regex semantics, and the implementation quietly broke it.

The same trap hides in more dangerous places: a `get_config` that writes default values when the file is missing, a `sync` that force-overwrites local changes, a `delete` that's actually permanent while the model expects a trash folder. A read that writes is the worst kind of Norman tool, because agents call reads freely.

## Why it matters

Norman tools fail silently and confidently. The agent doesn't retry, because nothing looked wrong. Documentation rarely saves you: a sentence in the description saying "no regex" competes against the model's deep familiarity with the name, and the familiarity often wins. Every session pays the cost again, and a human reading the trace tends to blame the model.

## What to do about it

H-05 Align with Interface Priors gives the rule: if you borrow a familiar name, honor its behavior. If you can't, pick a name that carries no prior, such as `find_text`. H-02 Affirmative Null Observations limits the damage when a mismatch slips through, because echoing `"mode": "literal"` beside `0 matches` lets the agent see what actually ran. H-10 Poka-Yoke Boundaries can catch the obvious cases, such as rejecting `|` in a literal-only pattern with a pointer to the right call.

## Related

- An interface prior is the knowledge a Norman tool collides with. The stronger the prior, the more dangerous the mismatch.

- Schema affordances are the cues themselves. A Norman tool is an affordance pointing the wrong way.

- The teaching cost law explains why fixing this in documentation is expensive: you pay to unteach a prior in every session.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/norman-tools
