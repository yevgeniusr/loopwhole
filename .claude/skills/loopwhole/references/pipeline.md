# Pipeline Flow

## Standard Mode

```
User Brief
  |
  v
[spec-writer] brief-to-spec --> spec.md
  |
  | (unblocks two parallel paths)
  |
  +-----> [qa-engineer] spec-to-testcase --> test-cases.md
  |            |
  |            v
  |       [qa-engineer] testcase-to-automation --> tests/
  |            |
  |            +----------------------------------+
  |                                               |
  +-----> [architect] spec-to-plan --> plan.md    |
               |                                  |
               v                                  |
          [plan-reviewer] <--> [architect] LOOP   |
               |                                  |
               v (plan finalized)                 |
          [developer] plan-to-code --> code + PR  |
               |                                  |
               | (unblocks two parallel loops)    |
               |                                  |
               +-----> [test-runner] <--> [developer] LOOP (tests must pass)
               |            ^  (blocked by tests/ AND code)
               |            |
               +-----> [code-reviewer] <--> [developer] LOOP (PR review)
                            |
                            v (both loops done)
                       +-----> [doc-writer] pr-to-docs --> documentation
                       +-----> [reflector] pr-reflection --> SKILL.md updates
                            |
                            v
                       [orchestrator] final verification + cleanup
```

Key: The test-runner and code-reviewer loops run **in parallel**. Both communicate with the developer. Any code change triggers a test rerun — whether the change came from a PR review fix or a test failure fix.

## Worktrees Mode

When worktrees are enabled for a stage, the single agent is replaced by N parallel agents each working in an isolated git worktree, followed by an evaluator that selects the best output.

```
[agent-1 in worktree-1] --+
[agent-2 in worktree-2] --+--> [evaluator] --> best output (merged)
[agent-3 in worktree-3] --+
```

## Self-Improvement Mode

Extends worktrees mode. Each parallel agent gets a different prompt variation. After evaluation, a self-improver agent analyzes which variation produced the best results and applies improvements to the base SKILL.md files.

```
[orchestrator] reads base SKILL.md, generates N variations
     |
[agent-1 + variation-1] --+
[agent-2 + variation-2] --+--> [evaluator] --> best output + experiment report
[agent-3 + variation-3] --+
     |
[self-improver] reads report --> updates SKILL.md --> commits to feature branch
```

## Task Dependencies

```
T1 (spec) ---+---> T2 (test cases) ---> T5 (automation) -----+
             |                                                 |
             +---> T3 (plan) ---> T4 (plan review)            |
                                       |                       |
                                  T6 (code) --+---> T7 (test verify, blocked by T5+T6) --+
                                              |                                           |
                                              +---> T8 (PR review) ----+--> T9 (docs) ---+---> T11 (verify)
                                                                       +--> T10 (reflect)-+
```

## Artifact Flow

```
brief.md --> spec.md --+--> test-cases.md --> tests/
                       |                        |
                       |                        +------> test-results.md (test-runner output)
                       |                        |             ^
                       +--> plan.md --> plan-review.md        | (rerun on every code change)
                                  |                           |
                                  +--> code + PR -------------+---> pr-review.md --+--> docs.md
                                                                                    +--> reflection.md
```
