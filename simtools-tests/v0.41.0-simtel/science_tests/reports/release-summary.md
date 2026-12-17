# Science-test summary: v0.41.0-simtel

Qualified: False

| Site | Test | Comparison | Execution | Status | Reason | Report |
| --- | --- | --- | --- | --- | --- | --- |
| north | derive.trigger_histograms | - | not_run | not_run | Upstream evidence changed; rerun required. | - |
| north | flasher_response.scan | - | not_run | not_run | Upstream evidence changed; rerun required. | - |
| north | production.gamma | - | failed | incomplete | Command failed with return code 127.
Standard error:
/bin/sh: line 1: simtools-simulate-prod: command not found
 | - |
| north | production.gamma.collect | - | blocked | blocked | Dependency failed or is not complete. | - |
| north | production.gamma.grid | - | reused | pass | - | - |
| south | derive.trigger_histograms | - | not_run | not_run | Upstream evidence changed; rerun required. | - |
| south | flasher_response.scan | - | not_run | not_run | Upstream evidence changed; rerun required. | - |
| south | production.gamma | - | failed | incomplete | Command failed with return code 127.
Standard error:
/bin/sh: line 1: simtools-simulate-prod: command not found
 | - |
| south | production.gamma.collect | - | blocked | blocked | Dependency failed or is not complete. | - |
| south | production.gamma.grid | - | reused | pass | - | - |

## Production history

- production.gamma.north: failed (incomplete); run ID `01a283a4-7324-74b6-8fd3-905855394fe3`.
- production.gamma.grid.north: reused (pass); run ID `01a283a4-7324-74b6-8fd3-905855394fe3`.
- production.gamma.south: failed (incomplete); run ID `01a283a4-7324-74b6-8fd3-905855394fe3`.
- production.gamma.grid.south: reused (pass); run ID `01a283a4-7324-74b6-8fd3-905855394fe3`.
