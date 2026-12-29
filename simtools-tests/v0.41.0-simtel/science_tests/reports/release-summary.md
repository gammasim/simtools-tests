# Science-test summary: v0.41.0-simtel

Qualified: False

| Site | Test | Comparison | Execution | Status | Reason | Report |
| --- | --- | --- | --- | --- | --- | --- |
| north | derive.trigger_histograms | - | completed | pass | - | - |
| north | flasher_response.scan | reference_only | failed | incomplete | Command failed with return code 1.
Standard error:
INFO: simtools application simulate_flasher started with activity ID 01a28a69-4042-7169-a174-d319b0324f3e
WARNING: Models development; not production-qualified; version 0.19.0 at /lustre/fs24/group/cta/science_tests/simulation-models; allowed >=0.18.0 (target catalog range)
INFO: simtools: 0.40.1.dev164+g380f02d54.d20261218 CORSIKA: 78050 sim_telarray: v2025-11-30-rc
INFO: Flasher simulation for telescope(s) ['LSTN-01'] with light source None  ([50] events, run mode: full_simulation)
Traceback (most recent call last):
  File "/workdir/env/bin/simtools-simulate-flasher", line 6, in <module>
    sys.exit(main())
             ~~~~^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 238, in main
    _run_full_simulation(app_context)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 299, in _run_full_simulation
    future.result()
    ~~~~~~~~~~~~~^^
  File "/usr/lib64/python3.14/concurrent/futures/_base.py", line 454, in result
    return self.__get_result()
           ~~~~~~~~~~~~~~~~~^^
  File "/usr/lib64/python3.14/concurrent/futures/_base.py", line 396, in __get_result
    raise self._exception
  File "/usr/lib64/python3.14/concurrent/futures/thread.py", line 86, in run
    result = ctx.run(self.task)
  File "/usr/lib64/python3.14/concurrent/futures/thread.py", line 73, in run
    return fn(*args, **kwargs)
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 305, in _run_light_sources
    simulation.simulate(script_writer=script_writer)
    ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 294, in simulate
    run_script = self.prepare_run(script_writer=script_writer)
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 339, in prepare_run
    script_file = self.run_script_file()
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 319, in run_script_file
    raise FileExistsError(
        f"{stage} output file exists, cancelling simulation: {output_file}"
    )
FileExistsError: sim_telarray output file exists, cancelling simulation: /lustre/fs24/group/cta/science_tests/v0.41.0-simtel/north/flasher_response/LSTN-01/scan/simulation/run000100/sim_telarray/full_simulation_run000100_North_8.0.0_flasher_response_LSTN-01.simtel.zst
 | - |
| north | production.gamma | - | reused | pass | Reused completed production. | - |
| north | production.gamma.collect | - | reused | pass | - | - |
| north | production.gamma.grid | - | reused | pass | - | - |
| south | derive.trigger_histograms | - | completed | pass | - | - |
| south | flasher_response.scan | reference_only | failed | incomplete | Command failed with return code 1.
Standard error:
INFO: simtools application simulate_flasher started with activity ID 01a28a6d-8dce-7299-81eb-aad751a49fe7
WARNING: Models development; not production-qualified; version 0.19.0 at /lustre/fs24/group/cta/science_tests/simulation-models; allowed >=0.18.0 (target catalog range)
INFO: simtools: 0.40.1.dev164+g380f02d54.d20261218 CORSIKA: 78050 sim_telarray: v2025-11-30-rc
INFO: Flasher simulation for telescope(s) ['LSTS-01'] with light source None  ([50] events, run mode: full_simulation)
Traceback (most recent call last):
  File "/workdir/env/bin/simtools-simulate-flasher", line 6, in <module>
    sys.exit(main())
             ~~~~^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 238, in main
    _run_full_simulation(app_context)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 299, in _run_full_simulation
    future.result()
    ~~~~~~~~~~~~~^^
  File "/usr/lib64/python3.14/concurrent/futures/_base.py", line 454, in result
    return self.__get_result()
           ~~~~~~~~~~~~~~~~~^^
  File "/usr/lib64/python3.14/concurrent/futures/_base.py", line 396, in __get_result
    raise self._exception
  File "/usr/lib64/python3.14/concurrent/futures/thread.py", line 86, in run
    result = ctx.run(self.task)
  File "/usr/lib64/python3.14/concurrent/futures/thread.py", line 73, in run
    return fn(*args, **kwargs)
  File "/workdir/env/lib64/python3.14/site-packages/simtools/applications/simulate_flasher.py", line 305, in _run_light_sources
    simulation.simulate(script_writer=script_writer)
    ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 294, in simulate
    run_script = self.prepare_run(script_writer=script_writer)
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 339, in prepare_run
    script_file = self.run_script_file()
  File "/workdir/env/lib64/python3.14/site-packages/simtools/simtel/simulator_light_emission.py", line 319, in run_script_file
    raise FileExistsError(
        f"{stage} output file exists, cancelling simulation: {output_file}"
    )
FileExistsError: sim_telarray output file exists, cancelling simulation: /lustre/fs24/group/cta/science_tests/v0.41.0-simtel/south/flasher_response/LSTS-01/scan/simulation/run000100/sim_telarray/full_simulation_run000100_South_8.0.0_flasher_response_LSTS-01.simtel.zst
 | - |
| south | production.gamma | - | reused | pass | Reused completed production. | - |
| south | production.gamma.collect | - | reused | pass | - | - |
| south | production.gamma.grid | - | reused | pass | - | - |

## Production history

- production.gamma.north: reused (pass); run ID `01a28a64-f8b4-773d-9748-bbdfad2295ac`.
- production.gamma.grid.north: reused (pass); run ID `01a28a64-f8b4-773d-9748-bbdfad2295ac`.
- production.gamma.south: reused (pass); run ID `01a28a64-f8b4-773d-9748-bbdfad2295ac`.
- production.gamma.grid.south: reused (pass); run ID `01a28a64-f8b4-773d-9748-bbdfad2295ac`.
