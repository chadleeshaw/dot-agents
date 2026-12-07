---
name: standup
description: "Short Slack standup built from the Captain's Log: yesterday's work, today's plan, prod changes. Use when the user says \"standup\", \"/standup\", \"standup update\" or \"what did I do yesterday\"."
---

# Standup

Turns the Captain's Log into a Slack-ready standup.

1. Read the most recent finished log in `~/.agents/log/`. That is yesterday's file, or the latest earlier one after a weekend or a day off. Also read today's file if it exists.
2. Drop personal and homelab items: home servers, media apps, personal repos. Keep only work.
3. Write one very short line per item: a few words, about 8 at most, one clause, no "so"/"because" chains. Short, not vague: name the site or DC (IAD, SFO, TP/SE/SW), host or service when the log gives it. Say what changed and leave out the details: no commit hashes, MR numbers, file paths, IPs or counts. Merge entries that touch the same thing.
4. Build three sections, in this order:
   - **Yesterday**: the work from step 3.
   - **Today**: the loose ends from yesterday (open MRs, unmerged branches, unresolved problems) plus anything already in today's log. If nothing is open, write `- TBD`.
   - **Prod changes**: anything that changed live production: merges to a default branch that deployed or refreshed, state runs, hand edits or restarts on prod hosts, reimages. One line each, naming what and where. TP and SW are not prod, so their changes never count. Branches, drafts, dry-runs and read-only triage don't count either. If none, write `- None`.
5. Output only this, in standard Markdown (the Slack posting tool converts it; Slack's single `*` would render italic):

```
**Standup, <Ddd M/D>**

**1. Yesterday's work**
- <item>

**2. Today's plan**
- <item>

**3. Any changes to Prod**
- <item>
```

No preamble or closing text.
