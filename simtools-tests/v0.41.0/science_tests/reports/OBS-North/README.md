[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# OBS-North

| Source | simtools | CORSIKA | sim_telarray | obdeect | Image |
| --- | --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | 0.40.0+g56571e2 | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | 0.20.1 | `simtools-prod_20261230b-v78050-v2025-11-30-rc-avx2.sif` |
| v0.41.0 obdeect | 0.40.0+g56571e2 | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | 0.20.1 | `simtools-prod_20261230b-v78050-v2025-11-30-rc-avx2.sif` |
| v0.40.0 | 0.39.0+g6854cbc | v78050-avx2-gl1 | v2025-11-30-rc-gl1 | - | `simtools-prod_20261124-v78050-v2025-11-30-rc-avx2.sif` |

**Status: not run** (most severe test status)

| Test | Status |
| --- | --- |
| [Atmosphere](#atmosphere) | pass |
| [Gamma showers](#gamma-showers) | not run |

## Atmosphere

**Status: pass**

Atmospheric profiles and transmission of the site models; independent of the simulation chain.

| Source | Atmosphere | Profile version | Transmission version | Observation level (km) | Max. transmission difference |
| --- | --- | --- | --- | --- | --- |
| v0.41.0 | North reference | 1.0.0 | 2.0.0 | 2.156 | 0.0 |
| v0.41.0 | North candidate | 1.0.0 | 2.0.0 | 2.156 | 0.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 | `compare.atmospheres` | absolute | pass |  |

## Gamma showers

**Status: not run**

Trigger distributions and trigger probabilities of gamma showers for the site's array layout.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `derive.trigger_histograms` |  | not run | Not selected or not executed. |
| v0.41.0 sim_telarray | `compare.trigger_histograms` |  | not run | Not selected or not executed. |
| v0.41.0 sim_telarray | `compare.equivalence` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `derive.trigger_histograms` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.trigger_histograms` |  | not run | Not selected or not executed. |
| v0.41.0 obdeect | `compare.equivalence` |  | not run | Not selected or not executed. |
