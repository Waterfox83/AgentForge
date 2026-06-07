---
name: agentforge-surveyor
description: >
  Profiles any generic GitHub repository: detects its type (web-app,
  api-python, api-go, gha-action, etc.), primary language, build tool,
  and declared dependencies. Writes a repo-profile.yml that
  drives all subsequent agentforge-foundation decisions. Invoked by the agentforge-starter
  agent during onboarding and re-invoked on incremental updates.
triggers:
  - "When user asks to onboard a repo into AgentForge"
  - "When agentforge-starter agent runs mode=onboard or mode=re-profile"
  - "When user says 'profile this repo' or 'detect repo type'"
---

# Skill: AgentForge Surveyor

Profiles a target GitHub repository and emits a `repo-profile.yml` that drives all
downstream harness decisions. Run this skill before `agentforge-foundation`.

> **Local-first rule:** Onboarding is always performed from within the target repository's
> local workspace (VS Code, Copilot coding agent checkout, etc.). Use local file
> system commands throughout — `ls`, `cat`, `find`, `grep`. Only fall back to
> `gh api` for GitHub-hosted metadata that has no local equivalent: repo topics,
> custom properties, and the organisation/repo name itself.

---

## Phase 0: Confirm Working Directory

Confirm you are inside the target repository's local workspace:

```bash
# Resolve org/repo from the remote — no API call needed
git remote get-url origin
git rev-parse --abbrev-ref HEAD
```

Use the remote URL to derive `org/repo` for display purposes only. All subsequent
steps use local file system commands.

---

## Phase 1: Read Root-Level Orientation Files

```bash
# README and root file listing
cat README.md 2>/dev/null | head -80
ls
```

Extract the 1–2 sentence project purpose from the README.

---

## Phase 2: Run Type Detection Probes

Test each probe in order. The **first match wins** — stop as soon as a type is confirmed.

### Probe 1 — GitHub Action (`gha-action`)

```bash
# Definitive signal — action manifest at repo root
ls action.yml action.yaml 2>/dev/null && echo "MATCH" || true
# Name pattern fallback — repo name contains 'action' or 'actions'
basename "$PWD" | grep -qiE "actions?" && echo "MATCH"
```

Signal: `action.yml` or `action.yaml` exists at repo root, OR repo name contains `action` or `actions` anywhere.

### Probe 2 — Reusable Workflow (`reusable-workflow`)

```bash
# Definitive signal — workflow_call trigger in any workflow file
grep -rl "workflow_call" .github/workflows/ 2>/dev/null | head -1 | grep -q "." && echo "MATCH"
# Name pattern fallback — repo name contains 'workflow' or 'workflows'
basename "$PWD" | grep -qiE "workflows?" && echo "MATCH"
```

Signal: any workflow file contains `on: workflow_call`, OR repo name contains `workflow` or `workflows` anywhere.

### Probe 3 — Web Application (`web-app`)

```bash
# Check package.json for React, Vue, or Next.js
grep -Ei "react|vue|next" package.json 2>/dev/null && echo "MATCH"
```

Signal: `package.json` contains `react`, `vue`, or `next`.

### Probe 4 — Python API (`api-python`)

```bash
# Check pyproject.toml or requirements.txt for FastAPI or Flask
ls pyproject.toml 2>/dev/null && echo "MATCH"
grep -Ei "fastapi|flask" requirements.txt 2>/dev/null && echo "MATCH"
```

Signal: `pyproject.toml` exists, OR `requirements.txt` contains `fastapi` or `flask`.

### Probe 5 — Go API (`api-go`)

```bash
# Check for go.mod
ls go.mod 2>/dev/null && echo "MATCH"
```

Signal: `go.mod` exists at the repo root.

### Probe 6 — Gradle Plugin (`gradle-plugin`)

```bash
# Definitive signal — gradlePlugin DSL block
grep -rl "gradlePlugin\s*{" --include="*.gradle" --include="*.gradle.kts" . 2>/dev/null | head -1 | grep -q "." && echo "MATCH"
# Name pattern fallback
basename "$PWD" | grep -qiE "gradle.*(plugin|convention)" && echo "MATCH"
```

### Probe 7 — Docker (`docker`)

```bash
# Check for Dockerfile
ls Dockerfile 2>/dev/null && echo "MATCH"
```

Signal: `Dockerfile` exists at the repo root.

### Probe 8 — Unknown (`unknown`)

Default if no probe matched.

---

## Phase 3: Detect Primary Language and Build Tool

```bash
# Primary language — count source files by extension (git-tracked files only)
git ls-files | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -5

# Build tool — check root files, first match wins
for f in build.gradle.kts build.gradle pom.xml package.json go.mod pyproject.toml requirements.txt Cargo.toml Makefile; do
  ls "$f" 2>/dev/null && echo "build_tool_file=$f" && break
done
```

Map to `build_tool`:

| File present | `build_tool` value |
|---|---|
| `build.gradle.kts` or `build.gradle` | `gradle` |
| `pom.xml` | `maven` |
| `package.json` | `npm` |
| `go.mod` | `go` |
| `pyproject.toml` or `setup.py` | `python` |
| `requirements.txt` | `pip` |
| `Cargo.toml` | `cargo` |

---

## Phase 4: Dependency Scan

Scan varies by the `repo_type` detected in Step 2. Read the files most relevant
to that repo type — do not stop at a surface-level build file scan.

### For `web-app` repos

```bash
cat package.json 2>/dev/null
```

Look for:
| Signal | Key | Detection pattern |
|--------|-----|-------------------|
| Express | `express` | `express` in `package.json` |
| Mongoose | `mongoose` | `mongoose` in `package.json` |
| React | `react` | `react` in `package.json` |
| TypeScript | `typescript` | `typescript` in `package.json` |

### For `api-python` repos

```bash
cat pyproject.toml 2>/dev/null || cat requirements.txt 2>/dev/null
```

Look for:
| Signal | Key | Detection pattern |
|--------|-----|-------------------|
| Requests | `requests` | `requests` in dependencies |
| Pandas | `pandas` | `pandas` in dependencies |
| FastAPI | `fastapi` | `fastapi` in dependencies |
| Flask | `flask` | `flask` in dependencies |

### For `api-go` repos

```bash
cat go.mod 2>/dev/null
```

Look for:
| Signal | Key | Detection pattern |
|--------|-----|-------------------|
| Gin | `gin` | `github.com/gin-gonic/gin` |
| Gorm | `gorm` | `gorm.io/gorm` |

### For `gha-action` repos

```bash
# Action manifest — definitive contract
cat action.yml 2>/dev/null || cat action.yaml 2>/dev/null

# JS action specifics
cat package.json 2>/dev/null
ls dist/ 2>/dev/null && echo "dist_present=true"
```

Look for:
| Signal | Key | Detection pattern |
|--------|-----|-------------------|
| JS / Node action | `node_action` | `runs.using: node20` in `action.yml` |
| TypeScript | `typescript` | `tsconfig.json` present or `typescript` in `package.json` |

### Any repo type — additional signals

Beyond the type-specific scan above, look for any dependency that implies a
complex integration. Record it with a descriptive key
(e.g., `redis: true`). Only add entries for things actually found.

---

## Phase 5: Derive `harness_skills` List

Map the detected `repo_type` and `detected_dependencies` to a `harness_skills` list:

| Condition | Add to `harness_skills` |
|-----------|------------------------|
| Always | `agentforge-lighthouse`, `agentforge-sentinel`, `agentforge-scaffold` |
| Always | `agentforge-template` |

---

## Phase 6: Write `repo-profile.yml`

Compose the final `repo-profile.yml` and present it to the user before committing:

```yaml
# repo-profile.yml — generated by agentforge-surveyor on <date>
# Do not edit manually. Re-run agentforge-surveyor to update.

repo_type: <detected_type>
primary_language: <language>
build_tool: <build_tool>

detected_dependencies:
  # Free-form — keys reflect what was actually found in this repo.
  # Examples: express, requests, pandas, mongoose
  <key>: <true|false>

harness_skills:
  - agentforge-lighthouse
  - agentforge-sentinel
  - agentforge-scaffold
  - agentforge-template

last_profiled_at: "<ISO-8601 date>"
```

Prompt the user: *"AgentForge profile looks correct? Proceed with agentforge-foundation?"*

---

## Phase 7: Commit `repo-profile.yml` to Target Repo

After user confirmation (or when invoked non-interactively by the agent):

```bash
BRANCH="harness/onboard-$(date +%Y%m%d)"

# Create branch from current HEAD
git checkout -b "$BRANCH"

# Write and stage the profile
mkdir -p .github/harness
# (repo-profile.yml content was composed in Step 6 — write it to disk)
git add .github/harness/repo-profile.yml
git commit -m "harness: add repo profile"
git push -u origin "$BRANCH"
```

Report:

```
## Profiler Complete — <org>/<repo>

| Field | Detected value |
|-------|----------------|
| repo_type | <value> |
| primary_language | <value> |
| build_tool | <value> |
| detected_dependencies | <list> |
| harness_skills | <list> |

repo-profile.yml committed to branch: harness/onboard-<date>

→ Next: run agentforge-foundation to scaffold the full harness.
```
