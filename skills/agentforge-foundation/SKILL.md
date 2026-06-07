---
name: agentforge-foundation
description: >
  Provisions the full harness scaffold into a target GitHub repository. Reads the
  repo-profile.yml written by agentforge-surveyor and generates: guardrails instructions,
  work-item instructions, implementation skill, AKF knowledge docs, spec-driven-dev
  skill, and harness-metadata.json. Commits all artifacts to a branch and creates a pull request.
  Never overwrites files that already exist — always presents diffs for existing content.
triggers:
  - "When user says 'install harness' or 'scaffold harness'"
  - "When agentforge-starter agent runs mode=onboard after agentforge-surveyor completes"
  - "When repo-profile.yml exists in a repo but harness-metadata.json does not"
---

# Skill: AgentForge Foundation

Generates and commits all harness artifacts into a target repositorysitory based on
the `repo-profile.yml` produced by `agentforge-surveyor`. Opens a PR for human review.

---

## Phase 0: Read Inputs

### 0a. Read `repo-profile.yml`

```bash
gh api "repos/<org>/<repo>/contents/.github/harness/repo-profile.yml" \
  --jq '.content' | base64 -d
```

Parse all fields: `repo_type`, `primary_language`, `build_tool`,
`detected_dependencies`, `harness_skills`.

If `repo-profile.yml` does not exist, stop and tell the user to run `agentforge-surveyor` first.

### 0b. Check which artifacts already exist

```bash
for path in \
  ".github/instructions/harness-guardrails.instructions.md" \
  ".github/instructions/harness-work-item.instructions.md" \
  ".github/skills/implement-work-item.skill.md" \
  ".github/skills/spec-driven-dev.skill.md" \
  "docs/INDEX.md" \
  "docs/HIGHLEVEL-DESIGN.md" \
  "docs/FUNCTIONALITY.md" \
  "docs/QUALITY-GUARDRAILS.md" \
  ".github/copilot-instructions.md" \
  ".github/harness/harness-metadata.json"; do
  result=$(gh api "repos/<org>/<repo>/contents/$path" --silent 2>/dev/null && echo "EXISTS" || echo "MISSING")
  echo "$path: $result"
done
```

Build a presence table and confirm: *"I will create N missing artifacts and skip M
existing ones. Proceed?"*

---

## Phase 1: Set Up Branch

```bash
BRANCH="harness/install-$(date +%Y%m%d)"
DEFAULT_SHA=$(gh api "repos/<org>/<repo>/git/ref/heads/<default-branch>" --jq '.object.sha')

gh api "repos/<org>/<repo>/git/ref/heads/$BRANCH" --silent 2>/dev/null && \
  echo "Reusing existing branch $BRANCH" || \
  gh api "repos/<org>/<repo>/git/refs" -X POST \
    -F "ref=refs/heads/$BRANCH" \
    -F "sha=$DEFAULT_SHA"
```

---

## Phase 2: Generate Guardrails Instructions

Generate `.github/instructions/harness-guardrails.instructions.md`.

Content is driven by `repo-profile.yml` fields:

```markdown
---
applyTo: "**"
---

# Harness Guardrails — <repo>

These rules apply to ALL files in this repository. They enforce enterprise-wide
compliance, security controls, and AgentForge standards.

## §1 Branch and PR Hygiene

- Branch naming: `feature/issue-<ID>[-short-desc]`
  Example: `feature/issue-1430` or `feature/issue-123456-add-retry`
- PR title MUST begin with the GitHub Issue ID:
  ✅ `Issue #1430: Add harness sensor for repo profiling`
  ❌ `Update sensor logic`
- Every PR must have at least one CODEOWNERS approval before merge
- Never push directly to `main`, `master`, `staged`, or any protected branch

## §2 Secrets Policy — MANDATORY

Before every `git add` or commit, run:

```bash
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git
```

- If matches found: STOP — replace with empty placeholders (`password=`), re-scan
- Only stage files when scan is clean
- Secrets committed to git history are permanent and require credential rotation

## §3 File Size and Type Policy

The following file types must NEVER be committed:

```
.jar  .dll  .exe  .war  .zip  .tar.gz  .class
```

No single file may exceed 50 MB. Use a package registry instead.

## §4 Backward Compatibility

- Public method signatures MUST NOT change without a major version bump
- Existing public API contracts MUST NOT be broken
- If a change must break compatibility, add a `BREAKING CHANGE:` note to the PR description

## §5 Anti-Hallucination

Do not assume file paths, class names, method signatures, or dependency versions.
Always read the actual source before proposing changes. Use GitHub search or
direct file reads — never infer from memory.
```

Commit to branch:

```bash
CONTENT=$(echo "<file-content>" | base64 -w0)
gh api "repos/<org>/<repo>/contents/.github/instructions/harness-guardrails.instructions.md" \
  -X PUT \
  -F "message=harness: add guardrails instructions" \
  -F "content=$CONTENT" \
  -F "branch=$BRANCH"
```

---

## Phase 3: Generate Work-Item Instructions

Generate `.github/instructions/harness-work-item.instructions.md`.

This file auto-applies when any developer opens a work item in the repo and routes
them to the right implementation path:

```markdown
---
applyTo: "**"
---

# Harness Work Item Guide — <repo>

## ⚠️ Universal Work Item Workflow (ALL work items follow this)

**Before implementing ANY work item, follow this 4-phase discipline:**

### Phase 1: Show Plan & List Candidates
- Fetch work item details (description, AC, DOD)
- State scope in 2–3 sentences (what changes at runtime, which system boundaries)
- List candidates for deep analysis (Pulse ≤10, hyperlinks ≤5, work items ≤3, PRs ≤3)
- **WAIT for developer approval** before proceeding to Phase 2
- Prompt the user: "Approve this plan? Select items for deep analysis?" 
- Developer can: approve all / select specific items / skip deep analysis

### Phase 2: Fetch Approved Items Only (if approved in Phase 1)
- Fetch ONLY the items developer approved (not automatic)
- Use line-limited reads (anchor lines only, never full files)
- Present findings as contract verification tables or diffs, NOT pastes
- **WAIT for developer confirmation** that fetches are complete before Phase 3
- Prompt the user: "Do not continue to Phase 3 until you confirm fetches are complete"

### Phase 3: Implement (route to spec-driven-dev OR implement-work-item.skill.md)
- For **tech-debt/refactoring** signals → invoke **spec-driven-dev.skill.md**
- For **standard features/bugs** → invoke **implement-work-item.skill.md**
- Both skills will **propose exact file paths + unified diffs** (not narratives) before making changes
- **WAIT for developer approval** before proceeding to apply changes
- Prompt the user:
  > 📝 **Proposed changes** (review diffs above):
  >
  > **Option A:** Auto-apply — I will apply these diffs to the files automatically.
  >
  > **Option B:** Manual — I'll show you the diffs and you apply them yourself (I'll paste the search/replace blocks).
  >
  > Which would you prefer? (A / B)
- Once developer chooses and approves, apply the changes accordingly
- Then ask: "Do not continue to Phase 4 until implementation is reviewed"

### Phase 4: Validate & Update Docs
- Run tests developer approved (ask before running any test command)
- Update docs (HIGHLEVEL-DESIGN.md, FUNCTIONALITY.md, QUALITY-GUARDRAILS.md)
- Verify backward compatibility and secrets scan
- **Gate: PR is ready for review only after all phases complete**

---

## Phase 0: Fetch Work Item

Detect the source system from the work item ID format:

- Format is `Issue #<ID>` or `<ID>` → **GitHub Issues** (`github` MCP)

Read every field completely: description, ALL acceptance criteria verbatim (do not
paraphrase), technical notes, constraints, out-of-scope items, and linked stories.

## Phase 1: Classify the Work Item

Before writing any code, classify the work item type:

| Signals in title or description | Route |
|----------------------------------|-------|
| `tech-debt`, `refactor`, `cleanup`, `migrate`, `upgrade`, `deprecate`, `decommission` | **Spec-Driven Dev (SDD)** — see §SDD below |
| Standard feature, bug fix, or enhancement | **Standard Implementation** — see §IMPL below |

## §SDD — Spec-Driven Dev (tech debt / refactoring)

Invoke `.github/skills/spec-driven-dev.skill.md` for this work item.

The SDD skill generates `docs/specs/issue-<ID>/` with:
- `SPEC.md` — scope, contracts verified, AKF context
- `DESIGN.md` — proposed changes, sequence diagram, backward compat declaration
- `CHECKLIST.md` — pre-filled with real file paths and test commands for this repo

Do not write code until SPEC.md and DESIGN.md have been reviewed.

## §IMPL — Standard Implementation

Invoke `.github/skills/implement-work-item.skill.md` for this work item.

## Phase 2: Branch Setup

```bash
git checkout <default-branch> && git pull
git checkout -b <prefix>/issue-<ID>[-short-desc]
# prefix: feature/ | bugfix/ | hotfix/ | chore/
```

## Phase 3: Knowledge Doc Sync

Whenever you make a code change, sync the relevant knowledge doc with the developer's approval:

| Code change | Doc to update |
|-------------|---------------|
| New class added or removed | `docs/HIGHLEVEL-DESIGN.md` — Source File Quick Map |
| Public method added or signature changed | `docs/FUNCTIONALITY.md` — relevant section |
| New test class or run command | `docs/QUALITY-GUARDRAILS.md` |
| New structural pattern | `docs/HIGHLEVEL-DESIGN.md` — new pattern section |

- **Before starting:** propose the expected doc changes and ask the developer to confirm before writing any code
- **After completing:** present the final doc update as a search/replace block and ask the developer to approve before applying
- Never apply doc changes silently — always get explicit confirmation pre and post implementation
- If no update is needed, state that explicitly so the developer knows it was checked.

## Phase 4: PR Title

PR title must start with the work item ID followed by a short description.

✅ `Issue #1430: Add harness sensor for repo profiling`
✅ `Issue #78901: Fix null pointer in payment processor`
❌ `Update sensor logic`
```

---

## Phase 4: Generate Implement-Work-Item Skill

Generate `.github/skills/implement-work-item.skill.md`.

This is a repo-specific implementation guide. Content varies by `repo_type`.

### Common header (all repo types):

```markdown
# Implement Work Item — <repo>

## Work Item Type Routing

Already handled by `harness-work-item.instructions.md`. This skill covers the
Standard Implementation path for feature and bug work items.

---

## Phase 0: Fetch and Confirm Scope

Fetch the work item from GitHub MCP (if not already done).
State scope in 2–3 sentences — what changes at runtime, which boundaries are crossed.

## Phase 1: Read Before You Write

Before proposing any change, read the actual source files:
- Use GitHub search or direct file reads
- Never assume field names, method signatures, or import paths
- Build a contract verification table (class → file path → fields/methods used)
```

### Repo-type-specific body:

#### For `repo_type: gradle-plugin`

```markdown
## Phase 2: Source File Quick Map

> Load `docs/HIGHLEVEL-DESIGN.md` for the full class map.
> Key entry points discovered during harness onboarding:
>
> | Class | File | Purpose |
> |-------|------|---------|
> | (populated during harness-install from code analysis) |

## Phase 3: Make the Change

TDD sequence:
1. Write a failing test in `src/test/kotlin/` or `src/test/java/`
2. Run: `./gradlew test --tests "<TestClass>"` — confirm red
3. Implement minimum code to turn it green
4. Run: `./gradlew check` — confirm all quality checks pass
5. Refactor, repeat

All dependency versions in `gradle/libs.versions.toml` — never hardcode versions.

## Phase 4: Validate

```bash
./gradlew test                       # unit tests
./gradlew check                      # build + quality (detekt, ktlint)
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git  # secret scan
```

## Phase 5: Update Knowledge Docs

Did this change add, remove, or modify a class, method, or test?

| Change type | Doc to update |
|-------------|---------------|
| New class | `docs/HIGHLEVEL-DESIGN.md` Source File Quick Map |
| Behavior changed | `docs/BEHAVIORAL-CONTEXT-*.md` |
| New test | `docs/QUALITY-GUARDRAILS.md` |
| Structural pattern changed | `docs/HIGHLEVEL-DESIGN.md` |
```

#### For `repo_type: gha-action` or `reusable-workflow`

```markdown
## Phase 2: Action Contract

Read `action.yml` (or the workflow file) completely before proposing changes.
Note all `inputs`, `outputs`, and `runs` fields — never assume they exist.

## Phase 3: Test with nektos/act

```bash
# Provision act if not present: brew install act
act push -j <job-name> --eventpath .github/test-events/push.json
```

Use the `nektos-act-testing` skill for full test authoring patterns.

## Phase 4: Validate

```bash
act push -j <job-name>
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git
```
```

---

## Phase 5: Copy Spec-Driven-Dev Skill

Fetch the `agentforge-blueprint` skill from the `agentforge` plugin in
<plugin-source-repository> and commit it verbatim to the target repository:

```bash
SDD_CONTENT=$(gh api \
  "repos/<plugin-source-repository>/contents/skills/agentforge-blueprint/SKILL.md" \
  --jq '.content' | base64 -d)

ENCODED=$(echo "$SDD_CONTENT" | base64 -w0)
gh api "repos/<org>/<repo>/contents/.github/skills/spec-driven-dev.skill.md" \
  -X PUT \
  -F "message=harness: add spec-driven-dev skill" \
  -F "content=$ENCODED" \
  -F "branch=$BRANCH"
```

---

## Phase 6: Generate AKF Skeleton

Generate minimal AKF artifacts so the harness instructions can reference them:

### `docs/HIGHLEVEL-DESIGN.md`

Scaffolded from code analysis in Step 7a below.

### `docs/INDEX.md`

Routing table linking to all generated docs — populate after Steps 7a–7c:

```markdown
# <repo-name> — Knowledge Index

| Document | Purpose | When to load |
|----------|---------|-------------|
| [HIGHLEVEL-DESIGN.md](HIGHLEVEL-DESIGN.md) | Source file map, structural patterns | Before any code change |
| [FUNCTIONALITY.md](FUNCTIONALITY.md) | Existing feature contracts and runtime behavior | Before changing existing behavior |
| [QUALITY-GUARDRAILS.md](QUALITY-GUARDRAILS.md) | Test patterns, setup, and run commands | Before writing or modifying tests |
```

### `docs/FUNCTIONALITY.md`

Documents the existing runtime behavior and feature contracts of the repo.
Scaffolded from code analysis in Step 7b below.

### `docs/QUALITY-GUARDRAILS.md`

Documents how tests are structured, how to run them, and key patterns in use.
Scaffolded from test file analysis in Step 7c below.

---

## Phase 7: Code Analysis

### 7a. Architecture Overview — Source File Quick Map

Populate `docs/HIGHLEVEL-DESIGN.md` by scanning source files:

```bash
gh api "repos/<org>/<repo>/git/trees/<branch>?recursive=1" \
  --jq '.tree[].path | select(test("src/main.*\\.(kt|java|py|ts|js)$"))' | head -50
```

For each key class, read its package declaration and class purpose (first comment/javadoc).
Build the Source File Quick Map:

```markdown
## Source File Quick Map

| Class | File path | Purpose |
|-------|-----------|---------|
| `<ClassName>` | `src/main/kotlin/.../<ClassName>.kt` | <inferred from class body> |
```

Include only the top 10–15 most central classes (those referenced by multiple others).

### 7b. Behavioral Context — Feature Contracts

Populate `docs/FUNCTIONALITY.md` by reading the main entry points and
public API surface of the repo:

```bash
gh api "repos/<org>/<repo>/git/trees/<branch>?recursive=1" \
  --jq '.tree[].path | select(test("src/main.*\\.(kt|java|py|ts|js)$"))' | while read f; do
  gh api "repos/<org>/<repo>/contents/$f" --jq '.content' | base64 -d | \
    grep -E "^(public |export |class |interface |fun |def |function )" | head -5
done 2>/dev/null | head -80
```

For each significant public contract found, document:

```markdown
# Behavioral Context — <repo-name>

## <Feature or Component Name>

**What it does at runtime:** <1–2 sentence description>
**Entry point:** `<ClassName>.<methodName>()` in `<file path>`
**Inputs:** <key parameters or triggers>
**Outputs / side effects:** <what it produces or changes>
**Known constraints:** <any invariants, ordering requirements, or things that must not change>
```

Only document what is observable from the code — do not invent behavior.

### 7c. Test Patterns — Setup and Run Commands

Populate `docs/QUALITY-GUARDRAILS.md` by reading the test files:

```bash
gh api "repos/<org>/<repo>/git/trees/<branch>?recursive=1" \
  --jq '.tree[].path | select(test("src/test.*\\.(kt|java|py|ts|js)$|__tests__|spec"))' | head -30
```

Document the test setup and patterns found:

```markdown
# Test Patterns and Setup — <repo-name>

## How to Run Tests

| Test type | Command |
|-----------|---------|
| Unit tests | `<exact command from build file>` |
| Integration tests | `<exact command>` |
| Single test class | `<exact command with class filter>` |

## Test Framework and Conventions

- **Framework:** <JUnit 5 / Jest / pytest / NektosAct / ...>
- **Test file location:** `<path pattern>`
- **Naming convention:** <how test classes/files are named>
- **Mock/fixture pattern:** <how mocks and fixtures are structured in this repo>

## Key Test Patterns Observed

| Pattern name | Where used | What it tests |
|-------------|-----------|---------------|
| `<pattern>` | `<test file path>` | `<what it covers>` |
```

Base the content entirely on what is actually observed in the test files — do not
generate generic placeholder patterns.

---

## Phase 8: Update `.github/copilot-instructions.md`

If the file already exists, append the harness reference section — never replace existing content:

```markdown

---

## ⚠️ FIRST ACTION — MANDATORY (before answering ANY user message)

**Run the harness version check below immediately at the start of every new conversation in this repo — before doing anything else, including answering the user's first question.**

---

## AgentForge

This repository is enrolled in AgentForge.

- Guardrails: `.github/instructions/harness-guardrails.instructions.md` (auto-applied)
- Work item guide: `.github/instructions/harness-work-item.instructions.md` (auto-applied)
- Implementation skill: `.github/skills/implement-work-item.skill.md`
- Spec-driven dev (tech debt): `.github/skills/spec-driven-dev.skill.md`
- AKF knowledge docs: `docs/`

### ⚠️ Harness version check (MANDATORY — run on first interaction each session)

At the start of your first response in any conversation in this repo, run all
three steps below, then decide whether to surface anything to the developer.

**Step A — Plugin version check:**
1. Read `installed_at` from `.github/harness/harness-metadata.json` locally
2. Fetch the current plugin version from wap — **one API call**:
   ```bash
   gh api "repos/<plugin-source-repository>/contents/plugins/agentforge/.github/plugin/plugin.json" \
     --jq '.content' | base64 -d | jq -r '.version'
   ```
3. If identical → no drift.
4. If different → record `VERSION_DRIFT = true` and note the version change.

**Step B — Repo profile drift check** (only run when triggered — see trigger conditions below):
4. Read `.github/harness/repo-profile.yml` locally — keep it in memory as `stored_profile`
5. Re-apply the same detection logic as `agentforge-surveyor`, but using **local file checks** since
   the repo is already open in the workspace — no `gh api` calls needed:
   ```bash
   # Build tool — first match wins
   ls build.gradle.kts build.gradle pom.xml package.json go.mod pyproject.toml Cargo.toml 2>/dev/null | head -1

   # Repo type — check root signals
   ls action.yml action.yaml 2>/dev/null           # gha-action
   grep -rl "workflow_call" .github/workflows/ 2>/dev/null | head -1   # reusable-workflow
   grep -rl "gradlePlugin" --include="*.gradle*" . 2>/dev/null | head -1  # gradle-plugin

   # Primary language — count source files by extension
   find . -not -path '*/.git/*' \( -name "*.java" -o -name "*.kt" -o -name "*.groovy" \
     -o -name "*.ts" -o -name "*.js" -o -name "*.py" -o -name "*.go" \) \
     | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -1
   ```
   Produce a `fresh_profile` from the results.
6. Diff `fresh_profile` against `stored_profile` field by field.
   Record: `PROFILE_DRIFT = true` if any field differs; note each change as `stored=<old> → detected=<new>`

**Step B trigger conditions** — only run Step B when at least one of these is true:
- Developer's message mentions a structural change: build tool migration, added `action.yml`, new workflow, etc.
- The work item being implemented references build system, CI, or repo type changes
- Developer explicitly asks: "re-profile", "check my profile", or "update harness"
- `last_profiled_at` in `harness-metadata.json` is older than 30 days (safety net)
- Otherwise: skip Step B entirely — no file checks, no output

**Step C — Report and ask permission:**
7. If `VERSION_DRIFT = false` AND `PROFILE_DRIFT = false` → proceed silently, no message shown
8. If either is true — **before answering the user's question** — show:

   > ⚠️ **Harness maintenance needed**
   >
   > **[If VERSION_DRIFT]** Plugin version: installed `<installed_at>` → latest `<current_version>`.
   >
   > **[If PROFILE_DRIFT]** Repo profile drift: the following stored fields appear stale:
   > `<field>: stored=<old-value> → detected=<new-value>`
   >
   > To apply updates I will:
   > - Commit to branch: **`<branch-name>`** (see branch rules below — never directly to main/master)
   > - Files that would change: `<list of files>`
   >
   > Run *"update my harness"* to apply, or *"skip"* to continue without updating.

9. **Branch selection** (applies whenever committing any harness-driven change):
   - Current branch is a work item branch (`feature/issue-*`, etc.): commit there
   - On `main`, `master`, or the repo default branch: create `harness/update-<YYYY-MM-DD>`
   - No prior harness install found (first onboarding): use `onboarding/harness`
   - ❌ **Never commit harness changes directly to `main` or `master`**

10. If user says **skip** (or any dismissal) — proceed with the original request immediately; do not check again this session
11. If user says **update my harness**:
    - Apply all changes to the selected branch
    - Commit with message: `harness: update plugin to <new_version>` (version) or `harness: refresh repo-profile fields <list>` (profile)
    - Push the branch and report exactly what changed and why

### Doc auto-update rule (always active)

Whenever you write, rename, or delete a source file as part of
an implementation:
- **Before starting:** propose the expected `docs/HIGHLEVEL-DESIGN.md` Source File Quick Map changes and ask the developer to confirm before writing any code
- **After completing:** present the final doc update as a search/replace block and ask the developer to approve before applying
- Never apply doc changes silently — always get explicit confirmation pre and post implementation
```

If the file does not exist, create it with only the harness section above.

---

## Phase 9: Write `harness-metadata.json`

Fetch blob SHAs for all skill files from <plugin-source-repository> in a single API call,
then filter to just the paths in `skill_source_paths`:

```bash
gh api "repos/<plugin-source-repository>/git/trees/main?recursive=1" \
  --jq '.tree[] | select(.path | test("^skills/")) | {path: .path, sha: .sha}'
```

Record the SHA for each path in `skill_source_paths` as the `skill_blob_shas` map.
These are the baseline SHAs `harness-update` uses to detect drift.

```json
{
  "installed_at": "<ISO-8601 date>",
  "updated_at": "<ISO-8601 date — same as installed_at on first install>",
  "installed_by": "agentforge-starter",
  "updated_by": "agentforge-starter",
  "repo_type": "<value from repo-profile.yml>",
  "last_profiled_at": "<ISO-8601 date — set on install, updated each time profile drift check runs>",
  "installed_at": "<version from plugins/agentforge/.github/plugin/plugin.json at install time>",
  "skill_source_paths": [
    "skills/agentforge-lighthouse/SKILL.md",
    "skills/agentforge-scaffold/SKILL.md",
    "skills/agentforge-sentinel/SKILL.md",
    "skills/agentforge-foundation/SKILL.md",
    "skills/agentforge-blueprint/SKILL.md"
  ],
  "skill_blob_shas": {
    "skills/agentforge-lighthouse/SKILL.md": "<git blob sha at install time>",
    "skills/agentforge-scaffold/SKILL.md": "<git blob sha at install time>",
    "skills/agentforge-sentinel/SKILL.md": "<git blob sha at install time>",
    "skills/agentforge-foundation/SKILL.md": "<git blob sha at install time>",
    "skills/agentforge-blueprint/SKILL.md": "<git blob sha at install time>"
  }
}
```

---

## Phase 10: Present Artifacts for Review

Before opening the PR, present all generated knowledge docs to the developer
for review and enhancement. These docs are the foundation of Copilot's context
for this repo — inaccurate or thin content here will reduce AI quality from day one.

Show each doc with its content and a targeted prompt:

---

### `docs/HIGHLEVEL-DESIGN.md`

Display the generated content and ask:

> *"This is the generated architecture overview. The Source File Quick Map and
> component table were inferred from the repo structure. Please review:*
> - *Are the layers and component names accurate?*
> - *Are there key classes missing from the Source File Quick Map?*
> - *Is the structural pattern section correct?*
>
> *I can update any section now before the PR is raised."*

---

### `docs/FUNCTIONALITY.md`

Display the generated content and ask:

> *"This behavioral context doc describes how the feature works at runtime.
> It was inferred from code — it may be missing constraints, edge cases, or
> integration rules that aren't visible from the source alone.*
>
> *Would you like to add or correct anything? This is the doc Copilot will
> rely on when implementing future work items for this repo."*

---

### `docs/QUALITY-GUARDRAILS.md`

Display the generated content and ask:

> *"This doc captures test patterns and setup conventions. Please verify:*
> - *Are the test commands correct?*
> - *Are there fixture or mock conventions not captured here?*
> - *Any known flaky tests or environment requirements to document?*
>
> *I can update before raising the PR."*

---

### `docs/INDEX.md`

Display the generated content and ask:

> *"The INDEX.md is the routing table Copilot uses to load the right context
> for each task. Does the class map and routing table look complete?"*

---

After the developer is satisfied with all docs, ask:

> *"All docs reviewed. Shall I open the PR now?"*

Only proceed to Step 11 when the developer confirms.

---

## Phase 11: Open Pull Request

```bash
gh pr create \
  --repo "<org>/<repo>" \
  --head "$BRANCH" \
  --base "<default-branch>" \
  --title "harness: install AgentForge scaffold" \
  --body "$(cat <<'EOF'
## AgentForge — Provision

This PR installs the AgentForge scaffold, enabling fully
agent-assisted development from day one.

### Artifacts created

| Artifact | Path |
|----------|------|
| Guardrails | `.github/instructions/harness-guardrails.instructions.md` |
| Work item guide | `.github/instructions/harness-work-item.instructions.md` |
| Implementation skill | `.github/skills/implement-work-item.skill.md` |
| Spec-driven dev skill | `.github/skills/spec-driven-dev.skill.md` |
| Architecture overview | `docs/HIGHLEVEL-DESIGN.md` |
| Behavioral context | `docs/FUNCTIONALITY.md` |
| Test patterns | `docs/QUALITY-GUARDRAILS.md` |
| Index | `docs/INDEX.md` |
| Harness profile | `.github/harness/repo-profile.yml` |
| Harness meta | `.github/harness/harness-metadata.json` |

### Developer quick start

After merging:
1. Pull the branch and open VS Code — instructions auto-apply
2. Start any work item: provide the GitHub Issue ID and the harness routes you automatically
3. Tech debt items → Spec-Driven Dev (SPEC.md, DESIGN.md, CHECKLIST.md generated first)
4. Feature/bug items → `implement-work-item.skill.md` with repo-specific commands

Generated by `agentforge-starter`.
EOF
)"
```

---

## Phase 12: Completion Report

```
## Harness Provision Complete — <org>/<repo>

| Artifact | Status |
|----------|--------|
| harness-guardrails.instructions.md | ✅ Created |
| harness-work-item.instructions.md | ✅ Created |
| implement-work-item.skill.md | ✅ Created |
| spec-driven-dev.skill.md | ✅ Copied from <plugin-source-repository> |
| HIGHLEVEL-DESIGN.md | ✅ Scaffolded from code analysis |
| INDEX.md | ✅ Created |
| copilot-instructions.md | ✅ Updated |
| harness-metadata.json | ✅ Written |
| PR | ✅ <pr-url> |
```
