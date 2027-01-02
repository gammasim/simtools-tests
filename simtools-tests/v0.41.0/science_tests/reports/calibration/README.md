[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0

# calibration

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: recorded** (most severe test status)

| Test | Status |
| --- | --- |
| [Flasher illumination](#flasher-illumination) | recorded |
| [Flasher pulse shape](#flasher-pulse-shape) | recorded |

## Flasher illumination

**Status: recorded**

Camera illumination by the flat-fielding flasher of each telescope, calculated from the model parameters (flat camera, no pixel response), and the fraction of the light blocked by the telescope (obdeect optical model). Recorded without a verdict.

![Flasher illumination](flasher_illumination.png)

| Source | Telescope | Device | Angular distribution | Width (deg) | Beam sigma (rad) | Uniformity RMS/mean (%) | Blocked (%) | Uniformity requirement / measurement | Beam measurement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 | LSTN-01 | LSFN-design | FilledCone | 2.5 | - | 0.07104 | 0.0 | <= 2 % (LST-CAL-01); measured < 1 % within 3.4 deg | - |
| v0.41.0 | LSTN-02 | LSFN-design | FilledCone | 2.5 | - | 0.07104 | 0.0 | <= 2 % (LST-CAL-01); measured < 1 % within 3.4 deg | - |
| v0.41.0 | LSTS-02 | LSFS-design | FilledCone | 2.5 | - | 0.07104 | 0.0 | <= 2 % (LST-CAL-01); measured < 1 % within 3.4 deg | - |
| v0.41.0 | MSTN-01 | MSFx-NectarCam | Gauss | 11.0 | 0.192 | 1.992 | 0.0 | measured 2-4 % (NC-REQ-07) | measured 0.1928 +- 0.0003 rad (ICRC2025 759) |
| v0.41.0 | MSTS-01 | MSFx-FlashCam | FilledCone | 11.0 | - | 0.2601 | 0.0 | - | - |
| v0.40.0 | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `calibration_devices (north)` | reference_only | recorded | Reference products recorded. |
| v0.41.0 | `calibration_devices (south)` | reference_only | recorded | Reference products recorded. |

## Flasher pulse shape

**Status: recorded**

Emission time profile of each flasher, as the light-emission programs interpret the model parameter. Recorded without a verdict.

![Flasher pulse shape](flasher_pulse.png)

| Source | Telescope | Device | Pulse shape | FWHM (ns) | Rise 10-90 % (ns) | Fall 90-10 % (ns) | Measurement |
| --- | --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 | LSTN-01 | LSFN-design | Gauss-Exponential | 3.846 | 2.737 | 2.798 | measured 2.8 +- 0.03 ns at the diffuser exit (CAL-FL-11) |
| v0.41.0 | LSTN-02 | LSFN-design | Gauss-Exponential | 3.846 | 2.737 | 2.798 | measured 2.8 +- 0.03 ns at the diffuser exit (CAL-FL-11) |
| v0.41.0 | LSTS-02 | LSFS-design | Gauss-Exponential | 3.846 | 2.737 | 2.798 | measured 2.8 +- 0.03 ns at the diffuser exit (CAL-FL-11) |
| v0.41.0 | MSTN-01 | MSFx-NectarCam | Gauss-Exponential | 4.267 | 2.545 | 5.017 | - |
| v0.41.0 | MSTS-01 | MSFx-FlashCam | TopHat | 2.499 | 0.0 | 0.0 | - |
| v0.40.0 | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference | no_reference |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `calibration_devices (north)` | reference_only | recorded | Reference products recorded. |
| v0.41.0 | `calibration_devices (south)` | reference_only | recorded | Reference products recorded. |
