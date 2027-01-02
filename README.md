# simtools-tests

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21070798.svg)](https://doi.org/10.5281/zenodo.21070798)

Versioned test resources and generated artifacts for
[simtools](https://github.com/gammasim/simtools) integration and science-validation workflows.

## Integration tests

Directory for integration tests is `simtools-tests/<resource-version>/integration_tests/`.
Used by [simtools CI-integration workflows](https://github.com/gammasim/simtools/blob/main/.github/workflows/CI-integrationtests.yml).

| Path | Lifecycle |
| --- | --- |
| `config_files/` | Versioned workflow inputs. |
| `static/` | Hand-maintained inputs; update `static/static_manifest.yml` with every change. |
| `downloaded/` | Inputs fetched from `config_files/download_files.yml`; regenerated from external GitLab URLs. |
| `generated/` | Workflow outputs collected as reference products. |
| `run_time.yml` | Container/runtime image, mounts, network, and environment-file configuration. |
| `log_files/` | Workflow logs, collected simulation logs and local scheduler records (not kept for every version). |

Legacy integration-test files are kept in `simtools-tests/legacy/` and are not maintained by current CI.

### Prepare a resource version

Run the following commands from the root of this repository with the `simtools` environment
activated. Replace the example versions with the target release and its template.

```bash
resource_version="vX.Y.Z"
template_version="vA.B.C"
test_dir="simtools-tests/$resource_version/integration_tests"
```

**New directory.** If `$test_dir` does not exist, initialize it and validate the static inputs
before submitting jobs. This copies `config_files/`, `static/` and the template's `run_time.yml`
if present. It leaves downloads and simulations for the generation step.

```bash
simtools-generate-test-resources --test_directory . \
    --simtools_version "$resource_version" \
    --template_version "$template_version" --test_static_files
```

**Existing directory.** The generator skips template initialization whenever `$test_dir` exists,
even if it contains only science-test inputs. Compare it with the template and copy missing
workflow files, static inputs and runtime settings. Preserve release-specific files. Merge
`static/static_manifest.yml` entries from both directories, keeping one entry per static file
with its relative path, description and SHA-256 checksum. After any changes, validate again.

```bash
simtools-generate-test-resources --test_directory . \
    --simtools_version "$resource_version" --test_static_files
```

### Configure the runtime

Review `$test_dir/run_time.yml` for the target release. The submit host needs access to the
GitLab URLs in `config_files/download_files.yml`. For HTCondor, install the `htcondor` extra
in the submitting Python environment. Workers need the same checkout, Python environment,
image and data at the same absolute paths on shared storage. See the
[execution backend guide](https://github.com/gammasim/simtools/blob/main/docs/source/user-guide/execution_backends.md)
for permissions and scheduler settings.

For Apptainer, replace the example paths below with absolute paths visible to the workers.
Bind this checkout read-write and the simulation models and interaction tables read-only.
Leave `container_image` unset in the HTCondor backend configuration because the workflow
launches each application in the specified image.

```yaml
---
runtime_environment:
  container_engine: apptainer
  image: /shared/images/simtools-prod.sif
  options:
    - --cleanenv
    - --bind /shared/simtools-tests
    - --bind /shared/simulation-models:/shared/simulation-models:ro
    - --bind /shared/interaction-tables:/shared/interaction-tables:ro
    - --env SIMTOOLS_TESTS_PATH=/shared/simtools-tests
    - --env SIMTOOLS_SIMULATION_MODELS_PATH=/shared/simulation-models
    - --env SIMTOOLS_CORSIKA_INTERACTION_TABLE_PATH=/shared/interaction-tables
```

For Podman or Docker, configure the corresponding engine, image, mounts and environment file.
Use `../simtools/.env_template` as a starting point for a local `.env`. Check the container
paths for `SIMTOOLS_SIM_TELARRAY_PATH` and `SIMTOOLS_CORSIKA_PATH`. For a local Git model source,
use `SIMTOOLS_SIMULATION_MODELS_GIT_PATH` and `SIMTOOLS_SIMULATION_MODELS_GIT_REVISION` in
place of `SIMTOOLS_SIMULATION_MODELS_PATH`. Keep credentials and local environment files out of Git.

### Generate resources with HTCondor

```bash
simtools-generate-test-resources --test_directory . \
    --simtools_version "$resource_version" \
    --runtime_environment_file "$test_dir/run_time.yml" \
    --backend htcondor --overwrite_collection_files
```

The submit host downloads inputs once, submits one job per `*.config.yml` workflow and waits
for completion. Steps within a workflow run in order. Separate independent simulations into
distinct workflows to run them concurrently, for example one per bias-curve sample and
threshold. Use `__INTEGRATION_TESTS_DIRECTORY__/tmp/` for intermediate files and distinct
filenames for collected outputs. The overwrite option replaces matching files and leaves
obsolete products in place.

Pass `--backend_config /path/to/htcondor.yml` for resource requests. For local generation,
replace `--backend htcondor` with `--n_workers 4`. See the
[generator guide](https://github.com/gammasim/simtools/blob/main/docs/source/user-guide/applications/simtools-generate-test-resources.md)
for command options.

### Monitor and retry

Use `condor_q` in another terminal. Check the generator's exit status, workflow logs in
`$test_dir/log_files/` and scheduler records under `$test_dir/log_files/jobs/`. An empty
queue alone does not confirm success.

To retry one workflow, set `workflow` to its filename relative to `config_files/`. This skips
downloads. If inputs are missing, run the full generation command with `--download_only` first.

```bash
workflow="generate_bias_curves_input_mstn-01_nsb_24.config.yml"
simtools-generate-test-resources --test_directory . \
    --simtools_version "$resource_version" \
    --runtime_environment_file "$test_dir/run_time.yml" \
    --backend htcondor --config_file "$workflow" --overwrite_collection_files
```

### Verify the resource set

1. Check every download target and workflow collection against its configured destination.
   Check for stale outputs when changing scan thresholds or removing workflows. Static
   validation covers only the files under `static/`.
2. Review `git status --short -- "$test_dir"`. Include the workflow inputs, static files and
   manifest, downloaded and generated resources, and required logs. Review runtime settings
   for site-specific paths. Exclude scratch directories such as `tmp/` and
   `tmp_application_output/`, scheduler records in `log_files/jobs/` and local environment files.
3. In the `simtools` checkout, set `simtools-tests.resource-version` in `dependency_versions.yml`
   to the target version. The Git ref selects the checkout independently. In the
   [integration-test environment](https://github.com/gammasim/simtools/blob/main/docs/source/developer-guide/testing_integration.md),
   point `SIMTOOLS_TESTS_PATH` at the `simtools-tests` checkout and run the suite from the `simtools` root.

```bash
export SIMTOOLS_TESTS_PATH=/shared/simtools-tests
pytest --no-cov tests/integration_tests/
```

## Science tests

This repository owns the shared `science-test-template/` resources and versioned
`simtools-tests/<version>/science_tests/` release configurations and reports. The `simtools`
repository owns the runner and its operating instructions. See the [science-test guide in
simtools](https://github.com/gammasim/simtools/blob/main/docs/source/developer-guide/testing_science.md)
for setup, execution, and result interpretation.

The results of each release are published in Git, in `simtools-tests/<version>/science_tests/reports/`:
one report per array element, site and computing, with one figure per test that overlays all
sources (release flavours, the previous release, measurements), key numbers and one status.

```text
reports/README.md            overview: entity x test status table, legend, sources
reports/LSTN-01/README.md    all tests of LSTN-01 (optics, PSF, throughput, pedestals, flasher, ...)
reports/OBS-North/README.md  atmosphere, site-check and gamma-shower tests of the site
reports/computing/README.md  computing resources
```

Write them after a run with
`simtools-report-science-tests --release_dir simtools-tests/<version>/science_tests`.
Products and runner outputs (per-test comparisons, release summaries) stay on the shared storage,
in `$SIMTOOLS_SCIENCE_TESTS_ROOT/<version>/<flavour>/` and its `runner/` directory.

### Science-test dependencies

Before running a release, configure the external paths in that release's `science_tests/context.yml`.
Set the shared storage root locally, using an absolute path:

```bash
export SIMTOOLS_SCIENCE_TESTS_ROOT=/path/to/shared/science_tests
```

Alternatively, put `SIMTOOLS_SCIENCE_TESTS_ROOT=/path/to/shared/science_tests` in an untracked `.env`
in the working directory, or in a file selected with `--env_file`. Context paths can then use
`${SIMTOOLS_SCIENCE_TESTS_ROOT}`, for example:

```yaml
__SCIENCE_CANDIDATE_PATH__: ${SIMTOOLS_SCIENCE_TESTS_ROOT}/v0.41.0
__SCIENCE_BASELINE_PATH__: ${SIMTOOLS_SCIENCE_TESTS_ROOT}/v0.40.0
```

The runner resolves the root before validating paths and preparing workflows, and rejects an
unset, empty, or relative root when the context references it. Explicit absolute context paths
remain supported. Keep filesystem-specific roots in local configuration. The shared dependencies
use these locations below the root:

| Context entry | Location below the root |
| --- | --- |
| `simulation_models_path` or `simulation_models_git_path` | `simulation-models` |
| `__CORSIKA_INTERACTION_TABLE_PATH__` | `corsika7-interaction-tables/interaction-tables` |
| `__PRODUCTION_CONFIGURATION_PATH__` | `production-configuration/data` |

The release context also requires the candidate/baseline directories and the versioned Apptainer image.
HTCondor workflows share their job settings through `science-test-template/profiles/htcondor.yml`.
The worker environment profile derives `SIMTOOLS_CORSIKA_INTERACTION_TABLE_PATH` from
`SIMTOOLS_SCIENCE_TESTS_ROOT`, so keep the matching `corsika7-interaction-tables/interaction-tables`
directory below that root. The HTCondor submit environment expands the variable before creating the
worker bind.
All resolved paths must be readable at the same location on the submit host and the HTCondor worker
inside Apptainer. Run the recommended `--preflight` before production submission; it validates these
paths on the worker before submitting the production job set.

### Run a release step by step

Run all commands from the root of this repository on a host that can submit HTCondor jobs and run
Apptainer. Production uses HTCondor; all other tests run on the submit host, each in the release
image. A release with flavours (for example `sim_telarray` and `obdeect`) runs every step per
flavour, `sim_telarray` first, because the `obdeect` cross-chain comparisons read its products.
A comparison whose reference (previous release or other flavour) lacks the products reports
`no_reference` when it is advisory; required comparisons currently report `incomplete` until the
pending simtools change for comparisons without reference products is available.

1. **Prepare the host.** Install `simtools` with the HTCondor extra (for example
   `pip install -e "../simtools[htcondor]"` in a virtual environment) and put its `bin` directory
   on `PATH`; production submission calls `simtools-simulate-prod` on the host. Get a valid
   Kerberos ticket or HTCondor token. Set the shared storage root:

   ```bash
   export SIMTOOLS_SCIENCE_TESTS_ROOT=/path/to/shared/science_tests
   release_dir="simtools-tests/vX.Y.Z/science_tests"
   run() { simtools-run-science-tests --release_dir "${release_dir}" \
       --context_file "${release_dir}/context.yml" "$@"; }
   ```

2. **Configure the release.** Create it from the templates (skip for an existing release):

   ```bash
   simtools-run-science-tests --release_dir "${release_dir}" --setup \
       --baseline_version vA.B.C --simulation_models_git_revision v0.19.0
   ```

   Edit `context.yml` (candidate and baseline directories, Apptainer image, model, CORSIKA and
   production-configuration paths; see [Science-test dependencies](#science-test-dependencies))
   and review `release.yml` (flavours, comparisons, seeds), `sites/*.yml` (telescopes) and the
   shared definitions in `science-test-template/`. Copy the image into the candidate directory.

3. **Validate without running anything.** This lists the planned tests, runtimes and outputs:

   ```bash
   run --dry_run
   ```

4. **Generate and review the production grids.** Both flavours use the same grid points and seeds.

   ```bash
   run --test production.gamma.grid production.bias_curves.grid
   ```

   Review `$SIMTOOLS_SCIENCE_TESTS_ROOT/vX.Y.Z/<flavour>/{north,south}_job_grid.ecsv` (zenith,
   energy bins, runs, model version, interaction models, `extrapolated_limits`) and the bias-curve
   grids in `<flavour>/<site>/bias_curves/<telescope>/scan_grids/`. A reviewed grid is not changed
   by later steps; regenerate it only on purpose.

5. **Submit the production.** `--preflight` runs one worker canary per site before submission.
   Submission returns at once; the jobs run on HTCondor.

   ```bash
   for flavour in sim_telarray obdeect; do
       run --flavour "${flavour}" --allow_production --preflight \
           --test production.gamma production.bias_curves.submit
   done
   ```

   Monitor with `condor_q`. Keep the directory the jobs were submitted from until they end (it
   is their working directory). Do not remove and resubmit running productions.

6. **Run the direct tests** while the production runs (optics, PSF, throughput, flasher,
   pedestals, transmission, illuminator, mirrors, atmospheres, site checks). Use `--dry_run`
   without `--test` to list the tests of a flavour; select them per flavour and site, for example:

   ```bash
   run --flavour sim_telarray --site north --max_workers 8 \
       --test optics compare.optics pedestals compare.pedestals
   ```

7. **Collect, derive and compare** after the jobs have ended, per flavour and `sim_telarray`
   first. Rerun while collection reports `pending`; add `--recover_production` to retry failed
   jobs (successful jobs are kept).

   ```bash
   for flavour in sim_telarray obdeect; do
       run --flavour "${flavour}" --allow_production \
           --test production.bias_curves.collect derive.bias_curves compare.bias_curves \
           compare.nsb_equivalence production.gamma.collect derive.trigger_histograms \
           compare.trigger_histograms compare.equivalence derive.image_parameters \
           compare.image_parameters compare.compute_resources
   done
   ```

   Alternatively, `run --flavour <flavour> --resume_release --allow_production` resolves all
   dependencies, reuses reviewed grids and existing products, and submits only what is missing.

8. **Write and publish the reports.**

   ```bash
   simtools-report-science-tests --release_dir "${release_dir}"
   ```

   Review `reports/README.md` and the entity reports, then commit `reports/` in a pull request.
   Runner outputs (per-test comparisons, `release-summary.md`, `acceptance.md`) stay in
   `$SIMTOOLS_SCIENCE_TESTS_ROOT/vX.Y.Z/<flavour>/runner/`.

See the [science-test guide in simtools](https://github.com/gammasim/simtools/blob/main/docs/source/developer-guide/testing_science.md)
for options (`--overwrite`, `--run_label`, `--site`), comparison modes and result interpretation.
