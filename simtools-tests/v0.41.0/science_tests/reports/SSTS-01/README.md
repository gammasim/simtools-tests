[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site South

# SSTS-01

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: fail** (most severe test status)

| Test | Status |
| --- | --- |
| [Optics](#optics) | review |
| [Telescope throughput](#telescope-throughput) | pass |
| [Mirrors and structure](#mirrors-and-structure) | pass |
| [Telescope transmission](#telescope-transmission) | review |
| [Pedestals](#pedestals) | review |
| [Flasher response](#flasher-response) | fail |
| [Camera response from the flasher scan](#camera-response-from-the-flasher-scan) | fail |
| [Illuminator](#illuminator) | incomplete |
| [Bias curves](#bias-curves) | not run |
| [Image parameters](#image-parameters) | not run |
| [Night-sky background rates](#night-sky-background-rates) | not run |

## Optics

**Status: review**

D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed). D68, photon arrival time at the camera entrance and incidence angle on the focal surface where recorded.

![Optics](optics.png)

| Source | D80 on-axis (cm) | D80 at 4 deg (cm) | Eff. area on-axis (m2) | Eff. focal length at 1 deg (cm) | D68 on-axis (cm) | Time RMS on-axis (ns) | Delay at 4 deg (ns) | Incidence on focal on-axis (deg) | Incidence RMS on focal on-axis (deg) | Incidence on primary on-axis (deg) | Incidence RMS on primary on-axis (deg) | Incidence on secondary on-axis (deg) | Incidence RMS on secondary on-axis (deg) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.705 | 0.6522 | 7.493 | 214.8 | 0.6036 | 0.006042 | -0.0008502 | 46.67 | 9.847 | 9.844 | 1.245 | 33.19 | 6.139 |
| v0.41.0 obdeect | 0.7051 | 0.6525 | 7.484 | 214.8 | 0.6034 | 0.005939 | -0.0008686 | 46.68 | 9.855 | 9.848 | 1.243 | 33.21 | 6.137 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (4): LSTS-02: advisory tolerance exceeded for time_rms (off_x=0 deg, off_y=0 deg). Within advisory tolerances (106). |

## Telescope throughput

**Status: pass**

On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release.

![Telescope throughput](throughput.png)

| Source | Telescope efficiency | Camera efficiency | Mirror reflectivity | Cherenkov/sqrt(NSB) |
| --- | --- | --- | --- | --- |
| v0.41.0 | 0.3135 | 0.3378 | 0.8713 | 0.4481 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `telescope_throughput` |  | pass |  |
| v0.41.0 | `compare.telescope_throughput` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/telescope_throughput/*/*_summary_*.yml |

## Mirrors and structure

**Status: pass**

Mirror reflectivity (mean over 300-550 nm), facets, mirror area and shadowing of the model; values of model inputs, run once per release. Measured MST reflectivities are of two facet types whose site is not confirmed.

![Mirrors and structure](mirror_structure.png)

| Source | reflectivity_mean | secondary_reflectivity_mean | n_facets | mirror_area (m2) | camera_body_diameter (m) | camera_body_area_fraction | explicit_structure | n_structure_elements | parameterised_shadowed_fraction |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 | 0.928 | 0.8803 | 18.0 | 11.16 | 0.57 | 0.02912 | 0.0 | 0.0 | 0.04 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `mirror_structure` |  | pass |  |
| v0.41.0 | `compare.mirror_structure` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/mirror_structure/*/mirror_structure_summary_*.yml |

## Telescope transmission

**Status: review**

Telescope transmission against off-axis angle (model parameter telescope_transmission): sim_telarray formula and obdeect ray tracing.

![Telescope transmission](transmission.png)

| Source | On axis | At 5 deg | Max. deviation from expectation |
| --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.96 | 0.9302 | 0.0 |
| v0.41.0 obdeect | 0.96 | 0.9302 | 3.3e-16 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `transmission` |  | pass |  |
| v0.41.0 sim_telarray | `compare.transmission` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/transmission/*/*_transmission.ecsv |
| v0.41.0 obdeect | `transmission` |  | pass |  |
| v0.41.0 obdeect | `compare.transmission` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (1): Numerical acceptance is advisory; review required. Within advisory tolerances (6). |

## Pedestals

**Status: review**

Pixel pedestal level and noise from pedestal events with the site's dark NSB.

![Pedestals](pedestals.png)

| Source | HG median pedestal | HG median RMS |
| --- | --- | --- |
| v0.41.0 sim_telarray | 1000.0 | 5.719 |
| v0.41.0 obdeect | 1000.0 | 5.721 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `pedestals` |  | pass |  |
| v0.41.0 sim_telarray | `compare.pedestals` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/pedestals/*/pedestal_summary.ecsv |
| v0.41.0 obdeect | `pedestals` |  | pass |  |
| v0.41.0 obdeect | `compare.pedestals` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (5): LSTS-02: advisory tolerance exceeded for rms_outlier_fraction (HG). 1 of 3 values beyond tolerance: rms_outlier_fraction (HG) |

## Flasher response

**Status: fail**

Mean charge and pulse timing (mean waveform) of pixel 0 against flasher intensity, high and low gain.

![Flasher response](flasher_response.png)

| Source | HG charge at 3e+06 ph |
| --- | --- |
| v0.40.0 | 33930.0 |

No products: v0.41.0 sim_telarray, v0.41.0 obdeect.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.5949: outside [-inf, 0.01]. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=4.9: outside [-inf, 0.01]. |

## Camera response from the flasher scan

**Status: fail**

All pixels: trigger fraction, charge in low and switched gain, pixel-to-pixel spread, saturated fraction and resolution against flasher intensity. Charges are of triggered events only.

No products: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.5949: outside [-inf, 0.01]. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=4.9: outside [-inf, 0.01]. |

## Illuminator

**Status: incomplete**

Camera image of a distant illuminator. The obdeect flavour uses obdeect for the light source, atmosphere and optics, and sim_telarray for the camera.

No products: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `illuminator` |  | incomplete | Command failed with return code 2. Standard error: usage: simulate_illuminator [-h] [--write_hdata] [--image_summary]                             [--light_source LIGHT_SOURCE] [--simulate_all]                             [--max_workers MAX_WORKERS]                             [--light_source_posi... |
| v0.41.0 sim_telarray | `compare.illuminator` | regression vs v0.40.0 | blocked | Dependency failed or is not complete. |
| v0.41.0 obdeect | `illuminator` |  | incomplete | Command failed with return code 2. Standard error: usage: simulate_illuminator [-h] [--write_hdata] [--image_summary]                             [--light_source LIGHT_SOURCE] [--simulate_all]                             [--max_workers MAX_WORKERS]                             [--light_source_posi... |
| v0.41.0 obdeect | `compare.illuminator` | cross_chain vs v0.41.0-sim_telarray | blocked | Dependency failed or is not complete. |

## Bias curves

**Status: not run**

Trigger rates from NSB and protons against the discriminator threshold.

![Bias curves](bias_curves.png)

| Source | Thresholds | NSB rate at 6 (Hz) | Proton rate at 6 (Hz) |
| --- | --- | --- | --- |
| v0.40.0 | 10 | 227500.0 | 663.9 |

No products: v0.41.0 sim_telarray, v0.41.0 obdeect.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `derive.bias_curves` |  | not run | Not selected or not executed. |
| v0.41.0 sim_telarray | `compare.bias_curves` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `derive.bias_curves` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.bias_curves` |  | not run | Not selected or not executed. |

## Image parameters

**Status: not run**

Size, width, length and trigger multiplicity of the gamma-ray images of the production, from true photo-electrons (no night-sky background) after tail-cut cleaning.

No products: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `derive.image_parameters` |  | not run | Not selected or not executed. |
| v0.41.0 sim_telarray | `compare.image_parameters` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `derive.image_parameters` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.image_parameters` |  | not run | Not selected or not executed. |

## Night-sky background rates

**Status: not run**

Pixel NSB rates of the gamma production.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.nsb_equivalence` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.nsb_equivalence` |  | not run | Not selected or not executed. |
