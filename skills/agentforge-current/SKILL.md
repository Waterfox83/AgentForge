---
name: agentforge-current
description: >
  Incrementally updates harness artifacts in a repository that has already been onboarded.
  Compares the skill blob SHAs stored in harness-metadata.json against the current
  <plugin-source-repository> skills, determines exactly which harness artifacts are outdated,
  and applies only those targeted updates — never touching artifacts that are
  already in sync with the current plugin version.
triggers:
  - "When user says 'update my harness'"
  - "When agentforge-current agent runs mode=update"
  - "When session-start version check detects skill blob SHA drift and user confirms"
---

# Skill: AgentForge Current

Applies targeted updates to harness artifacts in an already-onboarded repository
when source skills in <plugin-source-repository> have changed since last install.

---

## When to use

- Developer says `"update my harness"` — prompted by session-start version check or manually
- `agentforge-current` runs `mode=update`

Do **not** use for first-time onboarding — use `agentforge-foundation` for that.
If `harness-metadata.json` does not exist in the target repository, stop and tell the
user to run `"Provision harness for this repo"` first.

---

## Skill → Artifact Map

Skills fall into two categories. This distinction drives what `agentforge-current` does
when a skill is added, removed, or changed.

### Artifact-generating skills — install files into the target repository

| Source skill in wap | Harness artifact in target repository |
|---|---|
| `skills/agentforge-foundation/SKILL.md` | `.github/copilot-instructions.md` (harness section only) |
| `skills/agentforge-lighthouse/SKILL.md` | `.github/instructions/harness-guardrails.instructions.md` |
| `skills/agentforge-scaffold/SKILL.md` | `.github/instructions/harness-work-item.instructions.md` |
| `skills/agentforge-sentinel/SKILL.md` | (Operational — no artifact) |
| `skills/agentforge-blueprint/SKILL.md` | `.github/skills/spec-driven-dev.skill.md` |

### Operational skills — used during work, install nothing into the repo

`agentforge-surveyor`, `agentforge-sentinel`, `agentforge-ripple`, `agentforge-current`

---

### What to do per drift type

| Drift | Artifact-generating | Operational |
|---|---|---|
| **New** (in plugin + relevant to repo, not in `skill_source_paths`) | Generate + install the artifact | Update `skill_source_paths` + `skill_blob_shas` in metadata only |
| **Removed** (in `skill_source_paths`, no longer in plugin) | Flag artifact as "no longer managed by harness" — ask developer to remove manually | Remove from `skill_source_paths` + `skill_blob_shas` in metadata |
| **Changed** (blob SHA differs) | Refresh the existing artifact | Update `skill_blob_shas` in metadata only |

---

## Phase 0: Gather Input

Determine the target repositorysitory and branch:

- `repo` — `org/repo` (from user request or current workspace)
- `branch` — current work item branch if on one; otherwise create `harness/update-<YYYY-MM-DD>`

When invoked from `agentforge-scaffold` Step 4, the following inputs are also provided:

| Input | Description |
|---|---|
| `repo_type` | From `repo-profile.yml` — the type of the target repository |
| `harness_skills` | From `repo-profile.yml` — skills relevant to this repo type |
| `plugin_skills` | From current wap `plugin.json` — full skill catalog |
| `current_plugin_version` | From current wap `plugin.json` — version string |

If these inputs are not provided (manual invocation), they are fetched in Step 1b.

---

## Phase 1: Detect Stale Artifacts

### 1a. Read harness-metadata.json

```bash
gh api "repos/<org>/<repo>/contents/.github/harness/harness-metadata.json" \
  --jq '.content' | base64 -d
```

Extract `skill_source_paths`, `skill_blob_shas`, and `repo_type` from the stored metadata.

If `harness-metadata.json` does not exist — stop and tell the user to run
`"Provision harness for this repo"` first.

### 1b. Resolve inputs and version fast-exit

If invoked from `agentforge-scaffold` Step 4, `repo_type`, `harness_skills`,
`plugin_skills`, and `current_plugin_version` are already provided — skip the fetch
below and go directly to the version fast-exit check.

If invoked manually, fetch now:

```bash
# repo_type and harness_skills — from local repo-profile.yml
cat .github/harness/repo-profile.yml | grep -A20 'harness_skills:'

# current plugin version and skills from wap
gh api "repos/<plugin-source-repository>/contents/plugins/agentforge/.github/plugin/plugin.json" \
  --jq '.content' | base64 -d | jq '{version: .version, skills: .skills}'
```

**Version fast-exit:** compare `current_plugin_version` against `installed_at`
from `harness-metadata.json`.

- If **identical** → the plugin has not changed since install. Report:
  > ✅ Harness is already up to date (`<version>`). No action needed.

  Stop here.

- If **different** → notify the developer before proceeding:
  > 🔍 **Plugin version changed** (`<installed>` → `<current>`). Identifying which
  > skills changed — this involves several GitHub API calls and may take a moment.
  > Proceed? (yes / skip)

  If the developer says **skip** — stop here, make no changes.
  If **yes** — proceed to Step 1c.

### 1c. Determine relevant skill scope

Using the three inputs (`repo_type`, `harness_skills`, `plugin_skills`):

1. **Relevant skills** = intersection of `harness_skills` and `plugin_skills`
   — these are the skills the plugin ships that actually apply to this repo type

2. **Newly applicable** = skills in `plugin_skills` ∩ `harness_skills` but absent from
   `skill_source_paths` in metadata — new skills added to the plugin since install

3. **Removed** = skills in `skill_source_paths` no longer present in `plugin_skills`
   — skills dropped from the plugin

4. **Changed** = for each skill in the relevant set that exists in both old and new
   plugin, fetch its current blob SHA from wap and compare against `skill_blob_shas`

```bash
# Fetch current blob SHAs for all wap skill files (one API call)
gh api "repos/<plugin-source-repository>/git/trees/main?recursive=1" \
  --jq '.tree[] | select(.path | test("^skills/")) | {path: .path, sha: .sha}'
```

### 1d. Map to artifacts and present update plan

Using the Skill → Artifact Map, determine which harness artifacts need updating.

Present to the user:

```
## Harness Update Plan — <org>/<repo>  (repo_type: <repo_type>)

| Skill | Status | Artifact | Action |
|---|---|---|---|
| agentforge-scaffold | 🔄 Changed | harness-work-item.instructions.md | Update |
| agentforge-sentinel | 🆕 New | (Operational — no artifact) | Provision |
| agentforge-lighthouse | ✅ Unchanged | harness-guardrails.instructions.md | Skip |
```

Prompt the user: *"Proceed with updating N artifact(s)? (yes / skip)"*

---

## Phase 2: Read Existing Artifacts

For each artifact marked for update, read the current version from the target repository:

```bash
gh api "repos/<org>/<repo>/contents/.github/copilot-instructions.md" \
  --jq '.content' | base64 -d

gh api "repos/<org>/<repo>/contents/.github/instructions/harness-guardrails.instructions.md" \
  --jq '.content' | base64 -d

gh api "repos/<org>/<repo>/contents/.github/instructions/harness-work-item.instructions.md" \
  --jq '.content' | base64 -d

gh api "repos/<org>/<repo>/contents/.github/skills/implement-work-item.skill.md" \
  --jq '.content' | base64 -d

gh api "repos/<org>/<repo>/contents/.github/skills/spec-driven-dev.skill.md" \
  --jq '.content' | base64 -d
```

Read each file **completely** before proposing any changes.

---

## Phase 3: Compute Targeted Diffs

For each stale artifact, compare the installed content against what the updated
source skill would generate. Produce a **search/replace block** for each change —
never a full file replacement unless the file is entirely harness-managed.

### copilot-instructions.md

The harness section is bounded between `## AgentForge` and the next
top-level `#` heading (or end of file). Compare **only this section** against the
current `agentforge-foundation` template. Preserve all non-harness content unchanged.

### harness-guardrails.instructions.md

Entirely harness-managed. Compare against the current `agentforge-lighthouse` skill
template. Full replacement is acceptable if significant sections changed.

### harness-work-item.instructions.md

Entirely harness-managed. Compare against the current `agentforge-scaffold` skill
template. Full replacement is acceptable if significant sections changed.

### implement-work-item.skill.md

**Repo-specific** — generated by `agentforge-template` for this repo's
tech stack. Do NOT replace with a generic template.

1. Read the current file
2. Read the current `agentforge-template` skill template
3. Identify only structural sections that changed (new mandatory sections, removed sections)
4. Apply those as search/replace blocks, preserving all repo-specific content

### spec-driven-dev.skill.md

Largely generic. Compare against the current `agentforge-blueprint` skill.
Full replacement is acceptable.

### 3b. Knowledge doc refresh on dependency change

If the update was triggered by a version mismatch detected in `agentforge-scaffold` Step 4,
and the profile currency check found that `detected_dependencies` changed:

1. Read the current `docs/HIGHLEVEL-DESIGN.md` from the target repository
2. For each **new** entry in `detected_dependencies` (vs the old profile value):
   - Add a matching entry under `detected_dependencies` in the Source File Quick Map
     section, noting the dependency and typical integration points
   - Add a row to the `harness_skills` table if a new skill is now applicable
3. For each **removed** entry in `detected_dependencies`:
   - Remove or mark stale the corresponding entries in HIGHLEVEL-DESIGN.md
4. Update `repo-profile.yml` to reflect the new `detected_dependencies` and
   `harness_skills` values and bump `last_profiled_at` to today's date

Present all proposed doc changes as search/replace blocks — never full-file dumps.

---

## Phase 4: Apply Updates

Create or reuse the update branch:

```bash
UPDATE_BRANCH="harness/update-$(date +%Y%m%d)"
DEFAULT_SHA=$(gh api "repos/<org>/<repo>/git/ref/heads/<default-branch>" --jq '.object.sha')

gh api "repos/<org>/<repo>/git/refs" \
  -X POST \
  -F "ref=refs/heads/${UPDATE_BRANCH}" \
  -F "sha=${DEFAULT_SHA}" 2>/dev/null || echo "Branch already exists, reusing"
```

For each file, commit the update:

```bash
FILE_SHA=$(gh api "repos/<org>/<repo>/contents/<path>" --jq '.sha')
UPDATED=$(base64 -w0 <<< "<updated content>")

gh api "repos/<org>/<repo>/contents/<path>" \
  -X PUT \
  -F "message=harness: update <artifact-name>" \
  -F "content=${UPDATED}" \
  -F "sha=${FILE_SHA}" \
  -F "branch=${UPDATE_BRANCH}"
```

### Update harness-metadata.json

After all artifact updates, refresh `skill_blob_shas` with the new blob SHAs
fetched in Step 1b, update `installed_at` with the current
plugin.json version fetched from wap, set `updated_at` to today's ISO-8601
date, and set `updated_by` to the trigger source:

| How this run was triggered | `updated_by` value |
|---|---|
| Developer said `"update my harness"` in VS Code chat | `copilot-chat` |
| `agentforge-current` agent ran `mode=update` | `agentforge-current` |
| GitHub Actions workflow | `harness-auto-update.yml` |

Write back the updated `harness-metadata.json`:

```bash
FILE_SHA=$(gh api "repos/<org>/<repo>/contents/.github/harness/harness-metadata.json" --jq '.sha')
UPDATED_META=$(base64 -w0 <<< "<updated json>")

gh api "repos/<org>/<repo>/contents/.github/harness/harness-metadata.json" \
  -X PUT \
  -F "message=harness: refresh skill_blob_shas after update" \
  -F "content=${UPDATED_META}" \
  -F "sha=${FILE_SHA}" \
  -F "branch=${UPDATE_BRANCH}"
```

---

## Phase 5: Open Pull Request

```bash
gh pr create \
  --repo "<org>/<repo>" \
  --head "${UPDATE_BRANCH}" \
  --base "<default-branch>" \
  --title "harness: update artifacts — $(date +%Y-%m-%d)" \
  --body "## Harness Update

Updated harness artifacts to match the latest AgentForge skills.

### Artifacts updated
<!-- list from Step 1c -->

### Artifacts skipped (unchanged)
<!-- list from Step 1c -->

### Source skills that changed
<!-- list of stale skill paths from Step 1b -->"
```

---

## Constraints

- Only modify artifacts listed in the update plan confirmed in Step 1c
- For `implement-work-item.skill.md`: never replace repo-specific content wholesale
- Always update `harness-metadata.json` at the end so the next run starts from the right baseline
- Never commit directly to `main` or `master`
