## Initiation
1. Experiment is launched
   1. User starts the experiment
   2. `ExperimentRecovery` detects a saved experiment checkpoint and starts the experiment
3. `ExperimentExecutor.execute` fires
4. `ExperimentExecutor._pre_execute_check` fires 
   1. check for persistence
   2. check for no runs
   3. check for email plugin
   4. check for mass spec plugin
   5. check first aliquot (sets the first aliquot and in the process identifies any conflicts, potential requires human interaction)
   6. setup dated repositories
   7. check repositories
   8. check managers
   9. check dashboard
   10. check memory
   11. check automated run monitor
   12. check pyscript runner
   13. check for locked valves (requires human interaction)
   14. set preceding blank (requires human interaction)
5. If `pre_execute_check` successful then continue
6. reset `ExperimentExecutor`
7. Span and start the execution thread `ExperimentExecutor._execute`
   
## Execution
1. Check the `ExperimentScheduler` for delayed start (This needs checking it seems redundant)
2. do `delay_before_analyses`
3. For each `experiment_queue` 
   1. check experiment is alive `ExperimentExecutor.is_alive()`