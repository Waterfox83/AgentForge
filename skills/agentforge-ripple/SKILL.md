---
name: agentforge-ripple
description: >
  Propagates a new plugin, action, workflow, or library version to all downstream
  consumer repositories. Reads the current version from the developer's local repo,
  confirms it with the developer, finds all consumers, shows proposed changes per
  consumer, and asks whether to push a branch or also open a PR — before doing
  anything. Consumer search is repo-type-aware: looks in the exact files relevant
  to build tool consumers (Gradle, Maven, npm, Go, Rust, Python), GitHub Action tag 
  consumers, and reusable workflow consumers.
triggers:
  - "When user says 'propagate version', 'bump consumers', or 'update in consumer or dependent repos'"
  - "When user says 'propagate snapshot' or 'update snapshot' or 'create branches with snapshot on consumer repos'"
  - "When agentforge-starter agent runs mode=propagate after a release"

---

# Skill: AgentForge Ripple

Finds all downstream consumers of a published artifact and propagates a version
change — confirming every step with the developer before creating anything.

> **Tool preference — GitHub MCP first, `gh` CLI fallback**
> At the start of this skill, check which GitHub tools are available:
> - **MCP configured** (VS Code has a `github` MCP server): use `github_text_search`,
>   `github-pull-request_doSearch`, and `github-pull-request_create_pull_request`
>   wherever they apply. Fall back to `gh` CLI only for operations the MCP does not cover
>   (reading raw file contents, creating git refs, committing blobs).
> - **MCP not configured**: use `gh` CLI exclusively. Run `gh auth status` first; if not
>   logged in with `repo` scope, stop and ask the developer to run `gh auth login`.
>
> Do not try MCP calls and silently swallow errors — if a tool call returns an error,
> immediately fall back to the `gh` equivalent and proceed.

---

## Phase 0: Read Version from Local Repo

Read the current version of the artifact being propagated from the developer's
local workspace. Do NOT ask the developer to type a version — detect it first.

Depending on the repo type, look in:

| Repo type | Where to read version |
|-----------|----------------------|
| `gradle` | `gradle.properties` → `version=` or `VERSION=` |
| `npm` | `package.json` → `"version"` |
| `go` | `go.mod` (module declaration) or latest git tag |
| `rust` | `Cargo.toml` → `version =` |
| `python` | `pyproject.toml` or `setup.py` |
| `gha-action` | `package.json` → `"version"`, or the latest git tag |
| `reusable-workflow` | `package.json` → `"version"`, or the latest git tag |

Present what was found:

> 🔍 **Version detected in local repo:** `2.3.0`
> Artifact: `my-org/my-artifact`
>
> Is this the version you want to propagate, or a different one?

Wait for confirmation. If the developer gives a different version, use that instead.

---

## Phase 1: Find All Consumer Repositories

### 1a. Determine what to search for — by repo type

The search pattern depends on how consumers reference the artifact:

| Source repo type | How consumers reference it | Where to search |
|------------------|----------------------------|-----------------|
| `gradle` | version property in `libs.versions.toml` or inline in `build.gradle` | `gradle/libs.versions.toml`, `build.gradle` |
| `npm` | package name in `package.json` | `package.json` |
| `go` | module path in `go.mod` | `go.mod` |
| `rust` | crate name in `Cargo.toml` | `Cargo.toml` |
| `python` | package name in `requirements.txt` or `pyproject.toml` | `requirements.txt`, `pyproject.toml` |
| `gha-action` | `uses: org/repo@<tag>` at the **step** level in workflow files | `.github/workflows/**/*.yml`, `**/*.yaml` |
| `reusable-workflow` | `uses: org/repo/.github/workflows/<file>.yml@<ref>` at the **job** level in workflow files | `.github/workflows/**/*.yml`, `**/*.yaml` |

### 1b. Search within artifact's org first

**For package/plugin repos, run searches** for both:
1. Version property name (if applicable)
2. Artifact ID or Module Path

Merge and deduplicate results from both searches before proceeding.

**Always check `total_count`** in the search response. If `total_count` exceeds
the number of results returned, paginate until all results are collected — never
present a partial list as complete.

**If GitHub MCP is configured**, use `github_text_search`:
```
github_text_search(query: "<search_pattern> org:<artifact_owner_org>", type: "code")
```

**Fallback — `gh` CLI**:
```bash
gh search code \
  --owner <artifact_owner_org> \
  "<search_pattern>" \
  --json path,repository,url \
  --jq '.[] | {repo: .repository.nameWithOwner, path: .path, url: .url}'
```

Present results and ask if additional orgs should be searched before proceeding.

### 1c. Consolidated consumer list

Once org search is complete, show the full list with current pinned versions
(read in Step 2) and proposed action:

> | # | Repository | File | Current | Action |
> |---|------------|------|---------|--------|
> | 1 | `org/repo-a` | `package.json` | 2.1.0 | → bump needed |
> | 2 | `org/repo-b` | `.github/workflows/ci.yml` | v2.1.0 | → bump needed |
> | 3 | `org/repo-c` | `go.mod` | 2.3.0 | → already current |

---

## Phase 2: Read Current Version in Each Consumer

Read the actual pinned version per consumer based on its repo type using `gh api` or the GitHub MCP.

Skip repos already on `new_version`.

---

## Phase 3: Show Proposed Changes and Confirm

For each consumer that needs a bump, analyse the diff between old and new version
in the artifact repo to identify breaking changes beyond the version number:

```bash
gh api "repos/<artifact_org>/<artifact_repo>/compare/<old_version>...<new_version>" \
  --jq '.files[] | {file: .filename, patch: .patch}' 2>/dev/null
```

Display the full proposed change set to the developer **before creating anything**:

> **Proposed changes for `org/repo-a`:**
> - Version bump: `2.1.0` → `2.3.0` in `package.json`
>
> **Proposed changes for `org/repo-b`:**
> - Action tag bump: `@v2.1.0` → `@v2.3.0` in `.github/workflows/ci.yml:14`
>
> Are you okay with these changes?
> - **yes** → proceed to all consumers
> - **no** → stop
> - **numbers** (e.g. `1, 3`) → apply only to those repos

Wait for confirmation before continuing.

---

## Phase 4: Ask Branch or PR

After the developer approves the changes, ask:

> Would you like to:
> - **branch** — push the branch only (you'll raise the PR yourself)
> - **pr** — push the branch and open a draft PR

Wait for the answer. Only create PRs if the developer explicitly says **pr**.

Branch name format:
```
feature/issue-<ID>-bump-<artifact_name>-<new_version>
```
If no issue ID is provided:
```
feature/bump-<artifact_name>-<new_version>
```

---

## Phase 5: Apply Changes

For each approved consumer:

### 5a. Create branch from default branch HEAD

```bash
DEFAULT_SHA=$(gh api "repos/<org>/<repo>/git/ref/heads/<default-branch>" \
  --jq '.object.sha')
gh api "repos/<org>/<repo>/git/refs" \
  -X POST \
  -F "ref=refs/heads/<branch_name>" \
  -F "sha=$DEFAULT_SHA"
```

### 5b. Apply version bump (repo-type-aware)

Patch the relevant file (`package.json`, `go.mod`, `Cargo.toml`, `libs.versions.toml`, `action.yml`, etc.) using regex or dedicated tools.

Commit with message: `chore: bump <artifact_name> to <new_version>`

### 5c. Apply breaking change fixes (if any)
Commit each fix separately with a descriptive message.

### 5d. Open PR (only if developer chose **pr** in Step 4)

---

## Phase 6: Completion Report

```
## Propagate Complete — <artifact_name> <new_version>

| Consumer | Previous | Branch | PR |
|----------|----------|--------|----|
| org/repo-a | 2.1.0 | feature/bump-...-2.3.0 | ✅ Draft PR opened |
| org/repo-b | v2.1.0 | feature/bump-...-v2.3.0 | 🌿 Branch pushed only |
| org/repo-c | 2.3.0 | — | ⏭️ Already current |
Branches created: N  |  PRs opened: N  |  Skipped (already current): N
```
