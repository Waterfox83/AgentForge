# AgentForge

AgentForge is a GitHub Copilot-powered repository onboarding and
governance framework that installs a reusable development harness into
software projects.

It helps teams bootstrap consistent engineering practices by analyzing a
repository, generating project knowledge artifacts, installing
implementation guidance, and maintaining documentation as the codebase
evolves.

AgentForge is designed for use inside VS Code with GitHub Copilot and
can be applied to both new and existing repositories.

------------------------------------------------------------------------

# What AgentForge Does

AgentForge provides a set of specialized agents and skills that work
together to:

- Analyze and profile a repository
- Detect technologies, frameworks, and dependencies
- Generate repository-specific implementation guidance
- Create project knowledge artifacts
- Install engineering guardrails
- Keep knowledge documents aligned with source code
- Propagate shared changes across downstream repositories
- Generate pull requests instead of directly modifying default branches

The framework is intended to reduce onboarding effort while promoting
consistency across projects.

------------------------------------------------------------------------

# Core Knowledge Documents

AgentForge generates and maintains three repository knowledge artifacts:

## HIGHLEVEL-DESIGN.md

Describes:

- System architecture
- Major components
- Integration points
- Data flow
- Design decisions
- Technology choices

This document serves as the primary architectural reference for both
engineers and AI assistants.

------------------------------------------------------------------------

## FUNCTIONALITY.md

Describes:

- Business capabilities
- Key workflows
- User-facing behavior
- Functional requirements
- Domain concepts

This document explains what the system does and why it exists.

------------------------------------------------------------------------

## QUALITY-GUARDRAILS.md

Describes:

- Testing strategy
- Test patterns
- Quality expectations
- Validation requirements
- Engineering guardrails

This document acts as the project's quality and reliability reference.

------------------------------------------------------------------------

# Available Skills

## agentforge-surveyor

Profiles a repository and produces a repository profile describing:

- Repository type
- Languages
- Frameworks
- Dependencies
- Recommended harness components

------------------------------------------------------------------------

## agentforge-foundation

Installs the AgentForge repository harness using the generated
repository profile.

Creates:

- Knowledge artifacts
- Guidance files
- Repository scaffolding
- Development guardrails

------------------------------------------------------------------------

## agentforge-current

Refreshes an existing harness installation and regenerates artifacts
when repository characteristics have changed.

------------------------------------------------------------------------

## agentforge-plumb

Synchronizes repository knowledge documents with the current
implementation.

Keeps:

- HIGHLEVEL-DESIGN.md
- FUNCTIONALITY.md
- QUALITY-GUARDRAILS.md

aligned with the source code.

------------------------------------------------------------------------

## agentforge-ripple

Propagates changes across downstream repositories and creates pull
requests where appropriate.

------------------------------------------------------------------------

## agentforge-blueprint

Generates project-specific architectural and implementation guidance.

------------------------------------------------------------------------

## agentforge-scaffold

Creates implementation templates and supporting development assets.

------------------------------------------------------------------------

## agentforge-sentinel

Generates and maintains quality and testing guidance.

------------------------------------------------------------------------

## agentforge-lighthouse

Provides implementation recommendations and engineering guidance based
on repository characteristics.

------------------------------------------------------------------------

## agentforge-template

Generates reusable repository templates.

------------------------------------------------------------------------

# Operating Modes

## Onboard

Profiles a repository and installs the AgentForge harness.

Recommended for first-time setup.

------------------------------------------------------------------------

## Refresh Harness

Re-runs AgentForge against an existing repository and refreshes
generated artifacts.

Use this mode after significant repository changes.

------------------------------------------------------------------------

## Re-profile

Rebuilds the repository profile without modifying installed artifacts.

Useful after major technology stack changes.

------------------------------------------------------------------------

## Knowledge Sync

Updates generated knowledge documents to reflect the current codebase.

------------------------------------------------------------------------

## Propagate

Pushes shared updates to downstream repositories.

------------------------------------------------------------------------

# Prerequisites

## Required Software

- Visual Studio Code
- Git
- GitHub CLI (`gh`)
- GitHub Copilot

------------------------------------------------------------------------

## Required Authentication

GitHub CLI must be authenticated:

    gh auth login

The authenticated user should have permission to:

- Read repositories
- Create branches
- Create pull requests
- Search repository content

------------------------------------------------------------------------

## Recommended VS Code Extensions

### GitHub Pull Requests and Issues

Used by several AgentForge workflows for:

- Pull request creation
- Pull request search
- Issue discovery
- Repository collaboration

------------------------------------------------------------------------

# Safety Principles

AgentForge follows several core principles:

- Never push directly to the default branch
- Create pull requests for all proposed changes
- Preserve user customizations whenever possible
- Apply changes incrementally rather than replacing files wholesale
- Keep repository knowledge aligned with implementation
- Avoid introducing secrets into generated artifacts

------------------------------------------------------------------------

# Typical Workflow

### 1. Install AgentForge

Clone or download the repository into your local environment.

### 2. Run Onboarding

Execute the AgentForge starter agent against a target repository.

### 3. Review Repository Profile

Confirm the detected technologies and repository characteristics.

### 4. Create Harness Pull Request

Allow AgentForge to generate the repository harness and open a pull
request.

### 5. Continue Development

Use the generated guidance and knowledge artifacts as part of normal
development workflows.

### 6. Periodically Refresh

Run Refresh Harness or Knowledge Sync to keep generated assets aligned
with the repository.

------------------------------------------------------------------------

# Project Status

AgentForge is intentionally focused on GitHub Copilot and VS Code
workflows.

The framework does not implement centralized version tracking, plugin
registries, or automatic update discovery. Installed skills execute as
provided, and newer AgentForge releases can be adopted by reinstalling
or refreshing the repository harness.

------------------------------------------------------------------------

# License

Add your preferred license here.
