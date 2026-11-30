# Nodal Hindsight: project context and handoff

Last updated: 2026-11-02.

## Purpose

Hindsight compiles logged AI suggestions, human decisions, and subsequent outcomes
into evidence-backed evaluation cases. It can run a new decision function, score
saved predictions, and compare a candidate against a baseline. Read `README.md`
for the workflow. Health Tech
examples are synthetic and do not establish production accuracy or approved policies.

## Where the conversation left off

The user was clarifying the meaning of `hindsight run`. The agreed interpretation
is a fresh experiment against saved inputs:

- `hindsight run` invokes a configured Python `module:function` on the frozen
  input of each case in a compiled dataset split (`dev` by default).
- Previous LLM outputs, human corrections, reference targets, and later outcomes
  are not passed to the candidate through the runner API. They can inform the
  subsequent evaluation; they are not discarded from the dataset.
- The candidate may call an LLM, an agent, or other application logic. Hindsight
  does not itself require a new LLM call for every case.
- Optional caching and `--resume` can reuse predictions, so "fresh experiment"
  does not necessarily mean every application call executes again.
- Scoring is separate: use `hindsight evaluate`, or add `--evaluate` to `run`.
  The latter writes a sibling output directory ending in `-eval`.
- To score the original logged suggestions, use
  `hindsight evaluate --source logged --split dev` with dataset/output arguments.
- Candidate code is trusted, not sandboxed. Withholding targets is an API
  boundary, not a guarantee that candidate code cannot read local files.

No feature change or rename was requested. The latest request was to preserve
this context for a future session; no implementation task is pending from this
conversation. Do not assume previous test or demo artifacts prove current checks pass.

## Code map

- `src/nodal_hindsight/cli.py`: CLI options and command wiring.
- `src/nodal_hindsight/runners/__init__.py`: candidate execution, caching,
  checkpoints, and run artifacts.
- `src/nodal_hindsight/datasets/`: compilation and export.
- `src/nodal_hindsight/evaluation/`: prediction scoring and comparisons.
- `src/nodal_hindsight/schemas/`: public data contracts.
- `examples/health_tech/candidates.py`: deterministic baseline and intentionally
  regressing candidate, with no network calls.
- `examples/health_tech/baseline.yaml`: example execution configuration.
- `tests/`: automated tests; `scripts/demo.py`: end-to-end demonstration.
- `skills/`, `.claude-plugin/`, `quality/plugin-evals/`: the onboarding plugin (see below).

## Onboarding plugin (`workflow-discover`)

The repo is also a Claude Code plugin named `nodal-hindsight`. It ships one skill,
`workflow-discover`, which checks whether a workflow's stored history can be mined
and writes a readiness report. The skill is independent of the Python package: its
script is standard library only and must keep working when the skill directory is
copied somewhere on its own.

Layout:

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`: plugin and
  single-plugin marketplace manifests. Name and version must match in both.
- `skills/workflow-discover/SKILL.md`: instructions. `references/`: the ten checks,
  one probe reference per source type, and the output formats.
  `assets/readiness.schema.json`: the `readiness.json` contract.
  `scripts/readiness.py`: `template`, `list-columns`, `profile-files`, `build`, `check`.
- `.claude/skills/workflow-discover`: symlink for in-repo development.
- `scripts/lint_skills.py`: skill lint (name equals folder, description at most 300
  characters, no absolute host paths, reference links resolve).
- `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`: the Codex plugin
  and its marketplace, describing the same root `skills/` tree as `.claude-plugin/`.
  Keep name and version equal across all four files. Only `.agents/plugins/` is
  tracked; the rest of `.agents/` stays ignored.
- `skills/<name>/agents/openai.yaml`: the skill's display name and default prompt in
  Codex.
- `tests/test_workflow_discover.py`, `tests/fixtures/workflow_discover/`: tests and
  raw fixtures with planted free-text sentinels.
- `quality/plugin-evals/`: plugin eval cases (`prompt.md` plus `graders/*.md`).

Skill rules, which the tests enforce where they can:

- Aggregates by default. No file the script or the skill writes may contain free-text
  row content. Category values are listed only for a column the user names and only
  when it behaves like a status field; reviewers appear as ordinals.
- Row content is viewed only through the consent gate in
  `references/content-samples.md`: the `sample` command (refuses without
  `--consent-given`) or that file's one warehouse probe, at most 5 rows per look and
  20 per session, cut at 300 characters, session only. The profile records the consent
  and the rows viewed in `content_access`.
- Not measured is never reported as missing. A `null` profile field gives a
  `not-measured` check, and a history that could not be profiled gives a `not-measured`
  verdict.
- Read-only. SQLite files are opened read-only by the script. Every fenced `sql` block in `references/source-warehouse.md` is a single
  `SELECT` or `WITH` statement. The workflow's repository is read, never changed or run.
- No credentials are requested, read or stored.
- Accept-history is never described as correctness.
- The verdict rules live in `scripts/readiness.py` and are documented in
  `references/checks.md`. Change both together.

Versions: the plugin version in the two manifests is plugin semver and is independent
of the Python package version in `pyproject.toml`. Bump it when the skill's behaviour
or the `readiness.json` schema changes.

Not done yet: there are no Codex manifests. `.agents/` is gitignored in this repo, so
a Codex repo marketplace file cannot be committed until that changes.

Validation:

```bash
uv run pytest
uv run ruff check .
uv run python scripts/lint_skills.py
claude plugin validate .
claude plugin eval . --eval-dir quality/plugin-evals --ablation with-without --judge-model sonnet --no-publish
```

The eval run makes model calls; it is not part of the test suite.

## Commands

Python 3.11+ and uv are required.

```bash
uv sync --locked --extra dev
uv run hindsight --help
uv run pytest
uv run ruff check .
```

Given a compiled dataset:

```bash
uv run hindsight run \
  --dataset artifacts/dataset \
  --split dev \
  --candidate examples.health_tech.candidates:baseline \
  --run-config examples/health_tech/baseline.yaml \
  --out artifacts/baseline-run

uv run hindsight evaluate \
  --dataset artifacts/dataset \
  --run artifacts/baseline-run \
  --scoring-config examples/health_tech/scoring.yaml \
  --out artifacts/baseline-eval
```

Run artifacts include `predictions.jsonl`, `errors.jsonl`, `run-manifest.json`,
and `checkpoint.json`. Use `--resume` for compatible completed cases;
`--overwrite` explicitly replaces an artifact directory.

For the complete synthetic workflow, run `uv run python scripts/demo.py`.
An existing destination requires `--overwrite`. The demo intentionally produces
a failed comparison and insufficient calibration evidence, handles those expected
results, and should finish successfully.

## Guardrails for future work

- Keep candidate execution, evaluation, and comparison responsibilities clear.
- Preserve the input-only candidate interface and evidence/time/split boundaries.
- Test-split run, evaluation, and export require `--allow-test`; do not use an
  inspected test set for iterative candidate selection.
- Keep live model calls opt-in. Example candidates and fixture judges are
  deterministic; do not treat their output as evidence of model quality.
- Run checks appropriate to code changes and report actual results. This handoff
  is documentation only; tests were not run when it was written.
