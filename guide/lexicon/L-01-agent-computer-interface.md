# L-01 Agent-Computer Interface (ACI)

> The boundary of tools and observations between agent and computer.

A lab technician handling something hazardous works through a glovebox: a sealed steel case with two rubber gloves set into the front and a small window on top. Everything the technician can do happens through those gloves. Everything they can know comes through that window. If the window fogs up, skill doesn't help much.

An AI agent works the same way. It can't see a screen or move a mouse. It can call the tools it was given, with the arguments their schemas allow, and it can read whatever text comes back. That is the agent's whole glovebox. The Guide calls this boundary the agent-computer interface, or ACI.

The name is a deliberate echo of HCI, human-computer interaction. It was introduced by SWE-agent (Yang et al., 2024), a research project in which a language model fixed real bugs in software repositories. Its authors argued that a plain shell is an interface built for people, and showed that redesigning the commands around how a model reads and acts improved its results without changing the model.

## In practice

The rows below show the kind of changes SWE-agent made. The human version works for a person at a terminal. The agent version changes what comes through the window, or what the gloves can do.

| Task | Interface shaped for a person | Interface shaped for the agent |
| Read a file | `cat` prints all 2,400 lines | a viewer shows 100 lines at a time, with line numbers and the position in the file |
| Search | `grep -r` prints every match | a search lists the matching files and asks for a narrower query when there are too many |
| Edit | an editor saves whatever it's given | an edit command checks syntax first and rejects a broken edit with the reason |

Notice that none of these rows touches the model.

## Why it matters

When an agent fails, teams tend to reach for a longer prompt or a bigger model. Often the failure lives in the ACI instead: a response that hid a fact, or a tool that accepted a broken argument. The ACI is the part you fully own, so it's usually the cheapest place to fix. Every MCP server, API wrapper and CLI you hand an agent is an ACI, whether anyone designed it as one or not.

## What to do about it

H-05 Align with Interface Priors keeps the ACI close to commands the model already knows, so it needs less teaching. H-10 Poka-Yoke Boundaries moves checks inside the call, like the syntax-checking edit above. H-06 Deterministic Envelopes & Schema Uniformity gives every response the same shape, so what the agent learns from one tool carries over to the next.

## Related

Agent Experience is the discipline of designing the ACI well: AX is the practice, the ACI is the thing it shapes. Schema affordances are the cues in tool names, parameters and types that tell the agent how a tool is meant to be used. The gulf of invocation measures how hard it is to get from intent to a valid call through a given ACI.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/agent-computer-interface
