# Science-test summary: v0.41.0

Qualified: False

| Site | Test | Comparison | Execution | Status | Reason | Report |
| --- | --- | --- | --- | --- | --- | --- |
| north | compare.compute_resources | - | not_run | not_run | Not selected or not executed. | - |
| north | compare.flasher_response | - | not_run | not_run | Not selected or not executed. | - |
| north | compare.obdeect.bias_curves | - | not_run | not_run | Not selected or not executed. | - |
| north | compare.obdeect.equivalence | - | not_run | not_run | Not selected or not executed. | - |
| north | compare.obdeect.nsb_equivalence | - | not_run | not_run | Not selected or not executed. | - |
| north | compare.obdeect.trigger_histograms | - | not_run | not_run | Not selected or not executed. | - |
| north | derive.bias_curves | - | not_run | not_run | Not selected or not executed. | - |
| north | derive.trigger_histograms | - | not_run | not_run | Not selected or not executed. | - |
| north | flasher_response.scan | - | not_run | not_run | Not selected or not executed. | - |
| north | production.bias_curves.collect | - | pending | pending | Wait limit reached. Resume to continue collection. | - |
| north | production.bias_curves.grid | - | reused | pass | - | - |
| north | production.bias_curves.submit | - | submitted | pass | Jobs submitted. Collection checks job completion and production outputs. | - |
| north | production.gamma | - | not_run | not_run | Not selected or not executed. | - |
| north | production.gamma.collect | - | not_run | not_run | Not selected or not executed. | - |
| north | production.gamma.grid | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.compute_resources | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.flasher_response | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.obdeect.bias_curves | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.obdeect.equivalence | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.obdeect.nsb_equivalence | - | not_run | not_run | Not selected or not executed. | - |
| south | compare.obdeect.trigger_histograms | - | not_run | not_run | Not selected or not executed. | - |
| south | derive.bias_curves | - | not_run | not_run | Not selected or not executed. | - |
| south | derive.trigger_histograms | - | not_run | not_run | Not selected or not executed. | - |
| south | flasher_response.scan | - | not_run | not_run | Not selected or not executed. | - |
| south | production.bias_curves.collect | - | blocked | blocked | Dependency failed or is not complete. | - |
| south | production.bias_curves.grid | - | reused | pass | - | - |
| south | production.bias_curves.submit | - | failed | incomplete | Command failed with return code 1.
Standard error:
INFO: simtools application simulate_prod started with activity ID 01a28f8c-d6e8-759b-aac4-987047d131c5
INFO: simtools: 0.40.1.dev164+g380f02d54.d20261218 CORSIKA: None sim_telarray: None
INFO: Checking models for target simtools 0.40.1.dev164+g380f02d54.d20261218 (host 0.40.1.dev164+g380f02d54.d20261218)
WARNING: Models development; not production-qualified; version 0.19.0 at /lustre/fs24/group/cta/science_tests/simulation-models; allowed >=0.18.0 (target catalog range)
Traceback (most recent call last):
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/job_execution/backends/htcondor.py", line 376, in submit
    result = self._schedd.submit(submission, itemdata=iter(itemdata))
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/.venv/lib/python3.14/site-packages/htcondor2/_schedd.py", line 927, in submit
    return _schedd_submit(self._addr, real._handle, count, spool)
htcondor2_impl.HTCondorException: Failed to connect to schedd, errmsg=AUTHENTICATE:1003:Failed to authenticate with any method|AUTHENTICATE:1004:Failed to authenticate using IDTOKENS|AUTHENTICATE:1004:Failed to authenticate using KERBEROS

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/.venv/bin/simtools-simulate-prod", line 6, in <module>
    sys.exit(main())
             ~~~~^^
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/applications/simulate_prod.py", line 359, in main
    _execute_job_grid(app_context.args)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/applications/simulate_prod.py", line 217, in _execute_job_grid
    _resume_grid(job_specs, options, burst_size, delay)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/applications/simulate_prod.py", line 231, in _resume_grid
    _submit_bursts(remaining, options, burst_size, delay, wait=False)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/applications/simulate_prod.py", line 305, in _submit_bursts
    submissions.append(submit_jobs(burst, options))
                       ~~~~~~~~~~~^^^^^^^^^^^^^^^^
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/job_execution/execution.py", line 160, in submit_jobs
    submission = _submit_validated(jobs, options, backend)
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/job_execution/execution.py", line 373, in _submit_validated
    submission = backend.submit(jobs, options)
  File "/cephfs/users/maierg/CTA/simpipe/202612/science-tests/simtools/src/simtools/job_execution/backends/htcondor.py", line 378, in submit
    raise BackendSubmissionError(f"HTCondor submission failed: {exc}") from exc
simtools.job_execution.backends.base.BackendSubmissionError: HTCondor submission failed: Failed to connect to schedd, errmsg=AUTHENTICATE:1003:Failed to authenticate with any method|AUTHENTICATE:1004:Failed to authenticate using IDTOKENS|AUTHENTICATE:1004:Failed to authenticate using KERBEROS
 | - |
| south | production.gamma | - | not_run | not_run | Not selected or not executed. | - |
| south | production.gamma.collect | - | not_run | not_run | Not selected or not executed. | - |
| south | production.gamma.grid | - | not_run | not_run | Not selected or not executed. | - |

## Production history

- production.bias_curves.grid.north: reused (pass); run ID `01a28a64-f8c7-718e-bd4f-3c14b30f30ca`.
- production.bias_curves.submit.north: submitted (pass); run ID `01a28a64-f8c7-718e-bd4f-3c14b30f30ca`.
- production.gamma.north: reused (pass); run ID `01a28a40-c863-711d-9d88-18fb15524003`.
- production.gamma.grid.north: reused (pass); run ID `01a28a40-c863-711d-9d88-18fb15524003`.
- production.bias_curves.grid.south: reused (pass); run ID `01a28a64-f8c7-718e-bd4f-3c14b30f30ca`.
- production.bias_curves.submit.south: failed (incomplete); run ID `01a28a64-f8c7-718e-bd4f-3c14b30f30ca`.
- production.gamma.south: reused (pass); run ID `01a28a40-c863-711d-9d88-18fb15524003`.
- production.gamma.grid.south: reused (pass); run ID `01a28a40-c863-711d-9d88-18fb15524003`.
