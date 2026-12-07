# DevTem WinUI 3 — v1.1.0 to v2.0.0 product and engineering plan

> Status: planning baseline, drafted 2026-10-30. This is a proposal for staged
> work, not a promise that every item will ship. Each release is gated by the
> evidence and acceptance criteria below. Current shipped baseline: app
> `1.0.0`, template package `1.0.0`, stable channel; see `STATE.md` for live
> repository facts.

## Product direction

DevTem should remain the quickest trustworthy path from an idea to a polished,
maintainable WinUI 3 app. Version 1 proved the integrated starter and its
distribution paths. Version 2 should make the starter easier to understand,
shape, verify, and safely extend, especially for first-time maintainers and
AI coding agents working in a generated project.

### Outcomes for v2.0

1. A developer can select a clear starter shape, scaffold it, build, test, and
   run it by following one short path, without learning hidden repository
   conventions first.
2. Generated apps have an understandable structure, documented extension
   seams, and a small default dependency footprint; opting into a feature has
   an explicit, testable cost.
3. The app template, NuGet package, GitHub template repository, docs, and CI
   describe the same supported product and version.
4. The UI feels coherent and responsive, animations communicate state, and
   keyboard, screen-reader, high-contrast, reduced-motion, and scaling needs
   are part of acceptance rather than follow-up polish.
5. Framework upgrades and feature work are repeatable, diagnosable, and
   verified from a clean scaffold on supported Windows architectures.

## Baseline and constraints

- Shipped at `1.0.0`; app and NuGet template versions are matched. Stable and
  beta release channels are separate. Do not rewrite already published tags.
- App target is .NET 10 / `net10.0-windows10.0.19041.0`, unpackaged
  self-contained by default, with optional MSIX. It uses Windows App SDK
  `1.8.260804001` (1.8.11), MVVM Toolkit 8.4.2, Velopack 1.2.0, and a large
  opt-in feature/scaffold matrix.
- The checked-in app and `Templates/Project/` have intentional mirroring and
  feature-conditioned copies. This is useful today but creates drift and
  contributor burden; simplify only with a parity-preserving migration plan.
- The current release path uses a GitHub release workflow, a separate
  template-publish workflow, NuGet packaging, a scaffold smoke test, and
  `dotnet new` item templates. The repository also serves as the source for
  GitHub template use.
- The mandatory local baseline build could not be verified in this session:
  restore failed with `NU1301` because `api.nuget.org` did not resolve. This is
  an environment/network blocker, not evidence of a compiler failure. Re-run
  the build when NuGet is reachable before implementation or release work.
- Microsoft’s Windows App SDK page lists 2.6.4 as the current stable as of
  2026-10-27 and marks 1.8 out of servicing as of 2026-09-24. Framework work
  therefore starts with a controlled support/compatibility upgrade. Do not
  jump onto experimental channels in the stable template.
- .NET 10 is LTS through 2028-11-14. Keep it supported while evaluating the
  next .NET major; do not make an unverified preview or platform SDK a default.

## Release sequence

Every minor release is independently useful and releasable. Fixes can ship as
patches between milestones. The app and NuGet package stay on matched release
numbers under the current repository policy. A milestone can be reordered or
split if evidence, Windows SDK support, or matrix cost demands it.

### v1.1.0 — Reliability and consumer feedback

**Goal:** establish a trustworthy post-1.0 baseline and turn real adoption
friction into prioritized fixes.

- Close or explicitly re-scope the v1.0 manual accessibility and packaging
  proof items: Narrator protocol, high-contrast themes, 200% text scaling,
  MSIX validation/WACK, and supported Windows versions.
- Review bugs and questions from GitHub Issues, Discussions, NuGet feedback,
  and template consumers. Create a small, public support matrix and known
  limitations page, based on reproducible evidence.
- Fix high-severity defects in current setup, settings migration/backup,
  single-instance/protocol activation, tray lifecycle, update rollback,
  logging redaction, and installer/uninstall flows. Add regression cases at
  the pure-service or scaffold level.
- Audit all shipped feature claims against the default scaffold and each
  distribution mode. Correct README and NuGet descriptions where they imply
  unavailable or opt-in functionality is on by default.
- Per user authorization, expand v1.1 to upgrade the Windows App SDK from the
  out-of-servicing 1.8 line to stable 2.7.0; verify the generated app and
  release surfaces without bundling unrelated package upgrades.
- Record cold/warm startup, publish size, install/update/uninstall behavior,
  and scaffold-to-first-run time as comparable baselines.

**Acceptance:** baseline build and tests pass in a clean network-enabled
environment; zero warnings; all known P0/P1 defects have a fix or a linked
decision; package metadata and README agree; reliability/accessibility evidence
is attached or explicitly marked as a manual gate.

### v1.2.0 — Framework currency and compatibility foundation

**Goal:** restore supported framework baselines without destabilizing
consumers.

- Keep Windows App SDK on the latest supported stable servicing patch after
  the v1.1 upgrade. Recheck servicing dates and compatibility at each release;
  verify startup, deployment, notifications, windowing, Mica, MSIX, Velopack,
  self-contained payload size, and all supported target Windows versions.
- Separate SDK upgrade changes from behavior changes; publish a beta first.
- Inventory package vulnerabilities, licenses, transitive graph, duplicate
  dependencies, and framework support windows. Define a dependency update
  policy with a bounded cadence and clear exceptions.
- Evaluate .NET 11 only after its stable release, Windows App SDK support, and
  CI images/tooling are available. Keep .NET 10 as the production baseline
  until a clean matrix proves the next target. Do not promise multi-TFM unless
  consumers demonstrate demand and maintenance capacity.
- Revisit ARM64 and x86 support as explicit supported/unsupported decisions;
  distinguish build coverage from runtime evidence on real hardware.

**Acceptance:** supported Windows App SDK patch; clean build/test/matrix for
the chosen target; package size and startup within published budgets or a
justified new baseline; portable and MSIX installation/update/uninstall proof;
upgrade notes identify any behavior or minimum-OS change.

### v1.3.0 — Template architecture and codebase structure

**Goal:** make the generated project legible and easy to extend without
breaking the starter’s proven feature behavior.

- Publish a source-of-truth map for app sources, template source, generated
  substitutions, conditioned feature files, item templates, and package
  contents. Add ownership and naming conventions for each.
- Reduce mirror drift with generated/validated manifests or a small
  deterministic sync mechanism where it is safer than maintaining duplicate
  source. Preserve deliberate template conditions and verify generated output
  byte-for-byte where appropriate.
- Introduce a clearer solution/project layout only where it improves the
  consumer’s daily navigation: app UI, application services, platform
  integration, infrastructure, and tests. Avoid creating empty projects or
  abstraction layers for appearance alone.
- Define dependency direction and composition-root rules. Keep WinUI/platform
  code at the edge; pure logic and interfaces stay testable without launching
  the UI. Document when code-behind is appropriate.
- Review current “never throw” service patterns: preserve resilient UI
  boundaries, but stop swallowing failures without observable logs, return
  states, or documented best-effort semantics.
- Add architecture checks for forbidden references, duplicate types, stale
  sample code, and feature-off dependency leakage.

**Acceptance:** one representative service and one page/template migrated as
reference; full parity and scaffold matrix green; fresh generated projects
retain the agreed folder structure and feature removals; architecture guide
matches actual code.

### v1.4.0 — AI-agent-ready developer experience

**Goal:** make agents effective in a generated app while keeping instructions
short, accurate, and safe for human contributors.

- Ship a concise root `AGENTS.md` for generated projects: architecture map,
  supported commands, constraints, test selection, template-mirror rule, and
  definition of done. Keep project-specific guidance out of the product
  template unless it helps downstream users.
- Add an agent-readable feature catalog (machine-readable JSON plus human
  guide) declaring each scaffold option, dependencies, emitted files,
  interactions, distribution constraints, defaults, and verification jobs.
  Generate or validate docs and template symbols from one source where
  practical.
- Add scripts that let agents safely inspect state: `doctor` (toolchain,
  workloads, restore, identity and feature configuration), `list-features`,
  and `validate-template`. Commands must be deterministic, noninteractive in
  CI, and return actionable error codes/messages.
- Document safe change recipes for adding a page/service/setting/locale,
  changing identity, adding an opt-in feature, updating a package, and
  preparing a release. Include “files to edit / checks to run” tables.
- Add small task-oriented context files only at directories where local rules
  differ; avoid duplicative or conflicting instruction files.
- Ensure generated repos have usable contribution, issue-template, security,
  license, and support metadata. Exclude DevTem maintainer-only state and
  internal release notes from generated apps.

**Acceptance:** a fixed benchmark of common coding tasks is completed by a
human and at least two agent workflows from a clean generated repository;
record completion rate, corrections, files touched, and build/test results.
No API key or proprietary hosted service is required for the baseline workflow.

### v1.5.0 — Customization and scaffolding tools

**Goal:** let users safely tailor the app before and after scaffold generation.

- Rework the first-run experience into explicit starter profiles (minimal,
  recommended, full) with an honest comparison of dependencies, publish-size
  impact, UI surfaces, and follow-up setup. Preserve existing symbols where
  backward compatibility requires it; offer migration guidance.
- Make feature selection composable and validate incompatible combinations
  early. Add a `devtem doctor`/`devtem features` CLI or improve scripts only
  after a usability spike chooses the least complex maintainable interface.
- Improve `add-page`, item templates, and removal tooling with dry-run,
  structured output, rollback, stable exit codes, and idempotency. Extend to
  common service, settings, localization, and navigation additions only when
  each operation can be safely reversed and tested.
- Centralize package versions with Central Package Management if the
  generated-project experience, conditional references, and `dotnet new`
  install/update behavior prove clean. Keep versions readable and do not add
  a dependency-management layer that only serves the repository.
- Make identity setup and branding edits discoverable from one configuration
  surface; validate product name, package identity, protocol scheme,
  publisher, icon, repository/license, and update feed together.
- Document direct GitHub template clone/generate workflow versus `dotnet new`
  NuGet workflow and explain how users receive updates in each path.

**Acceptance:** profile matrix builds and tests; scripts are safe on dirty
worktrees and repeat runs; renamed scaffold passes identity/URI tests; sample
consumer can change brand and one feature without searching private guidance.

### v1.6.0 — UX, visual system, accessibility, and motion

**Goal:** raise the visual quality and consistency of the starter without
adding motion or chrome that slows ordinary work.

- Audit Home, Settings, About, Diagnostics, setup, update, empty/error, and
  notification states against a shared spacing, typography, color, icon,
  focus, and card hierarchy system.
- Improve the Settings information hierarchy and first-run choices; prioritize
  task completion and scanability over decorative panels.
- Define motion rules: purpose, duration/easing ranges, interruption,
  navigation continuity, reduced-motion behavior, and no animation for
  repetitive/high-frequency diagnostics. Prefer native transitions and
  Composition only where it adds clarity.
- Fix layout jitter, resize behavior, DPI/text scaling, high contrast, light
  theme, keyboard focus, Narrator names/announcements, and minimum window
  behavior. Keep screenshots for representative 100%, 200%, and high-contrast
  states.
- Add automation IDs and UI automation contracts to all key flows. Add stable
  UI smoke coverage for setup, settings, update state, and first launch while
  keeping timing-sensitive assertions out of unit tests.
- Add a visual regression capture process only if it can run reliably on
  controlled Windows images and review diffs without brittle pixel tests.

**Acceptance:** keyboard and screen-reader review completed; HC and 200%
captures reviewed; reduced-motion path verified; all key UI flows pass on a
quiet supported Windows runner; motion does not regress startup or interaction
latency.

### v1.7.0 — Buildability, testing, CI, and release safety

**Goal:** make “clone or install, scaffold, build, test, run” predictable and
fast for consumers and contributors.

- Improve bootstrap diagnostics for .NET SDK, Windows App SDK/SDK workloads,
  Visual Studio components, Windows target packs, NuGet cache/network, and
  architecture selection. Document a clean machine setup from zero.
- Restructure CI into named tiers: lint/static checks, app build/unit tests,
  representative template smoke, full feature matrix, UI smoke, packaging,
  publish validation. Run cheap/high-signal checks early and reserve long
  matrix jobs for merge/nightly/release gates.
- Cache safely and measure each job. Keep a scheduled full matrix to catch
  feature interactions, with a smaller PR matrix plus change-aware coverage.
- Add generated-project validation for every profile and supported
  distribution/update mode; verify the NuGet package itself, not only source
  templates. Test install, update, upgrade, uninstall, and data preservation.
- Make UI smoke less flaky through isolated identities, dedicated runner
  sessions, explicit startup state, robust automation waits, screenshot/log
  artifacts on failure, and no blind retry masking.
- Add reproducible release manifests/checksums, provenance/SBOM and dependency
  audit artifacts where supported. Verify least-privilege GitHub permissions,
  immutable tag/version agreement, and recovery steps for failed publication.
- Publish architecture/target support and publish-size/startup budgets as
  machine-checked policy with an explicit review path for intentional changes.

**Acceptance:** clean Windows runner builds with zero warnings; PR path meets
an agreed time budget; full matrix and UI gate are stable across repeated runs;
all published assets have matching version, checksum, notes, and source tag.

### v1.8.0 — Feature correctness and API quality

**Goal:** harden the useful features already in v1 before expanding the
feature list.

- Review update flows for cancellation, offline/metered operation, stale
  feeds, hash/signature trust, partial downloads, restart, rollback, channel
  switching, and managed/package-owned update paths.
- Review settings schema migrations, corruption recovery, backup/import
  validation, data location changes, and reset behavior across packaged and
  unpackaged installs.
- Review tray, startup, deep links, file pickers, notifications, single
  instance, app activation, and shutdown across lifecycle edges and Windows
  versions; make unsupported behavior explicit.
- Review localization fallback, plural/format handling, missing-key
  diagnostics, RTL readiness, and complete translation coverage. Add a new
  language only with a maintainer/translator and a complete UI review.
- Review SQLite initialization/migrations/locking, HTTP timeout/retry/cancel
  semantics, diagnostics redaction, and crash-reporting consent. Optional
  capabilities remain off until configured and clearly disclosed.
- Remove dead code and duplicate helpers only with reference proof and
  regression coverage. Keep public extension points small and documented.

**Acceptance:** feature contract tests cover each supported mode and
failure/recovery state; no sensitive data leaves the app by default; existing
consumer settings/data survive upgrade; all optional features remain removable
without broken references.

### v1.9.0 — Adoption and release-candidate hardening

**Goal:** validate the product with downstream developers before freezing v2.

- Recruit a small set of independent WinUI developers to use both NuGet and
  GitHub template paths. Track time-to-first-run, failed commands, confusing
  choices, and support questions.
- Review and close P1/P2 feedback; improve onboarding, README, NuGet page,
  GitHub template description, screenshots, sample app, and upgrade docs from
  observed friction.
- Run a template API compatibility review: symbols, defaults, file paths,
  option names, project identity behavior, extension regions, and generated
  docs. Mark deprecated behavior and provide migration tools.
- Freeze v2 scope, package/version policy, support matrix, and breaking-change
  list. Produce a migration guide and a clean upgrade fixture from v1.0.0.
- Rehearse publishing to a test NuGet package ID and draft GitHub release
  without moving stable pointers or overwriting public versions.

**Acceptance:** downstream trial results and resolved issues are recorded;
v1.0.0-to-v2 migration succeeds on clean fixtures; support/upgrade docs pass
their review; release candidate has no known P0/P1 issue.

### v2.0.0 — Professional, agent-ready template platform

**Goal:** ship the deliberate next major version as a coherent product, not a
bundle of unrelated upgrades.

- Deliver the proven v1.1–v1.9 work, or explicitly defer items with rationale.
- Adopt the finalized structure and agent-friendly workflow as the new
  canonical generated project. Keep the default scaffold easy to understand
  and the advanced features clearly opt-in.
- Finalize supported .NET/Windows App SDK/Windows/architecture targets based
  on official support and test evidence at release time.
- Freeze and publish template symbols and profiles; remove deprecated
  switches only with a migration path and a clear major-version rationale.
- Align NuGet package, GitHub template, README, docs, release automation,
  sample outputs, and screenshots. Ensure GitHub template generation does not
  accidentally publish maintainer-only files or stale version numbers.
- Publish migration guide, breaking changes, support policy, dependency
  lifecycle, and security/contact path. Offer one supported path from v1
  generated projects to the v2 structure.
- Run final clean-environment builds, tests, template matrix, UI/accessibility
  review, package audit, upgrade/install/update/uninstall validation, and
  release rehearsal before stable publication.

**Acceptance:** matched `2.0.0` app/template release; clean generated sample
from both distribution channels; all release gates green; migration guide
verified on a v1 fixture; known limitations listed; no unresolved P0/P1.

## Workstream ownership and sequencing

| Workstream | Primary milestones | Depends on | Proof |
| --- | --- | --- | --- |
| Consumer trust and current-feature repair | 1.1, 1.8, 1.9 | Baseline build and issue triage | Reproducible bug records, regression cases, consumer trials |
| Framework and deployment currency | 1.2, 1.7, 2.0 | 1.1 baseline and Windows runner | SDK/OS matrix, install and publish evidence |
| Source and generated-template architecture | 1.3, 1.5, 1.9 | Feature inventory and parity baseline | Drift/architecture checks, scaffold matrix |
| AI and developer experience | 1.4, 1.5, 1.7 | Stable scripts, accurate feature metadata | Fixed task benchmark, clean clone workflow |
| UI, accessibility, and animation | 1.6, 1.7 | Current feature behavior stable | UI automation, manual accessibility evidence |
| Package and release trust | Every release, especially 1.7–2.0 | Correct versions, notes, CI gates | Package smoke, checksums/SBOM, release rehearsal |

## Cross-release engineering rules

- Never upgrade .NET, Windows App SDK, Windows SDK, MVVM Toolkit, or updater
  major versions in an unrelated feature change. One platform-risk batch per
  release, beta-first when user-visible behavior changes.
- Keep app and template package numbers matched while that policy is in force;
  preserve monotonically increasing published NuGet and Velopack versions.
- Treat the NuGet package and GitHub-generated repository as distinct user
  journeys. Test and document both; do not assume one inherits updates from
  the other.
- Keep default scaffolds lean. An optional feature needs a named user benefit,
  dependency/size disclosure, clean off-state, tests, docs, and a removal path.
- Preserve feature-off compilation, identity substitution, protocol-scheme
  agnosticism, localization coverage, accessibility semantics, and update
  safety in all template copies.
- Separate app implementation from generated template behavior and from
  release tooling in issues/PRs. Each change declares affected surfaces and
  runs the `WORKFLOW.md` tier that applies.
- Prefer measured improvements: time to first build/run, warning count,
  scaffold success, build duration, failure rate, publish size, startup, task
  completion, and support burden. Do not add telemetry by default to measure
  adoption; use opt-in feedback or maintainer-observed issue data.
- Do not add AI runtime features, hosted dependencies, or mandatory agent
  services to generated applications. “Agent-ready” means clear context,
  inspectable project state, deterministic commands, and testable boundaries.
- Do not claim a framework or Windows version is supported solely because it
  compiles. Publish the support matrix only after runtime and deployment proof.

## Definition of done by change type

Use `docs/WORKFLOW.md` as the live gate catalog. For this roadmap, the minimum
release evidence is:

1. App build with zero warnings/errors and unit tests.
2. Mirror/parity validation and the relevant scaffold matrix for template
   changes; test the packed NuGet package as a consumer.
3. Live UI/smoke checks for XAML, navigation, animation, theme, settings, and
   activation work, with failure artifacts retained.
4. Packaging/Store validation for manifest, identity, icon, deployment, and
   installer changes.
5. Workflow logic and permission review for release automation changes.
6. Docs/state/changelog/version/package metadata updated with the shipped
   behavior. Plan checkboxes and milestone status are updated in the same
   implementation change.
7. Explicit record of any manual, hardware, Store, or accessibility gate that
   cannot be performed on CI; no silent pass or unsupported claim.

## Research sources

Research checked 2026-10-30. Current versions and support dates can change;
verify them again at implementation time.

- [Windows App SDK release channels and servicing policy](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-channels) — latest stable and support status.
- [Windows developer updates, SDK and CLI highlights](https://learn.microsoft.com/en-us/windows/apps/whats-new/whats-new-for-developers) — latest Windows App SDK, Windows SDK, and Windows App Development CLI context.
- [.NET release lifecycle](https://learn.microsoft.com/en-us/dotnet/core/releases-and-support) — .NET support windows.
- [Windows App SDK deployment overview](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/deploy-overview) — framework-dependent and self-contained deployment tradeoffs.
- [NuGet package authoring best practices](https://learn.microsoft.com/en-us/nuget/create-packages/package-authoring-best-practices) — package metadata, license, README, icon, and release notes.
- [GitHub template repository generation API](https://docs.github.com/en/rest/repos/repos) — behavior and branch inclusion for template-generated repositories.
- [Custom `dotnet new` templates](https://learn.microsoft.com/en-us/dotnet/core/tools/custom-templates) — template packaging, symbols, and generation behavior.

## Superseded planning documents

This roadmap replaces the version-specific pre-1.0 plans. Their implementation
history remains in Git and release history; `DECISIONS.md` remains the record
for durable rationale. The following files are removed as obsolete planning
copies:

- `V0.1.0-ADVANCED-PLAN.md` through `V0.9.0-ADVANCED-PLAN.md`
- `V1.0-ADVANCED-PLAN.md`

Operational docs, feature guides, changelog, release notes, screenshots,
maintainer drafts, and archived reference code are not superseded by this plan
and remain in place.
