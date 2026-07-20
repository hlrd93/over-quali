# Outcome ledger

Append-only record of task outcomes per agent + skill. This is SAGE's reward signal — the evidence base for every rebalance, rewrite, and synthesis decision.

Copy this file to `.claude/compass-sage/ledger.md` in your project and start appending.

**Rules:**
- One line per *task*, not per keystroke. One sprint task = one entry.
- Newest last. Never edit or delete past rows — a rewritten history can't be evidence.
- `outcome` ∈ `success` · `partial` · `failure` · `improvised` · `synthesized` · `skill-rewrite`
- Keep `note` to one clause: *why* it went the way it did. Not a narrative.
- Honest negatives are the point. A ledger of only successes teaches nothing.

| date | agent | skill(s) used | task (short) | outcome | note |
|---|---|---|---|---|---|
