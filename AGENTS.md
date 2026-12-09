# Agent Guide

This file is the concise agent-facing entry point for **AGY Context Dashboard**. Keep it thin: user documentation stays in [README.md](README.md), contributor workflow stays in [CONTRIBUTING.md](CONTRIBUTING.md), and long-form implementation notes stay in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). If this file ever disagrees with `package.json` or those documents, stop and surface the conflict instead of guessing.

## Project snapshot

AGY Context Dashboard is a dependency-free plugin for Google Antigravity (`agy`). It reports token throughput, cache hit rate, context composition, account quota, session/request history, usage analytics, and optional host UI Chinese localization.

The project has three separate user-facing runtime surfaces:

1. A desktop inline widget mounted beside the Antigravity composer.
2. A standalone side panel served by a local sidecar.
3. An IDE adapter and optional CLI status line.

Use Python 3.10+ for lifecycle tooling and Node.js 20+ for local Node/CLI tooling. CI currently provisions Python 3.11 and Node.js 24.

## Branch and automation contract

| Branch | Role | Agent rule |
| --- | --- | --- |
| `dev` | GitHub default branch and active integration branch | Create topic branches from `origin/dev` and target pull requests at `dev`. |
| `main` | Stable release branch | Reserved for maintainer release merges from `dev`. Do not target ordinary feature, fix, or documentation PRs at `main`. |
| `beta` | Maintainer-owned experimental line | Designated for beta-only experiments currently centered on quota forecasting, handoff-to-new-session, and the bundled `agy-handoff` skill. It is not a release branch, not the default base, and not a community PR target. Use it or sync it with `dev` only when a maintainer explicitly asks. |

Automation is intentionally narrower on ordinary branches:

- `Verify` (`.github/workflows/ci.yml`) runs only for pushes or pull requests targeting `main`, plus manual `workflow_dispatch` runs. Pushes and PRs for `dev` or topic branches do not receive this branch verification, so local verification evidence matters. The manual Windows leg is broader than the normal Ubuntu leg, and the three-platform browser/release matrix belongs to the tag-driven release workflow.
- `Release` (`.github/workflows/release.yml`) is tag-driven. Release tags are cut on `main` after the maintainer merges `dev` into `main`. Manual dispatch can verify, but the publish job only runs for a pushed `v*` tag.
- `Official host resources` (`.github/workflows/host-resources.yml`) is a narrow host-compatibility exception configured for `main` pushes, pull requests regardless of target branch, and release verification through `workflow_call`. Workflow enablement is an operational setting, so check the Actions state before relying on a direct trigger. Do not mistake it for the full CI/CD suite.
- Direct push/PR triggers for `Verify` and `Official host resources` ignore README-only changes to `README.md`, `README.en.md`, `README.zh-CN.md`, and `ide/README.md`.
- `Greetings` and `Feishu Notify` are collaboration automation, not verification.

## Hard rules

1. Target `dev` unless the maintainer explicitly gives another base branch.
2. Do not add third-party npm or pip dependencies. Playwright is optional verification tooling only and must not become a package dependency.
3. Never commit or package Antigravity binaries, SDK sources, host backups, account credentials, session transcripts, or logs.
4. Do not loosen the packaging exclusions, allowlists, memory/time budgets, or data minimization rules asserted by `tests/` and `sidecars/panel/tests/`.
5. Keep renderer data sanitized. Front-end surfaces receive numbers, state, model names, and allowlisted metadata, not credentials or conversation bodies.
6. Do not weaken host CSP or Trusted Types. Fixed templates and the surface adapter boundary are part of the security model.
7. Automated tests must not operate on the user's real installed App, account data, or live conversation data. Python lifecycle tests use temporary directories. Explicit live manual checks are separate evidence and must stay opt-in.
8. Make surgical changes. Do not rewrite unrelated UI, documentation, or workflow prose while implementing a focused fix.

## Commands

`package.json` is the source of truth for these commands. Update this table in the same pull request if scripts change.

| Command | What it covers |
| --- | --- |
| `npm test` | Locale embedding check, then Node tests for `sidecars/panel/tests/*.test.mjs` and `cli/tests/*.test.mjs`. |
| `npm run test:lifecycle` | Python lifecycle, packaging, update, platform, IDE helper, and release tests under `tests/`. |
| `npm run test:ui` | Seventeen shared browser UI regression checks for theme, localization, layout, hover, subagents, collection state, cold start, widget lifecycle, language persistence, token usage, updates, context composition, and host settings. |
| `npm run test:ide` | IDE Node tests plus the IDE UI and webview-surface checks. |
| `npm run test:usage-ui` | Usage dashboard browser checks for desktop and IDE plus usage performance and task-usage checks. |
| `npm run test:panel-ui` | Side-panel browser checks for panel layout, quota groups, context insights, multi-agent display, and bar customization. |
| `npm run test:update-process` | Update-process checks for normal, junction, physical-target, and runtime-data cases. |
| `npm run package` | Builds the desktop/CLI release ZIP through `python manage.py package`. |
| `npm run release:prep` | Runs `python tools/prepare-release.py`; maintainers usually pass an explicit version as documented in `CONTRIBUTING.md`. |
| `npm run preview:cli` | Previews the CLI status line without installing it. |
| `npm run preview:motion` | Opens the density/motion browser preview. |

`npm run test:lifecycle` invokes `python`, matching `package.json`. On a machine that only exposes Python as `python3`, the direct equivalent is `python3 -m unittest discover -s tests -v`. Report that environment difference explicitly instead of silently treating a missing `python` executable as a test failure in product code.

Browser regression checks dynamically import Playwright. It may be supplied through `PLAYWRIGHT_MODULE` or installed temporarily with no saved dependency, as CI does. A missing optional browser tool means the check was not run, so report that honestly instead of treating static tests as UI verification.

## Frontend UI architecture

### Shared presentation pieces

- `compat/i18n.cjs` is the shared serializable translation and presentation factory. Generated locale content comes from `compat/locales/*.json` through `node tools/sync-locales.mjs`; edit the JSON sources, regenerate, and keep `npm test` green.
- `compat/theme.cjs` owns shared theme tokens and contrast behavior. `compat/usage-ui.cjs` owns reusable usage-dashboard rendering.
- `sidecars/panel/format.mjs` contains shared formatting and pure presentation helpers used by the panel.

### Desktop inline widget

- `compat/inline-widget.cjs` is a self-contained main-world classic script. It uses Shadow DOM to isolate plugin styling from the host App.
- `compat/runtime-ui.mjs` discovers the host renderer, establishes the restricted bridge, injects the widget, and handles reconnects.
- `compat/ipc-host.cjs` is the narrow host-to-local-sidecar bridge. Do not broaden its API surface casually.
- Host-specific composer discovery and markup safety belong to surface adapters rather than being scattered through the shared widget. The IDE implementation is `ide/surface.cjs`.
- The inline UI is dense by design: a compact pill strip beside the composer, hover cards for details, keyboard/focus containment for modal surfaces, and narrow-layout degradation instead of horizontal overflow.

### Standalone side panel

- `sidecars/panel/main.mjs` is the local sidecar and data owner. It collects metrics, exposes loopback APIs, and serves the panel.
- `sidecars/panel/index.html`, `sidecars/panel/app.js`, and `sidecars/panel/styles.css` are the editable panel source.
- `sidecars/panel/panel-source.mjs` bundles those editable sources into a classic self-contained script because custom-scheme sidecars cannot rely on module loading. Preserve its explicit dependency boundary.
- The panel has separate Session, Sessions, Requests, Insights, and By model views. It reuses the same i18n, theme, formatting, and usage-rendering primitives rather than maintaining a second design system.
- Run `node sidecars/panel/main.mjs` for the live local panel at `http://127.0.0.1:17891`. This preview requires the Antigravity App to be running and is a manual check, not deterministic test evidence.

### IDE adapter

- `ide/extension.cjs` starts and stops the IDE collector process. `ide/main.mjs` owns IDE-side collection.
- `ide/surface.cjs` is the dedicated DOM adapter. It constructs fixed templates with DOM operations for Trusted Types/CSP safety and never trusts model or host HTML.
- IDE 2.6-style verified webview frames reuse the shared composer discovery path. Older native composer handling stays isolated in the adapter.
- `ide/package.py` builds the VSIX. Keep its explicit module list synchronized when adding runtime files.

### CLI status line

- `cli/statusline.mjs` is the entry point for the official CLI `statusLine` adapter.
- `cli/render.mjs` and `cli/metrics.mjs` keep terminal rendering separate from browser UI code. Do not couple DOM code into the CLI path.

## Directory map

| Path | Purpose and entry points |
| --- | --- |
| `compat/` | Desktop compatibility, renderer injection, inline widget, IPC bridge, i18n/theme/preferences, update and runtime helpers. Start with `compat/runtime-ui.mjs` and `compat/inline-widget.cjs`. |
| `sidecars/panel/` | Local metrics sidecar, standalone panel UI, usage/history/insights collection. Start with `sidecars/panel/main.mjs` and `sidecars/panel/app.js`. |
| `ide/` | Standalone Antigravity IDE adapter, collector, surface adapter, tests, and VSIX packaging. Start with `ide/extension.cjs` and `ide/main.mjs`. |
| `cli/` | Official CLI status-line adapter. Start with `cli/statusline.mjs`. |
| `tools/` | Deterministic UI/resource/update checks, locale synchronization, README asset generation, and release helpers. |
| `tests/` | Python unittest coverage for lifecycle, packaging, platform, update, IDE helper, and release behavior. |
| `docs/` | Long-form behavior, compatibility, privacy, usage, robustness, and manual verification notes. |
| `skills/` | Optional bundled agent-facing skills. Treat feature-gated skill behavior as product code, not documentation-only content. |

## Verification expectations

- Run the smallest deterministic suite that covers the changed surface, then report the exact command and exit code.
- For shared logic or data accounting changes, run `npm test`.
- For install, update, packaging, or release-file changes, run `npm run test:lifecycle` and, when packaging behavior is affected, `npm run package`.
- For inline, panel, usage, or IDE UI changes, run the matching UI command from the table. Browser checks use synthetic fixtures and do not prove a logged-in real App manual scenario.
- For live manual verification, use the running Antigravity App and follow [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). Clearly label manual evidence separately from deterministic tests.
- Do not claim completion from linting, type checking, or a subset of tests alone. State what was not run.
