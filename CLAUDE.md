# CLAUDE.md - BeautyApp

## Project Overview

BeautyApp is a new project hosted at `eliseandres/BeautyApp`. The repository is currently in its initial setup phase — no source code, frameworks, or tooling have been configured yet.

## Repository Status

- **State**: Freshly initialized; only this CLAUDE.md file exists
- **VCS**: Git, remote at `eliseandres/BeautyApp`
- **Default branch**: `master`
- **Active development branch**: `claude/` prefix convention (see Git Workflow below)

## Development Guidelines

### Git Workflow

- **Feature branches**: Always develop on branches prefixed with `claude/`
- **Commits**: Write clear, descriptive commit messages explaining the "why" of changes
- **Push**: Use `git push -u origin <branch-name>` when pushing a branch for the first time
- **Never push directly to `master`** without explicit permission

### Branch Naming

```
claude/<short-description>-<session-id>
```

Example: `claude/add-login-feature-abc123`

### Conventions (to be updated as the project grows)

- Update this file whenever frameworks, tooling, build commands, or architecture decisions are established
- Document all key commands (build, test, lint, start) in the **Key Commands** section below
- Keep this file accurate — it is the primary reference for AI assistants working on this codebase

## Key Commands

_No build/test/lint commands configured yet. Update this section when tooling is added._

| Command | Description |
|---------|-------------|
| _(TBD)_ | Build the project |
| _(TBD)_ | Run tests |
| _(TBD)_ | Run linter |
| _(TBD)_ | Start development server |

## Architecture

_To be documented once the project structure is established._

Key decisions to record here once made:
- Primary programming language(s)
- Framework(s) and major libraries
- Directory structure and module layout
- Database / data storage approach
- Authentication strategy
- API design (REST, GraphQL, etc.)
- Deployment target and CI/CD pipeline

## Project Setup Checklist

The following have not yet been completed. Check them off as they are done:

- [ ] Choose primary programming language and framework
- [ ] Initialize package manager (`package.json`, `requirements.txt`, `Gemfile`, etc.)
- [ ] Create `.gitignore`
- [ ] Set up directory structure (`src/`, `tests/`, etc.)
- [ ] Configure linter and formatter
- [ ] Configure test framework
- [ ] Add `README.md` with user-facing documentation
- [ ] Set up CI/CD pipeline (e.g., GitHub Actions)
- [ ] Document build/test/lint commands in this file

## Notes for AI Assistants

- The repository is intentionally empty at this stage — do not assume any framework or language
- When adding the first source files, update this CLAUDE.md with the chosen stack and conventions
- Keep sections marked _TBD_ or _To be documented_ until the relevant decisions are made
- Always develop on a `claude/`-prefixed branch and push before considering a task complete
