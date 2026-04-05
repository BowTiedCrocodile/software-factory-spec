# Personal Software Factory

## Factory Architecture v1

**Status:** Draft v1  
**Audience:** Founders, operators, infra engineers, agent-runtime builders  
**Purpose:** Provide a single, shareable architecture document for a self-hosted personal software factory that can be operated by one capable coding agent type, with optional specialization later.

---

## 1. Executive Summary

A **Personal Software Factory** is a self-hosted software production system where:

- code and markdown are the source of truth
- GitLab is the control and workflow layer
- the terminal is the execution surface
- Tailscale and SSH provide secure reach
- Cloudflare Tunnels expose selected HTTP surfaces
- Terraform defines infrastructure
- Akeyless or 1Password handles secrets
- a coding agent like **Codex** or **Claude Code** does the work

The key idea is simple:

> If your software business is legible in repos, docs, scripts, and infrastructure code, then a coding agent can do real production work inside a controlled system.

This document covers the platform architecture, repo layout, runtime model, testing/deploy flow, and single-agent-first operating style.

---

## 2. Core Design Principles

1. **Everything important should exist in code or markdown.**  
   Specs, runbooks, deploy steps, rollback paths, environment definitions, and policies should be written down.

2. **The terminal is the machine interface.**  
   Agents work best when actions are scriptable, composable, and inspectable.

3. **Git is memory.**  
   Repos hold the durable operating memory of the factory.

4. **Workflow reach matters more than magic intelligence.**  
   The system should let the agent read, edit, propose, and prepare work across the software lifecycle, while the control plane performs the authoritative validation, gating, and execution steps.

5. **Single-agent-first beats special-agent sprawl.**  
   The factory should work well with one capable coding agent type such as Codex or Claude Code. Specialized roles are an optional operating pattern, not a hard dependency.

6. **Safety comes from design, not vibes.**  
   Approval boundaries, scoped secrets, protected branches, and reproducible deploy paths matter more than “trusting the model.”

7. **If it can’t be audited, it isn’t production-ready.**  
   Commands, diffs, plans, CI, deploys, and incidents must leave evidence.

---

## 3. The Three-Layer Model

The cleanest way to explain the factory is as three layers.

### Layer 1: Infrastructure Layer

This is the substrate the factory runs on.

Includes:

- compute hosts
- self-hosted GitLab runtime
- Tailscale network connectivity
- SSH access
- Cloudflare Tunnels
- secret manager
- storage, DNS, databases, and runners
- Terraform state and modules

Questions it answers:

- What systems exist?
- How are they reached securely?
- What is private vs public?
- How is infrastructure created and changed?

### Layer 2: Control + Workflow Layer

This is the coordination layer that turns infrastructure into an actual software factory.

Includes:

- GitLab repos and groups
- issues
- merge requests
- CI/CD pipelines
- templates
- policies
- inventory
- docs and runbooks
- factory automation scripts

Questions it answers:

- How does work enter the system?
- How is work tracked, reviewed, approved, and shipped?
- Where do agents look for context?
- How are environments, services, and responsibilities documented?
- Which validation, test, and deploy steps are executed by the control plane rather than trusted from the agent terminal alone?

### Layer 3: Agent Runtime Layer

This is the execution behavior layer.

Includes:

- Codex or Claude Code sessions
- skill/playbook loading
- branch/worktree execution
- test and verification behavior
- deploy and rollback behavior
- audit artifacts

Questions it answers:

- How does the agent actually do work?
- How is it scoped?
- What gates must pass?
- When does it need approval?
- How does it recover from failure?

### 3.1 Default Runtime Boundary

The default runtime should be simple and explicit:

> The human runs the coding agent directly in a terminal on a trusted machine or trusted SSH-accessible host.

Baseline assumptions:
- the runtime is **host-shell-first**, not sandbox-first
- the boundary is the repo/worktree, Unix user, host network reach, and factory policy
- the agent runs either locally or on a trusted remote host over SSH/Tailscale
- repo state, worktrees, and host caches may persist between runs
- durable state belongs in repos, docs, CI artifacts, and runbooks
- preinstalled tools are preferred; dynamic installs are optional if the operator is comfortable with them
- stricter sandboxes, ephemeral runners, or dashboards are optional later layers, not prerequisites

---

## 4. Single-Agent-First Operating Philosophy

This architecture is intentionally designed to **not require special agent types**.

Default assumptions:

- one primary coding agent type is enough
- the human can control that agent directly in the terminal
- the same agent type can operate across planning, build, review, QA, release, and ops modes
- those role names describe modes of work, not mandatory separate agents

In the simplest setup, **Codex** or **Claude Code** can read the issue, write the plan, edit the code, run local checks, open the MR, and follow the control-plane workflow through validation and release.

Separate specialist agents are optional later for parallelism, isolation, or throughput.

---

## 5. Core Platform Components

### 5.1 GitLab

**Role:** Control plane and workflow operating system.

Responsibilities:

- host repos
- track issues and merge requests
- run CI/CD
- store templates and docs
- enforce approvals and branch protections
- execute the authoritative validation and delivery workflow
- expose APIs for automation

Guiding principle:

- an agent may run local checks in its terminal for fast iteration, but “all good” should only mean that the required control-plane checks passed
- an agent may prepare infrastructure changes in code, but infrastructure modification should normally be applied through the control plane via reviewed Terraform and pipeline execution
- an agent may help bootstrap deploy/test workflows, but the durable system should make GitLab pipelines, approvals, and environment gates the source of truth

### 5.2 Secrets Manager
**Role:** Runtime credential broker.

Recommended:
- Akeyless
- 1Password (or KeePassXC)

Responsibilities:
- store repo/service/environment secrets
- issue scoped access
- support CLI/API retrieval
- log access events

*Note:* Your security storage must be maximally secure and auditable, so prefer enterprise offering here.

### 5.3 Tailscale

**Role:** Private network fabric.

Responsibilities:

- connect laptop, servers, runners, and services
- provide private SSH and service access
- reduce need for public exposure
- magic IPs

### 5.4 SSH

**Role:** Universal execution interface.

Responsibilities:

- remote shell access
- deploy commands
- diagnostics
- repo operations
- incident response

### 5.5 Cloudflare Tunnels

**Role:** Controlled HTTP ingress.

Responsibilities:

- expose apps, dashboards, or webhooks
- avoid direct public ingress to private machines
- standardize hostname routing

### 5.6 Terraform

**Role:** Declarative infrastructure control.

Responsibilities:

- define compute, networking, DNS, tunnels, storage, databases, and runners
- support reproducible changes via plan/apply
- carry infrastructure changes through reviewed code and control-plane execution

### 5.7 Codex / Claude Code

**Role:** The factory worker.

Responsibilities:

- read issues/docs/runbooks
- write code/tests/docs
- run commands
- propose infra changes
- open MRs
- work through the control-plane validation and release flow
- investigate failures

---

## 6. Where the Repos Go

One of the most important design points is this:

> The **factory repo is not where all product application code should live.**

The factory repo is the **control repo**.
It defines how the factory operates.

### 6.1 What belongs in the factory repo

The factory repo should hold things like:

- shared policies
- skills/playbooks
- architecture docs
- environment docs
- runbooks
- inventory
- templates
- shared automation scripts
- shared Terraform modules or environment-level infra

### 6.2 What does not usually belong in the factory repo

Normally, these should live elsewhere:

- product applications
- customer-facing web apps
- backend services
- internal tools with independent deploy cycles
- shared libraries with their own versioning lifecycle

### 6.3 Recommended GitLab group layout

```text
platform/
├── factory
├── shared-infra
├── shared-libs
├── billing-api
├── customer-web
├── admin-console
└── internal-ops-dashboard
```

In this model:

- `factory` = the operating system for the factory
- `shared-infra` = optional shared platform infra repo
- `shared-libs` = reusable libraries/packages
- each deployable app or service gets its own repo

### 6.4 Default repo model: multi-repo

This should be the default.

Best for:

- cleaner permissions
- simpler ownership
- easier agent scoping
- independent pipelines and deploys
- lower blast radius

### 6.5 Optional repo model: monorepo

A monorepo is fine if boundaries are explicit.

Example:

```text
apps/
  customer-web/
  admin-console/
services/
  billing-api/
  auth-api/
packages/
  ui-kit/
  shared-types/
```

If using a monorepo:

- each app/service must have a documented path
- each app/service must have its own deploy contract
- each app/service must have its own test entrypoints
- agents must know exactly which service path they are scoped to
- CI should support path-based execution

### 6.6 Sandbox / incubator repos

A temporary `labs` or `sandbox` repo is fine for experiments.
But production apps should graduate into normal app repos with full contracts.

---

## 7. Factory Repo Structure

Suggested structure:

```text
factory/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── environments.md
│   ├── services.md
│   ├── network.md
│   ├── deployment-model.md
│   ├── testing-strategy.md
│   ├── runbooks/
│   └── adrs/
├── skills/
│   ├── create-service.md
│   ├── implement-feature.md
│   ├── prepare-lower-env.md
│   ├── deploy-dev.md
│   ├── deploy-prod.md
│   ├── investigate-incident.md
│   └── rollback-service.md
├── policies/
│   ├── access-tiers.md
│   ├── approval-rules.md
│   ├── prod-changes.md
│   └── secret-handling.md
├── terraform/
│   ├── modules/
│   ├── environments/
│   │   ├── dev/
│   │   └── prod/
│   └── shared/
├── scripts/
│   ├── bootstrap-runner.sh
│   ├── deploy.sh
│   ├── smoke-test.sh
│   ├── run-e2e.sh
│   └── collect-diagnostics.sh
├── templates/
│   ├── issue-templates/
│   ├── mr-templates/
│   ├── spec-template.md
│   ├── plan-template.md
│   ├── runbook-template.md
│   └── incident-template.md
└── inventory/
    ├── hosts.json
    ├── services.json
    └── environments.json
```

---

## 8. Application Repo Contract

Every app repo should expose the minimum contract an agent needs.

### Required files

- `README.md`
- `docs/architecture.md`
- `docs/deploy.md`
- `docs/runbook.md`
- `docs/env.md`
- `docs/testing.md` or equivalent
- `docs/rollback.md`
- `Makefile` or task runner config
- CI config

### Required documented facts

- what the service does
- where it lives
- how to run locally
- how to run unit tests
- how to run integration tests
- how to run end-to-end tests
- which local or lower-environment target is used for e2e validation
- how to deploy
- expected env vars
- dependencies
- environments
- owner or escalation path
- known failure modes

### Inventory mapping requirement

The factory inventory should map each service to:

- repo name or URL
- service path if monorepo
- environments
- deploy method
- lower-environment policy or pattern, if one is required
- primary runbook
- owner

---

## 9. Agent Runtime Model

The agent runtime should be designed so one coding agent type can operate across the full lifecycle.

### 9.1 Role names are modes

The following are best understood as **modes of work**:

- planner mode
- build mode
- review mode
- QA mode
- release mode
- ops mode

In a simple setup, one agent uses these modes sequentially.
In a more advanced setup, separate agents may take over individual modes.

### 9.2 Execution units

An execution unit is the smallest bounded piece of work an agent owns.

Examples:

- implement issue #184
- review MR !291
- prepare a lower environment for branch `feature/foo` when required
- rotate secret for `billing-api`
- roll back release `2026.04.03-2`

Each execution unit should define:

- objective
- source reference
- constraints
- expected outputs
- allowed environments
- approval class
- completion criteria

### 9.3 Context loading order

Agents should load context from:

1. issue or trigger
2. repo-local docs
3. service/inventory definitions
4. skill/playbook for the task
5. environment policies
6. recent MR/pipeline/deploy history if relevant

### 9.4 Branch and worktree strategy

Recommended:

- branch per execution unit
- separate worktrees when parallel work is needed
- no direct commits to protected branches
- no deploy from dirty working tree state

Example branch names:

- `agent/plan/184`
- `agent/feature/184`
- `agent/review/291`
- `agent/ops/incident-17`

---

## 10. Standard Workflow

### 10.1 Single-agent-first baseline

The baseline workflow should look like this:

1. Human or trigger creates work
2. Agent enters planner mode when useful
3. Agent writes or updates plan/spec when useful
4. Agent enters build mode
5. Agent creates branch/worktree
6. Agent edits code, tests, docs, and infra definitions if needed
7. Agent may run local checks for iteration speed, but does not treat them as the final source of truth
8. Agent opens MR with summary and evidence
9. The control plane runs required CI, validation, Terraform plan, and any lower-environment/test gates required by policy
10. Human or policy gate approves if required
11. The control plane executes the approved target-environment deploy workflow
12. Smoke/e2e validation runs through the defined system path when required
13. Agent updates runbook/changelog if needed
14. If failure occurs, agent enters ops mode and works through the same controlled paths where possible

### 10.2 Optional multi-agent expansion

Only if needed, you can expand the above into:
- planner agent
- feature agent
- review agent
- QA agent
- release agent
- ops agent

But this is optional. The architecture should not require it.

---

## 11. Testing Model

The factory should support multiple test layers by default.

### 11.1 Required test categories

Depending on the app:

- formatting
- linting
- unit tests
- integration tests
- end-to-end tests
- security scans
- smoke tests
- Terraform validate/plan for infra changes

Important: agents may run some or all of these locally while developing, but the authoritative pass/fail signal should come from the control plane for any gated workflow.

### 11.2 End-to-end testing is first-class

E2E testing should be part of the standard architecture, not an afterthought.

Use e2e tests when changes affect:
- browser/UI behavior
- login flows
- checkout or payment flows
- multi-service behavior
- critical internal workflows
- API + frontend coordination
- agent-driven user workflows

### 11.3 Where e2e runs

E2E tests should normally run against:
- dev environments

They should use:
- seeded fixtures or controlled test data
- stable URLs or service discovery
- reproducible setup/teardown

When e2e is a gated requirement, the authoritative pass/fail signal should come from the control plane, not only from a local agent run.

### 11.4 E2E gating policy

For user-facing or cross-service changes:

- e2e should normally be a **blocking gate**
- promotion should not proceed on failing e2e unless the change is explicitly exempted by policy or human approval

---

## 12. CI/CD Flow

### Recommended pipeline stages

- format
- lint
- unit test
- integration test
- build
- security scan
- terraform validate/plan
- deploy lower environment (optional)
- end-to-end test (when required)
- deploy target environment
- smoke test

### Pipeline rules

- pipelines must be non-interactive
- outputs must be parsable and log-friendly
- deploy jobs should be idempotent where possible
- rollback should be documented and ideally scriptable
- the control plane should be the authoritative executor for gated test, infra, and deploy steps
- local agent runs are useful for iteration, but should not replace required CI/CD gates
- agents should consume results from GitLab APIs or logs

### Promotion path

Promotion should be risk-based, not universal.

Examples:

- low-risk services may use local development and then prompt to prod
- higher-risk services may use `local development → dev → prod`

Each app repo or inventory entry should declare:

- its required environment path
- deploy method
- secret scope
- rollback method
- health check method
- whether e2e is required before promotion
- post deployment smoke testing

---

## 13. Approval and Permission Model

### Approval classes

#### Class A — no approval required

Examples:

- docs-only changes
- planning docs
- read-only diagnosis
- non-protected branch edits

#### Class B — review required

Examples:

- standard code changes
- lower-environment deploys when the service uses them
- non-destructive Terraform changes outside prod

#### Class C — explicit human approval required

Examples:

- prod deploys
- destructive infra changes
- public ingress changes
- secret rotations affecting live systems
- risky migrations
- customer-visible rollback decisions

### Permission tiers

- **Read** — inspect repos/docs/logs
- **Draft** — branch, edit, run local checks, open MRs
- **Build** — use scoped local/dev resources as allowed and prepare changes for control-plane execution
- **Ship** — merge approved MRs and promote approved releases through the control plane
- **Ops** — inspect prod, restart services, gather diagnostics, roll back within policy

---

## 14. Secrets and Access Model

### Secrets rules

- no secrets in git
- no secrets in docs except references
- no broad plaintext credentials in prompts
- retrieve secrets at runtime via CLI/API

### Access rules

- prefer Tailscale for private connectivity
- use SSH for execution
- use Cloudflare Tunnels only for explicit HTTP exposure
- no public SSH
- separate local/dev/prod scopes where applicable

### Identity model

Use separate identities where practical for:

- human operators
- agent runtime
- CI runners
- deploy actions
- secret access

---

## 15. Deploy and Rollback Model

### Deploy rules

- deploy through scripts or pipelines, not ad hoc snowflake shell sequences
- protected environments require approval or policy gates
- smoke tests must follow deploys
- critical services may require post-deploy e2e validation
- agents should submit code and let the control plane perform the real infrastructure and deploy actions for gated environments

### Rollback rules

Every deployable service should define:

- rollback method
- rollback prerequisites
- migration caveats
- post-rollback verification steps
- who can execute rollback under which policy

---

## 16. Audit Model

Every meaningful action should leave evidence.

Required audit surfaces:

- issues
- branches
- commits
- merge requests
- CI logs
- deploy logs
- Terraform plan/apply logs
- secret access logs
- incident records
- release notes

Minimum per-run metadata:

- agent mode/role
- trigger source
- repo/environment
- skill used
- commands executed
- files changed
- checks run
- approvals used
- outcome
- unresolved risks

---

## 17. Factory Health Monitoring

The factory should monitor **its own platform health** separate from individual applications.

Guiding principle:

> **GitLab is the primary owner of factory-health visibility.**

Factory-level signals that belong here:

- GitLab availability
- runner availability/capacity
- stuck or failing pipelines
- deploy success/failure rate
- rollback frequency
- lower-environment workflow success/failure when those workflows exist
- e2e harness health at the workflow level
- Terraform pipeline health
- secret manager availability
- Tailscale / SSH / tunnel reachability
- approval latency and stuck approvals

What does **not** belong here:

- app-specific log schemas
- business metrics
- per-app alert logic
- product-specific traces or synthetic checks

Those belong in each app repo’s runbook/testing/observability docs.

---

## 18. What “Done” Looks Like

You have a working personal software factory when:

- one coding agent type can operate the system end-to-end
- app repos expose clear contracts
- factory repo defines policies, skills, and inventory
- infrastructure is mostly declarative
- GitLab provides primary visibility into factory health and workflow reliability
- CI/CD is non-interactive and auditable
- end-to-end testing is built into the normal flow when required
- environment paths are explicit and risk-based
- rollback is planned before it is needed
- all important behavior is recoverable from text artifacts

---

## 19. Final Definition

A personal software factory is not just “AI that writes code.”

It is a **text-defined, terminal-operated, self-hosted software production system** where:

- infrastructure is declarative
- workflow is encoded in GitLab
- applications live in well-scoped repos
- the factory repo defines the operating rules
- one capable coding agent can perform the work
- specialization is optional
- testing, deployment, and rollback are part of the design

The terminal is the workhorse.  
The repo is the memory.  
The factory runs in text.
