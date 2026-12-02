# CrowdSense Client Web Constitution

This is the CrowdSense first-party fork of the Meshtastic web client (`@meshtastic/web`, GPL-3.0-only, pnpm monorepo). It is a thin constitution: the repo has no repo-specific agent rules (`AGENTS.md` holds only the shared standard block). These rules come from `MODIFICATIONS.md`, the CI config, `package.json` and the contributing guide. The fork's policy file is the AGENTS.md of the parent meta-repo, `pulse-crowdsense-events`.

## Core Principles

### I. Rebrand only; keep Meshtastic product references
Local changes are limited to the visual rebrand: palette, wordmark, logo, favicon and page metadata. Do not change protocol handling, device communication or core client logic beyond what an upstream sync brings. Product references to Meshtastic stay intact: firmware names and versions, the Meshtastic mobile app, `meshtastic.org` links and default node names. Upstream changes are merged selectively, not blind-synced.

_Source: MODIFICATIONS.md; parent repo CLAUDE.md (via MODIFICATIONS.md)_

### II. Keep the GPL-3.0 notice true
The licence is GPL-3.0-only and the `LICENSE` text stays unmodified. `MODIFICATIONS.md` MUST be updated when the set of changes made to the vendored files changes.

_Source: MODIFICATIONS.md; package.json `license`_

### III. Lint, format, test and build before merge
Pull requests run `pnpm install --frozen-lockfile`, `pnpm run lint`, `pnpm run check`, `pnpm run test` and a build of `packages/web`. All checks MUST pass. A pre-commit hook runs lint-staged (`oxlint`, `oxfmt`) on staged TypeScript files. Use pnpm only; `package.json` blocks other package managers.

_Source: .github/workflows/pr.yml; .husky/pre-commit; package.json scripts_

### IV. Conventional commits and user-facing strings through i18n
Commits and branch names use Conventional Commit style (`feat:`, `fix:`, `chore:` and so on). PRs stay small and focused, and include tests for new features and fixes where possible. New user-facing strings go into `en.json` and are never hardcoded in components.

_Source: packages/web/CONTRIBUTING.md_

<!-- artefact-standard:start -->
### Brand (standard for every repo)
User-facing work (copy, UI, email, decks, documents) follows [`BRAND.md`](../../BRAND.md). Where `BRAND.md` lists an open conflict that the work touches, the plan names the conflict and asks; it does not pick a side.

_Source: BRAND.md, a copy of the central brand guide_
<!-- artefact-standard:end -->

## Governance

This constitution is amended by a pull request that edits this file. The PR bumps the version: MAJOR for removing or redefining a principle, MINOR for adding a principle or materially expanding one, PATCH for wording fixes. Reviewers check each plan and PR against these principles. Runtime guidance: `packages/web/CONTRIBUTING.md` for contributors and `MODIFICATIONS.md` for the fork policy.

**Version**: 1.1.0 | **Ratified**: 2026-12-01 | **Last Amended**: 2026-12-01
