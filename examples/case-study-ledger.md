# Case study: a ledger that triggered every rule

> **This is an illustrative example, not a real project log.** The project, agents, and tasks below are invented. What is *real* is the shape of the failures — these are the patterns that actually show up when you run a multi-agent squad across many sessions, and each one maps to a rule in the COMPASS or SAGE trigger tables. The domain content is fictional so the patterns stay readable without leaking anyone's product.
>
> Fictional project: **Ledgerly**, a document-ingestion pipeline that parses supplier invoices into a normalized store. Squad: `lead`, `architect`, `backend`, `datasci`, `ui`.

| date | agent | skill(s) used | task (short) | outcome | note |
|---|---|---|---|---|---|
| 2025-03-03 | backend | — | write a one-off script to diff two parser outputs | improvised | no skill covered output diffing; solved inline in ~20 min, no reuse expected at the time |
| 2025-03-04 | architect | write-adr | ADR 04: one normalized invoice schema vs. per-supplier tables | success | chose normalized + supplier-specific overlay; stress-tested against the per-supplier counterargument and held |
| 2025-03-05 | backend | — | diff two parser outputs again, different supplier | improvised | **second `improvised` for the same procedure → COMPASS trigger fired** |
| 2025-03-05 | architect | compass-skill-synthesis | synthesize `parser-output-diff` skill from the two improvised traces | synthesized | bootstrapped from working traces, not from a spec; assigned to `backend` (owns the parsers), not to the architect who wrote it |
| 2025-03-06 | backend | parser-output-diff | prove the new skill on the originating task | success | **self-reflection:** "trigger conditions were clear, but the SKILL.md assumed both outputs are already normalized — they aren't when a parser fails mid-file. Added the unnormalized case." Folded back into the SKILL.md before closing |
| 2025-03-10 | datasci | build-eval | build extraction-accuracy eval over the labeled set | success | refused to report an aggregate score with 1 labeled file; kept the metric null until a real set existed |
| 2025-03-11 | ui | ui-framework-docs | build the review queue screen | failure | wired the table to a stale state var; screen rendered empty and the agent reported it as done without opening the app |
| 2025-03-12 | ui | ui-framework-docs | build the exceptions screen | failure | **same agent, same subtask type, 2× → rebalance trigger.** Same root cause: shipped without running the app |
| 2025-03-12 | lead | sage-skill-evolution | act on the 2× UI failure | skill-rewrite | **rebalance was the wrong first move** — the failure wasn't fit, it was a missing verification step, and no other agent was a better fit for UI. Rewrote `ui-framework-docs` to require a render check before reporting done. Cites 03-11, 03-12 |
| 2025-03-13 | ui | ui-framework-docs (rewritten) | rebuild the review queue screen | success | **the eval for the 03-12 rewrite**: agent ran the app, caught an empty render itself, fixed before reporting. Before/after visible in the ledger |
| 2025-03-17 | architect | write-adr | ADR 07: supersede ADR 04's overlay with a single flat schema | success | authored, but landed *after* `backend` had already built against ADR 04 |
| 2025-03-17 | backend | — | implement the ADR 04 overlay contract | partial | built cleanly (tests green) but against the now-superseded contract; the supersede crossed its done-report in flight. Nothing wrong with the work — wrong with the ordering |
| 2025-03-17 | backend | — | flag: does the new flat schema change the storage interface too? | partial | correctly refused to design on a guess and routed to `architect`; architect's session ended before pinning it → open decision blocking the rewrite |
| 2025-03-18 | architect | write-adr | RESPAWN after session outage: pin the storage interface into ADR 07 | success | reconstructed state from the ledger + ADR, not from memory of the prior session — this is what partial observability costs you if the ledger is thin |
| 2025-03-18 | backend | — | rewrite the parsers to the ADR 07 flat schema | success | full ripple handled; every pre-existing test reshaped, none dropped; added an executable invariant test for the ordering bug that caused 03-17 |
| 2025-03-18 | lead | squad-spawn | squad formation for the schema sprint | improvised | **duplicate spawn**: two full squads ran the same sprint in parallel and produced conflicting schema contracts. Detected via a `-2` name suffix + both contracts present on disk; ruled ADR 07 authoritative, stopped the duplicate pair, nothing lost. **COMPASS candidate: guard the spawn command so it cannot double-fire** |

---

## What this ledger teaches

Read top to bottom, five of the trigger rules fire on real evidence:

1. **`improvised` ×2 → synthesize** (03-03, 03-05). The first improvisation is not a signal — it's just work. The *second* one is the signal. This is why you log improvisations you don't act on.
2. **Synthesizer ≠ assignee** (03-05). The architect wrote the skill; the backend agent owns it. Writing for someone else's context is what makes it a library entry instead of a personal note.
3. **Reflection changes the artifact** (03-06). The proving run found a real hole — the skill assumed clean inputs. A skill that ships without this pass is a first draft.
4. **Rebalance-first is a default, not a law** (03-12). The trigger table says rebalance before rewriting. The lead overrode it *with a reason*: the failure mode was a missing verification step, not a bad agent-task fit. Then logged the reasoning. Following the rule blindly would have moved UI work to an agent worse at UI.
5. **The next task is the eval** (03-13). The rewrite is only validated when the same task type succeeds and the entry points back at it.

And two failures that no rule caught in time:

- **The in-flight supersede** (03-17). An architecture decision landed while a teammate was mid-build against the old one. Nobody was wrong; the *ordering* was. Partial observability means a decision isn't real to a teammate until it's relayed to them.
- **The duplicate spawn** (03-18). Two squads, same sprint, conflicting output. Caught by inspection, not by any trigger. That's a genuine gap in the loop — logged as a COMPASS candidate rather than quietly fixed, so it stays visible.

The second list is the more useful one. A ledger's value is proportional to how uncomfortable it is to read.
