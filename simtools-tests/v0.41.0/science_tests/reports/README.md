# Science tests &middot; v0.41.0

Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0

## Array elements

| Entity | Status | Optics | Cumulative PSF | Telescope throughput | Pedestals | Flasher response | DC flasher illumination | Bias curves | Night-sky background rates |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [LSTN-01](LSTN-01/README.md) | **fail** | pass | pass | pass | pass | fail | - | not run | not run |
| [LSTN-02](LSTN-02/README.md) | **fail** | pass | - | pass | pass | fail | - | not run | not run |
| [MSTN-01](MSTN-01/README.md) | **fail** | pass | - | pass | pass | fail | - | not run | not run |
| [LSTS-01](LSTS-01/README.md) | **fail** | pass | - | pass | pass | fail | - | not run | not run |
| [MSTS-01](MSTS-01/README.md) | **fail** | review | - | pass | pass | fail | incomplete | not run | not run |
| [SSTS-01](SSTS-01/README.md) | **not run** | pass | - | pass | pass | - | - | not run | not run |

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
| Telescope throughput | telescope | `telescope_throughput`, `compare.telescope_throughput` | On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. |
| Pedestals | telescope | `pedestals`, `compare.pedestals` | Pixel pedestal level and noise from pedestal events with the site's dark NSB. |
| Flasher response | telescope | `flasher_response.scan`, `compare.flasher_response` | Mean charge of pixel 0 against flasher intensity, high and low gain. |
| DC flasher illumination | telescope | `flasher_dc.scan` | Pixel rates under continuous flat-field illumination. |
| Bias curves | telescope | `derive.bias_curves`, `compare.bias_curves` | Trigger rates from NSB and protons against the discriminator threshold. |
| Night-sky background rates | telescope | `compare.nsb_equivalence` | Pixel NSB rates of the gamma production. |
| Atmosphere | site | `compare.atmospheres` | Atmospheric profiles and transmission of the site models; independent of the simulation chain. |
| Gamma showers | site | `derive.trigger_histograms`, `compare.trigger_histograms`, `compare.equivalence` | Trigger distributions and trigger probabilities of gamma showers for the site's array layout. |
| Computing resources | computing | `compare.compute_resources` | CPU time, memory and output size of the productions. |
