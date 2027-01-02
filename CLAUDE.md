# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Installer kit that wires the third-party `caveman` and `ultracave` Claude Code skills (JuliusBrussee/caveman, newest release tag, ADR 0021) into an existing Claude Code configuration via hooks. It does not contain the skills themselves — it injects hook entries into `settings.json`, a badge into `statusline.sh`, and patches the skill's frontmatter.

## Commands

No build, lint, or test tooling — plain bash entry points and dependency-free Node scripts (`node` on PATH is the only requirement).

```bash
./install.sh                     # install; auto-installs the skill if missing
./install.sh --no-install-skill  # skip skill auto-install (or CAVEMAN_KIT_INSTALL_SKILL=0)
./uninstall.sh                   # marker-surgical removal of kit patches, removes ~/.caveman-kit
```

Manual smoke-test of hooks (they read JSON on stdin, must always exit 0):

```bash
echo '{"source":"startup","cwd":"'$PWD'"}' | CLAUDE_PLUGIN_ROOT=~/.claude node hooks/caveman-activate.js
echo '{"prompt":"/caveman ultra","cwd":"'$PWD'"}' | node hooks/caveman-mode-tracker.js
```

`bench/` is a maintainer-only live benchmark harness (ADR 0008): `install.sh`/`update.sh` never copy it, CI never runs it, and every `node bench/run.js` run spends real API quota. Its stub-based tests run with `bats bench/tests/` (not picked up by `bats tests/`). See `bench/README.md`.

```bash
node bench/contract.js [--tag vX.Y.Z]   # upstream contract check (ADR 0026): no API quota, needs network
```

Run it before each kit release and on each new upstream tag. It installs both skills at the tag into a temp `HOME` and checks that `ultra` gets the `ultracave` ruleset and `lite`/`full` the caveman one, each with `caveman` or `ultracave` in its top heading (home ADR-0001). Exit 0 pass, 1 upstream broke the contract, 2 environment stopped the check.

## Architecture

Two lifecycles that must stay symmetric:

1. **Install time** (`install.sh` + `lib/`): backs up `settings.json`, `statusline.sh`, and `SKILL.md` to `~/.caveman-kit/backup/`, then patches each via a `lib/*.js` script. Writes `~/.caveman-kit/manifest.json` recording backups and whether the kit auto-installed the skill. Manifest is written *before* the skill-frontmatter patch attempt so uninstall can always clean up (ADR 0003 decision 6). `uninstall.sh` removes the kit's own patches surgically (`lib/*-unpatch.js` match hook-command markers and statusline sentinels), so other kits' patches and post-install user edits survive; backups stay in the manifest for manual recovery only. `SKILL.md` frontmatter is still restored from its backup. Any new install-time mutation must add a backup + manifest field + uninstall path.

2. **Runtime** (`hooks/`, copied to `~/.caveman-kit/hooks/` at install):
   - `caveman-activate.js` (SessionStart) — resolves active mode, persists it to a flag file, injects the skill ruleset filtered to that mode's intensity-table row/examples. The persisted flag (repo or global) is honored on every fire, including real startup; `CAVEMAN_DEFAULT_MODE`/built-in `full` seed only when the flag is absent (first run, or after `/caveman off`).
   - `caveman-mode-tracker.js` (UserPromptSubmit) — parses `/caveman <mode>` (delivered as a `<command-name>` envelope, which it unwraps) and natural-language triggers via `caveman-parse.js`, updates the flag, and re-asserts a one-line reminder each turn so mode survives long sessions.
   - `caveman-config.js` — shared: valid modes, flag-file resolution, safe read/write.

**Flag-file resolution** (ADR 0004): repo-scoped `<repo>/.claude/.caveman-mode` when cwd is in a git repo whose root has `.claude/` *and the flag file exists*; when the repo flag file is absent, hooks fall back to reading the global `~/.claude/.caveman-active` before the built-in default — a bare `.claude/` dir never shadows the global mode. Passive hooks never create `.claude/` nor the repo flag file (SessionStart re-persists to whichever file the mode came from); an explicit `/caveman <mode>` set does (symlink-safe, then re-resolves), and the flag file is auto-added to `.git/info/exclude`. Either flag doubles as the persisted default honored at startup. The statusline badge block in `lib/statusline-patch.js` duplicates this resolution in shell, and the desktop badge mod's `plugins/caveman-badge/hooks/badge.mjs` (ADR 0022, installed separately as a plugin) duplicates it again — keep all three in sync; `tests/badge-parity.bats` runs one case table against both badge copies.

**Skill location**: hooks find `SKILL.md` via `CLAUDE_PLUGIN_ROOT`, baked into the hook commands in `settings.json` at install time (symlink-resolved) and stored as `pluginRoot` in the manifest. `update.sh` re-resolves it (`refresh_plugin_root`) and repatches on drift. Deleting or moving the directory it points at silently disables the hooks — check `settings.json` hook commands before touching any `skills/caveman` directory. `update.sh` checks upstream's newest release tag on every run and upgrades only the skills the kit owns (`skillInstalledByKit`, `ultracaveInstalledByKit`: `true` owned, `false` not owned, `null` pending install); in `ultra` mode the hook injects `skills/ultracave/SKILL.md` and falls back to the caveman body when it is missing (ADR 0020, 0021). Manifest `skillRef` / `skillRefOverride` record the installed and held tags.

## Invariants

- **Hooks always exit 0** and fail silent/soft — a broken hook must never block Claude Code. Flag operations are best-effort, not load-bearing.
- **Flag files are untrusted input**: `readFlag` rejects symlinks, caps at 16 bytes, whitelists modes; `safeWriteFlag` refuses symlinks and writes atomically (temp + rename). `resolveFlagPath`/`ensureGitExclude` use `lstat`, never following a symlinked `.claude/` or `.git/` a hostile repo could commit. Preserve these properties in any change touching flag I/O.
- **Patch scripts are idempotent** — re-running detects prior injection (marker string in settings, sentinel comments in statusline, existing key in frontmatter) and skips.
- Valid modes: `off, lite, full, ultra` (wenyan modes dropped per ADR 0006) — must match the kit-supported levels.

## Commits

Commit subjects and PR titles read `type(scope): summary`; the scope is optional. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `perf`, `revert`. A subject with a ticket ends in it, `(#N)`, or `(owner/repo#N)` for a ticket in another repo; one without carries no tag. A squash merge may also append the PR number, `(#N)`; do not add it by hand. Git's default `Merge ` and `Revert "` subjects are exempt, as are the factory's `wip: handoff <k>` commits and `Spec #<n>` PR titles. Do not copy prefixes from older commits.

## Design records

`docs/adr/` holds the accepted ADRs (auto-install, frontmatter patch, uninstall symmetry/manifest, per-repo mode, SubagentStart delivery, dropped wenyan support, ultracave onboarding 0020, unpinned skill version 0021, and the bench records). Code comments cite them by number — read the relevant ADR before changing behavior it governs, and record significant new decisions as a new ADR.

## Agent skills

### Issue tracker

GitHub Issues (`nj4x/caveman-kit`). Use `gh` CLI for all operations. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `CONTEXT.md` at repo root + `docs/adr/` for design decisions. See `docs/agents/domain.md`.

## Shared knowledge

- Shared terms, and decisions that bind several repos → `docs/agents/domain.md` § Shared knowledge
