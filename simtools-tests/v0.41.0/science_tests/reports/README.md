# Science tests &middot; v0.41.0

Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

## Array elements

| Entity | Status | Optics | Cumulative PSF | Telescope throughput | Mirrors and structure | Telescope transmission | Pedestals | Flasher response | Camera response from the flasher scan | Single photoelectrons | Illuminator | DC flasher illumination | Bias curves | Image parameters | Night-sky background rates |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [LSTN-01](LSTN-01/README.md) | **fail** | review | pass | pass | pass | review | review | fail | fail | recorded | incomplete | - | not run | not run | not run |
| [LSTN-02](LSTN-02/README.md) | **fail** | review | - | pass | pass | review | review | fail | fail | recorded | incomplete | - | not run | not run | not run |
| [MSTN-01](MSTN-01/README.md) | **fail** | review | - | pass | pass | review | review | fail | fail | recorded | incomplete | - | not run | not run | not run |
| [LSTS-02](LSTS-02/README.md) | **fail** | review | - | pass | pass | review | review | fail | fail | recorded | incomplete | - | not run | not run | not run |
| [MSTS-01](MSTS-01/README.md) | **fail** | review | - | pass | pass | review | review | fail | fail | recorded | incomplete | incomplete | not run | not run | not run |
| [SSTS-01](SSTS-01/README.md) | **fail** | review | - | pass | pass | review | review | fail | fail | - | incomplete | - | not run | not run | not run |

## Sites

| Entity | Status | Atmosphere | Site checks | Atmospheric transmission | Gamma showers |
| --- | --- | --- | --- | --- | --- |
| [OBS-North](OBS-North/README.md) | **review** | pass | recorded | review | not run |
| [OBS-South](OBS-South/README.md) | **review** | pass | recorded | review | not run |

## Calibration devices

| Entity | Status | Flasher illumination | Flasher pulse shape |
| --- | --- | --- | --- |
| [calibration](calibration/README.md) | **recorded** | recorded | recorded |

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
| not run | Not executed yet (for example, waits for a scheduled production). |
| pass | Ran; results within the acceptance limits. |
| no reference | Ran; the reference has no products to compare with. |
| recorded | Ran; products recorded, the test has no comparison. |

A test's status is the first status of its checks in the order of this table; an entity's status is the first status of its tests. A test with one passing and one missing reference is a pass. Dashes mark tests that do not apply.

## Tests

| Test | Entity | Runner tests | What is shown |
| --- | --- | --- | --- |
| Optics | telescope | `optics`, `compare.optics` | D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed). D68, photon arrival time at the camera entrance and incidence angle on the focal surface where recorded. |
| Cumulative PSF | telescope | `psf.cumulative` | On-axis cumulative point-spread function compared with the measured curve. |
| Telescope throughput | telescope | `telescope_throughput`, `compare.telescope_throughput` | On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release. |
| Mirrors and structure | telescope | `mirror_structure`, `compare.mirror_structure` | Mirror reflectivity (mean over 300-550 nm), facets, mirror area and shadowing of the model; values of model inputs, run once per release. Measured MST reflectivities are of two facet types whose site is not confirmed. |
| Telescope transmission | telescope | `transmission`, `compare.transmission` | Telescope transmission against off-axis angle (model parameter telescope_transmission): sim_telarray formula and obdeect ray tracing. |
| Pedestals | telescope | `pedestals`, `compare.pedestals` | Pixel pedestal level and noise from pedestal events with the site's dark NSB. |
| Flasher response | telescope | `flasher_response.scan`, `compare.flasher_response` | Mean charge and pulse timing (mean waveform) of pixel 0 against flasher intensity, high and low gain. |
| Camera response from the flasher scan | telescope | `flasher_response.scan`, `compare.flasher_response` | All pixels: trigger fraction, charge in low and switched gain, pixel-to-pixel spread, saturated fraction and resolution against flasher intensity. Charges are of triggered events only. |
| Single photoelectrons | telescope | `flasher_response.single_pe` | Pixel charges at about 0.1 photoelectrons per pixel, every event read out. sim_telarray only: obdeect writes triggered events only. |
| Illuminator | telescope | `illuminator`, `compare.illuminator` | Camera image of a distant illuminator. The obdeect flavour uses obdeect for the light source, atmosphere and optics, and sim_telarray for the camera. |
| DC flasher illumination | telescope | `flasher_dc.scan` | Pixel rates under continuous flat-field illumination. |
| Bias curves | telescope | `derive.bias_curves`, `compare.bias_curves` | Trigger rates from NSB and protons against the discriminator threshold. |
| Image parameters | telescope | `derive.image_parameters`, `compare.image_parameters` | Size, width, length and trigger multiplicity of the gamma-ray images of the production, from true photo-electrons (no night-sky background) after tail-cut cleaning. |
| Night-sky background rates | telescope | `compare.nsb_equivalence` | Pixel NSB rates of the gamma production. |
| Atmosphere | site | `compare.atmospheres` | Atmospheric profiles and transmission of the site models; independent of the simulation chain. |
| Site checks | site | `site.checks` | Height convention, UTM reference points, extinction and dark-sky NSB of the site model. Recorded values; limits are advisory. |
| Atmospheric transmission | site | `transmission`, `compare.transmission` | Transmission to the telescope platforms against wavelength, emission altitude and zenith angle: sim_telarray interpolation (calculated by simtools) and obdeect. sim_telarray applies the plane-parallel airmass also to CURVED input. |
| Gamma showers | site | `derive.trigger_histograms`, `compare.trigger_histograms`, `compare.equivalence` | Trigger distributions and trigger probabilities of gamma showers for the site's array layout. |
| Flasher illumination | calibration | `calibration_devices` | Camera illumination by the flat-fielding flasher of each telescope, calculated from the model parameters (flat camera, no pixel response), and the fraction of the light blocked by the telescope (obdeect optical model). Recorded without a verdict. |
| Flasher pulse shape | calibration | `calibration_devices` | Emission time profile of each flasher, as the light-emission programs interpret the model parameter. Recorded without a verdict. |
| Computing resources | computing | `compare.compute_resources` | CPU time, memory and output size of the productions. |
