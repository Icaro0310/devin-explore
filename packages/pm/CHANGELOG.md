# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- CLI session timestamps are normalized to epoch ms in `group_sessions`
  with the spec's `< 1e12` discriminator. Linux CLI stores write epoch
  seconds, which rendered every `LAST_ACTIVITY` as `1970-01-21`, sorted
  those projects below every ms-stamped one, and dropped them from
  `digest` windows. On such installs `registry.json` and the MCP rollup
  now emit real `last_activity` values, and the first `digest
  --incremental` after upgrading replays history once, because a cursor
  saved before the fix holds a seconds-scale watermark.

## [0.1.2] - 2026-10-28

### Changed

- Version-only bump ahead of the next release — PyPI already serves
  devin-pm 0.1.1 under the `pm-v0.1.1` tag, so new releases continue
  from 0.1.2. No functional changes since 0.1.1.

## [0.1.1] - 2026-10-20

### Fixed

- `devin-pm-mcp` keeps the traceback on `.run()` `ImportError`s; the
  missing-extra hint only covers failures while building the app.


### Changed

- README gains the generated `Part of the DEVIN ecosystem` block
  (track/nature/audience/interface rendered from the registry).

- `labeler.yml` is now a thin caller of the shared reusable workflow in `devin-powerups` (`@v1`); PR labeling behavior is unchanged.

- Install section now recommends pypi `uv tool install devin-pm` as the primary route, with `pipx`/source installs documented as alternatives.

### Added

- `digest` subcommand — weekly-ish markdown digest
  (`pm-digest-YYYY-Www.md`, or `--stdout`) of project/milestone activity
  newer than a watermark: `--since <epoch s/ms|ISO-8601>`, or
  `--incremental` backed by the shared `pm-digest` cursor
  (`devin_internals.cursor`; missing/corrupt state fails open to a full
  digest, watermark commits after the report, atomic write). Bare
  `devin-pm digest` covers the last 7 days; a run with nothing new
  writes no file. Incrementality-spec surface, mirrors
  `devin-history export --since/--incremental`.
- `vscdb` — GUI sessions from the Desktop `state.vscdb` `ItemTable`
  (PM-1): `windsurfSpace.sessionWorkspace/<backend>/<slug>` bindings →
  `GuiSession` records, grouped by `workspaceId`/`folders`/`label` into
  the same projects as `sessions.db` rows. `--vscdb [PATH]` on every
  subcommand (bare flag auto-detects, `DEVIN_PM_STATE_VSCDB` overrides);
  gui sessions are marked `gui` in status/report output and counted as
  `gui_sessions` in JSON/registry. Read-only (`mode=ro`).
- `paths` — `normalize_path()` grouping key (PM-3): `C:\x` ⇄ `C:/x` ⇄
  `/c/x` ⇄ `/cygdrive/c/x` drive equivalence with case folding on
  drive-rooted paths, `\\wsl.localhost\<distro>\…`/`\\wsl$\…` → in-distro
  POSIX path, separator/duplicate/trailing-slash normalization. Grouping
  key only — display keeps original paths; POSIX case preserved.

- Read-only adapters: `devin_pm.mcp_server` MCP server
  (`pm_rollup`, `devin-pm-mcp` entry point, `mcp` extra), Devin skill
  and `adapters/` plugin root.

### Changed

- `llms.txt` no longer states a hard-coded ecosystem size; the registry owns the count.

## [0.1.0] - 2026-09-29

### Added

- Initial scaffold from `devin-repo-template`.
- `projects` — group `sessions.db` sessions by `working_directory` into a
  project model (name, session count/ids, last activity, status mix,
  best-effort cost).
- `milestones` — `milestone:` session-title tags + per-project
  `milestones.json`; done/pending accounting.
- `report` — markdown status report per project or global, plus the
  plain-text rollup table.
- `registry` — machine-readable `registry.json` emitter (v1).
- `devin-pm` CLI: `status`, `report`, `milestones`, `registry`
  subcommands; `%APPDATA%/devin/cli/sessions.db` auto-detect;
  `DEVIN_PM_SESSIONS_DB` override; read-only always.
- `docs/SPEC.md` with the M1 data contracts; real READMEs (EN/PT-BR).
