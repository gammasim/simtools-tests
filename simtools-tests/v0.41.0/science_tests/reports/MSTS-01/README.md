[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site South

# MSTS-01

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
| [DC flasher illumination](#dc-flasher-illumination) | incomplete |
| [Bias curves](#bias-curves) | incomplete |
| [Night-sky background rates](#night-sky-background-rates) | not run |

## Optics

**Status: pass**

D80 and effective area from ray tracing at 20 deg zenith, off-axis towards east (solid) and north (dashed).

![Optics](optics.png)

| Source | D80 on-axis (cm) | D80 at 4 deg (cm) | Eff. area on-axis (m2) | Eff. focal length at 1 deg (cm) |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 1.921 | 7.496 | 89.53 | 1646.0 |
| v0.41.0 obdeect | 1.928 | 7.497 | 89.51 | 1647.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `optics` |  | pass |  |
| v0.41.0 sim_telarray | `compare.optics` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/optics/*/results/ray_tracing_*.ecsv |
| v0.41.0 obdeect | `optics` |  | pass |  |
| v0.41.0 obdeect | `compare.optics` | cross_chain vs v0.41.0-sim_telarray | pass | 26 values within tolerance. |

## Telescope throughput

**Status: pass**

On-axis efficiency of mirrors, shadowing, window and photodetectors for the Cherenkov spectrum of showers. Calculated by simtools from the model parameters, without a simulation chain; run once per release.

![Telescope throughput](throughput.png)

| Source | Telescope efficiency | Camera efficiency | Mirror reflectivity | Cherenkov/sqrt(NSB) |
| --- | --- | --- | --- | --- |
| v0.41.0 | 0.2782 | 0.2792 | 0.9333 | 0.5206 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `telescope_throughput` |  | pass |  |
| v0.41.0 | `compare.telescope_throughput` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/telescope_throughput/*/*_summary_*.yml |

## Pedestals

**Status: pass**

Pixel pedestal level and noise from pedestal events with the site's dark NSB. sim_telarray only: simtools-simulate-pedestals has no obdeect chain yet.

![Pedestals](pedestals.png)

| Source | HG median pedestal | HG median RMS |
| --- | --- | --- |
| v0.41.0 sim_telarray | 243.7 | 17.75 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `pedestals` |  | pass |  |
| v0.41.0 sim_telarray | `compare.pedestals` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/south/pedestals/*/pedestal_summary.ecsv |

## Flasher response

**Status: fail**

Mean charge of pixel 0 against flasher intensity, high and low gain.

![Flasher response](flasher_response.png)

| Source | HG charge at 3e+06 ph | HG ratio at 3e+06 ph |
| --- | --- | --- |
| v0.41.0 sim_telarray | 3402.0 | - |
| v0.41.0 obdeect | 4621.0 | 1.36 |
| v0.40.0 | 3489.0 | 1.03 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 sim_telarray | `compare.flasher_response` | regression vs v0.40.0 | fail | mean_charge_max_relative_difference = 0.107, charge_rms_max_relative_difference = 0.186 |
| v0.41.0 obdeect | `flasher_response.scan` | reference_only | recorded | Reference products recorded. |
| v0.41.0 obdeect | `compare.flasher_response` | cross_chain vs v0.41.0-sim_telarray | fail | mean_charge_max_relative_difference = 2.8, charge_rms_max_relative_difference = 0.668, saturation_onset_relative_difference = 0.7 |

## DC flasher illumination

**Status: incomplete**

Pixel rates under continuous flat-field illumination.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `flasher_dc.scan` |  | incomplete | ValueError: Telescope MSTS-01 has no 'flat_fielding_dc' calibration device. Add it to the 'calibration_devices' parameter to simulate the DC flasher. |

## Bias curves

**Status: incomplete**

Trigger rates from NSB and protons against the discriminator threshold.

![Bias curves](bias_curves.png)

| Source | Thresholds | NSB rate at 50 (Hz) | Proton rate at 50 (Hz) |
| --- | --- | --- | --- |
| v0.41.0 sim_telarray | 8 | 31620.0 | 5654.0 |
| v0.41.0 obdeect | 8 | 35740.0 | 5514.0 |
| v0.40.0 | 15 | 31390.0 | 5333.0 |

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `derive.bias_curves` |  | pass |  |
| v0.41.0 sim_telarray | `compare.bias_curves` | regression vs v0.40.0 | pass | 2 values within tolerance. |
| v0.41.0 obdeect | `derive.bias_curves` |  | pass |  |
| v0.41.0 obdeect | `compare.bias_curves` | cross_chain vs v0.41.0-sim_telarray | incomplete | Science-test result is incomplete: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.41.0/obdeect/work/science-tests/south/compare.bias_curves/science-comparison.json |

## Night-sky background rates

**Status: not run**

Pixel NSB rates of the gamma production.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.nsb_equivalence` |  | not run | Upstream evidence changed; rerun required. |
| v0.41.0 obdeect | `compare.nsb_equivalence` |  | not run | Upstream evidence changed; rerun required. |
