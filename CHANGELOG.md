# Changelog

All notable changes to DevTem-WinUI 3. `release.yml` sources the GitHub
release notes from the matching section below (falls back to a stub when
the version is missing, and fails when the tag disagrees with the csproj).

## [1.1.0] - 2026-12-08

Reliability, consumer-evidence, and framework-servicing refresh. The
Windows App SDK runtime dependency changed; no app-source features, scaffold
flags, or defaults changed.

The stable app release preserves the existing beta as historical prerelease
artifacts. The NuGet template package is published as
`DevTemWinUI3.Templates`; the earlier `DevTem.Templates` `1.0.0` package
remains a separate listing.

### Upgraded

- Replaced Windows App SDK `1.8.260804001` with `2.7.0` in the reference app
  and generated template. Microsoft lists 2.7.0 as the current stable release,
  serviced through 2027-04-29. No unrelated package upgrades were included.

### Fixed and clarified

- Corrected the root README's distribution-guide link and added a mirrored
  regression test for unresolved relative links in repository, package, and
  generated-project READMEs.
- Matched the NuGet package fallback version and package README to the 1.1.0
  release line; added an evidence-based support matrix with known limitations.
- The 1.1.0 NuGet package uses the new ID `DevTemWinUI3.Templates`;
  the previously published `DevTem.Templates` 1.0.0 listing remains separate.

### Verified

- Windows App SDK 2.7.0 Debug x64 build: 0 warnings, 0 errors.
- Debug x86 and ARM64 builds against Windows App SDK 2.7.0: 0 warnings,
  0 errors.
- Unit tests against the upgraded dependency: 391 passed, 1 skipped.
- Full 22-combination scaffold matrix and mirror parity passed (248 files).
- UI smoke passed (9 passed, 1 skipped) when run separately from the matrix.
- NuGet `1.1.0` candidate installed, scaffolded, and built with 0 warnings and
  0 errors; generated-project tests passed (365 passed, 9 skipped).
- Public NuGet `DevTemWinUI3.Templates` `1.1.0` package page and version index
  verified; public-package consumer build passed with 0 warnings/errors and
  generated tests passed (365 passed, 9 skipped).
- Main .NET 10 matrix and publish-weight gate passed in
  [run 47960634259](https://github.com/Fettah010/winui-3-easy-template/actions/runs/47960634259);
  the package publish and OIDC push passed in
  [run 47967106539](https://github.com/Fettah010/winui-3-easy-template/actions/runs/47967106539).
- MSIX staging dry-run and validation passed with a test publisher; publish
  weight is 291.4 MB (+8.7% vs. the 268.2 MB baseline), within the existing
  10% jump gate.
- The upgraded dependency vulnerability audit reported no known vulnerable
  packages.

### Remaining validation

- Windows 10 runtime, Narrator, high-contrast, 200% scaling, Visual Studio New
  Project screenshots, production-signing WACK, and packaged install/update/
  uninstall remain manual evidence items. See [`docs/support.md`](docs/support.md).
- No P0/P1 report was present in the repository's public issues or Discussions;
  no independent NuGet feedback or direct consumer reports were available.

## [1.0.0] - 2026-10-15

Stable: the best WinUI 3 template for .NET 10 devs (ROADMAP v1.0).
Templates `1.0.0` on NuGet + app `1.0.0` stable channel (first plain release;
fresh installs default to the stable channel). API/flag freeze: all template
symbols and values frozen (renames arrive as new values only); invalid
distribution/updates pairs still fail at build time via MSBuild guards.

### Added

- Stable release mechanics: `stable` branch pointer moves to `v1.0.0`
  (`beta` stays for the next cycle); Velopack stable feed starts at `1.0.0`.
- Announcement kit: stable README banner + badges + showcase, `why-devtem.md`
  head-to-head, version-text screenshots re-captured at `1.0.0`, marketplace
  + awesome-winui drafts, video shot-list (`demo.gif` is the motion asset).

### Proven

- Freeze: `TemplateSurfaceTests` + full 22-combo matrix green; version-reset
  stays one command (`bump-version -Version 0.0.1`).
- Presets: minimal/desktop/production/store/dual scaffold + build 0/0,
  production tests green; smoke 9+1 green; weight 273.8 MB carries.

## [0.9.0-beta] - 2026-10-15

Hardening + docs IA v2, release candidate (ROADMAP v0.9.0). Templates
`0.9.0` — app and template numbers always match (maintainer rule;
see `docs/DECISIONS.md`).

### Added

- Security fixtures (no new behavior): basic-updater check/checksum-fetch
  timeouts, checksum-404 refusal, shipped-budget pins (30s check / 30min
  download), producer-format checksum convention (`publish-basic.ps1`
  two-space output parses).
- Docs IA v2: `--slnx` row in GETTING-STARTED, timeless tag examples +
  matched-number rule in MAINTAINERS, `why-devtem.md` rewritten from the
  peer head-to-head, `docs/wiki-draft.md` (unpublished structure for v1.0).

### Proven

- Smoke 7+1 with 2 transient fails → 9+1 green on retry (occupied-desktop
  flake class, both-attempts evidence); backup/restore round-trips green;
  weight 273.8 MB + v0.8.0 flame carried (no product-code change).

## [0.8.0-beta] - 2026-10-12

Ecosystem + control polish, cherry-picked not cloned (ROADMAP v0.8.0).
Templates `0.8.0` — app and template numbers always match (maintainer rule;
see `docs/DECISIONS.md`).

### Added

- Diagnostics log section in a `SettingsExpander` (header + live count,
  collapsible content): zero new dependencies (already-referenced Toolkit
  SettingsControls assembly), weight-neutral by construction, a11y contract
  held (ExpandCollapse + named header, audit suite green).
- Telemetry opt-in sample (`docs/feature-guides/telemetry-sample.md`,
  scaffold-time doc): Sentry envelope (AppCenter retired 2025-03-31),
  toggle-gated, no keys/endpoints/calls by default.

### Fixed

- Smoke harness whats-new dismiss now clicks the dialog primary
  (`UpdateClose` "Close") instead of searching a nonexistent "OK" —
  post-bump runs stalled on the modal.

### Evaluated and declined

- Standalone `Expander` package (covered with zero new deps),
  `WinUICommunity.LandingPages` (third-party, Win2D native dep, 7.1.0
  predates the graph), Win2D splash/icon work (no consumer).
- AOT annual check: line hasn't moved (unpackaged XAML + NativeAOT still
  broken upstream, WinAppSDK #6394) — track stays due 2027-09.

## [0.7.0-beta] - 2026-10-11

Quality + accessibility RC (ROADMAP v0.7.0). Templates `0.6.2` PATCH —
content-only, no new scaffold flags, so the joint-number meet defers one
cycle with reason (see `docs/DECISIONS.md`).

### Added

- Accessibility contract, enforced headlessly by `Tests/Services/A11yAuditTests.cs`:
  every button/link/input named (loc-bound), decorative icons Raw, page
  titles `Level1` + section captions `Level2`, Polite statuses with Assertive
  errors (wizard validation, toast error cards, diagnostics invalid-pattern
  filter errors). Keyboard map + live-region contract + Narrator protocol in
  `docs/accessibility.md`.
- New loc key `DiagnosticsViewLabel` (EN/ES/FR + coverage asserts) for the
  Diagnostics view switcher.

### Fixed

- Diagnostics live-empty urgency follows content in code (Assertive on
  invalid-pattern errors, Polite on empty/no-match).
- Tray button name/tooltip and toast close button are loc-bound (were
  hardcoded English / a bare glyph).

## [0.6.1] - 2026-10-10

Template-only PATCH (no app release; app stays `0.6.0-beta`). Refreshes the
NuGet package face: requirements, `--attribution` row, after-scaffolding
steps, screenshots, per-release notes text. Template content identical to
`0.6.0` otherwise.






























## [0.6.0-beta] - 2026-10-10

DevEx + packaging ergonomics; app + templates meet at joint `0.6.0`
(matched from now on). No behavior change on any scaffold default.

### Added

- `--slnx` scaffold flag: opt-in XML solution file (`Safe.slnx`) next to the
  classic `.sln` (VS 2026+; the `.sln` stays the default).
- `init-template -Validate` v2: repo/publisher/scheme/URL checks
  (placeholder Publisher on msix trees, template-default scheme/repo after
  a rename, malformed URLs) + negative-case coverage in the matrix; rename
  now also rewrites `Package.appxmanifest` (identity, protocol, publisher)
  with an optional `-Publisher`.
- NuGet face GA: per-release notes, slnx/description words, verified
  icon/tags.

### Changed

- `init-profile.ps1` presets re-verified (`minimal`/`recommended`/`full`);
  "everything on" = product surface, `--auth`/`--slnx` stay opt-in.
- Templates `0.6.0` (MINOR: new `slnx` surface; `--framework`/`--cpm`
  evaluated and declined with reasons, see DECISIONS).

### Fixed

- `full` preset now pairs MSIX with AppInstaller updates and drops the
  portable-only setup wizard (it shipped an invalid velopack+msix combo
  that tripped the build guard).

## [0.5.0-beta] - 2026-10-09

Distribution + Store GA: every updates × distribution cell is proven, not
just documented. No behavior change on any scaffold (proof + docs + CI only;
templates `0.4.5`, content PATCH — no new template surface, convergence
meet re-planned).

### Added

- Truth-table proof lines in `distribution-dual.md`: matrix evidence per
  valid cell plus explicit `pending-kit` markers where install rights, a
  Publisher ID, or a Partner Center account is still required.
- Store path exercised to the kit boundary: listing draft reviewed,
  `build-msix -Validate` pre-flight passed, `-DryRun` staging valid; WACK +
  submission receipt pending-kit (no App Certification Kit / Store account
  on the dev machine).
- Signing docs: Azure Trusted Signing path in MAINTAINERS alongside the
  PFX practice.
- Nightly per-combo publish ceilings (`weight-ceilings.yml` + 
  `measure-combo-weights.ps1` + `publish-weight-ceilings.json`).
- Publish weight: 273.8 MB (+2.1% vs 268.2 MB baseline; unchanged from 0.4.0 — no product-code change).

## [0.4.0-beta] - 2026-10-08

Identity + notifications: opt-in Entra ID sign-in and one activation road
for toasts + deep links. No behavior change on the default scaffold
(`--auth` defaults off; templates `0.4.4`, convergence PATCH toward joint
`0.5.0`).

### Added

- `--auth` scaffold flag (default off): Entra ID sign-in behind the
  `AuthService` veneer — MSAL broker-first with loopback fallback
  (`Services/MsalAuthProvider.cs`, MSAL 4.90.1 + Broker extension), DPAPI
  cache file under the data dir per distribution, Settings account section
  (3-language, Polite status, Assertive errors), `docs/feature-guides/auth.md`.
  Off scaffolds carry zero MSAL refs and hide the section.
- Toast/deep-link unification: routed toasts (`TryShowRouted` + `route`
  argument) land through `RouteActivationRequested` exactly like a
  `devtem://` launch (foreground + navigate); pure `ResolveActivation` /
  `TryExtractRoute` decisions are headless-tested; `docs/feature-guides/notifications.md`
  documents the which-API table. File activation stays guide-only (no consumer).
- Publish weight: 273.8 MB (+2.1% vs 268.2 MB baseline; MSAL + Broker + DPAPI).

## [0.3.0-beta] - 2026-10-06

Pages + data: every common page is one command; data guidance exists beyond
`IRepository<T>`. No behavior change on the default scaffold.

### Added

- `devtem-contentgrid` item template + `add-page.ps1 -Kind contentgrid`: one
  route in the rail opens a reflowing card gallery; the in-box WinUI `GridView`
  (`ItemsWrapGrid`) reflows with the window, with a search box, sort combo, and
  pager bound to the ViewModel (`ApplyFilter`/`ApplySort`/`SetPage`, page size
  5, unknown sort names throw). No extra package, no `MainWindow` fork.
- `Services/Data/SampleDataService`: deterministic 12-card seed + pure
  `Search`/`Sort`/`Page`/`PageCount` helpers (headless-tested,
  `Tests/Services/SampleDataServiceTests.cs`); ships unconditionally and never
  touches `DatabaseService` (point it at your store when a real table arrives).
- Settings-section snippet recipe + Pages matrix (`page`/`list`/`grid`/
  `contentgrid`/`tab`) in `docs/TEMPLATE-GUIDE.md` ("Pages", "Settings
  sections", "Data").
- WebView2 opt-in guide (`docs/feature-guides/webview2-optin.md`, scaffold-time
  doc): package ref, ~100MB+ weight note, privacy + packaged-vs-portable notes,
  removal steps. Base scaffold pays zero bytes for it by design.
- EF Core spike verdict (docs only, no reference): raw SQLite +
  `DatabaseService` migrations stay the default; EF wins past real relational
  demand (see `docs/DECISIONS.md`).

### Changed

- Version renumber `0.2.0-beta` -> `0.3.0-beta` (csproj quartet + CITATION;
  Velopack-increasing, one version per channel).
- Template package `0.4.3` (convergence PATCH per the 0.5.0-meet decision in
  `docs/DECISIONS.md` — new surface held at PATCH so app and NuGet meet at
  `0.5.0`; nupkg now ships all six templates).
- Publish weight: 267.9 MB, delta -0.1% vs the 268.2 MB baseline
  (ContentGrid/SampleData ship opt-in only — zero base-scaffold weight change).

## [0.2.0-beta] - 2026-10-05

Shell choice: no one picks another template just for a shell shape.
No behavior change on the default rail scaffold.

### Added

- `devtem-tabview` item template + `add-page.ps1 -Kind tab`: one route in
  the rail opens a document workspace; the in-box WinUI `TabView` inside
  owns add/close document tabs (`Tabs`, `SelectedIndex`,
  `AddTabCommand`/`CloseTab`/`CloseTabAt`). The last tab cannot close.
  TabView is not an ItemsControl (no `ItemsSource`), so tabs sync from the
  ViewModel in code-behind — no `MainWindow` fork, no extra package.
- MenuBar-command pattern (guide-only, no second shell): keep the rail, bind
  `MenuBar` items to the same `RelayCommand`s, claim accelerators in
  `KeyboardShortcuts` first. See `docs/TEMPLATE-GUIDE.md` "Shells".
- Settings beauty pass: panel `MaxWidth` 820 -> 1024, section headers to
  `BodyStrong` (MS settings guidance); code-behind responsive rule unchanged.
- Shells guide (`docs/TEMPLATE-GUIDE.md` "Shells: rail, tabs, menubar
  commands") + tab kind in Flow A/B docs.

### Changed

- Version renumber `0.1.0-beta` -> `0.2.0-beta` (csproj quartet + CITATION;
  Velopack-increasing, one version per channel).
- Template package `0.4.2` (convergence PATCH per the 0.5.0-meet decision in
  `docs/DECISIONS.md` — new surface held at PATCH so app and NuGet meet at
  `0.5.0`; nupkg now ships all five templates).
- Publish weight: 267.8 MB, delta -0.1% vs the 268.2 MB baseline
  (TabView/MenuBar ship opt-in only — zero base-scaffold weight change).

## [0.1.0-beta] - 2026-10-04

Foundation reset: closes the 0.0.x era. No behavior change on any scaffold.

### Changed

- Version renumber `0.0.28-beta` -> `0.1.0-beta` (csproj quartet + CITATION;
  Velopack-increasing, one version per channel).
- `docs/ROADMAP.md`: roadmap to v1.0 (`0.1.0 -> ... -> 1.0`), mirrored to
  `Templates/Project/docs/`; `docs/V0.1.0-ADVANCED-PLAN.md` work order (repo-only).
- Retired plan files removed (`ADVANCEMENT-PLAN.md` pair + `docs/discovery/`
  drafts; history stays in git + CHANGELOG + DECISIONS).
- Publish weight: 267.8 MB, delta -0.1% vs the 268.2 MB baseline
  (renumber-only release — zero payload change, CI weight gate green).

## [0.0.28-beta] - 2026-09-23

Advancement Plan Phases A–F shipped (template quality, security,
performance, UX, mechanics, ecosystem). Only manual remainder: the
high-contrast + text-scaling screenshot pass (B5, needs a live desktop).

### Added

- Phase A (trust + security): SHA-256 verify-before-launch + timeouts
  for `basic`-mode updates; 1 MB cap + schema version on
  settings-backup imports; quoted-path proofs for Run/protocol registry
  writes; secret-hygiene source-scan tests; Sentry PII defaults pinned
  + crash-guide posture; `basic`-mode release path feeding the checksum;
  `init-template -Validate`; dependency-currency policy in WORKFLOW.
- Phase B (UX, a11y): code-behind responsive layout everywhere (Settings
  VSM retired); keyboard accelerators (Back, Ctrl+Comma, Escape);
  screen-reader live regions on toasts + update status; compiled
  bindings in item templates; `devtem-list-details` item template +
  `add-page -Kind list`; dialog-button language rule + content tests;
  whats-new once per version + About recall + length cap; Home/Settings/
  wizard empty-error-loading audit.
- Phase C (consumer architecture): `PageFactory` constructor injection
  (locator-at-click retired); `NavigationRegistry` data-driven nav
  (`add-page` never touches XAML); `SettingsSchema` validated options +
  migrations; `BackgroundTaskRunner` task registry. IHost spike:
  declined, ~110 ms cold (DECISIONS). Auth: evaluation only, deferred.
- Phase D (performance budgets): armed `StartupBudgets` + CI weight
  gate; Toolkit diet (dead refs removed); startup audit (P0-4 holds,
  flame in STATE, splash re-baselined 800 -> 1600 with reason); export
  bundle off the UI thread + DB 30 s/2 s guards + tail caps; splash
  completion milestone.
- Phase E (mechanics, CI, docs): `-Profile Fast` for PRs, full matrix on
  main/nightly/tags; smoke auto-retry with both-attempts evidence;
  `DocsDriftTests` drift guards; docs split (GETTING-STARTED +
  MAINTAINERS, guide 539 -> 250 lines); release notes filled,
  `devtem-list-details` added to the nupkg; version-reset stands;
  updates x distribution truth table.
- Phase F (ecosystem parity): `devtem-datagrid` item template +
  `add-page -Kind grid` (sortable columns, selection + empty state,
  DataGrid 7.1.2 — the only WinUI 3 DataGrid published); suspend/resume
  spike closed with no code (WinAppSDK has no suspend state);
  `init-profile.ps1` preset picker (minimal/recommended/full);
  PublishAot annual track (next due 2027-09).
- Publish weight: 267.8 MB, delta -0.1% vs the 268.2 MB baseline
  (DataGrid ships opt-in only — zero base-scaffold weight change).
- Template package `0.4.0` (MINOR per policy — new template surface:
  `devtem-list-details`, `devtem-datagrid`, `init-profile.ps1`; nupkg
  actually ships all four templates — the 0.3.12 package predates them).

## [0.0.27-beta] - 2026-09-22

### Added

- `Scripts/remove-sample-content.ps1`: the inverse of `add-page.ps1`
  (dirty-tree guard + rollback, cuts XAML ranges + code-behind companions
  + 3-language keys, then builds and tests). Proven live: fresh scaffold
  strips home-features/about-tech/about-links and stays green.
- Template hardening kit: `Services/DialogHelper.cs` (uncollapse-around-
  `ShowAsync` + reentrancy gate), 60s picker timeout degrading to cancel,
  `XamlSymbolAuditTests` (every `Symbol="..."` pinned to known members),
  `UnitConversion` + `ChangeEpoch` helpers with A4-pinned tests.
- Per-update-mode first-run notes (`FirstRunUpdates*` keys in 3
  languages): store-mode scaffolds never advertise GitHub auto-updates.
- `AppInfo.BuildCommit` (`DEVTEM_BUILD_COMMIT` in CI) shown in About;
  `run-app.ps1` prints binary time vs repo HEAD (stale-shortcut guard).

### Fixed

- `add-page.ps1` dormant-template path: activates the scaffold's dormant
  nested copy via a temp dir (repo stays clean), probes the resolved
  template for `--route` with remediation, and falls back to the
  `<devtem:nav-items>` end marker on restyled shells. Root-caused live:
  the nested `template.json.hold` had drifted (no `route` symbol) and
  parity only checked its existence — parity now hash-compares it.
- About/Home repo links resolve at runtime from `ProductConfiguration`
  via `AppMetadata` (no hardcoded repo in XAML); `init-template.ps1`
  gains `-LicenseName/-LicenseUrl`. User strings neutralized (zero
  "template" prose in shipped dictionaries).
- Sample markers restructured: about-tech/about-links wrap column +
  panel as two ranges, so removal leaves a valid single-column grid.
- `ServiceLocatorTests` resolves EVERY registered VM (missing
  registrations fail the test, not a user click).
- Reconstructed `Templates/Project/__SafeName__.csproj` (had grown to
  148MB and blocked push): `bump-version.ps1` read UTF-8 as the system
  codepage and saved as UTF-8, doubling an em-dash mojibake on every
  release. Release scripts now use explicit UTF-8 IO throughout
  (`bump-version`, `add-page`), the comment is ASCII, and
  `RepoHygieneTests` (no U+FFFD + csproj size cap) fails the build on
  any recurrence.

### Changed

- Scaffold README is a minimal app README (version-reset + rebrand +
  sample-removal first steps); template docs stay online.
- `AGENTS.md` version/branch sections generated-from-csproj wording
  (no more hardcoded stale versions); release notes recorded in
  `docs/DECISIONS.md`.

## [0.0.26-beta] - 2026-09-19

### Fixed

- Navigation highlight is back: items use native selection again
  (`SelectsOnInvoked=False` suppressed the current-page pill entirely).
- Pane toggle no longer shakes the content: the nav shell is an overlay
  drawer (`LeftCompact`), so toggling resizes nothing — the inline push
  desynced content for a frame and snapped (upstream, no fix planned).
- Removed the dead compact-pane sizing API; the nav shell is now a documented
  extension surface (`<devtem:nav-items>` region + `<devtem:routes>`).

## [0.0.25-beta] - 2026-09-18

### Changed

- Second half of the back-to-back update test: no app behavior changes
  besides the version itself. With `v0.0.24-beta` installed, this
  version proves single-flow tray checks and the file-clearing
  Diagnostics button.

## [0.0.24-beta] - 2026-09-18

### Fixed

- Tray "check for updates" no longer fires two concurrent checks: the
  superseded loser used to land in the timeout branch and emit bogus
  "check failed" toasts. Cancellation is now classified before timeout,
  and the tray runs a single explicit check.
- Diagnostics Clear now truncates today's log file too (buffer-only
  clear left the file-tail text on screen); archives untouched.

### Changed

- README refresh (update flow, FAQ, screenshots); template README matches.

## [0.0.23-beta] - 2026-09-18

### Changed

- Second half of the back-to-back update test: no app behavior changes
  besides the version itself. With `v0.0.22-beta` installed, this
  version proves steady-state updating on the trimmed UI.

## [0.0.22-beta] - 2026-09-18

### Fixed

- Status-ring icon on the Home operational card: rounded-Border
  circle swapped for a vector Ellipse (same jagged-edge class as the
  toast disc).

### Changed

- Home and About trimmed for template duty: the duplicate "At a
  glance" card and the in-app release runbook card are gone (their
  content already lives in the app-info cards and `docs/`, respectively).
- Template trimmability: `devtem:optional:<id>` markers bracket every
  deletable sample block (Home features, About tech/links, Settings
  test toast, Diagnostics page checklist), and `docs/TEMPLATE-GUIDE.md`
  §2d documents exact removal checklists per block and per page.

## [0.0.21-beta] - 2026-09-18

### Changed

- Second half of the back-to-back update test: no app behavior changes
  besides the version itself. With `v0.0.20-beta` installed, this
  version proves updating on the fixed pipeline — visible toasts at
  every stage, and the Settings test toast as the render proof.

## [0.0.20-beta] - 2026-09-18

### Fixed

- Invisible toasts (the actual root cause of every "nothing happens"
  report): the toast card Border carried `Opacity="0"` while the
  entrance animation drives the card itself, so opacity multiplied to
  zero forever — no toast ever rendered on any machine. Removed, with
  a comment guarding the invariant.
- Startup identity log (version + binary path + packaged flag): the
  data dir and log file are shared between installed and dev runs, so
  "not installed" lines are now attributable to the right binary.

### Changed

- Setup splash goes dark mode: dark Win11 card art with a light-blue
  progress bar (`#4CC2FF`); generator takes `-Theme Dark|Light`.

## [0.0.19-beta] - 2026-09-18

### Changed

- Second half of the back-to-back update test: no app behavior changes
  besides the version itself. With `v0.0.18-beta` installed, this
  version proves steady-state updating on the instrumented flow — and
  the new Settings → Notifications test toast proves the cards render.

## [0.0.18-beta] - 2026-09-18

### Fixed

- Toast pipeline forensics: toast faults now log with the exception
  (they used to die silently in fire-and-forget tasks), and a
  **Show test toast** button in Settings → Notifications proves the
  in-app cards render on any machine independent of updates.
- No-update checks now always produce visible feedback: disabled
  "Checking…" button for the whole check plus the latest-version
  toast, both on the UI thread.

### Changed

- Setup.exe splash is rendered per release with the version pill,
  channel, payload size, and an "Installing…" caption on a Windows 11
  light card, with a Windows-accent progress bar.

## [0.0.17-beta] - 2026-09-17

### Changed

- Second half of the back-to-back update test: no app behavior changes
  besides the version itself. With `v0.0.16-beta` installed, this
  version proves steady-state updating (toast → dialog → progress →
  restart) on the fixed flow.

## [0.0.16-beta] - 2026-09-17

### Fixed

- Manual update checks that silently died after the network round-trip:
  the update dialog service now stays on the UI thread for its whole
  flow (background-thread UI calls threw into the never-throw guards
  and the user saw nothing), and toasts self-marshal to the UI thread
  so background callers can never lose them.
- Missing update feedback: a toast now announces "update available"
  before the install dialog, a toast confirms "download complete"
  before the restart prompt, and the no-update toast reliably appears.
- Home "Check for updates" now visibly drives the Settings check
  (same thread fix — the wiring was already there).

### Changed

- Velopack setup branding: branded splash art (`Assets/SetupSplash.png`)
  plus a Windows-accent (`#0078D4`) progress bar instead of the
  default green.

## [0.0.15-beta] - 2026-09-17

### Changed

- Update-test release: no app behavior changes besides the version
  itself. With `v0.0.14-beta` installed via `setup.exe`, this version
  exercises the fixed update flow end to end (busy check button →
  toast/dialog → download progress → restart prompt).

## [0.0.14-beta] - 2026-09-17

### Fixed

- "Check now" doing nothing with no feedback: each deferred window
  service now initializes in its own guard (one failure can no longer
  silently kill the update surface), the check button disables with a
  "Checking…" label for the whole in-flight check, and the update flow
  logs every stage to `Logs/applog-*.log` (including dropped toasts and
  a not-ready window) so a silent check is diagnosable.
- Release uploads slimmed ~33%: `Portable.zip` duplicates the full
  payload and the updater never reads it, so it is packed locally but
  no longer uploaded unless `-IncludePortableZip` is passed
  (~340MB/28min → ~230MB/~18min); the parallel uploader now logs
  totals (MB, elapsed, effective MB/s).

### Added

- Headless regression test proving every update-dialog entry completes
  with no window wired (never hangs).

## [0.0.13-beta] - 2026-09-17

### Changed

- Update demo release: no app behavior changes besides the version
  itself. Install `v0.0.12-beta` via `setup.exe`, then watch the new
  update flow pick this version up (toast on detect, native dialog for
  install, progress, restart prompt).

## [0.0.12-beta] - 2026-09-17

### Changed

- Setup wizard no longer auto-opens in the app: install-time choices
  (location, shortcuts, launch) belong to the installer — the MSIX
  package on packaged runs, Velopack setup on portable runs. First run
  lands on Home with a welcome dialog.
- Update experience rebuilt around toasts + native WinUI 3 dialogs:
  checking / up-to-date / not-installed report via the app's
  notification toasts; update-available and restart prompts are native
  `ContentDialog`s instead of the custom overlay.
- Manual update checks always terminate: unpackaged runs short-circuit
  with "updates are only available for installed apps" and feed checks
  race a 30s timeout (fixes checking forever on no-update).

### Fixed

- MSIX path re-validated (`build-msix -Validate` + `-DryRun` with the
  `.appinstaller` feed); portable Velopack defaults unchanged.

## [0.0.11-beta] - 2026-09-17

### Fixed

- Update-flow verification release: exercises the 0.0.10 popup end to
  end (background detection → silent download → animated restart
  prompt). No app behavior changes besides the version itself.

## [0.0.10-beta] - 2026-09-16

### Fixed

- Updates no longer hijack launch: Velopack auto-apply stays off and all
  update work runs past the first frame, so the app always opens first
  and asks afterwards (previously a staged update applied silently on
  start — click, nothing opens, second click shows the new version).
- Check-for-updates feedback: the animated update popup always answers
  (checking animation, up-to-date confirmation, progress, error + retry) —
  no more silent no-op when already on the latest version.
- Diagnostics Clear now clears the live buffer (was filters-only); the
  live list glides to new arrivals while unpaused; the file tail
  auto-refreshes instead of showing stale content. Fixed a concurrent
  counter race in the event buffer trimmer.
- READMEs describe the app (SEO navel-gazing removed); obsolete plan
  files deleted from both trees.

### Added

- Update Center page retired in favor of one animated popup
  (`Controls/UpdatePopup` + `UpdateDialogService`): checking (animated
  dots, linear bar — no spinner), release notes, in-popup download
  progress, Restart now / Later. Entry points: Settings, tray, Home,
  background detection.
- Settings "Install updates automatically" (default on): off means the
  popup asks before anything downloads. "Later" keeps the download
  staged and re-prompts after the next launch — never applies at startup.

## [0.0.9-beta] - 2026-09-16

### Added

- Performance & scalability plan P0-P3 (`docs/PERFORMANCE-SCALABILITY-PLAN.md`):
  launch without fixed waits (completion-driven splash/chrome transitions,
  reduced-motion + fast-launch gates), settings cache with debounced
  coalesced writes, non-blocking Velopack init, deferred tray/toast/icon
  work past the first frame.
- Steady-state caps: Release log level `Information`, 256 MB log-directory
  quota, O(1) event buffer, throttled download progress, debounced
  diagnostics filter with off-thread capped tail reads, bounded
  cancellable toasts.
- Data layer v1: WAL + busy-timeout, retryable init, `schema_version`
  migration runner, diagnostics DB path fix, `IRepository<T>` sample.
- Growth seams: modular DI (`AddData/AddUpdates/AddPresence/AddCore/AddHttp`),
  in-repo HTTP retry handler + cancellation + typed `ApiResult<T>`,
  per-page navigation timings on the diagnostics page, startup-budget
  guardrails, publish-weight tracking (`Scripts/measure-publish-weight.ps1`,
  baseline 268.2 MB).
- Tests: +52 headless tests (267 passed + 4 skipped); mirror parity green;
  FlaUI smoke 5 passed + 1 skipped; scaffold matrix green.

## [0.0.8-beta] - 2026-09-15

### Fixed

- Slow silent launch when an update waited: Velopack auto-apply ran
  before the window with no UI. Auto-apply is now off
  (`SetAutoApplyOnStartup(false)`); launches stay fast and a prepared
  update surfaces as a visible restart prompt after the first frame
  (new `IUpdateService.PendingRestartVersion`, apply falls back to the
  previous session's prepared update).
- Update Center card parked off-center until the first check: the page
  missed the viewport-width Grid wrapper (same latent trap as
  SettingsPage).

### Added

- Update Center upgrade: status/details sections, current-version and
  last-checked rows, auto-check on first arrival per session, refreshed
  copy in all three languages.

## [0.0.7-beta] - 2026-09-15

### Fixed

- Store upload wrap failed on PowerShell 7 (`Compress-Archive`
  rejects non-`.zip` destinations): zip to a temp name, then move it
  over the `.msixupload`. Proved by the `msix` CI leg.
- Smoke `App_Launches` failed on fresh machines (first run lands on
  the setup wizard, not Home): shared `CompleteSetupWizardIfPresent`
  helper, tolerated by the launch test. Proved by `ui-tests` CI.

## [0.0.6-beta] - 2026-09-15

### Added

- Dual-track distribution (plan `docs/DUAL-TRACK-PLAN.md`): one
  `portable + velopack` binary serves GitHub and the Store. Packaged
  runs take the slim update status surface via the new
  `AppFeatures.IsExternallyManaged` seam (scaffold modes unchanged);
  `release.yml` packs the Store upload on every tag when
  `DEVTEM_MSIX_PUBLISHER` is set, plus a `distribution-dual.md` guide.

## [0.0.4-beta] — 2026-09-14

Template flexibility overhaul (plan `docs/FLEXIBILITY-PLAN.md`,
Phases 0–4): vendor lock-ins become scaffold-time choices with smooth
defaults. No app behavior change on default scaffolds.

### Added

- `updates` template choice: `velopack` (default), `basic`
  (zero-dependency GitHub-releases checker behind the same
  `IUpdateService` seam), or `none` (`--updates basic`).
- `logging` template choice: `serilog` (default), `mel` (debugger +
  Event Log, no files), or `none` (`--logging mel`). App code logs
  through the backend-agnostic `AppLog` facade; the diagnostics buffer
  is backend-neutral (`LogEntry`).
- `crash`, `localization`, `tests` template flags: Sentry behind a
  no-op veneer when dropped, English-only UI (picker hides itself),
  and an empty test-project shell (`--crash false --localization false
  --tests false`).
- Per-value feature guides (`updates-basic.md`, `logging-mel.md`) and
  value-aware `docs/FEATURES.md` / `template-features.json`.

## [0.0.3-beta] — 2026-09-14

Diagnostics overhaul (plan `docs/DIAGNOSTICS-PLAN.md`, Phases 0–4), a
one-click dev loop, and a new `health` template flag.

### Fixed

- Diagnostics page logs not showing: view models now resolve before
  `InitializeComponent` so compiled bindings evaluate against the real
  instance (same latent fix in Settings/About).

### Added

- Diagnostics status: startup time, effective log level, log files
  (count + size), buffered events, packaged state, pending update,
  database size; Serilog `SelfLog`; startup-crash dialog with log path.
- Structured pipeline: in-memory ring buffer, enrichment (context,
  version, thread), runtime verbose toggle, optional JSON sidecar.
- Diagnostics page UX: live tail with pause-on-scroll, source/exception/
  regex filters, event detail flyout, save-view + bundle-zip export,
  virtualized list.
- Metrics, startup traces, Sentry breadcrumbs + status context, explicit
  crash-report opt-in, opt-in Windows Event Log sink.
- `health` template flag (`--health false` drops the diagnostics surface;
  pipeline stays), `nodiag` matrix combo, `docs/diagnostics.md` guide.
- `DevTem-WinUI 3 (Dev)` desktop shortcut: build-if-needed + launch,
  no terminal typing.

## [0.0.2-beta] — 2026-09-14

Profile-aware template documentation, feature composition, reusable page
generation, branding configuration, and validation improvements.

### Added

- Generated feature summaries and conditional feature guides.
- Stable template customization contract and documented profile presets.
- Safe page generation with routes, icons, localization snippets, and rollback.
- Product/deployment configuration seams and validated branding pipeline.
- Expanded scaffold matrix, parity checks, and generated-page UI validation.

### Changed

- Optional tray, updates, database, HTTP, and attribution features are
  documented and validated independently.

## [0.0.5-beta] — 2026-09-15

Distribution + installer release (plan `docs/DISTRIBUTION-PLAN.md`,
Phases 0–4): the template gains a `distribution` dimension, native
MSIX update values, and a first-run setup wizard. Defaults stay
`portable` + `velopack`, so default scaffolds behave as before.

### Added

- `distribution` template choice: `portable` (default, unpackaged) or
  `msix` (packaged, Store or sideload). One runtime-adaptive binary:
  data root, autostart (`StartupTask`), protocol, and singleton fork
  on `AppInfo.IsPackaged` — no compile-time forks.
- `updates` values `appinstaller` / `store` (msix-only): native
  `.appinstaller` feed support (`build-msix.ps1 -AppInstaller`,
  schema 2021) and Store submission path (`-StoreUpload`,
  Partner Center checklist). Slim status surface in Settings +
  Update Center when updates are externally owned.
- `setup` template flag (portable-only): first-run setup wizard
  (`SetupWizardPage`, PipsPager steps, persisted don't-show-again).
- Update Center page: check → download (live progress) → install
  with release notes; `basic` shares the same visual language
  through `IUpdateService`. Store preset:
  `--distribution msix --updates store --setup false`.
- Template package MINOR bump (`0.2.0` → `0.3.0`) per the standing
  version policy.

### Changed

Internal restructure. No behavior changes on default scaffolds — same features, cleaner
layers, all proven by the full verification tier.

- Localization: per-language files, XAML bindings (`{loc:Loc}`), instant
  switch everywhere, no hardcoded versions in strings.
- Settings update flow moved to the ViewModel (tested: 9 new tests);
  unit total 116 → 131.
- Window chrome, tray, and app orchestration decomposed into focused
  services (`WindowChromeService`, `WindowActivator`, `FirstRunDialogService`,
  `AutoStartService`, `BackgroundUpdateService`, `Services/Helpers/`).
- Restart and update prompts fully translated (last i18n gap closed).
- Toast cards are a XAML `NotificationCard` control now.

## [0.0.4-beta] — unreleased

Template-correctness and CI release. No app behavior changes.

### Added

- Mirror-parity check (`Scripts/test-mirror-parity.ps1`, CI-gated):
  app vs template file sets, verbatim hashes, csproj version agreement,
  nested page copy.
- Matrix rename-engine proofs: per-combo manifest/`ProtocolPrefix`
  assertions plus an `init-template` scratch re-brand.
- `register-protocol.ps1` dry run (`-WhatIf`) + CI step.
- Asset-mapping tables in both template guides; VS troubleshooting notes.

### Fixed

- `ui-tests` CI: sln mapped test projects to Any CPU, so `--no-build`
  never found the DLL — x64 mappings in both slns (same latent trap
  fixed in the template).
- `register-protocol.ps1` PS 5.1 parse error (`"$Scheme://"`).
- `schemeName` generator emitted a bare scheme (invalid manifest XML);
  now emits the full `Name="…"` attribute.

## [0.0.3-beta] — unreleased

### Added

- App icon pipeline: `Scripts/set-app-icon.ps1` regenerates `app.ico`
  (multi-entry 16–256) + `Logo*.png` + theme-aware `app-light/dark.ico`
  from one square source PNG, with backups and read-back verification.
- Page scaffolding upgrade: `devtem-page --title/--icon` params and
  one-command `Scripts/add-page.ps1` (strings, DI, route, nav, tests).
- Deep links end-to-end: `devtem://` parsing, per-user (HKCU)
  self-registration on first run, single-instance handoff, MSIX protocol
  extension, `Scripts/register-protocol.ps1`.
- Settings backup: reset-to-defaults + JSON export/import (theme,
  channel, tray, auto-check, language) with file pickers.
- In-app diagnostics page: status (version, channel, theme, language,
  crash reporting) + rolling-log viewer with refresh and open-folder.
- FlaUI smoke tests (`UI/` + `ui-tests.yml`): launch, navigate all pages,
  theme + language switch — hardened for occupied desktops (foreground +
  topmost staging, cursor confinement, click retries).

### Changed

- Tray and title-bar icons follow the app theme (light/dark variants).
- Smoke harness re-foregrounds the app window before every test.

### Fixed

- Smoke suite no longer fails when another window covers the app
  (clicks previously landed on the occluding window).
- `TestResults/` (MSTest + FlaUI output) is git-ignored.
