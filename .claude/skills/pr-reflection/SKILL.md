---
name: pr-reflection
description: >
  Runs after PR is finalized. Analyzes PR review comments, revision history,
  and feedback patterns to extract lessons learned. Applies improvements to
  pipeline skill SKILL.md files so future runs produce better results.
  Agent-only skill used by the reflector teammate in the loopwhole pipeline.
user-invocable: false
---

# PR Reflection

Analyze the completed review process and extract lessons to improve the pipeline skills.

## Input

- Read PR review comments: `gh api repos/{owner}/{repo}/pulls/{pr}/comments`
- Read PR review data: `gh pr view {pr-number} --comments`
- Read `docs/loopwhole/{feature}/pr-review.md` for the PR review loop history
- Read `docs/loopwhole/{feature}/plan-review.md` for the plan review loop history
- Read `docs/loopwhole/{feature}/spec.md` for the original spec

## Process

### 1. Gather Feedback Data

Collect all review feedback from both the plan review and PR review stages:

- Plan review iterations: what issues were raised and how many iterations were needed
- PR review iterations: what code issues were flagged
- PR comments: specific inline feedback on the code
- Revision patterns: what kept needing to be fixed

### 2. Categorize Feedback Patterns

Group recurring issues by which pipeline stage could have prevented them:

#### Spec Issues (→ update brief-to-spec)
- Requirements that were ambiguous or missing
- Edge cases that weren't identified until code review
- Acceptance criteria that were too vague to test

#### Test Case Issues (→ update spec-to-testcase)
- Test gaps found during code review
- Integration scenarios that weren't covered
- Security test cases that were missing

#### Plan Issues (→ update spec-to-plan)
- Architectural decisions that had to be revised
- Implementation steps that were missing or wrong
- Over-engineering that reviewers flagged
- Missing error handling patterns

#### Code Issues (→ update plan-to-code)
- Recurring code quality issues (naming, structure)
- Security vulnerabilities introduced
- Missing error handling patterns
- Performance anti-patterns

#### Review Issues (→ update plan-review or pr-review)
- Issues the reviewers missed in early iterations but caught later
- Review criteria that should be added

### 3. Generate Improvements

For each pattern identified, generate a concrete improvement:

- **New checklist item**: "Verify that {specific thing} is addressed"
- **New instruction**: "When {condition}, always {action}"
- **New quality check**: "Before finalizing, check that {criterion}"
- **New review criterion**: "Evaluate whether {aspect} is adequate"

Only generate improvements that are:
- Specific (not vague like "be more careful")
- Actionable (can be followed as an instruction)
- Targeted (applies to the right skill)
- Non-redundant (not already in the skill)

### 4. Apply Improvements

For each improvement:

1. Read the target `.claude/skills/{stage}/SKILL.md`
2. Identify the appropriate section (quality checks, review criteria, instructions)
3. Add the new item in context (not just appended randomly)
4. Ensure the addition doesn't conflict with existing instructions

### 5. Write Reflection Summary

Write to `docs/loopwhole/{feature}/reflection.md`:

```markdown
# Pipeline Reflection: {Feature Name}

## Review Loop Summary
- Plan review iterations: {N}
- PR review iterations: {M}
- Total issues raised: {count}

## Feedback Patterns

### Pattern 1: {Description}
- **Occurrences**: {count} times across {which reviews}
- **Root cause**: {Why this kept happening}
- **Improvement**: {What was added to which skill}
- **Target skill**: {skill name}

## Skill Updates Applied

| Skill | Section | Change |
|-------|---------|--------|
| {skill} | {section} | Added: "{new instruction}" |

## Improvements Not Applied
- {Improvement that was considered but rejected, with reason}
```

### 6. Commit Changes

Commit all SKILL.md updates to the feature branch:

```bash
git add .claude/skills/
git commit -m "refactor(skills): apply pipeline reflection improvements

Based on review feedback from {feature}:
- {summary of improvements}

These improvements will help future pipeline runs produce better results."
```

## Completion

1. Mark your task (T10) as completed via TaskUpdate
2. Send message to team lead: "Reflection complete for {feature}. Updated {N} skills with {M} improvements. See reflection.md"
