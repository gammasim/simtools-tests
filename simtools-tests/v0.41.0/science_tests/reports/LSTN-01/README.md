[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# LSTN-01

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: fail** (most severe test status)

| Test | Status |
| --- | --- |
| [Optics](#optics) | review |
| [Cumulative PSF](#cumulative-psf) | pass |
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
| v0.41.0 sim_telarray | 3.057 | 16.95 | 365.6 | 2930.0 | 2.449 | 0.009863 | 0.2562 | 15.8 | 5.062 |
| v0.41.0 obdeect | 3.052 | 16.95 | 365.3 | 2930.0 | 2.446 | 0.008651 | 0.2561 | 15.8 | 5.066 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (6): LSTN-01: advisory tolerance exceeded for time_rms (off_x=0 deg, off_y=0 deg). 2 of 70 values beyond tolerance: time_rms (off_x=0 deg, off_y=0 deg); time_rms (off_x=0 deg, off_y=1 deg) |

## Cumulative PSF

**Status: pass**

On-axis cumulative point-spread function compared with the measured curve.

![Cumulative PSF](psf.png)

| Source | Radius of 80 % containment (cm) |
| --- | --- |
| measured | 1.546 |
| v0.41.0 sim_telarray | 1.527 |
| v0.41.0 obdeect | 1.531 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `psf.cumulative` |  | pass |  |
| v0.41.0 obdeect | `psf.cumulative` |  | pass |  |

## Telescope throughput

**Status: pass**

On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release.

![Telescope throughput](throughput.png)

| Source | Telescope efficiency | Camera efficiency | Mirror reflectivity | Cherenkov/sqrt(NSB) |
| --- | --- | --- | --- | --- |
| v0.41.0 | 0.2375 | 0.2453 | 0.9032 | 0.4802 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `telescope_throughput` |  | pass |  |
| v0.41.0 | `compare.telescope_throughput` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/telescope_throughput/*/*_summary_*.yml |

## Mirrors and structure

**Status: pass**

Mirror reflectivity (mean over 300-550 nm), facets, mirror area and shadowing of the model; values of model inputs, run once per release. Measured MST reflectivities are of two facet types whose site is not confirmed.

![Mirrors and structure](mirror_structure.png)

| Source | reflectivity_mean | n_facets | mirror_area (m2) | camera_body_diameter (m) | camera_body_area_fraction | explicit_structure | n_structure_elements | parameterised_shadowed_fraction |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 | 0.9015 | 198.0 | 391.0 | 3.48 | 0.03097 | 0.0 | 0.0 | 0.031 |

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
| v0.41.0 sim_telarray | 0.969 | 0.969 | 0.0 |
| v0.41.0 obdeect | 0.969 | 0.969 | 4.4e-16 |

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
| v0.41.0 sim_telarray | 400.0 | 19.28 | 400.0 | 5.815 |
| v0.41.0 obdeect | 400.0 | 19.29 | 400.0 | 5.782 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `pedestals` |  | pass |  |
| v0.41.0 sim_telarray | `compare.pedestals` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/pedestals/*/pedestal_summary.ecsv |
| v0.41.0 obdeect | `pedestals` |  | pass |  |
| v0.41.0 obdeect | `compare.pedestals` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (6): LSTN-01: advisory tolerance exceeded for rms_outlier_fraction (HG). 2 of 6 values beyond tolerance: rms_outlier_fraction (HG); rms_outlier_fraction (LG) |

## Flasher response

**Status: fail**

Mean charge and pulse timing (mean waveform) of pixel 0 against flasher intensity, high and low gain.

![Flasher response](flasher_response.png)

| Source | HG charge at 3e+06 ph | LG charge at 3e+06 ph | HG ratio at 3e+06 ph | LG ratio at 3e+06 ph |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 32740.0 | 1906.0 | - | - |
| v0.41.0 obdeect | 32940.0 | 1917.0 | 1.01 | 1.01 |
| v0.40.0 | 29210.0 | 1933.0 | 0.892 | 1.01 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.1398: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.0695, charge_rms_max_relative_difference = 0.277, saturation_onset_relative_difference = 0 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.3343: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.334, charge_rms_max_relative_difference = 0.376, saturation_onset_relative_difference = 0 |

## Camera response from the flasher scan

**Status: fail**

All pixels: trigger fraction, charge in low and switched gain, pixel-to-pixel spread, saturated fraction and resolution against flasher intensity. Charges are of triggered events only.

![Camera response from the flasher scan](flasher_camera.png)

| Source | Lowest intensity with >= 50 % triggers (ph) | Charge at highest intensity (ct) | Pixel spread at highest intensity | Largest saturated fraction |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 20000.0 | 36130.0 | 0.0226 | 1.0 |
| v0.41.0 obdeect | 20000.0 | 36230.0 | 0.0237 | 1.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.1398: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.0695, charge_rms_max_relative_difference = 0.277, saturation_onset_relative_difference = 0 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | Acceptance failure (2): Acceptance failed for summary.max_mean_charge_relative_difference=0.3343: outside [-inf, 0.01]. mean_charge_max_relative_difference = 0.334, charge_rms_max_relative_difference = 0.376, saturation_onset_relative_difference = 0 |

## Single photoelectrons

**Status: recorded**

Pixel charges at about 0.1 photoelectrons per pixel, every event read out. sim_telarray only: obdeect writes triggered events only.

![Single photoelectrons](flasher_single_pe.png)

| Source | Flasher photons per pixel | Photoelectrons per pixel | Charge per photoelectron (ct) | Pedestal noise (ct) |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 1000.0 | 0.119 | 107.6 | 42.4 |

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

| Source | Thresholds | NSB rate at 220 (Hz) | Proton rate at 220 (Hz) |
| --- | --- | --- | --- |
| v0.40.0 | 15 | 368800.0 | 6513.0 |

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
