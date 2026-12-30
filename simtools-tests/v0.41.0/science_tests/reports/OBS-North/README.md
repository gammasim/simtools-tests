[All reports](../README.md) &middot; Model 8.0.0 &middot; sources: v0.41.0 sim_telarray, v0.41.0 obdeect, v0.40.0 &middot; site North

# OBS-North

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
| v0.41.0 sim_telarray | North reference | 1.0.0 | 2.0.0 | 2.156 | 0.0 |
| v0.41.0 sim_telarray | North candidate | 1.0.0 | 2.0.0 | 2.156 | 0.0 |

No products: v0.40.0.

| Source | Check | Comparison | Status | Detail |
| --- | --- | --- | --- | --- |
| v0.41.0 sim_telarray | `compare.atmospheres` | absolute | pass |  |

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
