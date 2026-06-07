---
name: agentforge-template
description: >
  Generates a repo-specific implement-work-item.skill.md during harness onboarding.
  Analyses the target repository's tech stack, existing classes, test infrastructure, and
  detected dependencies to produce a domain-specific implementation guide tailored
  to the repository. Invoked by harness-install.
triggers:
  - "When harness-install needs to generate the implement-work-item.skill.md"
  - "When user says 'generate implementation skill for <repo>'"
---

# Skill: AgentForge Template

This skill generates the **repo-specific** `implement-work-item.skill.md` that
get placed at `.github/skills/implement-work-item.skill.md` in a target repository.
The generated skill is the primary daily-use guide for standard feature and bug work.

---

## Phase 0: Gather Inputs

Required before generating any content:

| Input | Source |
|-------|--------|
| `repo-profile.yml` | `.github/harness/repo-profile.yml` in target repository |
| `HIGHLEVEL-DESIGN.md` | `docs/HIGHLEVEL-DESIGN.md` |
| `QUALITY-GUARDRAILS.md` | `docs/QUALITY-GUARDRAILS.md` (if exists) |
| Source file quick map | Extracted during code analysis |

Use standard tools (read, glob) to gather these inputs.

---

## Phase 1: Discover Test Infrastructure

Use `glob` and `grep` to find test directories and detect frameworks.

```bash
# Find test directories
find src/test tests test spec -type d 2>/dev/null | head -30

# Detect test framework from build files (package.json, build.gradle, pom.xml, etc.)
grep -E "junit|testng|pytest|jest|mocha|vitest" build.gradle pom.xml package.json 2>/dev/null
```

---

## Phase 2: Build Test Command Map

From the test infrastructure discovery, produce the real test commands for this repo:

| Action | Command |
|--------|---------|
| Run all unit tests | (detected — e.g., `npm test` or `./gradlew test`) |
| Run single class | (detected — e.g., `npm test -- <path>` or `./gradlew test --tests "<ClassName>"`) |
| Run all quality checks | (detected — e.g., `npm run lint` or `./gradlew check`) |

---

## Phase 3: Discover Entry-Point Classes

Identify the most important classes as implementation entry points by looking at the file structure and recent history.

```bash
# Find most frequently changed files in git history using standard git
git log --pretty=format: --name-only -n 50 | grep -v '^$' | sort | uniq -c | sort -rn | head -15
```

---

## Phase 4: Compose the Generated Skill

Assemble the `implement-work-item.skill.md` from the collected data.

```markdown
---
name: implement-work-item
description: >
  Implementation guide for standard feature and bug work in <repo>.
  Pre-loaded with repo-specific file paths, test commands, and quality gates.
triggers:
  - "User provides issue ID (Issue #, TASK-)"
  - "User asks to implement feature or fix"
---

# Implement Work Item — <repo>

This skill covers the **Standard Implementation** path.

---

## ℹ️ Universal Work Item Workflow Reference

This skill elaborates **Phase 3 & 4** of the universal work item workflow defined in
**`.github/instructions/harness-work-item.instructions.md`**.

- **Phase 1:** Issue details fetched + scope approved ✅
- **Phase 2:** Relevant context gathered ✅
- **→ Phase 3 (YOU ARE HERE):** Implementation plan with exact file paths
- **→ Phase 4 (AFTER APPROVAL):** Validate tests + update docs

---

## Phase 0: Fetch and Confirm Scope

Fetch the issue details from the issue tracker.
Read all requirements and acceptance criteria verbatim.

1. **Fetch comments/activity** — Read the issue history for context, decisions, and technical details.
2. **Follow hyperlinks** — Visit any linked documentation, PRs, or other issues.
3. **Verify from source** — If a linked resource is inaccessible, note it as a placeholder.

State scope in 2–3 sentences.
Prompt the user: *"Does this match the requirements? Proceed?"*

---

## Phase 1: Pattern-Gap Check (Before Writing Code)

Before coding, map each requirement to an existing pattern:

| Requirement | Pattern in HIGHLEVEL-DESIGN.md | Gap? |
|-------------|--------------------------------------|------|
| <req 1> | ✅ <pattern name> | None |
| <req 2> | ❌ Not documented | → update doc first |

---

## Phase 2: Read Before You Write

Before proposing any change, use `grep` or `glob` to find relevant files and `read` them.

Build a contract verification table:

| Contract | File (full path) | Fields / Methods verified |
|----------|-----------------|--------------------------|
| <class> | <path> | <fields/methods> |

❌ Never name fields based on what the requirements describe — verify each in the source.

---

## Phase 3: Source File Quick Map

> Full map in `docs/HIGHLEVEL-DESIGN.md`.

Key entry points for most work items:

| Class/Module | File | Purpose |
|--------------|------|---------|
<populated from code analysis>

---

## Phase 4: Implementation (TDD)

1. **Write failing test** — Use the detected test command to confirm it fails.
2. **Implement** — Apply the changes following project conventions.
3. **Run test again** — Confirm it passes.
4. **Full quality pass** — Run the full test suite and linting.

> ⚠️ **Always ask the user before running any tests.**

---

## Phase 5: Validate

Use the project's test and lint commands:

```bash
<test commands>
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git
```

All commands must pass before opening a PR.

---

## Phase 6: Backward Compatibility Check

- Public API signatures: unchanged?
- Existing tests still green?
- If a breaking change is made: bump version and document in PR.

---

## Phase 7: Update Knowledge Docs

Update `docs/HIGHLEVEL-DESIGN.md` or other documentation if structural changes were made.
```
---

## Phase 5: Commit the Generated Skill

Save the generated content to `.github/skills/implement-work-item.skill.md`.
