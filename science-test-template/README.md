# Science-test template

Shared definitions for `simtools-run-science-tests` (guide:
`simtools/docs/source/developer-guide/testing_science.md`). Files: `catalogue.yml` (tests),
`workflows/` (application steps), `acceptance/` (expected products and numerical rules),
`sites/` (site templates).

## obdeect chain (v0.41.0)

`simtools-tests/v0.41.0/science_tests/` runs the obdeect chain, including the native camera model,
as the candidate and compares it with the sim_telarray products of v0.40.0 (model 8.0.0, released
simulation models). The release sets the air-shower chain in `release.yml`. Each site sets the
flasher chain in `telescope_configuration_overrides` for the simulation step.

- air showers: `corsika, corsika_to_stream, obdeect_atmosphere, obdeect_optics, obdeect_camera`
- flasher: `obdeect_flasher, obdeect_camera`

Tests: `production.gamma.*`, `derive.trigger_histograms`, `compare.obdeect.trigger_histograms`,
`production.bias_curves.*`, `derive.bias_curves`, `compare.obdeect.bias_curves`,
`flasher_response.scan`, and `compare.obdeect.equivalence`.

Before running the equivalence comparison, provide `equivalence/samples.yml` under each site's
baseline and candidate directories. The comparison uses provisional acceptance limits.
Any nonzero `summary.non_pass_count` fails the gate.

Dry run (set `SIMTOOLS_SCIENCE_TESTS_ROOT`; production is submitted only after grid review):

```console
simtools-run-science-tests --release_dir simtools-tests/v0.41.0/science_tests \
  --context_file simtools-tests/v0.41.0/science_tests/context.yml --dry_run \
  --site north --site south --test production.gamma.grid
```
