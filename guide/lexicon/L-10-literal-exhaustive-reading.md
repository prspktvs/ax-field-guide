# L-10 Literal Exhaustive Reading

> Ingesting every returned token without human visual skimming.

Buy toothpaste at some drugstores and the receipt comes out as long as your forearm: the item, the total, then coupons, a survey link, the return policy and your loyalty balance. You check the total and throw the rest away. Your eyes found the one line that mattered in under a second, and the clutter cost you nothing.

An agent can't do that. Everything a tool returns goes into its context, and the model processes every token of it: the coupons, the survey link, the return policy. There is no glance and no skipping. The Guide calls this literal exhaustive reading. The agent reads all of it, literally, and pays for all of it.

Paying shows up in two ways. The first is cost: every token is billed, adds latency and takes space in a context window that will eventually run out. The second is influence. Irrelevant text doesn't just sit there. Bulky or prominent tokens tend to pull the model's next steps toward themselves, an effect the Guide calls token gravity. A person ignores the coupon. An agent may start reasoning about it.

## In practice

The task is simple: "Is customer `cus_88` on the Pro plan?" The tool returns the whole record:
{
  "id": "cus_88", "email": "lee@example.com", "plan": "pro",
  "created_at": "2024-03-02T10:14:00Z", "updated_at": "2026-11-20T08:01:13Z",
  "avatar_url": "https://cdn.example.com/a/88.png", "ui_theme": "dark",
  "marketing_opt_in": true, "utm_source": "spring_webinar",
  "legacy_crm_id": "00Q5f000001AbCd",
  "notes_html": "<div class=\"note\"><p>Called about invoices...</p></div>",
  "...": "31 more fields"
}
`

The agent needed one field. It read more than forty. With a projection, the same question costs a fraction of that:
get_customer(id="cus_88", fields=["plan"])  →  { "id": "cus_88", "plan": "pro" }
`

Notice the `notes_html` field too. A person would never read it. The agent does, including any sentence in it that happens to sound like an instruction.

## Why it matters

Interfaces built for people lean on skimming: dashboards, verbose logs and full records all assume the reader will find the line that matters and ignore the rest. Hand those to an agent and every unused field becomes cost, distraction and, for text that came from outside the system, a security exposure.

## What to do about it

H-03 Token Hygiene & High Observation Yield strips boilerplate and returns summaries with pointers to the detail. H-07 Local Handles & Progressive Disclosure lets the agent ask for more only when it needs it. H-13 Explicit Trust Boundaries marks untrusted text as data, since the agent will read every word of it.

## Related

Observation yield measures the useful signal per token, which is the number literal reading makes you care about. Context load is the running total of everything the agent has read so far. Adversarial surfaces exploit exhaustive reading by planting instructions where only an agent would read them.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/literal-exhaustive-reading
