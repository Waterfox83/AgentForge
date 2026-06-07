---
name: agentforge-plumb
description: >
  Keeps harness-generated knowledge docs in sync with the current source code
  and repo-profile.yml dependencies. When applicable, applies updates to
  HIGHLEVEL-DESIGN.md, FUNCTIONALITY.md, and QUALITY-GUARDRAILS.md
  when drift is detected. Reports what was updated and why. Invoked automatically
  from agentforge-scaffold Step 4 (after agentforge-current) and Step 6c (pre-PR).
  Also runs on demand.
triggers:
  - "When user asks to sync or update knowledge docs with code"
  - "When user says 'knowledge sync', 'sync docs', or 'update docs'"
  - "When user wants docs updated after changing code"
  - "When agentforge-scaffold Step 4 completes agentforge-current"
---

# Skill: AgentForge Plumb

Keeps the three harness-generated knowledge docs in sync with the current code
and dependencies. Applies updates automatically and reports what changed and why.

---

## When to use

| Trigger | Context |
|---|---|
| `agentforge-scaffold` Step 4 — after `agentforge-current` completes | Before implementation — sync docs with profile + existing code |
| After implementation — pre-PR quality gate | After implementation — sync docs with new/changed/deleted files |
| Developer says `"knowledge sync"` or `"sync docs"` | On-demand, any time |

---

## Knowledge docs checked

These are the three docs harness installs in every harnessed repo:

| Doc | What it describes |
|---|---|
| `docs/HIGHLEVEL-DESIGN.md` | Source File Quick Map (class → purpose), dependency integration points |
| `docs/FUNCTIONALITY.md` | Public classes, key methods, behavioral contracts |
| `docs/QUALITY-GUARDRAILS.md` | Test class names, run commands, test patterns |

---

## Phase 0: Identify scope

Determine what files to diff against:

```bash
# Changes in current branch vs default branch
git diff --name-status origin/<default-branch>...HEAD > /tmp/changed_files.txt

# Also read current profile
cat .github/harness/repo-profile.yml
```

If invoked manually (no branch context), use the full source tree instead:

```bash
find src/ -name '*.java' -o -name '*.groovy' -o -name '*.kt' -o -name '*.ts' \
     -o -name '*.go' -o -name '*.py' | sort > /tmp/changed_files.txt
```

---

## Phase 1: Check HIGHLEVEL-DESIGN.md

Read the current `docs/HIGHLEVEL-DESIGN.md` and its **Source File Quick Map** section.

### 1a — Source file drift

```bash
# Source files added or deleted in this branch
git diff --name-status origin/<default-branch>...HEAD \
  -- '*.java' '*.groovy' '*.kt' '*.ts' '*.go' '*.py'
```

For each changed source file:
- **Added** (status `A`) but not listed in Source File Quick Map → **missing entry**
- **Deleted** (status `D`) but still listed in map → **stale entry**
- **Renamed** (status `R`) but old name still in map → **stale entry**, new name missing

### 1b — Dependency section drift

Read `detected_dependencies` from `.github/harness/repo-profile.yml`.

For each entry in `detected_dependencies`:
- Dependency is `true` but has no corresponding section or mention in
  `HIGHLEVEL-DESIGN.md` → **missing dependency documentation**
- Dependency was removed (`false` or absent) but still has a dedicated section
  in `HIGHLEVEL-DESIGN.md` → **stale dependency section**

---

## Phase 2: Check FUNCTIONALITY.md

Read `docs/FUNCTIONALITY.md`.

For each **new source file** added in this branch:
- If it defines a public class, interface, or service — check whether it has
  an entry in `FUNCTIONALITY.md`
- If absent → **add a minimal placeholder entry** with the class name;
  note the behavioral contract needs filling in by the developer

For each **deleted source file**:
- If it still has an entry in `FUNCTIONALITY.md` → **remove the entry automatically**

---

## Phase 3: Check QUALITY-GUARDRAILS.md

Read `docs/QUALITY-GUARDRAILS.md`.

```bash
# Test files added or deleted
git diff --name-status origin/<default-branch>...HEAD \
  -- '*Test.java' '*Test.groovy' '*Spec.groovy' '*Test.kt' '*_test.go' '*.test.ts' '*test.py'
```

- **New test file** not listed in `QUALITY-GUARDRAILS.md` → **missing test class entry**
- **Deleted test file** still listed → **stale entry**
- New run command introduced → flag for developer to add

---

## Phase 4: Apply updates and report

Apply all changes directly without asking. For each update applied, record the
reason so the developer knows what changed and why.

| Finding | Action | Auto-applies? |
|---|---|---|
| New source file missing from Source File Quick Map | Add entry (class name + inferred purpose from name/package) | ✅ Always |
| Deleted source file still in Source File Quick Map | Remove entry | ✅ Always |
| New test class missing from QUALITY-GUARDRAILS.md | Add entry with class name | ✅ Always |
| Deleted test class still in QUALITY-GUARDRAILS.md | Remove entry | ✅ Always |
| Missing dependency in HIGHLEVEL-DESIGN.md | Add minimal stub section | ✅ Always |
| Stale dependency section in HIGHLEVEL-DESIGN.md | Remove section | ✅ Always |
| New public class missing from FUNCTIONALITY.md | Add placeholder entry, note contract needs filling | ✅ Always |
| Stale entry in FUNCTIONALITY.md | Remove entry | ✅ Always |

After applying, commit all doc changes with a message:

```
harness: sync knowledge docs — <brief reason>
```

---

## Phase 5: Sync report summary

After applying all updates, always present a summary:

```
## 📘 AgentForge Plumb

docs/HIGHLEVEL-DESIGN.md
  Source File Quick Map: ✅ up to date  (or 🔄 Updated: added X, removed Y)
  Dependency sections:   ✅ up to date  (or 🔄 Updated: added <dependency-name> section)

docs/FUNCTIONALITY.md
  ✅ up to date  (or 🔄 Updated: added placeholder for FooService, removed BarService)

docs/QUALITY-GUARDRAILS.md
  ✅ up to date  (or 🔄 Updated: added FooServiceTest)

⚠️ Manual follow-up needed:
  - FooService placeholder in FUNCTIONALITY.md needs contract details filled in
  - New run command detected — add to QUALITY-GUARDRAILS.md manually
```

---

## Constraints

- Never modify source code — this skill only touches knowledge docs
- For FUNCTIONALITY.md: new entries are always placeholders; never fabricate behavioral contracts
- Always include the reason in the commit message so changes are traceable
