# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`ffstartsit` is a CLI that tells you who to start/sit each fantasy week by blending
signals (ECR + Vegas + injury + weather) into a normalized ensemble score, and — its core
product promise — **flags the close calls instead of faking confidence**. It is
built as an ensemble + self-calibration system; the code and docs refer to that
design as **"#7"** throughout (the Signal seam, the results log, and the
`calibrate` command are all "the #7 hook"). Treat `#7` as a design term, not a
dangling issue reference.

## Dev commands

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"          # puts `ffstartsit` on PATH; installs pytest
cp .env.example .env             # then edit; the app reads .env at startup

.venv/bin/python -m pytest                        # full suite (fully offline)
.venv/bin/python -m pytest tests/test_engine.py   # one file
.venv/bin/python -m pytest -k close_call          # by name substring

.venv/bin/python scripts/check-workflows.py       # half of the workflow check
actionlint -ignore 'unexpected key "queue" for "concurrency" section'  # the other half
```

`actionlint` runs shellcheck over every `run:` block, so a workflow edit that
looks fine can still fail CI on shell style. Install it (and shellcheck) or
expect the `workflows` job to be where you find out.

Run the CLI as `ffstartsit <cmd>` (venv active), `.venv/bin/ffstartsit <cmd>`, or
`python -m ff_startsit <cmd>`. CI (`.github/workflows/ci.yml`) runs `pytest` on
Python 3.10 through 3.14; keep changes compatible with 3.10.

**Tests are offline by design** — they run against saved fixtures in
`tests/fixtures/`, never live APIs. Anything that hits the network (ECR/Vegas/
Sleeper/Discord) must be injectable or mockable so the test stays offline; follow
the existing pattern (e.g. `cmd_calibrate`'s `outcome_provider` parameter, fake
signals in `test_pipeline.py`).

CI's `installed-wheel` job runs a **copy of `tests/` outside the checkout**
against the installed package, so a test that reads the repository's own files
(workflows, `pyproject.toml`, `constraints.txt`) must carry
`conftest.requires_repo` and read through `conftest.REPO_ROOT`. It still runs in
every matrix job. Make such a test assert it read something: two pinning checks
once "passed" in that job by globbing an empty directory.

## Architecture

Data flows: **roster provider → pipeline → signals → engine → recommendation →
output/log**. Two ABC "seams" keep the platform and the data sources swappable
without touching the pure engine.

- **`sources/base.py:Signal`** — the primary extension seam. A signal fetches a
  native `raw` value per player and declares `higher_is_better`. To add one:
  subclass `Signal`, register it in `pipeline.build_signals`, and give it a weight
  in **four** places that must stay in sync — the defaults in `config.load_settings`
  and `Settings.weights`, the `FF_WEIGHT_*` env parsing, and `_validate_weights`.
  Nothing in `engine/` changes.
- **`roster/base.py:RosterProvider`** — swappable roster source (espn/sleeper/
  manual), selected by `cli.build_roster_provider` (precedence: `--source` flag >
  `FF_ROSTER_SOURCE` > espn). Every provider returns canonical `Player` objects.
- **`engine/`** (`normalize.py`, `blend.py`) — **pure functions only**, no I/O.
  `normalize.to_0_100` scales each signal within the candidate set; `blend`
  weight-averages the normalized scores. `weighted_final` is the single source of
  truth shared by the live blend and the calibrator.

### Invariants to preserve

- **`Player.key` is the Sleeper player id** and the join key every signal returns
  values against. Signals/outcomes match on this id (ESPN/manual rosters fall back
  to name+position via `data/matching.py`), never on raw names. **Team defenses are
  the exception**: every source names them differently (ESPN `Chiefs D/ST`, Sleeper
  `Kansas City`, FantasyPros `Kansas City Chiefs` under position `DST`, not `DEF`),
  so `player_match_key` keys them on the canonical team abbreviation via
  `normalize_team` and folds `DEF`/`DST` into one position. Don't reintroduce a
  name-based DEF key — the name never matched, which silently cost the DEF slot
  ECR's 0.60 of blend weight.
- **Graceful degradation, never a crash.** A missing signal for a player (bye,
  unmatched, disabled) is dropped and remaining weights re-normalize — the player
  is not penalized. `pipeline.recommend` catches any signal `fetch` exception and
  marks it unavailable rather than failing the run. `publish`/`notify` likewise
  warn-and-continue on Discord failure.
- **Every disk cache goes through `cache.py`, both directions.** A cache is an
  optimization, so no cache operation may be what fails a run — and the two ways
  it can be are easy to hand-roll wrong, which is why the helpers exist rather
  than the four-line idiom at each call site. `atomic_write_text` names its temp
  file with `mkstemp` **per process**: the obvious `path.name + ".tmp"` gives
  every writer the same path, so two commands sharing one `FF_DATA_DIR` race and
  the loser raises `FileNotFoundError` out of an otherwise valid command.
  `read_json_or_none` treats a corrupt file as a miss, because a write
  interrupted by Ctrl-C or a full disk leaves a truncated file, and an unguarded
  `json.loads` then raises on *every* later run until someone finds and deletes
  it by hand — a transient interruption turned into an outage that outlives its
  own TTL (the Sleeper players blob caches for 24h). Don't reintroduce a bare
  `write_text`/`json.loads` pair for cached data.
- **Fail loud-but-graceful on bad config.** Invalid weights (negative / all-zero),
  bad thresholds, and corrupt learned-weights files fall back to defaults with a
  warning (`config._validate_weights`, `_warn`) — they never silently produce an
  all-`None` blend. That includes a value that doesn't parse at all: `config._f`
  warns rather than returning the default in silence, because the range checks
  only ever covered values it *could* parse, which left a typo as the one bad
  input producing no output — and `FF_WEIGHT_ECR=0.6O` with a letter O silently
  restoring the default weight is the likeliest way that bites. One guard there
  covers all eleven numeric vars. **`load_settings` must never raise**, and
  `_apply_scoring_overrides` is why that is stated rather than assumed:
  `FF_LEAGUE_SCORING` used to `raise ValueError` on an entry naming a league
  that isn't configured. That variable exists precisely so the non-sensitive
  half of a league's config can be edited without touching the secret carrying
  its ids — in the workflows one is a repository *variable* and the other a
  *secret*, edited on different screens — so drift between them is the expected
  state, and a rename took every command in all three workflows down on a
  traceback before it read a single ranking. Entries are independent: a bad one
  warns, names the configured leagues, and leaves that league's scoring alone.
- **`config.Settings` is the sole owner of blend weights.** Weight precedence:
  hardcoded defaults < `learned_weights.json` (written by `calibrate --write`) <
  explicit `FF_WEIGHT_*` env. Don't read weights from anywhere else. A learned
  file *replaces* the weight set rather than patching it (`_apply_learned`):
  `calibrate --write` only writes the signals it observed, so merging that subset
  into the defaults left the un-learned defaults standing and delivered a learned
  70/30 as 57/25. A signal the file never names goes to 0; one it names with an
  unusable value keeps its default, since that is a corrupt entry, not a verdict.
- **Close-call flagging is the product**, not decoration. `blend._flag_close_call`
  flags on three conditions and all three must be preserved: the top two finals
  are within `close_call_threshold`; OR a signal ranks the runner-up above the
  leader; OR nothing that carries weight separates the two in its own **raw**
  units (`_flag_raw_dead_heat`). The disagreement condition is deliberately
  *qualified*, not unconditional: the signal must carry at least
  `min_disagree_weight` (`FF_MIN_DISAGREE_WEIGHT`, default 0.15) of total blend
  weight, and the normalized gap must be at least `close_call_threshold`. Without
  those floors a 0.10-weight — or 0-weight — signal flips the flag as readily as
  ECR, and a flag that fires on everything is not a warning.

  The third condition exists because the first two are blind exactly where the
  product needs them most. `normalize.to_0_100` is min-max *within* the candidate
  set and has no minimum-span floor, so with two candidates any nonzero difference
  becomes 0-vs-100: ECR 12.0 against 12.1 renders as a 100-point blowout, and
  `close_call_threshold`, living in that same normalized space, can never trip.
  `compare` is the two-player command. So `close_call_raw_gaps`
  (`FF_CLOSE_RAW_GAP_ECR` 3.0 ranks, `FF_CLOSE_RAW_GAP_VEGAS` 1.5 implied points)
  reads the raw values instead — the only scale that knows a tenth of a rank from
  twenty. It is deliberately **unanimous**, not any-of: a signal with a real
  separation vetoes the flag, because that is an edge and flagging it would be the
  false alarm the other floors exist to prevent. A signal absent from the mapping
  (injury) is a bucketed status with no meaningful continuous scale and
  abstains — it can neither flag nor veto. Weather carries a gap too
  (`FF_CLOSE_RAW_GAP_WEATHER`, 12.0 points of its own 0-100 conditions score) but
  it exists for `flat_signals` below, not for this method, and it is named in
  **`Settings.presentational_gaps`** — the list of signals barred from voting
  here whatever their weight. That list is the point: weather's exclusion used to
  fall out of the weight floor alone, 0.10 against a 0.15 `min_disagree_weight`,
  which made a coincidence between two independently configurable numbers
  load-bearing. Raising `FF_WEIGHT_WEATHER` or lowering `FF_MIN_DISAGREE_WEIGHT`
  silently promoted it to a voter, and the dangerous direction is the **veto**,
  not the flag: this function returns the moment one voter reads a real
  separation, so a 12-point gap on a scale quantized to 5-point steps would
  suppress the warning entirely on the strength of two forecasts one step apart.
  Naming it means the gap can be tuned for the note it actually drives without
  moving what the flag does. Do *not* "fix" this in `normalize.to_0_100` instead: the
  calibrator re-blends logged `normalized` values through `weighted_final`, so
  changing the transform makes every historical row in `results_log.jsonl`
  unreplayable.

  Two more findings from a 2026-09-09 review of live Week 1 output shaped this
  further, both worth not rediscovering. First, `_flag_close_call`'s
  disagreement loop used to let `disagree_exempt` (injury) skip the weight floor
  entirely, so *any* Questionable-vs-healthy split on the top two tripped the
  flag regardless of whether anything else backed it up — 5 of 9 multi-candidate
  groups flagged in one run, most not real coin flips. The exemption now only
  changes what an exempt-but-under-floor disagreement *does*: it still appends
  its note (so it reaches `results_log.jsonl` for later analysis), but it no
  longer sets `close_call` on its own. A signal that also clears the real weight
  floor is untouched — this only demotes the exemption's own bypass. The
  designation itself is never hidden: it is already on the player's own `flags`,
  rendered in every table regardless of `close_call`, and reaches Discord's
  starter alerts whenever that player is the pick. Second, the flag's first
  condition only ever compared the top two overall — rank 1 vs 2 — but in a
  league starting N at a position, the decision that actually sets the lineup is
  rank N vs N+1. So that boundary pair is evaluated too, with its own wording
  ("Last starting spot is a coin flip: X vs Y"), by
  `blend.flag_starter_boundary_pair`. Purely additive to the engine:
  `weighted_final` is untouched, so logged rows stay replayable, and a caller
  that supplies no pair is unaffected.

  Two things about that boundary check are load-bearing. It runs **both**
  conditions the top two get, the raw one included — the normalized threshold
  alone would reproduce the exact blindness this whole section exists to cover,
  since `to_0_100` is min-max *within the candidate set* and so whether the
  boundary pair reads as close depends on the spread of the whole group rather
  than on the two players. Four receivers at ECR 18 / 20 / 20.5 / 21 put the
  WR2/WR3 boundary — half a rank apart, the tightest call on the roster — 16.7
  normalized points apart and silent.

  **Which pair straddles the boundary is a question only the lineup can
  answer**, and deriving it from a starter count instead was wrong in the one
  direction that matters. `report.starter_counts(slots)` excludes flex slots
  correctly — a flex slot has no position to count against, so `starter_demand`
  would divide by nothing — but that leaves the RB pair at RB2-vs-RB3 while the
  FLEX slot is *by construction* filled by the best remaining RB/WR/TE, which is
  that same RB3. The check therefore warned about the player it was about to
  start: **3 of the 4 boundary warnings in the live Week 1 run named a runner-up
  who was in the lineup**, one of them the FLEX pick itself. That is the false
  alarm the weight and gap floors exist to prevent, arriving by a different
  route — and the earlier reasoning here, that a count mismatch "misses a
  warning rather than cutting a starter", had the sign backwards: with a flex
  slot it *invents* one.

  So `report.flag_starter_boundaries` resolves the pair from the built lineup —
  the lowest-ranked player who starts anywhere (his own slot or a flex slot)
  against the highest-ranked one who does not — and hands it to
  `blend.flag_starter_boundary_pair`. A position where everyone starts, or
  nobody does, has no decision to warn about and is skipped. `score_week`'s
  order is therefore **score → pool → lineup → flag → log**, and the log write
  moving last is the load-bearing part: `results_log` captures `close_call` and
  `backtest` buckets its confident-vs-close-call honesty split on it, so writing
  the row before the flag was final would record a warning the report never
  rendered — corrupting the one measurement that checks close-call flagging
  itself. `pipeline.recommend(defer_log=True)` runs every "never log this" rule
  at its existing site and parks the verdict on `Recommendation.loggable` for
  `pipeline.log_deferred`, which clears it so an append-only log can't be
  double-written.

  There is deliberately **no** starter-count fallback left anywhere — not in
  `blend`, `pipeline.recommend` or `detect_conflicts`, and `starter_counts`
  itself is gone. A caller with no lineup (`rank`, `compare`, the waiver pass)
  makes no "last starting spot" claim at all, through the close-call flag or the
  analyst comparison. Guessing the boundary from a count is precisely what
  produced the false alarms, so the parameter that invited it was removed rather
  than left as a trap for a future caller. `flag_starter_boundary_pair` also
  returns early when the pair handed to it *is* the overall top two — a league
  starting one at the position (QB, TE, K, DEF) puts the boundary exactly there,
  and without that guard every such section printed the same coin flip twice
  under two headings.

  The same min-max blindness has a second, purely *presentational* consequence,
  and `Recommendation.flat_signals` is the answer to it. A column can look
  decisive purely because `to_0_100` stretched a trivial raw spread across the
  full range: Week 1 put the #1 back at `VEGAS 0` in two leagues, and nothing in
  the table said whether that was a real fade or half an implied point. So a
  signal that carries a configured raw gap, reads a raw value for at least two
  *scored* candidates, and spans no more than that gap across all of them gets a
  "read with care" line under the table (`render.flat_signal_note`, mirrored in
  `html.py`). It reuses `close_call_raw_gaps` rather than adding a threshold, and
  it asks about the whole candidate set rather than the top two — the dead-heat
  condition already owns that pair. Injury has no configured gap and abstains
  here exactly as it does in `_flag_raw_dead_heat`.

  Weather's own raw values used to make this worse than a blind spot: a 2026
  review found `weather.score_conditions` returning a continuous value rounded
  to 2dp, which contradicts the "bucketed status" premise the flag logic relies
  on to justify weather's abstention there — and, unguarded by a raw gap here,
  let a few mph of forecast noise (Caleb Williams 93.7 vs Ja'Marr Chase 95.5, both
  clear football weather) blend into a ~29-point spread with no warning. The fix
  is two-sided: `score_conditions` now quantizes its result to a 5-point step, so
  near-identical forecasts produce an *identical* raw value and stop moving
  `final` at all rather than moving it by up to weather's full blend weight; and
  weather gained the `close_call_raw_gaps` entry described above so that when a
  real (unquantized-away) spread remains, this method can still call it out.
  Both halves route around `normalize.to_0_100` on purpose — see above.

  **Injury and weather are blended on their own scale** (`Signal.fixed_scale`,
  `normalize.fixed_0_100`), found on HailMeowy's Week 9 WR table: Keon Coleman,
  FantasyPros' WR53 and the lowest of five, ranked third at 40.0, every point
  of it from team context. Both signals' raw values already *are* absolute
  0-100 scores (availability 100/75/35/0, conditions on 5-point steps), so
  min-max added nothing but distortion: a 5-point weather gap between two
  clear games became a full 0-vs-100 swing, and Questionable-vs-healthy cost
  injury's whole weight instead of a quarter of it. Together they outweighed an
  18-spot consensus edge. Now a `fixed_scale` signal's raw value is its
  normalized value (clamped), the blend says which via `fixed_scale=`, and
  `Recommendation.flat_signals` skips those columns, since an absolute column
  cannot overstate its gap. ECR (a rank) and Vegas (implied points) stay
  min-max: in their units there is no absolute 0-100 to read.

  This is deliberately **not** a change to `to_0_100`, which is untouched and
  pinned (`tests/test_fixed_scale.py`). What does change is what gets *logged*
  for these two signals from here on: rows before this change carry min-max
  injury/weather `normalized` values and rows after carry absolute ones.
  Replay is unaffected (each row re-blends the values it logged, under the
  weights it used), but a grid search over a corpus spanning the change mixes
  the two scales for injury and weather. It was made mid-2026, when the corpus
  was still under the `calibrate --write` floors; if a later fit looks odd on
  those two weights, that boundary is the first place to look.

  **Team defenses read the opponent's Vegas total** (2026-11-15). Vegas used
  to give every player his own team's implied total, higher is better, which
  for a defense is backwards: the Chiefs' high total said nothing about how
  many points the Chiefs' defense would allow. `VegasSignal.assign` now gives a
  defense (`matching.is_defense`) the **negated** opponent implied total
  (`opponent_totals_by_team`), keeping one `higher_is_better`. Defenses are
  only ever normalized against defenses, so the sign is safe for the blend,
  and `_flag_raw_dead_heat` compares absolute differences. The number a reader
  sees is the real one: the note reads `opp implied 24.5`, and
  `SignalValue.display` (display only, never logged) is what the dead-heat
  note prints instead of a bare negative. The same **corpus boundary** as
  above applies: logged DEF `vegas` raw values before 2026-11-15 are the
  team's own total and after it the negated opponent total, so their
  `normalized` values rank defenses in opposite directions across the date.
  Replay is unaffected; a fit spanning it mixes the two for DEF rows.

### The self-calibration loop (#7)

Every `rank`/`compare` run appends a row to `.cache/results_log.jsonl`
(`results_log.py`) capturing candidates, each signal's raw + normalized value, the
weights, and the pick. `publish`/`report` do the same under an explicit `--log`;
whole-roster passes stay opt-in because a scheduled run scores every position
every week and would otherwise swamp the corpus with decisions nobody acted on.
`calibrate` (`calibrate/`) reads that log back
(`log_reader.py`), joins it to **actual** weekly points from the free Sleeper
stats endpoint (`outcomes.py`), and grid-searches the weight simplex
(`learner.py`) by pairwise ranking concordance — **re-blending the logged
`normalized` values, never re-fetching**. It refuses to `--write` when current
weights already tie the grid best, or when the corpus is too thin.

**"Thin" is three floors, not one** (`--min-pairs` 30, `--min-decisions` 5,
`--min-weeks` 3), because pairs alone cannot tell one week from ten: a single
nine-player ranking yields 36 correlated pairs off one slate, one injury report,
one weather system, and used to clear a pairs-only gate on its own. `min_weeks`
is the floor carrying the meaning — a `publish --log` pass adds decisions fast but
only ever one week at a time. `CalibrationResult.shortfalls` names which floor
fell short, since "gather more data" doesn't say what to gather. This matters
more than it looks: because a learned file now *replaces* the weight set, a
premature `--write` zeroes every signal the log happened not to contain rather
than merely diluting it.

**Clearing the floors is not enough to write either: the fit must hold up out
of sample.** Four signals at step 0.05 is 1,771 trial vectors, and the best of
that many beats the current weights *in sample* on almost any corpus, noise
included. So `calibrate` also runs leave-one-week-out validation
(`learner.holdout`): for each week, fit on every other week (`grid_best`) and
score the held-out week, the current weights scored on the same week.
`--write` requires the mean held-out gain to reach `--min-gain` (default 0.02)
**and** the per-week gains to be consistent: their mean at least
`MIN_HOLDOUT_T` (2) standard errors above zero (`holdout_shortfall` says which
failed). The consistency half is not decoration. In simulation (40 pure-noise
corpora, 8 weeks x 3 decisions x 4 candidates) the mean alone let about a third
write: one extreme vector wins every fold, so in-sample luck carries straight
into the held-out score. With both, 2 of 40 wrote, while a strong real signal
wrote 40 of 40 (`tests/test_calibrate_holdout.py` pins both rates). A weak but
real signal writes about half the time and waits for more weeks, which is the
right direction to err: a learned file replaces the whole weight set.

`dedupe_decisions` (`log_reader.py`) collapses rows sharing `(season, week,
scoring)` and the same candidate keys — the Thursday and Sunday passes over one
week are one piece of evidence, not two — keeping the latest, since a repeat run
has fresher injury and weather reads. Both `calibrate` and `backtest` apply it;
duplicates would otherwise inflate the write gate and the honesty numbers alike.

Rows carry a **`league`** (`Settings.league_label`, written per league by `cli`),
but it is provenance and deliberately **not** part of that identity tuple. Two
leagues at the same scoring putting the same players against each other in one
week saw one slate, one injury report, one weather system — counting them twice
is the exact inflation dedupe exists to prevent. Season is still inferred from the
row timestamp (`season_from_ts`); `league` is stored because the log is
append-only, so a field not written is one no later analysis can recover.

The label reaches the log through the **per-league `Settings` copy**, and that
copy is now made *unconditionally* in `cli._league_context`, `_league_bundles` and
`_waiver_bundles`. It used to be `lsettings = settings` unless a league's scoring
differed from the global — fine while scoring was the only per-league field, and
wrong the moment a second one rides along: every same-scoring league would share
one `Settings` object and log whichever label was written last.

**Four kinds of run are never logged**, all for the same reason — the row would
not mean what it claims, and the log is append-only: preseason sample runs
(`pipeline.py`), the pooled FLEX pass (`rank_pooled`), any run where a signal
served a week other than the one requested, and a lone candidate
(`Recommendation.unranked`). The week mismatch is `ECRSignal.
served_wrong_week`: the keyless scrape has no week selector, so `--week 5` returns
current-week ranks. Show the ranking, warn, withhold the row — a warning the user
scrolls past is enough for a table they're reading now, not for a row that would
mislead every future calibration.

The lone-candidate case is the one where it is worth being precise about *what*
goes wrong, because the obvious answer is wrong. Both consumers already refuse
these rows on their own — `learner.join_outcomes` and `backtest` each require two
joined candidates — so they never inflated `--min-decisions` or the hit-rate, and
`tests/test_calibrate_floors.py` pins that, including for the 30-of-62 such rows
already sitting on the `calibration-data` branch, which no later guard can
retract. Not logging them is about the **corpus meaning what it says**: a log
whose row count is twice its evidence misleads the human reading it to decide
whether there is enough data to calibrate on. Don't "fix" the old rows by
rewriting that branch — the readers already handle them, and the log is
append-only on purpose.

The corpus survives scheduled runs on a `calibration-data` orphan branch
(`weekly-report.yml`, and `chatops.yml` for `/rank` and `/compare`, the
decisions the owner actually asked about), since `.cache/` dies with the
runner. Note `results_log.jsonl` is gitignored as cache everywhere else, so
that push needs `git add -f` — without it the step silently succeeds and
persists nothing. The two workflows are in different concurrency groups, so
the branch can move between a run's restore and its push:
`scripts/persist-decision-log.sh` therefore appends only the rows the fetched
branch doesn't hold (a row is its exact text; each carries its own timestamp)
and retries a rejected push from a fresh fetch, rather than copying the local
file over the branch, which would erase the other run's rows. Nothing
runs `calibrate --write` from CI; fitting weights on a cron is what the floors
above exist to prevent.

`backtest` (`calibrate/backtest.py`) is the read-only companion: it replays each
logged decision under **the weights that run actually used** (`Decision.weights`),
joins the pick to the same Sleeper outcomes, and reports top-pick hit-rate plus a
**confident-vs-close-call hit-rate split** — the honesty check on close-call
flagging. It reuses `weighted_final`, the `OutcomeProvider` seam, and `load_decisions`;
it never writes weights. The pick is decided **before** outcomes are joined
(highest blended final among the scored candidates): joining first and taking
the best of whoever had points promoted the runner-up whenever the pick was a
late scratch, scoring a decision the tool never made. A pick with no points
while another candidate in the decision joined goes to
`BacktestResult.pick_did_not_play`, reported on its own line and excluded from
every hit-rate; a decision where nobody joined is simply unjoinable.

The honesty split buckets on **which check fired**, not on `close_call`
alone. `close_call` is one boolean that the last-starting-spot check sets too,
and that check says nothing about the top pick, so a confident pick with a
tight boundary used to land in the close-call bucket. Every place that sets
the flag now also records its kind on `Recommendation.close_call_kinds`
(`"top"`, `"boundary"`; `blend._mark_close_call`), the log row carries it, and
`backtest` buckets on `"top"` when a row has the field. Rows written before it
existed read as `close_call_kinds=None` and keep the old bucketing; renderers
still read `close_call` alone.

`sources/experts.py` is a **setup helper, not a signal** — it resolves analyst
names to the FantasyPros expert ids `FF_PREFERRED_EXPERTS` wants.

*Discovery* (`ExpertFinder.directory`) reads `expertGroupsData.expert_data` off
the ranking page `ecr.py` already fetches: a JSON array of every expert the site
can serve, each `{"id", "name", "site"}`. Extraction is bracket-matched
(`_json_array_at`), not regexed — the array holds 80-odd objects whose strings
contain brackets, and `.*?` stops at the first `]` inside an image URL. It
replaced a name-as-URL-slug scheme that read an id off
`/nfl/rankings/<name>-consensus-rankings.php`: that went quiet when the markup
moved, and because every failure path returns `None` rather than a guess, the
command degraded into printing manual instructions and nothing else. Prefer a
*ranking* page over a staff directory — an expert listed there is by
construction one whose ranks can be asked for.

The directory is also what makes three failures distinguishable, and they render
to a user as the same missing section: **a dead id** (absent from the
directory — no key and no retry will help), **a mislabeled id** (present, but
another analyst's — it returns real, plausible numbers under your journalist's
byline, which no ranking comparison can catch), and **a live id this transport
cannot filter to**. That last one is the normal case: the public rankings page
applies its expert filter in the browser and serves the same consensus whatever
`filters` asks for, so per-journalist ranks need `FANTASYPROS_API_KEY`. The old
`verify_experts` called it "the id is wrong", which sent the user to re-derive
the one thing that was already correct — so `ExpertCheck.id_ok` now carries
whether the directory vouched for the id, and the *remedy* the command prints
keys off that rather than off the mere fact of failure.

Two live findings worth not rediscovering: as of the 2026 season FantasyPros
lists ~140 weekly NFL rankers (~80 in preseason — the count moves week to week
and grows as the season starts, which is why the directory is read rather than
pinned, and why no test asserts a number), Justin Boone is 317, and **no CBS analyst
is in the list at all** — Jamey Eisenberg and Dave Richard cannot feed this section by any
id. Their Tuesday waiver *columns* come from `waivers/columns.py`, a different
scrape entirely, and are unaffected.

**Do not "solve" the CBS pair by scraping CBS's own rankings pages.** They look
like the obvious answer — `/fantasy/football/rankings/ppr/RB/jamey-eisenberg/`
exists and returns 200 — and they are a trap, measured 2026-09-08: every slug
serves *byte-identical* data. Eisenberg, Dave Richard, `consensus`, and a
`not-a-real-analyst` slug invented on the spot all return the same ranking with
the same fingerprint, because the per-analyst filtering happens client-side in
JavaScript and the server ships one consensus document to every URL. Only a
handful of rows are even server-rendered. The page also links internally to
*different* slugs (`jameye`, `drichard`) that behave the same way.

That shape fails **open**, which is what makes it worse than having no source:
a dead or misspelled slug is indistinguishable from a working one, so the
scraper would publish CBS house consensus under a named byline forever and
nothing in the response could catch it. It is the identical failure to the
`44`/`45` ids this section already removed, and the exact case `_matches_filters`
fails closed to prevent. A `columns.py`-style name-matching inversion does not
rescue it either: that trick guards against *invented* names, and here every
name is real — it is the attribution that is false. If CBS ranks are ever
wanted, the only honest route is a data endpoint that names the analyst in its
response, so the fetcher can fail closed the way both ECR transports do.

**That route exists, and `boards/cbs.py` uses it** (found 2026-11-02). The
*consensus* page, `/rankings/<ppr|standard>/<POS>/weekly/` with no slug, is one
server-rendered table carrying every analyst's rank in its own column, and its
header **names** each analyst in column order (Eisenberg, Richard, Cummings).
`RK` is their average, sorted. So that page is attributable where the slug pages
are not, and the parser fails closed: no named analysts, a row whose analyst
cells don't match the header count, a title naming another position, or (for
PPR) a title without "PPR" refuses the page. The page never states its week,
so `week_mismatch` checks its matchups against the schedule. CBS has no
half-PPR list; its `half-ppr` URL serves an analyst-less table, so half-PPR
leagues read the PPR list under a "(PPR)" header. The slug pages above are still
a trap, and the FantasyPros statement stands: no CBS analyst is in *that*
directory.

`ecr._matches_filters` is the guard underneath all of that, and it **fails
closed on both transports**, including when the response names no `filters` at
all. A response that doesn't say which experts it covers is not evidence that it
covered the one requested, and the cost is asymmetric: consensus served in place
of one analyst is real, plausible numbers under the wrong byline, while a false
negative costs one omitted section. The API path used to skip the check whenever
the key was absent (`"filters" in payload and not _matches_filters(...)`) while
the scrape path failed closed — and `JournalistFetcher._warn_if_filter_ignored`
cannot cover that gap, because it needs two experts returning identical ranks to
compare, which is exactly the single-journalist config that is left once the
dead ids are dropped.

### Expert boards (`boards/`)

The side-by-side layer: each trusted source becomes one column beside the blend
in every position table (terminal, Markdown, HTML), via one set of helpers in
`output/board.py`. A board is **display data, never a `Signal`**. It has no
weight, the "four places" rule doesn't apply, and nothing it holds reaches
`notes` or `results_log.jsonl` (`tests/test_boards.py` pins both). The plan and
the verified shape of every source page live in `docs/EXPERT_BOARD_PLAN.md`.

- `ExpertSource` (`boards/base.py`) is the seam for new columns. Sources **fail
  closed** on attribution and **never raise** for I/O; a missing list is an
  `unavailable` reason with its own wording.
- `fantasypros_weekly` costs no request: the `ecr` signal's raw value already
  *is* the FantasyPros positional rank. It's built from per-position recs only,
  never the pooled FLEX pass, whose raw value is a cross-position rank.
- `cbs.py` adds three boards (CBS consensus, Eisenberg, Richard) when
  `FF_ANALYSTS` includes `cbs` (it takes a comma list: `boone,cbs`). One
  `CbsFetcher` is shared across leagues and caches each page for an hour. See
  the CBS paragraph above for why this page is attributable.
- **Waiver-column quotes come from the board's own sources** when the board is
  on: `ArticleBoardSource.mentions` runs `columns.extract_mentions` on the
  article the board already fetched, so a column is downloaded once, and the
  quotes render under the board ("Why, in their words") instead of a separate
  "What the writers said" section. Each source defines its own `body_region`,
  and that matters: on Yahoo the first `<article>` is only the page header, so
  the old `ColumnFetcher` path (still used when the board is off) found almost
  nothing of Boone's, and the rest of the page carries "Recommended Stories"
  headlines that name players. Boone's region is his first section heading
  through his drop list; Eisenberg's is CBS's `<article id="Article-body">`.
- Discord carries only FP, Boone and the CBS average, as one comparison line
  per close call (`close_call_comparison`); every other renderer shows every
  board.
- Sample (preseason fill) runs get no boards (`Recommendation.sample_data`).
- `section_boards` drops a column that reads nobody in that section, so a
  missing list doesn't print a column of dashes in every table.
- Every request sends `net.HEADERS`, a plain `ff-startsit/...` identity. Don't
  reintroduce a browser User-Agent (`tests/test_net.py`), and don't add
  "compatible;" to it: CBS answers 406 to that token.
- Every default session comes from **`net.session()`**, which sends those
  headers and retries connection errors, 429 and 5xx up to `RETRY_TOTAL` (3)
  times with a short backoff, for **GET and HEAD only**. Nothing is cached
  between Actions runs, so before this one 502 at the moment a scheduled run
  fetched cost that run the source. Never retry a POST: the Discord webhook
  is one, and a POST that reached Discord but failed on the way back would
  post twice. `Retry-After` is ignored so a run can't sleep for as long as a
  server asks, and exhausted retries return the last response so each caller's
  own status handling still runs. Don't build a bare `requests.Session()`
  (`tests/test_http_retry.py` checks); keep every `session=` parameter so
  tests stay offline.

### The Tuesday expert board (`boards/writers.py`, `waivers/board.py`)

`waivers` adds a **"What the writers say"** table per league: every free agent
that Boone's waiver column, Eisenberg's waiver column or either trade chart
(Richard's, Boone's) names, with each writer's reading side by side (Boone's
positional rank, tier and FAB bid; Eisenberg's priority and FAAB %; each
chart's value and rank by value), FantasyPros' overall ROS rank, and what this
tool's own pass decided ("add (drop X)", "also consider"). A free agent only a
chart lists still gets a row — that is how a valuable player another team cut
reaches the board — sorted below every writer recommendation and folded unless
the tool acted on him. Boone's chart joins as a column from the `chart_sources`
the pass already fetched (`_attach_expert_board`); on a Tuesday, before it
posts, it is left off rather than printed as a column of blanks, and
`WaiverBundle.board_pending` says why under the board.

**Column headers carry the kind of reading** (`ExpertBoard.header`, from
`kind`): "Boone Wk" (weekly ranks), "Boone WW" (waiver column), "Boone ROS"
(trade chart), likewise "Richard ROS", "Eisenberg WW", "CBS Wk", "FP Wk". One
writer can fill three columns, and a bare "Boone" over each is how the trade
chart that decided Dulcich's add was invisible on the page beside a "Boone"
column that was his waiver column. Sentences keep the bare `short` ("Richard's
trade chart values ..."). A test fake standing in for a source must set that
source's `kind` (`tests/_kinds.py`), or a chart renders as a weekly list. `FF_ANALYSTS=boone` enables Boone's column
and `cbs` enables Eisenberg's and Richard's. It is a board, so the rules above
hold: no weight, no add/drop/bid it creates or moves
(`test_board_changes_no_add_or_drop`), nothing in `results_log.jsonl`.

**The one exception is a veto** (`waivers/endorse.py`, chosen in the Week 9
review). The boards can *remove* an add the blend would have made, never make,
reorder or re-price one (`test_the_veto_only_removes`):

- **Skill players** must be on a writer's radar: RB/WR on a trade chart
  (Richard's or Boone's) or named in Boone's or Eisenberg's waiver column; QB/TE
  on a trade chart, because a league starts one of each and a QB or TE no chart
  values is a one-week streamer (Malik Willis was on none).
- **The charts' values decide a skill-player swap** (`Endorsements.value_veto`).
  Being *on* a chart is a low bar: "Greg Dulcich, drop Jadarian Price" cleared
  it at Boone's TE23 (value 6, near the foot of his TE chart) while Boone
  valued Price 26 and Richard listed only Price. Every chart read at *both* positions votes for the player it
  values higher (listing only one backs him; neither abstains); the pairing is
  held back when more charts prefer the drop. Per pairing, like the K/DEF rule,
  so the add may still take a drop the charts value less. Trade charts are the
  one cross-position scale this tool reads that was made for this comparison;
  values are never compared *across* charts. `Endorsements.charts` merges the
  two reads of Richard's chart (pool-only for the board, every roster for the
  value sheet): keeping only the first read lost every rostered player's value,
  i.e. the drop side of this comparison.
- **K/DEF** are judged pairwise against the player they'd replace, on this
  week's CBS consensus and Boone's weekly list (`cli.kdef_weekly_boards`). The
  swap is held back when more of the experts who ranked either player prefer
  yours; a tie goes to the blend. An expert listing only one of the two prefers
  that one. A bye-week stream is never vetoed: no ranking argues for a player
  who can't score.
- **No reading is the blend's call, not a veto.** A chart not read at that
  position, no column read, no weekly K/DEF list: the add stands and its reasons
  say "the blend's call". An expert who wasn't read is not one who disagreed.
- **A veto is always visible**: `WaiverBundle.held_back` renders as "Held back:
  the experts don't back these" on the page and in the issue, and as a "Held
  back:" line of the Discord card's "Your moves". A row that silently went
  missing would be the distinguishable-failures bug again.

Because the veto needs the boards before the pick, `build_bundle` now fetches
the writer boards, the charts (`chart_sources`, over every candidate so the
values sheet reuses them via `build_sheet(boards=...)`) and the weekly K/DEF
lists (`weekly_boards`) *before* `pick_adds`. `bundle.stream_rows` is the
K/DEF comparison table: your K/DEF and up to `STREAM_TABLE_ROWS` add candidates
at the position, with blend score, FP, CBS and Boone side by side.

- **Discovery and attribution** go through `boards/articles.py`: a link must
  name the week, and the article's JSON-LD byline, week, season and kind
  ("waiver wire", "trade chart") must all verify. Boone also writes a *college*
  waiver column titled by week, which is why `never=("college",)` exists.
- **Parsing fails closed.** Each parser raises on a page it doesn't recognise
  ("layout not recognised"), and the page shapes are pinned by trimmed live
  fixtures in `tests/fixtures/boards/` (prose removed). Trim prose, **never markup**:
  `richard_trade_chart.html` had CBS's `TableBase` wrapper divs and `<tr>`
  classes stripped, so `parse_richard` passed its tests while every live Week 8
  and 9 read failed as "layout not recognised" and the Richard column, his
  value veto and his half of the values sheet went dark.
  `richard_trade_chart_live.html` keeps the live markup. Specific shapes worth not
  rediscovering: Eisenberg's per-card position label can be off-offense (Travis
  Hunter is "CB"), so it falls back to the section's majority; Boone puts two
  players under one heading with one table ("$9/$4"), split in heading order;
  Richard's QB column depends on passing-TD points and superflex, and the other
  positions have non/0.5/PPR columns, so half-PPR is covered.
- **Rows are this league's free agents only.** Sources are handed the pool, so a
  rostered player never appears as a pickup. Ranks print with their position
  ("RB1") because the table mixes positions; FP ROS is overall ("#88").
- **"Not posted yet" stays distinct from "broke"**, and since an author page
  lists only recent pieces, a missing link says both possibilities ("not posted
  yet, or too old to be listed").
- **Discord gets the lead rows**, not the full table: the rows
  `board.board_visible_keys` picks (the same ones the page shows first and the
  issue shows above its fold), with "N more players the writers named are on
  the page" linking that league's tab. Still one message per league in
  25-field embeds, chunked by characters as well as fields: one embed of 25 long
  fields can exceed the 6000-character message limit by itself. The board goes
  out **once a week**, with the first post; later runs never resend it.
- **The retry gate.** The digest ends with an invisible
  `<!-- ff-board season week mode read=... -->` marker, written on every
  digest, boards on or off (`read=` when nothing was read). Scheduled runs
  pass the newest open waiver issue's text as `--since`, and publish (Discord,
  issue, Pages) only when nothing is published for that season, week and
  **mode** yet or this run read a writer the published report didn't. Mode
  (`WaiverBundle.mode`: `preseason`, `rehearsal`, `live`) is in the identity
  because with nothing read all three are "Week 1" with the same read list,
  and a refusal or rehearsal already posted would suppress the live report.
  The values sheet records `read` per chart position (`boone_trade_values:TE`),
  since Boone's charts post one at a time, and the waiver digest does the same
  for his chart on the writers' board (`board.PER_POSITION_SOURCES`): the
  trade-value veto lets a newly found TE chart change the claims, and as one
  bare id the retry that found it read the same marker as the partial run and
  was suppressed. Richard's chart is one article and stays one id. The marker also records the weekly
  K/DEF lists per position (`cbs_consensus:K`, `boone_weekly:DEF`,
  `board.weekly_read`), counted only where the list ranked a player in the K/DEF
  table: both post Tuesday evening, between the first pass and the retry, and
  since they can veto a streaming swap, a retry that newly reads one is news.
  **FantasyPros' freshness is in it too.** Most rankers publish Wednesday or
  later, so the Tuesday consensus is thin (Week 9's page read 10 experts on
  Tuesday evening) and early enough can still be last week's. The scraped page
  states both (`ecrData` `week` and `total_experts`; `ecr.page_meta`), and the
  page's week now beats the calendar's guess for `served_wrong_week`.
  `WaiverBundle.freshness` says so on the page (a plain note, deliberately not
  `caveat`, which suppresses the empty-section explanations), and the marker
  records `fantasypros_week` (page on the requested week) and
  `fantasypros_full` (consensus at `FF_ECR_MIN_EXPERTS`, default 30), so a retry
  that finds a fuller consensus republishes.
- **Wednesday posts to Discord only if the adds changed.** Every waiver digest
  carries a second marker, `<!-- ff-adds season week sig= -->`, a hash of each
  league's (add, drop) claims (`board.adds_signature`). `values.yml`'s waivers
  rebuild runs with `--discord --adds-changed-since` against the waiver issue:
  same claims, no message; changed claims, a summary-only "Wednesday update"
  (no expert board) and a comment on the waiver issue, so the 02:30 UTC retry
  compares with the update rather than sending it twice. `workflow.py
  adds-changed` is the same decision, for the comment step.
  **Later Tuesday runs follow the same rule on Discord.** A retry with news
  (`report_has_news`) still updates the issue and the page, but when a report
  for that season/week/mode is already out (`board.published_before`) it posts
  to Discord only if the claims changed, and then only the summary with an
  "**Update:**" line, never the board again.
  **A later post never re-posts the whole report to the issue.** Both
  `waivers.yml` (when the week's issue exists) and `values.yml`'s Wednesday
  step replace the issue **body** with the new full report (GitHub keeps the
  edit history, and the body stays the week's one complete record) and comment
  `workflow.update_note`: what was newly read, whether the claims changed (and
  then each league's "Your moves"), a page link, and the markers. The markers
  are the delicate part: the gates read body + every comment, and replacing the
  body drops its `ff-board` markers, so the note **carries the earlier ones for
  that week** forward (`has_news` compares against everything published), and
  ends with this run's `ff-adds` marker because `adds_changed` reads the latest.
  The refresh is gated on **its own record**, not on the values report's news:
  once a refresh is rebuilt *and deployed*, a comment on the values issue
  carries `<!-- ff-waivers-refreshed season week -->`, and `workflow.py
  refresh-needed` runs it again on the retry whenever the issue lacks it — that
  retry may find no new charts, and gating on chart news left Tuesday's page
  standing after a failed first refresh. The marker is posted only after the
  Pages deploy succeeds: recorded before it, a failed restore or deploy left
  the retry believing the refresh had landed. The site deploys when either has
  something, and when only the refresh justifies it the **published**
  values.html is restored rather than this run's, which had nothing new and may
  have read fewer charts than the page it would replace. That is
  `restore --prefer-live values.html`, and this run's page stays the
  **fallback**: on a 404 (never published, e.g. the first run's deploy failed)
  it is kept rather than deleted with nothing to restore, which deployed the
  site with no values page and recorded the refresh as done. A manual `boone_chart`
  URL is passed to both passes (`waivers --boone-chart`), so the waiver page and
  its veto read the same charts the values page does. Manual runs always publish. The decision
  is `waivers.board.report_has_news`, shared by `cmd_waivers` and
  `workflow.py news`.

### The analyst comparison (`sources/analysts.py`)

`FF_ANALYSTS=boone` annotates the start/sit report with where **Justin Boone**
would set the lineup differently. Like `sources/journalists.py` it is an
*annotation* layer, **never a `Signal`**: no blend weight, the "four places"
rule does not apply, `_validate_weights` is untouched, and nothing it produces
reaches `notes` or `results_log.jsonl` — `Recommendation.analyst_conflicts`,
`analyst_note`, `analyst_ranks` and `analyst_name` are all display-only.

It exists because the FantasyPros per-expert path cannot serve this. Those ranks
are a **paid** product: the free tier 403s on the consensus endpoint and the
public page filters in the browser, so `experts --verify` can confirm Boone's id
(317) is valid and still get nothing back. Yahoo publishes his own weekly lists,
and this reads those.

Attribution **fails closed**, the same standard `ecr._matches_filters` holds and
for the reason the CBS trap above documents: the widget response must name Boone
as its *sole* contributor (`expert_names == {contributor: 'Justin Boone'}` and
`total_experts == 1`) or it raises rather than returning plausible numbers under
the wrong byline. Article discovery is scoring-aware (separate Half- and
Full-PPR lists, cached separately) with K/QB served by universal lists that have
no PPR variance, and the page cache is keyed per `(week, url)` so a second week
in one process cannot serve the first week's article. Every failure arm carries
its own reason, and `not_published_yet` distinguishes the one that is
position-specific — he has not posted *that list* yet — from the ones that are
identical at every position and therefore belong in Data status once rather than
repeated under every table.

**A parse failure names its check, and is remembered briefly.** Week 9's run
read every Boone list except one per scoring as "rankings table could not be
parsed". FantasyPros stamped all of them `last_updated_ts` 01:10:44 UTC, the
run fetched at 01:11:50, a check at 01:22 still failed, and every read from
01:23 on (64 in a row) parsed. So the likeliest cause is lists served
half-updated just after a republish, and the bare reason could not confirm it.
Now each check raises `PARSE_REASON (detail)` ("count says 31, list has 30",
"rank 2 for X repeats or is out of order"), a failure within
`REPUBLISH_WINDOW` of the publish stamp says so (`republished_note`), and a
cached failure lasts `FAILURE_TTL` (10 minutes), not `TTL`: three hours of
remembered failure turned a few-minute blip into an afternoon without the
column. Nothing is cached between Actions runs, so a scheduled pass already
retried on its own; the short TTL matters for local and back-to-back runs.

Two rules about what it may claim. `engine.analyst.detect_conflicts` compares
the top two, and the **boundary pair only when a caller hands it one**
(`boundary_pair`) — resolved from the built lineup by
`report.flag_starter_boundaries`, never from a starter count. A count cannot see
a flex slot, which is how "Justin Boone would flip your last starting spot"
reached a live report about two players who were *both* in the lineup; see the
close-call section above. And the markdown renderer escapes with `md_cell`,
**not** `html.escape`: running the markup escape there shipped `D&#x27;Andre
Swift` into a live GitHub issue, and every test fixture being named
`Alpha`/`Bravo` is why nothing caught it — apostrophe names are common enough
(D'Andre, Ja'Marr, De'Von) that `tests/test_report_markdown.py` now pins one.

**Yahoo changed the embed in Week 11 of 2026.** The `rankingPro` widget (a
URL plus `proFilters`/`expert` fields) became a `sports-player-card` node with
`module-type: fantasyPro` and only a `meta-data` string
(`sport:NFL;positions:QB,RB;scoring:HALF;experts:317;week:11;year:2026;`).
`widget_nodes` accepts both and `card_sets` reads the card, failing closed on
every field because it has no URL to cross-check. The partner request and the
sole-contributor check are unchanged. Until then every Boone list read "scoring
of the linked list could not be resolved", and the K/DEF table on the waivers
page showed a blank Boone column with no reason, under a freshness note that
called it current. Now `WaiverBundle.stream_unavailable` puts each empty
column's reason under that table, and the freshness note names only the K/DEF
lists that actually ranked someone.

`cli._annotate_analyst` carries the comparison to `rank` and `compare`, which
call `pipeline.recommend` directly rather than `rank_each_position` and so
showed nothing while the digest beside them flagged a disagreement — the same
one-renderer-missed-the-fix gap `cmd_lineup` had. `compare` gets it **only when
every candidate shares a position**: Boone's lists are per-position, so "his
RB11 beats his WR6" compares two different rankings, the identical
non-comparability `rank_pooled` exists to solve for ECR.

How it renders changed with the boards: Boone's ranks are a column
(`boards/boone.py`), so a **material** conflict marks his rank on the player he
would start (`render.ANALYST_MARK`, ▲) and keeps one plain line under the table
(`render.conflict_lines`), and a minor inversion gets no sentence at all,
because the column already shows both ranks. It used to be a callout box above
the table plus a "within N spots" note below, which repeated the numbers now in
the column. And this transport **no longer feeds the Preferred journalists
section**: it used to (`_analyst_journalist_view`, removed), which printed
Boone's same ranks a second time beside his column. That section is now only
the paid FantasyPros per-expert view.

### Game context (schedule)

`sources/schedule.py:ScheduleProvider` resolves the week's fixtures once (keyless
ESPN scoreboard) and is **shared** by every signal needing game context — it is
not a `Signal`, has no blend weight, and is exempt from the "four places" rule.
`venue_for` decides where a game is played: the feed's per-game `indoor` flag
wins, then a known neutral-site venue by name, then the home team's stadium, then
`None`. It returns `None` rather than guessing, because a wrong forecast presented
as fact is worse than a missing signal — a missing one just re-weights the rest.

The neutral-site table (`data/stadiums.py:NEUTRAL_VENUES`) is keyed by
**`_venue_key`, which strips accents as well as punctuation**, and that is
load-bearing rather than tidiness: ESPN writes the same venue both ways across
seasons and endpoints (`Santiago Bernabéu` in the 2026 scoreboard, `Santiago
Bernabeu Stadium` in an earlier one), and a lookup keyed on raw codepoints reads
those as unrelated venues. The miss is silent — it falls through to `None` and
the weather signal reports an unknown venue for a stadium sitting in the table.
Where one venue is listed under two names, both entries must agree about the
roof: the feed's `indoor` flag wins in `venue_for`, so these are consulted only
when the feed is silent, and one entry answering "outdoor" would send a forecast
request for a game played under a closed roof. The table covers all nine 2026
international games, pinned by `tests/fixtures/espn_international_2026.json` (a
saved public scoreboard response) — the point of that fixture is that every key
is a *name ESPN was observed to use*, not a name someone guessed. Melbourne is
the one that taught this: it was missing for Week 1, which is why both sides of
Rams–49ers read `weather: venue unknown` in live output.

`WeatherSignal` therefore scores *games*, not teams: both sides of a matchup share
one forecast and one lookup, read at the actual kickoff hour (`timezone=UTC` end
to end, so there is no local-time or DST arithmetic anywhere). With no schedule,
no kickoff, an unknown venue, a failed fetch, or a forecast that doesn't reach the
game, it is unavailable — and each of those arms carries **its own note**
(`_compute_game`; "no schedule" and "not scheduled" come one step earlier, in
`is_available` and `fetch`). They all render as the same blank column, but they
are different things to do about it: file a stadium, wait for the schedule,
retry, or wait for the week. Week 1 showed both sides of one matchup reading "no
forecast" with nothing to say which it was — the same "distinguishable failures
rendering identically" bug `no_trades_reason` and the lone-candidate note each
fixed elsewhere. Note a roofed venue is *not* one of these: it scores
`DOME_SCORE` without a network call, so a dome never reads as a failure. There is
deliberately **no** fallback to "the windiest day in the horizon" — that invented
risk from weather unrelated to the game.

`VegasSignal` uses the same provider to filter events: the odds endpoint takes no
week parameter and returns every upcoming game, so once next week's lines post a
team appears twice. `games_for_week` matches on the (home, away) pair, falling
back to the kickoff window and then to `implied_totals_by_team`'s
first-occurrence-wins, which given the API's kickoff ordering keeps the sooner
game. Unlike weather, Vegas still works without a schedule — it just filters less
precisely.

The odds payload is the one fetch here that is **disk-cached** (`ODDS_CACHE_TTL`,
30 minutes) rather than memoized per instance, because it is the one that varies
by neither week nor league. `cli._league_bundles` builds a fresh signal set per
league, and every scheduled workflow used to score each league *twice* — once
for its own pass and once for the sibling page rebuild that kept a Pages deploy
from dropping the other page — so three leagues meant six identical calls per
run. The Odds API bills **two credits per call**, one per market, against a
500/month free tier: the duplication, not the feed, was the running cost. The
sibling rebuilds are gone now (pages are carried by `workflow.py restore`, see
below), so each run scores each league once; the cache still absorbs any
repeat inside one run.

### Availability: likely out and lineup holes (`availability.py`)

Found on a live Week 9 roster: Kyler Murray was **Questionable** while ESPN
had already projected him for **0.0** on the news that he would sit, and he
was the league's only QB. The report said "Start: Kyler Murray" with nothing
louder than an injury tag. Two fixes, both through `cli._score_league`, the one
path every start/sit command takes (digest, dashboard, Discord, `lineup`):

- **Likely out.** One fresh ESPN request per league per pass
  (`ESPNProvider.get_week_outlook`: `kona_player_info` with `filterIds`, never
  the roster cache, because the projection is what moves between Thursday and
  Sunday) reads each roster player's weekly projection and ESPN designation.
  A **Questionable/Doubtful** player projected at or under
  `LIKELY_OUT_MAX_PROJECTION` (0.5) **on a week his team plays** is handed to
  `InjurySignal.likely_out`, which scores him 0.0, the same value an `Out`
  gets. So he leaves the candidate set through the existing `rules_out`
  contract and the lineup starts his backup. No new `Signal`, no weight, and
  `weighted_final` is untouched. All three readings are required: a bye also
  projects exactly 0.0 (the live feed shows healthy starters at 0.0 on their
  bye), so with no schedule nothing is claimed; a *healthy* player at 0.0 is
  a backup, which is a depth-chart fact, not an injury.
  ESPN's own **OUT/IR/suspension** is passed through as well, needing
  neither projection nor schedule (found in review): the injury signal reads
  Sleeper's player blob, which caches for 24h, so when ESPN moved a player
  from Questionable to OUT the stale Questionable brought him back into the
  lineup. Sleeper's designation still wins when it is the stricter one.
- **Lineup holes.** `report.check_availability` names each slot whose pick
  won't play (ruled out, likely out, or on bye with no healthy spare that fits
  the slot), and only then reads the league's free agents **fresh**
  (`get_free_agents(positions=...)`, one request covering every hole). The
  Tuesday waiver pass is days stale by Thursday. It suggests up to three per
  hole, filtered (bye, OUT/IR, projected out) and ordered by the FantasyPros
  pages the pass already fetched, so ranking costs nothing; a FLEX hole uses
  the pooled list and a SUPER_FLEX hole streams a QB. An empty K or DEF slot
  is **not** a hole: the start/sit template has one of each and many leagues
  play without kickers, so it would alarm every week. Every renderer leads its
  league with the holes (`report.hole_lines`), and the `ff-lineup` marker
  carries a third `"hole"` element so a later pass where the same name now
  can't play still counts as news for the Discord gate. So does a hole that
  *clears* with the same name in the slot ("expected to play after all"):
  nothing else in the change lines mentions it, and the earlier "see
  pickups" warning would stand uncorrected.

- **Byes are ruled out too** (`report.bye_keys`, `score_week(check_byes=True)`).
  A bye-week player loses ECR, Vegas and weather but keeps injury ("healthy"),
  and a blend of that one reading can outscore everyone who plays: in the
  pooled FLEX pass a teammate's Questionable tag gave injury a spread, so
  Jaylen Warren normalized to **100.0** and took LOTMerrier's FLEX on
  Pittsburgh's Week 9 bye. `pipeline.recommend(ruled_out=...)` adds the bye
  keys to the same excluded set an `Out` joins, and the player carries
  `BYE_FLAG`. It goes through `recommend` rather than a signal because no
  signal owns the schedule, and no weight changes. A lone player at a position
  on bye is still scored (the all-ruled-out guard) and becomes a lineup hole.

The check runs only on a live run: `--offline` and preseason sample runs skip
it rather than half-run it, because it reads the schedule. Sleeper/manual
leagues get the bye check and the hole warning but no outlook and no pickups. Tests stay offline
through the autouse `offline_availability` fixture in `tests/conftest.py`;
without it every CLI test sent both requests (the suite took 5x longer).

### The lineup builder and the FLEX slot

`report.score_week` does one scoring pass per roster: `rank_each_position` ranks
each position group, and `rank_flex_pool` ranks all RB/WR/TE candidates **in one
candidate set** using FantasyPros' cross-position FLEX list (`ECRSignal.pooled()`,
pseudo-position `FLX`). That pooled pass is what makes the FLEX pick valid —
`normalize.to_0_100` is min-max *within* the candidate set, so per-position scores
put every position's leader at 100 and are not comparable across positions.

Three rules hold here. The pooled rec is **never** folded into `recs` (the Discord
renderer emits an alert per `recs` entry and would duplicate them). It is **never**
logged (the calibrator scores pairwise concordance within one decision, so it would
double-weight those players). And it is **refused** below `MIN_FLEX_ECR_COVERAGE`
— without ECR the pooled blend runs on Vegas/injury/weather alone, which is a worse
pick than the fallback and an invisible one. On refusal `build_lineup` degrades to
comparing per-position scores and says so via `Lineup.caveat`, which every renderer
surfaces.

`report.rank_pooled` is the shared implementation of that pass, because `compare`
faces the identical problem: a mixed RB/WR/TE comparison scored per-position puts
each position's leader at 100 and is meaningless. So `compare` pools when every
candidate is flex-eligible, and **refuses** otherwise (QB vs RB) or when the
pooled ranking fails its coverage guard — there is no honest fallback, and the
per-position blend would answer with a number that doesn't mean what it says.

**The lineup is the league's, not the template** (2026-11 review). Start/sit
used to build `LINEUP_SLOTS` (1QB/2RB/2WR/TE/FLEX/K/DEF) for every league while
the waiver pass read the real slots, so a superflex league benched its second
quarterback, a two-flex league left a starter on the bench, and a league
without kickers was told to start one. Now `report.league_slots(rules)` is the
one slot list both build from (`waivers.build._lineup_keys` included). Order:
QB/RB/WR/TE, then the flex slots, then K/DEF — the picks are the same as "flex
last" (no flex slot takes K or DEF), and a template-shaped league renders in
the template's order. Empty rules give exactly `LINEUP_SLOTS`. A `FLEX` is
added **only when the platform reported no slots at all**: both platforms read
flex slots from the same data as position slots, so known position slots with
an empty `flex_slots` mean the league has no flex. The waiver pass used to add
one regardless, which started (and protected from the drop list) a bench body
in a no-flex league. That rule is only as good as the parsers'
list of flex slots, and it was incomplete (found in review of PR #92): ESPN's
slot 3 ("RB/WR") and 5 ("WR/TE"), and Sleeper's `WRRB_FLEX` and `REC_FLEX`
(verified against ffscrapr and espn_api, not guessed) were dropped, so a
nine-starter RB/WR league built eight slots and its flex starter lost drop
protection. Every flex slot now lives in one table,
`models.FLEX_SLOT_POSITIONS` (`RB/WR`, `WR/TE`, `FLEX`, `SUPER_FLEX`), which
`report.SLOT_POSITIONS` and `availability` both read; adding a slot name to a
parser without an entry there leaves it accepting only itself. Flex slots fill
narrowest first (`FLEX_SLOT_ORDER`), and the pooled RB/WR/TE ranking fills
`report.POOLED_SLOTS` (FLEX, RB/WR, WR/TE): any subset of one cross-position
ranking is still a ranking, while SUPER_FLEX needs quarterbacks it doesn't
rank. Overlapping flex slots also need more than a best-first fill
(second review of PR #92): with an RB and a WR left for `RB/WR` then
`WR/TE`, `RB/WR` took the better WR and `WR/TE` sat empty beside a benched
RB, which also raised a false lineup-hole alert and left the RB off the drop
protection. `report._fill_empty_flex_slots` runs after the greedy pass and,
for each empty flex slot, looks for an augmenting chain (a flex starter who
can also play it moves over; the slot he left takes the best unused player it
accepts). That is the maximum-matching step, so the lineup fills as many slots
as any assignment could, and it never benches a starter the greedy pass
chose. `test_flex_slots_fill_as_many_as_any_assignment_could` checks it
against brute force on random rosters.
`cli._availability_view` reads `LeagueRules` from the provider instance it
already builds (one extra request per ESPN league; Sleeper's
`get_league_rules` uses the profile's league id directly rather than
resolving the user first) and returns the slots as its fourth element; it is
None, meaning the template, offline, in preseason, for a manual source, on
empty rules or on any failed read. `score_week` stores them on
`WeekScores.slots`, so `lineup_from` builds the same lineup the boundary flag
saw, and all four lineup renderers show it. `SUPER_FLEX` still compares
per-position scores (see above).

### The waiver/trade pass (`waivers/`)

The Tuesday-evening companion to the start/sit pass: `ffstartsit waivers` (and
`.github/workflows/waivers.yml`) suggests adds, drops, bids, stashes, bye-week
holes and concrete trades, per league. Five rules hold, each of which is the
reason a piece of it is shaped the way it is.

- **It adds no `Signal`, and therefore no weight.** The "four places" rule above
  does not apply to it and `_validate_weights` is untouched — no start/sit blend
  changes. The preferred journalists' ranks and the writers' column mentions are
  an *annotation* layer, exactly as `sources/journalists.py` is.
- **Nothing here is ever written to `results_log.jsonl`.** A waiver row would
  pack a hundred players — most of them on other people's teams — into a single
  "decision", and the calibrator scores pairwise concordance *within* one
  decision; it would also count toward the `calibrate --write` floors with
  evidence nobody acted on. Every `recommend` call passes `log=False`, the
  `waivers` command has no `--log` flag, and `waivers.yml` has none of
  `weekly-report.yml`'s calibration-data steps.
- **Free agents are scored in the *same* candidate set as your roster.**
  `score.score_positions` runs one blend pass per position over your roster,
  *every other team's* roster, and the free-agent pool together. `normalize.
  to_0_100` is min-max within the candidate set, so a pool scored on its own puts
  its best player at 100 whoever he is — "he beats your WR4" is only a true
  sentence when both were normalized together. Same trap `rank_pooled` solves for
  FLEX. It is also why `trades.py` needs no scoring pass of its own.

- **Across positions, only `score.depth_ratio` is a number.** That one pass is per
  *position*, so a WR's 78 and a TE's 78 came from separate min-max populations and
  subtracting them yields something that looks like points and is not. Ordering all
  adds by `final`, ordering all drops by `final`, and pricing a FAAB bid off the
  difference all did exactly that — the best of fifteen defenses scores 100 by
  arithmetic and led the add list. `depth_ratio` is the scale-free replacement: a
  player's ECR positional rank over `starter_demand` (`team_count x starting
  slots`). Below 1.0 is a startable player, above is bench depth, and it reads the
  same for a QB as for a TE. Add ordering, `droppable` ordering, `_worth_adding`,
  bid conviction and `trades.FAIRNESS_BAND_FACTOR` all use it. `WaiverTarget.margin`
  is filled in **only** when an add and his drop share a position, where the
  subtraction is real; renderers must tolerate `None`. For the same reason the
  drop table shows **`ROS rank`, not `Score`**: `build_bundle` orders drops by
  `season_rank` and selects them on it, and a table sorted by a column it does
  not display reads as unsorted (61.7, 58.6, 72.0) — while the weekly `final`
  it used to show was a cross-position comparison of separately normalized
  sets. Renderers must tolerate a `None` rank there too. The add table had the
  identical defect and is fixed the identical way: `pick_adds` orders and gates
  on `depth_ratio`, but the table showed `final`, so AndyLOT's Week 1 adds read
  76.5, 91.9, 84.5 — visibly unsorted, because the column and the ordering
  disagreed. `WaiverTarget.depth_ratio` carries the value `pick_adds` actually
  used, and the add table shows **`Depth`** instead of `Score`; renderers must
  tolerate `None` there too, the same contract as the drop table's `ROS rank`.
  The `"ranks POSn against the N POS the league starts"` clause that used to be
  in `add_reasons`' "why" text is gone for the same reason: once the Depth
  column carries that reading numerically, restating it in prose said the same
  thing twice in one row. Trade fairness is a *multiple* (`hi / lo`), not a
  difference — a 0.3 gap separates a league-winner from a starter at ratio 0.1
  and two bench bodies at 2.0.

  Two honest limits. `depth_ratio` ranks by starter scarcity, not points over
  replacement, so within the skill positions a genuine DEF1 still outranks a
  fringe RB; fixing that properly needs projections the tool deliberately
  doesn't have. Across the streaming boundary it is patched rather than fixed:
  `pick_adds` sorts on `(position in STREAM_POSITIONS, ratio, -final)`, so
  kickers and defenses fall below every skill player. A league starts one of
  each, which makes almost every rostered K/DEF read as scarce — DEF2 scores
  2/8 = 0.25 against a useful TE17's 17/12 = 1.42 — and every league's table
  opened with a defense and a kicker above the players who decide the week. The
  key is **ordering only**: `_worth_adding`, the bid caps and the drop pairing
  are untouched, and the streamers are still listed. And `team_count` comes from
  `len(teams)` in `build_bundle`, floored by `MIN_LEAGUE_TEAMS` (4) — a partial
  team parse understates every position's demand, which reads the whole wire as
  filler and empties the report, turning an outage into "nothing worth adding".
- **How many adds a position gets is the league's answer, not a constant.**
  `score.add_position_cap` caps recommended adds at what the league *starts*
  there, and applies only to `CAPPED_ADD_POSITIONS` (QB, TE, K, DEF) — RB and WR
  are deliberately uncapped, because a flex slot, a bye and an injury all cash in
  running-back and receiver depth while a third quarterback in a one-QB league is
  a bench body who can never enter the lineup. The cap reads `roster_slots`, so a
  2-QB or 2-TE league gets two without a special case, and it adds
  `flex_slots["SUPER_FLEX"]` back **for QB only**: a superflex league's second
  quarterback is a weekly starter recorded there rather than in `roster_slots`
  (see `LeagueRules.flex_slots`). An ordinary `FLEX` must *not* raise the TE cap
  — it takes RB/WR/TE and the body filling it is almost never the second tight
  end, so counting it would reintroduce exactly the row this removes.

  This replaced a streamer-specific trick inside `pick_adds` that stripped a
  position's remaining drops after its first pick at that position. That held K
  and DEF to one and said nothing about QB or TE, so a one-QB league could be
  told to add three quarterbacks; the cap subsumes it for all four positions and
  `tests/test_waiver_score.py` pins that K and DEF did not lose the guard in the
  swap.
- **The roster is read as the platform holds it** (Week 9 review). Three
  recommendations the owner could not act on, each fixed at the pairing step
  (`score._upgrade_over`, which both add lists call instead of `_worth_adding`):
  - **IR is not a roster spot.** `FantasyTeam.reserve` carries the IR/reserve
    keys (ESPN `lineupSlotId` 21, Sleeper `reserve`). Both platforms keep that slot
    outside the roster limit, so cutting an IR body opens nothing an add can
    fill: he is removed from the lineup, the drop pool and every positional count,
    and listed as `WaiverBundle.ir_drops`, never paired. That is how "Malik Willis,
    drop Jadarian Price" reached a live report with Price on IR.
  - **`add_position_cap` never looked at the roster.** It limits adds the
    *report* recommends, so a one-QB owner already holding two quarterbacks was
    told to add a third and cut a back for him. `must_swap_in_position` makes a
    capped-position add like-for-like once the active roster holds the starters
    plus one backup there; a lone starter may still add a backup across positions.
    The counts are **projected**: each accepted add (and each "Also consider"
    alternate) moves them before the next pairing is checked (`score._project`).
    Checking every pairing against the pre-add roster let a two-QB league holding
    two quarterbacks take two cross-position QB adds, four in all.
  - **A K/DEF on bye is the one unranked player who must be replaced.** `has_ecr`
    keeps unranked players off the drop list because "unranked usually means on
    bye", and for a streamer that exact case is the one needing a pickup — the
    report printed "only 0 healthy K" and suggested no kicker. `_bye_streamers`
    marks a starting K/DEF whose team is off this week (when no other body there
    plays) as `DropCandidate.bye_stream`, and any ranked free agent at his position
    pairs with him. The schedule is read *before* the drops for this reason.
  - **"Nobody droppable" is not "nothing beat anyone".** `WaiverBundle.drop_pool`
    counts what adds could be paired with; at zero, `no_adds_reason` says the
    roster was fully protected rather than claiming a comparison that never ran.
- **The adds table runs out of roster spots long before it runs out of players.**
  Every target in `pick_adds` consumes a **distinct** drop, so the loop stops on
  `not available_drops` and a tight roster produces a three-row table on a week
  the wire is full — with nothing on the page saying which of those two it was.
  Raising `max_adds` cannot fix that, which is why `score.pick_alternates` exists
  and renders as a separate **"Also consider adding"** section
  (`WaiverBundle.alternates`, ceiling `FF_WAIVER_MAX_ALTERNATES`, default 5).

  It is the same candidates, sorted the same way, against the same drops, minus
  the pairing: a player qualifies only by passing `_worth_adding` against *some*
  drop this league offered — the identical test, not a lower bar — so the section
  honestly reads "these are adds, you are out of spots" rather than a second-tier
  ranking. `_add_candidates` and `_build_target` are shared by both functions
  rather than copied, for the reason `add_candidate_ratio` was extracted from
  `pick_adds`: the second list only means what it says while the two agree about
  who the candidates are and in what order.

  Three rules hold. The position caps **carry over** from `pick_adds` into
  `pick_alternates`, so a candidate the cap displaced is removed rather than
  demoted one heading — otherwise the same three quarterbacks stay on the page
  and the cap bought nothing. An alternate is **never** folded into
  `adds`: every `adds` entry is a claim instruction the Discord renderer emits as
  "drop X for Y", and these carry no drop, so folding them in would print an add
  list whose Drop column was half empty. And the ceiling is a **ceiling, not a
  target** — a quiet wire yields an empty section and nothing pads it out, which
  is also why this section alone has no `no_*_reason` companion: the adds table
  above already accounts for the wire, and silence here means only that it took
  everything worth taking.

  Two knock-ons. `WaiverBundle.no_adds_at_positions` counts alternates as
  `filled`, because a receiver in this section *did* beat someone you could drop
  and "none beat anyone you could drop" would be false about his position. And
  `build_bundle` passes adds **and** alternates as `taken` to `find_stashes` /
  `stash_candidates`, so a player named once is not named again below.
- **A missing ECR is not a bad ECR.** FantasyPros ranks 40-75 per position; most
  of a waiver pool is below that line and a bye-week player falls off it
  entirely. Without ECR the blend runs on injury alone and returns a healthy
  anonymous backup looking excellent — which recommended adding him and dropping
  your bye-week RB1. So `score.has_ecr` gates both adds and drops; everything
  else is reported as unranked rather than ranked last.

  **The one exception is a free agent on bye** (`score.ranked_on_bye`, found on
  SwiftWalkAaron's Week 9 page). FantasyPros' weekly list drops a bye-week
  player entirely, so the gate made the best skill player on the wire
  invisible for a week: Germie Bernard, FantasyPros' WR38 rest of season and
  28 on Boone's chart, behind Pittsburgh's bye, while a WR56 was the add. A
  claim is a rest-of-season move, so when the schedule says his team is off
  (`PlayerScore.on_bye`) and the ROS page gives a positional rank
  (`PlayerScore.season_pos_rank`, read off the same FantasyPros page as
  `season_rank`; `SeasonValueProvider.pos_ranks`), that rank stands in for
  the weekly one: `ros_depth_ratio` orders him, and `_worth_adding` compares
  him ROS-to-ROS against the drop (his `final` is an injury-only artefact and
  is never read, so no margin either, and it never breaks an ordering tie:
  ties go to the overall ROS rank first, since a bye player's injury-only 100
  once ranked him above an active player the one-QB cap then removed). The
  status filter normalizes ESPN's `INJURY_RESERVE`/`SUSPENSION` to `IR`/`SUS`
  (`score._status`), because this path has no weekly rank to catch a stale
  Sleeper reading. Not on bye, or no schedule, and he is
  unranked as before. K/DEF never: a streamer on bye is the one who can't help.
  Drops are untouched; a rostered player with no weekly rank is still never cut.

  A note carrying a league's own numbers goes in **`WaiverBundle.league_notes`**
  and renders inside that league's section; `notes` is only for text that is
  identical across every league in the run and renders once in a shared footer.
  The footer dedupes by exact string, which is exactly what makes a per-league
  fact wrong to put there: three leagues each reporting "Season-long ranks cover
  N/M players" produced three near-identical unattributed sentences at the bottom
  of the page, interleaved with the run-wide notes and readable as belonging to
  nobody. For the same reason `sources` labels carry their scoring — the footer
  dedupes on `(label, url)`, so two scorings rendered two links reading exactly
  "FantasyPros rest-of-season rankings" side by side.

  That gate is also why an empty adds list is ambiguous, and why
  **`WaiverBundle.no_adds_reason()`** exists: `has_ecr` gates adds *and* drops, so
  an ECR outage empties the report, and all three renderers used to answer that
  with their own wording of "nothing beats anyone you could drop" — a confident
  claim about a comparison that never ran. The method is the single definition all
  three now call, the same rule `roster_by_position` follows, and it reads
  `WaiverBundle.coverage` / `pool_size` (from `score.signal_coverage`, populated on
  **every** run rather than only the rehearsal) to pick between an outage, a thin
  read that names its own thinness, and a genuinely quiet wire. `None` means a
  banner is standing and already explains the silence.

  **`no_adds_reason` only speaks when the table is *entirely* empty**, which left
  the commonest real case unexplained: a table listing a kicker and a defense and
  nothing else. Because `pick_adds` sorts streamers last, that is exactly what a
  shallow league produces, and every Week 1 league produced it — no RB or WR add,
  and no way to tell a bare wire from a bar set too high.
  **`WaiverBundle.no_adds_at_positions()`** is the per-position companion, same
  contract and same three renderers: it names each *starting* position (streamers
  excluded — a league starts one of each and their absence is not news) that
  produced no add, and separates "candidates were ranked and compared, none beat
  anyone you could drop" from "no ranked free agent was available there, so
  nothing was compared". Its denominator is `score.viable_adds_by_position`,
  which counts through `add_candidate_ratio` — the gate `pick_adds` itself
  applies, **extracted rather than copied**, because "N were compared" is only
  honest while the two agree. `STREAM_POSITIONS` moved to `waivers/models.py` for
  the same reason: `WaiverBundle` reasons about it now, and two copies would let
  a renderer and the scorer disagree about which empty rows are worth explaining.

  **`WaiverBundle.no_stashes_reason()`** is the third of these, and exists
  because `find_stashes`' gates are tight by design: a shelved player needs an
  NFL team *and* a rest-of-season rank before "stash while he's cheap" is an
  honest sentence, since this app has no return-date model and a missing ROS
  rank is not evidence anyone plays again. Tight gates empty the section on a
  normal week, and an empty stash section rendered as **nothing at all** — the
  digest and the dashboard both dropped the heading — so "nobody on the wire is
  shelved or on bye" and "four were weighed and none could be vouched for"
  arrived as the same blank space. Its denominator is `score.stash_candidates`,
  which walks the same `_stash_seen` the finder walks, extracted rather than
  copied for the same reason `add_candidate_ratio` was. Unlike the two above
  this is **two** renderers, not three: Discord has never carried a stash
  section.
- **Preseason is refused, not filled.** `pipeline.build_signals` serves bundled
  sample values before Week 1 so a start/sit *table* has something to
  demonstrate with. Dealt to a real roster those values name real players to
  claim and real players to cut — a Discord message once opened with "Nick Folk
  (K) — drop Malik Nabers" in August. So `build_bundle` takes a `preseason` flag
  (injectable like `build_signals`'s) and returns an empty bundle carrying
  `season.WAIVER_BANNER`, before any provider call, so the refusal also costs no
  requests. `WaiverBundle.banner` is deliberately **not** `caveat`: caveat means
  "here is what this report could not see", and the two must stay
  distinguishable to a renderer that colors on either. The refusal does carry one
  real thing: `WaiverBundle.roster`, your drafted team, listed under the banner by
  all three renderers. `cli._get_roster` fetched it before `build_bundle` was
  called, so it costs no request and keeps the zero-request property; it is names
  only, since the run that shows it is the one that scored nothing. Empty before
  the draft — which is exactly when there is no team to show — and populated only
  on the refusal, since an in-season or rehearsal report has real adds and drops
  and the listing would be noise.

  The **dress rehearsal** is the third path through that gate, and the reason
  the switch is "use live signals despite the calendar" rather than "run anyway":
  a run that only bypasses the refusal still gets the sample fill, which
  rehearses the demo rather than the system. So past the gate `build_bundle`
  asks `build_signals` for `preseason=False` unconditionally. It fires on request
  (`--rehearse`, a `workflow_dispatch` checkbox) or by itself inside
  `season.is_rehearsal_window` — the final 7 days before kickoff, *not* the first
  preseason week, which is late July when there are no weekly rankings to fetch
  and a run proves the least. The window is exactly one week wide so precisely
  one of `waivers.yml`'s weekly crons lands in it: one rehearsal a season, with
  no arithmetic tying the window to the schedule. That property has a second,
  quieter requirement: the first cron must land on the same weekday every week,
  as `is_rehearsal_window` reads it. GitHub starts a scheduled run when its
  queue allows — delays from 18 minutes to 8h01 are measured on this repo — so
  a slot that can straddle midnight under load resolves to one weekday some
  weeks and the next on others, which can hand one preseason two rehearsals and
  the following one none. `is_rehearsal_window` therefore reads the **Central**
  date (`season.central_today`), not the runner's UTC date: the Tuesday cron
  moved to `30 20 * * 2` (after the writers' Tuesday articles), whose worst case
  is 04:31 UTC — Wednesday in UTC, but 11:31pm Tuesday CDT. Any future move of
  this cron has to keep its worst case inside Central Tuesday. The `30 1 * * 3`
  retry is deliberately exempt: it publishes only when it read a writer the
  first pass didn't (`waivers.board.has_news`), so its own preseason firing
  cannot post a second rehearsal that adds nothing. Nothing is invented if the data
  isn't there yet — `score.has_ecr` already empties the report — so the banner
  carries `score.signal_coverage` counts, because an empty rehearsal must not
  read the same as a broken one. Those counts ride in the *banner*, not `notes`:
  `notes` reach the digest and the dashboard but never the Discord embed, and the
  Discord message is the thing being rehearsed.

Relatedly, `SleeperClient.current_week` reads `/state/nfl`'s `season_type`
before its `week`: that endpoint counts *preseason* weeks through August, so
`week: 3` there is the third preseason game, not Week 3 of the season, and
reporting it labeled a whole report off the wrong calendar. Only a regular-season
reading is a fantasy week; everything else defers to `season.date_week`.

`waivers/base.py:LeagueViewProvider` is a **second, optional ABC**, not new
abstract methods on `RosterProvider` — a manual CSV has no league behind it and
never will. `ESPNProvider` and `SleeperProvider` implement both; `cli.
_waiver_bundles` probes with `isinstance` and skips a source that can't see a
pool. ESPN's existing `mRoster`+`mTeam` response already carried every team's
roster (the old `parse_roster` discarded it), so trades cost no extra request;
only the free-agent pool needs a second call (`kona_player_info` +
`x-fantasy-filter`). Sleeper has no free-agent endpoint at all — its pool is the
cached `/players/nfl` blob minus every rostered id, ordered by `search_rank`.

Two guards that look redundant and are not: `droppable`'s `protected` carries
`report.build_lineup`'s **actual** FLEX pick, so `keep_counts` must *not* also
reserve a spare at every flex position — doing both held three bodies back for
one slot and made nothing droppable. And `trades.suggest_trades` is deliberately
called **without** `protected`: offers are drawn from surplus only, so no
starting slot can be traded away, and passing a lineup's worth of protected keys
blocked every idea (surplus depth *is* the FLEX).

`build._lineup_keys` passes the **league's** slots (`report.league_slots`, the
list the start/sit lineup uses too) into `build_lineup` (which takes
an optional `slots`, defaulting to `LINEUP_SLOTS`), **flex slots included**.
Protecting against the hardcoded 1QB/2RB/2WR template while `droppable` counted
surplus against the real `roster_slots` made the two halves of one guard disagree.
The template went first; the hardcoded single `FLEX` beside it went next, because
it left the same starter unprotected by a different route. `droppable` counts
surplus against `roster_slots` alone, which has no entry a flex body can occupy —
so every flex starter is surplus by that count and `protected` is the only thing
between him and the drop list. One ordinary `FLEX` takes RB/WR/TE, so a superflex
league's second quarterback fell through it, and a two-flex league's second flex
body did too: a recommendation to cut a starter either way.

So `LeagueRules.flex_slots` (`{"FLEX": 2}`, `{"SUPER_FLEX": 1}`) is parsed by both
platforms — `espn.FLEX_SLOT_ID_TO_NAME` maps 23/7, `sleeper._FLEX_SLOTS` matches
the names — and kept deliberately **out of** `roster_slots`: nobody plays "FLEX",
and `starter_demand` divides a rank by a position's demand, which a flex slot has
none of. `report.SLOT_POSITIONS` says what each accepts. Two consequences worth
keeping: the pooled FantasyPros ranking fills `FLEX` and the narrower `RB/WR`
and `WR/TE`, never `SUPER_FLEX`, since it is an RB/WR/TE list that doesn't rank
quarterbacks and a `SUPER_FLEX` pick drawn from it would come off a list its
best candidate isn't on; and `starter_demand`
still ignores flex slots, so a superflex league's QB depth ratios read against a
one-QB field. Splitting a FLEX across RB/WR/TE to fix that would invent exactly
the kind of number the `depth_ratio` change removed.

`columns.py` (CBS for Eisenberg/Richard, Yahoo for Boone) inverts the usual
scrape: it searches the article for names **already in the league's free-agent
pool**, rather than parsing each site's structure. A layout change costs quotes,
not correctness, and an invented name can't survive because it isn't in the pool.
Team defenses are excluded outright — a defense is named after its team, and
prose says team names constantly. One `ColumnFetcher` is shared across every
league in a run and memoizes per `(author, week)`, including failures.

Column *discovery* fails closed too, and for the reason `_matches_filters` does:
an undated waiver link is not evidence of the current week's column, so
`find_column_url` requires a link naming the requested week and rejects one
naming a different season — it used to fall back to any undated waiver link,
which is how last week's advice gets published as this week's. There is exactly
one exception, and it is verified rather than inferred: Yahoo exposes Boone's
preseason Week 1 column in embedded data rather than an `href`, so
`preseason_article_verified` accepts it only after checking the byline, the
season in the headline, and a publication date inside the week before kickoff.
`ColumnFetcher.unavailable` distinguishes the four outcomes that render
identically — index unreachable, no current-week link, article text unavailable
or paywalled, and a parsed article naming nobody in *this* league's pool. The
last of those is not a failure at all, which is why it stopped being reported as
"paywall or layout change?".

All three scheduled workflows publish the **whole** `./site` (index.html,
waivers.html, values.html) and share `concurrency: group: ff-startsit-pages`. A
Pages deploy replaces the site wholesale, so a workflow deploying only its own
page would silently delete the others. Each workflow builds only its own page
and carries the others with `workflow.py restore`, which copies the *live* copy
of a page into `./site` and costs no Odds API credits. That replaced the old
sibling rebuild, where the start/sit and waiver workflows re-scored each other's
page every run: the same pages for twice the credits. One consequence worth
knowing: Tuesday no longer refreshes the start/sit page, so between Tuesday and
Thursday it still shows Sunday's lineup. A restore that 404s means "never published"; any other
failure leaves a `.restore-failed-<page>` marker that `verify_site` reads as a
missing page, so the deploy is skipped and the live site stands. The
start/sit and waiver workflows restore values.html with `--optional` instead:
a Thursday lineup page held back for want of the values page would be the
wrong trade, and values.html returns the next Wednesday. `verify_site` requires
index.html and waivers.html always; values.html only through a failed
non-optional restore, since before its first Wednesday it doesn't exist.

### The Wednesday values sheet (`waivers/values.py`, `ffstartsit values`)

Each league's skill players on **Richard's** trade chart (Tuesday, which he
says doubles as rest-of-season rankings) and **Boone's** four per-position
trade value charts (Wednesday), beside FantasyPros' overall ROS rank, plus every
trade idea the waiver pass found, judged **once per chart**. It runs the waiver
pass (no column quotes, no Tuesday board) through `_waiver_bundles`' `writers`
and `on_bundle` hooks rather than copying it. Display only, no `--log`.

- **The charts are on different scales** (Richard has Gibbs at 56, Boone at
  104), so values are never added or averaged across charts. A verdict is one
  net per chart ("Richard +6 · Boone −3"); `(charts split)` when they disagree
  on whether the deal helps you. A chart that has no value for someone in the
  deal prices it "off chart" rather than as a partial sum.
- **Disagreement is judged on rank**, which is scale-free: `chart_split` flags
  a player whose two chart ranks are at least `DISAGREE_SPOTS` (6) *and*
  `DISAGREE_SHARE` (35%) of the better rank apart. "agree" is printed only when
  both charts ranked him; a chart not read yet is left out of the comparison
  and the verdicts entirely ("no chart read yet"), never read as agreement.
- **Finding Boone's charts.** His author page lists only recent pieces and
  does *not* list the charts once they scroll off. They are found, in order,
  from the author page, from his weekly rankings hub
  (`fantasy-football-week-N-rankings-justin-boone`, which the author page does
  list; his per-position ranking articles don't link the charts, so they are
  not fetched), and from `--boone-chart URL` (a `values.yml` dispatch input).
  Every chart links its three siblings, so one is enough. Each is verified on
  its own: byline, week, season, and the series' name.
  **Yahoo renamed the series in Week 13 of 2026**: "2026 Trade Value Charts:
  ... quarterback breakdown for Week N" (`2026-trade-value-charts--...`)
  became "Fantasy Football: Justin Boone's rest-of-season quarterback rankings
  for Week N" (`...-rest-of-season-quarterback-rankings-for-week-N-...`), and
  the hub became `...-week-N-rankings-from-justin-boone`. Same table, same
  columns, and the author page now lists the charts. Both old slugs and new
  links then matched nothing, so the column read "not posted yet" on Tuesday
  and Wednesday alike. `BOONE_CHART_SERIES` and `_BOONE_HUB_LINKS` list every
  name and every one is tried; the position comes from the verified
  *headline* (`_CHART_HEADLINE_POS`), not a body phrase. A future rename is a
  new entry there plus a trimmed live fixture (`boone_ros_*.html`).
- **Columns.** Boone: QB `1QB`/`2QB`, others `HALF`/`PPR` — **no standard
  values**, so standard leagues show him for QBs only and say why. Richard: QB
  `1QB-4`/`2QB`, others non/0.5/PPR. Superflex picks each chart's 2QB column.
- `values.yml` runs Wednesday 22:30 UTC with a 02:30 UTC retry, gated by the
  same `ff-board` marker and `report_has_news` as the Tuesday board.
- **The waivers page carries the same sheet.** When `FF_ANALYSTS` enables
  either writer, `cmd_waivers` builds a `ValueSheet` per bundle
  (`WaiverBundle.values`) from the same chart sources, through one shared
  `ArticleFetcher` so Richard's chart is read once though it is both a Tuesday
  column and a value source. It adds a Richard/Boone column to the drop table
  (`values.chart_cell`) and a "My roster: rest-of-season value" table, which is
  the values sheet's own table (`_value_table_lines` / `_values_table_html`),
  so the two pages cannot disagree. A cell says which blank it is: "off chart"
  (a chart that was read doesn't list him), "not posted yet" (Boone, on a
  Tuesday), "n/a" (no values in this format). Display only: no drop moves.
  `values.yml` then **rebuilds waivers.html** (page only, no Discord or issue)
  after its own pass, so Wednesday's page shows Boone's charts and the
  post-claims wire; the Odds payload is still inside its 30-minute disk cache,
  and a failed rebuild falls back to restoring Tuesday's page.

### Output & delivery

`output/` renders the same `Recommendation` to a rich table, markdown, CSV/JSON
(`render.py`), a self-contained HTML dashboard (`html.py`), and a Discord webhook
payload (`discord.py`). `report.py` builds whole-roster digests and the shared
lineup builder. `publish` does one scoring pass and fans out to all three outputs
(this is what the weekly GitHub Action runs). The waiver pass renders the same
three ways from `WaiverBundle` (`waivers/render.py`, `html.build_waivers_html`,
`discord.build_waiver_payload`), reusing the Discord budgeting helpers so a
multi-league message still fits Discord's 10-embed / 6000-char limits.
`chatops.py` parses `/rank RB`-style issue comments into CLI argv for the Actions
bot (`/waivers` and `/waivers all` included).

**The waivers page opens each league with "Your moves"** (`WaiverBundle.moves`,
rendered by `html._waiver_moves`), then the decision tables, then the research
(the writers' board and roster chart values) that used to open the section and
push the claims several screens down. `moves` is a **restatement, never a second
decision**: every sentence is templated from a field a table below renders, so
it cannot say what the page doesn't, and it stays testable offline. Don't
"upgrade" it to model-written prose. On both dashboards `DataStatus.html` folds
the per-source detail into a `<details>`, but a **skipped league and its reason
stay visible**: a failed league vanishes from the page, so its absence is the one
thing that must never be folded away. `DataStatus.markdown` folds the same way
for the issues (both digests), and keeps its first line visible and first:
`workflow.issue_title` reads the season and week off it.

The **waiver issue** (`render_bundle`) has the page's shape too: "Your moves",
then a "Claims" label on the adds table, the decisions, and the research last,
with the writers' board split at `board_visible_keys` and the rest (and their
quotes) inside a `<details>`. Folded, never dropped: the issue is the only
weekly archive, since the site keeps just the current week. The **Discord
card** opens with the same `moves` lines (minus the trade line, because the
card keeps its full trade field, which also carries `no_trades_reason`) and
links its title to the league's tab (`discord._league_links`, using the page's
own `league_slugs`).

The **start/sit issue** gets the same short-update treatment. Four passes a week
(Thursday, Saturday, two on Sunday) post into one issue; a later pass replaces
the body with its digest and comments `workflow.startsit_update_note`: which
starters changed in each league since the latest published lineup ("start X
(FLEX); bench Y"), or that none did. It reads that off the `ff-lineup` marker
`render_multi_digest` appends (`report.lineup_marker`, base64 JSON so no player
name can break the HTML comment), and the note ends with this pass's marker so
the next pass compares with it rather than with Thursday's. Moving the same
players between slots (RB to FLEX) is deliberately not a change. **Discord
follows the same marker**: scheduled passes run `publish --since` with the week's
published issue, and `report.lineup_changes_since` (the one definition the note
uses too) decides — no change, no message; a change, the full summary led by
an "**Update:**" line naming it; nothing comparable published (the week's
first post, last week's issue, a pre-marker issue), the full summary as
before. Manual runs pass no `--since` and always send. Only lineups count: a
flag or close call that moved without moving a starter is not something the
owner acts on, and it is still in the issue and on the page.

With more than one league **all three pages are tabbed** by one shared
`html._league_tabs(bundles, body)`: CSS radio buttons, so the tabs work with
scripting off, plus a small inline script for the `<page>.html#<league>` deep
link (`league_slugs`) and remembering the viewer's last league in `localStorage`
under one key for every page (wrapped in try/catch; a convenience, never state).
"All leagues" shows every section. **Every table sorts by clicking its
header** (`_SORT_SCRIPT`, added in `_document`): best-first, worst-first, then
the original order, with an "Original order" button while sorted. Keys come
from cell text (leading number or positional rank; "—", "off chart", "not
posted yet" and "n/a" always last), and a header marked `data-desc` (scores,
signal columns, bids, trade-chart values via `_board_th`) sorts high first.
Sorting the writers' board opens its "Show all" fold, since a sort can lift a
folded row to the top. The script is a **raw** string: its regexes need their
backslashes, and a plain string turned them into invalid escapes. `_document` wraps every `<table>` in a
sideways-scrolling `div.tablewrap` with a pinned first column
(`_scrollable_tables`), because a table wider than a phone used to widen the
whole page; anything that styles a table by sibling selector (the board's
"Show all" toggle) must target `.tablewrap`, not `table`. The writers' board shows the top of its list
(at least `BOARD_MIN_ROWS`, deep enough for everyone two writers named) plus
every row the tool acted on (`board_visible_keys`), and folds the rest and their
quotes behind a "Show all" checkbox. Both are display only: every league and
every row stays in the page. `board_visible_keys` lives in `waivers/board.py`
because the issue and Discord use the same rule.

**`Recommendation.lone_candidate` collapses a section that carries no reading.**
A position with one rostered player rendered as a header, a table whose every
signal column was blank, a note explaining why they were blank, and a verdict
that was never in doubt — nine of the eighteen sections in a three-league digest,
burying the RB and WR tables that decide the week. The digest and the dashboard
now emit the one sentence that was ever in it, keeping the player, his team and
his **flags** (an injury designation or a weather warning is the one real reading
on a lone candidate). It is deliberately stricter than `unranked`, which is also
true for one healthy body beside two on IR: those rows carry "not startable:
ruled out this week", which is exactly what a roster owner needs to see, so that
table stays. The interactive `render_table` keeps its table too — someone who
typed `rank TE` asked for it.

An `unranked` table's note names its **cause** (`render.unranked_note`):
one player, one *playable* player beside ruled-out ones, one *scored* player
beside others with missing readings, or no signal reading at all. "Ruled out"
is claimed only when every unscored player carries `blend.RULED_OUT_FLAG`; an
unmatched player is missing data, not out for the week. It used to say "Only one candidate here" for all three, so a run where
every source failed told the owner of four running backs that he had one —
the distinguishable-failures-rendering-identically bug again.

That collapse fixed the position table; it did not reach the lineup table one
level up, which is `render.lineup_unscored_keys`' fix. `report.build_lineup`
fills a slot from `PlayerScore.final` alone, with no `Recommendation` in hand to
ask `unranked` of — so for an `unranked` position (a lone candidate, or one
scored body beside a ruled-out one) it printed the fabricated midpoint
`weighted_final` produces from an all-50 `normalized` row, unconditionally, as
though it were a real score: 10 of 27 Week 1 lineup rows read exactly `50.0`
while the position section directly below said no signal could be scored — one
report contradicting itself. `lineup_unscored_keys` takes the `recs` dict every
lineup renderer already has beside the `Lineup` and returns the player keys
drawn from an `unranked` recommendation; each renderer blanks `final` to `—` for
exactly those picks and adds one footnote. `final` on the `PlayerScore` itself is
untouched — `build_lineup` is still greedy on it, and the player still has to be
startable — this is a presentation fact, the same kind `unranked` and
`lone_candidate` already are, just one hop further from the `Recommendation`
that knows it.

There are **four** lineup renderers, not three, and `cli.cmd_lineup` is the one
that gets forgotten: the digest, the dashboard and the Discord embed took the
fix and the `lineup` command did not, so a live ChatOps `/lineup` answered
`QB Justin Herbert 50.0` for the same player, league and week the digest beside
it rendered as `—`. Both of its branches need it — `--md` is what ChatOps posts,
and the plain-text one is what someone typing the command reads. `ws.recs` is
already in hand at the call site, so this is `lineup_unscored_keys(ws.recs)` and
the shared `LINEUP_UNSCORED_NOTE`, never a second rule about what counts as
unscored.

### Run status and the Actions wrappers

`data_status.py` renders the **Data status** block that opens every digest and
dashboard (`DataStatus.markdown`/`.html`, one object per run, reached by
renderers through `bundle_status`). It exists because a league that fails is a
league that *disappears*: `cli._league_bundles` and `_waiver_bundles` catch a
`RosterError` per league and continue, and before this the only trace was a
stderr line nobody reads in a scheduled run. So the block names expected vs
included leagues, every skipped league **with its reason**, and per-signal
missing-reading counts carrying the signal's *own* note (`venue unknown` and
`no forecast` stay distinguishable here exactly as they do in `_compute_game`).
It is **never a scoring input** — `finish_status` only reads what the blend
already produced.

That per-league catch only works if a league's failure *is* a `RosterError`
(or `SleeperError`). An HTTP 5xx used to leave `ESPNProvider._fetch` as a bare
`requests.HTTPError`, and one league's 502 ended every league after it. So
`_fetch` and `SleeperClient._get` wrap a bad status or a non-JSON body (naming
the status), and both loops also catch `requests.RequestException`, so a
provider that forgets to wrap still costs one league. The same applies one
level down: when the FantasyPros page can't be reached, `ECRSignal` notes
`ECR page unreachable` on each player (not `no ECR rank`, which means the page
was read and didn't list him) and adds an `("ecr-unreachable", reason, week)`
status entry naming the status code or exception class.

Two things it must keep doing. It says explicitly that a generation or fetch
time is **not** the provider's update time, because the one thing a status block
must not do is imply a freshness it never measured; a cache-file mtime is
labeled as such. And detail lines are **aggregated, not appended per fetch** —
`ECRSignal.source_status` is a property over `_source_runs`, one line per
(transport, week) listing the positions it served, because one line per position
per league put ~25 near-identical timestamped rows above the tables that decide
the week. That is the same noise-drowns-signal failure `lone_candidate` fixed one
level down.

Aggregating inside the signal was necessary and not sufficient, which is why
every status entry is now a **`(identity, line)` pair** rather than a string.
`source_status` is a *live* aggregate: `pipeline.recommend` reads it at the end
of each position's pass, and the position list has grown by the next one, so
deduplicating the rendered text kept every prefix — `ECR DST`, `ECR DST, QB`,
`ECR DST, QB, K` — and a three-league Week 1 digest reopened with 18 of them,
the exact failure the aggregate was added to fix. `pipeline._merge_source_status`
and `finish_status` both key on the identity the signal supplies and keep the
newest line, so neither has to learn how a signal punctuates its own status.
Note the per-signal unit test passes either way, because it reads the signal
once at the end; the regression test that fails goes through the rendered
digest, which is the only place the duplication was ever visible.

`workflow.py` holds the logic the GitHub workflows used to inline as heredocs,
for one reason: **behavior in a YAML `run:` block cannot be tested offline.**
`chatops_reply` (the `SystemExit`-vs-`Exception` distinction argparse forces),
`verify_site` (the both-pages gate), `run_cli` (stderr mirrored to the Actions
summary, with configured credentials redacted) and `issue_title` all have real
tests now, plus `scripts/persist-decision-log.sh` against a temporary bare
remote. Anything added to a workflow that has a decision in it belongs here.

`issue_title` reads season *and* week out of the rendered Data status line, so
the title can never disagree with the report it labels, and **refuses** a report
it cannot read rather than guessing — a guessed week is how a digest lands in the
wrong week's issue. Because it refuses, the workflow step that calls it is
`continue-on-error` with a `::warning` follow-up: it sits before the Pages
verify/deploy and nothing downstream needs its output, so failing hard there
would trade a missing comment for a missing deploy. The same warn-and-continue
trade as the decision log, and as Discord. Note the titles are now season-aware
(`2026 Week 1 start/sit`); pre-existing week-only issues are left standing as
history and are never reused.

**Issue bodies go through `workflow.fit_issue_body`** (`fit-issue`), because
GitHub refuses a body over 65,536 characters and the 2026 Week 12 waiver report
(four leagues, full writers' boards) passed it: the issue step failed while
Discord had already gone out. It empties the folded `<details>` sections
largest-first, cuts the tail only if that is not enough, and always keeps the
head (`issue_title` reads it) and every `ff-*` marker (the gates read them back
off the issue). The full report still reaches the run summary and the page.

**The Pages deploy is retried once, in the same job.** `deploy-pages` can list
the run's artifacts before the upload a second earlier is visible ("No
artifacts named github-pages", actions/deploy-pages#451; three manual runs in a
row hit it in Week 12). It fails before creating a deployment, so the workflows
retry it after 30 seconds (`deploy_first` / `deploy_retry`). Don't "fix" it by
re-running the job: that uploads a second `github-pages` artifact and fails on
"Multiple artifacts" instead.

**A new week's issue closes the older ones of its kind.** When a workflow
*creates* an issue it lists the open issues of that kind and closes each one
`workflow.stale_issues` names: a title in exactly `issue_title`'s shape, same
kind, earlier `(season, week)`. Everything else stays open, including the
legacy week-only titles above (no season to compare), a later week, and any
issue a person opened. Nothing depends on an older issue staying open: every
reader (`--since`, the `ff-waivers-refreshed` marker, values.yml's read of the
waiver issue) takes the newest open issue of its kind. A failed close warns
and the step goes on.

**Scheduled runs publish only in season.** Every workflow with a cron runs a
`gate` job first (`workflow.py in-season "$GITHUB_EVENT_NAME"`, stdlib only,
so the runner's own Python runs it with no install), and its real job `needs`
it and runs only on `run == 'true'`. The rule is `season.in_season_window`:
the rehearsal week, then kickoff through `season.season_end` (the Monday that
ends Week 18, on the Tuesday-anchored weeks `date_week` counts), on Central
dates. A `workflow_dispatch` always runs. Out of season the run ends green
with nothing posted, including the waiver refusal banner (owner's decision,
2026-11). GitHub separately disables schedules after 60 days without
repository activity, which an offseason exceeds; `docs/SETUP.md` carries the
September re-enable checklist, since no code can prevent it.
`tests/test_season_gate.py` checks every cron workflow is gated.

`ARTIFACT_ONLY=true` (the `artifact_only` dispatch input) is the rehearsal for
publishing, and like the waiver rehearsal it is a *real* run with its effects
withheld rather than a mock: `run_cli` strips `--discord` and `--log`, and the
workflows skip the issue post, the `calibration-data` push and the Pages
upload/deploy while still requiring both pages to build. It cannot prove
production permissions or delivery — only a real run does that.

**What the runs with secrets execute is pinned.** The scheduled workflows and
ChatOps hold ESPN cookies, a Discord webhook and `contents: write`, so every
`uses:` in every workflow is a full commit SHA with a `# vX.Y.Z` comment (a
moved tag would otherwise run there unreviewed), and those four workflows
install with `pip install -e . -c constraints.txt`, which pins the runtime
dependencies and what they pull in. **CI installs unconstrained** on purpose,
so a new release is tested before anyone bumps a pin. Bumping: resolve the
new tag with `git ls-remote --tags`, replace every occurrence of that action
(`tests/test_pinning.py` refuses one action at two SHAs), and update
`constraints.txt` only after CI has passed on the new versions.

CI runs `actionlint` and `scripts/check-workflows.py` over the workflows, and
installs the built wheel into a clean venv to run the suite from outside the
repo import path. The two workflow checks are one check split in half: the
pinned actionlint release predates GitHub's `concurrency.queue`, so its
unsupported-key diagnostic is the *only* one ignored and the Python script
validates that key instead. Drop the script when a pinned actionlint knows the
key. `queue: max` itself is what keeps a burst of ChatOps commands from
cancelling each other — the default retains a single pending run, which is why
`cancel-in-progress: false` alone did not save them.
