# Loopwhole

End-to-end software development pipeline using Claude Code agent teams. Takes a task brief and orchestrates spec writing, test case generation, implementation planning, code generation, PR review, and documentation — all via coordinated AI agents.

## Prerequisites

- Claude Code CLI with agent teams enabled
- Set environment variable: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
- Git repository initialized (for worktrees mode and PR creation)
- GitHub CLI (`gh`) authenticated (for PR creation and review)

## Usage

```bash
# Standard mode — linear pipeline, one agent per stage
/loopwhole "Build a user authentication system with OAuth2"

# Worktrees mode — parallel competing implementations per stage
/loopwhole --worktrees "Build a user authentication system"

# Custom worktree count and specific stages
/loopwhole --worktrees=5 --wt-stages=spec-to-plan,plan-to-code "Build auth"

# Self-improvement mode — different prompt variations, learns from results
/loopwhole --worktrees --self-improve "Build a user authentication system"

# Brief from file
/loopwhole path/to/brief.md
```

## Artifact Locations

All pipeline artifacts are stored under `docs/loopwhole/{feature-slug}/`:

| File | Description |
|------|-------------|
| `brief.md` | Original task brief |
| `spec.md` | Business specification |
| `test-cases.md` | Test case suite |
| `plan.md` | Implementation plan |
| `plan-review.md` | Plan review notes |
| `pr-review.md` | PR review notes |
| `test-results.md` | Test verification results |
| `reflection.md` | PR feedback analysis |
| `docs.md` | Generated documentation |
| `LIVE-STATUS.md` | Real-time pipeline dashboard |
| `evaluations/` | Worktree evaluation reports |
| `experiments/` | Self-improvement experiment data |

Automated tests go to `tests/{feature-slug}/`.

## Pipeline Stages

Brief → Spec → (Test Cases + Plan) → (Test Automation + Plan Review Loop) → Code + PR → (Test Verification Loop + PR Review Loop) → (Documentation + Reflection)

## Conventions

- Review loops cap at 3 iterations, test verification caps at 5 iterations
- The orchestrator maintains `LIVE-STATUS.md` with real-time pipeline progress
- All skill improvements from reflection/self-improvement are committed to the feature branch for manual review
