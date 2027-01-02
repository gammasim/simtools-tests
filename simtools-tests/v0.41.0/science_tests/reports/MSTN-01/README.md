[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# MSTN-01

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
| [Single photoelectrons](#single-photoelectrons) | recorded |
| [Illuminator](#illuminator) | incomplete |
| [Bias curves](#bias-curves) | not run |
| [Image parameters](#image-parameters) | not run |
| [Night-sky background rates](#night-sky-background-rates) | not run |

## Optics

**Status: review**

D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed). D68, photon arrival time at the camera entrance and incidence angle on the focal surface where recorded.

![Optics](optics.png)

| Source | D80 on-axis (cm) | D80 at 4 deg (cm) | Eff. area on-axis (m2) | Eff. focal length at 1 deg (cm) | D68 on-axis (cm) | Time RMS on-axis (ns) | Delay at 4 deg (ns) | Incidence on focal on-axis (deg) | Incidence RMS on focal on-axis (deg) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 1.93 | 7.457 | 89.24 | 1646.0 | 1.595 | 0.7163 | 0.151 | 15.46 | 4.469 |
| v0.41.0 obdeect | 1.935 | 7.51 | 89.34 | 1647.0 | 1.598 | 0.7166 | 0.1504 | 15.48 | 4.465 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (6): LSTN-01: advisory tolerance exceeded for time_rms (off_x=0 deg, off_y=0 deg). 1 of 70 values beyond tolerance: eff_flen (off_x=1 deg, off_y=0 deg) |

## Telescope throughput

**Status: pass**

On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release.

![Telescope throughput](throughput.png)

| Source | Telescope efficiency | Camera efficiency | Mirror reflectivity | Cherenkov/sqrt(NSB) |
| --- | --- | --- | --- | --- |
| v0.41.0 | 0.2753 | 0.2748 | 0.939 | 0.5179 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `telescope_throughput` |  | pass |  |
| v0.41.0 | `compare.telescope_throughput` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/telescope_throughput/*/*_summary_*.yml |

## Mirrors and structure

**Status: pass**

Mirror reflectivity (mean over 300-550 nm), facets, mirror area and shadowing of the model; values of model inputs, run once per release. Measured MST reflectivities are of two facet types whose site is not confirmed.

![Mirrors and structure](mirror_structure.png)

| Source | reflectivity_mean | reflectivity_minus_mlt (percentage points) | reflectivity_minus_kps1 (percentage points) | n_facets | mirror_area (m2) | camera_body_diameter (m) | camera_body_area_fraction | explicit_structure | n_structure_elements | parameterised_shadowed_fraction |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 | 0.9377 | 5.172 | 2.372 | 86.0 | 107.2 | 2.918 | 0.07939 | 0.0 | 0.0 | 0.102 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `mirror_structure` |  | pass |  |
| v0.41.0 | `compare.mirror_structure` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/mirror_structure/*/mirror_structure_summary_*.yml |

## Telescope transmission

**Status: review**

Telescope transmission against off-axis angle (model parameter telescope_transmission): sim_telarray formula and obdeect ray tracing.

![Telescope transmission](transmission.png)

| Source | On axis | At 5 deg | Max. deviation from expectation |
| --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.898 | 0.8786 | 0.0 |
| v0.41.0 obdeect | 0.898 | 0.8786 | 3.3e-16 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `transmission` |  | pass |  |
| v0.41.0 sim_telarray | `compare.transmission` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/transmission/*/*_transmission.ecsv |
| v0.41.0 obdeect | `transmission` |  | pass |  |
| v0.41.0 obdeect | `compare.transmission` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (1): Numerical acceptance is advisory; review required. Within advisory tolerances (6). |

## Pedestals

**Status: review**

Pixel pedestal level and noise from pedestal events with the site's dark NSB.

![Pedestals](pedestals.png)

| Source | HG median pedestal | HG median RMS | LG median pedestal | LG median RMS |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 250.0 | 14.56 | 250.0 | 3.751 |
| v0.41.0 obdeect | 250.1 | 14.51 | 249.9 | 3.75 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `pedestals` |  | pass |  |
| v0.41.0 sim_telarray | `compare.pedestals` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/pedestals/*/pedestal_summary.ecsv |
| v0.41.0 obdeect | `pedestals` |  | pass |  |
| v0.41.0 obdeect | `compare.pedestals` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (6): LSTN-01: advisory tolerance exceeded for rms_outlier_fraction (HG). 1 of 6 values beyond tolerance: rms_outlier_fraction (HG) |

## Flasher response

**Status: fail**

Mean charge and pulse timing (mean waveform) of pixel 0 against flasher intensity, high and low gain.

![Flasher response](flasher_response.png)

| Source | HG charge at 3e+06 ph | LG charge at 3e+06 ph | HG ratio at 3e+06 ph | LG ratio at 3e+06 ph |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 1476.0 | 103.8 | - | - |
| v0.41.0 obdeect | 1815.0 | 108.6 | 1.23 | 1.05 |
| v0.40.0 | 1579.0 | 107.2 | 1.07 | 1.03 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.1398: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.0652, charge_rms_max_relative_difference = 0.209 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.3343: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.334, charge_rms_max_relative_difference = 0.557 |

## Camera response from the flasher scan

**Status: fail**

All pixels: trigger fraction, charge in low and switched gain, pixel-to-pixel spread, saturated fraction and resolution against flasher intensity. Charges are of triggered events only.

![Camera response from the flasher scan](flasher_camera.png)

| Source | Lowest intensity with >= 50 % triggers (ph) | Charge at highest intensity (ct) | Pixel spread at highest intensity | Largest saturated fraction |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 500000.0 | 1559.0 | 0.0525 | 0.0 |
| v0.41.0 obdeect | 500000.0 | 1565.0 | 0.0878 | 0.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.1398: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.0652, charge_rms_max_relative_difference = 0.209 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.3343: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.334, charge_rms_max_relative_difference = 0.557 |

## Single photoelectrons

**Status: recorded**

Pixel charges at about 0.1 photoelectrons per pixel, every event read out. sim_telarray only: obdeect writes triggered events only.

![Single photoelectrons](flasher_single_pe.png)

| Source | Flasher photons per pixel | Photoelectrons per pixel | Charge per photoelectron (ct) | Pedestal noise (ct) |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 10000.0 | 0.1 | 65.02 | 27.9 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.single_pe` | reference_only | recorded | Reference products recorded. |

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

| Source | Thresholds | NSB rate at 22 (Hz) | Proton rate at 22 (Hz) |
| --- | --- | --- | --- |
| v0.40.0 | 10 | 688700.0 | 10960.0 |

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
