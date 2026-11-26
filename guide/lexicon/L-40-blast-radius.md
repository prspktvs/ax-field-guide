# L-40 Blast Radius & Reversibility

> Declared risk scope and undoability properties of a tool action.

A woodworker treats a pencil mark and a saw cut very differently. The pencil mark can be erased, so she draws freely. The cut is permanent, so she measures twice. Before touching the saw she also checks what's behind the board, because a blade that goes through can damage the bench. Two questions decide how careful she is: how far can this go, and can I take it back?

Engineers borrowed _blast radius_ from explosives to describe how much of a system one failure, or one action, can reach. The Guide pairs it with _reversibility_, whether the effect can be undone. Together they describe a tool's risk. Reading a file touches nothing. Editing a local file reaches one file and can be reverted. Sending an email or moving money reaches the outside world, and no tool can pull it back.

## In practice

Agents can't see risk from a tool's code. They see only what the tool declares. The Model Context Protocol defines optional annotations for exactly this:
{
  "name": "send_invoice",
  "description": "Emails an invoice to the customer's billing contact.",
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": false,
    "idempotentHint": false,
    "openWorldHint": true
  }
}
`

`readOnlyHint: false` says the tool changes something. `idempotentHint: false` says that calling it twice sends two emails, so a retry after a timeout is not safe. `openWorldHint: true` says the effect leaves your system and reaches a customer's inbox. That last flag carries the most weight, because no rollback can reach it. Sending is additive rather than destructive, but it is still the most irreversible call in the toolset.

The protocol calls these hints. A client shouldn't treat them as guarantees from a server it doesn't trust, so they are inputs to a harness's policy, and the harness still has to enforce it.

## Why it matters

Without a declared blast radius, every tool looks equally risky. A harness then has two bad options. It can ask a human to approve everything, which is slow and trains people to click "approve" without reading. Or it can approve everything, and the first wrong `send_invoice` reaches a customer. A declared radius lets the harness scale caution to the action, and it lets the agent preview risky moves before committing.

## What to do about it

H-12 Cheap Speculation & Declared Blast Radius is the direct fix: declare risk and reversibility per tool, and offer dry runs and rollbacks so the agent can try before it commits. H-10 Poka-Yoke Boundaries adds a check inside the tool for high-radius calls, such as refusing a bulk delete without an explicit record count.

## Related

- Productive vs. dead friction is how a declared radius gets used: approval gates on wide, irreversible actions, none on safe reads.

- Supervisory UX is where the human sees the radius, in the approval prompt that should say what will change and whether it can be undone.

- Adversarial surfaces make blast radius a security question: an injected instruction is only as dangerous as the tools it can reach.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/blast-radius
