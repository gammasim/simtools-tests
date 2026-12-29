# v0.41.0 science review

**Incomplete.** No comparison between obdeect and sim_telarray has run.
Both sites' reference flasher scans stopped on existing simulation output.
Resume the scans before judging the camera response.

| Entity | Available evidence |
| --- | --- |
| [Gamma triggers](array/gamma.md) | Counts, trigger probabilities and histogram comparisons pending. |
| [Bias curves](array/bias-curves.md) | NSB precision forecast by telescope. NSB and proton comparisons pending. |
| [LST flashers](lst/flashers.md) | North reference covers all five settings for two telescopes. |
| [MST flashers](mst/flashers.md) | North reference has fewer than 50 events at three settings. |
| [Production resources](production/resources.md) | Both sites have CORSIKA timings only. |

The [candidate](../release.yml) and [sim_telarray reference](../../../v0.41.0-simtel/science_tests/release.yml)
use model 8.0.0 at revision v0.19.0. The flasher pages use pixel 0 from each North
`flasher_response_summary.ecsv` in the reference scan. The two gain channels
measure the same events. Counts describe coverage only. No absolute response
limits have been agreed. The required cross-chain comparison has provisional
limits of 1% for mean charge and 3% for charge RMS.
