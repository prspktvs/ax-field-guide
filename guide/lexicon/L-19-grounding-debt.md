# L-19 Grounding Debt

> Unverified assumptions compounding across turns until checked against reality.

A carpenter renovating a kitchen assumes the floor is level. Checking would take two minutes with a spirit level, and old floors usually are close enough. The base cabinets go in. The countertop goes on the cabinets. The backsplash tile follows the countertop. On the last day, the dishwasher won't slide in, because the floor drops a centimeter toward the window. Fixing it now means pulling out the tile, the countertop and the cabinets.

The unchecked assumption cost nothing on day one. What made it expensive was everything built on top of it. That is grounding debt: assumptions an agent makes without checking them against the environment, measured by how much later work rests on them. The principal is the guess itself. The interest is every action that depends on it.

## In practice

A sales-ops agent is sending renewal quotes for accounts that expire in December. Watch the balance grow while every call succeeds.

Trace: A renewal agent building on one assumption
- T1 list_accounts(renewal_month="2026-12") → 14 accounts (Grounded: the list comes straight from the system.)
- T2 get_price_book(plan="business") → { "seat_price": 38 }. Agent: 38 per seat, so USD. (The response has no currency field. The agent fills the gap with a guess. Balance: one assumption, nothing built on it yet.)
- T3 create_quotes(accounts=[...14], seat_price=38, currency="USD") → 14 quotes created (Fourteen records now rest on the guess.)
- T4 send_quotes(batch="q_dec") → 14 emails sent (The guess reaches customers. Three accounts bill in EUR, and repaying the debt now means apologies and reissued quotes.)

One check at turn 2, a call to read the account's billing currency, would have cost a single turn. By turn 4 the same correction costs fourteen records and three customer conversations.

## Why it matters

The debt is invisible while it grows. Every call in that trace returned success, and the guess may even have been right for eleven accounts. Debt measures risk: an assumption can turn out true and still have been unpaid. The trouble is that the repayment cost rises with every action built on it, and once those actions are writes that reached people or money, some of it can't be repaid at all.

You can estimate the balance in a trace review. List every conclusion in the agent's reasoning that no tool result supports, then count the calls after it that depend on it.

## What to do about it

H-02 Affirmative Null Observations and complete responses in general reduce the guesses tools force on the agent, such as the missing currency above. H-12 Cheap Speculation & Declared Blast Radius gives the agent cheap dry runs, so it can check before a write instead of after. H-15 Temporal Proprioception & Verification Gates adds verification gates that make the agent repay its debt before it declares the task done.

## Related

World-model drift is how far the agent's beliefs have actually moved from reality, while grounding debt is how much of its belief was never checked. High debt with zero drift is possible when every guess happens to be right. Context half-life turns verified facts back into debt as they age. Time-to-grounding measures how many turns it takes to bring the balance back to zero.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/grounding-debt
