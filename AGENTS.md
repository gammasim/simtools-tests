# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Data and configuration only (no Python package). It holds versioned test resources and generated reference products consumed by the companion repo [simtools](https://github.com/gammasim/simtools) (expected as a sibling checkout at `../simtools`). The applications that generate and run everything (`simtools-generate-test-resources`, `simtools-run-science-tests`) live in `simtools`, not here. `README.md` has the full procedures; read it before regenerating resources.

## Layout

- `simtools-tests/<vX.Y.Z>/integration_tests/` — per-release integration-test resources: `config_files/` (workflow `*.config.yml` + `download_files.yml`), `static/` (hand-maintained, tracked in `static/static_manifest.yml` with SHA-256), `downloaded/`, `generated/`, `run_time.yml`. Do not hand-edit `downloaded/` or `generated/`; regenerate them.
- `simtools-tests/<vX.Y.Z>/science_tests/` — per-release `release.yml`, `context.yml`, `sites/`.
- `science-test-template/` — shared science-test definitions (`catalogue.yml`, `workflows/`, `acceptance/`, `sites/`, `profiles/`) that each release's `release.yml` references by relative path.
- `simtools-tests/legacy/` — unmaintained; excluded from pre-commit and CI.
- `docs/changes/<PR#>.<type>.md` — towncrier-style changelog fragments; CI requires one per PR (unless labelled `no-changelog-needed`).

The release version of these resources is selected from `simtools` via `simtools-tests.resource-version` in its `dependency_versions.yml`; the Git ref is independent.

## Commands

```bash
# Validate static inputs for a version (what CI runs for every simtools-tests/v*/)
simtools-generate-test-resources --test_directory . --simtools_version vX.Y.Z --test_static_files

# Regenerate resources (HTCondor; use --n_workers 4 instead of --backend for local)
simtools-generate-test-resources --test_directory . --simtools_version vX.Y.Z \
    --runtime_environment_file simtools-tests/vX.Y.Z/integration_tests/run_time.yml \
    --backend htcondor --overwrite_collection_files   # add --config_file <workflow> to retry one

# Science tests
simtools-run-science-tests --release_dir simtools-tests/vX.Y.Z/science_tests --dry_run

# Lint
pre-commit run --all-files
```

Pre-commit runs ruff, pylint, yamllint (strict, 300 cols), codespell, shellcheck, actionlint, and blocks direct commits to `main`. Science tests need `SIMTOOLS_SCIENCE_TESTS_ROOT` (absolute path; local env or untracked `.env`). Keep `.env` and site-specific paths out of Git.

## Conventions worth knowing

- Every change to `static/` requires a matching `static_manifest.yml` update.
- Workflows within one `*.config.yml` run sequentially; split independent simulations into separate workflows to parallelize. Use `__INTEGRATION_TESTS_DIRECTORY__/tmp/` for scratch (never commit `tmp/`, `tmp_application_output/`, `log_files/jobs/`).
- `--overwrite_collection_files` leaves obsolete products behind; check for stale outputs when removing workflows or changing thresholds.
- CI (`CI-test-resources.yml`) installs `simtools` (default ref `main`, overridable via `workflow_dispatch` inputs or companion development branches via `.github/scripts/companion_refs.sh`) and validates all versions.
