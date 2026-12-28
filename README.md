# Designing for Agents: The AX Field Guide

AI agents now use your product through its tools, APIs and MCP servers. They don't file bug reports. When an
interface confuses them, they guess, and the guess becomes a duplicate ticket, a second refund or a deploy to the
wrong environment.

This guide is about designing for that user: **16 heuristics**, each traced to the usability rule it grew from,
and a **63-term lexicon** for what happens inside an agent session. Every heuristic comes with the fix, the
signals to look for in your traces, a review checklist, and how it maps to the MCP spec.

Read it on the web at **[spektiv.io/field-guide](https://spektiv.io/field-guide)**, or in this repo as Markdown.
Free under [CC BY 4.0](LICENSE).

## Use it from your agent

**Claude Code plugin** (the review skill plus the Field Guide MCP server):

```text
/plugin marketplace add prspktvs/ax-field-guide
/plugin install ax-field-guide@spektiv
```

**Agent Skill only**, for Claude Code, Codex, Cursor and other tools that read SKILL.md:

```text
npx skills add prspktvs/ax-field-guide
```

Then ask your agent to review a tool, e.g. *"Review the tools in src/mcp/ with the ax-tool-design skill."*

**MCP server**, read-only, no sign-in: `https://spektiv.io/mcp/field-guide` (Streamable HTTP).

```text
claude mcp add --transport http ax-field-guide https://spektiv.io/mcp/field-guide
```

Tools: `ax_overview`, `ax_search`, `ax_get` (depth card, summary or full), `ax_traverse` and
`arf_self_check`, all read-only, plus `submit_feedback` to send a note to the authors. Entries have short handles:
H-01 to H-16, L-01 to L-63. The server also offers the review skill over the MCP Skills extension, at
`skill://ax-tool-design/SKILL.md`.

In hosts that support MCP Apps (Claude, VS Code Copilot and others), `ax_get` opens an interactive viewer:
the entry's emblem and law, a review checklist you can tick and copy as Markdown, and its trade-offs.

The same server serves the **[Agent Reliability Framework (ARF) v1](https://spektiv.io/reliability)**, also CC BY 4.0:
40 controls that make AI agents reliable, in 6 areas (tool replies, permissions, result checks, time and cost limits, testing, human oversight),
with 23 warning signs, 22 metrics, 102 cited references and 36 public cases. Each area is rated at one of four
levels, from hoped to measured. Handles: ARF, AR-1 to AR-6 (areas), AR-1.1 to AR-6.6 (controls). `ax_search` searches the Field Guide and
ARF together by default. `arf_self_check` runs the framework's 30-question [Self-check](https://spektiv.io/reliability/check) from answers the
person gives the agent, and returns each area's level, the weakest area and the next controls. It stores nothing.
This repo holds the Field Guide only. The framework is on the web and in [llms-full.txt](https://spektiv.io/llms-full.txt).

**What the MCP server receives:** your agent's tool calls (the entry it asks for, its search text, Self-check answers, or feedback you choose to send, which goes to the authors as a chat message). It keeps a
usage log of the method, tool name, entry handle (e.g. H-02 or AR-2.3), client software name and latency. It never logs
search text, IP addresses or any other argument.
The skill runs locally and sends nothing. Privacy policy: https://spektiv.io/privacy

## The 16 heuristics

### Perception & State

| | Heuristic | Law |
|---|---|---|
| [H-01](guide/heuristics/H-01-continuous-state-anchoring.md) | [Continuous State Anchoring](https://spektiv.io/field-guide/heuristics/continuous-state-anchoring) | Surface live post-conditions and ambient state continuously, so the agent never reconstructs reality from stale history. |
| [H-02](guide/heuristics/H-02-affirmative-null-observations.md) | [Affirmative Null Observations](https://spektiv.io/field-guide/heuristics/affirmative-null-observations) | Make empty results and quiet successes explicit, reporting the scope searched and the exact post-state, so silent failures can't pass as success. |
| [H-03](guide/heuristics/H-03-token-hygiene.md) | [Token Hygiene & High Observation Yield](https://spektiv.io/field-guide/heuristics/token-hygiene) | Maximize useful signal per token: strip boilerplate and replace raw data firehoses with structured summaries plus drill-down pointers. |
| [H-04](guide/heuristics/H-04-freshness-and-half-life.md) | [Freshness & Context Half-Life](https://spektiv.io/field-guide/heuristics/freshness-and-half-life) | Tag volatile observations with version or turn freshness and invalidate superseded state, to prevent Temporal Vertigo and World-Model Drift. |

### Action & Ergonomics

| | Heuristic | Law |
|---|---|---|
| [H-05](guide/heuristics/H-05-align-with-interface-priors.md) | [Align with Interface Priors](https://spektiv.io/field-guide/heuristics/align-with-interface-priors) | Honor conventions deeply embedded in model pretraining; eliminate Norman Tools and justify any bespoke abstraction against its recurring teaching cost. |
| [H-06](guide/heuristics/H-06-deterministic-envelopes.md) | [Deterministic Envelopes & Schema Uniformity](https://spektiv.io/field-guide/heuristics/deterministic-envelopes) | Enforce uniform naming, pagination cursors, truncation markers and response envelopes across the entire tool surface. |
| [H-07](guide/heuristics/H-07-local-handles-progressive-disclosure.md) | [Local Handles & Progressive Disclosure](https://spektiv.io/field-guide/heuristics/local-handles-progressive-disclosure) | Shrink Inference Distance with short, copy-safe local references, and lazy-load specialized tools and context on demand instead of dumping catalogs upfront. |
| [H-08](guide/heuristics/H-08-compositional-accelerators.md) | [Compositional Accelerators](https://spektiv.io/field-guide/heuristics/compositional-accelerators) | Lower Semantic Impedance by letting agents filter, batch and compute on the computer's side of the boundary instead of through chatty turn loops. |
| [H-09](guide/heuristics/H-09-jit-micro-docs.md) | [Executable, Just-in-Time Micro-Docs](https://spektiv.io/field-guide/heuristics/jit-micro-docs) | Design onboarding into the critical path with ultra-concise inline canonical examples and pull-based deep playbooks. |
| [H-16](guide/heuristics/H-16-calibrated-discovery.md) | [Calibrated Discovery](https://spektiv.io/field-guide/heuristics/calibrated-discovery) | Let agents search for each operation separately, and say how well each result fits, including when nothing does, so they stop hunting for tools that don't exist. |

### Safety, Boundaries & Recovery

| | Heuristic | Law |
|---|---|---|
| [H-10](guide/heuristics/H-10-poka-yoke-boundaries.md) | [Poka-Yoke Boundaries](https://spektiv.io/field-guide/heuristics/poka-yoke-boundaries) | Validate arguments, syntax and preconditions synchronously inside the tool call, so preventable mistakes never acquire Token Gravity. |
| [H-11](guide/heuristics/H-11-errors-as-steering-prompts.md) | [Errors as Steering Prompts](https://spektiv.io/field-guide/heuristics/errors-as-steering-prompts) | Treat every error payload as a prompt: say what failed, the actual observed state, and the exact next valid affordance. |
| [H-12](guide/heuristics/H-12-speculation-and-blast-radius.md) | [Cheap Speculation & Declared Blast Radius](https://spektiv.io/field-guide/heuristics/speculation-and-blast-radius) | Declare reversibility and risk per tool, enable cheap dry-runs and rollbacks, and keep Productive Friction while removing Dead Friction. |
| [H-13](guide/heuristics/H-13-explicit-trust-boundaries.md) | [Explicit Trust Boundaries](https://spektiv.io/field-guide/heuristics/explicit-trust-boundaries) | Structurally isolate untrusted environment data from agent instructions, to defend against Adversarial Surfaces and prompt injection. |

### Session Metabolism & Control

| | Heuristic | Law |
|---|---|---|
| [H-14](guide/heuristics/H-14-memory-metabolism.md) | [Memory Metabolism](https://spektiv.io/field-guide/heuristics/memory-metabolism) | Provide explicit ways to forget working debris: sub-agent isolation, viewport closing, and structured compaction contracts that minimize Handoff Loss. |
| [H-15](guide/heuristics/H-15-temporal-proprioception.md) | [Temporal Proprioception & Verification Gates](https://spektiv.io/field-guide/heuristics/temporal-proprioception) | Give agents a sense of elapsed turns, budget and repeated loops, and enforce explicit verification gates against both Thrash Traps and Silent Corner-Cutting. |

The [lexicon](guide/lexicon/) names what these heuristics fight: [token gravity](https://spektiv.io/field-guide/lexicon/token-gravity),
[grounding debt](https://spektiv.io/field-guide/lexicon/grounding-debt), [handoff loss](https://spektiv.io/field-guide/lexicon/handoff-loss) and 60 more.

## In this repo

| Path | What |
|---|---|
| `guide/heuristics/`, `guide/lexicon/` | Every entry as Markdown |
| `data/field-guide.json` | The whole Guide as structured data (laws, checklists, tensions, links) |
| `skills/ax-tool-design/` | The review skill and its checklists |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin and marketplace |
| `server.json` | MCP Registry entry |
| `gemini-extension.json` | Gemini CLI extension (MCP server + skill) |

This repo is generated from the Guide's source on every release. To suggest a change, open an issue.

## Related

- [mcp-sauna](https://github.com/prspktvs/mcp-sauna): a test bench that reviews an MCP server by running an agent against it.
- [Research diary](https://spektiv.io/research): the experiments behind the Guide, e.g. a 9B model that went from fixing 17% to 58% of simulated incidents when only its tools changed.

## License and attribution

Text and data: [CC BY 4.0](LICENSE). Copy it, translate it, build on it, with credit:

> "Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0
