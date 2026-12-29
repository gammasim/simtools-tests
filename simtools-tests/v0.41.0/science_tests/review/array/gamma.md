# Gamma triggers

**Pending for North and South.** The obdeect production collected 360 runs per
site. The sim_telarray reference has trigger histograms for both sites.
Candidate histograms still need to be derived. Both comparisons are required.

| Comparison | Provisional acceptance |
| --- | --- |
| Triggered counts | Ratio within 2% of unity |
| Trigger probability by energy range | Absolute difference within 0.02 |
| Triggered core distance | Kolmogorov–Smirnov statistic ≤ 0.01 |
| Trigger multiplicity | Normalized Wasserstein distance ≤ 0.01 |
| Telescope participation | Jensen–Shannon metric ≤ 0.01 |

For counts and probabilities, the 90% confidence interval must fit inside the
margin and the standard error must be at most a quarter of that margin.
The analysis assumes independent runs despite shared seeds. Positive correlation
would make the estimated uncertainty conservative.

The [histogram rules](../../../../../science-test-template/acceptance/thresholds.yml)
check pairing and require at least 10,000 entries per distribution for the
whole array and by telescope type.
