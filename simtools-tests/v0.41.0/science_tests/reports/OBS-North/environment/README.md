[OBS-North](../README.md) &middot; [All reports](../../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# OBS-North: environment

| Source | simtools | CORSIKA7 | CORSIKA8 | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+ge2662fd | v7.8050 | not installed | v2025-11-30-rc | 0.21.0 | `simtools-prod_20270102-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v7.8050 | not installed | v2025-11-30-rc | 0.10.1 | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

## Atmosphere

**Status: pass**

Atmospheric profiles and transmission of the site models; independent of the simulation chain.

![Atmosphere](atmospheres.png)

| Source | Atmosphere | Profile version | Transmission version | Observation level (km) | Max. transmission difference |
| --- | --- | --- | --- | --- | --- |
| v0.41.0 | North reference | 1.0.0 | 2.0.0 | 2.156 | 0.0 |
| v0.41.0 | North candidate | 1.0.0 | 2.0.0 | 2.156 | 0.0 |
| v0.41.0 | aerosol and volcanic | - | - | - | 0.08395 |
| v0.41.0 | layer | - | - | - | 0.2535 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `compare.atmospheres` | absolute | pass |  |

## Site checks

**Status: recorded**

Height convention, UTM reference points, extinction and dark-sky NSB of the site model. Recorded values; limits are advisory.

| Source | Check | Quantity | Value | Limit | Within |
| --- | --- | --- | --- | --- | --- |
| v0.41.0 | geopotential | closed form minus integral, 0-100 km (max) | 2.9802e-08 m | 0 +- 5 | yes |
| v0.41.0 | geopotential | geometric minus geopotential height, profile levels (max) | 2390.9 m | - | - |
| v0.41.0 | geopotential | closed form minus geopot.cc fit, 0-100 km (max) | 3141.1 m | - | - |
| v0.41.0 | reference point | model minus layout document (distance) | 2.5212 m | 0 +- 10 | yes |
| v0.41.0 | reference point | EPSG code of the model | 32628 | 32628 +- 0 | yes |
| v0.41.0 | reference point | UTM from latitude and longitude minus model (distance) | 0.25204 m | - | - |
| v0.41.0 | reference point | element UTM from ground position minus model, 30 telescopes (max, MSTN-103) | 0.0061052 m | - | - |
| v0.41.0 | nsb | dark-sky photon rate, 300-600 nm | 1.9332e+12 1/(m2 s sr) | - | - |
| v0.41.0 | nsb | dark-sky photon rate over LONS (La Palma) | 1.1047 | 1 +- 0.229 | yes |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `site.checks` | reference_only | recorded | Reference products recorded. |

## Atmospheric transmission

**Status: review**

Transmission to the telescope platforms against wavelength, emission altitude and zenith angle: sim_telarray interpolation (calculated by simtools) and obdeect. sim_telarray applies the plane-parallel airmass also to CURVED input.

![Atmospheric transmission](atmospheric_transmission.png)

| Source | Telescope | 400 nm, 10 km, 65 deg, flat | 400 nm, 10 km, 65 deg, curved | Max. deviation from expectation |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | LSTN-01 | 0.6012 | 0.6012 | 0.0 |
| v0.41.0 sim_telarray | LSTN-02 | 0.6004 | 0.6004 | 0.0 |
| v0.41.0 sim_telarray | MSTN-01 | 0.6022 | 0.6022 | 0.0 |
| v0.41.0 obdeect | LSTN-01 | 0.6012 | 0.6019 | 3e-08 |
| v0.41.0 obdeect | LSTN-02 | 0.6004 | 0.6011 | 3e-08 |
| v0.41.0 obdeect | MSTN-01 | 0.6022 | 0.6029 | 3e-08 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `transmission` |  | pass |  |
| v0.41.0 sim_telarray | `compare.transmission` | regression vs v0.40.0 | no reference | Missing or empty required product: $SIMTOOLS_SCIENCE_TESTS_ROOT/v0.40.0/north/transmission/*/*_transmission.ecsv |
| v0.41.0 obdeect | `transmission` |  | pass |  |
| v0.41.0 obdeect | `compare.transmission` | cross_chain vs v0.41.0-sim_telarray | review | Review required: Acceptance warning (1): Numerical acceptance is advisory; review required. |
