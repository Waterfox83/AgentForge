---
name: agentforge-sentinel
description: >
  Use when running pre-PR quality checks (secret scan, linting, tests) 
  in an AgentForge-enabled repository.
---

# Skill: AgentForge Sentinel

Run this skill before opening any PR in an AgentForge-enabled repository. It detects the repository type, runs appropriate quality checks (linting, tests), and performs a mandatory secret scan.

---

## Phase 1: Detect Repository Type

Read the `repo_type` from `.github/harness/repo-profile.yml`.

```bash
# Extract repo_type from repo-profile.yml
if [ -f .github/harness/repo-profile.yml ]; then
  grep "repo_type:" .github/harness/repo-profile.yml | awk '{print $2}' | tr -d '"' | tr -d "'" > /tmp/repo_type.txt
else
  echo "unknown" > /tmp/repo_type.txt
fi
cat /tmp/repo_type.txt
```

---

## Phase 2: Secret Scan (Always — Non-Negotiable)

Perform a universal secret scan across the codebase, excluding the `.git` directory.

```bash
grep -rE "(password|apiKey|token|secret)=\S+" . --exclude-dir=.git
```

**Gate result:**
- ✅ No matches → proceed to next check
- ❌ Matches found → STOP — list each match with file and line number. Do not proceed until secrets are removed or properly secured.

---

## Phase 3: Run Quality Commands

Based on the `repo_type` detected in Step 1, run the appropriate quality commands.

### Quality Command Mapping

| repo_type | Commands |
|-----------|----------|
| `web-app` / `node-lib` | `npm run lint && npm test` |
| `api-python` | `ruff check . && pytest` |
| `api-go` | `go fmt ./... && go test ./...` |
| `docker` | `docker scan` (or equivalent) |
| `unknown` | Ask the user for the appropriate quality command. |

### Execution

> ⚠️ **Ask the user before running any commands.**
> Propose the exact command and wait for explicit confirmation before executing.

```bash
REPO_TYPE=$(cat /tmp/repo_type.txt)

case $REPO_TYPE in
  "web-app"|"node-lib")
    npm run lint && npm test
    ;;
  "api-python")
    ruff check . && pytest
    ;;
  "api-go")
    go fmt ./... && go test ./...
    ;;
  "docker")
    docker scan .
    ;;
  *)
    echo "Unknown or unsupported repo_type: $REPO_TYPE. Please run your quality checks manually."
    ;;
esac
```

---

## Phase 4: Self-Review & Reporting

Produce a final gate report summarizing all checks.

```
## Generic Quality Gate Report — <repo> — <date>

| Check | Result | Notes |
|-------|--------|-------|
| Secret scan | ✅ / ❌ | |
| Linting & Tests | ✅ / ❌ / N/A | |

### Overall: ✅ READY FOR PR / ❌ NOT READY — N gates failing
```

**Blocking Rule:**
- If any check fails (❌), you **MUST** block the user from opening a PR until the issues are resolved.
- Provide clear instructions on how to fix the failures.

If all gates pass: *"All gates clear — you're ready to open your PR."*
If any gate fails: *"Fix the issues above, then re-run `agentforge-sentinel` before opening the PR."*
