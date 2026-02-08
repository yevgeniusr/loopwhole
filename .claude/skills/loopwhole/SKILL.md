---
name: loopwhole
description: >
  End-to-end software development pipeline orchestrator using Claude Code agent
  teams. Accepts a task brief and coordinates spec writing, test generation,
  implementation planning, code generation, PR review, documentation, and
  continuous skill improvement — all via parallel AI agents. Supports three
  modes: standard (linear), worktrees (parallel competing), and self-improvement
  (prompt variation experiments). Invoke with /loopwhole followed by the task
  brief or flags.
---

# Loopwhole — Pipeline Orchestrator

## Invocation

```
/loopwhole [flags] <brief text or file path>
```

**Flags:**
- `--worktrees` or `--worktrees=N` — Parallel competing executions per stage (default N=3)
- `--wt-stages=stage1,stage2` — Limit worktrees to specific stages (default: all)
- `--self-improve` — Enable prompt variation experiments (implies --worktrees)

**Examples:**
```
/loopwhole "Build user authentication with email/password and OAuth2"
/loopwhole --worktrees "Implement a real-time notification system"
/loopwhole --worktrees=5 --wt-stages=spec-to-plan,plan-to-code "Build payment integration"
/loopwhole --worktrees --self-improve "Add search functionality with filters"
/loopwhole path/to/brief.md
```

## Orchestration Workflow

### Phase 1: Parse Input

Parse `$ARGUMENTS` to extract configuration:

1. Scan for `--worktrees`, `--worktrees=N`, `--wt-stages=...`, `--self-improve`
2. Everything not a flag is the brief (text or file path)
3. If `--self-improve` is present, enable `--worktrees` implicitly
4. Default worktree count: 3
5. Default worktree stages: all pipeline stages (brief-to-spec, spec-to-testcase, testcase-to-automation, spec-to-plan, plan-to-code, pr-to-docs)

Set mode:
- No flags → **standard mode**
- `--worktrees` → **worktrees mode**
- `--worktrees --self-improve` → **self-improvement mode**

### Phase 2: Setup

1. **Generate feature slug** from the brief (lowercase, hyphenated, max 40 chars)
2. **Create directories**:
   ```bash
   mkdir -p docs/loopwhole/{feature-slug}
   mkdir -p tests/{feature-slug}
   ```
3. **Save the brief**:
   - If text: write to `docs/loopwhole/{feature-slug}/brief.md`
   - If file path: copy to `docs/loopwhole/{feature-slug}/brief.md`
4. **Create the team**:
   ```
   Use TeamCreate with team_name: "loopwhole-{feature-slug}"
   ```

### Phase 3: Create Tasks

Create all tasks with proper dependencies. The task structure depends on the mode.

#### Standard Mode Tasks

Create 11 tasks in order:

```
TaskCreate: "Write specification from brief" → assign to spec-writer
TaskCreate: "Generate test cases from spec" → assign to qa-engineer
TaskCreate: "Generate implementation plan from spec" → assign to architect
TaskCreate: "Review implementation plan" → assign to plan-reviewer
TaskCreate: "Automate test cases" → assign to qa-engineer
TaskCreate: "Implement code and create PR" → assign to developer
TaskCreate: "Verify tests pass" → assign to test-runner
TaskCreate: "Review PR" → assign to code-reviewer
TaskCreate: "Write documentation from PR" → assign to doc-writer
TaskCreate: "Reflect on PR feedback and improve skills" → assign to reflector
TaskCreate: "Final verification and cleanup" → assign to self (team lead)
```

Set dependencies via TaskUpdate:
- T2 addBlockedBy [T1]
- T3 addBlockedBy [T1]
- T4 addBlockedBy [T3]
- T5 addBlockedBy [T2]
- T6 addBlockedBy [T4]
- T7 addBlockedBy [T5, T6]
- T8 addBlockedBy [T6]
- T9 addBlockedBy [T7, T8]
- T10 addBlockedBy [T7, T8]
- T11 addBlockedBy [T9, T10]

Note: T7 (test verification) and T8 (PR review) run **in parallel** after T6 (code). Both loop with the developer. T9 and T10 wait for both loops to finish.

#### Worktrees Mode Tasks

For each stage where worktrees are enabled, expand the single task into N+1 tasks:

```
Example with N=3 for spec-to-plan:
  TaskCreate: "Generate plan - worktree 1" → architect-1
  TaskCreate: "Generate plan - worktree 2" → architect-2
  TaskCreate: "Generate plan - worktree 3" → architect-3
  TaskCreate: "Evaluate plans and select winner" → evaluator

  Dependencies: all 3 worktree tasks blocked by same predecessor
  Evaluator task blocked by all 3 worktree tasks
  Next stage blocked by evaluator task (not individual worktrees)
```

Also create worktree evaluation directories:
```bash
mkdir -p docs/loopwhole/{feature-slug}/evaluations
```

#### Self-Improvement Mode Tasks

Same as worktrees mode, plus:
- Additional directories: `mkdir -p docs/loopwhole/{feature-slug}/experiments`
- Additional task: "Apply skill improvements from experiments" → self-improver
  - Blocked by ALL evaluator tasks
  - T11 additionally blocked by this task

### Phase 4: Create Worktrees (worktrees/self-improve mode only)

For each worktree-enabled stage, create git worktrees:

```bash
git worktree add .worktrees/{feature-slug}/{stage}-{n} -b wt/{feature-slug}/{stage}-{n} HEAD
```

### Phase 5: Generate Prompt Variations (self-improve mode only)

For each worktree-enabled stage:

1. Read the base skill file: `.claude/skills/{stage}/SKILL.md`
2. Generate N variations by modifying emphasis and approach:
   - Variation 1: "Prioritize simplicity and minimalism. Prefer the simplest correct approach."
   - Variation 2: "Prioritize robustness and completeness. Cover all edge cases thoroughly."
   - Variation 3: "Prioritize pragmatism and speed. Focus on core requirements, defer non-critical details."
   - (For N>3, add variations like: "Prioritize innovation", "Prioritize security", etc.)
3. Save variations to `docs/loopwhole/{feature-slug}/experiments/{stage}/variation-{n}.md`

### Phase 6: Spawn Agents

Spawn each agent using the Task tool. Each agent gets a specific prompt based on its role.

#### Standard Mode Spawn Prompts

**spec-writer:**
```
You are the spec-writer agent on team loopwhole-{feature-slug}.
Your job: Convert the task brief into a comprehensive business specification.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the brief-to-spec skill for guidance.

Steps:
1. Check TaskList and claim your task (T1)
2. Read docs/loopwhole/{feature-slug}/brief.md
3. Explore the codebase for context
4. Write the spec to docs/loopwhole/{feature-slug}/spec.md
5. Mark T1 as completed
6. Send a completion message to the team lead
```

**qa-engineer:**
```
You are the qa-engineer agent on team loopwhole-{feature-slug}.
Your job: Generate test cases from the spec, then automate them.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the spec-to-testcase skill for test case generation.
Use the testcase-to-automation skill for test automation.

Steps:
1. Check TaskList and claim your first task (T2) when it unblocks
2. Read docs/loopwhole/{feature-slug}/spec.md
3. Write test cases to docs/loopwhole/{feature-slug}/test-cases.md
4. Mark T2 as completed, message the team lead
5. Claim your next task (T5) when it unblocks
6. Read test-cases.md and generate automated tests in tests/{feature-slug}/
7. Mark T5 as completed, message the team lead
```

**architect:**
```
You are the architect agent on team loopwhole-{feature-slug}.
Your job: Create a detailed implementation plan from the spec.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the spec-to-plan skill for guidance.

Steps:
1. Check TaskList and claim T3 when it unblocks
2. Read docs/loopwhole/{feature-slug}/spec.md
3. Explore the codebase for existing patterns
4. Write the plan to docs/loopwhole/{feature-slug}/plan.md
5. Mark T3 as completed, message the team lead
6. Wait for messages from plan-reviewer (revision requests)
7. When asked to revise: read plan-review.md, update plan.md, message plan-reviewer
```

**plan-reviewer:**
```
You are the plan-reviewer agent on team loopwhole-{feature-slug}.
Your job: Review the implementation plan and loop with the architect until quality standards are met.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the plan-review skill for the review protocol.

Steps:
1. Check TaskList and claim T4 when it unblocks
2. Execute the review loop (max 3 iterations) per plan-review skill
3. When approved: mark T4 complete, message team lead
```

**developer:**
```
You are the developer agent on team loopwhole-{feature-slug}.
Your job: Implement the approved plan as code and create a PR.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the plan-to-code skill for guidance.

Steps:
1. Check TaskList and claim T6 when it unblocks
2. Read plan.md, spec.md, and optionally test-cases.md
3. Create feature branch, implement code, create PR
4. Mark T6 as completed, message team lead with PR URL
5. Wait for messages from BOTH test-runner and code-reviewer (revision requests)
6. On message from code-reviewer: read pr-review.md, push fixes, message BOTH code-reviewer AND test-runner
7. On message from test-runner: read test-results.md, push fixes, message BOTH test-runner AND code-reviewer

Important: Always notify BOTH test-runner and code-reviewer after every push,
regardless of which one triggered the change.
```

**test-runner:**
```
You are the test-runner agent on team loopwhole-{feature-slug}.
Your job: Run the automated test suite against the implemented code and loop with the developer until all tests pass.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the test-verification skill for guidance.

Steps:
1. Check TaskList and claim T7 when it unblocks (blocked by T5 + T6)
2. Run the full test suite from tests/{feature-slug}/
3. Write results to docs/loopwhole/{feature-slug}/test-results.md
4. If tests pass: mark T7 complete, message team lead
5. If tests fail: message developer with failure summary, wait for fixes
6. On any message from developer about code changes: rerun all tests
7. Loop until all tests pass or max iterations (5) reached

Note: You run in parallel with code-reviewer (T8). The developer may push
changes from PR review fixes — rerun tests whenever you hear about any code change.
```

**code-reviewer:**
```
You are the code-reviewer agent on team loopwhole-{feature-slug}.
Your job: Review the PR and loop with the developer until quality standards are met.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the pr-review skill for the review protocol.

Steps:
1. Check TaskList and claim T8 when it unblocks
2. Execute the review loop (max 3 iterations) per pr-review skill
3. When approved: mark T8 complete, message team lead

Note: You run in parallel with test-runner (T7). The developer may push
changes from test fixes — re-fetch the PR diff when you hear about any code change.
```

**doc-writer:**
```
You are the doc-writer agent on team loopwhole-{feature-slug}.
Your job: Generate and update project documentation based on the finalized PR.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the pr-to-docs skill for guidance.

Steps:
1. Check TaskList and claim T9 when it unblocks
2. Read the PR diff, spec.md, and plan.md
3. Write documentation
4. Mark T9 as completed, message team lead
```

**reflector:**
```
You are the reflector agent on team loopwhole-{feature-slug}.
Your job: Analyze review feedback and improve pipeline skill files.
Artifact directory: docs/loopwhole/{feature-slug}/
Use the pr-reflection skill for guidance.

Steps:
1. Check TaskList and claim T10 when it unblocks
2. Read PR comments, pr-review.md, and plan-review.md
3. Identify feedback patterns and apply improvements to SKILL.md files
4. Commit changes to the feature branch
5. Mark T10 as completed, message team lead
```

#### Worktrees Mode Spawn Additions

For each worktree-enabled stage with N parallel agents:
- Spawn agents with their working directory set to the worktree path
- Include in their prompt: "Your working directory is .worktrees/{feature-slug}/{stage}-{n}"
- Spawn one evaluator per stage:
  ```
  You are the evaluator agent for {stage} on team loopwhole-{feature-slug}.
  Use the worktree-evaluator skill.
  Compare outputs from worktrees: {list paths}
  Write evaluation to docs/loopwhole/{feature-slug}/evaluations/{stage}.md
  Clean up worktrees after evaluation.
  ```

#### Self-Improvement Mode Spawn Additions

- Include the prompt variation in each worktree agent's spawn prompt:
  ```
  ADDITIONAL INSTRUCTION: {variation text from experiments/{stage}/variation-{n}.md}
  ```
- Spawn one self-improver agent:
  ```
  You are the self-improver agent on team loopwhole-{feature-slug}.
  Use the self-improver skill.
  Analyze all experiment data in docs/loopwhole/{feature-slug}/experiments/
  Apply improvements to .claude/skills/ SKILL.md files.
  ```

### Phase 7: Initialize Live Dashboard

Create `docs/loopwhole/{feature-slug}/LIVE-STATUS.md` with all tasks in pending state. See the Live Dashboard section below.

### Phase 8: Monitor and Coordinate

The orchestrator (team lead) enters a monitoring loop:

1. **Wait for messages** from agents (automatic delivery)
2. **On each message received**:
   - Update LIVE-STATUS.md with new state
   - Check if any tasks have become unblocked
   - Log the event in the timeline section
3. **On task completion**:
   - Verify the output artifact exists
   - Update the dashboard
4. **On error**:
   - Log the error in LIVE-STATUS.md
   - Attempt to reassign or retry
   - If unrecoverable, note in the dashboard and continue
5. **When T11 unblocks** (all predecessors done):
   - Proceed to Phase 9

### Phase 9: Final Verification

1. Check all artifact files exist and are non-empty:
   - `brief.md`, `spec.md`, `test-cases.md`, `plan.md`
   - `plan-review.md`, `pr-review.md`, `test-results.md`
   - `docs.md`, `reflection.md`
   - `LIVE-STATUS.md`
2. Check the PR exists and is approved
3. Check test automation files exist in `tests/{feature-slug}/`
4. If worktrees mode: verify all evaluations exist, all worktrees cleaned up
5. If self-improve mode: verify experiment summary exists, skill updates committed

### Phase 10: Cleanup and Report

1. **Update LIVE-STATUS.md** to final state (all completed)
2. **Shut down all agents**:
   ```
   For each agent: SendMessage type: "shutdown_request"
   ```
3. **Delete the team**: `TeamDelete`
4. **Report to user**:
   ```
   Pipeline complete for "{feature}".

   Artifacts:
   - Spec: docs/loopwhole/{feature-slug}/spec.md
   - Test cases: docs/loopwhole/{feature-slug}/test-cases.md
   - Plan: docs/loopwhole/{feature-slug}/plan.md
   - Tests: tests/{feature-slug}/
   - Test results: docs/loopwhole/{feature-slug}/test-results.md
   - PR: {PR URL}
   - Documentation: docs/loopwhole/{feature-slug}/docs.md
   - Dashboard: docs/loopwhole/{feature-slug}/LIVE-STATUS.md

   Review loops:
   - Plan: {N} iterations → {verdict}
   - Tests: {K} iterations → {pass/fail summary}
   - PR: {M} iterations → {verdict}

   {If worktrees: Worktree evaluations: {count} stages evaluated}
   {If self-improve: Skill improvements: {N} changes applied to {M} skills}
   ```

## Live Dashboard

Maintain `docs/loopwhole/{feature-slug}/LIVE-STATUS.md` — update after every agent message or task state change.

Dashboard sections:
1. **Pipeline diagram** — ASCII art with status icons per stage
2. **Agent status table** — Agent name, status, current task, message count
3. **Task progress table** — Task ID, description, status, owner, blocked by
4. **Review loops** — Loop name, status, iteration count, verdict history
5. **Worktrees** (if enabled) — Stage, worktree count, completion status, winner
6. **Artifacts** — File name, status, size
7. **Timeline** — Chronological event log

Status icons: `done`, `in progress`, `review loop (N/3)`, `waiting`, `failed`

Update triggers:
- Agent message received
- Task state change
- Review loop iteration
- Worktree evaluation complete
- Error occurs

## Error Handling

- **Missing artifact**: Wait 30s, retry 3 times, then message team lead
- **Agent crash**: Check task list, message agent for status, spawn replacement if needed
- **Review loop stuck**: MAX_ITERATIONS=3 cap prevents infinite loops
- **Test loop stuck**: MAX_ITERATIONS=5 cap for test verification loop
- **Worktree conflict**: Evaluator handles merge conflicts during winner selection
- **Pipeline stall**: If no progress for extended period, check all tasks and agents

## References

For detailed pipeline diagrams, see [references/pipeline.md](references/pipeline.md).
For agent definitions and spawn templates, see [references/agent-roster.md](references/agent-roster.md).
