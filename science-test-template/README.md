# Science-test template

Shared definitions for `simtools-run-science-tests` (guide:
`simtools/docs/source/developer-guide/testing_science.md`). Files: `catalogue.yml` (tests),
`workflows/` (application steps), `acceptance/` (expected products and numerical rules),
`sites/` (site templates).

`derive.image_parameters` and `compare.image_parameters` read the camera events of the gamma
production of both flavours (true photo-electrons, tail cuts 8/4) and compare size, width,
length and time gradient per telescope and zenith angle with advisory margins of 1 %.

## Release flavours (v0.41.0)

`simtools-tests/v0.41.0/science_tests/release.yml` declares two `flavours`, run in order with one
image, simulation models, interaction models, grids and base seed; only the simulation chain
differs. Products go to `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/<flavour>/<site>/<test>/`, runner
outputs to `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/<flavour>/runner/<site>/<test>/`, and the entity
reports (written by `simtools-report-science-tests`) to `reports/<entity>/README.md` of the release.
A missing reference gives `no_reference`, not a failure.

| Flavour | Comparisons | Reference |
| --- | --- | --- |
| `sim_telarray` | regression | v0.40.0 (unflavoured layout; runner outputs in `v0.40.0/runner/`) |
| `obdeect` | cross-chain | `sim_telarray` flavour of the same release |

`exclude_tests` keeps chain-independent tests (throughput, atmospheres, site checks) and tests
without an obdeect chain (pedestals, flasher DC) in the `sim_telarray` flavour only. Run one
flavour with `--flavour`. Both chains use the same seeds for each run; the equivalence test treats the runs as
independent, which overestimates the uncertainty if their results are positively correlated.

- air showers: `corsika, corsika_to_stream, obdeect_atmosphere, obdeect_optics, obdeect_camera`
- flasher: `obdeect_flasher, obdeect_optics, obdeect_camera`
- illuminator: `obdeect_illuminator, obdeect_atmosphere, obdeect_optics,
  sim_telarray:bypass_optics=camera_entrance` (the obdeect camera output holds no
  photoelectrons)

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
