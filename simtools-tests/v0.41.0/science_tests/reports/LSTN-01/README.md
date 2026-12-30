[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# LSTN-01

| Source | simtools | CORSIKA | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+g56571e2 | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | 0.20.1 | `simtools-prod_20261230b-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+g56571e2 | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | 0.20.1 | `simtools-prod_20261230b-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | - | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: fail** (most severe test status)

| Test | Status |
| --- | --- |
| [Optics](#optics) | pass |
| [Cumulative PSF](#cumulative-psf) | pass |
| [Telescope throughput](#telescope-throughput) | pass |
| [Pedestals](#pedestals) | pass |
| [Flasher response](#flasher-response) | fail |
| [Bias curves](#bias-curves) | not run |
| [Night-sky background rates](#night-sky-background-rates) | not run |

## Optics

**Status: pass**

D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed).

![Optics](optics.png)

| Source | D80 on-axis (cm) | D80 at 4 deg (cm) | Eff. area on-axis (m2) | Eff. focal length at 1 deg (cm) |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 3.058 | 16.96 | 365.6 | 2930.0 |
| v0.41.0 obdeect | 3.061 | 16.94 | 365.7 | 2930.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | pass | 26 values within tolerance. |

## Cumulative PSF

**Status: pass**

On-axis cumulative point-spread function compared with the measured curve.

v0.41.0 sim_telarray:

![Cumulative PSF, v0.41.0 sim_telarray](psf-0.png)

v0.41.0 obdeect:

![Cumulative PSF, v0.41.0 obdeect](psf-1.png)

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

## Pedestals

**Status: pass**

Pixel pedestal level and noise from pedestal events with the site's dark NSB. sim_telarray only: simtools-simulate-pedestals has no obdeect chain yet.

![Pedestals](pedestals.png)

| Source | HG median pedestal | HG median RMS | LG median pedestal | LG median RMS |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 400.0 | 19.25 | 400.0 | 5.776 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `pedestals` |  | pass |  |
| v0.41.0 sim_telarray | `compare.pedestals` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/pedestals/*/pedestal_summary.ecsv |

## Flasher response

**Status: fail**

Mean charge of pixel 0 against flasher intensity, high and low gain.

![Flasher response](flasher_response.png)

| Source | HG charge at 3e+06 ph | LG charge at 3e+06 ph | HG ratio at 3e+06 ph | LG ratio at 3e+06 ph |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 29190.0 | 1944.0 | - | - |
| v0.41.0 obdeect | 36820.0 | 1971.0 | 1.26 | 1.01 |
| v0.40.0 | 29210.0 | 1933.0 | 1.0 | 0.994 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | mean_charge_max_relative_difference = 7.93, charge_rms_max_relative_difference = 0.894, saturation_onset_relative_difference = 0.967 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | mean_charge_max_relative_difference = 0.299, charge_rms_max_relative_difference = 0.962, saturation_onset_relative_difference = 9 |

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

## Night-sky background rates

**Status: not run**

Pixel NSB rates of the gamma production.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.nsb_equivalence` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.nsb_equivalence` |  | not run | Not selected or not executed. |
