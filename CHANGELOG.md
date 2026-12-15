# Changelog

## 0.1.1 — 2026-12-15

### Security

- Updated dependencies to clear nine `npm audit` advisories: `cross-spawn` (critical, command and
  argument injection on Windows), `minimatch`, the `typescript-eslint` packages, and Next.js
  16.4.2 -> 16.5.1 (root-param cache leaks in `use cache`). Now 0 vulnerabilities. Lint, typecheck,
  72 tests and the production build pass.

### Added

- CI (lint, typecheck, tests, build, audit), Dependabot, issue forms, a pull request template and
  `SECURITY.md`.

## 0.1.0

First deployed version.
