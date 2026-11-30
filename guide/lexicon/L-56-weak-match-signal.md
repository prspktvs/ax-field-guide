# L-56 Weak-Match Signal

> A calibrated flag that no result fits well, even when results exist.

A dating app in a town of forty people will still show you a "top match" every morning. The ranking can't say "nobody here suits you." It can only sort whoever is there, and somebody always comes first.

Tool search has the same habit. An agent connected to a payments API is asked for the weather. It searches for a weather tool and gets back eight payments tools, neatly ranked. A "no results" message never fires, because a ranked search _never_ returns zero. So the agent reads the list as a near miss and rephrases.

The answer it needed was an empty result in disguise. The Guide calls an answer of _nothing_ a null observation, and a ranked list with nothing relevant in it is one. A weak-match signal is the flag that says so out loud: results exist, and the best of them is still a poor fit.

## In practice

Here is an illustrative response from a help desk API's `search_tools`, after the agent asked for "book a flight to Lisbon":
{
  "tools": ["create_ticket", "list_agents", "… 6 more hits"],
  "shown": 8,
  "match": "weak",
  "hint": "No tool closely matches the query. If none fits, call report_gap; do not search again."
}
`

The list is still there, so the agent can check it. What changed is the `match` field and a hint that names the exit. Without them, the same eight tools invite one more phrasing.

The flag is only as good as the number behind it. Hybrid search fuses keyword and embedding scores into one ranking, and a fused score only says how hits compare _with each other_. Raw embedding similarity says how close the best hit is _to the request_. In a Research diary test, raw similarity separated "nothing fits" best: an AUC (0.5 is a coin flip, 1.0 is perfect) of 0.99, against 0.96 for the fused score and 0.85 for word coverage. Hold that loosely: there were only 12 no-tool queries, and the result did not carry over to long task prompts.

## Why it matters

Without the flag, the weather request in that test took 5, 8 and 5 searches over three attempts before the agent admitted the gap. That loop of near-identical calls that change nothing is a thrash trap. The user waits through all of it for one sentence: "I can't do that." With the flag, searches per task fell from 1.44 to 0.95, all of the saving on tasks no tool could do. Success didn't measurably change, so the gain is time and budget, not answers.

## What to do about it

H-16 Calibrated Discovery is the main fix: flag weak matches in ranked search, calibrate the threshold on raw similarity using the short queries agents actually send, and recalibrate whenever the embedding model changes. H-02 Affirmative Null Observations supplies the wording: treat a weak match as an empty result, say where the search looked, and name the next move.

## Related

A weak match is a null observation dressed as a full list, so the same rule applies: say what was checked. Left unflagged, it leads into a thrash trap, since every rephrasing returns another plausible list. A per-operation query is the other half of calibrated discovery: the flag fixes what the search says back, and the split fixes what the agent asks.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/weak-match-signal
