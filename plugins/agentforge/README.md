# AgentForge

Provisions and maintains a repository harness in any GitHub repository using GitHub Issues and standard open-source quality tools.

## What this plugin provides

| Skill / Agent | Purpose |
|---------------|---------|
| `@agentforge-starter` agent | Orchestrator — run this for all harness operations |
| `agentforge-surveyor` skill | Profiles a repo → writes `.github/harness/repo-profile.yml` |
| `agentforge-foundation` skill | Provisions all harness artifacts into a target repository |
| `agentforge-current` skill | Detects plugin version drift, identifies changed skills via SHA comparison, applies targeted updates after approval |
| `agentforge-lighthouse` skill | Compliance rules — secrets, branch naming, backward compat |
| `agentforge-sentinel` skill | Pre-PR gate — runs secret scan, linting, and tests |
| `agentforge-scaffold` skill | Daily dev entry point for any GitHub Issue |
| `agentforge-plumb` skill | Detects drift between knowledge docs and source code, syncs docs before and after implementation |
| `agentforge-ripple` skill | Finds all downstream consumers of a published artifact, applies fixes, and opens PRs |
| `agentforge-template` skill | Generates repo-specific implementation skills during install |
| `agentforge-blueprint` skill | Spec-driven development — generates SPEC.md, DESIGN.md, CHECKLIST.md based on GitHub Issues |

---

## Provisionation

This plugin can be installed via GitHub Copilot.

## Usage

Use the `@agentforge-starter` agent to onboard a repository.

This plugin replaces Pega-specific tools (like Agile Studio) with standard GitHub and open-source tools for repository management and quality assurance.


---

## Prerequisites

Before using AgentForge, ensure the following are available:

### Required

- GitHub repository access
- GitHub CLI (`gh`) authenticated against the target organization
- Git installed and configured
- GitHub Copilot with support for agents/skills/plugins

### MCP Servers (recommended)

Some skills can use MCP integrations when available. Configure the following if your environment supports them:

- GitHub MCP server
  - Issue retrieval
  - Code search
  - Pull request creation
  - Repository discovery

AgentForge can fall back to the GitHub CLI for many operations, but MCP support provides a better experience.

### Tooling Assumptions

This skills reference the following capabilities:

- GitHub Issues
- Pull Requests
- Branch creation
- Repository search
- Code search
- File updates

Verify that either your MCP server or GitHub CLI setup can perform these operations.


## Update Philosophy

AgentForge does not implement plugin version tracking, release discovery, or automatic update checks.

The installed skills execute as provided. When you want to apply newer AgentForge behavior, install the newer AgentForge package and run **Refresh Harness** against your repository.

## Supported Modes

- Onboard
- Refresh Harness
- Re-profile
- Knowledge Sync
- Propagate
