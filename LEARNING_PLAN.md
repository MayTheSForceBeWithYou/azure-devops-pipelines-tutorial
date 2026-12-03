# Azure DevOps YAML Pipelines: Learning Plan

> **Status:** audited and expanded 2026-12-03. This plan defines what the course teaches and in what order. [`SPEC.md`](SPEC.md) defines how the course is architected, implemented, verified, and maintained. The repository currently contains the plan and specification; the modules themselves are implemented in the phases described below.

## Table of contents

- [Overview](#overview)
- [Audit verdict and adopted corrections](#audit-verdict-and-adopted-corrections)
- [Learning architecture](#learning-architecture)
- [Proposed repository layout](#proposed-repository-layout)
- [Sample application and companion repositories](#sample-application-and-companion-repositories)
- [Module sequence](#module-sequence)
- [Capstone project](#capstone-project)
- [Reference appendices](#reference-appendices)
- [Azure DevOps setup checklist](#azure-devops-setup-checklist)
- [Implementation roadmap](#implementation-roadmap)
- [Summary, decisions, and remaining choices](#summary-decisions-and-remaining-choices)

## Overview

This repository will teach Azure DevOps YAML Pipelines by building small, runnable examples, observing their behavior, and explaining why the service evaluates them that way. It assumes comfort with Git, CI/CD concepts, and Bash or PowerShell, but no prior Azure DevOps YAML experience.

The course is deliberately a **mechanics course**, not a tour of task names. By the end, the learner should be able to predict when YAML is expanded, which identity a job is using, where files live on an agent, which boundary an artifact or package crosses, and why a run was queued, skipped, gated, cancelled, or denied. Those predictions are then tested by running, breaking, and repairing real pipelines.

### Exit outcomes

A learner who completes the full path and capstone can:

1. Design a multi-stage YAML pipeline with explicit dependencies, conditions, parameters, templates, and timeouts.
2. Explain and correctly choose template expressions, macro substitution, and runtime expressions.
3. Trace variables and output variables across steps, jobs, stages, and deployment jobs without exposing secrets.
4. Select hosted, self-hosted, container, server, and deployment-job execution contexts for a stated requirement.
5. Predict checkout and workspace paths for single-repo and multi-repo jobs.
6. Move files correctly with pipeline artifacts, pipeline resources, caches, and Azure Artifacts package feeds—and explain why those mechanisms are not interchangeable.
7. Publish and consume a versioned NuGet package across repository and project boundaries with least-privilege identities.
8. Protect environments, service connections, variable groups, secure files, agent pools, and repositories with permissions, approvals, and checks.
9. Configure CI, pull-request, scheduled, pipeline-resource, and repository-resource triggers appropriate to the source provider.
10. Diagnose failures by phase—parse, template expansion, authorization, scheduling, checkout, task execution, artifact/feed access, approval, or deployment—and produce a redacted evidence-based incident note.

### Prerequisites

- An Azure DevOps organization and a project in which the learner can create and run pipelines.
- Permission to create or connect repositories and to create feeds, environments, variable groups, secure files, and service connections, or an administrator who can perform the setup checklist. The default lab topology uses GitHub as the canonical source host and Azure DevOps Services as the execution and control plane; Azure Repos fixtures are used only where project-scoped repository identity behavior is the lesson.
- Access to at least one Microsoft-hosted or self-hosted agent pool. As a planning baseline verified 2026-12-03, the Azure DevOps Services Microsoft-hosted free tier for a private project is one parallel job, up to 60 minutes per job, and 1,800 minutes per month. It must be enabled by linking the organization to a valid Azure subscription for billing; it is not safe to assume a new organization already has it. Public projects are retired for new creation, and existing public projects are scheduled to convert to private in 2027, so the course must not depend on public-project parallelism. Verify **Configure and pay for parallel jobs** in the learner’s organization before planning labs.
- Git, a terminal, and the .NET 10 SDK for local sample work. .NET 10 is the current LTS line and is supported until November 2028; the implementation pins the exact SDK feature band in `global.json`. Azure Pipelines tasks or explicit `dotnet` commands perform the pipeline build.
- For cross-repository GitHub exercises, a GitHub repository and an appropriately scoped Azure DevOps service connection. Azure Repos-only exercises do not require it.

### Time estimate

Plan for approximately **41–54 hours** for the full path: 1.5–2.5 hours for setup, 34.5–44.5 hours across Modules 00–18, and 5–7 hours for the capstone. A focused path that skips the optional package-manager comparisons, rolling/canary construction, and some fault-injection drills is approximately **30–38 hours**. Time spent waiting for approvals, troubleshooting organization permissions, or provisioning agents is additional. The earlier 30–40-hour estimate did not add up from its own module estimates and has been corrected.

> **Accuracy policy:** Azure DevOps service behavior, task major versions, hosted images, limits, and free-tier entitlements can change. The documentation list at the end identifies authoritative Microsoft Learn pages; each implemented module should link the relevant page directly. Before implementing a lab, verify the current page and record the verification date in that module. In particular, recheck hosted limits, image labels, and task versions. A set of legacy built-in task versions retired on 2026-11-24 and is scheduled for removal on 2027-03-15; the course must use supported replacements and must never teach a retiring task as the default. Do not use an old limit or task version merely because it appears in an example.

## Audit verdict and adopted corrections

The original plan was a strong topic skeleton with unusually good attention to evaluation order, workspace paths, identities, and deliberately broken examples. It was not yet implementation-ready. The audit found five structural problems and several missing topics; the corrections below are now part of the plan rather than optional polish.

| Finding | Why it matters | Adopted correction |
|---|---|---|
| The feed sequence had a bootstrap problem: the original consumption module used a package that the original publishing module had not yet published. | A learner following the order could not run the first feed lab without unstated setup. | Setup seeds one immutable `0.1.0` package, or Module 13 begins with a clearly labelled instructor-seeded package. Module 14 then teaches publishing new versions. |
| Triggers, test/coverage/cache, and service connections/library resources were only mentioned in passing. | These are core pipeline mechanics and security boundaries, not appendices. | Added Module 12 (tests, coverage, caching, quality gates), Module 15 (service connections, library, Key Vault, workload identity federation), and Module 17 (trigger design and PR validation). |
| Security arrived too late, and the variable lab suggested dumping the whole environment. | Learners could form unsafe habits before Module 15, and a full environment dump can expose operational details or secrets in logs. | Security is threaded through every module. Environment inspection uses an allowlist and redaction; Module 18 becomes the threat-model and incident-response synthesis. |
| The plan did not define source of truth, lab topology, setup/teardown, or verification. | Three repositories, an Azure DevOps project, a feed, environments, and protected resources can drift into an unrepeatable snowflake lab. | GitHub is canonical for course source; Azure DevOps is the execution/control plane. `SPEC.md` defines resource naming, inventory, idempotent setup, teardown, static checks, preview checks, smoke runs, and expected-failure tests. |
| Time, entitlement, and deployment-strategy statements needed tightening. | The module estimates exceeded the stated total; public projects are retired; rolling and canary have resource-specific constraints. | Corrected the estimate, documented free-tier enablement, and made strategy/resource compatibility an explicit checkpoint. |
| Assessment was mostly “explain” checkpoints. | Explanation alone does not prove the learner can predict or repair behavior. | Every module uses predict → run → break → diagnose → repair → drill. The capstone has an evidence-based rubric. |

### Module-level audit additions

- **Module 01:** Azure Pipelines YAML does not support anchors, complex keys, or sets, and depends on `stage`, `job`, `task`, or a task shortcut being the first key in a mapping.
- **Module 02:** Add expression contexts and functions (`dependencies`, `stageDependencies`, `coalesce`, `format`, `join`, `split`, `containsValue`, `convertToJson`), `insert` keys, and `templateContext`.
- **Module 03:** Add reserved variable prefixes, queue-time variable controls, read-only variables, secret-output restrictions, and deployment-job output syntax. Never dump the full environment by default.
- **Module 04:** Add manually triggered stages, exclusive-lock behavior, and stage/job result contexts.
- **Module 05:** Distinguish include templates from `extends` templates; cover required-template checks, template limits, and immutable template refs.
- **Module 06:** Add agent demands/capabilities, container resources and registry service connections, scale-set/Managed DevOps Pool awareness, and workspace-clean consequences.
- **Module 07:** Add `succeededOrFailed()`, `canceled()`, manual cancellation, and the difference between a condition and an approval/check.
- **Module 08:** Add checkout `clean`, sparse-checkout behavior where supported, and the exact `Build.SourcesDirectory` versus `Build.Repository.LocalPath` divergence in multi-repo jobs.
- **Module 09:** Prefer the Azure Pipelines GitHub App for GitHub CI; distinguish it from a GitHub service connection used for checkout/resources. Use Azure Repos fixtures only for project-identity lessons.
- **Module 10:** Add `.artifactignore`, download patterns, artifact metadata, and project-level retention/leases.
- **Module 11:** Add pipeline-resource version selection, tags, stage filters, manual resource picker, and triggering-alias/category variables.
- **Modules 13–14:** Add feed role precision: Feed Reader can download; saving upstream packages requires Feed and Upstream Reader (Collaborator) or higher; publishing/promoting requires Feed Publisher (Contributor) or higher. Package versions are immutable and cannot be reused.
- **Module 16:** Approvals/checks are resource-owner controls outside YAML and can protect environments, service connections, repositories, variable groups, secure files, and agent pools. Rolling is for VM resources; canary is taught with Kubernetes resources.
- **Module 18:** Add fork-PR secret boundaries, script-injection through untrusted variables, queue-time variable limits, shell-argument validation, protected-resource checks, retention, and redacted incident reporting.

## Learning architecture

The 19 modules form three tracks. The numbering is the recommended order; the tracks explain what kind of boundary each module crosses.

1. **Mechanics (Modules 00–08):** YAML, evaluation order, variables, graph structure, templates, agents, conditions, timeouts, and checkout paths.
2. **Reuse and data boundaries (Modules 09–14):** repositories, artifacts, pipeline resources, tests/cache, and package feeds.
3. **Delivery and governance (Modules 15–18):** service connections and secrets, environments and approvals, triggers, debugging, security, and operations.

Each module follows the same rhythm:

1. **Predict** the expanded plan, identity, path, or result before running anything.
2. **Run** the smallest pipeline that makes the behavior observable.
3. **Break** one variable, permission, path, ref, condition, or artifact name on purpose.
4. **Diagnose** from logs and settings, naming the phase where it failed.
5. **Repair** with the least-privilege or least-surprise change.
6. **Drill** the distinction later from a fresh copy, without copying the solution.

A module is complete only when its checkpoint is demonstrated. Reading the README or obtaining one green run is not completion.

## Proposed repository layout

```text
.
├── README.md
├── LEARNING_PLAN.md
├── SPEC.md
├── course.yaml
├── docs/
│   ├── setup.md
│   ├── lab-topology.md
│   ├── troubleshooting.md
│   └── reference/
│       ├── variables.md
│       ├── expressions.md
│       ├── checkout-paths.md
│       ├── artifacts.md
│       ├── timeouts.md
│       ├── permissions-and-troubleshooting.md
│       ├── triggers.md
│       ├── protected-resources.md
│       └── version-register.md
├── .github/
│   └── workflows/
│       └── course-validation.yml
├── global.json
├── modules/
│   ├── 00-first-run/
│   │   ├── README.md
│   │   └── azure-pipelines.yml
│   ├── 01-yaml-and-pipeline-anatomy/
│   ├── 02-expressions-and-processing-order/
│   ├── 03-variables-and-environment/
│   ├── 04-stages-jobs-steps-and-dependencies/
│   ├── 05-parameters-templates-and-reuse/
│   ├── 06-agents-workspaces-and-job-strategies/
│   ├── 07-conditions-timeouts-and-cancellation/
│   ├── 08-checkout-and-workspace-paths/
│   ├── 09-cross-repository-checkout-and-permissions/
│   ├── 10-pipeline-artifacts/
│   ├── 11-pipeline-resources-and-artifact-comparison/
│   ├── 12-tests-coverage-cache-and-quality-gates/
│   ├── 13-consuming-azure-artifacts-feeds/
│   ├── 14-publishing-packages-and-cross-project-access/
│   ├── 15-service-connections-library-and-secrets/
│   ├── 16-deployment-jobs-environments-and-approvals/
│   ├── 17-triggers-pr-validation-and-schedules/
│   └── 18-debugging-security-and-operations/
├── src/
│   ├── Tutorial.Library/
│   └── Tutorial.Console/
├── scripts/
│   ├── dump-env-allowlist.sh
│   ├── dump-env-allowlist.ps1
│   ├── setup-lab.ps1
│   ├── verify-course.ps1
│   └── teardown-lab.ps1
├── tools/
│   └── course-checks/
├── tests/
│   ├── Tutorial.Library.Tests/
│   └── course/
├── templates/
│   └── shared/                 # Local examples; reusable repo is separate
├── capstone/
│   ├── README.md
│   └── azure-pipelines.yml
└── solutions/                  # Separate instructor/reference solutions
```

Each module will be self-contained where possible: a short README, one or more focused pipeline YAML files, and only the sample files needed to observe the concept. Deliberately broken variants should be named clearly (for example, `broken-expression.yml`), carry `trigger: none` and `pr: none` where the provider supports them, and must never be registered as a default or automatically triggered pipeline. Solution files will live separately from learner instructions; they are teaching aids, not security-protected answers. `course.yaml` is the machine-readable manifest for module order, prerequisites, files, verification type, and documentation-verification dates; `SPEC.md` defines its schema.

GitHub is the canonical source host for the tutorial and its two companion repositories. Azure DevOps Services is the execution and control plane: pipelines, feeds, environments, service connections, variable groups, secure files, approvals, and checks live there. The two companion GitHub repositories are:

1. **`azure-pipelines-shared-templates`** — a small set of step, job, and stage templates; an `extends` template; and a README describing parameters and versioned refs. Used to demonstrate template repository resources and cross-repo template reuse.
2. **`azure-pipelines-feed-consumer`** — a minimal consumer application and pipeline that checks out the shared-templates repo where needed, authenticates to the tutorial feed, restores the sample package, and publishes a runnable output. Used to demonstrate cross-repository and cross-pipeline boundaries.

The tutorial repository itself publishes the sample library package. This keeps the number of repositories small while still demonstrating a producer pipeline, a feed, shared templates, and a separate consumer pipeline. Optional Azure Repos fixtures may be imported into the lab project for lessons that specifically require project-scoped build-service identity behavior; they are disposable fixtures, not a second source of truth, and setup/teardown must be able to recreate or delete them without losing course content.

## Sample application and companion repositories

Use a tiny **.NET class library plus console application**:

- `Tutorial.Library` contains a small greeting or formatting API and is packed as a NuGet package.
- `Tutorial.Console` references the library, prints a deterministic result, and produces a build output suitable for pipeline-artifact labs.
- `Tutorial.Library.Tests` contains a few unit tests and no external service dependency.

This is cheap to build, familiar to many learners, and gives the same source a meaningful test, package, feed restore, and downloadable build output. Keep the project deliberately small; pipeline behavior—not application design—is the subject. Target .NET 10 LTS, pin the exact SDK feature band in `global.json`, commit `packages.lock.json` files, enable deterministic builds, and use supported task majors or explicit `dotnet` commands. The sample must build locally and in Azure Pipelines from a clean checkout.

The separate consumer repository references a released package version from an Azure Artifacts feed rather than using a project reference. That makes feed authentication, version selection, and producer/consumer permissions observable instead of hidden by a local build. Setup seeds `Tutorial.Library` version `0.1.0` into the feed so Module 13 can teach consumption before Module 14 teaches publishing; later modules publish new immutable versions and never overwrite the seed.

## Module sequence

The modules are ordered so that each one introduces only a few new pipeline concepts. Unless stated otherwise, each module has a `README.md`, a runnable `azure-pipelines.yml`, a `solutions/` answer, and any small supporting scripts or source files listed below. Every module also states a prediction to make before the first run, one deliberate failure, the evidence that identifies the failing phase, and a short drill to repeat later.

### Module 00 — First run and safe lab setup

- **Objectives**
  - Create a minimal pipeline and identify its run, job, and step in Azure DevOps.
  - Run a script on an available agent and locate its log.
  - Distinguish YAML stored in a repository from settings configured in Azure DevOps.
- **Concepts and deep dive:** Pipeline creation, YAML path, queue/run, agent allocation, task logs, hosted versus self-hosted pool overview. Deep dive follows a run from YAML selection through agent execution at a high level.
- **Walkthrough files:** `modules/00-first-run/README.md`, `modules/00-first-run/azure-pipelines.yml`, `docs/setup.md`.
- **Labs:** Run a one-step pipeline; break it by changing the YAML path or introducing an indentation error. Observe that validation/queueing fails before the script runs and compare the reported location.
- **Challenge:** Add a second named step and explain which log entries identify each step. Answer: `solutions/00-first-run-solution.yml`.
- **Common errors and fixes:** `No hosted parallelism has been purchased or granted` (or the current equivalent): check the organization’s parallel-job grant and pool; YAML validation errors: inspect indentation and the line reported by the editor/service.
- **Checkpoint:** Trigger a successful run, identify the agent and step logs, and explain where the YAML came from.
- **Estimate:** 1–1.5 hours.
- **Depends on:** Azure DevOps organization/project access.

### Module 01 — YAML syntax and pipeline anatomy

- **Objectives**
  - Identify `trigger`, `pr`, `schedules`, `pool`, `parameters`, `variables`, `resources`, and `stages`.
  - Convert between single-stage/single-job shorthand and explicit stage/job/step hierarchy.
  - Correct common YAML scalar, list, map, quote, and indentation mistakes.
- **Concepts and deep dive:** Pipeline root keys, defaults, shorthand expansion, lists versus mappings, quoted strings and boolean-looking values, literal `|` versus folded `>` multiline strings, comments, trigger branch filters, and schedule syntax. Explain which structure is YAML syntax and which is Azure Pipelines schema.
- **Walkthrough files:** `modules/01-yaml-and-pipeline-anatomy/README.md`, `azure-pipelines.yml`, `shorthand.yml`, `explicit.yml`.
- **Labs:** Run equivalent shorthand and explicit pipelines; break indentation and replace a quoted string with a boolean-looking scalar. Observe validation/schema differences and fix them.
- **Challenge:** Add a schedule and a branch-filtered trigger without changing the job graph. Answer: `solutions/01-anatomy-solution.yml`.
- **Common errors and fixes:** `Unexpected value ...` commonly means a key is at the wrong schema level or misspelled; a YAML parser message about a mapping/sequence usually points to indentation or a missing quote/colon. Use the reported line and validate the Azure Pipelines schema, not just generic YAML.
- **Checkpoint:** Given a short pipeline, label each root key, describe its expanded hierarchy, and repair a deliberately invalid snippet.
- **Estimate:** 1.5–2 hours.
- **Depends on:** Module 00.

### Module 02 — Expressions and processing order

- **Objectives**
  - Distinguish `${{ }}`, `$(var)`, and `$[ ]` by syntax and evaluation time.
  - Predict which values are available during template expansion versus runtime.
  - Write basic `eq`, `ne`, `and`, `or`, and `contains` expressions and use `${{ if }}` / `${{ each }}`.
  - Select the right syntax for a concrete pipeline requirement.
- **Concepts and deep dive:** Azure Pipelines template expansion, compile-time plan construction, runtime condition evaluation, macro substitution immediately before a task, and logging-command updates after a task begins. Explain that these phases are not interchangeable and that a variable unavailable during template expansion cannot be made available by changing punctuation. Runtime expressions can access more runtime variables than template expressions, but cannot access runtime parameters.
- **Walkthrough files:** `modules/02-expressions-and-processing-order/README.md`, `azure-pipelines.yml`, `expression-timing.yml`.
- **Labs:** Print the same variable through template, macro, and runtime-expression contexts; use a runtime parameter to include/exclude a step; break it by using `$(...)` where a template-time decision is required. Observe an empty/unavailable value or a step that remains in the compiled plan, then correct it.
- **Challenge:** Choose expression syntax for “select a template at queue time,” “use a variable set by an earlier step,” and “gate a job based on a dependency.” Answer: `solutions/02-expressions-solution.yml`.
- **Common errors and fixes:** A template expression cannot read many runtime-only variables; move the decision to a runtime `condition`, or pass a parameter/compile-time value. A runtime expression used as a condition/value must occupy the supported expression position and return the expected type.
- **Checkpoint:** For a sample run, draw the evaluation timeline and correctly predict the expanded plan, substituted task input, and condition result.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Module 01.

### Module 03 — Predefined variables, user variables, and environment

- **Objectives**
  - Find representative `Agent.*`, `Build.*`, `System.*`, `Pipeline.*`, `Environment.*`, `Resources.*`, and deployment/strategy variables.
  - Describe variable scope (pipeline, stage, job, variable group) and syntax-time availability.
  - Map variables to script environment names and explicitly map secrets and `System.AccessToken`.
  - Set and pass output variables across steps, jobs, and stages.
- **Concepts and deep dive:** Explore `Build.SourcesDirectory`, `Build.ArtifactStagingDirectory`, `Build.BuildId`, `Build.Reason`, `Build.SourceBranch`, `Agent.TempDirectory`, `Pipeline.Workspace`, `System.DefaultWorkingDirectory`, `System.AccessToken`, `System.Debug`, and `System.PullRequest.*`. Compare predefined variables, queue-time/user variables, variable groups, secrets, and output variables. Explain name-to-environment mapping (uppercase, dots to underscores), case behavior on Windows versus Unix, and why secret variables and the job token are not automatically exposed as ordinary environment variables. Cover `##vso[task.setvariable ...]`, `isOutput=true`, `dependencies.<job>.outputs[...]`, and `stageDependencies.<stage>.<job>.outputs[...]`.
- **Walkthrough files:** `modules/03-variables-and-environment/README.md`, `azure-pipelines.yml`, `dump-env-allowlist.sh`, `dump-env-allowlist.ps1`.
- **Labs:** Dump `env | sort` in Bash and `Get-ChildItem env:` in PowerShell at pipeline, job, and later-step points; compare outputs and scopes. Set a same-job value, then an output across jobs and stages. Break it by omitting `name` or `isOutput=true`; observe that the consumer reference is empty/unavailable.
- **Challenge:** Pass a generated version between stages without printing a secret. Answer: `solutions/03-variables-solution.yml`.
- **Common errors and fixes:** A missing macro commonly expands to an empty string; check spelling, scope, and evaluation time. Output-variable references require a named producer step and the correct dependency syntax. A secret is masked in logs but masking is not a substitute for avoiding output; map it only to the task’s `env:` input.
- **Checkpoint:** Explain the origin, scope, environment name, and earliest usable syntax for a selected set of variables; successfully pass one non-secret output across stages.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Modules 01–02.

### Module 04 — Stages, jobs, steps, and dependencies

- **Objectives**
  - Build a multi-stage pipeline with explicit stage/job/step structure.
  - Model linear dependencies and fan-out/fan-in with `dependsOn`.
  - Select a step type and set appropriate step-level properties.
  - Explain where ordinary agent jobs, server jobs, and deployment jobs fit.
- **Concepts and deep dive:** Stages as major workflow boundaries; jobs as scheduling/isolation units; steps as sequential operations in a job. Cover agent jobs, agentless/server jobs, and an introduction to `deployment` jobs. Cover `script`, `bash`, `pwsh`, `powershell`, `task`, `checkout`, `download`, `publish`, and template steps. Explain `displayName`, `name`, `condition`, `continueOnError`, `enabled`, `env`, `retryCountOnTaskFailure`, and `workingDirectory`, including which properties apply to which step/task types.
- **Walkthrough files:** `modules/04-stages-jobs-steps-and-dependencies/README.md`, `azure-pipelines.yml`, `fan-out-fan-in.yml`.
- **Labs:** Split build and test into stages, fan out platform-independent jobs, then fan in to a summary job. Break a dependency or set a step `enabled: false`; observe skipped jobs/steps and dependency results.
- **Challenge:** Add a lint job that runs in parallel with tests and a final job that needs both. Answer: `solutions/04-dependencies-solution.yml`.
- **Common errors and fixes:** A job that names `dependsOn` must reference a valid job/stage at the correct level. A job with no matching pool may inherit an unintended pool; make pool selection explicit in the lab.
- **Checkpoint:** Draw the dependency graph and predict which jobs can run concurrently and which are skipped after one dependency fails.
- **Estimate:** 2 hours.
- **Depends on:** Modules 01–03.

### Module 05 — Runtime parameters, templates, and reuse

- **Objectives**
  - Distinguish immutable-at-queue-time runtime parameters from runtime variables.
  - Create and call step, job, stage, and variable templates.
  - Use typed template parameters with defaults and `${{ if }}` / `${{ each }}`.
  - Reuse a template from the shared-templates repository at a fixed ref.
- **Concepts and deep dive:** Template expansion, parameter types and validation, `extends`, template inclusion, required parameters, defaults, repository resources, and why a template is expanded before runtime output variables exist. Explain that templates shape the plan; they are not runtime scripts. Runtime expressions can access more runtime variables than template expressions, but cannot access runtime parameters.
- **Walkthrough files:** `modules/05-parameters-templates-and-reuse/README.md`, `azure-pipelines.yml`, `templates/steps/build.yml`, `templates/jobs/test.yml`; companion repo `azure-pipelines-shared-templates`.
- **Labs:** Toggle a step via a boolean parameter and iterate a matrix of named steps via `${{ each }}`. Break the template path/ref or pass a wrong parameter type; observe template-resolution/validation failure before agent execution.
- **Challenge:** Refactor duplicated build steps into a template and add an `extends` guardrail. Answer: `solutions/05-templates-solution.yml`.
- **Common errors and fixes:** `File ... not found in repository ...` indicates a path/ref/repository alias mismatch; template parameters are compile-time values, so do not expect a value generated by a task to control `${{ if }}`.
- **Checkpoint:** Explain which parts of a template are expanded before the run and demonstrate the same template used by two pipelines with different parameter values.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Modules 02 and 04; companion repositories configured for cross-repo exercise.

### Module 06 — Pools, workspaces, containers, and job strategies

- **Objectives**
  - Select a Microsoft-hosted image or a self-hosted pool and explain the trade-offs.
  - Locate source, artifacts, binaries, temporary files, and test results in the agent workspace.
  - Use a container job and distinguish it from a deployment environment.
  - Configure `matrix`, `parallel`, and `maxParallel` and interpret their run graph.
- **Concepts and deep dive:** Agent lifecycle and per-job isolation; `$(Pipeline.Workspace)` / `Agent.BuildDirectory` and common `s/`, `a/`, `b/`, and `TestResults/` locations; `workspace: clean` options and their effect. Explain image drift and pinning/maintenance considerations, container-job requirements, and how matrix variables become job inputs. A local self-hosted agent is optional and must be isolated from personal credentials.
- **Walkthrough files:** `modules/06-agents-workspaces-and-job-strategies/README.md`, `azure-pipelines.yml`, `container-job.yml`, `matrix.yml`.
- **Labs:** Print known workspace variables and list their contents before/after checkout and artifact staging. Break the image/container name or exceed available parallel capacity; observe job queueing or agent/container setup failure. Compare `matrix` expansion to `parallel`.
- **Challenge:** Run tests on two SDK/runtime values with a bounded `maxParallel`. Answer: `solutions/06-strategies-solution.yml`.
- **Common errors and fixes:** A requested image or container may be unavailable/incompatible; use a supported image and inspect the job initialization log. A job waiting in queue can mean no matching agent or no free parallel job, not a YAML syntax failure.
- **Checkpoint:** Sketch the workspace layout for the run, identify which values persist across jobs only when published, and predict matrix job count.
- **Estimate:** 2 hours.
- **Depends on:** Modules 03–04.

### Module 07 — Conditions, timeouts, and cancellation

- **Objectives**
  - Write job/stage/step `condition` expressions with `succeeded()`, `failed()`, `always()`, `eq`, `ne`, `and`, `or`, and `contains`.
  - Set job `timeoutInMinutes` and `cancelTimeoutInMinutes` and step `timeoutInMinutes`.
  - Describe default timeout/cancel behavior and how cancellation affects cleanup steps.
  - Diagnose a deliberately timed-out job without confusing it with a failed assertion.
- **Concepts and deep dive:** Default success conditions, dependency results, condition replacement of the default condition, cancellation propagation, step/job timeout boundaries, and cleanup windows. `always()` does not guarantee that an agent remains available after cancellation or timeout. Compare Microsoft-hosted/self-hosted agent and private/public project entitlements.
- **Walkthrough files:** `modules/07-conditions-timeouts-and-cancellation/README.md`, `azure-pipelines.yml`, `timeout-lab.yml`.
- **Labs:** Run a short sleep with a tiny timeout; compare `succeeded()`, `failed()`, and `always()` cleanup steps. Cancel a run manually and inspect which steps continue. Keep timeout experiments short and clearly labeled to avoid consuming hosted minutes.
- **Challenge:** Add a cleanup step that runs after a failed test but does not mask the original failure. Answer: `solutions/07-timeouts-solution.yml`.
- **Common errors and fixes:** A custom condition such as `eq(...)` can accidentally remove the implicit success requirement; combine it with `succeeded()` when that is intended. A task killed at its timeout is not evidence that its script's own timeout handling worked.
- **Checkpoint:** Given success/failure/cancel/timeout outcomes, predict which steps run and identify the timeout setting that limits each operation.
- **Estimate:** 1.5–2 hours.
- **Depends on:** Modules 02 and 04.

> **Timeouts—verify before coding:** Plan to test job-level `timeoutInMinutes`, `cancelTimeoutInMinutes`, and step-level `timeoutInMinutes`. For Azure DevOps Services, the current planning baseline is a 60-minute job default; Microsoft-hosted jobs are limited to 360 minutes for public projects with public repositories and 60 minutes when the project or repository is private unless additional capacity is paid for. Self-hosted agent jobs can run indefinitely; server jobs default to 60 minutes and have a 30-day maximum. The cancellation grace period is commonly documented as 5 minutes. These are verification targets, not promises: exact defaults and caps depend on job type, agent type, service/server, project visibility, and parallel-job grant. Check **Job timeouts** and **Configure and pay for parallel jobs** immediately before implementation; record exact values, applicability, and source in `docs/reference/timeouts.md`. Do not promise that a long-running test is allowed merely because the YAML accepts its value.

### Module 08 — Checkout, source paths, and workspace behavior

- **Objectives**
  - Configure `checkout: self` and `checkout: none` and explain when an implicit checkout occurs.
  - Use `path`, `fetchDepth`, `fetchTags`, `clean`, `persistCredentials`, `submodules`, and `lfs` deliberately.
  - Predict source-directory paths for one versus multiple repositories.
  - Compare `Build.SourcesDirectory`, `Build.Repository.LocalPath`, and `System.DefaultWorkingDirectory`.
- **Concepts and deep dive:** Default checkout under `$(Pipeline.Workspace)/s`, checkout path behavior, repository-specific path overrides, Git fetch depth/tags, credential persistence risks, submodules/LFS prerequisites, and the relationship between checkout, working directory, and task path. Include a table for one checkout, multiple default checkouts, and custom self checkout; verify each cell against the current multi-repo documentation and observed run.
- **Walkthrough files:** `modules/08-checkout-and-workspace-paths/README.md`, `azure-pipelines.yml`, `paths.yml`.
- **Labs:** Print checkout-related variables and list directories for self-only, no checkout, and two-repository runs. Break a script path by assuming the old `s/` layout after adding another repo; observe “file not found,” then use explicit checkout `path` and inspect the variables.
- **Challenge:** Check out self into a stable custom path and make scripts work before/after adding a second repository. Answer: `solutions/08-checkout-solution.yml`.
- **Common errors and fixes:** A script file not found after adding another checkout is often a path assumption; inspect actual directories and `Build.Repository.LocalPath`. An unexpected shallow-history result can come from `fetchDepth`, not missing commits on the server.
- **Checkpoint:** Given a checkout configuration, state the expected path of each repo and explain which path variable is stable or changes in that case.
- **Estimate:** 1.5–2 hours.
- **Depends on:** Modules 03 and 06.

### Module 09 — Cross-repository checkout and authorization

- **Objectives**
  - Declare Azure Repos and GitHub repositories under `resources.repositories`.
  - Check out multiple repos with correct `name`, `ref`, `endpoint`, and aliases.
  - Configure a repository-resource trigger where supported and distinguish it from the primary repository trigger.
  - Diagnose permission failures using authorization scope and build-service identity settings.
- **Concepts and deep dive:** Same-project versus cross-project Azure Repos, GitHub service connections, resource refs, multiple `checkout` steps, repository triggers, project-scoped versus collection-scoped job authorization, “Protect access to repositories in YAML pipelines,” explicit pipeline resource permissions, and least privilege. Explain likely causes of `TF401019`: missing repo, wrong project/name/ref, or an identity lacking access.
- **Walkthrough files:** `modules/09-cross-repository-checkout-and-permissions/README.md`, `azure-pipelines.yml`, `resources.yml`, companion `azure-pipelines-shared-templates`.
- **Labs:** Check out the shared-templates repo with a declared resource and pinned branch/tag. Break its permissions by withholding read access; observe the checkout authorization error, then grant the project build service identity the minimum required repository permission. Test a resource trigger only after confirming service support and settings.
- **Challenge:** Replace a broad collection-level permission with a project/repository-scoped grant and document the trade-off. Answer: `solutions/09-cross-repo-solution.yml`.
- **Common errors and fixes:** `TF401019: The Git repository with name or identifier ... does not exist or you do not have permissions for the operation you are attempting.` Check the exact project/repo, pipeline authorization, and build service identity read permission. “Repository not found” from GitHub may instead mean a missing/incorrect service connection or endpoint authorization.
- **Checkpoint:** Trace the identity used to access each repository and diagnose a controlled `TF401019` from logs and project settings.
- **Estimate:** 2–3 hours.
- **Depends on:** Modules 05 and 08.

### Module 10 — Pipeline artifacts within a pipeline

- **Objectives**
  - Publish and download a named artifact with `PublishPipelineArtifact@1` / `DownloadPipelineArtifact@2`.
  - Use `publish:` and `download:` shortcuts when appropriate.
  - Pass outputs between jobs/stages and find their download paths.
  - Control automatic artifact downloads in deployment jobs.
- **Concepts and deep dive:** Artifact staging versus pipeline workspace, artifact names/paths, same-run job/stage transfer, retention association, and automatic artifact download in the `deploy` lifecycle hook of deployment jobs; use `download: none` to disable it. Explain why an agent workspace is not a cross-job transport mechanism.
- **Walkthrough files:** `modules/10-pipeline-artifacts/README.md`, `azure-pipelines.yml`, `publish-download.yml`.
- **Labs:** Publish the console output from one job and consume it in another job and a later stage. Break it with a mismatched artifact name; observe the download error/no files and correct it. Compare explicit task syntax with shortcut syntax.
- **Challenge:** Publish test results and app output as separate artifacts and download only the app output in a deployment job. Answer: `solutions/10-artifacts-solution.yml`.
- **Common errors and fixes:** A missing artifact commonly indicates a name mismatch, an earlier publish step that did not run, or a wrong pipeline/run selection; inspect the publish log and the exact download path.
- **Checkpoint:** Locate the published artifact in the run UI and on the consumer agent, and explain why a file written only to one job's workspace is unavailable to another.
- **Estimate:** 1.5–2 hours.
- **Depends on:** Modules 04 and 06.

### Module 11 — Pipeline resources and artifact choices

- **Objectives**
  - Declare a producer pipeline under `resources.pipelines`.
  - Select a source pipeline, branch, and version and understand resource-trigger behavior.
  - Download by resource alias under `$(Pipeline.Workspace)`.
  - Choose between Pipeline Artifacts, legacy Build Artifacts, and Azure Artifacts feeds.
- **Concepts and deep dive:** Pipeline resources (`source`, optional `branch`/`version`, alias, trigger), resource variables, `download: <alias>`, same-organization project permissions, and provenance. Compare Pipeline Artifacts with legacy `PublishBuildArtifacts@1` / `DownloadBuildArtifacts@1` and package feeds: intended use, retention, portability, and size/performance considerations. Explain `.artifactignore` behavior, including implementation-time verification of edge cases and defaults.
- **Walkthrough files:** `modules/11-pipeline-resources-and-artifact-comparison/README.md`, `azure-pipelines.yml`, `consumer.yml`, `artifactignore-example`.
- **Labs:** Have a consumer pipeline download the latest successful artifact from the tutorial producer; then pin a branch/version and compare results. Break the resource alias or deny pipeline access; observe the resource/download failure and correct it.
- **Challenge:** Recommend the right storage mechanism for a same-run build output, a versioned NuGet package, and a legacy pipeline needing Build Artifacts. Answer: `solutions/11-resources-solution.md`.
- **Common errors and fixes:** A resource alias mismatch causes an invalid `download` reference; a missing producer artifact requires checking its publish step and selected run. Cross-project access may require authorizing the consumer pipeline on the producer.
- **Checkpoint:** Explain exactly which producer run was selected and justify artifact/feed choice for three scenarios.
- **Estimate:** 2 hours.
- **Depends on:** Module 10.

### Module 12 — Tests, coverage, caching, and quality gates

- **Objectives**
  - Run the sample tests and publish results so failures are visible in the run summary, not only in logs.
  - Publish Cobertura or JaCoCo coverage with a supported task version and explain what coverage does and does not prove.
  - Use `Cache@2` with a lock-file-derived key and restore keys, and distinguish cache from pipeline artifacts.
  - Add a quality gate that fails for a real test failure without masking it with `continueOnError`.
- **Concepts and deep dive:** `DotNetCoreCLI@2` test behavior and automatic test-result publishing; explicit `PublishTestResults@2` with `condition: succeededOrFailed()`; `PublishCodeCoverageResults@2`; test attachments and retention; NuGet lock files; immutable caches; exact versus inexact cache hits; cache poisoning and why a cache must never be the only copy of a required output. Compare task-based and script-based `dotnet` execution.
- **Walkthrough files:** `modules/12-tests-coverage-cache-and-quality-gates/README.md`, `azure-pipelines.yml`, `cache.yml`, `coverage.yml`.
- **Labs:** Run tests with one seeded failure and confirm the job fails while results still publish. Run the cache lab twice: first a miss, then an exact hit; change the lock file and observe a new key or inexact restore. Break the coverage path and distinguish “tests passed” from “coverage was published.”
- **Challenge:** Add a bounded matrix test job with separate test-result artifacts and a cache key that includes OS, SDK band, and lock-file hash. Answer: `solutions/12-tests-cache-solution.yml`.
- **Common errors and fixes:** A green job with no test tab usually means results were not published or the file pattern matched nothing. A cache hit does not prove dependencies are correct if the key omits the lock file or SDK. Do not skip restore solely on an inexact hit unless the restore command still validates the final package graph.
- **Checkpoint:** Explain which files are test evidence, which are build outputs, and which are merely reusable cache; predict the cache result for an unchanged lock file, a changed lock file, and a different OS.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Modules 04, 06, and 10.

### Module 13 — Consuming Azure Artifacts feeds

- **Objectives**
  - Distinguish project-scoped and organization-scoped feeds and understand views/upstream sources.
  - Restore a package from a feed using a supported authentication task.
  - Grant the pipeline build identity the minimum Feed Reader access needed.
  - Diagnose authentication, URL, and upstream-source failures.
- **Concepts and deep dive:** Feed scope, package views such as `@local`, `@prerelease`, and `@release`, upstream sources, NuGet authentication and feed URLs, and package-manager-specific authentication. Cover current task majors to verify: `NuGetAuthenticate@1`, `npmAuthenticate@0`, `PipAuthenticate@1`, `MavenAuthenticate@0`, and Universal Packages via `UniversalPackages@0` and/or `az artifacts universal`. Explain service connections only where required; do not store credentials in repository files.
- **Walkthrough files:** `modules/13-consuming-azure-artifacts-feeds/README.md`, `azure-pipelines.yml`, package-manager config examples without credentials.
- **Labs:** Restore the published sample NuGet package using `NuGetAuthenticate@1`; optionally compare npm/Python/Maven/Universal Packages authentication using a small package-specific example or annotated variant. Break the feed URL or withhold Feed Reader permission; observe a 401/403 or package-not-found/upstream error and identify the correct layer to fix.
- **Challenge:** Add a package restore that can use an upstream source while keeping private-feed credentials out of source control. Answer: `solutions/13-feed-consumer-solution.yml`.
- **Common errors and fixes:** HTTP `401` usually means missing/incorrect authentication; `403` generally indicates the identity authenticated but lacks permission. A wrong feed URL/project scope can look like a missing package. An upstream source that is disabled or not configured cannot supply the package.
- **Checkpoint:** Restore a private package in a clean job and name the feed identity, role, endpoint, and authentication task involved.
- **Estimate:** 2–3 hours.
- **Depends on:** Modules 03, 09, 11, and 12; feed seeded with `Tutorial.Library` `0.1.0` and package permissions configured.

### Module 14 — Publishing packages and cross-project access

- **Objectives**
  - Pack and publish the sample library as a versioned NuGet package.
  - Grant the producer pipeline Feed Publisher/Contributor access and the consumer Feed Reader access.
  - Consume a published version from the separate consumer repository.
  - Explain why package feeds and pipeline artifacts have different lifecycles and permissions.
- **Concepts and deep dive:** Versioning, package identity, publish task/CLI choice, feed views/promotion, project build service identity access to a cross-project feed, and producer/consumer separation. Keep feed ACLs and package source configuration explicit and secret-free.
- **Walkthrough files:** `modules/14-publishing-packages-and-cross-project-access/README.md`, `publish-package.yml`, consumer pipeline in `azure-pipelines-feed-consumer`.
- **Labs:** Publish a prerelease package to `@local`, promote or select an appropriate view, then restore it from the other repo. Break the version or remove Contributor/Reader permission; observe duplicate/version-resolution or 401/403 behavior and correct the relevant configuration.
- **Challenge:** Publish a new package version without mutating the prior version and make the consumer select it reproducibly. Answer: `solutions/14-publish-feed-solution.yml`.
- **Common errors and fixes:** 401/403 errors require checking which project-scoped build service identity runs the job and its feed role. “Package not found” requires checking package name/version/view, feed URL, and whether publish succeeded.
- **Checkpoint:** Follow one package from source commit through feed publication to a clean consumer restore, identifying both pipeline identities and their least-privilege roles.
- **Estimate:** 2–3 hours.
- **Depends on:** Module 13 and the sample app.

### Module 15 — Service connections, library resources, and secrets

- **Objectives**
  - Distinguish service connections, variable groups, secure files, secret variables, and Key Vault-backed variable groups.
  - Use workload identity federation for Azure Resource Manager access instead of a long-lived service-principal secret where supported.
  - Authorize only the pipelines and branches that need a protected resource.
  - Map a secret into exactly one task environment without printing it or passing it through an output variable.
- **Concepts and deep dive:** Protected resources and resource-owner checks; service-connection scope and branch control; Azure DevOps service connections for PAT-free access to Azure DevOps resources; variable-group authorization; secure-file download and cleanup; Key Vault linking and its network constraints; queue-time variable limits; shell-argument validation; script injection through branch names, PR titles, and other untrusted values. Explain why a parameter is not a secret store and why masking is only a last line of defense.
- **Walkthrough files:** `modules/15-service-connections-library-and-secrets/README.md`, `azure-pipelines.yml`, `key-vault-variable-group.yml`, `secure-file.yml`.
- **Labs:** Create a dummy secret in a variable group, map it to one task, and prove only that the task received a non-empty value. Withhold pipeline authorization and observe the resource-authorization failure. Compare a workload-identity-federation service connection with a secret-based one at the settings level; do not create a real long-lived secret merely for the lesson.
- **Challenge:** Design the minimum protected-resource configuration for a deployment that needs one environment, one service connection, and one Key Vault secret, including branch control and approver separation. Answer: `solutions/15-protected-resources-solution.md`.
- **Common errors and fixes:** “Resource not authorized” is usually pipeline authorization or a check, not YAML syntax. A secret macro that expands empty may be out of scope, not linked, or intentionally withheld from a fork PR. Never fix it by echoing the value or widening access to all pipelines.
- **Checkpoint:** For each credential-like value in a sample pipeline, name its owner, scope, authorized pipelines/branches, rotation path, and the exact task that receives it.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Modules 03, 09, and 14.

### Module 16 — Deployment jobs, environments, strategies, and approvals

- **Objectives**
  - Define a deployment job targeting an Azure DevOps `environment`.
  - Compare `runOnce`, `rolling`, and `canary` deployment strategies and their supported target/resource contexts.
  - Configure an environment check/approval outside YAML and observe its effect on a run.
  - Control deployment artifact download behavior.
- **Concepts and deep dive:** Deployment job lifecycle, environment history/resources, strategy hooks, deployment-specific variables (`Deployment.*` and `Strategy.*` where available), server jobs with `ManualValidation@1` versus environment approvals/checks, approver permission boundaries, and `download: none`. Verify the manual-validation task version and supported job context when implementing. Clarify that sensitive approval/check configuration is managed by authorized project/environment administrators, not made safe by putting a condition in YAML.
- **Walkthrough files:** `modules/16-deployment-jobs-environments-and-approvals/README.md`, `azure-pipelines.yml`, `strategies.yml`.
- **Labs:** Deploy a harmless console output to a test environment using `runOnce`; add a manual approval check in project settings and observe the pending stage. Break the target environment name or use a normal job where a deployment job is intended; inspect the validation/target error and fix it.
- **Challenge:** Add a canary-shaped YAML example and document which environment/resource setup it requires; do not deploy to production. Answer: `solutions/16-deployment-solution.yml`.
- **Common errors and fixes:** An environment not found may need to be created or explicitly authorized. A stage waiting for approval is gated, not necessarily stuck; inspect checks/approver configuration. Strategy syntax and supported target types vary; validate against the current deployment-job docs.
- **Checkpoint:** Explain who approves, what resource is protected, which artifact is downloaded, and which strategy hook ran.
- **Estimate:** 2–3 hours.
- **Depends on:** Modules 04, 10, and 15. Module 14 is recommended so the deployed artifact and package provenance are already understood.

### Module 17 — Triggers, PR validation, and schedules

- **Objectives**
  - Configure CI triggers with branch, tag, and path filters, including `batch` behavior where supported.
  - Distinguish GitHub/Bitbucket YAML PR triggers from Azure Repos branch-policy build validation.
  - Configure scheduled triggers with branch selection and `always` behavior.
  - Use pipeline-resource and repository-resource triggers without creating trigger loops.
- **Concepts and deep dive:** Which YAML version is evaluated for CI, PR, scheduled, and resource triggers; `trigger: none`; `pr: none`; draft PRs; `autoCancel`; path-filter case sensitivity; comment triggers for GitHub; fork-PR secret and token boundaries; pipeline-resource branch/tag/stage filters; repository-resource triggers; manual resource version selection. Explain why a trigger is an authorization and cost decision, not merely convenience.
- **Walkthrough files:** `modules/17-triggers-pr-validation-and-schedules/README.md`, `ci-trigger.yml`, `pr-validation.yml`, `scheduled.yml`, `resource-trigger.yml`.
- **Labs:** Push a docs-only change and a source change against path filters; open or simulate a PR validation run; queue the scheduled pipeline manually and compare variables. Break a filter so no run queues, then diagnose from trigger settings rather than job logs. Test a pipeline-resource trigger with a branch filter and confirm the triggering alias/category variables.
- **Challenge:** Design triggers for a monorepo with a library, console app, docs, and nightly full test run, including fork-PR restrictions and cancellation of superseded PR runs. Answer: `solutions/17-triggers-solution.yml`.
- **Common errors and fixes:** No run at all usually means trigger, branch policy, path filter, or pipeline authorization—not a job failure. YAML `pr:` does not configure Azure Repos PR validation. A resource trigger that fires on every producer branch can create expensive or looping downstream runs; filter by branch, tag, or stage.
- **Checkpoint:** Given a push, PR update, schedule, and producer completion, predict whether a run queues, which YAML version is used, which secrets are available, and which run variables identify the cause.
- **Estimate:** 2–2.5 hours.
- **Depends on:** Modules 01, 09, 11, and 15.

### Module 18 — Debugging, security, and operations

- **Objectives**
  - Enable `System.Debug` for a targeted run and read task/agent logs systematically.
  - Diagnose whether a failure occurred in parsing, template expansion, scheduling, checkout, task execution, or artifact/feed access.
  - Protect secrets, access tokens, service connections, and build identities with least privilege.
  - Produce a useful troubleshooting report without exposing secret values.
- **Concepts and deep dive:** Azure DevOps “Download logs,” debug logging, expression/expanded-plan diagnosis, `System.AccessToken` explicit mapping via `env:`, secret variable groups, masking limitations, endpoint authorization, repository protection settings, and avoiding broad permissions. Discuss that debug logs can reveal more operational detail and should be handled accordingly.
- **Walkthrough files:** `modules/18-debugging-security-and-operations/README.md`, `azure-pipelines.yml`, `diagnostic-checklist.md`.
- **Labs:** Diagnose three seeded failures (compile-time expression, repository authorization, package-feed permission) using logs and settings. Break a secret mapping intentionally with a dummy value only; observe the missing environment variable without putting a real credential in YAML.
- **Challenge:** Write a redacted incident note with the failing pipeline phase, evidence, root cause, fix, and least-privilege permission change. Answer: `solutions/18-debugging-solution.md`.
- **Common errors and fixes:** A masked value in logs does not prove a secret is safe to print; never echo secrets. `System.AccessToken` must be explicitly made available to the task when needed and repository/job authorization must still allow the requested operation.
- **Checkpoint:** Diagnose a seeded run from evidence alone and show the fix without exposing a credential or granting unnecessary access.
- **Estimate:** 1.5–2 hours.
- **Depends on:** Modules 03, 09, 13, 15, 16, and 17.

## Capstone project

Build a realistic but harmless pipeline across the tutorial and companion repositories:

1. **Build and test:** Compile `Tutorial.Library` and `Tutorial.Console`; run tests in a stage with clearly named jobs and a test matrix where useful.
2. **Package:** Create a versioned NuGet package and publish it to the project- or organization-scoped tutorial feed using the configured producer identity.
3. **Pipeline artifact:** Publish the console output and test results using Pipeline Artifacts.
4. **Cross-pipeline/repository consumption:** Trigger or manually run the separate consumer pipeline; use a pipeline resource to fetch the selected producer artifact and authenticate to the feed to restore the package.
5. **Deploy:** Use a deployment job targeting a non-production environment; require an environment approval/check before the deployment proceeds. Demonstrate `runOnce`; document how rolling/canary would differ without making an unnecessary production deployment.
6. **Reuse and observability:** Use a template from `azure-pipelines-shared-templates`, output a non-secret value across a stage boundary, and include a short debug/troubleshooting record.
7. **Trigger and governance proof:** Show the CI/PR trigger behavior, protected-resource checks, branch control, and approval separation. A fork or untrusted branch must not receive deployment secrets.
8. **Failure injection:** Break one artifact name, one feed permission, and one condition in separate runs; diagnose each by phase and repair it without broadening permissions.
9. **Provenance record:** Record source commit, template ref, SDK version, package version, artifact name, producer run, consumer run, environment, approver, and verification date for volatile service behavior.

### Acceptance criteria

- A clean run shows the intended stage/job dependency graph, and independent build/test jobs can run concurrently when capacity permits.
- Tests run against the expected source revision; failures prevent package promotion/deployment unless a deliberately documented condition allows it.
- The package appears in the intended feed/view, and the consumer restores the intended version from a separate repo.
- The consumer downloads the artifact from the intended producer pipeline run and can locate it under the documented workspace path.
- The deployment job targets the configured environment and pauses for its approval/check; no production resource is required.
- Repository, feed, environment, and service-connection permissions are narrowly scoped to the pipeline identities that need them.
- No secret appears in the repository, artifact, or log; all task/environment mappings and output-variable references are documented.
- The README/runbook records setup, troubleshooting evidence, and the source pages/date used to verify volatile Azure DevOps limits and task versions.
- Test results and coverage are published even when a seeded test fails, and the failing run does not promote or deploy.
- Cache behavior is demonstrated on miss and hit, but deleting the cache does not break correctness.
- Trigger behavior is proven for at least one included path, one excluded path, and one PR or resource-trigger case appropriate to the source provider.
- The final evidence bundle contains no secret values and is sufficient for another engineer to reproduce the run topology.

## Reference appendices

Create these as `docs/reference/*.md` after the relevant modules:

1. **Variable cheat sheet (`variables.md`)** — category, example, scope, environment mapping, and availability table. Mark typical availability as follows, then verify each selected variable in the current documentation and a live run:

   | Value category | `${{ }}` template expression | `$(...)` macro | `$[ ]` runtime expression |
   |---|---|---|---|
   | Parameters | Yes, during template expansion | Not a variable macro | No; runtime expressions cannot access parameters |
   | Statically declared variables | Generally available after their declaration is processed | Available before a task runs | Available at runtime |
   | Predefined runtime/build variables | Many are not available during template expansion; check each variable’s documented availability | Commonly available at task runtime | Available where runtime expressions are supported |
   | Output variables | Not available to shape already-expanded templates | Available only after correct dependency mapping and producer completion | Commonly used in dependency/condition mappings |
   | Secrets and `System.AccessToken` | Do not treat as template-time values | Secret macros are masked, but secrets should be explicitly mapped to a task `env:`; token availability is opt-in/configuration-dependent | Do not use to bypass scope or secret rules |

   Include the Module 03 variable list and clearly label unsupported/variable-specific cases rather than implying every variable is available in every syntax.
2. **Expression syntax (`expressions.md`)** — `${{ }}` versus `$(var)` versus `$[ ]`, compile-time/runtime decision guide, common condition functions, and examples of `${{ if }}` / `${{ each }}`.
3. **Checkout paths (`checkout-paths.md`)** — single checkout, multiple default checkouts, custom `path`, and the observed values of `Pipeline.Workspace`, `Build.SourcesDirectory`, `Build.Repository.LocalPath`, and `System.DefaultWorkingDirectory`. Verify all rows against the current **Multi-repo checkout** page and a live run.
4. **Artifact comparison (`artifacts.md`)** — Pipeline Artifacts, legacy Build Artifacts, and Azure Artifacts feeds by use case, retention, access boundary, transfer behavior, and approximate size/performance considerations.
5. **Timeouts (`timeouts.md`)** — job/step/cancel settings and defaults/limits for Microsoft-hosted versus self-hosted and public versus private projects. Include the exact checked values, service context, verification date, and links to the current **Job timeouts** and **Configure and pay for parallel jobs** pages.
6. **Permissions and troubleshooting (`permissions-and-troubleshooting.md`)** — repository job-authorization settings, build service identity naming/scope, feed roles, service connections, environment approvals, and diagnostic paths for `TF401019`, repository-not-found, 401, and 403.
7. **Triggers (`triggers.md`)** — CI, PR, schedule, pipeline-resource, and repository-resource triggers by source provider, including which YAML version is evaluated and which secrets are available.
8. **Protected resources (`protected-resources.md`)** — environments, service connections, repositories, variable groups, secure files, and agent pools; permission roles, check categories, execution order, and branch/required-template controls.
9. **Version register (`version-register.md`)** — SDK, hosted images, task majors, retirement dates, and the date each volatile claim was last verified against Microsoft Learn or a live run.

## Azure DevOps setup checklist

Complete in this order; record organization/project names in a private local note, not in committed sample YAML.

1. Create or select an Azure DevOps organization and a private tutorial project. Link billing to a valid Azure subscription if the Microsoft-hosted free tier must be enabled, then confirm the parallel-job grant and runtime limits. Do not design around a public project.
2. Use the GitHub tutorial repo and the two companion GitHub repos: shared templates and feed consumer. Install the Azure Pipelines GitHub App with access only to those repositories. Create disposable Azure Repos fixtures only for project-identity lessons.
3. Protect the canonical branches in GitHub, require review for pipeline/template changes, and authorize only the required Azure Pipelines pipelines. Use a GitHub service connection only where a checkout/resource scenario requires it; prefer the GitHub App for CI.
4. Create an Azure Artifacts feed. Choose project-scoped or organization-scoped based on the lab goal; configure upstream sources and views only where needed. Seed `Tutorial.Library` `0.1.0` before Module 13.
5. Grant the tutorial producer build service identity the required package-publishing role. Grant the consumer identity Feed Reader on the feed, including cross-project access if applicable.
6. Configure repository authorization: review **Limit job authorization scope to current project** and **Protect access to repositories in YAML pipelines**; explicitly authorize each pipeline to access the companion repository/resource.
7. Create a variable group only for non-public settings needed by examples. Add any real secrets through the Azure DevOps UI, restrict group/pipeline authorization, and never commit secret values.
8. Create a non-production Azure DevOps environment. Add an approval/check with a separate approver identity; verify learners cannot self-approve if the exercise is intended to teach separation of duties.
9. Select the hosted image or create an isolated self-hosted agent only if needed. Confirm tool availability and concurrency; do not put personal credentials on a shared lab agent.
10. Create pipelines from the module YAML paths, grant access explicitly, and run the first-run smoke test before progressing.
11. Verify task major versions, hosted-image support, timeout defaults/limits, repository triggers, and artifact behavior against current Microsoft Learn pages before running the corresponding modules.
12. Record every created Azure DevOps resource in the lab inventory described by `SPEC.md`, including owner, purpose, authorized pipelines, and teardown action. Run teardown or explicitly retain the lab with a cost/retention note.

## Implementation roadmap

Implementation proceeds in vertical slices. A slice is not done because files exist; it is done when the static checks pass, the YAML previews or validates, the intended run succeeds, the deliberate failure fails for the intended reason, and the module checkpoint can be demonstrated.

1. **Foundation:** Root README, `SPEC.md`, `course.yaml`, setup/teardown inventory, sample .NET 10 library/console/tests, local build/test, and Module 00.
2. **Mechanics I:** Modules 01–04 (YAML, expressions, variables, graph) with broken variants, solutions, and variable/expression appendices.
3. **Mechanics II:** Modules 05–08 (templates, agents, conditions/timeouts, checkout) plus the shared-templates companion repo at a pinned ref.
4. **Boundaries I:** Modules 09–12 (cross-repo, artifacts, pipeline resources, tests/coverage/cache) with path and artifact evidence captured from live runs.
5. **Boundaries II:** Create/seed the feed; implement Modules 13–14 and the feed-consumer companion repo.
6. **Governance and delivery:** Modules 15–17 (protected resources/secrets, deployment/approvals, triggers) with dummy secrets and a non-production environment only.
7. **Operations and capstone:** Module 18, reference appendices, capstone, full clean-lab rehearsal, and documentation/version-register verification.

At each step, keep examples minimal, label intentionally failing pipelines, avoid credentials in source, and record Azure DevOps settings that cannot be represented in YAML. Pull requests should be small enough to review by module or by shared infrastructure change; a PR that changes a template contract must update its consumers and verification evidence in the same change.

## Summary, decisions, and remaining choices

The planned sequence has **19 modules**: first run; YAML anatomy; expressions; variables; stages/jobs/steps; templates and parameters; agents/workspaces/strategies; conditions/timeouts; checkout paths; cross-repo checkout/permissions; Pipeline Artifacts; pipeline resources/artifact choices; tests/coverage/cache; feed consumption; package publishing; service connections/library/secrets; deployment jobs/approvals; triggers/PR validation/schedules; and debugging/security/operations.

### Decisions adopted for implementation

- **Platform:** Azure DevOps Services is the core target. Azure DevOps Server compatibility is an optional appendix, not a promise made by every lab.
- **Source of truth:** GitHub hosts the canonical tutorial and companion repositories. Azure DevOps is the execution/control plane. Azure Repos fixtures are disposable and used only where their identity model is the lesson.
- **Sample stack:** .NET 10 LTS library, console app, tests, and NuGet package. Other ecosystems may be compared in appendices, but the runnable path stays single-stack so pipeline behavior remains the subject.
- **Feed bootstrap:** Setup seeds `Tutorial.Library` `0.1.0`; consumption is taught before publishing.
- **Security posture:** Dummy secrets only, least-privilege protected resources, branch control, workload identity federation where supported, and no full-environment dumps.
- **Deployment target:** A non-production Azure DevOps environment. Rolling and canary are taught only with their supported resource types; no production deployment is required.
- **Cost posture:** Private project, free-tier limits verified in the learner’s organization, short timeout labs, explicit teardown, and no dependence on public-project parallelism.

### Remaining choices that do not block implementation

1. Whether to add an Azure DevOps Server compatibility appendix after the Services course is complete.
2. Whether to add Node/npm, Python/PyPI, or Maven comparison labs after the .NET/NuGet path is proven.
3. Whether the learner’s organization permits environment approvals with a separate approver, or whether that checkpoint must be simulated with two test identities.
4. Whether to publish the companion repositories under the same GitHub owner or a course organization if the tutorial becomes a public multi-author project.

## Microsoft Learn documentation to verify

Use the current Azure DevOps view of these pages when implementing and record the verification date in the affected module:

- [Azure Pipelines YAML schema](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/?view=azure-pipelines)
- [Expressions](https://learn.microsoft.com/azure/devops/pipelines/process/expressions?view=azure-devops)
- [Variables](https://learn.microsoft.com/azure/devops/pipelines/process/variables?view=azure-devops)
- [Pipeline runs and processing order](https://learn.microsoft.com/azure/devops/pipelines/process/runs?view=azure-devops)
- [Stages](https://learn.microsoft.com/azure/devops/pipelines/process/stages?view=azure-devops)
- [Jobs and phases](https://learn.microsoft.com/azure/devops/pipelines/process/phases?view=azure-devops)
- [Deployment jobs](https://learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs?view=azure-devops)
- [Multi-repo checkout](https://learn.microsoft.com/azure/devops/pipelines/repos/multi-repo-checkout?view=azure-devops)
- [Job timeouts](https://learn.microsoft.com/azure/devops/pipelines/process/phases?view=azure-devops#timeouts)
- [Configure and pay for parallel jobs](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs?view=azure-devops)
- [Pipeline artifacts](https://learn.microsoft.com/azure/devops/pipelines/artifacts/pipeline-artifacts?view=azure-devops)
- [Pipeline resources](https://learn.microsoft.com/azure/devops/pipelines/process/resources?view=azure-devops)
- [Azure Artifacts documentation](https://learn.microsoft.com/azure/devops/artifacts/?view=azure-devops)
- [Secure access to repositories](https://learn.microsoft.com/azure/devops/pipelines/security/secure-access-to-repos?view=azure-devops)
- [Approvals and checks](https://learn.microsoft.com/azure/devops/pipelines/process/approvals?view=azure-devops)
- [Configure and pay for parallel jobs](https://learn.microsoft.com/en-us/azure/devops/pipelines/licensing/concurrent-jobs?view=azure-devops)
- [Azure Pipelines task reference](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/?view=azure-pipelines)
- [Azure Pipelines task retirement announcement](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/task-retirement)
- [Build, test, and deploy .NET Core projects](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/dotnet-core?view=azure-devops)
- [Cache NuGet packages](https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/caching-nuget?view=azure-devops)
- [Azure Artifacts feed permissions](https://learn.microsoft.com/en-us/azure/devops/artifacts/feeds/feed-permissions?view=azure-devops)
- [Retention policies](https://learn.microsoft.com/en-us/azure/devops/pipelines/policies/retention?view=azure-devops)
