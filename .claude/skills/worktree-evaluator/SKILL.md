---
name: worktree-evaluator
description: >
  Compares outputs from parallel worktree agents executing the same pipeline
  stage. Selects the best output, identifies reusable elements from runners-up,
  and produces a merged result. Handles both document and code artifacts.
  Agent-only skill used by evaluator teammates in worktrees mode.
user-invocable: false
---

# Worktree Evaluator

Compare N parallel outputs and select the best one, incorporating strong elements from runners-up.

## Input

You will receive via your task description:
- **Stage name**: Which pipeline stage was parallelized (e.g., `spec-to-plan`)
- **Worktree paths**: Paths to each worktree's output
- **Artifact type**: `document` (spec, plan, test cases, docs) or `code` (implementation)
- **Spec path**: `docs/loopwhole/{feature}/spec.md` for reference

Read the output from each worktree. For documents, read the artifact file. For code, read the diff or changed files.

## Evaluation Process

### 1. Read All Outputs

For each worktree:
- Read the primary output artifact
- Note the approach taken
- Note any unique insights or techniques

### 2. Score Each Output

Evaluate each output against these criteria (1-5 scale):

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Spec Compliance | 30% | Does it cover all requirements from the spec? |
| Correctness | 25% | Is it technically sound with no errors? |
| Quality | 20% | Depth, thoroughness, attention to detail |
| Simplicity | 15% | Is it the simplest correct approach? |
| Innovation | 10% | Novel approaches or insights worth preserving |

### 3. Select Winner

Choose the output with the highest weighted score. In case of a tie, prefer the simpler approach.

### 4. Identify Reusable Elements

From each non-winning output, extract:
- Insights or perspectives the winner lacks
- Better handling of specific edge cases
- Clearer explanations of specific sections
- Additional test cases or scenarios
- Alternative approaches worth documenting

### 5. Merge Best Elements

#### For Document Artifacts (spec, plan, test cases, docs)

1. Start with the winning output as the base
2. Incorporate specific sections or items from runners-up:
   - Additional edge cases
   - Better phrasings
   - Missing requirements coverage
   - Supplementary details
3. Write the merged document to the canonical artifact path

#### For Code Artifacts (implementation)

1. Select the winning worktree's branch
2. Cherry-pick or adapt specific improvements from runners-up:
   - Better error handling
   - More efficient algorithms
   - Additional utility functions
   - Better test coverage
3. Merge the winning branch to the feature branch:
   ```bash
   git checkout feat/loopwhole-{feature-slug}
   git merge wt/{feature}/{stage}-{winner} --no-ff -m "merge: select best implementation from worktree evaluation"
   ```
4. Apply cherry-picked improvements as additional commits

### 6. Clean Up Worktrees

After merging:
```bash
# Remove all worktrees for this stage
git worktree remove .worktrees/{feature}/{stage}-1
git worktree remove .worktrees/{feature}/{stage}-2
git worktree remove .worktrees/{feature}/{stage}-3
# Delete worktree branches
git branch -d wt/{feature}/{stage}-1
git branch -d wt/{feature}/{stage}-2
git branch -d wt/{feature}/{stage}-3
```

## Evaluation Report

Write to `docs/loopwhole/{feature}/evaluations/{stage}.md`:

```markdown
# Worktree Evaluation: {Stage Name}

## Scoring

| Worktree | Spec Compliance | Correctness | Quality | Simplicity | Innovation | Total |
|----------|----------------|-------------|---------|------------|------------|-------|
| wt-1 | 4 | 5 | 4 | 3 | 3 | 4.05 |
| wt-2 | 5 | 4 | 5 | 4 | 4 | 4.50 |  ← WINNER
| wt-3 | 3 | 4 | 3 | 5 | 2 | 3.55 |

## Winner: Worktree 2

### Why
{Explanation of why this output is the best}

### Strengths
- {Key strength 1}
- {Key strength 2}

## Elements Incorporated from Runners-Up

### From Worktree 1
- {Specific element merged and why}

### From Worktree 3
- {Specific element merged and why}

## Prompt Variation Analysis (self-improvement mode only)

| Worktree | Prompt Variation | Emphasis |
|----------|-----------------|----------|
| wt-1 | {variation summary} | {e.g., "prioritize simplicity"} |
| wt-2 | {variation summary} | {e.g., "prioritize robustness"} |
| wt-3 | {variation summary} | {e.g., "prioritize performance"} |

Winner's variation emphasis: {what made it produce better output}
```

## Completion

1. Mark your evaluation task as completed via TaskUpdate
2. Send message to team lead: "Evaluation complete for {stage}. Winner: worktree {N} (score {X}). {M} elements merged from runners-up. Worktrees cleaned up."
