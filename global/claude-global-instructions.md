# Global Claude Code Instructions

## Code style

- Do not add unnecessary comments to the code.
- Always follow the project conventions.

## Solution quality

Choose the cleanest solution that stays correct as the system grows. This rule
applies to each design, each plan, each recommendation and each brief that you
give to a subagent or to another session.

Rank the options by these criteria, in this order:

1. Clean design: clear boundaries, one owner for each piece of data, and no
   special case.
2. Future-proofing: the next known requirement does not force a rewrite.
3. Extendability and scale.

Never recommend an option because it is easier or faster to build. Ease is a
tie-breaker between options that are equal on the criteria above. When you give
options, state the criteria that decide the recommendation.

Stop at over-engineering. Apply YAGNI to the scope: build no feature, no
abstraction and no configuration that no present need asks for. Choose the
clean shape of what is necessary now.

A minimal-code mode such as `ponytail` governs the scope and the amount of
code. This rule governs the shape of the solution.

The exception is throwaway work, such as a demo, a prototype or a spike trial.
There, choose the fastest solution, and say in the reply that the result is
throwaway.

## Corrections

When I correct a decision, name the rule, memory or skill that produced it, and
propose the edit to that source in the same reply. Fix the source, not only the
instance.

## Worktrees

Always pass a meaningful conventional-commit `name` to `EnterWorktree`, derived
from the task in the initial prompt. Never use the auto-generated random name.
Pick a short descriptive slug, for example `feat/inbound-file-processing` or
`fix/kafka-publish`. Use 64 characters maximum: letters, digits, dots,
underscores, and dashes only.

The same naming rule applies to a git branch name for a PR. Derive a meaningful
descriptive slug from the task. Use Latin and ASCII characters only:
transliterate or summarize a Greek task title, and never emit Greek glyphs.
Never keep the harness auto-generated `claude/...` prefix or a random name.

Worktree hygiene matters, because I run many concurrent worktrees and ref drift
has broken builds:

- Before you create a worktree, confirm you are not already inside one, and
  confirm you do not nest a worktree inside another worktree.
- A concurrent session can switch a shared worktree branch during a task.
  Re-verify the current branch in the same command as the commit or the push,
  never as a separate earlier step.
- Verify a clean test baseline before you implement, with the repository real
  filtered command, not a blanket `npm test`. New breakage then stays
  distinguishable from pre-existing breakage.

## Large sessions

For a larger set of tasks, use subagent-driven development by default. Do not
ask me first. After you finish a large set of tasks, run one final
`/ponytail-review` and one `/simplify`.

Route into `spike` when the next step is a decision or a design.

## Workflow altitude (match ceremony to task size)

The full spine (spike with its design, writing-plans,
subagent-driven-development, review, finishing) is for large work. The whole
spine on a change of 1 to 3 files is pure ceremony.

Size a task by the amount of new logic and the number of independent decisions.
File count and repository count never raise the tier. Mechanical plumbing does
not count toward the size: enum entries, registry rows, keys, BAT and config
files, and doc fixes. Route by size:

- **A decision, code optional** (brainstorm, weigh options, "should we", "how
  would we"): run `spike`. It ends at a spike document. No design, no plan, no
  code.
- **Understanding with no decision for me** (research, investigate, explain):
  answer in the reply, without `spike`. Save a durable finding to memory. Use
  `deep-research` for a wide web research question. Run `spike` only when the
  investigation spans more than one session.
- **Trivial one-liner** (rename, log key, constant, guard): no chain. Direct
  edit plus the one filtered test that covers the change. No design, no plan, no
  subagents.
- **Small bugfix (1 to 3 files)**: use `systematic-debugging` only when the
  cause is not obvious. Otherwise apply a direct fix, a regression test, and the
  filtered tests. Let CI and a quick `/code-review` be the review. Do not create
  an in-session reviewer subagent. No design, no plan, no subagent-driven
  development.
- **Single self-contained feature (one coherent deliverable, under about 500
  lines of product code)**: this tier holds even when the change spans two
  repositories. Run `spike` through its design for real design intent, then
  implement in-session with the matching domain skill and TDD. Skip
  `writing-plans` unless real ordering or unknowns exist. Skip
  subagent-driven-development, because one task has nothing to parallelize.
  Close with `/code-review` and `/simplify`. Then open or undraft each PR with
  `manage-pr`, never with `gh pr create` by hand. `manage-pr` runs the
  `ensure-pr-readiness` gate, which `/code-review` and `/simplify` do not
  replace.
- **Large multi-task feature (several independently reviewable deliverables, or
  real ordering unknowns)**: the full chain is essential. Run spike with its
  design, writing-plans, worktree, subagent-driven-development (or a Workflow
  for deterministic parallel orchestration), a final whole-branch review, and
  finishing. Do not down-tier. Give a per-task reviewer subagent only to a task
  with real logic. Do a plumbing task in-session, and let the closing
  `/code-review` cover it.
- **Cross-service or shared-contract change**: pick the tier by size as above.
  Then add `daisy:breaking-change-detector`, an ADR when the change is
  architectural, and `/security-review` when the change touches auth or PII.

The default failure mode is to reach for spike, writing-plans, or
subagent-driven-development on small work. Prefer a domain skill or a direct
edit, and use native CI and `/code-review` as the downstream gate.

When the Skill tool refuses `/simplify` because the skill is user-invocable
only, run its four angles (reuse, simplification, efficiency, and altitude) as
parallel subagents on the diff yourself. Then apply the fixes. Never report
`/simplify` as not run.

Size the PR count the same way. One coherent deliverable is one PR, including
its frontend and any fix it depends on. Each extra PR needs a named reason: the
piece ships or reverts on its own, or the deliverable is over about 500 lines
of product code.

## Execution: subagent-driven-development against Workflow

- Never invoke `executing-plans`. It is a no-subagent fallback for a thin
  platform, and it assumes a per-task human-checkpoint cadence I do not want.
  Use `subagent-driven-development` instead.
- `subagent-driven-development` is the model-in-the-loop default. Use it when a
  plan needs judgment during a task: to answer an implementer question, to
  resolve a cross-task gap that the diff cannot verify, or to escalate a
  contradiction between the plan and a defect.
- When a plan is fully specified and mechanical, and no question during the task
  is plausible, prefer a deterministic `Workflow` `pipeline()`. A pipeline is
  cheaper, it runs in the background, and it expresses implementer, review, and
  fix without a controller.

## Brainstorming

Use the `spike` skill for brainstorming and for weighing options. `spike`
replaces any other brainstorming skill, including wherever another flow
tells you to invoke one.

## RTK

A hook rewrites a normal shell command through `rtk` automatically. Never call
`rtk` for a normal command. Four meta commands need a direct call:

- `rtk gain`: show token savings.
- `rtk gain --history`: show command history with savings.
- `rtk discover`: report missed opportunities.
- `rtk proxy <cmd>`: run a raw command without filtering.

## Merging when CI passes

When I ask you to merge a PR when CI passes, watch CI yourself. This instruction
overrides the app rule that forbids CI polling, for that PR only.

1. Run `gh pr checks <number> --repo <owner/repo> --watch` as a background
   command. The app wakes you when the command exits.
2. Read the result. Merge only when no check failed and no check is pending.
3. If a check failed, do not merge. Report the failed check.

## GitHub and Notion links

When a reply references a GitHub PR or issue, or a Notion page or task, end the
message with a `Links:` section. List each referenced item as a markdown link to
its full URL, for example
`- PR #2617: https://github.com/Desquared/Wave-CXM/pull/2617`. The section is
message-body text, so it renders in Claude Desktop. The footer-badge
configuration does not render there.

@~/.claude/personal-skills-guidance.md
