# Agent Context and Guidelines

This file provides context for LLM agents working on this project. **Important: Agents should update this file as the project evolves** to keep it current and useful for future work.

## Project Overview

This is an early-stage project. Current setup includes development tooling and linting infrastructure.

## Technology Stack

- **Node.js**: Version 24 (specified in `.node-version`)
- **Package Manager**: npm
- **Linting/Formatting**:
  - Prettier (v3.8.1) for code formatting
  - Stylelint (v16.12.0) with `stylelint-config-standard` for CSS linting

## Project Structure

```
.
├── .github/
│   ├── workflows/
│   │   └── ci.yml          # CI workflow for linting checks
│   └── dependabot.yml      # Automated dependency updates
├── .editorconfig           # Editor configuration
├── .gitignore             # Git ignore patterns
├── .node-version          # Node.js version specification
├── .stylelintrc.json      # Stylelint configuration
├── package.json           # npm dependencies and scripts
├── LICENSE                # Project license
├── README.md              # Project readme
└── AGENTS.md              # This file
```

## Development Workflow

### Available Scripts

- `npm run lint` - Run all linters (prettier + stylelint)
- `npm run lint:prettier` - Check code formatting with prettier
- `npm run lint:stylelint` - Check CSS formatting with stylelint
- `npm run format` - Auto-fix all formatting issues
- `npm run format:prettier` - Auto-fix code formatting
- `npm run format:stylelint` - Auto-fix CSS formatting

### Code Style

- **Indentation**: Tabs (specified in `.editorconfig`)
- **Line endings**: LF
- **Charset**: UTF-8
- **Final newline**: Required
- **Trailing whitespace**: Trimmed
- **YAML files**: 2-space indentation

### Linting Philosophy

- Prettier handles general code formatting
- Stylelint uses `stylelint-config-standard` for strict but reasonable CSS linting
- All linting checks run in CI on pull requests and pushes to main

## CI/CD

**GitHub Actions Workflows:**

- `ci.yml`: Runs on PRs, pushes to main, and manual dispatch
  - Setup job: Installs dependencies with caching
  - Actionlint job: Validates workflow syntax
  - Lint job: Runs `npm run lint`

**Dependabot:**

- Monthly updates for npm packages and GitHub Actions
- Updates labeled with `dependencies`
- Commit messages prefixed with `chore`

## Guidelines for Agents

### Before Making Changes

1. Read this file to understand project context
2. Run `npm run lint` to check current state
3. Understand the existing code style and structure

### During Development

1. Follow the established code style (tabs, LF endings, etc.)
2. Run formatters before committing: `npm run format`
3. Ensure all linting passes: `npm run lint`
4. Test changes locally before committing

### After Making Changes

1. **Update this file** if you've:
   - Added new technologies or dependencies
   - Changed project structure
   - Modified development workflows
   - Added new scripts or tooling
   - Established new patterns or conventions
2. Run `npm run format` to ensure formatting is correct
3. Verify `npm run lint` passes

## Common Tasks

### Adding New Dependencies

```bash
npm install <package-name>
```

### Adding CSS Files

CSS files will be automatically linted by stylelint using the standard config. Configuration is in `.stylelintrc.json`.

## Current State

- **Status**: Initial setup complete
- **Main Branch**: `main`
- **Node Version**: 24
- **Last Updated**: 2026-03-26

## Notes for Future Development

- This is a new project - architectural decisions are still being made
- Prefer strict linting configurations to maintain code quality
- Keep configuration in config files rather than CLI flags where possible
- Update this document as patterns and conventions emerge
