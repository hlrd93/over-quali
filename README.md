# over-quali

**Self-overcoming skill libraries for AI coding agents.**

> *"Und dies Geheimnis redete das Leben selber zu mir: siehe, sprach es, ich bin das, was sich immer selber überwinden muss."*
> — *Also sprach Zarathustra*
>
> *And life itself confided this secret to me: "Behold," it said, "I am that which must always overcome itself."*

Your agent setup starts as a snapshot of what you knew when you wrote it. Then it stops. The skills you wrote in week one are still the skills in week twenty, including the ones that quietly never fire and the ones that fail the same way every time.

`over-quali` is two small protocols that make the library move:

- **COMPASS** — when a capability is *missing*, synthesize it. Detect the gap, write the skill, assign it to the teammate who should own it, prove it, reflect, fold the reflection back in.
- **SAGE** — when a capability *underperforms*, evolve it. Log every task outcome to a shared ledger, and when failure patterns cross a threshold, rebalance the routing or rewrite the instructions — citing the evidence.

Neither one touches model weights. Both are training-free: the only things that change are skill instructions, agent charters, and task routing — the artifacts an agent harness can actually modify.

## Why a ledger, not vibes

The core claim is unglamorous: **you cannot improve an agent library you are not measuring, and the measurement has to be uncomfortable to be useful.**

SAGE's ledger records `success`, `partial`, `failure`, and `improvised` per agent per skill. A ledger full of successes teaches nothing. The rows that change your setup are the ones where something went sideways — an agent that declined work it should have owned, a skill that never got invoked, a procedure improvised for the second time because no skill covered it.

That last one is the hinge between the two protocols. `improvised` twice for the same procedure is not a nuisance — it is a specification for a skill that should exist. SAGE detects it; COMPASS builds it.

```
        ┌──────────────────────────────────────────┐
        │                                          │
        ▼                                          │
   run the task ──▶ log the outcome ──▶ pattern crosses threshold
                    (SAGE ledger)              │
                                               ├─▶ ≥2 failures, one agent  ──▶ rebalance routing
                                               ├─▶ ≥2 failures, one skill  ──▶ rewrite SKILL.md
                                               ├─▶ skill unused ≥3 sessions ─▶ rewrite its triggers
                                               └─▶ ≥2 improvised, same proc ─▶ COMPASS: synthesize
                                                                                    │
                                                                                    ▼
                                                                          new skill enters library
```

## Install

Built for [Claude Code](https://claude.com/claude-code), but the protocols are harness-agnostic — anything with per-agent instruction files and a place to write markdown will do.

```bash
git clone https://github.com/hlrd93/over-quali
cd over-quali

# drop the two protocols into your project's skill directory
cp -r skills/compass-skill-synthesis  /path/to/your-project/.claude/skills/
cp -r skills/sage-skill-evolution     /path/to/your-project/.claude/skills/

# start an empty ledger
mkdir -p /path/to/your-project/.claude/compass-sage
cp ledger/TEMPLATE.md /path/to/your-project/.claude/compass-sage/ledger.md
```

Then make the loop load-bearing, or it will rot:

1. **Give someone the logging job.** Squad leads log their teammates' outcomes at end-of-session; any agent logs its own `failure`/`improvised` immediately. If logging is nobody's job, it doesn't happen.
2. **Read the ledger before assigning work,** not after. It is a routing input, not a report.
3. **Ask for a SAGE audit** every few sessions: `"run a SAGE audit"` aggregates the ledger by agent and skill, and flags every threshold crossed but not yet acted on.

## What's here

| Path | What it is |
|---|---|
| `skills/compass-skill-synthesis/SKILL.md` | The COMPASS protocol: gap detection, synthesis procedure, assignment, reflection |
| `skills/sage-skill-evolution/SKILL.md` | The SAGE protocol: the ledger format, evolution triggers, rewrite discipline |
| `ledger/TEMPLATE.md` | Empty ledger to copy into your project |
| `examples/case-study-ledger.md` | An illustrative ledger where every trigger fires, annotated with what each one teaches — including two failures no rule caught in time |

Start with the case study. The protocols read as abstractions until you see the failure shapes they're built around.

## Grounding

COMPASS adapts Li, Zhao & Pajarinen, *Cooperative Multi-Agent Planning with Adaptive Skill Synthesis* ([arXiv:2502.10148](https://arxiv.org/abs/2502.10148)) — skills as documented executable functions retrieved semantically via their documentation, synthesis triggered by "inadequate skill alignment", and a closed Perception → Reasoning → Actor → Self-Reflection loop. Two of the paper's ideas do most of the work in practice:

- **The `description` frontmatter is the retrieval index.** Other agents match against it, so it must be written as trigger conditions, not as a summary. Most dead skills are dead because their description describes instead of triggering.
- **Partial observability is the default.** Each agent sees only its own context. Anything a teammate needs must travel explicitly — briefs, relays, docs, the ledger. Assume nothing was witnessed.

SAGE substitutes for RL fine-tuning, which isn't available at the harness level. The objective is the same — per-subtask success ratio — optimized through the artifacts you *can* edit instead of through gradients.

## Honest limits

- **No benchmark.** These protocols come from running multi-agent squads on a real codebase, not from an eval suite. The thresholds (≥2 failures, ≥3 unused sessions) are judgment calls that worked, not tuned parameters. Treat them as starting points.
- **The ledger is only as good as your discipline.** Every failure mode here routes through "someone actually logged it." Skip that and you have two markdown files that do nothing.
- **Rebalance-first is a default, not a law.** The trigger table says move the task before rewriting the skill. Sometimes the failure is a missing step, not a bad fit — override it *and write down why*. The case study has a worked example.
- **Some gaps no trigger catches.** Coordination failures between parallel agents show up on disk, not in the ledger. Log them anyway, as candidates.

## License

MIT — see [LICENSE](LICENSE).
