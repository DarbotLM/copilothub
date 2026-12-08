---
sidebar_position: 5
title: Security
---

# Security

CopilotHub is a desktop application that touches the network, the filesystem, and the user's shell. The security model is built on three concentric boundaries.

## 1. Tauri capability model

Tauri 2 uses an explicit allow-list of capabilities. Anything not listed in `src-tauri/capabilities/` is denied. The workbench requests the minimum set required for its features:

- `shell:default` — execute the configured PowerShell command, with arguments validated server-side.
- `fs:scope` — read and write only within user-approved directories.
- `http:default` — outbound HTTP only to allow-listed hosts.
- `dialog:default` — system file pickers (no silent reads).

Capabilities are reviewed on every release. The current set lives in `src-tauri/capabilities/default.json`.

## 2. Sidecar process boundary

Browser automation runs in a separate **CopilotBrowser sidecar** process. The sidecar:

- Binds to `127.0.0.1` only; never accepts external connections.
- Exposes an MCP-compatible HTTP + SSE endpoint.
- Is started, monitored, and terminated by the Rust core via the helpers in `src-tauri/src/process.rs` (`is_process_alive`, `shutdown_process`).

If the workbench process exits or crashes, the sidecar is terminated. There is no orphaned process surface.

## 3. Identity and secrets

The workbench does not embed credentials. Two thin abstractions cover enterprise identity:

- **Entra SSO façade** — delegates interactive sign-in to the OS-provided account broker. No token is persisted to disk.
- **Azure Key Vault resolver** — secrets are referenced by URI (`https://<vault>.vault.azure.net/secrets/<name>`); resolution happens at use time using the signed-in identity.

## Reporting issues

Security issues are accepted on the [Forum](https://github.com/dayour/copilothub/discussions) under the Security category, or as a private advisory via GitHub. Do not file public issues for unpatched vulnerabilities.

## Build provenance

Release builds publish SHA-256 hashes of the NSIS and MSI artifacts in the [Releases](https://github.com/dayour/copilothub/releases) section.

## Dependency validation

The application, documentation site, and native shell have separate lockfiles. Audit all three; a clean npm audit does not establish that the Rust dependencies or GitHub code-scanning alerts are clear.

From the repository root:

```bash
npm ci
npm audit
npm test
npm run build
npm --prefix website ci
npm --prefix website audit
npm --prefix website run typecheck
npm --prefix website run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
cargo build --manifest-path src-tauri/Cargo.toml --locked
cargo audit --file src-tauri/Cargo.lock
```

`cargo audit` requires the separately installed `cargo-audit` tool. It reports unmaintained and unsound dependencies as warnings by default; `cargo audit --file src-tauri/Cargo.lock --deny warnings` also fails on those warnings. Do not ignore them or equate an exit code of zero with an empty report.

### Website compatibility overrides

`website/package.json` overrides only the dependency edges that otherwise retain vulnerable versions:

| Consumer | Patched dependency | Advisory evidence |
| --- | --- | --- |
| Docusaurus static rendering | `tinypool` 2.2+ | [Worker-options RCE](https://github.com/advisories/GHSA-85c8-ppgw-ccpr) |
| Copy and CSS minimizer plugins | `serialize-javascript` 7.1.5+ | [RCE](https://github.com/advisories/GHSA-5c6j-r48x-rmvq), [DoS](https://github.com/advisories/GHSA-qj8w-gfj5-8c6v), [XSS](https://github.com/advisories/GHSA-m5mm-p8h7-m29v) |
| SockJS | `uuid` 11.1.1+ | [Buffer bounds](https://github.com/advisories/GHSA-w5hq-g745-h8pq) |
| SockJS and Faye WebSocket | `websocket-driver` 0.8.3+ | [Protocol crash](https://github.com/advisories/GHSA-mxfr-rg9v-vp3c), [Memory exhaustion](https://github.com/advisories/GHSA-pgmr-8h6h-x8vv) |

These are build/development-server dependencies, not code shipped in the desktop frontend. Both production static rendering (including two SSG worker threads) and the development server must remain compatible. Keep the overrides until upstream consumer ranges include patched versions; do not use `npm audit fix --force` to downgrade Docusaurus.

## Remediation campaign evidence (2026-12-08)

Tracking: [issue #66](https://github.com/DarbotLM/copilothub/issues/66), [remediation PR #67](https://github.com/DarbotLM/copilothub/pull/67).

### Inventory and review gates

- [Open PR inventory](https://github.com/DarbotLM/copilothub/pulls): one open PR, #67 (this campaign), draft and conflict-free at inventory time; zero Dependabot PRs and zero other PRs. No reviews or review threads were present. This is not approval to merge.
- [Dependabot alerts](https://github.com/DarbotLM/copilothub/security/dependabot): live inventory blocked by API/proxy access; the issue's 168-alert baseline is **not** a verified current count.
- [Code-scanning alerts](https://github.com/DarbotLM/copilothub/security/code-scanning): API returned 403; the issue's five-alert baseline and individual finding locations remain unverified.
- [Secret-scanning alerts](https://github.com/DarbotLM/copilothub/security/secret-scanning): repository API returned 403. The issue's organization-wide zero count does not prove this repository is clear.
- [Initial CodeQL run](https://github.com/DarbotLM/copilothub/actions/runs/48180700741) passed all three language jobs. Its failed-job log query returned zero failed jobs. Subsequent commits require their own passing checks; a successful scan does not imply zero pre-existing alerts.

The issue assignee, **@dayour**, owns the remaining inventory/access requests and dependency-risk decisions below. No risk acceptance, alert dismissal, merge, or branch-protection change is made by this remediation. Keep issue #66 open until the live inventories, review, required checks, and native release validation are complete.

### Verified local remediation

| Area | Baseline | After remediation | Reachability and priority |
| --- | --- | --- | --- |
| Application npm audit | 14 affected packages (2 critical, 8 high, 2 moderate, 2 low) | 0 | Prioritize critical Vitest server execution and high Vite tooling findings; router fixes also cover production navigation, though server-rendering advisories do not imply desktop exploitability. |
| Website npm audit | 50 affected packages (19 critical, 18 high, 12 moderate, 1 low) | 0 | Build input and exposed development servers are relevant attack surfaces; static deployment does not ship these Node servers. |
| Cargo audit | 26 vulnerability entries and 22 warnings | 0 vulnerability entries, 14 warnings | Upgrade JSON/URL handling, TLS/QUIC, cookies, and macOS plist/XML dependencies; residual warnings are listed below. |
| Markdown links | Raw-string scheme checks missed browser-normalized control characters | Fixed with helper and rendered-chat regression tests | Untrusted assistant/tool content must not create active non-allow-listed links. Preserve native-origin relative links. |

Counts are local audit results, not GitHub alert counts. Changes are forward-only; no advisory is suppressed. The native Unix build also declares its existing `libc` usage explicitly instead of relying on an undeclared transitive dependency.

### Validation results

| Existing check or manual verification | Result |
| --- | --- |
| Root `npm ci`, `npm audit`, `npm test`, `npm run build` | Passed; 45 test files, 378 tests. Build retains the existing chunk-size warning. |
| Website `npm ci`, `npm audit`, `npm run typecheck`, `npm run build` | Passed; production build also passed with `DOCUSAURUS_SSG_WORKER_THREADS=2`. |
| `cargo test --manifest-path src-tauri/Cargo.toml --locked` | Passed: 14 native tests, including the real localhost server integration. |
| `cargo build --manifest-path src-tauri/Cargo.toml --locked` | Passed on Linux. |
| `cargo audit --file src-tauri/Cargo.lock` | Exit 0: zero vulnerability entries and 14 warnings; not a clean strict audit. |
| `cargo audit --file src-tauri/Cargo.lock --deny warnings` | Fails on the 14 warnings below; no ignores added. |
| `cargo fmt --manifest-path src-tauri/Cargo.toml --check` | Reports pre-existing formatting differences in untouched Rust source, beginning in `src/browser.rs`. |
| `cargo clippy --manifest-path src-tauri/Cargo.toml --locked --all-targets -- -D warnings` | Fails on the existing eight-argument `browser_create` command (`clippy::too_many_arguments`); no lint suppression added. |
| `npm run tauri -- build --target x86_64-pc-windows-msvc` | Frontend build passed, packaging blocked: only `x86_64-unknown-linux-gnu` is installed. Windows/MSVC release validation remains required. |
| Real production app and docs servers | HTTP 200 from `/` and `/copilothub/docs/security`; documentation development server compiled successfully. SockJS server and Faye client/server APIs load with the overrides. |
| Secret scan of changed files | No secrets detected. |

Two existing frontend fixtures were made deterministic without removing assertions: the calendar fixture stays on the current day instead of crossing midnight, and the Windows session-default test explicitly sets a Windows host. Neither changes production behavior.

### Remaining Rust warnings: owner @dayour, disposition pending

Evidence comes from `cargo audit --file src-tauri/Cargo.lock` and `cargo tree --manifest-path src-tauri/Cargo.toml --locked` (use `--target all` for platform-specific paths and `-e features` to inspect enabled features). These are not dismissed findings.

| Dependency | Direct advisory link | Evidence and required follow-up |
| --- | --- | --- |
| `glib` 0.18.5 | [RUSTSEC-2024-0429](https://rustsec.org/advisories/RUSTSEC-2024-0429) | Unsound string iteration API; Linux Tauri/GTK/WebKit dependency. Patched GLib bindings require 0.20+, outside the GTK 0.18 dependency range. Coordinate a supported runtime upgrade; do not force incompatible bindings. |
| `rand` 0.7.3 | [RUSTSEC-2026-0097](https://rustsec.org/advisories/RUSTSEC-2026-0097) | Build-time `tauri-utils → kuchikiki → selectors → phf_codegen → phf_generator`. No patched 0.7 release. The reported custom-logger path is not enabled in the inspected feature graph. Track replacement of the upstream parser chain. |
| `chrono` 0.4.44 | [RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543) | Unmaintained optional dependency retained by `serde_with` in the lockfile; absent from the inspected active target graph. Track upstream removal. |
| `fxhash` 0.2.1 | [RUSTSEC-2025-0057](https://rustsec.org/advisories/RUSTSEC-2025-0057) | Unmaintained Tauri build-time HTML parser dependency; no fixed upgrade reported. |
| `pin-utils` 0.1.0 | [RUSTSEC-2026-0441](https://rustsec.org/advisories/RUSTSEC-2026-0441) | Unmaintained dependency of Hyper, used by Axum and reqwest; track upstream removal. |
| `proc-macro-error` 1.0.4 | [RUSTSEC-2024-0370](https://rustsec.org/advisories/RUSTSEC-2024-0370) | Unmaintained compile-time GTK/GLib macro dependency; no fixed upgrade reported. |
| `unic-char-property` 0.9.0 | [RUSTSEC-2025-0081](https://rustsec.org/advisories/RUSTSEC-2025-0081) | Unmaintained Unicode dependency in the Tauri build-time parser chain; no fixed upgrade reported. |
| `unic-char-range` 0.9.0 | [RUSTSEC-2025-0075](https://rustsec.org/advisories/RUSTSEC-2025-0075) | Same parser chain; no fixed upgrade reported. |
| `unic-common` 0.9.0 | [RUSTSEC-2025-0080](https://rustsec.org/advisories/RUSTSEC-2025-0080) | Same parser chain; no fixed upgrade reported. |
| `unic-ucd-ident` 0.9.0 | [RUSTSEC-2025-0100](https://rustsec.org/advisories/RUSTSEC-2025-0100) | Same parser chain; no fixed upgrade reported. |
| `unic-ucd-version` 0.9.0 | [RUSTSEC-2025-0098](https://rustsec.org/advisories/RUSTSEC-2025-0098) | Same parser chain; no fixed upgrade reported. |
| `zbus_names` 4.3.1 | [RUSTSEC-2026-0371](https://rustsec.org/advisories/RUSTSEC-2026-0371) | Unmaintained Linux D-Bus types through `tauri-plugin-opener → zbus`; track a supported plugin/runtime migration. |
| `zvariant` 5.10.0 | [RUSTSEC-2026-0370](https://rustsec.org/advisories/RUSTSEC-2026-0370) | Same D-Bus chain; no fixed upgrade reported. |
| `zvariant_derive` 5.10.0 | [RUSTSEC-2026-0372](https://rustsec.org/advisories/RUSTSEC-2026-0372) | Same D-Bus chain, compile-time macros; no fixed upgrade reported. |
