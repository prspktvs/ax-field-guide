# L-02 Agent Experience (AX)

> Designing software environments with the AI agent as primary user.

An airliner has two interiors, designed for two different users. The cabin is for passengers: a soft seat, a screen, a call button. The cockpit is for pilots: every switch where a trained hand expects it, every gauge readable at a glance in turbulence.

Agent Experience, or AX, is cockpit design for software agents. It treats the AI agent as the primary user of a tool, an API or a workspace, and asks the questions usability has always asked. Can this user tell what just happened? Can it find what it needs? Can it recover from a mistake? The answers come out differently because the user is different. An agent reads every token it receives, starts each session with no memory of the last one, and sees the world as a single stream of text.

AX sits beside two older ideas. _UX_ designs for the people using a product. _DX_, developer experience, designs for the engineers building with it. AX designs for the agent doing the work inside the loop. The thing AX designs is the agent-computer interface: the tools, schemas and responses through which the agent perceives and acts.

## In practice

Here is one tool response judged two ways. A deploy tool written for people might answer like this:
Your deployment is on its way! Check the dashboard for progress.
`

A person reads that, opens the dashboard and watches the progress bar. The agent has no dashboard. Here is the same response designed for the agent:
{
  "status": "in_progress",
  "deploy_id": "d_42",
  "service": "checkout",
  "version": "v2.3.1",
  "next": "get_deploy(deploy_id=\"d_42\")"
}
`

Notice what changed: the agent gets a handle, the exact state, and the call that checks progress. The friendly sentence was fine UX. It was poor AX, because it pointed to a screen the agent can't open.

## Why it matters

Most agent failures that look like "the model got confused" trace back to an interface that gave it too little, too much, or the wrong thing. Treating the agent as a user turns those failures into design problems with design fixes. A clear response saves turns, prevents wrong actions, and spares the person who would otherwise catch every misread.

## What to do about it

The 16 heuristics in this Guide are AX in practice. Two good places to start: H-02 Affirmative Null Observations, because empty and silent results are where agents most often draw confident wrong conclusions, and H-11 Errors as Steering Prompts, because an error that names the next valid call turns a dead end into one extra turn.

## Related

Agentic experience is the human side: what a person experiences when they delegate to an agent product, which AX makes possible but doesn't cover. Supervisory UX is the part of that human side where a person monitors, steers and audits the agent. The Triad ties all three together and explains why improving one side can quietly hurt another.

For a longer introduction, with AX's lineage, research methods and ethics, read An introduction to Agent Experience. The values behind the practice are in The Agent Experience Manifesto.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/agent-experience
