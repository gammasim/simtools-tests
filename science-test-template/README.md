# Science-test template

Shared definitions for `simtools-run-science-tests` (guide:
`simtools/docs/source/developer-guide/testing_science.md`). Files: `catalogue.yml` (tests),
`workflows/` (application steps), `acceptance/` (expected products and numerical rules),
`sites/` (site templates).

## obdeect chain (v0.41.0)

`simtools-tests/v0.41.0/science_tests/` runs the obdeect chain, including the native camera model,
as the candidate (model 8.0.0, released simulation models). `release.yml` declares the comparison
mode, reference and acceptance of each test:

| Test | Mode | Reference | Acceptance |
| --- | --- | --- | --- |
| `compare.obdeect.equivalence` (gamma counts, probabilities) | cross-chain | v0.41.0-simtel | required |
| `compare.obdeect.trigger_histograms` (multiplicity, core distance) | cross-chain | v0.41.0-simtel | required |
| `compare.flasher_response` | cross-chain | v0.41.0-simtel | required |
| `compare.obdeect.nsb_equivalence` | regression | v0.40.0 | advisory |
| `compare.obdeect.bias_curves` (includes protons) | regression | v0.40.0 | advisory |
| `compare.compute_resources`, `flasher_response.scan` | reference only | none | recorded |

`simtools-tests/v0.41.0-simtel/science_tests/` generates the sim_telarray reference with the same
image, simulation models, interaction models, grids and base seed. Run it before the v0.41.0
comparisons. Both chains use the same seeds for each run; the equivalence test treats the runs as
independent, which overestimates the uncertainty if their results are positively correlated.

The release sets the air-shower chain in `release.yml`. Each site sets the
flasher chain in `telescope_configuration_overrides` for the simulation step.

- air showers: `corsika, corsika_to_stream, obdeect_atmosphere, obdeect_optics, obdeect_camera`
- flasher: `obdeect_flasher, obdeect_camera`

The equivalence comparisons read gamma runs from each site's `gamma` production and NSB rates
from `derived/bias_curves`. Limits are provisional. Failed or missing comparisons fail the test.
If the only other verdicts are `UNDERPOWERED`, the test is `underpowered`, which also blocks
qualification. The advisory NSB comparison reports both cases as `advisory` and blocks nothing.

Dry run (set `SIMTOOLS_SCIENCE_TESTS_ROOT`; production is submitted only after grid review):

```console
simtools-run-science-tests --release_dir simtools-tests/v0.41.0/science_tests \
  --context_file simtools-tests/v0.41.0/science_tests/context.yml --dry_run \
  --site north --site south --test production.gamma.grid
```
