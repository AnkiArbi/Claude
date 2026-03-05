# CLAUDE.md — AI Assistant Guide

## Project Overview

This is a multi-language polyglot repository. This file provides context and conventions for AI assistants working on this codebase.

## Repository Structure

```
/                   # Repository root
├── CLAUDE.md       # This file — AI assistant guide
└── (modules added as project evolves)
```

> **Note:** Update this section as directories and modules are added.

## Development Setup

### Prerequisites

- Git
- Language-specific toolchains as needed (see per-module READMEs)

### Getting Started

```bash
git clone <repo-url>
cd Claude
```

## Coding Conventions

### General

- Write clear, self-documenting code; avoid unnecessary comments
- Keep functions short and focused on a single responsibility
- Prefer composition over inheritance
- Handle errors at system boundaries (user input, external APIs); trust internal code
- Do not over-engineer — solve the current problem, not hypothetical future ones

### Naming

| Element       | Convention                        | Example              |
|---------------|-----------------------------------|----------------------|
| Files         | `kebab-case` or language default  | `data-parser.py`     |
| Classes       | `PascalCase`                      | `DataParser`         |
| Functions     | `snake_case` (Python) / `camelCase` (JS/TS/Go) | `parse_data` / `parseData` |
| Constants     | `UPPER_SNAKE_CASE`                | `MAX_RETRIES`        |
| Variables     | `snake_case` (Python) / `camelCase` (JS/TS) | `item_count` / `itemCount` |

Follow the dominant convention of each language. When in doubt, match existing code.

### Language-Specific Notes

- **Python**: Follow PEP 8. Use type hints for function signatures.
- **JavaScript/TypeScript**: Prefer TypeScript where possible. Use `const`/`let`, never `var`.
- **Go**: Follow `gofmt` and standard Go conventions.
- **Rust**: Follow `rustfmt` and Clippy recommendations.

## Git Workflow

### Branching

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI-generated branches: `claude/<description>-<session-id>`

### Commits

- Write concise commit messages that explain **why**, not just what
- Use imperative mood: "Add feature" not "Added feature"
- Keep commits focused — one logical change per commit

### Pull Requests

- Include a short summary and test plan
- Reference related issues where applicable

## Testing

- Write tests alongside new features and bug fixes
- Run the full test suite before pushing
- Use the testing framework standard for each language (e.g., `pytest`, `jest`, `go test`)

## Build & Run

> Add build/run commands here as the project matures. Example:
>
> ```bash
> # Python
> pip install -r requirements.txt
> python -m pytest
>
> # Node.js
> npm install
> npm test
>
> # Go
> go build ./...
> go test ./...
> ```

## CI/CD

> Document CI pipeline details here once configured.

## Key Architectural Decisions

> Record significant design choices here as the project evolves, e.g.:
>
> - **Decision**: Use X for Y
> - **Rationale**: Because Z
> - **Date**: YYYY-MM-DD

## Troubleshooting

> Add common issues and solutions here as they arise.

---

*Keep this file up to date as the project evolves. It serves as the primary reference for AI assistants working on this codebase.*
