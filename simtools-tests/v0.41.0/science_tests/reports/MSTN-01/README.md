[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# MSTN-01

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+g07b8230 | v7.8050 | not installed | v2025-11-30-rc | 0.20.1 | `simtools-prod_20261230d-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+g07b8230 | v7.8050 | not installed | v2025-11-30-rc | 0.20.1 | `simtools-prod_20261230d-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: fail** (most severe test status)

| Test | Status |
| --- | --- |
| [Optics](#optics) | pass |
| [Telescope throughput](#telescope-throughput) | pass |
| [Pedestals](#pedestals) | pass |
| [Flasher response](#flasher-response) | fail |
| [Bias curves](#bias-curves) | pass |
| [Night-sky background rates](#night-sky-background-rates) | not run |

## Optics

**Status: pass**

D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed).

![Optics](optics.png)

| Source | D80 on-axis (cm) | D80 at 4 deg (cm) | Eff. area on-axis (m2) | Eff. focal length at 1 deg (cm) |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 1.901 | 7.485 | 89.36 | 1647.0 |
| v0.41.0 obdeect | 1.902 | 7.485 | 89.26 | 1647.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | pass | 26 values within tolerance. |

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

## Pedestals

**Status: pass**

Pixel pedestal level and noise from pedestal events with the site's dark NSB. sim_telarray only: simtools-simulate-pedestals has no obdeect chain yet.

![Pedestals](pedestals.png)

| Source | HG median pedestal | HG median RMS | LG median pedestal | LG median RMS |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 250.0 | 14.53 | 250.0 | 3.75 |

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
| v0.41.0 sim_telarray | 1551.0 | 113.1 | - | - |
| v0.41.0 obdeect | 1675.0 | 117.5 | 1.08 | 1.04 |
| v0.40.0 | 1579.0 | 107.2 | 1.02 | 0.948 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | mean_charge_max_relative_difference = 0.684, charge_rms_max_relative_difference = 0.474 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | mean_charge_max_relative_difference = 5.04, charge_rms_max_relative_difference = 0.83 |

## Bias curves

**Status: pass**

Trigger rates from NSB and protons against the discriminator threshold.

![Bias curves](bias_curves.png)

| Source | Thresholds | NSB rate at 22 (Hz) | Proton rate at 22 (Hz) |
| --- | --- | --- | --- |
| v0.41.0 sim_telarray | 8 | 674000.0 | 12010.0 |
| v0.41.0 obdeect | 8 | 698000.0 | 11570.0 |
| v0.40.0 | 10 | 688700.0 | 10960.0 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `derive.bias_curves` |  | pass |  |
| v0.41.0 sim_telarray | `compare.bias_curves` | regression vs v0.40.0 | pass | 2 values within tolerance. |
| v0.41.0 obdeect | `derive.bias_curves` |  | pass |  |
| v0.41.0 obdeect | `compare.bias_curves` | cross_chain vs v0.41.0-sim_telarray | pass | 2 values within tolerance. |

## Night-sky background rates

**Status: not run**

Pixel NSB rates of the gamma production.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.nsb_equivalence` |  | not run | Upstream evidence changed; rerun required. |
| v0.41.0 obdeect | `compare.nsb_equivalence` |  | not run | Upstream evidence changed; rerun required. |
