# Spec: Azure DevOps YAML Pipelines Tutorial

> **Status:** architecture and implementation design, audited 2026-12-03.  
> **Companion document:** [`LEARNING_PLAN.md`](LEARNING_PLAN.md) defines the curriculum and module order. This specification defines the course architecture, lab topology, file formats, security model, verification harness, and implementation gates.  
> **Implementation state:** the repository contains the learning plan and this specification. Modules, sample code, companion repositories, and Azure DevOps lab resources are implemented only when their phase gates in §15 pass.

## 1. Why this exists

Azure Pipelines YAML looks declarative, but its behavior is governed by several different systems at once: template expansion, resource authorization, scheduling, agent workspace layout, identity scope, artifact retention, package-feed permissions, approvals, and trigger evaluation. A learner can copy a working pipeline without understanding which of those systems made it work. The failure modes are therefore confusing: a variable is empty because it was read too early, a checkout path changes because a second repository was added, a feed restore fails because the pipeline identity is not the learner, or a stage waits because a resource owner configured a check outside YAML.

This course teaches those mechanics by prediction and controlled failure. Each module asks the learner to predict the expanded plan, identity, path, or result; run the smallest pipeline that exposes the behavior; break one assumption; diagnose the failing phase from evidence; repair it with the least-privilege change; and repeat the distinction later as a drill.

The course is not a task catalog. Tasks are used only where they make a pipeline boundary observable.

## 2. Goals and anti-goals

### 2.1 Goals

The finished course must enable a learner to:

1. Design and explain a multi-stage YAML pipeline with explicit dependencies, conditions, parameters, templates, and timeouts.
2. Choose correctly among template expressions, macro substitution, and runtime expressions.
3. Trace variables and output variables across steps, jobs, stages, and deployment jobs without exposing secrets.
4. Select hosted, self-hosted, container, server, and deployment-job execution contexts for a stated requirement.
5. Predict checkout and workspace paths in single-repo and multi-repo jobs.
6. Use pipeline artifacts, pipeline resources, caches, and Azure Artifacts feeds for their intended purposes.
7. Publish and consume a versioned NuGet package across repository and project boundaries with least-privilege identities.
8. Protect environments, service connections, variable groups, secure files, agent pools, and repositories with permissions, approvals, and checks.
9. Configure CI, pull-request, scheduled, pipeline-resource, and repository-resource triggers appropriate to the source provider.
10. Diagnose a failed or gated run by phase and produce a redacted, evidence-based incident note.

### 2.2 Anti-goals

The course must not:

- Require a production deployment, production data, or a real long-lived secret.
- Depend on public-project parallelism or an unenabled free tier.
- Teach retiring or removed task versions as defaults.
- Use exam dumps, copied practice-test content, or undocumented service behavior as course truth.
- Hide Azure DevOps settings that cannot be represented in YAML; those settings are part of the lesson and must be inventoried.
- Turn the sample application into the subject. The application exists to create build, test, package, artifact, and deployment boundaries.
- Promise Azure DevOps Server compatibility for labs that have only been verified on Azure DevOps Services.
- Treat a green run as proof of understanding without a prediction, a deliberate failure, and a checkpoint.

## 3. Audience, prerequisites, and paths

### 3.1 Audience

The primary learner is an experienced software or DevOps engineer who is comfortable with Git, CI/CD concepts, and Bash or PowerShell, but who has not yet built a mental model of Azure Pipelines YAML evaluation, identities, workspaces, artifacts, feeds, and protected resources.

The course may be used by a self-directed learner, a mentor-led learner, or an instructor. Solutions are teaching aids in the same repository, not security-protected answers.

### 3.2 Prerequisites

The learner needs:

- A GitHub account with access to the tutorial and companion repositories.
- An Azure DevOps Services organization and private project, or an administrator who can create the lab resources.
- Permission to create or authorize pipelines, feeds, environments, variable groups, secure files, and service connections, or an administrator who can perform those steps.
- A Microsoft-hosted parallel job or an isolated self-hosted agent. If the Microsoft-hosted free tier is used, billing must be linked to a valid Azure subscription and the free tier enabled; the course must verify the grant rather than assume it.
- Git, a terminal, and the .NET 10 SDK for local sample work.

### 3.3 Paths

- **Full path:** Modules 00–18 plus capstone, approximately 41–54 hours.
- **Focused path:** approximately 30–38 hours by skipping optional package-manager comparisons, rolling/canary construction, and some fault-injection drills. The focused path must still cover evaluation order, variables, templates, checkout paths, artifacts, feeds, protected resources, triggers, and debugging.
- **Reference path:** a learner with a specific failure may enter at the relevant module, but must satisfy its listed prerequisites or complete the diagnostic checkpoint first.

## 4. Architecture overview

The course has four planes. Keeping them separate is the central architectural decision.

```text
SOURCE PLANE (GitHub, canonical)
  azure-devops-pipelines-tutorial
  azure-pipelines-shared-templates
  azure-pipelines-feed-consumer
            |
            | GitHub App / repository resources / template refs
            v
CONTROL PLANE (Azure DevOps Services)
  pipelines, feeds, environments, service connections,
  variable groups, secure files, approvals, checks, retention
            |
            | authorized stage/job execution
            v
EXECUTION PLANE (agents)
  Microsoft-hosted, self-hosted, container, server,
  and deployment-job lifecycle contexts
            |
            | logs, test results, artifacts, packages, deployment history
            v
EVIDENCE PLANE
  run links, expanded YAML, redacted logs, inventory,
  verification records, capstone provenance
```

### 4.1 Source plane

GitHub is the canonical source host for course content. The tutorial repository owns the learning plan, specification, modules, sample application, solutions, reference docs, and verification tools. Companion repositories own shared templates and the feed-consumer application.

Azure Repos may be used for disposable fixtures where project-scoped build-service identity behavior is the lesson. Those fixtures are imported or generated by setup, recorded in the lab inventory, and deleted by teardown. They are never a second source of truth.

### 4.2 Control plane

Azure DevOps Services owns runtime configuration that YAML cannot fully represent: pipeline registration, feed permissions, environment approvals, service-connection authorization, variable-group access, secure files, agent-pool permissions, repository protection settings, and retention.

Every control-plane resource created for the course must appear in the lab inventory with owner, purpose, authorized pipelines, and teardown action. A module that depends on a UI setting must name the setting, the identity that owns it, and the evidence that it is configured correctly.

### 4.3 Execution plane

Jobs execute on Microsoft-hosted agents by default. Self-hosted agents are optional and must be isolated from personal credentials. Container jobs, server jobs, and deployment jobs are taught as distinct execution contexts, not as interchangeable job syntax.

### 4.4 Evidence plane

Each implemented module produces evidence: the pipeline definition used, the run result, the deliberate failure, the diagnosis, and the repair. Evidence must be redacted. Secret values, access tokens, private URLs with embedded credentials, and full environment dumps must never be committed.

## 5. Lab topology

### 5.1 Repositories

| Repository | Role | Canonical host | Notes |
|---|---|---|---|
| `azure-devops-pipelines-tutorial` | Course, sample app, producer pipelines, solutions | GitHub | This repository. |
| `azure-pipelines-shared-templates` | Step/job/stage templates and an `extends` template | GitHub | Consumed at pinned tags or commit refs. |
| `azure-pipelines-feed-consumer` | Minimal consumer app and pipeline | GitHub | Restores the sample package from the feed; does not use a project reference. |
| Optional Azure Repos fixtures | Project-identity and cross-project lessons | Azure Repos | Disposable; generated/imported by setup. |

Canonical branches must be protected. Pipeline and template changes require review. The Azure Pipelines GitHub App should be installed only on the course repositories. A GitHub service connection is used only where a checkout or resource scenario requires it.

### 5.2 Azure DevOps project resources

The default lab uses one private Azure DevOps project. A second project is optional for cross-project feed and pipeline-resource lessons; if used, it is part of the inventory and teardown plan.

Required resource classes:

- Pipelines registered from module YAML paths, named by module and purpose.
- One Azure Artifacts feed, seeded with `Tutorial.Library` `0.1.0` before the feed-consumption module.
- One non-production environment with an approval/check and, where possible, approver separation.
- Variable groups containing dummy values only.
- Secure files containing dummy content only.
- Service connections scoped to the smallest resource and authorized only to named pipelines/branches.
- Agent pool access limited to the pipelines that need it.

### 5.3 Naming

Course resources use the prefix `ado-tutorial-` unless Azure DevOps imposes a different naming rule.

Examples:

- Pipeline: `ado-tutorial-m10-pipeline-artifacts`
- Feed: `ado-tutorial-feed`
- Environment: `ado-tutorial-nonprod`
- Variable group: `ado-tutorial-dummy-secrets`
- Service connection: `ado-tutorial-nonprod-wif`

Names are identifiers, not documentation. The inventory records purpose and ownership.

### 5.4 Identities

Every module that crosses a boundary must name the acting identity.

| Identity | Typical use | Course rule |
|---|---|---|
| Learner | Creates resources, queues runs, reviews evidence | Must not be silently substituted for the pipeline identity in permission lessons. |
| Project build service | Runs jobs and accesses project resources | Grant only the feed/repository/resource role required by the module. |
| Project collection build service | Organization-scoped access where applicable | Avoid broad grants; document when it is the effective identity. |
| GitHub App installation | GitHub CI and repository access | Install only on course repositories. |
| Service connection identity | Azure or external resource access | Prefer workload identity federation; scope to one resource group or equivalent. |
| Approver | Environment/resource checks | Separate from the pipeline author where the lab permits. |

### 5.5 Lab inventory and state

Setup writes a local, uncommitted state file such as `.lab/state.json`. It records resource names, IDs where available, project, feed, environment, service connections, authorized pipelines, template refs, seed package version, and teardown actions. The state file must not contain secret values.

A redacted inventory template is committed; a filled inventory with organization-specific identifiers is not committed unless the learner explicitly chooses to publish it.

## 6. Curriculum architecture

### 6.1 Tracks

| Track | Modules | Boundary taught |
|---|---:|---|
| Mechanics | 00–08 | YAML expansion, variables, graph, templates, agents, conditions, checkout paths |
| Reuse and data boundaries | 09–14 | Repositories, artifacts, pipeline resources, tests/cache, package feeds |
| Delivery and governance | 15–18 | Protected resources, deployment, triggers, debugging, security, operations |

Module numbering is the recommended order. Prerequisites in `course.yaml` are authoritative for implementation and validation; prose dependencies in `LEARNING_PLAN.md` must match them.

### 6.2 Module contract

Every module must contain:

1. **Prediction:** a question the learner answers before the first run.
2. **Objectives:** observable capabilities, not topics covered.
3. **Concepts:** the minimum theory needed to predict behavior.
4. **Walkthrough:** the smallest runnable pipeline that exposes the concept.
5. **Deliberate failure:** one controlled break with the expected failing phase.
6. **Diagnosis:** log/settings evidence that identifies the phase.
7. **Repair:** the least-privilege or least-surprise fix.
8. **Challenge:** a variation that cannot be completed by copying the walkthrough unchanged.
9. **Checkpoint:** a demonstration, not merely an explanation.
10. **Drill:** a short repeatable exercise for later retrieval practice.
11. **Common errors:** symptom, likely phase, evidence, and fix.
12. **References:** official Microsoft Learn pages and the date volatile claims were verified.

A module is not complete when its README exists. It is complete when its walkthrough succeeds, its deliberate failure fails for the intended reason, its solution passes the same checks, and its checkpoint can be demonstrated from a clean lab state.

### 6.3 Assessment model

Assessment has four layers:

- **Diagnostic:** before Module 00, identify whether the learner already understands evaluation order, identities, and workspace paths.
- **Module checkpoint:** demonstrated prediction and repair for each module.
- **Fault injection:** seeded failures in expression timing, authorization, artifact naming, feed permission, trigger filtering, and approval gating.
- **Capstone rubric:** evidence-based scoring for graph design, provenance, least privilege, trigger behavior, test/coverage publication, cache correctness, deployment gating, and incident diagnosis.

A green pipeline with no prediction or failure diagnosis does not pass a checkpoint.

## 7. Repository layout

The target layout is:

```text
.
├── README.md
├── LEARNING_PLAN.md
├── SPEC.md
├── course.yaml
├── global.json
├── docs/
│   ├── setup.md
│   ├── lab-topology.md
│   ├── troubleshooting.md
│   └── reference/
├── modules/
│   ├── 00-first-run/
│   ├── 01-yaml-and-pipeline-anatomy/
│   ├── ...
│   └── 18-debugging-security-and-operations/
├── src/
│   ├── Tutorial.Library/
│   └── Tutorial.Console/
├── tests/
│   ├── Tutorial.Library.Tests/
│   └── course/
├── scripts/
│   ├── dump-env-allowlist.sh
│   ├── dump-env-allowlist.ps1
│   ├── setup-lab.ps1
│   ├── verify-course.ps1
│   └── teardown-lab.ps1
├── tools/
│   └── course-checks/
├── templates/
│   └── shared/
├── capstone/
└── solutions/
```

Local templates under `templates/shared/` are teaching examples. The reusable cross-repository templates live in `azure-pipelines-shared-templates` and are consumed at pinned refs.

## 8. File formats

### 8.1 `course.yaml`

`course.yaml` is the machine-readable course manifest. It is the source used by validation tools to check module order, prerequisites, required files, and verification coverage.

Required top-level fields:

```yaml
course:
  id: azure-devops-yaml-pipelines
  title: Azure DevOps YAML Pipelines
  platform: azure-devops-services
  sample_stack: dotnet-10
modules:
  - id: m00
    number: 0
    slug: 00-first-run
    title: First run and safe lab setup
    track: mechanics
    prerequisites: []
    estimate_hours: [1.0, 1.5]
    files:
      readme: modules/00-first-run/README.md
      pipelines:
        - modules/00-first-run/azure-pipelines.yml
      solutions:
        - solutions/00-first-run-solution.yml
    verification:
      static: true
      preview: true
      smoke: true
      expected_failure: true
    docs_verified: 2026-12-03
```

Rules:

- Module IDs and slugs are stable once published; renumbering after implementation requires a migration note.
- Every module lists prerequisites explicitly.
- Every pipeline file is classified as walkthrough, challenge, broken variant, solution, or capstone.
- Broken variants must declare their expected failing phase.
- `docs_verified` records the last date volatile service claims were checked; it does not imply the whole module was rerun unless the verification record says so.

### 8.2 Module README

Each module README uses this order:

```markdown
# Module NN — Title

## Predict first
## Objectives
## Concepts
## Walkthrough
## Break it
## Diagnose and repair
## Challenge
## Checkpoint
## Drill
## Common errors
## References
```

The README must state required Azure DevOps settings that are not in YAML, the acting identity, and the evidence the learner should capture.

### 8.3 Pipeline YAML conventions

- Walkthrough pipelines use explicit `trigger: none` unless the module teaches triggers.
- Broken variants use `trigger: none` and `pr: none` where supported, are named `broken-*.yml`, and must not be registered as automatically triggered pipelines.
- Stage, job, and step names are stable identifiers; display names may be descriptive.
- Pools are explicit in labs where pool selection is part of the lesson or where inheritance could surprise the learner.
- Timeouts are explicit in long-running or deployment examples.
- Secrets are mapped through task `env:` only to the task that needs them.
- Untrusted values such as branch names and PR titles are passed through environment variables, not interpolated directly into shell scripts.
- Template refs are pinned to tags or commits for cross-repository reuse.
- Task majors must be supported at implementation time and recorded in the version register.

### 8.4 Solutions

Solutions live under `solutions/` and must pass the same static and smoke checks as walkthroughs. A solution may explain the answer, but it must not contain secret values or require broader permissions than the module teaches.

### 8.5 Evidence records

A verification or capstone evidence record contains:

- Date and learner/author identity.
- Source commit and template ref.
- Pipeline name and run identifier or link.
- Producer and consumer run identifiers where applicable.
- Artifact name, package name/version, feed/view, and environment.
- Expected result, observed result, failing phase for deliberate failures, and repair.
- Documentation pages and verification date for volatile claims.
- Redaction statement confirming no secret values are included.

## 9. Sample application design

The sample is a tiny .NET 10 LTS system:

- `Tutorial.Library`: a small greeting/formatting API, packed as a NuGet package.
- `Tutorial.Console`: references the library and prints a deterministic result.
- `Tutorial.Library.Tests`: unit tests with no external service dependency.

Requirements:

- Pin the exact SDK feature band in `global.json`.
- Commit `packages.lock.json` files and use locked restore where the lesson requires reproducibility.
- Enable deterministic builds.
- Keep package versioning explicit. Setup seeds `0.1.0`; later publishing lessons create new immutable versions.
- The sample must build and test locally and in Azure Pipelines from a clean checkout.
- The consumer repository must restore the library from the feed, not from a project reference.

## 10. Pipeline design rules

### 10.1 YAML and expressions

- Teach Azure Pipelines YAML as a schema-constrained subset of YAML: anchors, complex keys, and sets are unsupported; `stage`, `job`, `task`, or a task shortcut must be the first key in its mapping where required.
- Template expressions shape the plan before runtime. Macro substitution happens before a task runs. Runtime expressions are used where the schema supports them, especially variables and conditions.
- Parameters are typed, immutable after queueing, and available during template parsing. They are not secret storage.
- Runtime expressions can access more runtime variables than template expressions, but cannot access parameters.

### 10.2 Variables and outputs

- Variable scope and precedence must be explicit in examples.
- Secret variables and `System.AccessToken` are mapped explicitly to task `env:` only when needed.
- Output variables require a named producer step and the correct dependency syntax for same-job, cross-job, cross-stage, matrix, or deployment-job use.
- Environment inspection uses an allowlist. Full environment dumps are prohibited in committed evidence and discouraged in logs.
- Queue-time variable creation should be limited by organization/project settings where the lab permits.

### 10.3 Templates

- Include templates insert reusable content. `extends` templates define the outer pipeline structure and allowed customization points.
- Cross-repository templates are consumed at pinned refs.
- Required-template checks are taught as a protected-resource control, not as a YAML comment or convention.
- Template parameters are compile-time values; a task-generated value cannot control `${{ if }}` in the already-expanded plan.

### 10.4 Agents and workspaces

- Hosted images, self-hosted pools, container jobs, server jobs, and deployment jobs are distinct execution contexts.
- Workspace lessons must distinguish `Pipeline.Workspace`, `Agent.BuildDirectory`, `Build.SourcesDirectory`, `Build.Repository.LocalPath`, and `System.DefaultWorkingDirectory`.
- Files persist across jobs only through an explicit mechanism such as artifacts, packages, cache, or external storage. A job workspace is not a transport mechanism.

### 10.5 Artifacts, cache, and feeds

- Pipeline artifacts move required files within or across pipeline runs.
- Cache reuses non-required files across runs to save time. Deleting the cache must not break correctness.
- Azure Artifacts feeds distribute versioned packages with feed roles, views, upstream sources, and immutable versions.
- Legacy Build Artifacts are taught for comparison and migration awareness, not as the default for new YAML pipelines.
- Retention is project-level policy plus leases where applicable; package retention is separate from run retention.

### 10.6 Triggers

- CI, PR, scheduled, pipeline-resource, and repository-resource triggers are separate mechanisms.
- YAML `pr:` triggers apply to GitHub and Bitbucket Cloud; Azure Repos PR validation is configured through branch policies.
- Trigger design must state branch/tag/path filters, draft behavior, auto-cancel behavior, fork secret boundaries, and which YAML version is evaluated.
- Resource triggers must be filtered to avoid expensive or looping downstream runs.

### 10.7 Deployment

- Deployment jobs target environments and use lifecycle hooks. Artifact download is auto-injected only in the `deploy` hook unless disabled or specified otherwise.
- `runOnce` is the default teaching strategy. Rolling is taught with VM resources. Canary is taught with Kubernetes resources.
- Approvals and checks are resource-owner controls outside YAML. A YAML condition is not an approval.
- No module requires a production deployment.

## 11. Security architecture

### 11.1 Threat model

The course explicitly teaches these threats:

- A fork PR or untrusted branch obtaining secrets, tokens, or service-connection access.
- Script injection through branch names, PR titles, work-item fields, or other untrusted values.
- A pipeline author widening access by editing YAML when the control should belong to a resource owner.
- A template change silently altering many pipelines because refs are unpinned.
- A cache or artifact becoming an unreviewed code-delivery path.
- A feed role or repository permission broader than the job requires.
- Secret leakage through logs, artifacts, test attachments, or full environment dumps.
- Queue-time variables overriding intended pipeline behavior.

### 11.2 Protected resources

Protected resources include repositories, environments, service connections, agent pools, secure files, and secret variables in variable groups. For each protected resource, the lab inventory records:

- Owner.
- Authorized pipelines.
- Authorized branches where branch control is used.
- Approvals/checks and their order.
- Whether a required template is enforced.
- Teardown or retention action.

Approvals and checks are configured by resource owners outside YAML. Static checks such as branch control, required template, and evaluate artifact run before pre-check approvals; dynamic checks and post-check approvals follow; exclusive lock is last in the documented category order. Module material must verify the current order before teaching it as fact.

### 11.3 Secrets and identity

- Use dummy secrets only.
- Prefer workload identity federation over long-lived service-principal secrets for Azure Resource Manager service connections.
- Scope service connections to the smallest resource possible and authorize only named pipelines/branches.
- Map secrets only to the task that needs them.
- Do not pass secrets through output variables, artifacts, test results, or logs.
- Masking is a last line of defense, not permission to print a secret.
- Limit queue-time variables and enable shell-argument validation where the organization settings permit.

### 11.4 Repository and template security

- Protect canonical branches and require review for pipeline/template changes.
- Install the Azure Pipelines GitHub App only on course repositories.
- Pin cross-repository template refs.
- Use `extends` templates and required-template checks where the lesson is governance, not merely reuse.
- Broken variants must not be automatically triggered or registered as default pipelines.

## 12. Setup, teardown, cost, and retention

### 12.1 Setup

Setup must be idempotent where the Azure DevOps APIs permit. Running setup twice must not create duplicate feeds, environments, variable groups, or service connections without reporting the conflict.

Setup responsibilities:

1. Verify organization, project, billing/free-tier state, and parallel-job grant.
2. Verify GitHub App access to the three canonical repositories.
3. Create or verify the feed and seed `Tutorial.Library` `0.1.0`.
4. Create or verify the non-production environment and approval/check.
5. Create dummy variable groups and secure files.
6. Create least-privilege service connections where the module requires them.
7. Register pipelines from module YAML paths with explicit names.
8. Authorize only the pipelines that need each protected resource.
9. Write the local lab inventory/state file without secret values.
10. Run the Module 00 smoke pipeline.

Where setup cannot be automated safely, the setup guide gives the exact UI steps, required role, and evidence to capture. Manual steps are not hidden inside a script that pretends to have completed them.

### 12.2 Teardown

Teardown deletes or disables course-created pipelines, feed packages where permitted, environments, variable groups, secure files, service connections, Azure Repos fixtures, and local state. It must not delete the Azure DevOps organization or project by default. Destructive actions require an explicit confirmation naming the project and resource prefix.

Package versions are immutable and may not be reusable even after deletion. Teardown documentation must state which package versions remain consumed.

### 12.3 Cost controls

- Use a private project and verify the parallel-job grant before labs.
- Keep timeout experiments short and labelled.
- Bound matrix and parallel jobs.
- Avoid macOS or large hosted images unless the lesson requires them.
- Record whether the lab is retained after the course and who owns ongoing cost/retention.

### 12.4 Retention

Run, artifact, symbol, attachment, PR-run, and test retention are project-level policies. The course must not teach per-pipeline retention rules as current behavior. Retention leases may be used to preserve capstone evidence where appropriate. Package-feed retention is separate from pipeline-run retention.

## 13. Verification harness

Verification has five layers. A change must pass the layers appropriate to its scope; skipping a layer requires a written reason in the pull request or verification record.

### 13.1 Static checks

Static checks run locally and in GitHub Actions for course-content changes. They verify:

- `course.yaml` schema, module order, prerequisites, and required files.
- Markdown links and heading anchors.
- YAML parseability and Azure Pipelines schema constraints that can be checked offline.
- Broken variants carry non-triggering settings and expected-failure metadata.
- No secret-like values, access tokens, or full environment dumps are committed.
- Task majors are not known-retiring or removed.
- Solutions exist for every challenge and reference the correct module.
- Sample code builds and tests locally.

Static YAML parsing is necessary but not sufficient: Azure Pipelines template expansion and resource authorization require service-side preview or a run.

### 13.2 Preview checks

Where an Azure DevOps pipeline exists, use the pipeline preview capability to obtain the fully parsed YAML after template expansion without creating a run. Preview checks verify template inclusion, parameter substitution, conditional inclusion, and expanded job/stage structure.

Preview does not prove queue permission, protected-resource authorization, agent availability, checkout permission, feed permission, or approval behavior. Those require smoke or expected-failure runs.

### 13.3 Smoke runs

Each walkthrough pipeline has a smoke run in the lab project. The smoke record captures run link/ID, source commit, template ref, result, and the checkpoint evidence. Smoke runs use dummy secrets and non-production resources only.

### 13.4 Expected-failure runs

Each deliberate failure must fail or gate for the intended reason. The verification record names the expected phase:

- Parse/schema
- Template expansion
- Resource authorization
- Scheduling/agent allocation
- Checkout
- Task execution
- Artifact/feed access
- Approval/check
- Deployment

A broken variant that fails earlier than intended is a course defect, not a successful lesson.

### 13.5 Evidence and regression

When Azure DevOps behavior, task versions, hosted images, limits, or documentation change, the affected module verification record and version register are updated. A documentation-only change does not require rerunning every module, but a claim about service behavior requires either a current official source or a live run.

## 14. Toolchain and version policy

- Sample stack: .NET 10 LTS, exact SDK feature band pinned in `global.json`.
- Restore: committed `packages.lock.json` files; locked restore where reproducibility is the lesson.
- Tasks: supported majors only. Record task name, major, purpose, retirement status, and verification date in `docs/reference/version-register.md`.
- Hosted images: use explicit labels in labs where image identity matters; record label verification date. Avoid teaching a floating label as a permanent environment.
- Templates: pinned tags or commits for cross-repository consumption.
- Documentation: official Microsoft Learn pages are authoritative for service behavior. Blog posts and community examples may motivate a lab but do not establish a claim.
- Volatile claims: free-tier limits, timeout caps, public-project policy, task retirement, image availability, and feed behavior must carry a verification date.

As of the 2026-12-03 audit, legacy task versions retired on 2026-11-24 are scheduled for removal on 2027-03-15 in Azure DevOps Services. The course must use supported replacements such as current `DotNetCoreCLI@2`, `UseDotNet@2`, `Cache@2`, `PublishTestResults@2`, `PublishCodeCoverageResults@2`, `DownloadPipelineArtifact@2`, and `NuGetAuthenticate@1` where those tasks fit the lesson. Final task selection is verified at implementation time.

## 15. Authoring workflow and implementation phases

### 15.1 Change rules

- Work on a feature branch and open a pull request; do not push course changes directly to `main`.
- Keep pull requests scoped to one module, one shared-infrastructure change, or one documented audit correction.
- A template-contract change updates consumers and verification evidence in the same pull request.
- A module pull request updates `course.yaml`, module README, pipeline YAML, solution, reference docs, and verification record together.
- Do not commit organization-specific identifiers, secret values, filled lab inventories, or unredacted logs.
- Record decisions in this specification or the learning plan; do not leave architecture only in chat or pull-request comments.

### 15.2 Phases and gates

| Phase | Deliverable | Gate |
|---|---|---|
| 0. Design | `LEARNING_PLAN.md`, `SPEC.md`, README status | Audit corrections adopted; decisions recorded; no module claimed implemented. |
| 1. Foundation | `course.yaml`, setup/teardown inventory, sample app, Module 00 | Local build/test passes; static checks pass; Module 00 smoke run succeeds; teardown inventory complete. |
| 2. Mechanics I | Modules 01–04 and variable/expression references | Walkthroughs preview/smoke pass; deliberate failures fail in intended phase; solutions pass. |
| 3. Mechanics II | Modules 05–08 and shared-templates repo | Template refs pinned; checkout-path evidence captured; timeout labs bounded. |
| 4. Boundaries I | Modules 09–12 | Cross-repo identity, artifact paths, pipeline-resource selection, test/coverage/cache evidence captured. |
| 5. Boundaries II | Feed seed, Modules 13–14, feed-consumer repo | Consumer restores seeded package; producer publishes new immutable version; least-privilege roles proven. |
| 6. Governance/delivery | Modules 15–17 | Protected-resource checks, approval separation, trigger behavior, and fork boundaries proven with dummy secrets. |
| 7. Operations/capstone | Module 18, appendices, capstone | Clean-lab rehearsal from setup through consumer deployment; evidence bundle redacted and reproducible. |

### 15.3 Ownership

Each phase has one accountable author and one reviewer. Parallel authoring is allowed only with disjoint file ownership. Shared files—`course.yaml`, `SPEC.md`, `LEARNING_PLAN.md`, sample project files, and shared templates—require coordination before editing.

## 16. Acceptance criteria

### 16.1 Design acceptance

This design is accepted when:

- The learning plan and specification agree on module count, order, prerequisites, sample stack, lab topology, and security posture.
- The feed bootstrap, trigger, test/cache, and service-connection gaps are closed.
- Time estimates add up from module estimates.
- Volatile service claims carry verification dates or are marked for implementation-time verification.
- Remaining choices do not block Phase 1.

### 16.2 Course acceptance

The finished course is accepted when:

- A clean learner can follow setup, Modules 00–18, and capstone without unstated resources.
- Every walkthrough succeeds and every deliberate failure fails or gates for the intended reason.
- Every challenge has a solution that passes the same checks.
- The consumer restores the intended package version from a separate repository.
- The deployment job pauses for its approval/check and targets only the non-production environment.
- Protected resources are authorized only to named pipelines/branches.
- No secret appears in source, artifacts, test attachments, or committed evidence.
- Teardown removes or explicitly retains every course-created resource.
- The version register and documentation-verification dates are current at release.

## 17. Decisions and open questions

### 17.1 Decisions adopted

| Decision | Rationale |
|---|---|
| Azure DevOps Services is the core platform. | Current entitlements, protected resources, feeds, and task retirement are Services-specific; Server compatibility would multiply verification. |
| GitHub is canonical for source. | The tutorial already lives on GitHub; Azure DevOps is the execution/control plane being taught. |
| .NET 10 LTS sample stack. | Current LTS with support until November 2028; one stack keeps pipeline behavior central. |
| Feed seed package `0.1.0`. | Removes the consume-before-publish bootstrap problem. |
| Nineteen modules. | Adds triggers, tests/cache, and service connections as core mechanics rather than appendices. |
| Security threaded throughout. | Learners must not practice unsafe secret, trigger, or permission habits before the final module. |
| Evidence-based verification. | Static checks cannot prove template expansion, authorization, scheduling, or approval behavior. |

### 17.2 Open questions

1. Should an Azure DevOps Server compatibility appendix be added after the Services course is complete?
2. Should Node/npm, Python/PyPI, or Maven comparison labs be added after the .NET/NuGet path is proven?
3. Does the learner’s organization permit approval separation with distinct identities, or must that checkpoint use test identities?
4. If the course becomes multi-author/public, should companion repositories move to a course organization and what license should govern the content and sample code?

Open questions must not block Phase 1. A license decision is required before presenting the repository as a reusable public course.

## 18. Changelog

- **2026-12-03:** Initial specification. Audited the Copilot-authored learning plan, expanded it from 16 to 19 modules, corrected time/entitlement assumptions, defined GitHub-canonical source with Azure DevOps as control plane, added feed seeding, protected-resource/security architecture, verification layers, setup/teardown inventory, and phase gates.

## Appendix A. Resource inventory schema

```yaml
lab:
  organization: "<redacted-or-local-only>"
  project: "<project>"
  created_by: "<identity>"
  created_at: "<date>"
resources:
  - kind: feed
    name: ado-tutorial-feed
    purpose: Seed and publish Tutorial.Library packages
    authorized_pipelines:
      - ado-tutorial-m13-feed-consume
      - ado-tutorial-m14-feed-publish
    teardown: delete-feed-or-retain-with-owner-note
  - kind: environment
    name: ado-tutorial-nonprod
    purpose: Deployment approval lesson
    authorized_pipelines:
      - ado-tutorial-m16-deployment
    checks:
      - approval
      - branch-control
    teardown: delete-environment
```

Filled inventories with organization-specific identifiers stay local unless explicitly approved for publication. Secret values are never inventory fields.

## Appendix B. Verification matrix

| Claim type | Minimum evidence |
|---|---|
| YAML syntax/schema | Static check plus preview where templates/parameters are involved |
| Template expansion | Previewed expanded YAML |
| Variable timing | Smoke run with allowlisted output |
| Checkout/workspace path | Smoke run listing the relevant directories |
| Permission/identity | Expected-failure run before grant and smoke run after least-privilege grant |
| Artifact selection | Producer and consumer run IDs plus downloaded path evidence |
| Feed role/view | Restore/publish evidence naming identity, role, feed, view, package, and version |
| Approval/check | Gated run evidence naming resource, check, approver, and branch |
| Trigger behavior | Included/excluded event evidence and run variables identifying the cause |
| Timeout/cancellation | Bounded lab run showing which steps ran, skipped, or were killed |
| Cost/entitlement | Current organization grant/limit verification date |
