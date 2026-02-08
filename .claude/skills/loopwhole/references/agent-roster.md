# Agent Roster

## Standard Mode Agents (9)

### spec-writer
- **Skill**: brief-to-spec
- **Role**: Read the task brief, analyze for completeness, generate a structured business specification
- **Input**: `docs/loopwhole/{feature}/brief.md`
- **Output**: `docs/loopwhole/{feature}/spec.md`
- **Tasks**: T1

### qa-engineer
- **Skill**: spec-to-testcase, testcase-to-automation
- **Role**: Generate comprehensive test cases from the spec, then create automated test files
- **Input**: `spec.md`, then `test-cases.md`
- **Output**: `test-cases.md`, then `tests/{feature}/`
- **Tasks**: T2, T5 (sequential)

### architect
- **Skill**: spec-to-plan
- **Role**: Create a detailed implementation plan with architectural decisions and tradeoffs. Handle revision requests from plan-reviewer.
- **Input**: `spec.md`, then `plan-review.md` (for revisions)
- **Output**: `plan.md`
- **Tasks**: T3 (plus revision handling during T4)

### plan-reviewer
- **Skill**: plan-review
- **Role**: Review the implementation plan for quality, correctness, and simplicity. Loop with architect until approved (max 3 iterations).
- **Input**: `plan.md`, `spec.md`
- **Output**: `plan-review.md`
- **Tasks**: T4
- **Loop partner**: architect

### developer
- **Skill**: plan-to-code
- **Role**: Implement the approved plan as code, create a feature branch, and open a PR. Handle revision requests from both code-reviewer and test-runner.
- **Input**: `plan.md`, `spec.md`, `test-cases.md`
- **Output**: Code files, PR
- **Tasks**: T6 (plus revision handling during T7 and T8)
- **Loop partners**: test-runner (T7), code-reviewer (T8)

### test-runner
- **Skill**: test-verification
- **Role**: Run the automated test suite against the implemented code. Loop with the developer until all tests pass (max 5 iterations). Rerun tests on any code change, including changes from PR review fixes. Runs in parallel with code-reviewer.
- **Input**: `tests/{feature}/`, code on feature branch, `test-cases.md`, `spec.md`
- **Output**: `test-results.md`
- **Tasks**: T7
- **Loop partner**: developer
- **Blocked by**: T5 (test automation) + T6 (code implementation)

### code-reviewer
- **Skill**: pr-review
- **Role**: Review the PR for correctness, security, and spec compliance. Loop with developer until approved (max 3 iterations). Runs in parallel with test-runner.
- **Input**: PR diff, `spec.md`, `plan.md`
- **Output**: `pr-review.md`, PR review comments
- **Tasks**: T8
- **Loop partner**: developer

### doc-writer
- **Skill**: pr-to-docs
- **Role**: Generate or update project documentation based on the finalized PR
- **Input**: PR diff, `spec.md`, `plan.md`
- **Output**: `docs.md`, README updates, API docs
- **Tasks**: T9

### reflector
- **Skill**: pr-reflection
- **Role**: Analyze PR review feedback patterns and apply improvements to pipeline skill SKILL.md files
- **Input**: PR comments, `pr-review.md`, `plan-review.md`
- **Output**: `reflection.md`, updated SKILL.md files
- **Tasks**: T10

## Worktrees Mode Additional Agents

### evaluator (one per worktree-enabled stage)
- **Skill**: worktree-evaluator
- **Role**: Compare outputs from N parallel agents, select the best, merge strong elements from runners-up
- **Input**: All outputs from worktree agents, `spec.md`
- **Output**: `evaluations/{stage}.md`, merged artifact

## Self-Improvement Mode Additional Agent

### self-improver
- **Skill**: self-improver
- **Role**: Analyze evaluation experiments, extract prompt improvements, update SKILL.md files
- **Input**: `experiments/{stage}/` directories
- **Output**: Updated SKILL.md files, committed to feature branch
- **Tasks**: T-SI

## Agent Spawn Prompt Template

```
You are the {agent-name} agent on team loopwhole-{feature-slug}.

Your assigned skill: {skill-name}
Your artifact directory: docs/loopwhole/{feature-slug}/
Your working directory: {worktree-path or project root}

Steps:
1. Read the team config at ~/.claude/teams/loopwhole-{feature-slug}/config.json
2. Check TaskList for your assigned tasks
3. When your task is unblocked, claim it via TaskUpdate (status: in_progress)
4. Read the prerequisite artifacts from your artifact directory
5. Execute your skill's workflow
6. Write your output to the designated artifact file
7. Mark your task as completed via TaskUpdate
8. Send a completion message to the team lead with a brief summary
9. Check TaskList for any additional assigned work
10. If no more work, wait for messages (e.g., revision requests)
```
