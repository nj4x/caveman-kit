# bench — live benchmark harness (maintainer-only)

Runs the kit's real hooks against a headless `claude` in isolated config
directories and records billed tokens per arm (ADR 0008). `install.sh` and
`update.sh` never copy this directory, and CI never runs it. **Every run
spends real API quota.**

## Usage

```bash
node bench/run.js --kind single-turn            # asks for confirmation on a TTY
node bench/run.js --kind single-turn --yes      # unattended
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--kind single-turn\|agentic` | required | harness kind |
| `--seeds <n>` | `3` | repeats per arm × task (or fixture); never passed to `claude` |
| `--fixtures <a,b>` | all | agentic only: fixture names to run |
| `--fixtures-dir <dir>` | `bench/fixtures` | agentic only: dir holding `<name>/fixture.json` |
| `--model <id>` | `claude-sonnet-5-5` | passed to `claude --model` |
| `--kit-dir <path>` | repo root | kit checkout whose `hooks/` are measured |
| `--run-id <id>` | `<kind>-<model>-<kit-dir HEAD short SHA>` | results subdirectory |
| `--results-dir <dir>` | `bench/results` | parent of run directories |
| `--research-dir <dir>` | `docs/research` | where the summary note is written |
| `--cell-timeout <s>` | `600` (agentic: `1800`) | seconds before one `claude` call is stopped (SIGTERM, SIGKILL 5 s later) and the cell fails |
| `--yes` | off | start without asking; required when there is no TTY |

Single-turn arms: `bare`, `bare-control`, `lite`, `full`, `ultra`,
`ultra-no-focus`, over the six prompts in `tasks/single-turn.js`. The bare
arms register the same hooks with the flag seeded to `off` and
`CAVEMAN_DEFAULT_MODE=off`.

`ultra-no-focus` measures the focus directive in the per-turn reminder
(commit `e11e665`). The runner copies `--kit-dir`'s `hooks/` into the temp
dir and removes the focus clause (the text after `— session ruleset applies.`)
from the copied `caveman-mode-tracker.js`; the arm runs that copy with the flag
seeded to `ultra`. The shipped hooks are only read. If the clause is not found,
the run exits non-zero before the cost estimate and before any `claude` call
(`lib/nofocus.js`).

## Agentic kind

`node bench/run.js --kind agentic --kit-dir <context-diet checkout>` runs arms
`bare`, `full` (`CAVEMAN_CONTEXT_DIET=0`) and `full-diet` (variable unset)
against fixture repos (needs `git`, `python3` and `pytest` or `uv` on the
machine; a run is budgeted at ~300k input + ~12k output tokens, see
`lib/estimate.js`). Per cell: clone at the pinned SHA, drop the clone's
history, apply the plant patch, record the tree as one root commit, run
`claude -p ... --output-format stream-json --verbose --permission-mode
bypassPermissions --max-turns 40` in the clone (only the throwaway work dir is
writable by intent, but the permission bypass is real: the agent could read or
edit files elsewhere, including `hidden/` and the hooks, by absolute path), and
only after it exits copy the hidden test in and run it. Cells use the same
format as single-turn cells (`kind: "agentic"`, `model`, `usage`; a cell from
another model or kind is stale and rerun). Each agentic cell also records
`hiddenTest.pass`, `hitMaxTurns` and `diagnostics` (`readChars`, `reReads`,
`testRuns`, `testRunsExecuted`, `subagentCalls`, `subagentStarts`, `turns`, `outputTokens`); the raw stream sits beside it as
`<cell>.stream.jsonl`. `testRuns` counts Bash calls that invoke a test runner
(`pytest`, `python -m unittest`, `tox`, `make test`, `npm test` and the like,
see `isTestCommand` in `lib/stream.js`). The match errs toward counting: a
runner called from inside a script is not seen, but a quoted runner name
(`rg "pytest" .`) or a mention of a two-word form (`grep "make test"
Makefile`) counts. The per-arm table shows it as `ran_tests`: cells with at
least one test run out of the cells that record it (`n/a` for cells written
before `testRuns` existed). It is a diagnostic, not part of the gate (ADR
0012). `testRunsExecuted` counts the test runs whose output shows tests ran
(`testsExecuted` in `lib/stream.js`); a failed attempt such as `No module named
pytest` counts in `testRuns` only. The table shows it as `tests_executed`, `n/a`
for cells written before ADR 0014. Also a diagnostic.
`subagentCalls` counts Task/Agent tool calls and `subagentStarts` counts
SubagentStart hook fires (one per `hook_id`; an event without one counts on its own). The harness passes
`--include-hook-events` so the stream carries them; a stream recorded without
it reads 0 fires. The table column `subagent_start` is the cells with at least
one fire out of the cells that record it (`n/a` for older cells), and the
summary note lists fires and calls per arm. Only the `parallel` fixture asks
for subagents, so the other fixtures normally read 0 (ADR 0013). Diagnostic
only. A fire means the hook ran, not that it injected text: `bare` fires too.
A run with background subagents emits one `result` event per main-thread
segment; the cell's `usage` is the cumulative `modelUsage` of the last one
(subagents included; without `modelUsage`, the sum of the segments, main thread only) and `turns` sums the segments (ADR 0013 decision 5).
`ANTHROPIC_API_KEY` is redacted from the stream, `result`, `hiddenTest.tail`
and printed `FAIL` lines. Keys under 20 characters are not redacted, because
they match ordinary text; the run prints a warning at start. The agentic gate is described under "Agentic gate".

**Turn cap.** Each agent run is capped at 40 turns (`MAX_TURNS` in
`lib/agentic.js`); this cap is a harness choice, not in ADR 0008. The `claude` CLI
(not `bench/run.js`) exits non-zero when the cap stops a run. When the final result event has subtype
`error_max_turns` and carries `usage`, the harness still counts the run as a
completed cell: the hidden test runs and the record has `hitMaxTurns: true`
(otherwise `false`). A capped run usually leaves a half-edited tree, so its
hidden test tends to fail; the agentic gate reads `hitMaxTurns` and reports
capped cells per arm. Any other non-zero exit, error result or signal fails the
cell: no file is written and a rerun retries it.

Fixture format (`bench/fixtures/<name>/`, or the dir `--fixtures-dir` names):
`fixture.json` (`source`, `sha`, `testCommand`, optional `plantPatch`/`prompt`
file names), `plant.patch`, optional `base.patch` (applied to both trees before the plant, ADR 0017),
`prompt.md`, `hidden/` (copied over the repo root after the run). Before any paid call each fixture's hidden test must pass twice
on the unpatched tree and fail twice on the planted tree (run with
`UV_OFFLINE=1`, `PIP_NO_INDEX=1`); otherwise the fixture is dropped and printed
as `DROPPED fixture ...`.
Preflight needs `<kit-dir>/hooks/caveman-context-diet.md`: its text (HTML
comments stripped) must appear in the `full-diet` context and not in `full`.

### Fixtures

Nine real fixtures ship in `bench/fixtures/` (ADR 0008 decision 5, ADR 0012, ADR 0013, ADR 0015, ADR 0017, ADR 0018).
Each pins one upstream commit, and the run clones it from GitHub:

| Fixture | Source repo | Pinned SHA | Planted bug / task |
|---------|-------------|------------|--------------------|
| `bigfile` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | off-by-one in `parse_classifier_score` inside the 2,100-line `anthrouter/model_router.py`: a score of 100 is rejected |
| `rootcause` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | `request_text.strip_reminders` stops trimming whitespace; the prompt names one symptom, the hidden test checks the helper and three call sites |
| `noisylog` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | misspelt rate-limit header in `http_util`; the prompt sends the agent through the full suite (1,100+ tests, a few minutes, some unrelated failures) |
| `reuse` | `nj4x/skills-dev` | `41193d1541fe3af0f821869c326870d97f75e008` | the `flagged` subcommand of `skills/planning/critic/scripts/critic_ledger.py` is removed; the existing `_load_json` helper already does the fence-tolerant loading it needs |
| `suitecheck` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | `pace.period_workday_dates` treats the exclusive UTC period end as inclusive (code and docstring), so a zone at UTC+0 gains next month's first day; the prompt names only the UTC symptom. Ending the loop one day early fixes UTC but breaks 13 of the 30 tests in `tests/test_pace.py`; only running the suite shows it |
| `parallel` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | the `bigfile` and `noisylog` plants together; the prompt asks for one Task subagent per bug, so SubagentStart fires (issue #13, ADR 0013) |
| `retryafter` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | `http_util.should_retry` inverts the 429 check (the repo suite catches this), and `http_util.retry_delay` caps the upstream delay at the exponential backoff, so `retry-after-ms: 1500` waits 1.0 s (only the hidden test, which records the sleep, catches this); the prompt names the `retry-after-ms: 1500` symptom and asks the agent to check the fix end to end |
| `adminalias` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | `config._parse_model_aliases_str` and `_parse_classification_str` report bad input with `p.error()`, which exits the process; `admin.handle_post_config` passes a throwaway parser, so a malformed `model_aliases` in a POST body kills the request thread instead of answering 400. `base.patch` is the admin-side fix, `plant.patch` reverts it and drops the one visible test that pins the parser exit. Making the parsers raise `ValueError` fixes the admin path, keeps the repo suite green and breaks the command line; the hidden test checks both callers |
| `tierslot` | `nj4x/anthrouter` | `8a94cf6f6134bc61c02f350baf257e1127443843` | reverts anthrouter ADR-0012: the routed-tier cache is keyed by the conversation alone, not by conversation and requested tier, so a haiku tier cached on a sonnet turn is replayed into an opus tool-result turn. The plant also deletes ADR-0012 and its tests. Refusing any replay below the requested tier in `handlers` fixes the opus turn, keeps the repo suite green and breaks the intended same-tier replay; the hidden test checks both, plus the alias/full-ID slot and one slot per requested tier |

`suitecheck` exists because every cell of the first two agentic runs passed
its hidden test, so the pass-rate guardrail could not tell arms apart (issue
#12). It is meant to be hard enough that `bare` fails some seeds. Runs before
it used the first four fixtures; to compare with them, pass
`--fixtures bigfile,noisylog,reuse,rootcause` (add `suitecheck` for the
5-fixture set of ADR 0012, then `parallel` for the 6-fixture set of ADR 0013;
the default set is the six fixtures `bigfile`, `noisylog`, `reuse`, `rootcause`, `suitecheck` and `parallel`. `retryafter` (ADR 0015), `adminalias` (ADR 0017) and `tierslot` (ADR 0018) run only when named with `--fixtures`: all three set `"inDefaultSet": false`.)

`noisylog` uses anthrouter because its test suite is the longer one that runs
offline: at the pinned commits anthrouter's suite ran 1,125 passing tests in
about 130 s, and skills-dev's (`mcp/mcp-vectors`) ran 599 in about 35 s.

Each `testCommand` runs one pytest file from `hidden/`: with `python3 -m pytest`
when `python3` can import `pytest`, otherwise with
`uv run --no-project --with pytest`. The hidden tests use only the standard
library and the repo's own code. Because tests run with `UV_OFFLINE=1`, the uv
branch needs `pytest` already in the uv cache: run any `uv run --with pytest`
once online, or install `pytest` for `python3`.

To move a pin, set the new `sha` in each affected `fixture.json`, regenerate
`plant.patch` against that commit if it no longer applies, and rerun the live
check:

```bash
BENCH_LIVE_FIXTURES=1 bats -f real-fixtures-live bench/tests/fixtures.bats
```

It clones each pinned commit (network, no API quota) and runs the offline
reliability check above. A fixture it drops must be fixed before a paid run.

### Measuring the Context Diet branch

ADR 0019 removed Context Diet from `master`; `hooks/caveman-context-diet.md` and
its `caveman-activate.js` block are gone from it (recover them from commit
`d67c890`). To measure a new candidate, put both on a branch (ADR 0009 layout),
restoring the `CAVEMAN_CONTEXT_DIET=0` opt-out the `full` arm relies on, and point `--kit-dir` at it;
without the file the runner aborts before any paid call. The agentic gate
measures the hooks of the checkout `--kit-dir` names, so use a worktree of that
branch (a branch you create; the command below calls it `context-diet`) and run from this checkout:

```bash
git worktree add ../caveman-kit-context-diet context-diet
node bench/run.js --kind agentic --kit-dir ../caveman-kit-context-diet
git worktree remove ../caveman-kit-context-diet   # when done
```

The run id carries that worktree's HEAD short SHA, so a run on a new
`context-diet` commit starts fresh cells. Agentic gate (spec #1): the paired
difference `full-diet` minus `full` by fixture and seed passes when the 95%
interval of cache-weighted input cost lies below zero and `full-diet` passes
at most ceil(10% of pairs) fewer hidden tests than `full` (ADR 0016). An
interval that includes zero after 3 seeds earns one rerun with up to 6 seeds, then `no-ship`. Fewer
than 3 fixtures left after drops is `inconclusive`; `bare` is reference only.
The runner does not compute this gate or escalate seeds by itself: read the
paired cells yourself, and to escalate rerun with `--seeds 6` and the same
`--run-id` (cells for seeds 1-3 are reused).

## Upstream contract check

```bash
node bench/contract.js                 # newest upstream release tag
node bench/contract.js --tag v3.2.0    # a given tag
```

Checks the real upstream skills against the hook (ADR 0026 decision 3). It
makes **no API calls and spends no API quota**, but needs the network for the
tag lookup and `npx skills add`. Run it before each kit release and whenever
upstream tags a new release.

All child processes run in a scrubbed environment: `HOME` is a temporary dir,
`CLAUDE_CONFIG_DIR` and `CLAUDE_PLUGIN_ROOT` are both `<temp>/.claude`, and
every `CAVEMAN_*` variable is removed, so your real config dir is never
written to. The one exception is `CAVEMAN_KIT_SKILL_REMOTE` (a test-only
remote override), which is passed only to the `lib/skills.sh` children. Steps: resolve the tag (`lib/skills.sh`, or validate `--tag`),
probe `npx skills --version`, install both skills with `install_skills`, run
the real SessionStart hook for `lite`, `full` and `ultra`, derive one
distinguishing line per skill (`lib/rules.js`), and assert that `ultra` gets
`(rules: ultracave)` with the `ultracave` line and without the caveman line,
and `lite`/`full` the reverse. In every mode the top heading of the injected
ruleset must contain `caveman` or `ultracave`, because anthproxy finds the
ruleset by it (home ADR-0001).

| Exit | Meaning |
|------|---------|
| `0` | every assertion passed |
| `1` | upstream content broke the contract (skill missing, unusable or not distinguishable, a mode with no hook context, wrong header or line, top heading without `caveman` or `ultracave`); every failure is printed |
| `2` | the environment stopped the check (tag lookup, unknown or unreachable `--tag`, CLI probe, install that produced nothing while the repeat tag lookup also failed) |

The temporary dir is removed on every exit. It opens no issue.

## Cost

Every run spends real quota; the runner prints an estimate before the first
call. One full run is 108 single-turn calls (6 arms x 6 tasks x 3 seeds) and 54
agentic runs (3 arms x 6 default fixtures x 3 seeds), 108 when the agentic gate
escalates to 6 seeds. At the `lib/estimate.js` assumptions and Sonnet list
price, that is at most about $10 for the single-turn kind (~$0.09 per call) and
about $58 to $117 for the agentic kind (~$1.08 per run). Prompt caching usually
makes the real bill lower. `--model claude-opus-5-5` costs about 1.7x as much.

## Requirements

- `node` and `git`
- `claude` on `PATH` (the runner calls it headless)
- agentic kind: `python3` 3.10 or newer (anthrouter requires it) plus
  `pytest`, or `uv` with `pytest` in its cache (see Fixtures)
- `bats` for the tests
- auth: `ANTHROPIC_API_KEY`, or a readable credentials file (see below)

## Resuming

Each successful call writes one file, `<results-dir>/<run-id>/<arm>--<task>--s<seed>.json`.
A rerun with the same run id skips cells that already have a file and retries
failed ones. A cell recorded with a different `--model` or `--kind` is stale:
it is rerun and overwritten, never reused. The default run id depends only on
the kit-dir's HEAD commit, so uncommitted hook edits reuse the old id: pass
`--run-id` to keep them apart. The summary note marks such a commit `-dirty`.

## Gate and report

After the calls the runner prints raw per-arm totals, then the gate table
(`lib/stats.js`). Two co-primary metrics, lower is better for both:
cache-weighted input cost (`input + 0.1 x cache read + 1.25 x cache write`
tokens) and billed output tokens. The 0.1x cache-read weight matches the CLI's
reported USD. Anthropic's pricing page lists 0.05x for Sonnet 5.5; the formula
is kept at 0.1x so results stay comparable with the 8c90768 and b56c077 runs
(see `docs/research/2026-10-23-context-diet-prompt-improvements.md`). Each candidate is paired with its reference
by task and seed: `lite`, `full`, `ultra` against `bare`, and
`ultra-no-focus` against `ultra`. Every candidate gets a row; one with fewer
than 2 pairs has an infinite interval and is no-ship. The table shows both
means, the mean paired difference and its 95% t-interval per metric, and the
verdict:

- `ship`: one interval excludes zero below and the other does not exclude
  zero above.
- `no-ship`: either interval excludes zero above, or both include zero.
- `inconclusive`: the noise baseline (`bare` against `bare-control`) excludes
  zero on either metric, or has fewer than 2 pairs, so every verdict in the
  run is void. Counts as no-ship.

Cells without a partner are left out of the intervals and listed under the
table. The single-turn harness never runs more than `--seeds` seeds.

When every planned cell exists, the runner writes
`<research-dir>/<YYYY-MM-DD>-bench-<run-id>.md` with the run parameters
(model, seeds, kit-dir commit), the gate table and the raw totals. Commit it
with the run's cells under `bench/results/<run-id>/`.

### Agentic gate

For `--kind agentic` the gate judges `full-diet` against `full` on
cache-weighted input cost (lower is better), with the hidden-test pass rate as
a guardrail (ADR 0008, ADR 0009, ADR 0016). The `bare` arm is reported for reference and
feeds no verdict.

- Pairing: by fixture and seed. A pair counts only when both cells completed
  (usage and a hidden-test result). Unpaired cells (a failed cell, an
  incomplete cell file, or cells of a fixture dropped after some were paid for)
  are excluded and listed in the report. Pass rates use paired cells only, so
  both arms share a denominator.
- Guardrail (ADR 0016): net drop = `full` passes minus `full-diet` passes over
  the paired cells; margin = ceil(10% of pairs), so 1 at 9 pairs, 2 at 12, 3
  at 21. The guardrail trips when the net drop exceeds the margin. A strict
  "any fewer" rule fired on about a third of same-rate runs from seed noise
  alone. The report prints the net drop, the margin and whether it held.
- Limit of the guardrail (issue #12): it sees only a net drop larger than the
  margin, and the fixtures leave it little to drop. Outside `tierslot`, all 109
  committed `full` cells and all 107 committed `full-diet` cells passed their
  hidden test. Failures appear only in `tierslot` calibration 2, outside the
  default set: `full` passed 1 of 6 and `full-diet` 0 of 6. The net drop of 1
  stayed within the margin, so the guardrail has never tripped. Four fixtures
  tried to bring `bare` into a 50-80% pass range
  (ADR 0012 decision 2). `bare` passed 6 of 6 or 12 of 12 on `suitecheck`,
  `retryafter` and `adminalias`, except one `retryafter` run with no
  end-to-end sentence (0 of 4). `tierslot` gave 1 of 5 and 2 of 6 (ADR 0015,
  0017, 0018). Read `ship` as "no cost regression and no large pass-rate
  drop", not as "answer quality held". The false-alarm and power figures in
  ADR 0016 assume that `full` passes at a true rate of 0.65 (for power,
  `full-diet` at 0.40). The default fixtures pass nearly always, far from
  that rate.
- `ship`: the 95% t-interval of the paired cost difference excludes zero below
  and the guardrail holds.
- `no-ship` at once: the interval excludes zero above, or the guardrail trips.
  No extra seeds are run.
- Escalation: if the interval includes zero after `--seeds` N seeds (default
  3), the runner prints a new estimate, asks again (unless `--yes`) and runs
  seeds N+1..M, skipping cells that exist, then recomputes. M is
  `--max-seeds` (default 2N; ADR 0010 allows up to 13). If the interval
  still includes zero the verdict is `no-ship`. This happens at most once; a
  rerun with the same run id re-derives the same verdict without new calls.
  `--no-escalate` skips it. Failed cells block escalation and make the run
  exit non-zero; an interval that includes zero then stays `pending` (no note)
  until a rerun retries them. A resumed run runs the offline reliability check
  for escalation seeds too, before the first paid call.
- `inconclusive` (counts as no-ship): fewer than 3 fixtures remain. Checked
  after the offline reliability check, before the estimate and any paid call
  (exit 1), and again on the paired data. `--min-fixtures <n>` lowers the floor
  for tests only; a gate run that way is not valid.
- Turn cap: capped cells (`hitMaxTurns`) are counted per arm in the report.
- Warmup (ADR 0010): before every measured cell the runner makes one
  one-turn `claude -p` call in the cell's own arm config and work dir, so the
  cell's first request finds Claude Code's fixed prefix in the prompt cache.
  The work dir is then emptied and the cell clones its fixture fresh. Warmup
  records go to `<run dir>/warmup/` and enter no pairing, report or gate. A
  failed warmup prints `WARN warmup ...` and the cell still runs. The estimate
  counts warmups at the single-turn price. Each cell records
  `diagnostics.firstCacheRead`; the summary note counts cold starts (0) per
  arm. `--no-warmup` turns it off; runs before ADR 0010 had none.
- Output: raw per-arm table (hidden-test passes, capped cells, cells that ran
  tests, Read chars, re-reads, turns, output tokens), then the gate lines and
  a `Verdict:` line.
  Once all planned cells exist, the summary note goes to `docs/research/` as
  for single-turn.
- Offline replay: `node bench/replay-gate.js [--results <dir>] [--subset <k>]`
  re-judges every committed run, and every k-seed subset of it (default 3),
  under the strict rule and the margin rule, prints the verdict flips, then an
  exact false-alarm and power table for both rules at those pair sizes. Reads
  cells only; no API call. Run it before changing the guardrail.

## Routing proxy

If `ANTHROPIC_BASE_URL` is set, the calls go through that proxy. A proxy with
model routing on changes the requested model, so the run would measure a
different model (ADR 0011: `full` and `full-diet` ran on opus and sonnet in
the b56c077 run). Before any paid call the runner asks the proxy for its
`proxy-status` (answered locally, no upstream call) and refuses when routing
is on, or when the proxy does not answer. The check prints
`Proxy <url>: model routing off (pass-through)`. Unset `ANTHROPIC_BASE_URL`
means a direct run, with no check.

`proxy-status` does not report the model lock. Check it in the proxy log: a
bench run through a pass-through proxy must show no `Model lock:` line, and
every `Routing economics:` line must read `routed=<requested model>
reason=disabled`. The lock defaults to `claude-sonnet-4-6`, so pass
`--lock-requested-model off`.

Run a pass-through proxy for bench runs on its own port, with its own DB so
bench requests stay apart from your other sessions:

```bash
python -m anthproxy --backends anthropic --port 8084 \
  --lock-requested-model off --db-path ~/.anthproxy/bench.db
ANTHROPIC_BASE_URL=http://127.0.0.1:8084 ANTHROPIC_API_KEY=<key> \
  node bench/run.js --kind agentic ...
```

Verify a run in the DB (read-only; `routed_model` must equal the requested
model, and the warm-start check reads `cache_read_tokens` on each cell's
first request):

```bash
sqlite3 -readonly ~/.anthproxy/bench.db \
  "select request_ts, requested_model, routed_model, cache_read_tokens from requests order by id desc limit 20"
```

Do not use `--record-bodies` for bench runs: bodies are stored uncapped.

## Isolation and auth

Each call gets a fresh temp config dir (`0700`, removed on exit, error and
SIGINT/SIGTERM/SIGHUP) holding only the kit's three hooks, the seeded flag, a copy of
the caveman `SKILL.md`, and auth. Your own `CLAUDE.md`, settings, plugins and
hooks are never used, and single-turn `claude` calls run in an empty temp
working directory (agentic calls run in a fixture clone, see above).

- Auth: `ANTHROPIC_API_KEY` from the environment; otherwise a readable
  `<config dir>/.credentials.json` is copied in; otherwise the run stops.
- Skill: `CAVEMAN_BENCH_SKILL_ROOT`, else the kit manifest's `pluginRoot`,
  else `~/.claude` — whichever first contains `skills/caveman/SKILL.md`.
  When an `ultra` arm is selected, that root also needs
  `skills/ultracave/SKILL.md`; other arms do not.

Before any paid call the runner executes each arm's SessionStart hook once
(preflight; a mode arm with empty context aborts, and an `ultra` or
`ultra-no-focus` arm whose context lacks the `ultracave` distinguishing line
from `lib/rules.js` aborts, naming the skill root, ADR 0026) and prints a rough cost
estimate (constants in `lib/estimate.js`).

## Tests

```bash
bats bench/tests/
```

Tests put a stub `claude` (`tests/stub/claude`) first on `PATH`; they never
call the API and need no network: agentic tests clone a tiny local git repo,
and `tests/fixtures.bats` checks the real fixtures' format, pins and plant
patches against local stand-ins (its live check is skipped unless
`BENCH_LIVE_FIXTURES=1`). `bats tests/` does not pick them up, and CI does not
run them.
