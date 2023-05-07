# Features
- CI/CD (.gitlab-ci.yml)
- Source Code Management and repository
- Docker Registry
- Package Registries
- Agile related tools
  - Issue Boards
  - Epics and Milestones
  - Labels
  - Burndown charts
  - Points and Estamitation

# GitLab CI
## Definition
- .gitlab-ci.yaml defines full stages and jobs

## Runner
- Runs the pipeline jobs
- Report back the results
- Possible to set up as a scalable service on multiple VMs

## Jobs - Keywords
- script - mandatory - specify what to run inside job
- stage - name of the stage where job runs
- before_script - runs a code/command before script
- after_script - runs when script part is done (even failed)
- default - can set a command for all scripts, for example before_script can be define and will be applied for all jobs, local definition overwrites default
- only - defines a pattern when to execute, like if
- except - executes only for non matching pattern, like except main branch, will run for all feature branches only
- when - supports (on_success, on_failure, always, manual, delayed) - to run job only in specific cases, like cleaning failed run

## Stages
- stages runs in order, jobs run in parallel per stage
- main keyword: stages - defines order of stages
- .pre runs first / .post runs as last stage 
