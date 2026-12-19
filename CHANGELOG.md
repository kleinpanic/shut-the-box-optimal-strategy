# Changelog

## [Unreleased]

### Security

- Patched vulnerable dev-toolchain dependencies (`vite`, `cross-spawn`, `minimatch`, `semver` via the ESLint / typescript-eslint tree); `npm audit` now reports no advisories. Dependency ranges in `package.json` are unchanged.

### Added

- Dependabot config (`.github/dependabot.yml`) for monthly grouped `npm` and `github-actions` updates.

### Changed

- Hardened the CI and GitHub Pages deploy workflows.
- Corrected two engine function names in the 1.0.0 notes to match the exported API (`enumerateLegalMoves`, `diceDistribution`).

## [1.0.0] — 2026-05-16

### Added

- Full DP engine: 512-state bitmask board, three optimization objectives
- `enumerateLegalMoves`: bitmask subset enumeration
- `diceDistribution`: configurable 2d6 / 1d6 distributions
- `computeDPTables`: bottom-up DP for expected score, shut probability, survival probability
- `getRankedMoves`: objective-aware move ranking with explanations
- Live game assistant UI: tile grid, dice input, move advisor
- Dice probability distribution chart
- Risk analysis panel (survival + shut probability progress bars)
- State analysis panel with all three DP metrics
- One-die mode toggle (unlocked when tiles 7–9 are closed)
- Responsive dark-theme design
- GitHub Actions CI (lint, format, typecheck, test, build)
- GitHub Pages deployment via Actions
- Vitest unit tests with coverage (src/engine/)
