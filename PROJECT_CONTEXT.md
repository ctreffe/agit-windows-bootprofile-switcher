# BootProfile Switcher - Project Context

## Template synchronization and context ownership

[TEMPLATE_SYNC.md](TEMPLATE_SYNC.md) owns the current comparison, adoption,
rejections and validation state. Earlier synchronization sections below are
historical evidence only. This file owns durable project intent, constraints,
roadmap and project-wide open decisions; TASK_HANDOFF.md owns the current task
checkpoint. Update either only when its authoritative facts change.

## Historical: Selected external-storage follow-up: 2026-10-09

- Selected source: `ai-template-dev` at `39c01b4a16b6f86dd9980fa2ad6b559c65cdce04`.
- Completed optional explicit-only workflow adoption; 13 ongoing skills.
- Scope, intentional adaptations and independent evidence: [TEMPLATE_SYNC.md](TEMPLATE_SYNC.md).
- Previous full/historical baselines and project/domain state remain authoritative;
  this selection performs no storage setup, migration or whole-template adoption.

## Historical: Selected template synchronization: 2026-10-06

- Verified local source commit: `6a2cc69831c99dd68d00fba9063bd404ab0b9df7`.
- Separate bilingual guide adoption: [DDR-0001](docs/decisions/DDR-0001-project-introductions-and-template-guides.md).
- Selected ongoing methods and intentional deviations: [TEMPLATE_SYNC.md](TEMPLATE_SYNC.md).
- Previous full/historical source baselines remain unchanged; this selection
  does not claim whole-template adoption or repeat initialization.

## Current source-template reference

- Source for selected synchronization: [AI Dev Template](https://github.com/ctreffe/ai-template-dev).
- Portable identity and former-name mapping: [TEMPLATE_SOURCE.md](TEMPLATE_SOURCE.md).
- Local clone resolution: ignored RETROSPECTIVE_PATHS.local.md, based on
  [RETROSPECTIVE_PATHS.example.md](RETROSPECTIVE_PATHS.example.md).
- Renaming preserves recorded versions, commit baselines and project adaptations;
  it is not a template update or a newly completed harmonization.

## Project

BootProfile Switcher is a configurable Windows boot profile engine that applies
modular machine and user-session state from a selected Windows boot profile.
It is designed for deterministic, reversible operation in managed Windows
environments.

Repository: `agit-windows-bootprofile-switcher`

## Template Lineage and Intentional Deviations

- Historical repository seed: AI Project Template v1.0.2, visible in the
  initial repository history from 2026-06-27.
- Initialization status: completed on 2026-06-27. The exact source-template
  commit was not recorded and is not reconstructed from later history.
- Ongoing development source template: AI Dev Template.
- Last successful template harmonization: AI Dev Template v1.2.0 with
  post-release `main` commit
  `750e91b1d477a09324d792d4f40aeccc6229ec7e`, verified 2026-07-20.
- The completed initialization removed `PROJECT_SETUP.md`, `DOCUMENTATION.md`
  and `REPOSITORY.md` under the template rules that applied at the time.
- This harmonization restores adapted ongoing `DOCUMENTATION.md` and
  `REPOSITORY.md` rules plus the continuation, harmonization and retrospective
  prompts.
- `PROJECT_SETUP.md` and `INITIAL_PROMPT.md` remain absent intentionally. Newer
  template text is not reconstructed as if it were the project's original
  initialization provenance.
- Project-specific architecture, documentation layout, Windows safety rules and
  Decision Records override generic template examples.

## Maintainer Intent and Desired End State

The project should make one Windows installation usable in multiple controlled
operating profiles selected during boot. Profiles should be understandable,
configuration-driven and suitable for unattended enterprise deployment.

The desired end state is a locally installed machine runtime that:

- resolves the selected boot profile before interactive logon;
- applies only allow-listed, documented modules;
- handles machine and per-user lifecycle state in the correct security context;
- supports dry-run, baseline learning, apply, restore and complete cleanup;
- uses Windows-supported or vendor-supported control surfaces;
- remains diagnosable without repository access or private chat history.

Important boundaries:

- no hidden or irreversible system changes;
- no named users or SIDs in machine configuration;
- no dependency on a repository checkout, mapped drive or deployment share at
  runtime;
- no bypass of security-product tamper protection or Windows self-healing;
- no unsupported service stopping when policy or vendor management is the
  appropriate control surface.

## Human Code Readership

The primary code readers are the repository maintainer and future Windows
administrators or contributors who can review PowerShell, JSON configuration,
Windows services, Scheduled Tasks, registry policy and BCD concepts. They must
not need private AI conversation history or undocumented knowledge of the
development machine. English is the standard for code, comments and
comment-based help; German is maintained for selected user-facing guidance.

## Sensitive Development Inputs

Local `logs/`, `backups/` and `state/` content, discovery inventories,
screenshots and vendor diagnostics may contain user, machine, product or
environment information and remain outside Git by default. Inspect such content
only after a metadata-level inventory and explicit task need. Prefer sanitized
fixtures in `config/test/`. Assistant access, Git versioning and publication are
separate maintainer decisions.

## Current Status

Last completed milestone:

**v1.7.0 - Machine-Wide Runtime and Deployment**

The milestone established and validated:

- the local `%ProgramData%\BootProfileSwitcher` runtime;
- separate runtime and configuration deployment;
- unattended LocalSystem-compatible installation and removal;
- explicit managed boot-menu operations;
- startup and per-user logon hooks using the installed runtime;
- machine and per-user baseline restoration;
- multi-user completion markers and final external runtime cleanup;
- active demo installation and restore-aware removal through the central
  deployment workflow.

The release-close validation left no managed BootProfile Switcher tasks, boot
entries, runtime, configuration or machine state on the development device.

## Current Focus

Develop **v1.8.0 - Policy and Vendor Control Foundation**.

This is a broader capability milestone, not a discovery-only release. It covers
Windows Update and Bitdefender discovery, a durable control-surface decision,
policy-module and configuration design, at least one supported reversible
Windows policy implementation when discovery confirms a stable surface, and
real deployment and restore validation.

Bitdefender remains outcome-dependent: a supported enterprise interface may
lead to an integration path; otherwise the milestone must record a validated
negative result and safe operator guidance.

The first working step now provides a documented read-only discovery boundary
and `scripts/Inspect-PolicyVendorControlTargets.ps1`. No real inventory has yet
been collected or approved for Git.

The detailed roadmap is maintained in [docs/roadmap.md](docs/roadmap.md).

## Current Technical Baseline

- Configuration Format v2 defines named profiles, boot-menu behavior and
  profile-local module settings.
- `scripts/Resolve-BootProfile.ps1` resolves managed and unmanaged startup.
- `scripts/Invoke-ProfileEngine.ps1` validates installed configuration and
  dispatches registered modules.
- `network-isolation`, `service-control` and
  `startup-user-application-control` implement lifecycle behavior.
- `validation-log` and `demo-system-marker` remain validation/demo components.
- `scripts/Install-BootProfileSwitcherDeployment.ps1` and
  `scripts/Uninstall-BootProfileSwitcherDeployment.ps1` own unattended
  deployment and restore-aware removal.
- The installed runtime, state, logs, configuration and backups are owned below
  `%ProgramData%\BootProfileSwitcher`.

## Validation Baseline

Validated through v1.7.0:

- configuration fixture validation;
- managed and unmanaged resolver/engine behavior;
- Network Isolation apply and restore;
- Windows Search and AnyDesk service-control baseline/apply/restore;
- startup and user-application control for supported targets;
- Configuration Format v2 boot-menu creation and replacement;
- LocalSystem fresh deployment, repeat deployment and runtime-only update;
- multi-user pending baseline restoration;
- complete restore-aware removal and external runtime cleanup.

Prepared for v1.8.0 but not yet executed against the local system:

- Policy and Vendor Control discovery scope;
- PowerShell parser and static read-only command review for
  `scripts/Inspect-PolicyVendorControlTargets.ps1`.

Relevant references:

- [MDT deployment model](docs/deployment/mdt-deployment.md)
- [MDT administrator guide](docs/deployment/mdt-administrator-guide.md)
- [Configuration Format v2](docs/configuration-format-v2.md)
- [System architecture](docs/architecture.md)
- [Roadmap](docs/roadmap.md)

## Immediate Next Step

Review and run the count-only Policy and Vendor Control inventory locally. Keep
detailed JSON output outside Git, decide whether assistant inspection is
permitted and create a sanitized capability and risk matrix. Then verify
candidate control surfaces against official Microsoft and Bitdefender material
before deciding the module boundary or implementing policy changes.

## Open Decisions

- Which Windows Update settings provide stable, supported and reversible
  machine policy control for the first implementation?
- Should the first policy implementation extend an existing module boundary or
  introduce a dedicated allow-listed policy-control module?
- Which Bitdefender product and management surfaces are available on the target
  environment, and which are supported for unattended enterprise control?
- Which discovery or generated artifacts may contain machine, user or vendor
  information and therefore require sanitization or exclusion from Git?

## Project Documents

- `README.md` and `README.de.md` - user-facing entry points
- `docs/roadmap.md` - active and future roadmap
- `docs/architecture.md` - system architecture
- `docs/discovery/policy-vendor-control.md` - v1.8.0 discovery scope and
  sensitive-output workflow
- `docs/decisions/` - durable architecture decisions
- `CHANGELOG.md` - completed version history and unreleased changes
- `provenance/ChatGPT.md` - AGIT Collaboration Model
- `provenance/CODEX.md` - local Codex operating policy
- `PHILOSOPHY.md` - project engineering principles
- `DOCUMENTATION.md` - project documentation standards
- `REPOSITORY.md` - repository and Git standards
- `CONTINUATION_PROMPT.md` - repeatable project re-entry workflow
- `HARMONIZATION_PROMPT.md` - project/template content alignment workflow
- `RETROSPECTIVE_PROMPT.md` - Maintainer-Agent collaboration review workflow

## AGIT Baseline

- AI Dev Template release: **v1.2.0**, commit
  `4657dece53ea5ebad75345854ab4c278fa74c664`
- Latest verified template baseline: post-release `main` commit
  `750e91b1d477a09324d792d4f40aeccc6229ec7e`
- Harmonization date: **2026-07-20**
- Collaboration Model: **v1.19**

The project retains its project-specific documentation structure. Template-only
setup documents are not copied into this mature derived repository unless they
become useful as maintained project documents.

## Working Principles

- repository-first, roadmap-first development;
- Windows-supported and vendor-supported mechanisms before workarounds;
- small validated working commits during a milestone;
- a separate milestone closure commit after implementation is already recorded;
- English code comments and documentation for assistant-authored implementation;
- documentation freshness before milestone closure;
- explicit decision-record checkpoints for architecture, configuration,
  lifecycle, deployment, security, privacy and durable roadmap changes;
- separate approval for inspecting sensitive inputs, versioning artifacts and
  publishing them;
- maintainer-controlled Git history according to `provenance/ChatGPT.md` and `provenance/CODEX.md`.

This file describes the current state and should remain concise. Historical
detail belongs in `CHANGELOG.md`, decision records, component documentation and
Git history.

## Commit workflow authority

[PDR-0002](docs/decisions/PDR-0002-bounded-commit-and-push-authority.md) adopts the selected source commit skills and bounded normal
push after explicit commit authorization. Other protected actions and project
access, publication and domain rules retain separate authority. See
[TEMPLATE_SYNC.md](TEMPLATE_SYNC.md) for the correction scope and evidence.

## Historical: Detailed source workflow synchronization: 2026-10-07

Current selected workflow baseline: AI Dev Template 1.6.0,
`d782a842cc5733d34c60a6bce39ddca5a65a9b64`. See [TEMPLATE_SYNC.md](TEMPLATE_SYNC.md) for the complete
skill/support and operating-contract selection, intentional domain adaptations
and independent evidence. Historical initialization/full-domain baselines remain
provenance; this selection updates ongoing methods without a project release.
Existing domain, portable-file and publication follow-up remains applicable.

## Historical: Selected milestone-tag workflow update: 2026-10-07

[PDR-0004](docs/decisions/PDR-0004-milestone-version-tag-bundle.md) adopts the commit-milestone tag bundle from
`ai-template-dev` at `fa63ed044c980c5d4972978cd869612a7cdf459b`. Explicit milestone commit
authority includes the matching annotated project-version tag and exact branch/
tag pushes unless excluded; ordinary commits retain their narrower bundle.
The earlier full workflow baseline, project versions, domain acceptance and
historical evidence remain unchanged. See [TEMPLATE_SYNC.md](TEMPLATE_SYNC.md).
