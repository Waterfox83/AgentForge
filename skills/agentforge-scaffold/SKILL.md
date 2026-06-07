---
name: agentforge-scaffold
description: >
  Generic guide for implementing work from GitHub Issues. Fetches the issue,
  extracts acceptance criteria, sets up the branch with label-based naming,
  and routes to implementation skills.
triggers:
  - "When a developer provides a GitHub issue number (e.g., #123 or 123)"
  - "When user says 'start issue', 'implement issue', or 'fix issue'"
---

# Skill: AgentForge Scaffold

This skill is the **entry point** for any development work triggered by a GitHub Issue.
It fetches the issue, extracts requirements, and routes to the correct implementation path.

---

## Phase 0: Fetch Issue from GitHub (Mandatory First Step)

If the user's prompt contains an issue number (e.g., `#123` or `123`), fetch the issue details automatically.

**Prerequisite:** The `github` MCP server must be configured and authenticated.

```typescript
// Fetch the issue details
mcp_github_get_issue({
  owner: "<owner>",
  repo: "<repo>",
  issue_number: <number>
})
```

If the repository context (owner/repo) is not known, use the current git remote or ask the user.

| Outcome | Action |
|---------|--------|
| ✅ Fetch succeeds | Proceed with fetched data — do not ask the user to re-describe |
| ❌ Issue not found (404) | Ask the user to verify the ID, then fall back to Step 2 |
| ❌ Network / auth error | Warn the user, fall back to Step 2 |

---

## Phase 1: Extract Requirements from Markdown

Read the issue body completely before proceeding. Extract requirements using the following priority:

1.  **Explicit Headers:** Look for headers like `### Acceptance Criteria`, `### Requirements`, `### Goals`, or similar.
2.  **Checklists:** Identify lines starting with `- [ ]` or `- [x]`. These are usually the most granular requirements.
3.  **Bullet Points:** If no checklist exists, treat bulleted lists in the main description as requirements.

**Verification:**
If no clear criteria are found, or if they are ambiguous, ask the user to clarify:
> 🔍 **I've fetched issue #<ID>, but I couldn't find a clear list of Acceptance Criteria.**
> Could you please provide the requirements or point me to the correct section of the issue?

Do NOT proceed until you have a verbatim list of what "done" looks like.

---

## Phase 2: Collect Requirements Manually (fallback only)

If no issue number was provided or the fetch failed, ask the user for:

1.  **Problem statement** — what is broken or needs improving?
2.  **Acceptance criteria** — what must be true when done?
3.  **Scope** — which files, modules, or endpoints are affected?
4.  **Work item type** — Bug | Enhancement | Feature | Tech Debt

Do not proceed until all four fields are answered.

---

## Phase 3: Branch Setup and Naming

Before writing any code, set up the feature branch based on the issue labels:

| Label | Branch Prefix | Example |
|-------|---------------|---------|
| `bug` | `bugfix/` | `bugfix/issue-123` |
| `enhancement` or `feature` | `feature/` | `feature/issue-123` |
| (Any other / none) | `work/` | `work/issue-123` |

```bash
# Check working tree is clean
git status

# Switch to default branch and pull
git checkout main
git pull

# Create branch
git checkout -b <prefix>issue-<ID>
```

---

## Phase 4: Classify and Route

Classify the work item based on its labels, title, and description:

| Signals present | Classification | Route |
|-----------------|----------------|-------|
| `tech-debt`, `refactor`, `cleanup`, `migrate`, `upgrade` labels/keywords | **Tech Debt / Refactoring** | → `agentforge-blueprint` |
| Standard feature, enhancement, or bug fix | **Standard Work** | → `agentforge-template` |

When in doubt, prefer `agentforge-blueprint` — it produces a `SPEC.md` that makes the scope explicit before any code is written.

---

## Phase 5: Commit Message Rules

Every commit must reference the issue number:

```
issue #<ID>: <short description>
```

| Rule | Detail |
|------|--------|
| Max length | 72 characters total |
| Starts with | `issue #<ID>:` |
| Tone | Imperative, present tense — "Add validation", not "Added" |

✅ `issue #123: Add validation for user email`
✅ `issue #456: Fix null pointer in auth middleware`
❌ `Fixed the bug`
❌ `wip`

---

## Phase 6: Pull Request

When opening a PR, ensure the description includes:
- `Closes #<ID>` (to automatically close the issue on merge)
- A brief summary of the changes.
