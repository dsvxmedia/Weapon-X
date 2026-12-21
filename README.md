# Weapon-X

## The question

What happens when AI-generated work has to withstand scrutiny before it ships?

Generation stopped being the bottleneck a while ago. Verification is: when review can't keep pace with generated code, code starts merging unread, and that becomes normal. Weapon-X is a Claude Code loop built around one rule: the agent that writes never grades its own work. A separate evaluator checks the result by running it, a second evaluator joins for anything high-stakes, and the final release always stays with a person.

## What it does

Point it at a task in software engineering, content or research:

```
/weaponx <your hardest task>
```

It says which kind of task it thinks this is, so you can correct it, then runs five moves:

1. **Discovery:** reads what the loop has learned from earlier runs and gathers context for the task.
2. **Handoff:** sets up an isolated workspace (a separate git worktree for code), so it never works in your live files.
3. **Generation:** does the work.
4. **Verification:** a separate evaluator, in its own context and with no view of the generator's reasoning, checks the work by running tests, builds or QA. High-stakes tasks get a second, risk-framed evaluator, and both must agree.
5. **Persistence:** keeps a trace of the run and a handoff packet: what was attempted, what was actually checked (as opposed to asserted), and where to look first.

You get a PR or a draft waiting for your review. It never merges, deploys or publishes on its own.

## See it work

[A real high-stakes run](docs/examples/high-stakes-dual-evaluator-consensus.md), 2026-06-30. The task was a deliberately broken pricing function:

```python
def apply_discount(price, percent_off):
    return price - percent_off        # apply_discount(80, 25) returned 55, not 60
```

- **Generation** produced the one-line fix, `price - (price * percent_off / 100)`, and flagged something it didn't fix: the result is now a float, which matters for money.
- **Evaluator A** (correctness) ran the tests and confirmed the fix. PASS.
- **Evaluator B** (risk: “what's the worst way this is wrong even if it passes?”) also passed it, but found four gaps nobody asked about: no bounds check when `percent_off` is over 100 (negative price), none for negative values (a markup), float arithmetic on money, and only three tests for a high-stakes change.
- **A person** decided what shipped.

The interesting result isn't that they agreed. It's that the second evaluator produced information the first one's framing couldn't. It also roughly doubled the cost of verification (about 32k tokens against about 15k for a single evaluator), which is why it's reserved for high-stakes work. A second worked example: [retry-cap-bypass-fix](docs/examples/retry-cap-bypass-fix.md).

## Under the hood

```
.claude/skills/weaponx/              the orchestrator: start here to understand the loop
.claude/skills/weaponx-discover/     finds work on its own and sends it through the loop
.claude/skills/weaponx-calibrate/    is the evaluator still trustworthy?
.claude/skills/weaponx-drift/        cost and failure trends across runs
.claude/skills/weaponx-replay/       reconstructs one run from its trace
.claude/agents/weaponx-evaluator.md      primary verifier (separate context, assumes broken)
.claude/agents/weaponx-evaluator-b.md    risk-framed second verifier (high-stakes only)
memory/weaponx/                      durable facts the loop has learned
state/weaponx/                       one trace file per run
benchmark/weaponx/                   real failures, captured automatically for calibration
docs/specs/                          design specs: the reasoning behind the architecture
docs/examples/                       write-ups of real runs worth reading in full
```

The skills and agents are the portable engine. `memory/`, `state/` and `benchmark/` are this project's own run history.

## Design decisions

- **The writer never grades its own work.** An agent reviewing its own output reasons inside the same context that produced it, so it tends to approve it. Separate contexts cost more and catch more.
- **Two evaluators with different lenses, only when it matters.** A correctness check and a risk check ask different questions. Running both doubles verification cost, so it's reserved for high-stakes tasks.
- **Human release, enforced rather than instructed.** On this repo's `main`, GitHub branch protection requires a PR and blocks force-pushes, even for the owner, and a local pre-push hook mirrors the rule.
- **It never raises its own autonomy.** No number of clean runs changes its permissions. That decision is made by a person, outside the loop.
- **It suggests changes to itself; it doesn't make them.** When the drift tooling spots a recurring failure, it proposes an edit for a person to review.
- **Verification is never skipped to save budget.** Hitting the retry or budget cap produces an honest “stopped, here's why” report, never a forced PASS.

The full reasoning is in the [phase 1 design spec](docs/specs/2026-06-30-weaponx-phase1-design.md) and the running log in [LEARNING.md](LEARNING.md).

## Verification

- **Branch protection and the pre-push hook were tested** by attempting a direct push to `main` and confirming it was rejected, not just configured and assumed to work.
- **Every run leaves a trace** in `state/weaponx/` that `weaponx-replay` can reconstruct.
- **Real failures are kept** in `benchmark/weaponx/` whenever a run is rejected, a person overrides a PASS, or a PASS rests mostly on asserted rather than verified claims. `weaponx-calibrate` replays the evaluator against them.
- **Worked examples** in `docs/examples/` are write-ups of real runs, not illustrations.

## Limitations

- Phase 2 (`weaponx-discover`) is built but not scheduled. It runs on demand; nothing invokes it on a recurring cadence yet, and cloud scheduling needs a remote this repo doesn't have.
- The trust and drift tooling (Phase 1.5) is mostly inert until enough run history builds up.
- Phase 3, running several tasks in parallel, is not built.
- Automatic promotion of autonomy is deliberately never built.
- It depends on a separate skill suite for test, build, review and PR work, and expects specific skill names (see `.claude/skills/weaponx/SKILL.md`).
- The benchmark holds one case so far; calibration is only as good as its history.

## Credits

- **Donameche Jackson:** the question, the architecture and the safety rules.
- **Built with Claude Code:** 24 of the first 73 commits are co-authored by Claude (counted 2026-12-20). The loop itself also runs inside Claude Code.
- **Research basis:** cited in the [design spec](docs/specs/2026-06-30-weaponx-phase1-design.md).

## Get started

**Prerequisites:**

- [Claude Code](https://claude.com/claude-code)
- A skill suite for test and build verification, code review and PR mechanics. The orchestrator hands that work to it rather than reimplementing it. `.claude/skills/weaponx/SKILL.md` lists the skill names it expects; swap in your own equivalents there.

Copy `.claude/skills/weaponx*` and `.claude/agents/weaponx*` into your project, then run `/weaponx <task>`. Read [LEARNING.md](LEARNING.md) before changing how the loop behaves.

## License

[MIT](LICENSE). Fork it, reuse it, adopt it, with no copyleft strings.
