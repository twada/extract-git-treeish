# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`extract-git-treeish` is a Node.js library that extracts git tree-ish objects (commits, branches, or tags) into target directories. It provides two main functions:
- `exists()` - Check if a git tree-ish exists
- `extract()` - Extract contents of a git tree-ish into a directory

The library is written in TypeScript and distributed as a pure ESM package requiring Node.js v22.12.0+.

## Development Commands

```bash
# Install dependencies
npm install

# Run tests (linting + type checking + unit tests on TypeScript source)
npm test

# Run only unit tests on TypeScript source
npm run test:unit

# Build the project (TypeScript → JavaScript)
npm run compile

# Full rebuild (clean + lint + compile + test distribution)
npm run rebuild

# Lint with oxlint and check formatting with oxfmt
npm run lint

# Fix lint issues and format with oxfmt
npm run lint:fix

# Test compiled distribution files
npm run test:dist

# Clean build artifacts
npm run clean
```

## Testing Strategy

The project uses Node.js built-in test runner with two approaches:
1. **Development testing**: Run TypeScript tests directly with `--experimental-strip-types`
2. **Distribution testing**: Test the compiled JavaScript output

To run a single test file:
```bash
# TypeScript source
node --experimental-strip-types --enable-source-maps --import @power-assert/node --test "./src/__tests__/exists_test.mts"

# Compiled JavaScript
node --enable-source-maps --import @power-assert/node --test "./dist/__tests__/exists_test.mjs"
```

## Architecture

The codebase follows a simple, focused architecture:
- Single module (`src/index.mts`) exports two async functions
- Uses child_process to spawn git commands (`git rev-parse` and `git archive`)
- Uses the `tar` package to extract git archives
- Automatically finds git project root by traversing up directories
- Comprehensive input validation and error handling
- All functions return Promises and use async/await internally

## Code Quality Tools

- oxlint (`.oxlintrc.json`, rules ported from neostandard) and oxfmt
  (`.oxfmtrc.json`) for TypeScript files under `src`, with the same
  configuration as japanese-numerals-to-bigint except for its browser
  globals, which this Node-only library does not need
- Always run `npm run lint` after making code changes

## TypeScript Configuration

- Target: ESNext with NodeNext module system
- Strict mode with additional safety flags (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`)
- Uses `rewriteRelativeImportExtensions` for proper ESM imports
- Generates source maps and declaration files
- Output directory: `dist/`

## Release Process

Releases are fully automated and tokenless: release-please derives the version
from Conventional Commits and maintains a release PR; merging it triggers
npm trusted publishing (OIDC) with staged publishing as the final 2FA-gated
approval. See [docs/RELEASE.md](docs/RELEASE.md) for the runbook.

- **Never run `npm publish` locally** — publishing only happens through
  `.github/workflows/release.yml`
- After changing any `uses:` line in `.github/workflows/`, run `gh actions-lock`
  and commit the updated `.github/workflows/actions.lock` in the same change
- Commit types matter: `fix:`/`feat:`/breaking changes trigger releases;
  use `chore:`/`ci:`/`docs:` for non-releasable changes
