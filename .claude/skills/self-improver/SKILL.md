---
name: self-improver
description: >
  Analyzes worktree evaluation experiments to identify which prompt variations
  produced better results. Extracts transferable improvements and applies them
  to base SKILL.md files. Changes are committed to the feature branch as part
  of the final PR. Agent-only skill used in self-improvement mode.
user-invocable: false
---

# Self-Improver

Analyze prompt variation experiments and apply improvements to pipeline skill files.

## Input

- Read all evaluation reports from `docs/loopwhole/{feature}/evaluations/`
- Read all experiment data from `docs/loopwhole/{feature}/experiments/`
- Read the base SKILL.md files from `.claude/skills/{stage}/SKILL.md`

## Process

### 1. Gather Experiment Data

For each evaluated stage, collect:
- The base prompt (original SKILL.md)
- All prompt variations used (`experiments/{stage}/variation-{n}.md`)
- The evaluation report (`evaluations/{stage}.md`)
- Which variation won and why

### 2. Analyze Winning Variations

For each stage where a variation outperformed the base prompt, determine:

**What was different?**
- Compare the winning variation against the base prompt
- Identify specific additions, modifications, or emphasis changes
- Categorize the differences:
  - New instructions that were added
  - Existing instructions that were rephrased
  - Emphasis shifts (e.g., "focus more on X")
  - New quality checks or criteria
  - New process steps

**Why did it work better?**
- Cross-reference with the evaluation scores
- Which criteria did the winning variation score higher on?
- Was the improvement in spec compliance, correctness, quality, simplicity, or innovation?

### 3. Extract Transferable Improvements

Not all variation-specific changes should become permanent. Filter improvements:

**Include if:**
- The improvement addresses a genuine gap in the base prompt
- It is generalizable (works for any feature, not just this one)
- It produced measurably better output
- It is concrete and actionable

**Exclude if:**
- The improvement is too specific to this feature's requirements
- It would make the skill prompt significantly longer without proportional benefit
- It conflicts with existing instructions
- The winning margin was negligible (< 0.5 score difference)

### 4. Apply Improvements

For each accepted improvement:

1. Read the target `.claude/skills/{stage}/SKILL.md`
2. Find the most appropriate section for the new content
3. Integrate the improvement naturally:
   - Add to an existing checklist if it's a quality check
   - Add to an existing process step if it's an instruction
   - Add a new subsection if it's a new concern
4. Ensure the addition doesn't:
   - Conflict with existing instructions
   - Make the file exceed ~500 lines (split to references if needed)
   - Duplicate existing content

### 5. Record Experiment Results

Write to `docs/loopwhole/{feature}/experiments/summary.md`:

```markdown
# Self-Improvement Experiment Summary: {Feature Name}

## Stages Evaluated

### {Stage Name}
- **Winning variation**: variation-{N}
- **Score improvement**: {base score} → {winning score} (+{delta})
- **Key differentiator**: {what made it better}
- **Improvements extracted**: {N}
- **Improvements applied**: {M}
- **Improvements rejected**: {K} (with reasons)

#### Applied Improvements
1. **Target**: `.claude/skills/{stage}/SKILL.md`
   - **Section**: {section name}
   - **Change**: Added "{new instruction or check}"
   - **Reason**: {why this improves the skill}

#### Rejected Improvements
1. **Change**: "{proposed change}"
   - **Reason**: {why it was not applied}

## Overall Statistics
- Total stages with experiments: {N}
- Total improvements extracted: {N}
- Total improvements applied: {N}
- Total improvements rejected: {N}
- Skills modified: {list}
```

### 6. Commit Changes

```bash
git add .claude/skills/
git commit -m "improve(skills): apply self-improvement experiment results

Analyzed {N} worktree experiments across {M} stages.
Applied {K} improvements to {J} skill files:
{list of skills and brief change descriptions}

Experiment data: docs/loopwhole/{feature}/experiments/summary.md"
```

## Quality Guardrails

To prevent degradation of skill files over time:

- Never remove existing instructions (only add or refine)
- Keep additions concise (1-3 sentences per improvement)
- If a skill file is approaching 500 lines, move detailed content to references/
- Always provide rationale for why each improvement was applied
- If unsure about an improvement, reject it (conservative approach)

## Completion

1. Mark your task (T-SI) as completed via TaskUpdate
2. Send message to team lead: "Self-improvement complete. Applied {N} improvements to {M} skills. See experiments/summary.md"
