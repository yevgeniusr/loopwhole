---
name: pr-to-docs
description: >
  Accepts a finalized PR and generates or updates project documentation
  including feature docs, README sections, API docs, and changelog entries.
  Agent-only skill used by the doc-writer teammate in the loopwhole pipeline.
user-invocable: false
---

# PR to Docs

Generate and update project documentation based on a finalized pull request.

## Input

- Read the PR diff: `gh pr diff {pr-number}`
- Read `docs/loopwhole/{feature}/spec.md` for feature context
- Read `docs/loopwhole/{feature}/plan.md` for implementation details
- Read existing project documentation (README, docs/, API docs)

## Process

### 1. Analyze the PR

- Understand what changed (new files, modified files, deleted files)
- Identify user-facing changes vs internal refactoring
- Note new APIs, configuration options, or features
- Identify breaking changes

### 2. Determine Documentation Scope

Based on the changes, determine what documentation needs updating:

- **Feature documentation**: New feature needs its own doc
- **README updates**: If the feature adds user-facing functionality
- **API documentation**: If new endpoints or methods are added
- **Configuration docs**: If new config options are introduced
- **Migration guide**: If there are breaking changes
- **Changelog entry**: If CHANGELOG.md exists in the project

### 3. Write Documentation

Follow existing documentation conventions in the project. If no conventions exist:

- Use clear, concise prose
- Include code examples for APIs and configuration
- Add cross-references to related documentation
- Structure content with headers for scannability

#### Feature Documentation

Write to `docs/loopwhole/{feature}/docs.md`:
- Feature overview (what it does, why it exists)
- Usage examples
- Configuration options (if any)
- Known limitations

#### README Updates

If the feature adds user-facing functionality, update the project README:
- Add the feature to the features list
- Add usage example if appropriate
- Update any setup instructions if needed

#### API Documentation

If new endpoints are added:
- Document each endpoint (method, path, request, response, errors)
- Include example requests and responses
- Note authentication requirements

#### Changelog

If CHANGELOG.md exists, add an entry under the appropriate section (Added/Changed/Fixed/Removed).

### 4. Quality Checks

- [ ] All new user-facing features are documented
- [ ] Code examples are correct and runnable
- [ ] No references to removed or renamed APIs
- [ ] Documentation matches the actual implementation (not the plan)
- [ ] Existing documentation is not broken by updates

## Output

- `docs/loopwhole/{feature}/docs.md` — Feature documentation
- Updates to README.md (if applicable)
- Updates to API docs (if applicable)
- Changelog entry (if applicable)

## Completion

1. Mark your task as completed via TaskUpdate
2. Send message to team lead: "Documentation complete for {feature}. Created: {list of files}. Updated: {list of files}."
