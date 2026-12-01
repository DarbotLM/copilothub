# Changelog

All notable changes to CopilotHub are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions, and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- `requiresEntraAuth` flag on Graph tool definitions to make Entra SSO dependency explicit at the catalog level (defect D7 tracking).
- Integration smoke tests for PAC CLI (`pacClient`), `@mentions` dispatch routing (graph, power, dataverse, workiq/agent365 targets), and `ToolRegistry.requiresEntraAuth` filtering.

### Changed
- Upgraded frontend dependencies to React 19.3, TypeScript 7, Vite 7.3, Vitest 5, Tailwind CSS 4.3, and the latest compatible Tauri 2.12 packages.
- Upgraded the Docusaurus site to 3.10.2 and TypeScript 7.
- Refreshed all npm and Cargo lockfiles, aligned Tauri Rust/JavaScript minor versions, and added Node.js engine requirements.
- Updated onboarding, build, and scoring documentation for the upgraded toolchain.

### Fixed
- Hardened the showcase chart data type for stricter TypeScript 7 inference.
- Resolved all root application npm audit findings. The Docusaurus build graph retains upstream advisories whose automated remediation requires downgrading Docusaurus, so the latest 3.10.2 release remains in place.

---

## [2.1.0] — 2026-05-18

### Added
- **Phase 3 Integrations** — WorkIQ ACL fix, Copilot Studio `ErrorBoundary`, PAC CLI + Dataverse tools, `@mentions` dispatch routing, Microsoft Graph tools enabled.
- **Persistent Capture** — Screenshots saved to `Pictures\Screenshots\CopilotHub\`; screen recordings saved to `Videos\CopilotHub\` with full replay support.
- **Docs site** — Docusaurus 3 with brand theme, dark-default, agent & workflow catalogs, deployed to GitHub Pages.
- **CI** — Daily `repo-status` workflow tracking `@main`.

### Changed
- Brand updated to v1.2.0.

### Fixed
- 0 npm vulnerabilities across all dependencies.

### Stats
- 352 tests passing, all CI gates green.

---

## [2.0.0] — 2026-04-28

Initial public release of CopilotHub.
