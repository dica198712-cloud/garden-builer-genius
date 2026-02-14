# CLAUDE.md — Garden Builder Genius

This file provides guidance for AI assistants (Claude, etc.) working in this repository.

## Project Overview

**Garden Builder Genius** is a new project. The repository is in its initial state with no source code yet. This document should be updated as the project evolves.

**Repository**: `dica198712-cloud/garden-builer-genius`

## Repository Status

This repository is freshly initialized. When source code is added, update this section with:

- A description of what the application does
- The chosen tech stack and frameworks
- High-level architecture decisions

## Directory Structure

```
garden-builer-genius/
├── CLAUDE.md          # This file — AI assistant guidance
└── .git/              # Git metadata
```

> **Update this section** as directories and files are added.

## Development Workflow

### Git Conventions

- **Branch naming**: Feature branches should use descriptive names (e.g., `feature/garden-layout`, `fix/plant-spacing`)
- **Commit messages**: Use clear, imperative-mood messages (e.g., "Add plant database schema", "Fix irrigation calculation")
- **Commits**: Make small, focused commits — one logical change per commit
- **Never force-push** to shared branches without explicit permission

### Getting Started

Once the project is scaffolded, document here:

1. Prerequisites (Node.js version, Python version, etc.)
2. Installation steps (`npm install`, `pip install`, etc.)
3. How to run the development server
4. How to run tests
5. How to build for production

### Commands Reference

| Command | Description |
|---------|-------------|
| _TBD_   | _To be filled in when project is set up_ |

## Code Conventions

### General Principles

- Keep code simple and readable; avoid over-engineering
- Follow the principle of least surprise
- Prefer explicit over implicit
- Write self-documenting code; add comments only when the "why" is not obvious
- Do not introduce security vulnerabilities (XSS, SQL injection, command injection, etc.)

### File Organization

- Group related files together by feature or domain
- Keep files focused — one primary responsibility per file
- Use clear, descriptive file and directory names

### Testing

- Write tests for new functionality
- Ensure existing tests pass before committing
- Test edge cases and error scenarios

## Environment & Configuration

- Do not commit secrets, API keys, or credentials
- Use environment variables for configuration that varies between environments
- Document required environment variables in a `.env.example` file (never commit `.env`)

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — always read existing files before modifying them
2. **Respect existing patterns** — follow conventions already established in the codebase
3. **Minimal changes** — only make changes that are directly requested or clearly necessary
4. **No unnecessary additions** — do not add features, refactors, or "improvements" beyond what was asked
5. **Security first** — never introduce known vulnerabilities
6. **Update this file** — when the tech stack, structure, or workflows change, keep CLAUDE.md current
