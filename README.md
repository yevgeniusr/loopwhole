# Loopwhole

End-to-end software development pipeline powered by [Claude Code](https://claude.com/claude-code) agent teams. Give it a task brief and it orchestrates a team of AI agents that produce a spec, test cases, implementation plan, working code, PR review, and documentation.

## How It Works

```
Brief ──> Spec ──┬──> Test Cases ──> Test Automation ─────────────────────┐
                 │                                                        │
                 └──> Plan ──> Plan Review Loop ──> Code + PR ──┬──> Test Verification Loop ──┬──> Docs
                                                                │                             │
                                                                └──> PR Review Loop ──────────┼──> Reflection
                                                                                              │
                                                                 (both loops run in parallel)  │
```

A master orchestrator creates an agent team and assigns each stage to a specialized teammate. Agents communicate through shared artifact files and direct messages. Review stages loop until quality standards are met (max 3 iterations). Test verification loops until all tests pass (max 5 iterations). The test verification and PR review loops run in parallel, both communicating with the developer agent.

### Three Modes

| Mode | Flag | What happens |
|------|------|--------------|
| **Standard** | _(none)_ | One agent per stage, linear pipeline |
| **Worktrees** | `--worktrees` | N agents compete per stage in git worktrees, evaluator picks the best |
| **Self-improvement** | `--worktrees --self-improve` | Each competing agent gets a different prompt; winning prompt improvements are applied to skill files |

## Setup in an Existing Project

### Prerequisites

- [Claude Code CLI](https://claude.com/claude-code) installed
- Git repository initialized in your project
- [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated
- Agent teams enabled (see step 2 below)

### Step 1 — Copy the skills into your project

Clone this repo and copy the `.claude/skills/` directory into your project:

```bash
# Clone loopwhole
git clone https://github.com/YOUR_USER/loopwhole.git /tmp/loopwhole

# Copy all skills into your project
cp -r /tmp/loopwhole/.claude/skills/ /path/to/your-project/.claude/skills/

# Clean up
rm -rf /tmp/loopwhole
```

Or, if you want to keep loopwhole updatable, symlink instead:

```bash
# Clone loopwhole somewhere permanent
git clone https://github.com/YOUR_USER/loopwhole.git ~/loopwhole

# Symlink the skills directory
mkdir -p /path/to/your-project/.claude
ln -s ~/loopwhole/.claude/skills /path/to/your-project/.claude/skills
```

Your project should now have this structure:

```
your-project/
├── .claude/
│   └── skills/
│       ├── loopwhole/          # Master orchestrator
│       ├── brief-to-spec/
│       ├── spec-to-testcase/
│       ├── testcase-to-automation/
│       ├── spec-to-plan/
│       ├── plan-review/
│       ├── plan-to-code/
│       ├── test-verification/
│       ├── pr-review/
│       ├── pr-to-docs/
│       ├── pr-reflection/
│       ├── worktree-evaluator/
│       └── self-improver/
├── src/                        # Your existing code
└── ...
```

### Step 2 — Enable agent teams

Agent teams are an experimental Claude Code feature. Enable them by adding the environment variable to your project's Claude Code settings:

```bash
# Option A: Add to your project's .claude/settings.local.json
cat > /path/to/your-project/.claude/settings.local.json << 'EOF'
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
EOF
```

```bash
# Option B: Add to your global ~/.claude/settings.json
# (applies to all projects)
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
EOF
```

```bash
# Option C: Set as a shell environment variable before launching Claude Code
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude
```

### Step 3 — Create output directories

The pipeline writes artifacts to `docs/loopwhole/` and tests to `tests/`. Create these if they don't exist:

```bash
mkdir -p docs/loopwhole tests
```

Add these to `.gitignore` if you don't want pipeline artifacts committed (optional):

```gitignore
# Loopwhole runtime artifacts (optional — you may want to keep these)
# docs/loopwhole/

# Worktree working directories (always ignore)
.worktrees/
```

### Step 4 — Run it

Open Claude Code in your project and invoke the pipeline:

```bash
cd /path/to/your-project
claude
```

Then inside Claude Code:

```
/loopwhole "Add a REST API for managing user profiles with CRUD operations"
```

That's it. The orchestrator will create a team, spawn agents, and run the full pipeline. You can monitor progress in `docs/loopwhole/{feature}/LIVE-STATUS.md`.

## Usage

```bash
# Standard mode
/loopwhole "Build a user authentication system with OAuth2"

# Worktrees mode — 3 parallel agents per stage (default)
/loopwhole --worktrees "Build a notification system"

# Worktrees mode — 5 parallel agents, only for planning and coding stages
/loopwhole --worktrees=5 --wt-stages=spec-to-plan,plan-to-code "Build payment integration"

# Self-improvement mode — experiments with prompt variations
/loopwhole --worktrees --self-improve "Add full-text search with filters"

# Brief from a file
/loopwhole path/to/brief.md

# Combine flags with a file
/loopwhole --worktrees --self-improve path/to/brief.md
```

## Pipeline Stages

| Stage | Skill | Agent | Output |
|-------|-------|-------|--------|
| Brief to Spec | `brief-to-spec` | spec-writer | `spec.md` |
| Spec to Test Cases | `spec-to-testcase` | qa-engineer | `test-cases.md` |
| Test Cases to Automation | `testcase-to-automation` | qa-engineer | `tests/{feature}/` |
| Spec to Plan | `spec-to-plan` | architect | `plan.md` |
| Plan Review | `plan-review` | plan-reviewer | `plan-review.md` |
| Plan to Code | `plan-to-code` | developer | Feature branch + PR |
| Test Verification | `test-verification` | test-runner | `test-results.md` |
| PR Review | `pr-review` | code-reviewer | `pr-review.md` |
| PR to Docs | `pr-to-docs` | doc-writer | `docs.md` |
| PR Reflection | `pr-reflection` | reflector | `reflection.md` + skill updates |

### Review and Verification Loops

The plan-review and pr-review stages loop with their respective author agents (architect / developer). Each review loop:

1. Reviewer evaluates the artifact
2. If issues found: sends revision request, author revises, reviewer re-evaluates
3. Caps at 3 iterations — approves with reservations if not converged

The test-verification stage loops with the developer after code is implemented:

1. Test-runner executes the full test suite (feature tests + regression tests)
2. If failures found: reports to developer with analysis and suggested fixes
3. Developer pushes fixes, test-runner reruns all tests
4. Any code change (from PR review or test fixes) triggers a rerun
5. Caps at 5 iterations

The test verification and PR review loops run **in parallel** — both communicate with the developer independently. The developer notifies both agents after every code change.

### Worktrees Mode

When enabled for a stage, N agents work in parallel git worktrees on the same task. An evaluator agent then:

1. Reads all N outputs
2. Scores each on spec compliance, correctness, quality, simplicity, innovation
3. Selects the winner
4. Merges strong elements from runners-up
5. Cleans up worktrees

### Self-Improvement Mode

Builds on worktrees mode. Each parallel agent gets a different prompt variation (e.g., "prioritize simplicity" vs "prioritize robustness"). After evaluation:

1. A self-improver agent analyzes which variation produced the best output
2. Extracts transferable improvements
3. Applies them directly to the pipeline skill SKILL.md files
4. Commits changes to the feature branch for manual review

Over time, the pipeline skills get better at producing quality output.

## Artifacts

All artifacts for a feature are stored under `docs/loopwhole/{feature-slug}/`:

| File | Description |
|------|-------------|
| `brief.md` | Original task brief |
| `spec.md` | Business specification |
| `test-cases.md` | Test case suite |
| `plan.md` | Implementation plan |
| `plan-review.md` | Plan review history |
| `pr-review.md` | PR review history |
| `test-results.md` | Test verification results and failure reports |
| `reflection.md` | Lessons learned from review feedback |
| `docs.md` | Generated feature documentation |
| `LIVE-STATUS.md` | Real-time pipeline dashboard |
| `evaluations/` | Worktree evaluation reports (worktrees mode) |
| `experiments/` | Prompt variation data (self-improvement mode) |

## Live Dashboard

The orchestrator maintains `LIVE-STATUS.md` with a real-time view of the pipeline:

- ASCII pipeline diagram with status icons per stage
- Agent status table (working / idle / done / failed)
- Task progress with dependencies
- Review loop and test verification iteration tracking
- Worktree evaluation progress
- Chronological event timeline

Monitor it during a run:

```bash
# In a separate terminal
watch cat docs/loopwhole/{feature-slug}/LIVE-STATUS.md
```

## Customization

### Modify a skill

Edit any `.claude/skills/{skill-name}/SKILL.md` to change how that pipeline stage works. For example, to add a new review criterion to the PR review:

1. Open `.claude/skills/pr-review/SKILL.md`
2. Add your criterion under the Review Criteria section
3. The change takes effect on the next pipeline run

### Skip a stage

Remove or rename a skill directory to disable that stage. You'll also need to update the orchestrator's task dependencies in `.claude/skills/loopwhole/SKILL.md`.

### Change the artifact directory

The default artifact path is `docs/loopwhole/{feature}/`. To change it, update the path references in the orchestrator skill and each pipeline skill.

## Project Structure

```
.claude/skills/
├── loopwhole/                    # Master orchestrator (user-invocable)
│   ├── SKILL.md
│   └── references/
│       ├── pipeline.md           # Pipeline flow diagrams
│       └── agent-roster.md       # Agent definitions and spawn templates
├── brief-to-spec/                # Brief → Spec
│   ├── SKILL.md
│   └── references/
│       └── spec-template.md
├── spec-to-testcase/             # Spec → Test Cases
│   ├── SKILL.md
│   └── references/
│       └── testcase-template.md
├── testcase-to-automation/       # Test Cases → Automated Tests
│   └── SKILL.md
├── spec-to-plan/                 # Spec → Implementation Plan
│   ├── SKILL.md
│   └── references/
│       └── plan-template.md
├── plan-review/                  # Plan Review Loop
│   └── SKILL.md
├── plan-to-code/                 # Plan → Code + PR
│   └── SKILL.md
├── test-verification/            # Test Verification Loop
│   └── SKILL.md
├── pr-review/                    # PR Review Loop
│   └── SKILL.md
├── pr-to-docs/                   # PR → Documentation
│   └── SKILL.md
├── pr-reflection/                # PR Feedback → Skill Improvements
│   └── SKILL.md
├── worktree-evaluator/           # Parallel Output Comparison
│   └── SKILL.md
└── self-improver/                # Prompt Experiment Analysis
    └── SKILL.md
```

## Requirements

- [Claude Code CLI](https://claude.com/claude-code)
- Git
- [GitHub CLI](https://cli.github.com/) (`gh`) — authenticated with repo access
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` environment variable

## License

MIT
