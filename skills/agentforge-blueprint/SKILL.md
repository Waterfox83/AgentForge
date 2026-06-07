---
name: agentforge-blueprint
description: >
  Spec-driven development for tech debt and refactoring work items in any repository.
  Fetches the work item from GitHub Issues, verifies source contracts, and generates
  SPEC.md, DESIGN.md, and CHECKLIST.md before any code is written. Developer
  reviews the design first; implementation only begins after approval. After
  implementation, asks the developer whether to keep the spec docs as a permanent
  Architecture Decision Record or remove them from the branch — handled
  automatically, no manual cleanup needed.
triggers:
  - "When agentforge-scaffold classifies a work item as tech debt or refactoring"
  - "When user asks to generate spec docs or create a spec for a work item"
  - "When user wants to plan implementation of a tech debt or refactoring task"
  - "When user says 'spec-driven', 'generate checklist', or 'create implementation plan'"
---

# Skill: AgentForge Blueprint

## Universal Work Item Workflow Reference

This skill elaborates **Phase 3 & 4** of the universal work item workflow defined in
**`.github/instructions/harness-work-item.instructions.md`**. Before invoking this skill:

- **Phase 1:** Work item details fetched + scope approved ✅
- **Phase 2:** Approved candidates fetched (if any) ✅
- **→ Phase 3 (YOU ARE HERE):** Generate SPEC.md, DESIGN.md, CHECKLIST.md for review
- **→ Phase 4 (AFTER APPROVAL):** Implement + update docs

See agentforge-scaffold instructions for the full context.

---

## INDEX.md Sync Rule (always active)

Whenever you create, modify, or delete any file under `docs/specs/` or `openspec/changes/`:
- **Create or update** `docs/specs/INDEX.md` immediately in the same response
- **Reflect the current `Status:`** from SPEC.md (or `proposal.md` for OpenSpec mode) — `Draft`, `Implemented`, `Superseded`, etc.
- **Remove the row** if the spec folder is deleted

This runs inline with every spec file operation — do not defer it.

---

This skill generates specification-first development artifacts for any work item
(tech debt, refactoring, bug, or feature) in any GitHub repository, enabling
agent-assisted implementation without guesswork.

> **Why you're here:** Your work item was classified as tech debt or refactoring.
> Before writing any code for changes in this category, a spec must be agreed on first.
> This prevents the most common failure mode: implementing a change that compiles and
> passes tests but quietly breaks an undocumented contract or misses the original intent.
>
> **What happens next:**
> 1. This skill generates SPEC.md (what + why), DESIGN.md (how), and CHECKLIST.md (task list)
> 2. `docs/specs/INDEX.md` is updated immediately — stays in sync automatically as specs change
> 3. A draft PR is opened so your team can review the spec before implementation starts
> 4. Only after team sign-off do you move to implementation

---

## Phase 0: Fetch Work Item from GitHub Issues

If the user's prompt contains a work item ID (e.g., `#123` or `123`), fetch it automatically:

```typescript
// Fetch the issue details
mcp_github_get_issue({
  owner: "<owner>",
  repo: "<repo>",
  issue_number: <number>
})
```

> **Prerequisite:** The `github` MCP server must be configured and authenticated.
> If missing or the call fails, skip to Step 1 and collect requirements manually.

Read every field completely before proceeding:
- Full description and background
- Every acceptance criterion verbatim (do NOT paraphrase)
- Technical notes, constraints, out-of-scope items
- Linked issues or dependencies

After fetching the main work item, enrich from linked resources using a two-pass
filter: **relevance first, then recency preference within relevant matches, then
hard caps.** Relevance-only misses stale decisions that were later reversed;
caps-only miss constraints buried in older but critical entries.

**Pass 0 — Extract scope keywords first** (before fetching anything):
Class/interface names, module/package names, domain keywords (e.g. `SCIM`, `OAuth`),
API paths. Use these as the relevance signal across all approaches below.

**Hard limits (always enforced):**

| Limit | Value |
|-------|-------|
| External resource cap | **5 total** — prefer formal linked-issues field over body mentions |
| Linked work items | **3 max** — full content per item; no recursion |
| PRs (across all approaches) | **3 max** — combined across direct links and search |
| Staleness cutoff | **6 months** — flag (do not discard) anything older |

1. **Linked work item IDs** — scan description, AC, and technical notes for `#\d+`.
   Fetch each (up to 3) via the `get_issue` MCP call — read full content.
   Relevance filter: retain only paragraphs that reference a scope keyword or state
   an explicit constraint, decision, or out-of-scope boundary. No recursion.

2. **GitHub PR URLs** — scan description, AC, and comments for
   `https://github.com/<org>/<repo>/pull/<n>` URLs (up to 3 PRs total).
   ```bash
   # Step 1: get changed file list and merge date
   gh pr view <URL> --json title,files,mergedAt

   # Step 2: for files whose path contains a scope keyword, fetch the diff
   gh pr diff <URL> -- <matching-file-path>
   ```
   Once the diff is fetched, **actively search it** for implementation signals
   relevant to the current work item.

   **Recency**: merged within 6 months → use normally. Merged 6–18 months ago →
   include but append `⚠️ merged <date> — verify patterns still apply`. Merged
   >18 months → skip unless it is the only reference; flag prominently if included.

3. **PR search fallback** — only if approach 2 found no PR link:
   ```bash
   gh search prs "#<ID>" --state=merged --limit=5 \
     --json number,title,url,repository,mergedAt
   ```
   A result is relevant only if the exact work item ID appears in the PR title or body.
   Apply approach 2 relevance + recency rules. Count toward the 3-PR cap.

Record relevant findings in the contract verification table. One concise output block —
include merge dates and staleness flags where applicable.

---

## Phase 0b: Detect OpenSpec

Check whether the [OpenSpec CLI](https://github.com/Fission-AI/OpenSpec) is available:

```bash
openspec --version 2>/dev/null && echo "OPENSPEC_AVAILABLE" || echo "OPENSPEC_NOT_FOUND"
```

Set **`SPEC_MODE`** for the rest of this skill:

| Result | SPEC_MODE | Artifact location |
|--------|-----------|-------------------|
| `OPENSPEC_AVAILABLE` | `openspec` | `openspec/changes/issue-<ID>/` |
| `OPENSPEC_NOT_FOUND` | `fallback` | `docs/specs/issue-<ID>/` |

Both modes produce equivalent artifacts. `docs/specs/INDEX.md` is always updated
regardless of mode — it links to whichever artifact path was used, so the ADR
index remains consistent even if different work items used different modes.

---

## Phase 1: Collect Requirements Manually (fallback)

If no work item ID was provided or the fetch failed:

Ask the user for:
1. **Problem statement** — what is broken or needs improving?
2. **Acceptance criteria** — what must be true when done?
3. **Scope** — which classes, modules, or endpoints are affected?
4. **Work item type** — Bug | Tech Debt | Refactoring | Enhancement

Do not proceed until all four fields are answered.

---

## Phase 2: Scope Confirmation

State the scope in 2–3 sentences:
- What the change does at runtime from the user's perspective
- Which system boundaries it crosses (reads from X, writes to Y, renders in Z)

Prompt the user: *"Does this match the acceptance criteria? Proceed?"*

Only one round of confirmation. If the user says "yes" or "proceed", continue.

---

## Phase 3: Contract Discovery

Before modelling or proposing changes, find and read the actual contract:

### External links in AC / description (MUST do first)

Scan every field of the fetched issue for hyperlinks. For **each link found**:
1. Attempt to fetch it immediately — before reading any source file
2. If accessible: extract the relevant detail (version, URL, config value, pattern)
   and record it in the contract verification table
3. If inaccessible (SSO wall, private repo, 404): write
   `<verify from source: <url>>` as a placeholder — do NOT substitute from memory

**Follow the chain — go deep:**
- If a fetched page references another issue ID (`#<ID>`): fetch that issue immediately
- If a fetched page references a PR, commit, or source file: fetch the PR/file to read the actual implementation
- Continue following references until you reach actual implementation detail

❌ **Never** stop at an intermediate document when it references a deeper source that is still reachable.
❌ **Never** defer link fetching to later in the process.
❌ **Never** proceed past Step 3 with an unfetched link that contains implementation detail.

### Source Discovery

```bash
# Find the relevant source files
gh api "search/code?q=<keyword>+repo:<org>/<repo>" --jq '.items[].path'
```

Read the actual file and note every field, annotation, and serialization hint.

❌ **Never** name model fields based on what the requirements describe — verify each field exists
in the actual source before including it in any spec document.

❌ **Never** fill in URLs, registry addresses, version numbers, class names, or
configuration values from training-data memory when the referenced source is
inaccessible.
✅ Instead write `<verify from source: <url-or-location>>` as a placeholder and stop.

Build a contract verification table:

```
| Contract | File (full path) | Field / Method verified |
|----------|------------------|------------------------|
| Response DTO | src/.../FooResponse.ts | id, name, status |
| Repository | src/.../FooRepository.ts | findById(), save() |
```

---

## Phase 4: Detect Existing AKF Context

Check if the target repository has AKF knowledge docs:

```bash
ls docs/INDEX.md 2>/dev/null && echo "EXISTS" || echo "MISSING"
```

If `docs/INDEX.md` exists, load it as the routing table to determine which
behavioral context documents to reference in the spec.

If it does not exist, recommend running `agentforge-foundation` first.

---

## Phase 4b: Check for Related Existing Specs

Before generating new spec docs, check if the `docs/specs/` folder already exists:

```bash
ls docs/specs/INDEX.md 2>/dev/null && echo "INDEX_EXISTS" || echo "NO_INDEX"
ls docs/specs/ 2>/dev/null
```

If related specs exist, read their SPEC.md files and check for superseding decisions.
If found, add a `## Related Decisions` section to the new SPEC.md.

---

## Phase 5: Generate Spec Documents

### If SPEC_MODE = `openspec`

Tell the developer: *"Run `/opsx:propose "issue-<ID>: <Title>"` in your Copilot chat. OpenSpec will create `openspec/changes/issue-<ID>/` with `proposal.md`, `specs/`, `design.md`, and `tasks.md`."*

---

### If SPEC_MODE = `fallback`

Create files under `docs/specs/issue-<ID>/` in the target repository.

### SPEC.md

```markdown
# Spec: issue-<ID>: <Title>

**Work item:** [Issue #<ID>](<issue-url>)
**Repository:** <org>/<repo>
**Type:** Bug | Enhancement | Tech Debt | Refactoring
**Date:** <today>
**Status:** Draft

---

## Scope

<2–3 sentence scope statement confirmed in Step 2>

---

## Problem Statement

<verbatim from issue description>

---

## Acceptance Criteria

- [ ] <criterion 1 — verbatim, not paraphrased>
- [ ] <criterion 2 — verbatim>
...

---

## Out of Scope

- <item>

---

## Contracts Verified

| Contract | File | Fields / Methods |
|----------|------|-----------------|
| <DTO name> | <full path> | <fields> |

---

## AKF Context Documents

| Task type | Load this doc |
|-----------|---------------|
| <task> | <docs path> |

---

## Implementation Notes

<Any technical constraints or patterns to follow>
```

### DESIGN.md

```markdown
# Design: issue-<ID>: <Title>

**Work item:** [Issue #<ID>](<issue-url>)
**Status:** Draft

---

## Proposed Solution

<High-level description of the approach>

---

## Classes / Methods to Change

| Class | Method | Change type | Notes |
|-------|--------|-------------|-------|
| `<ClassName>` | `<methodName>()` | Add / Modify / Remove | <note> |

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| <risk> | <mitigation> |

---

## Backward Compatibility

- Public method signatures: ✅ Unchanged / ❌ Changed (justify why)
- Existing tests affected: <yes/no — list if yes>
```

### CHECKLIST.md

```markdown
# Implementation Checklist — issue-<ID>: <Title>

**Work item:** [Issue #<ID>](<issue-url>)

---

## Pre-Implementation

- [ ] Read SPEC.md and DESIGN.md completely
- [ ] Confirm scope with team
- [ ] Branch created: `spec/issue-<ID>-<short-desc>`
- [ ] Baseline tests pass: `<test command>`
- [ ] AKF context docs loaded

---

## Implementation Steps

- [ ] Modify `<ClassName>.<methodName>()` — <what to do>
- [ ] Add `<NewClass>` in `<package>` — <purpose>

---

## Test Requirements

- [ ] Unit test for `<scenario>` added
- [ ] All existing tests pass: `<test command>`

---

## Quality Gates

- [ ] Run `agentforge-sentinel` before opening PR
- [ ] Secret scan clean: `grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git`

---

## Knowledge Doc Sync

- [ ] HIGHLEVEL-DESIGN.md updated
- [ ] BEHAVIORAL-CONTEXT-*.md updated
- [ ] INDEX.md Source File Quick Map updated
```

---

## Phase 6: Commit Spec and Open Draft PR

```bash
# Create branch
BRANCH="spec/issue-<ID>"
git checkout -b "$BRANCH"

# Add spec files
git add docs/specs/issue-<ID>/
git commit -m "issue #<ID>: add spec-driven dev docs"

# Push and open PR for review
git push -u origin "$BRANCH"
gh pr create \
  --title "spec: issue #<ID>: <Title>" \
  --body "Spec docs for #<ID> — see docs/specs/issue-<ID>/SPEC.md" \
  --draft
```

---

## Phase 7: Update `docs/specs/INDEX.md`

Maintain the permanent ADR index at `docs/specs/INDEX.md`.

```markdown
| Work Item | Title | Type | Area | Date | Status |
|-----------|-------|------|------|------|--------|
| [#<ID>](issue-<ID>/SPEC.md) | <Title> | <Type> | <Area> | <today> | Draft |
```

---

## Phase 8: Completion Summary

```
## Spec Docs Generated — Issue #<ID>

| File | Status |
|------|--------|
| docs/specs/issue-<ID>/SPEC.md | ✅ Created |
| docs/specs/issue-<ID>/DESIGN.md | ✅ Created |
| docs/specs/issue-<ID>/CHECKLIST.md | ✅ Created |
| docs/specs/INDEX.md | ✅ Updated |
```
