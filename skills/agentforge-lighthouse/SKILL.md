---
name: agentforge-lighthouse
description: >
  Enterprise compliance guardrails template for harnessed repositories. Enforces
  standard branch rules, secrets policy, and backward compatibility rules.
  Placed by harness-install as .github/instructions/harness-guardrails.instructions.md
  in target repositorys with applyTo:"**" so Copilot applies these rules to all files.
triggers:
  - "When harness-install generates the guardrails instructions file"
  - "When user asks to check compliance rules for a PR"
  - "When user says 'what are the guardrails' or 'check enterprise rules'"
---

# Skill: AgentForge Lighthouse

This skill defines the enterprise compliance rules enforced in every harnessed
repository. It is both a reference and the source template used by `harness-install`
to generate `.github/instructions/harness-guardrails.instructions.md`.

---

## Rule Set Overview

| Rule set | Scope | Source |
|----------|-------|--------|
| Branch and PR naming | All harnessed repos | Enterprise SDLC Standard |
| Secrets policy | All harnessed repos | Enterprise Security Policy |
| Backward compat policy | All harnessed repos | Software Engineering Standard |

---

## §1 Branch and PR Naming

**Rule:** Every PR title MUST begin with a valid issue or work item ID.

Valid pattern: `Issue #<ID>:` or `TASK-<ID>:`

✅ Correct:
```
Issue #1430: Add harness sensor for repository profiling
TASK-123456: Implement retry logic in provisioning client
Issue #789012: Fix null pointer in session handler
```

❌ Incorrect:
```
Update sensor logic
Fix the bug
Implement feature
```

**Branch naming convention:**
```
feature/issue-<ID>[-optional-short-desc]
```

Examples:
- `feature/issue-1430`
- `feature/issue-123456-add-retry`
- `feature/issue-789012-fix-npe`

**Commit message format:**
```
Issue #<ID>: <short description (≤72 chars total)>
```

- Subject line MUST fit on one line — no bullet points, no multi-line body
- ✅ `Issue #1430: Add harness knowledge sync skill`
- ❌ Long multi-line messages with bullet lists

**Minimum approvals:** At least 1 CODEOWNERS approval required before merge.

**Copilot auto-review:** Copilot performs an automated review on every PR — address
BLOCKER and CRITICAL findings before requesting human review.

**Secret scanning:** Secret scanning runs on every push. Any detected secret blocks
the PR until remediated and credentials are rotated.

---

## §2 Secrets Policy — MANDATORY

Before every `git add` or commit, scan staged files for secrets.

```bash
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git
```

Rules:
- ✅ Empty placeholders: `password=`, `apiKey=`
- ❌ Never: `password=MySecret123`, `apiKey=ghp_abcdef`
- If secrets are found: **STOP** — replace with empty values, re-scan, then stage
- Secrets committed to git history are permanent; rotation is required if they land

Configuration files must use placeholders:

```properties
# ✅ CORRECT
dbUser=
dbPassword=
githubApiKey=

# ❌ WRONG
dbPassword=MySecret123
```

---

## §3 File Type and Size Policy

The following file types must **never** be committed to this repository:

```
.jar  .dll  .exe  .war  .zip  .tar.gz  .gz  .class  .bin
```

No single file may exceed **50 MB**.

Use an artifact registry for binary artifacts. Reference them as dependency coordinates — never check them in.

---

## §4 Backward Compatibility

Every code change must preserve backward compatibility unless a major version bump
is explicitly planned:

- **Public method signatures** MUST NOT change
- **Public API contracts** MUST NOT break existing callers
- **Existing tests** MUST remain green after any change
- If a breaking change is unavoidable:
  - Bump the major version in build configuration (e.g., `package.json`, `pom.xml`, `go.mod`, etc.)
  - Add `BREAKING CHANGE: <description>` to the PR description
  - Get explicit team lead approval

---

## §5 Anti-Hallucination (Mandatory for All AI-Assisted Work)

When using Copilot or any AI assistant to implement work in this repo:

- **Never** assume file paths, class names, method signatures, or dependency versions
- **Always** read the actual source file before proposing a change
- **Always** build a contract verification table for any class you plan to modify:

  | Contract | File (full path) | Fields / Methods verified |
  |----------|-----------------|--------------------------|
  | `<ClassName>` | `src/.../<ClassName>.<ext>` | `methodName()`, `fieldX` |

- **Never** name model fields based on what the requirements describe — verify
  each field exists in the actual source before using it

---

## §6 Code Review Checklist

Before requesting review, verify:

- [ ] PR title matches issue/work item title exactly
- [ ] Secret scan passes: `grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git`
- [ ] No forbidden file types committed (`.jar`, `.war`, etc.)
- [ ] All existing tests pass
- [ ] No new public method signatures broken
- [ ] Documentation updated if structural changes were made

---

## Template Rendering Notes (for harness-install)

When generating `harness-guardrails.instructions.md` from this skill:

1. Include §1–§4, §5, §6 always
2. Set `applyTo: "**"` in the YAML frontmatter
3. Include the repo name in the file header comment
