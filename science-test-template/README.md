# Science-test template

Shared definitions for `simtools-run-science-tests` (guide:
`simtools/docs/source/developer-guide/testing_science.md`). Files: `catalogue.yml` (tests),
`workflows/` (application steps), `acceptance/` (expected products and numerical rules),
`sites/` (site templates).

## obdeect chain (v0.41.0)

`simtools-tests/v0.41.0/science_tests/` runs the obdeect chain, including the native camera model,
as the candidate and compares it with the sim_telarray products of v0.40.0 (model 8.0.0, released
simulation models). The chain is set in its `release.yml` under `configuration_overrides`
(stage lists from `simtools/src/simtools/resources/simulation_software.yml`):

- air showers: `corsika, corsika_to_stream, obdeect_atmosphere, obdeect_optics, obdeect_camera`
- flasher: `obdeect_flasher, obdeect_camera`

Tests: `production.gamma.*`, `derive.trigger_histograms`, `compare.obdeect.trigger_histograms`,
`production.bias_curves.*`, `derive.bias_curves`, `compare.obdeect.bias_curves`,
`flasher_response.scan`. Acceptance limits for the obdeect rules are provisional; the equivalence
gates are evaluated by `simtools-compare-science-results --comparison_type equivalence`.

Dry run (set `SIMTOOLS_SCIENCE_TESTS_ROOT`; production is submitted only after grid review):

```console
simtools-run-science-tests --release_dir simtools-tests/v0.41.0/science_tests \
  --context_file simtools-tests/v0.41.0/science_tests/context.yml --dry_run \
  --site north --site south --test production.gamma.grid
```
