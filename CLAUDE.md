# CLAUDE.md

This file provides guidance to AI assistants (including Claude) when working with this repository.

## Repository Overview

**Project:** Claude-Test
**Owner:** SocialCarry
**Status:** Initial / bootstrap stage — no source code, frameworks, or tooling configured yet.

This is a newly created repository. It currently contains only a `README.md` file. All structure, tooling, and code are yet to be established.

## Repository Structure

```
Claude-Test/
├── README.md        # Project readme (minimal)
└── CLAUDE.md        # This file — AI assistant guidance
```

No source directories, configuration files, dependency manifests, or build systems exist at this time.

## Development Setup

No build tools, package managers, or runtime environments are currently configured. When the project is set up, update this section with:

- Language and runtime requirements
- How to install dependencies
- Environment variables or secrets needed
- How to run the project locally

## Build & Test Commands

No build or test infrastructure exists yet. When established, document commands here:

```
# Example placeholders — replace when tooling is added
# Install dependencies:   <command>
# Run the project:        <command>
# Run all tests:          <command>
# Run a single test:      <command>
# Lint / format:          <command>
# Build for production:   <command>
```

## Code Style & Conventions

No language or framework has been chosen yet. When code is added, document:

- Language and framework conventions
- Naming conventions (files, variables, functions, classes)
- Import ordering
- Error handling patterns
- Logging conventions
- Comment and documentation standards

## Git Conventions

- **Default branch:** The repository was created on `main` (via GitHub)
- **Branch naming:** Feature branches use descriptive names (e.g., `feature/add-auth`, `fix/login-bug`)
- **Commit messages:** Use clear, imperative-mood messages (e.g., "Add user authentication", "Fix null pointer in login flow")
- **No `.gitignore` configured yet** — add one appropriate for the chosen language/framework before committing generated files, secrets, or build artifacts

## CI/CD

No CI/CD pipelines are configured. When added, document:

- Pipeline trigger conditions
- Required checks before merge
- Deployment targets and processes

## Dependencies

No dependencies are declared. When a package manager is set up, keep this section updated with notes on key dependencies and their purposes.

## Architecture Decisions

Document significant technical decisions here as the project evolves. Use the format:

- **Decision:** What was decided
- **Context:** Why it was needed
- **Rationale:** Why this option was chosen

## AI Assistant Guidelines

When working in this repository:

1. **Read before modifying** — always read a file before proposing changes to it
2. **Minimal changes** — only change what is directly requested; avoid unnecessary refactors
3. **No secrets** — never commit `.env` files, API keys, credentials, or tokens
4. **Update this file** — when adding significant structure, tooling, or conventions, update CLAUDE.md to reflect the current state
5. **Test your changes** — once testing infrastructure exists, run tests before considering work complete
6. **Follow existing patterns** — match the style and conventions already present in the codebase
7. **Document breaking changes** — note anything that changes how the project is built, run, or deployed
