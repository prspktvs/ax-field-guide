# L-26 Token Scent

> Navigational hints showing where answers live without full ingestion.

Step off a plane in a big airport and a sign tells you three things at once: "Gates B20-B38 →, 12 min walk." You learn what is that way, which direction to go, and what the trip will cost you. You choose your route without walking every corridor first.

Agents need the same kind of sign, and they need it in text. A person scans a results page in a second and spots the promising link. An agent has only what the tool returns. Token scent is the name for the cues in a response that point to where an answer lives without including the answer itself: counts, labels, one-line previews, sizes, and the exact call that opens the next door. The idea comes from the _information scent_ that Peter Pirolli and Stuart Card described for human foragers. The agent version adds one cue humans rarely need, which is the cost of following the trail in tokens.

## In practice

A coding agent searches a large repository for how retries work. Here is a response with strong scent:
query "retry policy" · 23 matches in 7 files (top 3 shown)
src/net/retry.ts           14 matches · 2,100 tok · exports RetryPolicy, backoff()
src/net/client.ts           5 matches · 6,800 tok · uses RetryPolicy in request()
docs/adr/0012-retries.md    2 matches ·   900 tok · "Why we cap retries at 3"
+4 files (2 matches) → search_code(query="retry policy", page=2)
`

Notice what each line lets the agent decide. It can read the 900-token design decision first, open the 2,100-token module next, and skip the 6,800-token client unless it has to. Compare two weaker designs. Full file contents for all seven files would cost tens of thousands of tokens. Bare paths would be cheap, with no scent at all, so the agent would have to open files blindly to learn what they hold.

## Why it matters

Without scent, the agent forages blind, and opening things to see what is inside them is the most expensive way to search. Each blind read adds turns and stays in the window. Misleading scent is worse than none: a file labeled "retry config" that holds no retry logic sends the agent confidently down the wrong path.

## What to do about it

H-03 Token Hygiene & High Observation Yield pairs every summary with a pointer, and scent is what makes that pointer worth following. H-07 Local Handles & Progressive Disclosure supplies the short handles and depth levels that let the agent open just the part it chose. H-02 Affirmative Null Observations applies scent to the empty case, where it saves the most turns.

## Related

Observation yield stays high without losing anything when scent names what was left out. Push vs. pull context depends on scent, because an agent can only pull just in time if it knows what exists. Null observations are where missing scent hurts most, since an empty result without a hint leaves the agent only guesses.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/token-scent
