# Science tests &middot; v0.41.0

Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+g07b8230 | v7.8050 | not installed | v2025-11-30-rc | 0.20.1 | `simtools-prod_20261230d-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+g07b8230 | v7.8050 | not installed | v2025-11-30-rc | 0.20.1 | `simtools-prod_20261230d-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

## Array elements

| Entity | Status | Optics | Cumulative PSF | Telescope throughput | Pedestals | Flasher response | DC flasher illumination | Bias curves | Night-sky background rates |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [LSTN-01](LSTN-01/README.md) | **fail** | pass | pass | pass | pass | fail | - | pass | not run |
| [LSTN-02](LSTN-02/README.md) | **fail** | pass | - | pass | pass | fail | - | pass | not run |
| [MSTN-01](MSTN-01/README.md) | **fail** | pass | - | pass | pass | fail | - | pass | not run |
| [LSTS-01](LSTS-01/README.md) | **fail** | pass | - | pass | pass | fail | - | incomplete | not run |
| [MSTS-01](MSTS-01/README.md) | **fail** | pass | - | pass | pass | fail | incomplete | incomplete | not run |
| [SSTS-01](SSTS-01/README.md) | **incomplete** | pass | - | pass | pass | - | - | incomplete | not run |

## Sites

| Entity | Status | Atmosphere | Gamma showers |
| --- | --- | --- | --- |
| [OBS-North](OBS-North/README.md) | **not run** | pass | not run |
| [OBS-South](OBS-South/README.md) | **not run** | pass | not run |

## Other

| Entity | Status | Computing resources |
| --- | --- | --- |
| [computing](computing/README.md) | **not run** | not run |

## Sources

| Source | Products | Runner outputs |
| --- | --- | --- |
| v0.41.0 sim_telarray | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/sim_telarray` | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/sim_telarray/runner` |
| v0.41.0 obdeect | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/obdeect` | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/obdeect/runner` |
| v0.40.0 | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0` | `$SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/runner` |

## Statuses

| Status | Meaning |
| --- | --- |
| fail | Ran; a result is outside a required limit. |
| incomplete | Started, but products are missing or a step failed. |
| review | Ran; outside an advisory limit, or too few events for a verdict. |
| not run | Not executed yet (for example, waits for an HTCondor production). |
| pass | Ran; results within the acceptance limits. |
| no reference | Ran; the reference has no products to compare with. |
| recorded | Ran; products recorded, the test has no comparison. |

A test's status is the first status of its checks in the order of this table; an entity's status is the first status of its tests. A test with one passing and one missing reference is a pass. Dashes mark tests that do not apply.

## Tests

| Test | Entity | Runner tests | What is shown |
| --- | --- | --- | --- |
| Optics | telescope | `optics`, `compare.optics` | D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed). |
| Cumulative PSF | telescope | `psf.cumulative` | On-axis cumulative point-spread function compared with the measured curve. |
| Telescope throughput | telescope | `telescope_throughput`, `compare.telescope_throughput` | On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release. |
| Pedestals | telescope | `pedestals`, `compare.pedestals` | Pixel pedestal level and noise from pedestal events with the site's dark NSB. sim_telarray only: simtools-simulate-pedestals has no obdeect chain yet. |
| Flasher response | telescope | `flasher_response.scan`, `compare.flasher_response` | Mean charge of pixel 0 against flasher intensity, high and low gain. |
| DC flasher illumination | telescope | `flasher_dc.scan` | Pixel rates under continuous flat-field illumination. |
| Bias curves | telescope | `derive.bias_curves`, `compare.bias_curves` | Trigger rates from NSB and protons against the discriminator threshold. |
| Night-sky background rates | telescope | `compare.nsb_equivalence` | Pixel NSB rates of the gamma production. |
| Atmosphere | site | `compare.atmospheres` | Atmospheric profiles and transmission of the site models; independent of the simulation chain. |
| Gamma showers | site | `derive.trigger_histograms`, `compare.trigger_histograms`, `compare.equivalence` | Trigger distributions and trigger probabilities of gamma showers for the site's array layout. |
| Computing resources | computing | `compare.compute_resources` | CPU time, memory and output size of the productions. |
