# L-09 The Perpetual Novice

> An agent starting every session without accumulated interface familiarity.

Check into a hotel late at night and you'll spend a minute hunting for the light switch. Is it by the door, beside the bed, or in that slot for the key card? By the third night you can find it in the dark. Then you move to the next hotel and start over.

An agent never gets to the third night. Each session starts with no memory of the last one. It has no muscle memory and no sense of which tool is quirky. It doesn't remember that `export_report` wants its date as `DD-MM-YYYY`. Whatever it learned yesterday is gone unless someone writes it back into the context. Every agent using your tools is a first-time user, every time. The Guide calls this condition the perpetual novice.

For human software, onboarding is a one-time cost. A person fumbles through the first week and then knows the product. For agents, onboarding sits in the critical path of every single session.

## In practice

Here is the start of a session with a reporting tool that uses an unusual date format:

Trace: An agent exporting a monthly report, any day of the week
- T1 export_report(start="2026-11-01") → 400 invalid date (The agent uses the format it knows best. The error doesn't say which format is expected.)
- T2 export_report(start="11/01/2026") → 400 invalid date. Agent: Maybe it wants US-style dates.
- T3 read_docs(tool="export_report") → 1,800 tokens of documentation (The answer is in paragraph six.)
- T4 export_report(start="01-11-2026") → { "report_id": "r_77", "status": "ready" } (Success on turn 4. Tomorrow's session will repeat turns 1 to 3 exactly.)

Notice the last note. A person makes this mistake once. An agent makes it every session, for as long as the tool exists.

## Why it matters

The cost of anything unfamiliar is paid again and again. Three wasted turns and 1,800 tokens look trivial in one trace. Multiplied by every session, every day, they become a standing tax on the tool. The only familiarity that survives between sessions is what the model absorbed in pretraining, which is why conventions it already knows are worth so much.

## What to do about it

H-05 Align with Interface Priors uses formats the model already knows, such as ISO 8601 dates, so there's nothing to learn. H-09 Executable, Just-in-Time Micro-Docs puts a one-line example in the tool description, where the agent reads it before the first call. H-11 Errors as Steering Prompts makes the first error name the expected format and the corrected call, so turn 1 is the last miss.

## Related

The Teaching Cost Law names the recurring tax the perpetual novice pays for every out-of-distribution tool. An interface prior is the one kind of familiarity the agent does carry between sessions. Cold-start grounding is the orientation you hand the agent at the start of a session to shorten its first night. Orientation cost measures how many turns and tokens that first night takes.

---

"Designing for Agents — The AX Field Guide" by Spektiv, https://spektiv.io/field-guide, licensed under CC BY 4.0. Read it on the web: https://spektiv.io/field-guide/lexicon/perpetual-novice
