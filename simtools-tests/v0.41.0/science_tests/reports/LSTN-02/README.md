[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# LSTN-02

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
| v0.41.0 sim_telarray | 3.045 | 16.92 | 365.7 | 2930.0 |
| v0.41.0 obdeect | 3.06 | 16.93 | 365.6 | 2930.0 |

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
| v0.41.0 | 0.241 | 0.2498 | 0.903 | 0.4796 |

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
| v0.41.0 sim_telarray | 400.0 | 17.57 | 400.0 | 5.761 |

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
| v0.41.0 sim_telarray | 20800.0 | 1549.0 | - | - |
| v0.41.0 obdeect | 25730.0 | 1511.0 | 1.24 | 0.975 |
| v0.40.0 | 20400.0 | 1481.0 | 0.981 | 0.956 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | mean_charge_max_relative_difference = 3.08, charge_rms_max_relative_difference = 0.424, saturation_onset_relative_difference = 29 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | mean_charge_max_relative_difference = 1.31, charge_rms_max_relative_difference = 0.706, saturation_onset_relative_difference = 0.9 |

## Bias curves

**Status: pass**

Trigger rates from NSB and protons against the discriminator threshold.

![Bias curves](bias_curves.png)

| Source | Thresholds | NSB rate at 220 (Hz) | Proton rate at 220 (Hz) |
| --- | --- | --- | --- |
| v0.41.0 sim_telarray | 8 | 308200.0 | 8318.0 |
| v0.41.0 obdeect | 8 | 351300.0 | 6686.0 |
| v0.40.0 | 15 | 308400.0 | 4169.0 |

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
