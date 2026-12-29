# Bias curves

**Pending for North and South.** The candidate has no derived bias curves.
North collection reached its wait limit and South submission failed authentication.
Both the proton and night-sky background (NSB) rate comparisons against v0.40.0
are advisory. Changes in software, models and seeds prevent attributing a rate
shift to obdeect alone.

## NSB precision forecast

Of 48 configured telescope and threshold combinations, 13 are projected to
meet the precision target. Each row covers eight settings from the
[North](../../sites/north.yml) and [South](../../sites/south.yml) grids.
Thresholds use each camera's trigger settings.

| Telescope | First–last (step) | Projected to meet target | Below 100 Hz | Insufficient precision |
| --- | --- | --- | ---: | ---: |
| LSTN-01 | 220–360 (20) | 220, 240, 260 | 1 | 4 |
| LSTN-02 | 220–360 (20) | 220, 240 | 1 | 5 |
| LSTS-01 | 220–360 (20) | 220, 240 | 1 | 5 |
| MSTN-01 | 22–36 (2) | 22, 24, 26 | 1 | 4 |
| MSTS-01 | 50–78 (4) | 50 | 3 | 4 |
| SSTS-01 | 6–9.5 (0.5) | 6, 6.5 | 3 | 3 |

The forecast uses v0.40.0 per-run rates from `derived/bias_curves/*/nsb_rates.ecsv`.
Assuming equal means and scatter for 25 independent runs per side, the projected
relative standard error is the baseline coefficient of variation times √(2/25).
Equivalence requires at most 2.5% error and a 90% confidence interval within
±10% of the baseline rate. Only baseline means of at least 100 Hz qualify.
The forecast addresses precision alone.

## Proton rates

The grid specifies 20 runs per side. The planning estimate for a precise
comparison is about 3,600 per side. No proton equivalence verdict is planned.
