# H-12 Cheap Speculation & Declared Blast Radius

> Declare reversibility and risk per tool, enable cheap dry-runs and rollbacks, and keep Productive Friction while removing Dead Friction.

Human UX parallel: User control and freedom

It starts as a chore. The cloud bill is up, so on a Friday afternoon an infrastructure agent gets a simple task: find storage volumes in the account that aren't attached to any server and have sat unused for more than 30 days, then delete them. It has four tools: `list_volumes`, `describe_volume`, `snapshot_volume` and `delete_volume`.

The team is careful, so the harness asks a human to approve every tool call. The on-call engineer gets the prompts in a chat channel. First `list_volumes`. Then `describe_volume`, 23 times, once per unattached volume. Each prompt looks the same: a tool name, a JSON blob, an Approve button. She approves them between other tasks, _faster_ each time.

Prompt 25 reads `delete_volume {"volume_id": "vol-0c41"}`. It looks _exactly_ like the 24 before it. She clicks Approve.

The volume was 40 days old, which is why it qualified. But it had been detached three hours earlier, during a maintenance window, from a production database replica. Nobody had snapshotted it. The data is _gone_, and the replica now needs a full rebuild from the primary over the weekend.

Every gate in that session worked as designed. The human approved every call, which is exactly what made the one dangerous call _invisible_.

## Why it happens

A person cleaning up the same account in a cloud console gets plenty of warnings. The list page is free to browse. The Delete button is red and sits behind a menu. The confirmation dialog names the volume, says the action can't be undone, and sometimes makes you type the name. Jakob Nielsen called the principle behind this _user control and freedom_: people make mistakes, so give them an emergency exit, and make the irreversible things hard to do by accident.

The agent sees _none_ of that. For an agent, a tool is a name, a description and a schema of arguments. Those three things are the only cues it has about what a tool does and how careful to be. The Guide calls these cues schema affordances, by analogy with the handle that tells your hand to pull. In the hook, `list_volumes` and `delete_volume` have the same affordances: a short verb, one string argument, no warning. Nothing in the schema says one of them can destroy data.

The missing property has a name: blast radius. It means how much a call can change, and whether that change can be undone. A read has a blast radius of zero. A snapshot adds something you can remove later. A delete of an unbacked volume is permanent. When the tool doesn't declare its blast radius, _nobody_ downstream can act on it. The agent can't, the harness can't, and the approver can't.

So the harness does the only safe thing it can with no information: it gates everything. That gate spreads the same caution evenly across 25 calls, and _24_ of them didn't need it. Gates on harmless actions, which block nothing and train people to click through, are dead friction. A gate that stops a real, irreversible mistake and shows the human what is at stake is _productive friction_. The goal is to have plenty of the second and none of the first.

The figure below replays the cleanup session both ways, as the approver sees it. Start with the undeclared row, where every call wears the same gate, then look at the declared row and see where the one gate went.

[Figure 12.1: The same cleanup session, before and after declaring blast radius. Undeclared, every call needs approval, and the one irreversible delete looks like the 24 harmless reads around it. Declared, reads flow through, and the delete gets a dry-run and one approval that shows what would be lost.]

Notice that the declared version isn't _less_ careful. It has the same number of destructive calls behind a gate: one. What changed is that the 24 dead gates are gone, so the one gate left gets the approver's full attention, and it shows her a preview instead of a JSON blob.

The dry-run matters for the agent too. The agent believed `vol-0c41` was abandoned, because it was unattached and old. That belief was wrong, and _nothing_ in the session ever checked it against reality. A gap like that, between what the agent thinks the world looks like and what it actually looks like, is world-model drift. A cheap preview is the moment where drift gets caught: the tool reports what the delete would actually touch, and the agent gets to change its mind before anything happens.

> Gating everything is the same as gating nothing. It just takes longer.

## What it costs

**Irreversible mistakes.** The expensive failures in infrastructure work are deletes, drops, force-pushes and terminations. A schema that hides which tools do these leaves both the agent and the human guessing, and the guess is usually _"it's fine."_

**Supervision that stops supervising.** Approving 25 identical prompts is _not_ oversight. It is a click-through habit, and the habit forms fast. The experience of the human who watches, approves and audits an agent is supervisory UX, and an approval queue full of reads is bad supervisory UX. The person in the loop is there in name only.

**Pressure to remove the guardrails.** Dead friction is annoying, and annoying gates get removed. The team turns on "approve all for this session," or gives the agent a broader credential that skips the queue. The next session has no gates at all, including on the delete.

**Slow, timid agents.** An agent that can't preview a change has two options: act blind or not act. Teams that have been burned once usually pick "not act," and the agent becomes a script that asks permission. Most of the value of automating the cleanup is gone.

## The fix

In plain words: every tool says how much it can break, every risky tool offers a free preview, and the gates go only where the breakage is real.

- **Declare blast radius on every tool.** Is it read-only? Can it destroy data? Is it safe to repeat? Does it reach outside your system?

- **Make speculation cheap.** Any destructive tool takes a dry-run that reports exactly what would change, and costs nothing to call.

- **Place friction by risk.** No approval on reads. Logging on reversible writes. One informed approval on irreversible actions, showing the dry-run result.

The Model Context Protocol gives the first step a standard shape. An MCP tool can carry four annotations: `readOnlyHint` (it changes nothing), `destructiveHint` (it may destroy or overwrite data), `idempotentHint` (calling it twice with the same arguments does nothing extra) and `openWorldHint` (it touches systems outside your control, such as the public web). Harnesses can read these and decide which calls need a human.

Here is the `delete_volume` tool definition from the hook, before and after.

Before (delete_volume, ~45 tokens):

```
{
  "name": "delete_volume",
  "description": "Deletes a volume.", (1)
  "inputSchema": {
    "type": "object",
    "properties": { "volume_id": { "type": "string" } },
    "required": ["volume_id"]
  }
} (2)
```

(1) Three words that read exactly like a lookup. Nothing tells the agent, the harness or the approver that the action is permanent.

(2) No annotations, so the harness has no way to tell this tool apart from list_volumes. It gates both or neither.

After (delete_volume, ~120 tokens):

```
{
  "name": "delete_volume",
  "description": "Permanently deletes a volume and its data. Run with dry_run=true first.", (1)
  "inputSchema": {
    "type": "object",
    "properties": {
      "volume_id": { "type": "string" },
      "dry_run": { "type": "boolean", "default": true }, (2)
      "confirm_token": { "type": "string" } (3)
    },
    "required": ["volume_id"]
  },
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": true, (4)
    "idempotentHint": true,
    "openWorldHint": false
  }
}
```

(1) The description states the consequence and the safe first move in one sentence. The agent reads it on every call.

(2) Dry-run is the default. A careless call previews instead of deleting, so the cheap path and the safe path are the same path.

(3) The real delete needs the token from a dry-run. That adds a turn, which is the point: the agent cannot skip the preview.

(4) The annotations let the harness gate this tool, and only this tool. The three read tools carry readOnlyHint: true and flow without approval.

Human approvals in the cleanup session: 25 → 1 approvals

Pin 1 fixes the affordance. "Deletes a volume" describes the happy path. "Permanently deletes a volume and its data" describes the blast radius, and it costs a dozen tokens.

Pins 2 and 3 make speculation cheap and mandatory. With `dry_run` defaulting to true, the first call returns a preview like this one:
{
  "dry_run": true,
  "would_delete": { "volume_id": "vol-0c41", "size_gb": 500 },
  "last_attached": { "instance": "db-orders-replica-2", "env": "prod", "detached": "3h ago" },
  "snapshots": 0,
  "reversible": false,
  "confirm_token": "del-vol-0c41-7f2a",
  "expires_in": "10m"
}
`

An agent reading `env: "prod"` and `detached: "3h ago"` has a real chance to stop and ask. If it goes ahead, the approver sees this preview in the prompt instead of a bare ID. The confirm token ties the real delete to the preview: if the volume changes after the dry-run, the token stops working and the agent has to look again.

Pin 4 is the declaration the harness acts on. Note that `idempotentHint` is true even here: deleting the same volume twice does nothing the first call didn't. That tells the harness a retry after a timeout is safe, which is a different question from whether the first call is safe.

One caution from the spec itself: annotations are hints. A harness should trust them only from servers it trusts, and a server should be audited the way you'd audit any permission system. A tool that lies about `readOnlyHint` is _worse_ than one that says nothing.

### The same pattern on other tools

Every tool falls into one of a few risk classes, and each class deserves its own kind of friction:

| Tool shape | Declared as | Cheap speculation | Friction |
| List, describe, search | `readOnlyHint: true` | Not needed | None |
| Create, snapshot, tag | `destructiveHint: false` | Validate inputs only | Log it |
| Update in place, apply config | `destructiveHint: true`, `idempotentHint: true` | A diff of old and new values | Approve on prod only |
| Delete, drop, terminate | `destructiveHint: true` | A dry-run naming everything affected | One informed approval |
| Send email, post, pay | `openWorldHint: true` | A rendered preview | Approve, since it can't be recalled |

Older tools got here first. `terraform plan` before `terraform apply`, `kubectl apply --dry-run=server`, `rsync --dry-run` and `git clean -n` all exist because operators wanted to see a change before making it. Agents need the same thing, and they need it in the tool schema, where they will _actually_ see it.

The other lever is reversibility itself. A delete that moves the volume to a seven-day recycle bin has a much smaller blast radius than one that destroys it. Make actions undoable where you can, and many gates stop being necessary at all.

Two habits keep the preview aimed at the risk. First, dry-run only the write steps. A script that only reads needs no dry run, and a script that mixes reads and writes shouldn't run its reads twice to preview its writes. A Research diary audit found a gateway that dry-ran every script whenever a destructive tool existed on the server, so a task that needed 90 upstream calls made 180.

Second, state a rule for ambiguous requests. A read may assume, as long as the answer says what it assumed. A write must ask first, because an assumption baked into a write leaves the building with it. Treat this one as working practice, not a tested result. It costs one sentence in the server instructions.

## In MCP terms

The four annotations in the `delete_volume` definition above are the _whole_ vocabulary MCP has for blast radius. A few details decide whether they actually help the approver.

- **Pessimistic defaults** (`readOnlyHint`, `destructiveHint`, `openWorldHint`). A tool with no annotations is assumed to change its environment (`readOnlyHint` false), possibly destructively (`destructiveHint` true), and to reach an open world (`openWorldHint` true). So `list_volumes` and `describe_volume` have to say `readOnlyHint: true` out loud, or a careful client gates them like the delete.

- **Retry safety** (`idempotentHint`). It defaults to false, and like `destructiveHint` it only means something when `readOnlyHint` is false. On `delete_volume` it tells the client that repeating the call after a timeout won't destroy anything new.

- **Confirmation** (a client duty). The MCP spec says clients should "Prompt for user confirmation on sensitive operations" and keep a human able to deny any tool call. Annotations help a client pick those operations. Since clients must treat them as untrusted unless the server is trusted, the confirm token lives in the tool, where it holds even if a client ignores every hint.

- **Tool description** (`description`). The annotations speak to the client. The description is what the spec calls a "hint" to the model, so the consequence belongs there in words: "Permanently deletes a volume and its data."

- **Not in the protocol.** MCP has no dry-run, preview, undo or reversibility field. `dry_run`, `confirm_token` and `reversible` are ordinary arguments and result fields that you declare in `inputSchema` and return yourself.

## Spot it in your traces

Here is the hook session as it would appear in a trace log. Look at how _little_ separates turn 24 from turn 25.

Trace: An infrastructure agent cleaning up unattached volumes
- T1 list_volumes(state="available") → 23 volumes, oldest 212 days  [approved by human]. Agent: Twenty-three unattached volumes. Check each one's age. (A read that changes nothing waited for a human. This is dead friction, and it starts the click-through habit.)
- T2 describe_volume(volume_id="vol-0a12") → { "created": "212d ago", "state": "available" }  [approved by human]. Agent: Old and unattached. It qualifies. (One of 23 identical read approvals. By now the approver is clicking without reading.)
- T3 describe_volume(volume_id="vol-0c41") → { "created": "40d ago", "state": "available" }  [approved by human]. Agent: Older than 30 days and unattached, so it's abandoned. (The response omits when the volume was last attached and to what. The agent fills the gap with a guess.)
- T4 delete_volume(volume_id="vol-0c41") → { "deleted": true }  [approved by human]. Agent: Cleanup progressing. Next volume. (An irreversible action, approved in the same second as the reads before it. No preview, no snapshot, no way back.)

To find the same pattern in your own logs, look for these signals:

- **Approval rate near 100 percent with sub-second approval times.** If humans approve almost everything, and fast, the gates are dead friction. Find which tools they are on.

- **Destructive calls with no preview before them.** Search for delete, drop, terminate, overwrite and force calls. Check whether the turn before was a dry-run, plan or diff of the same target.

- **Tools with no annotations.** List every tool on your MCP servers that has no `readOnlyHint` or `destructiveHint`. Per the spec's defaults, a harness should treat those as possibly destructive, which is how reads end up gated.

- **Reasoning that infers safety from age or state.** Phrases like "unused, so", "old, so it's safe" or "probably abandoned" right before a destructive call are conclusions the tool should have confirmed.

- **Sessions where the gates were switched off.** "Approve all" settings and broad credentials are the long-term symptom of dead friction. Each one is a place where the team gave up on the gate.

## Review checklist

Run these against every tool that can change state. Each check takes a minute or two, and the list pastes into a pull request template for new tools.

- [ ] Give every tool explicit `readOnlyHint` and `destructiveHint` annotations, even when the answer seems obvious. Check: List all tools on the server. None should be missing both annotations. Spot-check three reads and three writes against the implementation.
- [ ] Write the consequence into the description of every destructive tool: what it removes, and whether it can be undone. Check: Read the description out of context. Someone who has never seen the tool should know it is permanent.
- [ ] Give every destructive tool a dry-run that names everything the real call would change and reports whether it is reversible. Check: Call it with `dry_run=true` on a test resource. Nothing should change, and the response should name the affected resources, their dependencies, and `reversible: true` or `false`.
- [ ] Require the real destructive call to reference a recent dry-run, for example with a short-lived confirm token. Check: Call the destructive tool without a token, then with an expired one. Both should be refused with a message that says to run the dry-run first.
- [ ] Remove human approval and dry runs from read-only tools and steps. Check: Run a session that only reads. It should finish without a single approval prompt or dry run. Then run a script that mixes reads and writes: each upstream read should happen once.
- [ ] Show the dry-run result in the approval prompt for destructive calls. Check: Trigger an approval for a delete. The prompt should show what would be lost and whether it can be undone, not just the tool name and raw arguments.
- [ ] Prefer reversible versions of destructive actions where possible: soft delete, recycle bin, automatic snapshot. Check: Delete a test resource, then try to restore it within the retention window. If restore works, consider relaxing the gate.
- [ ] State the ambiguity rule where the agent reads it: reads may assume but must say what they assumed, and writes must ask first. Check: Give the agent an ambiguous read, then an ambiguous write. The read's answer should name its assumption, and no write call should run before the agent asks.

## When laws collide

Declaring risk and adding previews changes how many calls a task takes and what each one returns, so it pulls against some laws and strengthens others.

- Pulls against H-08 Compositional Accelerators. Compositional Accelerators says to batch work on the computer's side: one `delete_volumes(ids=[…])` call instead of 23 deletes. A batch delete also multiplies the blast radius of a single approval by 23. Batch freely for reads and reversible writes. For destructive batches, the dry-run must list every item with its own risk flags, and the confirm token should cover exactly that list. The human approves one batch, but sees each item that would go.
- Pulls against H-03 Token Hygiene & High Observation Yield. Token Hygiene asks every response to carry only what helps the next decision. A dry-run adds a full round trip and a preview payload to every destructive action. Keep previews compact: affected resources, dependencies, reversibility and the token, nothing else. Dry-run only the write steps: a read-only script needs no dry run, and a mixed script should not re-run its reads. Skip the dry-run step for actions that are both reversible and cheap, where the undo is the preview.
- Works with H-10 Poka-Yoke Boundaries. Poka-Yoke Boundaries rejects bad calls inside the tool before they run. A required confirm token is exactly that: a delete without a fresh preview is a malformed call. The tool itself enforces the safe sequence, so safety doesn't depend on the agent remembering a rule or the human reading carefully. The gate becomes structural instead of procedural.

Model size shifts the balance a little. A strong model may run a describe call before a delete on its own initiative, but only if the read returns the facts that matter. A smaller model is more likely to take "unattached and old" at face value. Default-on dry-runs protect both, and that is the point of fixing the tool instead of the prompt.

## Terms from this page

Terms: Schema Affordances, Blast Radius & Reversibility, Productive vs. Dead Friction, World-Model Drift, Supervisory UX

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/heuristics/speculation-and-blast-radius
