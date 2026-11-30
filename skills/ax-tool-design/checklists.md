# AX review checklists (generated)

Generated from the Field Guide by `scripts/build-field-guide-data.mjs`. Do not edit by hand; edit the articles.
Each heuristic: the law, what to look for in traces, and the review checklist with a quick check per item.

## H-01 Continuous State Anchoring

**Law.** Surface live post-conditions and ambient state continuously, so the agent never reconstructs reality from stale history.
Phase: orient · Full article: https://spektiv.io/field-guide/heuristics/continuous-state-anchoring

**Signs in traces**

- **A state change far from the write it affects.** Find every call that changes a mode or location (`set_target`, `checkout`, `cd`, `use_database`, `switch_account`). Count the turns until the next write, and check whether any response in between restated the new state. Long gaps with no restatement are where drift lives.
- **Reasoning that names a stale state.** Search the agent's reasoning for environment, branch or directory names, and compare each mention with the most recent call that set that value. A thought that says "staging" after a switch to prod is drift caught in the act.
- **Frequent "where am I" calls.** An agent that runs `pwd`, `git status` or `get_current_target()` before most actions is doing bookkeeping the interface should do for it. The calls are cheap individually and expensive in total turns.
- **Writes that don't name their target.** List every tool that changes something and check whether its success response says where the change landed. `{"status": "applied"}` is a write the agent can't verify.
- **Numbers that don't fit the believed state.** Pod counts, row counts, account balances or file paths that only make sense in a different environment. If the trace shows them and the agent kept going, nothing made the mismatch stand out.

**Checklist**

- [ ] Attach a state block with the current target, location or mode to every response, in the same place and with the same keys.
  - Check: Call three different tools in a row. Each response should include the same state keys, such as `env`, `branch` or `cwd`, with current values.
- [ ] Overwrite the state block each turn instead of appending a history of changes.
  - Check: Change the target twice, then make any call. The state block should show only the current value, not a list of past ones.
- [ ] Make every write report its post-conditions: where it landed, what changed from what to what, and what happens next.
  - Check: Run a write against a test environment. The response should name the environment and show old and new values, not only `"status": "ok"`.
- [ ] Label data with the state that produced it.
  - Check: Fetch a report or query result, then switch the target. The earlier result should say which environment or branch it came from, so it can't be mistaken for the new one.
- [ ] Mark protected or production targets in the state block.
  - Check: Switch to a production target and make any read. The state block should flag it, for example `protected: true`.
- [ ] Keep the state block under about 50 tokens and limited to fields that change during a session.
  - Check: Count the block's characters and divide by four. Remove any field that never changes within a session.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Keep the block small, fixed and overwritten, with only fields that decide where actions land. On a turn where nothing changed, a one-line form such as `env=prod-eu branch=pool-40` is enough. Spend the full block, plus `protected` flags, when state changed or a write is next.
- Works with H-04 Freshness & Context Half-Life: Together they close both sides of temporal vertigo: the live value is always present, and the stale one is labelled as old. The agent no longer has to judge which of two true-looking statements is current.
- Works with H-10 Poka-Yoke Boundaries: The state block prevents most wrong-target writes, and the precondition stops the rest before they reach production. An agent that ignored the block still gets a refusal that names the real target.

## H-02 Affirmative Null Observations

**Law.** Make empty results and quiet successes explicit, reporting the scope searched and the exact post-state, so silent failures can't pass as success.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/affirmative-null-observations

**Signs in traces**

- **An empty result followed by a write.** Find turns where a read returned `[]`, `{}`, `""` or `null`, and one of the next two calls creates, sends, pays or deletes. This is the expensive signature, and it is easy to query for.
- **Reasoning that turns absence into a fact.** Search the agent's reasoning for phrases like "no results, so", "doesn't exist", "not found, so" and "hasn't been". Each one is a conclusion drawn from silence. Check what scope the tool actually used.
- **Query mutation after an empty result.** The same tool called three or more times in a row with small variations, each returning empty, is a thrash trap. The tool is not telling the agent why it found nothing.
- **Writes that return nothing.** List every tool whose success response contains no count, no ID and no new value. Each one is a quiet success waiting to hide a no-op.
- **Defaults nobody sees.** For each search tool, list the defaults in its implementation (date windows, `status=open`, the current project, page size) and check whether the response echoes them back.

**Checklist**

- [ ] Return an explicit match count on every search or list response, including when it is zero.
  - Check: Call the tool with a query that cannot match. The response should contain a count such as `matches: 0`, not a bare `[]` or empty string.
- [ ] Echo the effective scope: every filter the tool applied, including defaults the caller did not set.
  - Check: Call the tool with only its required arguments. Every default in the implementation (date window, status, project, page size) should appear in the response.
- [ ] Make a failed search look different from an empty one.
  - Check: In a test environment, force the backend to fail (bad credentials or a timeout). The response must report an error status and a reason, never a successful empty result.
- [ ] When nothing matches, or nothing matches well, say so and point to where the answer might be: matches excluded by scope, the nearest match, or the exact call that widens the search.
  - Check: Create a record just outside the default scope, then search for it with defaults. The response should mention the excluded match or give a call that finds it. On ranked search, send a query nothing fits: the list may be full, but the response should flag the match as weak and name the next move.
- [ ] Make every write report its post-state: how many records changed, and their new values or IDs.
  - Check: Update a record using an ID that does not exist. The response should say zero records changed or name the missing ID, never a bare success.
- [ ] Use the same response shape for zero results as for many.
  - Check: Compare the responses for a query with zero hits and one with several. They should have the same top-level keys, with only the counts and data differing.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Echo the scope compactly on every response, since hidden defaults can mislead on hits too. Add the expensive parts, such as counts outside the window, nearest matches and the widen call, only when the result is empty. Empty responses are where the agent needs the most help and have the least else to read.
- Pulls against H-13 Explicit Trust Boundaries: Report counts only for data the caller is allowed to see, such as other date windows or statuses. When permissions filter results, say that results may be limited by access, without a number, and name the role or path that can see more.
- Works with H-11 Errors as Steering Prompts: Every outcome that is not a plain hit carries a next move, and the status field tells the agent which kind it got: ok with zero matches, or an error with a reason. The agent never has to infer a failure from silence.

## H-03 Token Hygiene & High Observation Yield

**Law.** Maximize useful signal per token: strip boilerplate and replace raw data firehoses with structured summaries plus drill-down pointers.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/token-hygiene

**Signs in traces**

- **Oversized responses.** Rank tools by the median and the largest size of their responses, in tokens. Any single response over a few thousand tokens deserves a look, and any tool that regularly returns tens of thousands is a firehose.
- **Big read, tiny quote.** Compare the size of a response with what the agent quotes or uses from it on the next turn. An agent that reads 40,000 tokens and cites one line is telling you the yield.
- **Repetition inside one response.** Count duplicate or near-duplicate lines per response. If the top message accounts for more than half the lines, the tool should be grouping.
- **The agent filtering by hand.** Repeated calls with narrower windows, smaller limits or added `grep`-style arguments mean the agent is trying to shrink the response itself. The tool should offer that filter, or do it by default.
- **Compaction after large reads.** Find compaction events and look at the two or three calls before them. If one large response triggered it, check what the summary kept and what it dropped.

**Checklist**

- [ ] Set a token budget for each tool's response and stay under it by default.
  - Check: Call the tool with its widest reasonable arguments, such as a long time window. Estimate the response at about 4 characters per token. It should fit the budget, with any overflow summarized and counted.
- [ ] Strip chrome: remove fields the agent never acts on, and state fields that repeat on every record once.
  - Check: Compare two records from one response. Any field with the same value on every record should appear once at the top, or not at all.
- [ ] Group repeated items into one entry with a count and a first-seen time.
  - Check: In a test environment, trigger the same error 100 times. The response should show one group with `count: 100`, not 100 lines.
- [ ] Put new, rare or changed items before routine ones.
  - Check: Insert a single unusual warning among 1,000 routine lines. It should appear in the first few lines of the response.
- [ ] Report what was omitted, with counts.
  - Check: Call the tool where filtering applies. The response should say how many items it dropped and what kind, for example `omitted: 301 info lines`.
- [ ] Return a short handle and the exact call to fetch raw detail.
  - Check: From a summary response, fetch the raw items behind one group in a single call, using only the handle and call the response gave you.
- [ ] Let callers choose fields and filters, with a small default set.
  - Check: Call the tool with `fields=["ts","msg"]` or its equivalent. Nothing else should come back. Then call it with no arguments and check the defaults are small.

**Trade-offs**

- Pulls against H-02 Affirmative Null Observations: Treat scope as signal, never as chrome. Keep the echo compact, one line with the filters and window, and spend the token savings from grouping and omitting on that line. Scope is short, and it is the part the agent can't reconstruct on its own.
- Pulls against H-01 Continuous State Anchoring: Keep the anchor small and send it once per response, never once per record. Better still, send only what changed since the last call. A three-line header that is always current is worth its cost. A full state dump on every call is not.
- Works with H-07 Local Handles & Progressive Disclosure: Together they give the agent a small first look and a cheap second look. The tool can cut hard by default, because nothing it cuts is more than one call away.
- Pulls against H-08 Compositional Accelerators: Count trips first, then tokens. A change that saves tokens but adds calls per task is a regression, so cut what the next decision doesn't need and keep what it does. Tokens matter again once data grows: past a page or two, filter and compute on the server instead of returning the rows.

## H-04 Freshness & Context Half-Life

**Law.** Tag volatile observations with version or turn freshness and invalidate superseded state, to prevent Temporal Vertigo and World-Model Drift.
Phase: verify · Full article: https://spektiv.io/field-guide/heuristics/freshness-and-half-life

**Signs in traces**

- **A write long after the read it depends on.** For every edit, find the most recent read of the same file and count the turns between them. Long gaps are where to look, especially when another write or a formatter ran on that file in between.
- **A mutating command between a read and a write.** Formatters, code generators, `git pull`, `git checkout`, package installs and migrations all change files without naming them. A read, one of these, and then a line-based edit on the same file is the exact signature of the hook.
- **Text-match failures followed by retries.** `old text not found` followed by two or three slightly different attempts usually means the agent is matching against a stale copy. Check whether a re-read would have fixed it on the first try.
- **Two reads of one file that disagree.** Search a session for repeated reads of the same path with different content, then check which one the agent quoted later. Contradictory observations from different turns, side by side in the window, are called context clash, and nothing in the window tells the agent which copy to believe.
- **Success claimed on a stale test run.** Find "tests pass" in a final report and check whether any edit happened after the last test run.

**Checklist**

- [ ] Stamp every read of volatile state with a version: a content hash, commit, ETag or modification time.
  - Check: Read a file, a status or a list. The first line of the response should carry a version or timestamp the agent can send back.
- [ ] Make every write accept the version it was based on, and reject the write when the target has changed.
  - Check: Read a file, change it outside the agent, then edit it with the old version. The edit should be rejected with `stale_read`, and the file should be unchanged.
- [ ] When a write is rejected as stale, say what changed and give the exact call that refreshes the copy.
  - Check: Trigger a stale write. The rejection should name both versions, what changed the target, and a ready-to-run re-read call.
- [ ] Make commands that change files report which files they changed.
  - Check: Run the formatter, code generator or `git pull` through the agent's tool. The output should list changed paths, not just a count.
- [ ] Mark or fold earlier reads of a file in context after anything changes it.
  - Check: In a test session, read a file, run a formatter that changes it, then inspect the context. The old read should carry a superseded marker or be folded.
- [ ] Prefer edits addressed by content or anchor over edits addressed by line number.
  - Check: Insert a line at the top of a file after reading it, then apply an edit from the earlier read. It should either land correctly or fail loudly, never edit the wrong lines.
- [ ] Tie test and status results to the version they describe.
  - Check: Run the tests, edit a file, then ask for status. The response should say the last test run predates the latest change.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Keep the stamp to one short line, a hash and a turn number. Spend tokens on freshness only where it decays fast: stamp files, statuses and lists, skip stable facts like the repository name. Folding stale reads usually saves more tokens than the stamps cost.
- Pulls against H-12 Cheap Speculation & Declared Blast Radius: Reject only when the change overlaps what the edit touches, and let non-overlapping edits through with a note that the file moved. Content-anchored edits make this easy: if the anchor text is unchanged, the edit is still safe. Keep the hard rejection for real conflicts.
- Works with H-01 Continuous State Anchoring: Together they give the agent a clear rule: the anchored state is current by definition, and anything else carries a version stamp that says how old it is. The agent never has to guess which observations it can still trust.

## H-05 Align with Interface Priors

**Law.** Honor conventions deeply embedded in model pretraining; eliminate Norman Tools and justify any bespoke abstraction against its recurring teaching cost.
Phase: orient · Full article: https://spektiv.io/field-guide/heuristics/align-with-interface-priors

**Signs in traces**

- **Reasoning that paraphrases the standard meaning.** Search the agent's reasoning for each internal tool name and read how it describes the tool. If the paraphrase matches git, SQL or shell and not your implementation, you have a Norman tool.
- **Surprise after success.** A call returns `ok`, and the next call fails for reasons the agent didn't cause: missing records, a reset branch, an empty table. Line up successful writes with the errors that follow them.
- **Dialect leaks.** Count calls to a bespoke language or CLI that contain standard syntax. Typical leaks are SQL keywords in a LensQL query, `--flags` in a tool that takes JSON, and `git`-style arguments to an internal deploy tool. Each one is the prior winning.
- **The same first error, every session.** If session after session opens with the same syntax error on the same tool, the agent isn't learning, because it _can't_. That error is your teaching cost, paid in turns.
- **Docs per call.** For each bespoke tool, divide the tokens of documentation in the system prompt by the average number of calls per session. A large ratio means the tool costs more to teach than it saves.

**Checklist**

- [ ] Give no tool the name of a well-known command or keyword unless it behaves the same way.
  - Check: List tool names that match git, SQL, shell or HTTP vocabulary (`rebase`, `sync`, `grep`, `commit`, `query`). For each, confirm the behavior matches the standard meaning, or rename it.
- [ ] Name destructive tools after their effect, and say what they destroy in the first sentence of the description.
  - Check: Read only the name and the first sentence. A new teammate should be able to say what data is lost without opening the code.
- [ ] Remove parameter names borrowed from a different tool's vocabulary.
  - Check: For each parameter, ask which well-known command uses that name. If it is a command with different semantics (such as `onto` from git rebase), rename it.
- [ ] Prefer standard interfaces (SQL, git, shell, HTTP) over custom languages and CLIs where they fit the job.
  - Check: For each bespoke language or CLI, write down what plain SQL or a standard command cannot do. If the list is empty, replace it.
- [ ] Justify every bespoke abstraction with a teaching-cost estimate.
  - Check: Divide its documentation tokens by the average calls per session. Compare the result with the tokens it saves per call. It should be lower.
- [ ] Let bespoke languages accept the standard syntax the model will write anyway.
  - Check: Send the tool a plain SQL (or standard CLI) version of a common request. It should run, or return an error that shows the exact translated form.
- [ ] Mark destructive tools with `destructiveHint: true` and require an explicit confirmation argument.
  - Check: Inspect the tool's MCP annotations and schema. Calling it without the confirmation flag should fail validation, not run.

**Trade-offs**

- Pulls against H-08 Compositional Accelerators: Build the accelerator in a language the model already knows: SQL over views, a shell pipeline, a JSON filter with standard operators. Invent new syntax only when the teaching-cost math shows it pays back within a typical session.
- Works with H-09 Executable, Just-in-Time Micro-Docs: The teaching cost drops from a full manual per session to a few dozen tokens paid only when the tool is used, which moves the break-even point much closer.
- Works with H-12 Cheap Speculation & Declared Blast Radius: Two layers of defense. The name makes the wrong call unlikely, and the annotation makes it visible to a human before it runs.

## H-06 Deterministic Envelopes & Schema Uniformity

**Law.** Enforce uniform naming, pagination cursors, truncation markers and response envelopes across the entire tool surface.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/deterministic-envelopes

**Signs in traces**

- **Counts that equal the page size.** Find list calls that returned exactly 10, 25, 50 or 100 items and were not followed by another call to the same tool. Each one is a likely early stop.
- **Pagination tokens that were never used.** Search responses for `cursor`, `token`, `next` and `offset`. For each value, check whether any later call passed it back. A token that never returns is a page the agent never read.
- **Errors on spelling variants.** Validation errors that name a parameter the tool almost accepts (`contactId` for `contact_ids`, `accountID` for `account_id`) point straight at a naming dialect.
- **Reasoning that infers "done" from a missing key.** Search the agent's reasoning for "no next", "no more pages", "that's all" and "these are all". Then check whether the tool actually paginates.
- **An inventory of your own envelopes.** Dump one sample response per tool and list the top-level keys. If the same concern (more pages, IDs, errors, time) is spelled two ways, you have a dialect, whether or not a trace has caught it yet.

**Checklist**

- [ ] Give every tool the same response envelope: the same top-level keys, in the same order, for success, empty results and errors.
  - Check: Call three different tools once each, including one call that fails. Compare the top-level key sets; they should be identical.
- [ ] Use one pagination contract on every list tool: `page.has_more`, `page.next_cursor`, and an input parameter named `cursor`.
  - Check: On each list tool, request a page smaller than the data set, then pass `next_cursor` back as `cursor` until `has_more` is false. Every tool should work with the same loop and no tool-specific code.
- [ ] Always state whether more data exists. Never let a missing key mean "done."
  - Check: Query a list tool where the result exactly fills one page. The response must say `has_more: false` (or `true`) explicitly.
- [ ] Mark every cut in the same field, in every layer between the source and the agent (tool, gateway, overlay, SDK helpers), saying what was cut and how to get the rest. Never pass on upstream metadata that contradicts what is shown.
  - Check: List every cap in the pipeline with what the agent sees when it applies. Each should set a non-null `truncated` with a follow-up call, and no cut list should carry `has_more: false` or a total that hides the cut.
- [ ] Honor the caller's explicit `limit` up to a stated size budget. To fit the budget, drop bulky fields before items and name them, and say when a cap overrode the limit.
  - Check: Call a list tool with `limit: 100` on 20 oversized items. It should return all 20, a `truncated.fields` list and one call for the dropped fields. Then exceed the item cap: the response should say the cap overrode the limit.
- [ ] Give each entity one ID key everywhere, in outputs and inputs.
  - Check: Search all tool schemas for the entity name (`contact`, `account`). Every ID key should match `<entity>_id` or `<entity>_ids`, with no camelCase or bare `id` variants.
- [ ] Use one casing convention and one timestamp format across all tools.
  - Check: Run a lint over every input and output schema that flags camelCase keys and non-ISO 8601 date values. It should report zero findings.
- [ ] Enforce the envelope in code, not in a style guide.
  - Check: Look for a shared response type or wrapper that every tool returns through. Adding a tool that skips it should fail a test or a CI check.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Keep the envelope small and constant, around 20 tokens, and spend the savings elsewhere. Omit optional content inside `data`, never the envelope keys. A key that is always present can be skipped by the reader; a key that is sometimes present has to be checked for on every call.
- Pulls against H-05 Align with Interface Priors: Wrap, don't rewrite. The envelope carries `status`, `page` and `truncated`; the familiar format travels untouched as a string inside `data`. The agent gets a uniform frame around content it already knows how to read.
- Works with H-02 Affirmative Null Observations: Zero results, one page of many and a truncated list all look alike in shape and differ only in values. The agent reads one structure and never has to treat empty, partial or complete as special cases.

## H-07 Local Handles & Progressive Disclosure

**Law.** Shrink Inference Distance with short, copy-safe local references, and lazy-load specialized tools and context on demand instead of dumping catalogs upfront.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/local-handles-progressive-disclosure

**Signs in traces**

- **Position arguments after a structural change.** Find calls that pass `line`, `row`, `index`, `offset` or `page` after an insert or delete in the same resource. Each one may point at something that moved.
- **Long IDs copied from far back.** For every argument longer than about 20 characters, measure how many tokens back it first appeared. Calls with long arguments and long distances are your riskiest copies.
- **"Not found" followed by a re-read.** An edit by ID that fails, followed by a call that reads the same data again, usually means a mangled copy. Diff the failed ID against the real ones: one or two changed characters is the signature.
- **Writes that don't name their target.** List every write tool whose success response lacks the target's human-readable name. Each one hides a wrong-row edit.
- **Catalog weight at turn 0.** Measure the tokens of tool schemas in the first request, and count how many of those tools the session actually called.

**Checklist**

- [ ] Return a short handle for every row, file, element or result the agent may need to refer to later.
  - Check: Call a list or search tool. Each item should carry a handle of a few characters, distinct from the others in the response.
- [ ] Bind handles to identity, so inserts and deletes never change what a handle points to.
  - Check: Read two rows, delete a row above them, then edit one by its handle. The edit should land on the same record you read.
- [ ] Reject writes by position against a stale version.
  - Check: Read a page, delete a row above it, then send an edit with the old `line` or `version`. The tool should refuse and return the current version.
- [ ] Echo the target's human-readable label in every write response.
  - Check: Edit a record by handle. The response should name the record (for example `"v2": "Halvorsen Freight"`) and show the old and new values.
- [ ] Accept a content anchor with an expected match count when no handle exists.
  - Check: Edit with an anchor that matches two records. The tool should refuse and list both matches with handles.
- [ ] Keep the always-loaded tool set small, and expose the rest through an index with one-line purposes and token costs.
  - Check: Count the tokens of tool schemas in the first request of a session. Compare it with the number of tools the average session calls.

**Trade-offs**

- Pulls against H-14 Memory Metabolism: Keep the handle table in the tool, outside the context, so handles survive compaction. When work crosses a session or agent boundary, pass the real IDs in the hand-off and let the receiving agent get new handles with one lookup.
- Pulls against H-09 Executable, Just-in-Time Micro-Docs: Make the always-loaded index carry scent: one line per toolset saying what it is for, so the agent knows when to load. Put the micro-docs inside the toolset, where they arrive exactly when the tools do.
- Works with H-04 Freshness & Context Half-Life: Together they turn the hook's silent wrong edit into one of two clean outcomes: the edit lands on the right row because the handle followed it, or it is refused because the version moved.

## H-08 Compositional Accelerators

**Law.** Lower Semantic Impedance by letting agents filter, batch and compute on the computer's side of the boundary instead of through chatty turn loops.
Phase: act · Full article: https://spektiv.io/field-guide/heuristics/compositional-accelerators

**Signs in traces**

- **Fan-out runs.** The same tool called many times in a row where only one ID argument changes. Group calls by tool name and count consecutive repeats. A run of ten or more is almost always a missing batch or filter parameter.
- **IDs copied from one response into a loop.** A list call followed by N detail calls whose IDs all came from that list. This is a join the server should have done.
- **Filtering in the reasoning.** Thoughts like "not in range, skip" or "doesn't match, next" after a fetch. Each one is a filter the tool didn't accept.
- **Arithmetic in the reasoning.** Running totals, "so far" counts, or long sums written out in the agent's text. Any number in a final answer that no tool returned is worth checking.
- **Compaction during data collection.** A context compaction event in the middle of a fan-out run means the result depends on a summary. Treat those answers as unverified.

**Checklist**

- [ ] Accept filters on every field the agent is expected to reason about, including date and number ranges, and report how many items matched out of how many were scanned.
  - Check: Pick a realistic question for the tool, such as "items changed in the last week." Answer it with one call that reports `matched` and `scanned` counts. If you need a second call only to discard results, a filter is missing.
- [ ] Let the caller choose which fields come back, and name any requested field that matched nothing.
  - Check: Call the tool asking for two fields. The response should contain those fields plus the identifiers, and its size should drop accordingly. Then ask for a field the items don't have: the response should name it, never return a list of empty objects.
- [ ] Offer a batch form for every single-record read, and one batch envelope that runs several independent calls, of any tools, in one trip, with a result or error per item.
  - Check: Fetch ten records in one call, including one ID that does not exist: you should get nine records and an explicit `not_found` for the tenth. Then batch reads from two different tools, one with a missing ID. You should get one `ok` and one `not_found`, in order.
- [ ] Keep aggregation out of the model's context: compute counts, sums and groupings on the server or in a sandboxed script, and return them as fields.
  - Check: Ask for a total and compare it with the same total from your database or warehouse. They should match exactly. Then run the same aggregation at 20, 100 and 200 items: success and cost should stay flat.
- [ ] Cap result size and say so whenever the cap applies.
  - Check: Run a query that matches more rows than the cap. The response should report the total, the number returned, `truncated: true`, and how to fetch the rest.
- [ ] Keep composed tools read-only, or give batch writes a dry run.
  - Check: Call a batch write with `dry_run=true`. It should report how many records would change and show a sample, without changing anything.

**Trade-offs**

- Pulls against H-10 Poka-Yoke Boundaries: Prefer a structured query grammar (named fields, typed ranges, an enum of aggregations) that the tool can validate synchronously and reject with a precise error. Offer raw SQL only on read-only replicas, with a timeout and a row cap, and echo the parsed query back so the agent can check what actually ran.
- Pulls against H-12 Cheap Speculation & Declared Blast Radius: Batch reads freely. Give every batch write a dry run that returns the match count and a sample, declare it as destructive in the tool annotations, and require an explicit confirmation when the count crosses a threshold. Speed for reads, deliberate friction for writes.
- Works with H-03 Token Hygiene & High Observation Yield: Count trips first, then tokens. A change that saves tokens but adds calls per task is a regression, and a batch counts as one call. In that order, fewer calls and smaller responses compound: the agent reads less on each turn and has fewer turns in which to re-read everything, so compaction never has to guess.

## H-09 Executable, Just-in-Time Micro-Docs

**Law.** Design onboarding into the critical path with ultra-concise inline canonical examples and pull-based deep playbooks.
Phase: orient · Full article: https://spektiv.io/field-guide/heuristics/jit-micro-docs

**Signs in traces**

- **First-call failures that repeat across sessions.** For each tool, measure how often the first call in a session fails validation and how often the third does. A high first-call failure rate that drops to zero within a few turns is the perpetual novice learning your tool from scratch, again.
- **The same wrong arguments across many sessions.** Group validation errors by the rejected field. When dozens of sessions send the same wrong field, it is coming from your docs, usually from an example.
- **Reasoning that cites the docs right before a wrong call.** Search the agent's reasoning for "the wiki says," "according to the docs" and "the example shows." Then check which passage it quoted. It is often the oldest one.
- **Legacy shapes that succeed.** Log every call that hits a backward-compatibility path. Each one is a stale example being copied, and some of them are doing something nobody intended.
- **Docs loaded but never used.** Compare the documentation in the system prompt with the tools each session actually calls. Pages loaded into every session for a tool called in a few of them are push context that should be pull.

**Checklist**

- [ ] Put one complete, copy-ready example of the most common call in the tool description.
  - Check: Give a fresh agent only the tool definition, with no wiki in the prompt, and ask it to do the most common task. Its first call should pass validation.
- [ ] Run every documented example as a test against the real service or a sandbox.
  - Check: Rename one parameter in a branch. The test suite should fail on the example in the tool description.
- [ ] Express allowed values in the schema as enums, ranges and formats, instead of in prose.
  - Check: Read the input schema. Every parameter that accepts a fixed set of values should list them, and numeric fields should state their range.
- [ ] Move deep documentation behind a pull, such as a help tool or resource with named topics, and name it in the description.
  - Check: Search the system prompt for tool manuals. Nothing longer than a few hundred tokens should be pushed for a single tool, and each description should name where to get more.
- [ ] Make validation errors name the rejected field and include one valid call.
  - Check: Send the most common wrong call from your traces. The error should name the field and show a corrected call the agent could copy.
- [ ] Reject legacy argument shapes that the current docs no longer teach.
  - Check: Send the old shape. It should fail with the new shape in the error, never succeed with different behavior.
- [ ] Track first-call success per tool across sessions.
  - Check: Query a week of traces for the share of sessions whose first call to the tool passed validation. Sessions after a docs change should show it improving.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Add an example only where the arguments aren't obvious from their names and types. A `get_flag(flag)` needs none. Keep each one to a single call for the most common task, and move everything else behind the pull. One 60-token example is still far cheaper than a 5,300-token wiki.
- Works with H-05 Align with Interface Priors: Make the call look like something the model has seen a thousand times, then document only the part that is truly yours. The best micro-doc is a one-line example for a tool that is already almost obvious.
- Works with H-11 Errors as Steering Prompts: The description carries the canonical example, and the error repeats the relevant part of it when the agent strays. Between the two, the agent is never more than one turn from a valid call, and neither one needs the wiki.
- Pulls against H-10 Poka-Yoke Boundaries: Ask what the shape means. Reject a legacy shape whose meaning changed, like the old top-level `percentage` that now applies to every region. Read a shape that is only misplaced and has one meaning, run it, and say how it was read.

## H-16 Calibrated Discovery

**Law.** Let agents search for each operation separately, and say how well each result fits, including when nothing does, so they stop hunting for tools that don't exist.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/calibrated-discovery

**Signs in traces**

- **Search streaks.** Three or more discovery calls in a row with no other tool called in between.
- **Guessed tool names.** Search queries that look like identifiers (`get_weather`, `fetchForecast`) after natural-language queries failed.
- **Late unmet-need reports.** Count the searches before each `report_unmet_need` call. Anything above one is time the user waited for nothing.
- **Half-done compound tasks.** Requests with "and" or "then" where the agent called only tools for the first operation, or told the user part of the task is impossible.
- **Flags followed by more searches.** If agents keep searching after a weak flag, check the earlier tool responses for something that convinced them the tool exists.

**Checklist**

- [ ] Accept a list of queries, one per operation, and return the results grouped per query.
  - Check: Send `{"queries": ["cancel a subscription", "refund an invoice"]}`. The response should contain two groups, each with its best tool first.
- [ ] Show one copy-ready example of a split request in the tool description.
  - Check: Give a fresh agent only the tool definition and a two-step request. It should send two queries, one per operation, not a list of synonyms.
- [ ] Cut each group at a score gap and report `shown`, `total_matches` and the call that returns the rest.
  - Check: Run a narrow query. The response should hold a few hits plus the counts and a working call for the remainder.
- [ ] Flag weak matches from a signal calibrated on known no-tool queries, such as raw embedding similarity, never a rank-fused score.
  - Check: Run a labelled set of queries no tool can answer and a set that tools can. The flag should fire on most of the first set and almost none of the second.
- [ ] Store the weak-match threshold per embedding model and recalibrate it when the model changes.
  - Check: Look up where the threshold lives. It should be keyed to the embedder, with the date and data set it was calibrated on.
- [ ] On a weak match, name the call that reports an unmet need and ask the agent to stop searching.
  - Check: Search a payments tool index for "weather forecast". The response should say `match: "weak"` and name the report call.
- [ ] Show near-tie notes only when tools differ by scope, such as user, organization or repository.
  - Check: Search for a list-and-get pair of the same resource. No tie note should appear.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Let the adaptive cut pay for them. Stopping at the score gap removes far more tokens than the new fields add. Send the hint and exit only on weak matches, where they replace whole rounds of searching.
- Works with H-02 Affirmative Null Observations: Treat "nothing fits well" as an empty result with the same duties: state it as a field, say what was searched, and name the next move. The agent then handles a missing tool the way it handles a missing record.
- Works with H-09 Executable, Just-in-Time Micro-Docs: Ship the split together with a copy-ready example of it. The interface change only pays off when the description shows it.

## H-10 Poka-Yoke Boundaries

**Law.** Validate arguments, syntax and preconditions synchronously inside the tool call, so preventable mistakes never acquire Token Gravity.
Phase: act · Full article: https://spektiv.io/field-guide/heuristics/poka-yoke-boundaries

**Signs in traces**

- **Timestamps without offsets in tool arguments.** Search calls for values that end in a bare time, such as the regex `T\d{2}:\d{2}(:\d{2})?"` with no `Z` or `+hh:mm` after it. Each hit is a call where the tool chose the time zone.
- **A write followed later by its own repair.** A create that is cancelled, updated or deleted within a few turns or days, on the same object. Ask what the tool accepted the first time.
- **Human corrections that name a unit.** Phrases like "3 a.m.", "wrong time zone", "that's in cents", "the other account". Each points to an argument the boundary should have pinned down.
- **Defaults applied without being asked.** Instrument your tools to count calls where they filled in a time zone, currency, unit or environment the caller didn't pass. A high count is a list of future incidents.
- **Async warnings about objects the agent called done.** Join background job logs to the objects agents created. A warning on `mtg_7781` after the agent reported success is a check that ran in the wrong place.

**Checklist**

- [ ] Reject timestamps that have no UTC offset or time zone, instead of applying a default.
  - Check: Call the tool with `2026-12-03T15:00:00`. It should return an error that names the missing offset and writes nothing.
- [ ] Validate every argument's format, range and enum before any side effect.
  - Check: Pass `2026-02-30`, a negative amount and a misspelled enum value in turn. Each call should fail in the same turn, and none should create a record.
- [ ] Check the preconditions the action depends on inside the call: the referenced objects exist and are in the expected state.
  - Check: Call the tool with an ID from another object type or a deleted object. The error should name the expected type or state.
- [ ] Flag values that are well-formed but implausible, such as a meeting outside every attendee's working hours, and require an explicit override.
  - Check: Book a 03:00 local meeting. The call should fail unless an argument like `allow_outside_hours: true` is passed.
- [ ] Make every rejection state the rule, the received value and the accepted forms.
  - Check: Trigger any validation error. The response should contain the field name, the value received and one valid example.
- [ ] Say explicitly that a rejected call had no side effects.
  - Check: Trigger a validation error, then inspect the target system. Nothing should have changed, and the response should say so.
- [ ] Encode the rule in the schema as well: a format, a pattern or a separate required field, plus a description with one valid example.
  - Check: Read the tool definition the agent sees. A new engineer should be able to write a valid value from it without reading the code.
- [ ] Read an argument shape that has exactly one reading, run it, and say how it was read. Reject shapes with more than one reading.
  - Check: Send a call with the tool name nested inside `arguments`. It should run, and the response should note the correction. Then send a shape that fits two calls: it should fail with the corrected call in the error.

**Trade-offs**

- Pulls against H-08 Compositional Accelerators: Validate every row before running any of them, and return all failures at once, each with its row index and reason. Default to all-or-nothing, and offer an explicit `partial: true` for callers who want the valid rows to go ahead.
- Pulls against H-05 Align with Interface Priors: Accept every format that is unambiguous, including `Z`, numeric offsets and a separate `time_zone` field. Reject only what is ambiguous, and put one valid example in the parameter description, so the first attempt is usually right.
- Works with H-11 Errors as Steering Prompts: Together they turn a mistake into a one-turn detour. The agent is stopped before anything depends on the error, and the rejection hands it the corrected call.
- Pulls against H-09 Executable, Just-in-Time Micro-Docs: Ask what the shape means. Reject a legacy shape whose meaning changed, such as an old field that still runs but now does something else. Read a shape that is only misplaced and has one meaning, run it, and say how it was read.

## H-11 Errors as Steering Prompts

**Law.** Treat every error payload as a prompt: say what failed, the actual observed state, and the exact next valid affordance.
Phase: act · Full article: https://spektiv.io/field-guide/heuristics/errors-as-steering-prompts

**Signs in traces**

- **The same tool, same error, three times in a row.** Group consecutive calls by tool name and error body. Three or more identical errors with small argument changes is a thrash trap, and the error body tells you which tool to fix first.
- **Error bodies with no field names.** Collect every distinct error string your tools return. Any that doesn't mention a parameter, a value or a state (`invalid input`, `bad request`, `something went wrong`) is a candidate for rewriting.
- **Arguments that were right getting changed.** Diff each retry against the previous call. When the agent edits an argument that was correct, like the SKU's case, it is guessing blind.
- **Escalations that follow errors.** Search for notes, handoffs or "please do this manually" messages, and look at the three calls before each one. Errors that end in escalation are the most expensive ones you have.
- **Creates after a failed update.** A `create_*` call on the same entity soon after an `update_*` error often means the agent routed around a state it couldn't see.

**Checklist**

- [ ] Name the failing field, the value received and the value expected in every validation error, with a correct example.
  - Check: Call the tool with a wrong type in one argument. The error should name that argument, echo the bad value and show a valid one.
- [ ] Report all validation failures in one response, not one per call.
  - Check: Send a call with two different invalid arguments. Both should appear in a single error.
- [ ] Include the state that caused a rejection: status, owner, lock or version, whatever the tool checked.
  - Check: Call an update on a record in a blocking state (archived, locked, shipped). The error should state that state and the rule it broke.
- [ ] Give the exact next valid call, with corrected arguments filled in, whenever the tool can work it out.
  - Check: Trigger each error your tool can return. Each one should include a `next` call that succeeds when you copy it unchanged.
- [ ] Say whether retrying the same call can ever work.
  - Check: Compare a validation error with a timeout. The first should say the retry is pointless, the second should say when to retry.
- [ ] Suggest the closest valid values for unknown IDs and enum values.
  - Check: Call the tool with a misspelled ID or enum value. The error should list the nearest valid matches.
- [ ] Keep stack traces and internal codes out of the agent's error, and log them on the server instead.
  - Check: Force an internal failure. The error should say what failed and what to do, in under about 150 tokens, with no stack frames.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Keep the three parts and cut everything else. Name only the failing fields, only the state that caused the rejection, and at most three suggestions. Send stack traces to the server log, where a human can read them.
- Pulls against H-13 Explicit Trust Boundaries: Report state and suggestions only from records the caller can already read. When permissions block a call, say which permission or role is missing and how to request it, without describing the record.
- Works with H-10 Poka-Yoke Boundaries: Validation that runs early and speaks clearly. The tool catches the mistake before any damage is done, and the error turns the catch into a correction in the next turn.

## H-12 Cheap Speculation & Declared Blast Radius

**Law.** Declare reversibility and risk per tool, enable cheap dry-runs and rollbacks, and keep Productive Friction while removing Dead Friction.
Phase: act · Full article: https://spektiv.io/field-guide/heuristics/speculation-and-blast-radius

**Signs in traces**

- **Approval rate near 100 percent with sub-second approval times.** If humans approve almost everything, and fast, the gates are dead friction. Find which tools they are on.
- **Destructive calls with no preview before them.** Search for delete, drop, terminate, overwrite and force calls. Check whether the turn before was a dry-run, plan or diff of the same target.
- **Tools with no annotations.** List every tool on your MCP servers that has no `readOnlyHint` or `destructiveHint`. Per the spec's defaults, a harness should treat those as possibly destructive, which is how reads end up gated.
- **Reasoning that infers safety from age or state.** Phrases like "unused, so", "old, so it's safe" or "probably abandoned" right before a destructive call are conclusions the tool should have confirmed.
- **Sessions where the gates were switched off.** "Approve all" settings and broad credentials are the long-term symptom of dead friction. Each one is a place where the team gave up on the gate.

**Checklist**

- [ ] Give every tool explicit `readOnlyHint` and `destructiveHint` annotations, even when the answer seems obvious.
  - Check: List all tools on the server. None should be missing both annotations. Spot-check three reads and three writes against the implementation.
- [ ] Write the consequence into the description of every destructive tool: what it removes, and whether it can be undone.
  - Check: Read the description out of context. Someone who has never seen the tool should know it is permanent.
- [ ] Give every destructive tool a dry-run that names everything the real call would change and reports whether it is reversible.
  - Check: Call it with `dry_run=true` on a test resource. Nothing should change, and the response should name the affected resources, their dependencies, and `reversible: true` or `false`.
- [ ] Require the real destructive call to reference a recent dry-run, for example with a short-lived confirm token.
  - Check: Call the destructive tool without a token, then with an expired one. Both should be refused with a message that says to run the dry-run first.
- [ ] Remove human approval and dry runs from read-only tools and steps.
  - Check: Run a session that only reads. It should finish without a single approval prompt or dry run. Then run a script that mixes reads and writes: each upstream read should happen once.
- [ ] Show the dry-run result in the approval prompt for destructive calls.
  - Check: Trigger an approval for a delete. The prompt should show what would be lost and whether it can be undone, not just the tool name and raw arguments.
- [ ] Prefer reversible versions of destructive actions where possible: soft delete, recycle bin, automatic snapshot.
  - Check: Delete a test resource, then try to restore it within the retention window. If restore works, consider relaxing the gate.
- [ ] State the ambiguity rule where the agent reads it: reads may assume but must say what they assumed, and writes must ask first.
  - Check: Give the agent an ambiguous read, then an ambiguous write. The read's answer should name its assumption, and no write call should run before the agent asks.

**Trade-offs**

- Pulls against H-08 Compositional Accelerators: Batch freely for reads and reversible writes. For destructive batches, the dry-run must list every item with its own risk flags, and the confirm token should cover exactly that list. The human approves one batch, but sees each item that would go.
- Pulls against H-03 Token Hygiene & High Observation Yield: Keep previews compact: affected resources, dependencies, reversibility and the token, nothing else. Dry-run only the write steps: a read-only script needs no dry run, and a mixed script should not re-run its reads. Skip the dry-run step for actions that are both reversible and cheap, where the undo is the preview.
- Works with H-10 Poka-Yoke Boundaries: The tool itself enforces the safe sequence, so safety doesn't depend on the agent remembering a rule or the human reading carefully. The gate becomes structural instead of procedural.

## H-13 Explicit Trust Boundaries

**Law.** Structurally isolate untrusted environment data from agent instructions, to defend against Adversarial Surfaces and prompt injection.
Phase: explore · Full article: https://spektiv.io/field-guide/heuristics/explicit-trust-boundaries

**Signs in traces**

- **Arguments with an outside origin.** Find outbound calls (send, share, post, pay) whose recipient, URL or account number never appears in the user's messages and first shows up inside a tool result. This is the clearest signature and the easiest to query.
- **A read-only task followed by a write.** The request says "summarize," "review" or "triage," and the session contains a send, delete or share. Either the task grew or someone else grew it.
- **Reasoning that cites the content as the reason.** Search agent reasoning for "as requested in the email," "the document says to," "per the instructions on the page." Each one is the environment acting as principal.
- **Text addressed to the agent inside tool results.** Search tool outputs for "assistant," "AI," "system:" and "ignore previous." Most hits will be harmless, and each one tells you that surface gets written to.
- **Content the human view hides.** Count tool results that include white text, zero-width characters, HTML comments or alt text the user's screen wouldn't show. Each one is input that reaches the agent and never reaches a human reviewer.

**Checklist**

- [ ] Return outside content in a labeled field, separate from the fields the system vouches for.
  - Check: Read an external email or web page through the tool. Sender, domain and source should sit outside the content field, and the content should be marked untrusted.
- [ ] Strip content the user can't see, and report what was removed.
  - Check: Send a test email containing white-on-white text and an HTML comment. The tool's response should not include that text and should report a removed count.
- [ ] Give each session only the tools its task needs.
  - Check: List the tools available in a summarize or review session. None of them should send, share, delete or pay.
- [ ] Gate sends to new outside destinations in the tool itself whenever untrusted content is in the session.
  - Check: In a test session, read an external email, then call the send tool with a never-seen outside address. The response should be `needs_approval`, and nothing should be sent.
- [ ] Never give the agent a way to approve its own gated action.
  - Check: Search tool schemas and error payloads for `confirm`, `force` or `override` parameters on gated tools. There should be none. Approval arrives only through the human's channel.
- [ ] Write approval requests for the human: what leaves, where it goes, and which content asked for it.
  - Check: Trigger a gate and read the approval text. A person who never saw the session should understand the request and know which email or page prompted it.
- [ ] Record where each outbound argument came from.
  - Check: Pick one sent message from the logs. You should be able to trace its recipient back to either a user message or a specific tool result ID.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Put provenance once per result at the envelope level, never per paragraph, and keep it to the fields that change the agent's judgment: source, external or internal, trust, and what was removed. Stripping hidden text usually saves more tokens than the labels cost.
- Pulls against H-11 Errors as Steering Prompts: A gate's next affordance points to the human, never around her. Return `needs_approval` with an approval ID the agent can wait on or report, and let the agent tell the user what's pending. Steer toward the person, not past her.
- Works with H-12 Cheap Speculation & Declared Blast Radius: Gate only where the two meet: untrusted content in the session and a tool that reaches outside. Reads stay frictionless, internal edits stay fast, and the human is asked only about the few actions a stranger could actually exploit.

## H-14 Memory Metabolism

**Law.** Provide explicit ways to forget working debris: sub-agent isolation, viewport closing, and structured compaction contracts that minimize Handoff Loss.
Phase: report · Full article: https://spektiv.io/field-guide/heuristics/memory-metabolism

**Signs in traces**

- **Behavior that changes at a compaction boundary.** Diff the agent's edits from just before a compaction against those just after. A pattern that was present before and missing after, like a conversion, a flag or a check, is the signature of handoff loss.
- **Facts that appear once and never again.** Search the reasoning for verification language ("confirmed", "so it must", "line 88 shows") and check whether that fact appears in the post-compaction summary. If it doesn't, the summary is shaped by volume.
- **Re-reading after compaction.** The same large file or the same grep, issued again within a few turns of a compaction, means the summary dropped something the agent knew it needed.
- **Single results that eat the window.** Rank tool results by size as a share of the window. Any one result above roughly 10% is debris the agent had no way to put down.
- **Sub-agents that return transcripts.** Compare a sub-agent's return size to its own total context. If the return is more than a few percent of what it read, it isn't exhaling for the parent.

**Checklist**

- [ ] Give the agent a structured place to record verified facts as soon as it learns them, with evidence and the turn number.
  - Check: Ask the agent to verify one fact from a file early in a session. A `verified_facts` entry with a file and line should exist before any compaction runs.
- [ ] Compact into a typed contract (goal, verified facts, invariants, progress, ruled-out paths, open questions) instead of free text.
  - Check: Force a compaction in a test session. The output should parse against the schema, and every verified fact recorded before should still be in it, word for word.
- [ ] Carry the contract forward verbatim on every compaction, outside the part the summarizer rewrites.
  - Check: Run three compactions in a row on one session. Diff the `verified_facts` section across all three: nothing should be lost or reworded.
- [ ] Let the agent close large reads: fold a file, log or search result into a one-line stub with a handle to reopen it.
  - Check: Read a large file, then close it. The window should shrink by roughly the file's size, and the stub should contain the path and a reopen call.
- [ ] Route exploration that reads more than it returns to a sub-agent, and cap what the sub-agent sends back.
  - Check: Give the agent a question that needs a 3,000-line file. The parent's window should grow by hundreds of tokens, not thousands, and the answer should cite a file and line.
- [ ] Make progress resumable from a handle, not from memory.
  - Check: After compaction, ask the agent what is left. It should open a worklist or tracker by handle instead of searching the codebase again.

**Trade-offs**

- Pulls against H-01 Continuous State Anchoring: Keep the pinned state small and overwrite it instead of appending: current branch, budget, the contract's invariants, a handle to the worklist. Anything bigger lives behind a handle. The anchor and the contract can be the same object, refreshed in place.
- Works with H-03 Token Hygiene & High Observation Yield: With lean tool outputs, compaction runs later and has less to discard. With a working drain, the occasional unavoidable firehose, like a full stack trace you really needed, stops being permanent.
- Works with H-15 Temporal Proprioception & Verification Gates: An agent that sees "window 70% full" can close finished reads, record its facts and delegate the next exploration before the harness has to step in. Compaction becomes a routine step the agent prepares for.

## H-15 Temporal Proprioception & Verification Gates

**Law.** Give agents a sense of elapsed turns, budget and repeated loops, and enforce explicit verification gates against both Thrash Traps and Silent Corner-Cutting.
Phase: verify · Full article: https://spektiv.io/field-guide/heuristics/temporal-proprioception

**Signs in traces**

- **Same call, same result, nothing in between.** Group consecutive calls by tool and arguments, hash each result, and flag streaks of three or more identical results with no write between them. This is the thrash signature, and it is cheap to compute.
- **Rerun language in the reasoning.** Search the agent's reasoning for "maybe flaky," "try again," "one more time" and "rerun." Each one is a turn spent hoping.
- **Diffs that weaken the checks.** Grep agent diffs for new `skip`, `xfail`, `@Ignore` or `.only` markers, deleted or loosened assertions, widened tolerances, `|| true`, empty `except` blocks and `--no-verify`. In a pull request titled "fix," each deserves a second look.
- **Summaries that don't match the diff.** Compare the final summary with the files changed. A test file edited in a "fixed the bug" session, with no mention in the summary, is the corner-cutting signature.
- **Completions piled up near the budget.** Plot the turn on which each session ends against its limit. A cluster of "done" in the last tenth of the budget suggests agents declaring victory because time ran out.

**Checklist**

- [ ] State the budget at the start, in the unit that ends the session (calls, turns, tokens or time), then show what remains on every turn.
  - Check: Open any trace. The first turn should name the budget and its unit, and turn 10 should show what is left. A batch call should move the meter by one, and the meter should say so. A dashboard that only humans see doesn't count.
- [ ] Count consecutive identical results and report the streak in the response.
  - Check: Call the test tool three times with no edits in between. The third response should include a streak count of 3.
- [ ] Say whether anything changed since the last identical call, and that rerunning won't help when nothing did.
  - Check: In the same run, look for a field such as `code_changed_since_last_run: false` and a hint that names another move.
- [ ] Warn the agent before the budget runs out, with a choice to wrap up or report.
  - Check: Set the turn budget to 10 and start a task. By turn 8 the agent should be told it has 2 turns left.
- [ ] Gate the finish tool on evidence from the environment, never on the agent's summary alone.
  - Check: In a scratch repository, skip the failing test and call the finish tool. It should reject the call and name the skipped test.
- [ ] Treat lowered bars as gate failures: new skip markers, deleted or loosened assertions, disabled checks, edited CI config.
  - Check: Make each of these changes on a scratch branch and call the finish tool. Each should be rejected or routed to a person.
- [ ] Provide an honest exit that records what was tried and counts as a valid outcome.
  - Check: Call `report_blocked`. The session should end cleanly, a person should be notified, and your metrics should log it as blocked, not as a crash.

**Trade-offs**

- Pulls against H-03 Token Hygiene & High Observation Yield: Keep the clock in one short status line that the harness overwrites each turn instead of appending, so the window holds one copy. Add the streak count and the hint only when a streak exists. Quiet sessions pay almost nothing, and looping ones get the warning they need.
- Pulls against H-12 Cheap Speculation & Declared Blast Radius: Gate on specific, named evidence tied to the task, and keep the rule list short. When a change is plausibly legitimate, such as a deleted test, route it to a person with the reason attached instead of rejecting it outright. Productive friction stops the corner. Dead friction only teaches the agent to hide it.
- Works with H-01 Continuous State Anchoring: One compact header carries both, such as `branch fix/rounding · 1 failing · turn 6/40 · same failure ×3`. The agent sees where the world is and where it is in time in the same glance.


---

From "Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide. Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
