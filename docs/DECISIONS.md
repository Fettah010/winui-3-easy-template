# Decisions — why things are the way they are

Append-only. One entry per decision: date, decision, reason. Full context
in git history; this file saves the next agent the archaeology.

- **2026-09-13 — No VSIX.** VS's New Project dialog runs the template
  engine, so the `DevTem.Templates` NuGet package IS the VS channel.
  (`icon.png` + `displayName` + `tags` ship for it.)
- **2026-09-13 — Hand-conditioned template mirror.** `Templates/Project/`
  carries `#if (tray|updates|database)` blocks and `DevTemWinUi3`-prefixed
  identifiers (e.g. `DevTemWinUi3Tray_`) so `dotnet new` renames them;
  `init-template.ps1` handles the short forms. Proven by
  `Scripts/test-mirror-parity.ps1` + the scaffold matrix.
- **2026-09-13 — Scheme spelled WITH `://` in source.**
  `AppMetadata.ProtocolPrefix = "devtem://"` lets both rename engines
  retarget the scheme with zero extra rules; bare form derives from it.
- **2026-09-13 — No `BlockInput` in smoke tests.** It swallows synthetic
  input too, killing FlaUI's own clicks. Occupied-desktop robustness comes
  from foreground + topmost staging, cursor confinement, and click
  retries instead.
- **2026-09-13 — Smoke harness dismisses startup dialogs.** First-run AND
  what's-new (a version bump triggers the modal one). Located by title,
  launch-only, to protect the 60s budget.
- **2026-09-13 — Tests ship verbatim into scaffolds.** Hence
  scheme/identity-agnostic assertions (matrix scaffolds `acme://` etc.).
- **2026-09-13 — `TestResults/` git-ignored.** MSTest trx + FlaUI
  screenshots are CI artifacts, not sources.
- **2026-09-13 — Next beta is 0.0.3-beta, not 0.0.2.** Tags `v0.0.2-beta`
  and `v0.0.2` exist; Velopack versions must increase.
- **2026-09-13 — Deleted plan files stay deleted.** `FLAUI-PLAN.md`,
  `UPGRADE-ROADMAP.md`, root `ROADMAP.md` were all done; the live plan is
  `docs/TEMPLATE-REUSABILITY-ROADMAP.md`, decisions live here.
- **2026-09-13 — Agents never commit/push/tag unasked.** Releases are
  prepared fully, then handed over as exact commands for the human.
- **2026-09-13 — v0.0.4-beta is a pipeline release.** No app behavior
  changes since 0.0.3-beta (one P1/P2 commit); the what's-new dialog
  says so honestly instead of repeating 0.0.3 highlights.
- **2026-09-13 — Never blind-copy app→template for conditioned files.**
  Phase 1 wiped the `#if (tray|updates)` guards in the template's
  `MainWindow`/`SettingsPage` (parity normalizes `#if` regions, so only
  the matrix caught it). Copy, then restore guards, then matrix.
- **2026-09-13 — Keep diagnostics and localization baseline-only in Phase 2.**
  Logging remains included because global exception paths depend on it.
  Crash reporting remains DSN-gated and inactive by default. Localization
  remains included with `en-US`, `es-ES`, and `fr-FR`; no off switch is
  exposed until resource and binding removal is proven safe.
- **2026-09-13 — Profiles are documented presets over one composable template.**
  The public template keeps independent boolean feature switches. Minimal,
  Desktop, and Production are stable command presets, tested through the
  same scaffold matrix. A `--profile` symbol was intentionally deferred
  because the template engine cannot both derive boolean defaults from a
  profile and reliably preserve explicit per-feature overrides.
- **2026-09-13 — Deployment configuration is generated, secret-free, and layered.**
  `ProductConfiguration.cs` owns checked-in product defaults and
  `DeploymentConfiguration` applies `DEVTEM_*` environment overrides for
  developer and CI use. Runtime preferences remain in `SettingsService`;
  template-time identity remains in template symbols. No JSON configuration
  package or committed secret is required.
- **2026-09-14 — Branding uses one validated asset pipeline.**
  `ProductConfiguration.cs` owns product-facing color and deployment
  placeholders, while `AppMetadata` owns runtime identity. A single square
  PNG is the input to `set-app-icon.ps1`; the script validates extension,
  dimensions, aspect ratio, and generated output before replacing assets.
  ICO/logo variants then feed the app, tray, shortcut, splash, About, MSIX,
  and package surfaces.
- **2026-09-14 — Flexibility plan supersedes diagnostics plan.**
  `docs/DIAGNOSTICS-PLAN.md` shipped (Phases 0–4 in v0.0.3-beta) and is
  deleted from both trees; the live engineering plan is
  `docs/FLEXIBILITY-PLAN.md` (mirrored verbatim). `DISCOVERY-PLAN.md`
  and `TEMPLATE-REUSABILITY-ROADMAP.md` are kept: discovery still has
  open phases (A3/A4, B, C, D) and the roadmap has 85 open boxes that
  need triage before any retirement.
- **2026-09-14 — Phase 0 logging seam: AppLog over MEL, Serilog stays.**
  Call sites move from static Serilog (`LoggingService.Log`,
  `Serilog.Log`) to a new `Services/AppLog.cs` static facade backed by
  `Microsoft.Extensions.Logging.ILogger` via the official
  `Serilog.Extensions.Logging` bridge. `LevelSwitch`/`MinimumLevel`/
  `EventBuffer` stay Serilog-typed until Phase 2; the MEL
  `InMemoryLogSinkLoggerProvider` ships implemented + tested but unwired
  (wiring now would double-emit into the buffer).
- **2026-09-14 — Opinion packages move to Exists-guarded props.**
  `Sentry` → `Build/Features.Crash.props`,
  `System.Diagnostics.EventLog` → `Build/Features.Logging.props`
  (mirrored byte-identical), preparing the `crash`/`logging` flags.
  Toolkit/MEDI stay in the csproj (deferred axes).
- **2026-09-14 — Parity script owns a guard manifest.**
  Hash comparison cannot catch blind-copy `#if` wipes (Phase-1
  incident), so `test-mirror-parity.ps1` carries `$requiredGuards`
  (ordered `#if` conditions per conditioned file) and fails on mismatch.
  Update the manifest whenever guards intentionally change.
- **2026-09-14 — Phase 1: no NullUpdateService.**
  `updates=none` keeps the status-quo null registration (the VM is
  null-tolerant by design), so a Null impl would be dead weight. Basic
  owns its `HttpClient` (stays orthogonal to the `http` flag), reports
  `IsInstalled=true` (no installer to detect; checks run even in dev,
  which makes the flow testable), and needs a `.exe` release asset.
  `BackgroundUpdateService` serves both backends through guarded
  concrete `Updater`/`CheckInterval` properties (CA1859 forbids the
  interface-typed version); its tests stay velopack-only (basic would
  hit the network). `--updates false` is now `--updates none` across
  presets, guides, and the matrix (10 combos).
- **2026-09-14 — Phase 2: LogEntry is the buffer currency, no file gate.**
  Serilog `LogEvent` and MEL records both convert to a backend-agnostic
  `LogEntry` (MEL `LogLevel` canonical), so the diagnostics page, export,
  and tests compile for every backend with zero `#if`. `MinimumLevel`
  went MEL-typed everywhere; `LevelSwitch` and `LoggingService.Log` are
  deleted (zero references). File APIs needed no gate (no files exist
  without the serilog backend); the VM only auto-selects the live tail
  and hides the file view via `HasFileSink`. `none` still buffers when
  health is on (buffer provider gated on `#if (health)` in every
  backend). `mel` tradeoff stated in its guide: no files, no JSON
  sidecar. `BackendName` rides `__LOGGING__` replaces (no extra `#if`).
- **2026-09-14 — Phase 3: crash is a veneer, not guards.**
  Instead of guarding ~16 call sites, `CrashReportingService` became an
  SDK-free veneer over `ICrashReporter` (one `#if (crash)` at creation;
  `SentryCrashReporter` + props excluded when off). All callers compile
  unchanged and no-op; `CrashReportingTests` run everywhere (they assert
  the inert path). The diagnostics crash toggle hides via a `#if`ed VM
  visibility property (XAML binds unconditionally). CA1859 on the seam
  field is suppressed by design.
- **2026-09-14 — Phase 3: tests=false keeps a shell project.**
  `Tests/**/*.cs` is excluded but the csproj + sln entry stay, so
  `dotnet build` (solution) works and `dotnet test` passes vacuously;
  the matrix skips the test step and asserts the absence instead.
  Translation-asserting tests are handled per kind: coverage +
  service-loc + toast-strings excluded/guarded for en-only, while the
  settings round-trip test adapts at runtime (no `#if`).
- **2026-09-14 — Phase 4: deferred axes, with reasons.**
  Documented, not forgotten: (a) MVVM-toolkit choice — would fork every
  VM file while Toolkit remains the community standard (cost ≫ value);
  (b) test-framework choice — doubles test maintenance for a preference
  MSTest already satisfies as the VS default; (c) `packaging: msix` at
  scaffold time — needs identity, signing, and CI redesign against the
  unpackaged core, deserves its own plan; (d) interactive init wizard —
  script post-actions need user approval, worse UX than flags; revisit
  only past ~12 flags. Each gets reconsidered on user demand, not on
  principle.
- **2026-09-14 — Version policy for flexibility work.**
  New template surface (params, values) = template package MINOR bump
  (0.1.6 → 0.2.0); app follows patch/beta as usual (Velopack versions
  must keep increasing, one version per channel). Param names and choice
  values are stable from 0.2.0: renames would silently break user
  scripts, so new options arrive    as new values, never renames.
- **2026-09-14 — Distribution plan answers (installer/updater openness).**
  (a) Velopack-headless, zero new deps: no "SiriusUpdater" exists
  (NuGet/GitHub deep search); AutoUpdater.NET is WinForms/WPF-dialogs
  only; NetSparkle deferred unless headless proves insufficient.
  (b) Store = full packaged variant (`distribution` dimension), not
  docs-only — answers the Phase-4 deferred `packaging: msix` item.
  (c) Custom UI = portable wizard + UpdateCenter pages; msix/Store gets
  a slim status page (path/shortcut controls impossible for MSIX).
  (d) `updates` gains `appinstaller` + `store` (msix-only).
  (e) Defaults stay (portable+velopack); matrix grows representatively.
  External classic installer exe rejected (never Store-signable).
- **2026-09-14 — Distribution plan filed, now the live plan.**
  `docs/DISTRIBUTION-PLAN.md` (mirrored verbatim to
  `Templates/Project/docs/`); `FLEXIBILITY-PLAN.md` stays as the
  shipped-record. Bootstrap reading order moves to the new plan.
- **2026-09-14 — P0: engine constraints can't gate param combos.**
  `template.json` `constraints` only cover the host (os/sdk/workload),
  so invalid distribution/updates pairs fail at BUILD time via the
  `DevTemValidateDistribution` MSBuild target (headline error, proven
  by the `badupd` matrix combo) — not at scaffold time. Values reach
  MSBuild as `__DISTRIBUTION__`/`__SETUP__`/`__UPDATES__` tokens in
  `Build/Features.Distribution.props` (conditioned file, no `#if`
  regions — same pattern as `BackendName`/`__LOGGING__`).
- **2026-09-14 — P0: compound `||` works in template `#if`.**
  `App.xaml.cs` uses `#if (updates == 'velopack' || updates == 'basic')`
  (replacing `!= 'none'`); scratch scaffolds proved velopack/basic keep
  the region and store drops it, markers stripped both ways.
  `BackgroundUpdateService.cs` is excluded for appinstaller/store
  (same as none) until the P2 status surface.
- **2026-09-14 — P1: runtime-adaptive, not compile-time forks.**
  Spike outcome: external packaging (`build-msix.ps1` + manifest, both
  already tokenized) means one binary serves both distributions, so all
  forks are runtime branches on `AppInfo.IsPackaged` — no
  `SingleInstanceService`, no `WindowsPackageType` swap, no new
  `Packaging/` manifest (that dir holds the NuGet pack project anyway).
  Mutex singleton kept for packaged too (works, same user;
  `AppInstance` redirection = risk without benefit). `WACK deferred`:
  no App Certification Kit on the build machine (command in the guide);
  `msix.yml` re-proves pack+sign when packaging inputs change.
- **2026-09-14 — P1: DB/logs move under the data root (both distros).**
  `AppPaths.DataFolder` centralizes it (packaged: `LocalFolder`;
  else `%LocalAppData%`). Portable side effect, intended: Velopack
  updates stop orphaning the database and logs in versioned folders.
  Packaged installs start with a fresh data path (no auto-migration —
  stated in the guide).
- **2026-09-14 — P2: AppFeatures is a real shared seam now.**
  It was scaffolded but never referenced. It now exists in both trees
  (conditioned file, `@()` guards — tokens, not `#if`) with the full
  symbol set (`UpdateMode` extended to appinstaller/store,
  `Distribution`, `SetupWizard`, `IsExternalUpdateMode`) and drives the
  Settings slim-status UI. VM/XAML bind to it — no XAML conditionals.
- **2026-09-14 — P2: mode-gated tests via Assert.Inconclusive.**
  Engine-flow and external-flow suites live in one verbatim test file,
  each self-skipping when the scaffold mode doesn't match. No excludes,
  no `#if`, matrix-compatible (exit 0, `Passed!` present). Silent
  early-returns were rejected (they would hide regressions as passes).
- **2026-09-14 — P2: no Unicode inside expandable PS strings.**
  A U+2014 em-dash inside `"..."` breaks the Windows PowerShell 5.1
  tokenizer (proven by bisection: cascade parse errors far downstream).
  ASCII-only in `"..."`/here-strings; Unicode stays in `#` comments.
  (Earlier `$()/::` theories were red herrings.)
- **2026-09-14 — P0: file edits can break parity via line endings.**
  Parity hashes bytes: LF introduced into CRLF mirror files fails the
  check with identical visible text. Normalize to CRLF after touching
  hash-compared files. (Blind app→template copies of conditioned files
  wipe `#if` guards — restore from git and hand-edit instead.)
- **2026-09-14 — Generated documentation is profile-aware by composition.**
   `docs/FEATURES.md` reports the selected switches and next steps, while
   feature-specific guides are excluded at scaffold time when their feature is
   disabled. The base README remains stable and points to the generated
   summary instead of pretending every optional service exists.
- **2026-09-15 — P3: UpdateCenter ships in every combo (null-tolerant).**
  `updates=none` keeps the Update Center page as a status surface
  (`UpdateCenterNoEngine`) instead of dropping it: one binary, no
  route/DI guards, no matrix-only build breaks. The VM is null-tolerant
  by design (same rule as the Settings VM); `basic` reuses the same
  visual language through the shared `IUpdateService` seam (reskin =
  shared styles, no new logic).
- **2026-09-15 — P3: wizard success is a static glyph, notes stay plain.**
  Zero new dependencies: no Toolkit Markdown/Lottie packages. The Done
  step uses a `FontIcon` checkmark and release notes stay a `TextBlock`
  (markdown renders as readable plain text). Animated Lottie success +
  rich markdown rendering revisit past real demand, not principle
  (same rule as the Velopack-headless updater choice).
- **2026-09-15 — P3: FirstRunDialogService is conditioned on setup.**
  The wizard branch (`ShouldShowSetupWizard` + `setupwizard` navigation)
  sits behind `#if (setup)`; `!setup` scaffolds keep today's welcome
  dialog with zero wizard references. Guard-manifest + `nosetup` matrix
  combo prove the seam (parity catches guard wipes, matrix catches
  missing-file breaks).
- **2026-09-15 — P4: distribution ships in 0.0.5-beta / templates 0.3.0.**
  The existing unreleased `0.0.5-beta` restructure section becomes the
  dated distribution release section (both land together; defaults
  unchanged so the release notes stay honest). Template MINOR per the
  standing version policy (new symbols + values); app patch-beta
  (Velopack versions must keep increasing). No symbol renames.
- **2026-09-15 — Shipped plans deleted (distribution + flexibility).**
  `DISTRIBUTION-PLAN.md` is done (P0–P4 in 0.0.5-beta) and
  `FLEXIBILITY-PLAN.md` shipped in 0.0.4-beta, so both leave both trees
  (same precedent as `DIAGNOSTICS-PLAN.md`). History stays in
  `CHANGELOG.md` + `DECISIONS.md`; open work still lives in
  `DISCOVERY-PLAN.md` and `TEMPLATE-REUSABILITY-ROADMAP.md`, which stay.
- **2026-09-15 — Dual-track is runtime-aware, symbol-free.**
  One binary serves GitHub + Store via `AppFeatures.IsExternallyManaged`
  (scaffold flag OR packaged run); six VM call sites, zero guard or
  `template.json` changes, presets stay docs-only. A packaged engine
  scaffold gets its own handler string (neither Store- nor feed-text is
  accurate there). Template ships patch `0.3.1` (content-only, no
  surface change — MINOR policy covers symbols/values). `release.yml`
  MSIX leg skips without `DEVTEM_MSIX_PUBLISHER` so forks stay green.
- **2026-09-15 — Auto-apply off; prepared updates prompt.**
  `VelopackApp.SetAutoApplyOnStartup(false)` keeps launches fast; a
  previous session's prepared update surfaces as the standard restart
  prompt after the first frame (`PendingRestartVersion` seam, apply
  falls back to disk). Silent pre-window work is a UX bug, not speed.
- **2026-09-15 — UpdateCenter takes the Settings page shell.**
  Same Grid viewport wrapper (the shift fix), captions, and card
  language; pages must never bare-StackPanel inside a ScrollViewer.
- **2026-09-16 — Performance plan P0-P3 implemented (uncommitted).**
  `docs/PERFORMANCE-SCALABILITY-PLAN.md` App. C (record) + mirror in
  `Templates/Project/docs/`. Fast tier green (build 0/0; 267 passed + 4
  skipped); parity OK (158). Guard-manifest updates: `MainWindow.xaml.cs`
  (early tray-icon block moved into the deferred method),
  `Services/LoggingService.cs` (single shared `DEBUG` guard behind
  `IsDebugBuild`), `Tests/Services/ServiceLocatorTests.cs` (new module
  tests). Full scaffold matrix + Live-UI screenshots pending.
- **2026-09-16 — P2-1 DI ownership rule: Current owns, container references.**
  Process-lifetime singletons stay owned by their `Current` accessor
  (never disposed by `Shutdown`); type-registered services
  (`IFilePickerService`, `HttpClient`s, `ExponentialRetryHandler`) are
  container-owned and die with the provider. Modules are private
  `Add*` methods in `ServiceLocator` (same file, guard order preserved)
  so the parity manifest never sees a fork.
- **2026-09-16 — P2-2 HTTP resilience is in-repo, not Polly.**
  `ExponentialRetryHandler` (3 tries, 200 ms base) costs zero package
  weight; Polly revisits only when someone needs circuit-breaking the
  handler cannot express. Typed `ApiResult<T>` exists for new call
  sites; the template's own call sites keep never-throw (house rule).
- **2026-09-16 — P2-3 nav caching policy: cache light, keep heavy transient.**
  `HomePage` is `NavigationCacheMode.Required` (static content, live loc
  bindings); log-tail pages stay default-transient so a return never
  shows a stale tail. Every navigation records count + last timing in
  `AppMetrics` (diagnostics page shows `tag ×n @ms`).
- **2026-09-16 — P2-4 localization at scale deferred (still 3 languages).**
  No `.resw`/plural work until a 4th language is requested; the
  dictionary + coverage-test system is cheaper below that line.
- **2026-09-16 — P1-4 quiet-hours decision: no tray-only hush.**
  The background loop prompts whenever a prepared/downloaded update is
  ready, trayed or not — a silent security update is worse than a
  dialog. Metered networks defer the download (opt-out setting
  `DownloadOnMetered`); the check itself still runs.
- **2026-09-16 — P3 guardrails are warn-first for one release.**
  `StartupBudgets.Check` and `measure-publish-weight.ps1` warn on
  breach/jump; `-FailOnJump` (and failing budget tests) arm after the
  first green release with baselines.
- **2026-09-16 — P3-3 smoke charter pinned.**
  FlaUI stays launch + nav + theme + language; all new page coverage
  goes to headless tests (`WaitForTailAsync`/`WaitForFilterAsync` exist
  so async UI pipelines stay deterministic without sleeps).
- **2026-09-16 — P3-4 flag discipline restated.**
  No new template bools in this plan (all work fits existing flags);
  `Services/Data/IRepository.cs` ships unconditionally with no
  `DatabaseService` dependency so `!database` scaffolds compile it.
- **2026-09-16 — Never write a bare `#if` in a template-bound file.**
  The template engine evaluates bare `#if DEBUG` at scaffold time
  (false branch kept — proven: it froze `VerboseLogging=false` into
  scaffolds for years via `SettingsService`), and worse, a bare `#if`
  inside a *comment* of a conditioned file truncated
  `LoggingService.cs` at scaffold (matrix caught it). Compile-time
  build-config branches live behind runtime checks
  (`LoggingService.IsDebugBuild` via `DebuggableAttribute`) or
  engine-native `#if (...)` guards — never bare preprocessor text,
  not even in comments. Tests assert self-consistently
  (`IsDebugBuild ? Debug : Information`) for the same reason.
- **2026-09-16 — Update Center page retired; the popup is the surface.**
  One animated overlay (`Controls/UpdatePopup` + `UpdateDialogService`
  over `UpdateCenterViewModel`) replaces the page, the Settings inline
  flow, and the restart ContentDialog. Entry points (Settings button,
  tray, Home action, background) all funnel through it; the route, nav
  item, page files, and `SettingsUpdateFlowTests` are deleted in both
  trees. The VM's null-tolerance stays (updates=none scaffolds).
- **2026-09-16 — Open-first is structural, ask-mode is a setting.**
  Velopack auto-apply stays off (docs confirm pending updates otherwise
  apply at launch — the reported "click, nothing opens" symptom), all
  update work runs past the first frame, and `AutoInstallUpdates`
  (default on) selects silent-download-then-ask-restart vs ask-before-
  download. "Later" keeps the download staged and re-prompts next
  launch; nothing ever applies at startup.
- **2026-09-16 — Diagnostics Clear clears; views follow the tail.**
  Clear wipes the event buffer + filters (disk logs untouched), the
  live list glides to new arrivals while unpaused, and the file tail
  reloads every ~3 s (stale "same thing" view fixed). A concurrent-emit
  race in the O(1) trimmer (stale-read double-trim, caught by its own
  test) is fixed with a single-trimmer lock.
- **2026-09-16 — Plan files deleted, READMEs de-SEOed.**
  All `*-PLAN.md` roadmap files leave both trees (history stays in git);
  `AGENTS.md` bootstrap/map entries updated. README keyword-stuffing
  (the "why are the keywords so specific" FAQ + stuffed intro) removed;
  READMEs describe the app now.
- **2026-09-17 — Release uploads are parallel (`gh`, one job per asset).**
  The 0.0.11-beta release hung ~1h in `vpk upload github`: four serial
  ~270MB assets at a measured ~2-3 Mbps (same via `vpk` and `gh`, so the
  pipe — not the tool — is the bottleneck). Packing stays with `vpk`;
  transport moved to `Scripts/Invoke-GithubParallelUpload.ps1` (draft-
  first, `--clobber` re-runnable, publishes after all jobs land),
  shared by `build-and-release.ps1` (fresh-timestamp asset selection)
  and `upload-github.ps1`. Payload shrink rejected: R2R stays (startup
  perf), ONNX/DirectML stay (framework closure). Job timeout 45 → 90
  min backstop. Proven live against the 0.0.11-beta draft.

- **2026-09-19 - Nav shell is overlay (LeftCompact) + native selection, template-first.** Frame captures proved the inline push desyncs content for a frame and snaps after (upstream #9370, no fix planned); a width-pinning helper and a left-anchored column were tried and rejected (harsh snaps; centered look required). SelectsOnInvoked stays default-True (False kills programmatic selection, #6511). Nav is a documented extension surface now: <devtem:nav-items> region in MainWindow.xaml (mode/items/selection contract), <devtem:routes> for pages; dead compact-pane API (ShouldUseCompactPane) deleted with its tests. Pane-toggle smoke test asserts rail-first phases strictly.
- **2026-09-22 - Formixa cleanup pass: scaffold starts clean, runtime hardens.** Pain-log 1-25 from scaffolding a real app. Sample content gets an inverse tool (Scripts/remove-sample-content.ps1: dirty-tree guard + rollback, XAML + code-behind + 3-language keys, then build + test) instead of a manual checklist; user strings go neutral (no 'template' prose; FirstRun appends a per-UpdateMode line so store scaffolds never advertise GitHub updates); repo/license URLs resolve at runtime from ProductConfiguration via AppMetadata (XAML carries no hardcoded repo; init-template -LicenseName/-LicenseUrl rewrites the defaults). add-page.ps1 activates the dormant nested template via a temp copy (repo stays clean) and falls back to the <devtem:nav-items> end marker for restyled shells. DialogHelper owns the uncollapse-around-ShowAsync pattern with a reentrancy gate; FilePickerService races a 60s timeout and degrades to cancel; XamlSymbolAuditTests pins every Symbol against the known-good set; UnitConversion + ChangeEpoch bottle the PDF/canvas lessons with A4-pinned tests; ServiceLocatorTests resolves EVERY VM; run-app.ps1 prints binary time vs HEAD and About shows BuildCommit. Scaffold version reset stays one documented command (bump-version -Version 0.0.1): dotnet-new runs no post-actions (IDE-only), so automation is impossible by engine design - README/AGENTS say so instead of pretending otherwise.
- **2026-09-22 — Encoding discipline: scripts use explicit UTF-8 IO.** bump-version.ps1 read UTF-8 csprojs via bare Get-Content (system-codepage decode) and saved via XmlDocument.Save (UTF-8 encode), doubling non-ASCII on every run: Templates/Project/__SafeName__.csproj grew 5KB -> 148MB across releases (em-dash seed in a comment) and GitHub refused the push (GH001). Fixed by reconstructing the file from current structure + the pristine baseline comment (ASCII hyphen now), switching bump-version/add-page to [System.IO.File] UTF-8 IO, and adding Tests/Services/RepoHygieneTests.cs (U+FFFD scan + 100KB csproj cap). Rule: no bare Get/Set-Content on repo files, ASCII-only in tooling comments, non-ASCII lives in loc dictionaries only.
- **2026-09-22 — Advancement Phase A shipped: fail-closed basic updates, import caps, quoting pins, secret/PII tests, basic release path, identity validation.** BasicGithubUpdateService verifies SHA-256 against the sibling .exe.sha256 (missing/mismatch refuses, partial deleted, verified-path gate at launch) with 30s check + 30min download budgets; Scripts/publish-basic.ps1 produces the pair (self-contained single-file needs -p:EnableMsixTooling=true) and template.json excludes it outside basic. SettingsBackupService caps imports at 1MB with a schema version (future MAJOR refused, legacy accepted). Registry command values gained pure builders + spaced-path tests. RepoHygieneTests now fails on secret-adjacent AppLog calls; crash status keys pinned; export bundles scrub user paths; docs/feature-guides/crash.md records the posture (excluded when !crash). init-template -Validate checks metadata-vs-csproj-vs-manifest per scaffold via the matrix. Two matrix contracts repaired along the way: repo-literal assertion moved to ProductConfiguration (AppMetadata resolves at runtime since 0.0.27), scaffold README keeps a compact Starter-profiles block the matrix pins.
- **2026-09-22 — Advancement Phase B shipped (B1-B4, B6-B9; B5 static half).** B1: one responsive mechanism (code-behind) — Settings + Diagnostics VSM blocks deleted (Diagnostics was VSM-only, not code-behind as the plan assumed); TEMPLATE-GUIDE pins the rule. B2: KeyboardShortcuts resolver (pure, tested) + MainWindow KeyDown/PointerPressed wiring (Alt+Left/Right, X1/X2, Ctrl+comma, Esc to DismissAsync). B3: toast host + Settings status Polite, error cards Assertive (LiveRegionTests); the per-second log tail stays un-announced (a live region on a 1s feed is screen-reader spam). B4: BufferedLogEvent hoisted top-level so Diagnostics rows compile (x:DataType + OneTime); the item template has no list, nothing to convert. B5 static: fixed-height/hardcoded-color audit clean, TextScalingAuditTests pins it; the 200%/HC/EN-ES screenshot matrix needs a Live-UI desktop (open, noted on the box). B6: devtem-list-details (selection + empty state, x:DataType rows, x:Load states) + add-page -Kind + matrix list smoke; the matrix caught two real pre-commit bugs (x:Load needs x:Name, Assert.HasCount). B7: button rule codified (Primary verb, dismiss word) + DialogButtonLanguageTests; whats-new title/button localized. B8: whats-new capped (1200) with releases link, About recall entry, once-per-version pinned; no quiet hours (security updates prompt regardless). B9: failed checks keep last-good + sticky flag drives the Home error card; failed downloads re-arm CanDownload; wizard location validates inline (Next/Complete blocked). Per-state screenshots stay manual.
- **2026-09-22 — C3 spike verdict: IHost DECLINED, question closed.** Isolated spike (net10 console, equivalent registration shape: singletons + transient VMs + HttpClient): `Host.CreateDefaultBuilder().Build()` vs bare `ServiceCollection.BuildServiceProvider()`. Warm median: 2.3ms vs 0.1ms (delta ~2ms). Fresh-process cold first-call (incl. JIT + assembly load, 5 launches each): host ~139ms vs bare ~29ms (delta ~110ms). The old "costs seconds" claim was wrong — corrected to the measured numbers in `ServiceLocator` docs. Verdict: keep the bare container. The host's delta buys nothing needed: DI (container), logging (Serilog facade + sinks), configuration (`ProductConfiguration` + `DEVTEM_*` env, no JSON files wanted), lifetime (the update loop is UI-thread-affine by design — an `IHostedService` would add thread-hopping + startup-ordering risk against the P0-4 deferred-init rule for zero functional gain). C4/C5 proceed host-free per plan. Spike ran outside the repo (nothing committed); these numbers are the permanent answer.
- **2026-09-22 — C6 evaluation: auth template DEFERRED, no code.** Broker (WAM) vs embedded: broker gives SSO + conditional-access + no credential handling, but unpackaged WinUI must register a package SID + `ms-appx-web` redirect with the broker — doable, entitlement-adjacent, and per-app Entra registration the template cannot ship; embedded browser (system browser loopback) works everywhere with zero packaging questions but no SSO and a weaker phishing story. Token cache per distribution: portable/Velopack unpackaged = DPAPI file under the app data dir (`AppPaths`); MSIX packaged = same shape under `LocalFolder`; either way MSAL's cache helper, never custom storage. A future `--auth` flag would include: MSAL.NET ref + `AuthService` (acquire/clear, broker-first with embedded fallback) + login/logout UI + cache wiring per distribution, and exclude everything when off (no identity SDK in the default scaffold — dependency + privacy weight). Verdict: defer until a real consumer asks (flag discipline P3-4; identity providers vary too much to template blind). Revisit with a spike against a real tenant, not a guess.
- **2026-09-22 — D2 diet verdicts: trim declined, per-combo ceilings deferred.** `PublishTrimmed`: declined for WinUI (XAML + WinRT projections break under trimming — same class as the `PublishAot` decline; track annually with it). No owned non-WinUI assembly is big enough to trim alone (app code is KBs; the 268MB is SDK + Velopack + SQLite native). Per-combo weight ceilings: deferred to a nightly/tag job — 21 Release publishes at ~4min each ≈ 84min, over the 30min matrix budget (links E1's cost-control work). The single-config gate + release trend carry the weight story until then. Dead Toolkit refs (`Animations`, `Helpers` — nothing used them) removed anyway: 267.8MB vs 268.2MB (-0.2%; transitives remain via Controls).
- **2026-09-23 — D3 cold flame + first armed-budget triage.** Debug dev box, three launches: cold (first of day) splash 1451 / services 1715 / window 1964ms; warm splash ~300 / services ~320 / window ~500ms. P0-4 holds (ctor = chrome + navigation; the single-instance listener thread moved to deferred init — the only creep found). The armed `Report` fired correctly on the cold splash (1451 > 800×1.15). Triage: cold splash is loader/JIT-dominated (app-code services phase only ~264ms of it; warm proves the code path is fast), so the 800 budget was unmeasured aspiration — re-baselined to 1600 with this reason (the sanctioned mute procedure), window 2500 holds (cold 1964). Warm numbers are the regression floor to watch.
- **2026-09-23 — Advancement Phase D shipped (budgets with teeth).** D1: `StartupBudgets.Report` logs breaches as launch errors + shape anti-mute test + CI `weight` job with `-FailOnJump` (local gate proven +0.1%). D2: dead Toolkit refs removed (267.8MB, -0.2%), assets verified, trend rule in WORKFLOW. D3: P0-4 holds (listener thread moved to deferred); cold flame 1451/1715/1964, warm ~300/~320/~500; splash re-baselined 800→1600 with reason (loader/JIT-dominated). D4: bundle export off UI thread, DB 30s timeout + 2s tripwire, tail caps pinned by 2MB test; no user-image path exists. D5: splash was already honest; added the 1.0 completion milestone.
- **2026-09-23 — Advancement Phase E shipped (mechanics, CI, docs).** E1: `-Profile Fast` (allon/alloff/msixapp) for PRs, full matrix on main/nightly/tags, tier table in WORKFLOW. E2: CI auto-retry once with both-runs evidence + display note (in-test retry/screenshots already existed). E3: `DocsDriftTests` (csproj pointer, version allowlist, generic branch table, relational page mentions); rotting example removed. E4: guide split byte-exact (539 → 250 daily + GETTING-STARTED + MAINTAINERS), cross-links updated, new docs frozen for identity. E5: release notes filled, `devtem-list-details` added to the nupkg (packaging missed it — caught by audit), pack verified end-to-end (277 entries, install + resolve + update-check). E6: version-reset stays one command (engine unchanged). E7: updates × distribution truth table in `distribution-dual.md`. Manual remainders: VS dialog screenshots (release PR), B5/B9 screenshot passes, Narrator.
- **2026-09-23 — E6 re-verdict: version-reset stays one command.** The dotnet-new engine still runs no post-actions (IDE-only by design, unchanged) — scaffolded apps keep inheriting the template version with the single documented `bump-version -Version 0.0.1` reset. If the engine ever gains post-actions, prefer a `version` symbol (default `0.0.1`) over scripts; no custom post-scaffold runner (worse UX than flags).
- **2026-09-23 - F1 DataGrid verdict refined (shape adopted, ContentGrid declined).** `devtem-datagrid` ships on `CommunityToolkit.WinUI.UI.Controls.DataGrid` 7.1.2: the only WinUI 3 DataGrid ever published (no 8.x; toolkit authors bless side-by-side use - it carries no toolkit dependencies). Verified restoring + compiling on net10. The reference lands only when a grid page is added (`add-page -Kind grid`), never in the base scaffold; the csproj anchor is the full versioned line so a Toolkit bump fails loudly and forces re-checking the pin. Columns bind classic (`{Binding}` - DataGrid columns are not compiled-binding targets); the mapping is pinned by a row-property test + throwing `ApplySort`. ContentGrid declined: a reflowing grid is a list, and list exists.
- **2026-09-23 - F2 suspend/activation spike: CLOSE, no code (C3-class).** Windows App SDK apps are running-or-not-running (Microsoft applifecycle docs) - no suspend/resume state, so a Suspending handler would be dead code packaged or not. The documented replacement (main-window `Closed`) is already our pattern: settings flush + background-loop cancel on `Closed`. Activation is covered (protocol cold-start + second-instance redirect + toast action); file activation waits for a consumer (same rule as C6). `ExtendedExecution` unnecessary (nothing to finish during a suspend that never comes).
- **2026-09-23 - F3 picker ships as flag sugar.** `init-profile.ps1` bundles minimal/recommended/full as explicit flags (immune to default drift) + `-Distribution`/`-Updates` overrides + `-WhatIf` preview; interactive menu only with a console. No template symbols added (engine `--profile` ban stands); matrix already proves every bundle; one live scaffold proved the forwarder.
- **2026-09-23 - F4 AOT annual track.** Posture unchanged: `PublishTrimmed`/`PublishAot` declined for WinUI (XAML + WinRT projections; WinAppSDK 1.8 line). Next check due 2027-09 (WinAppSDK version + trim/AOT posture).
- **2026-09-23 - File encodings are load-bearing for `dotnet new`.** Editing tools rewrite UTF-16LE files (all `.ps1`/`.csproj`/`.xaml`/`.json`) as UTF-8; a UTF-8 `.ps1` under `Templates/Project/Scripts/` fails every scaffold with exit 100 (`Index was out of range ... test-mirror-parity.ps1` - content was innocent, bytes were guilty). Rule: never change a file''s encoding; after touching UTF-16, convert back (UTF-16LE CRLF) and re-prove with a probe scaffold. UTF-8 `.md` scaffolds fine (Phase E proves it). `read` cannot open UTF-16 (binary) - inspect with `Select-String`, edit via patch scripts.
- **2026-10-04 - ROADMAP.md is mirrored, work-order docs are repo-only.** `docs/ROADMAP.md`
  ships into `Templates/Project/docs/` (successor of the mirrored ADVANCEMENT-PLAN.md;
  fixed the 1-file parity failure of the untracked roadmap). Version work-order files
  (`V0.1.0-ADVANCED-PLAN.md` pattern) stay repo-only via the parity app-only exclusion
  list (same rule as STATE/WORKFLOW/RELEASE-PLAN): product direction ships, session
  machinery does not.
- **2026-10-04 - v0.1.0 is renumber + hygiene, zero behavior change.** `0.0.28-beta` ->
  `0.1.0-beta` via `bump-version.ps1` (Velopack-increasing, one version per channel
  preserved). Template package version independent (tag-driven); no MINOR bump for
  content-only changes.
- **2026-10-05 — v0.2.0 is shell choice, no shell fork.** Rail stays default;
  `devtem-tabview` item template + `add-page -Kind tab` reuse `NavigationRegistry`
  routes (no `MainWindow` fork); MenuBar answered as a command pattern
  (KeyboardShortcuts + guide recipe, no second shell); Settings beauty adopts the
  DevWinUI shape (1024px, BodyStrong) with zero new deps.
- **2026-10-05 — App<->NuGet convergence: PATCH steps to joint 0.5.0.**
  `0.2.0-beta`/`0.4.2` is a deliberate convergence PATCH (new surface held at
  PATCH so the numbers can meet at `0.5.0`/`0.5.0`); standing MINOR-for-surface
  policy resumes at convergence. CI still passes `-p:Version` from
  `templates-v*` tags; packaging fallback untouched. Package face
  (Title/Description/README) follows the list-details/datagrid precedent:
  item templates ship without description changes.
- **2026-10-05 — V0.2.0 work-order file is repo-only.** `docs/V0.2.0-ADVANCED-PLAN.md`
  stays out of the template via the parity app-only exclusion list (same rule as
  STATE/WORKFLOW/V0.1.0 file): product direction ships (`ROADMAP.md` mirrored),
  session machinery does not.
- **2026-10-05 — TabView is not an ItemsControl: tabs sync in code-behind.**
  The first `devtem-tabview` draft bound `ItemsSource`/`TabItemTemplate` and the
  matrix caught it live (`WMC0011: Unknown member 'ItemsSource' on element
  'TabView'`). WinUI `TabView` inherits `Control`, not `ItemsControl`: tabs live
  in `TabItems`, so the page rebuilds them from `ViewModel.Tabs` (`SyncTabs` on
  load/navigate/collection-change, closability refresh on `CanCloseTabs`,
  selection restored from the ViewModel). Records are immutable, so content is
  set once with no per-item bindings to leak. Tab headers live in the ViewModel
  as replaceable literals (dynamic tabs cannot bind loc keys); only page chrome
   needs dictionary keys, so `-Kind tab` needs no extra `add-page` key branch.
- **2026-10-06 — v0.3.0 is pages + data, no project-symbol fork.** Rail + tab shells stay;
  `devtem-contentgrid` item template + `add-page -Kind contentgrid` reuse `NavigationRegistry`
  routes (no `MainWindow` fork, no new base package); settings sections answered as a snippet
  recipe; WebView2 answered as opt-in guide + sample (never default); EF Core answered as a
  documented evaluation with `DatabaseService` kept as default.
- **2026-10-06 — ContentGrid F4 decline revisited with a real shape.** The 2026-09-23
  "reflowing grid is a list" decline is superseded by a shippable `devtem-contentgrid`
  over the list VM (paged/sorted/filtered): if the template proves redundant in use,
  a later version may re-decline with usage evidence — the shape now exists to judge.
- **2026-10-06 — App↔NuGet convergence: PATCH steps to joint 0.5.0 (continued).**
  `0.3.0-beta`/`0.4.3` is a deliberate convergence PATCH (new surface held at
  PATCH so the numbers can meet at `0.5.0`/`0.5.0`); standing MINOR-for-surface
  policy resumes at convergence. CI still passes `-p:Version` from
  `templates-v*` tags; packaging fallback untouched.
- **2026-10-06 — V0.3.0 work-order file is repo-only.** `docs/V0.3.0-ADVANCED-PLAN.md`
  stays out of the template via the parity app-only exclusion list (same rule as
  STATE/WORKFLOW/V0.1.0/V0.2.0 files): product direction ships (`ROADMAP.md` mirrored),
  session machinery does not.
- **2026-10-06 — Matrix/probe discipline pays twice in v0.3.0.** The scratch-scaffold
  probe caught (1) MSTEST0037 analyzer errors invisible to the repo build
  (`AreEqual(PageSize, Count)` → `HasCount`, `IsTrue(x > 1)` → `IsGreaterThan`)
  and (2) MSTest `Assert.IsGreaterThan(lowerBound, value)` argument order — both
  failed only in renamed scaffolds. Rule restated: template test stubs are proven
  in scaffolds, never by repo-green alone.
- **2026-10-06 — Datagrid dark-theme header observation (not a v0.3.0 fix).**
  The new `datagrid.png` ABA shot shows an empty-looking black header row in dark
  theme (F1-shipped code, untouched by v0.3.0). Filed as a contrast/style follow-up
  for the v0.7.0/v0.9.0 quality passes; headers are set from code-behind and sort
  still works (matrix + unit proof).
- **2026-10-06 — Protocol cold-start is the deterministic screenshot path.**
  Rail clicks under an occupied desktop flake (overlay drawer state + occlusion);
  launching the scratch app with `shot://route` lands directly on the page and
  screenshots went green three-for-three. Throwaway VSTest rig deleted after use
  (GUI children only survive under the test host).
- **2026-10-08 — v0.4.0 is identity + notifications, one flag only.** Rail + tab
  shells and all six page kinds stay; `--auth` (default off) + `AuthService`
  veneer/MSAL backend reuse the crash shape (veneer always compiles, SDK excluded
  when off, DPAPI cache under `AppPaths` per distribution); notifications hardened
  as one road (OS toast + in-app cards + `WindowActivator`/protocol unification,
  packaged proof manual-kit). File activation stays guide-only without a named
  consumer (F2 continued).
- **2026-10-08 — C6 deferral executed as a build-time spike.** Broker-vs-embedded
  settled against MSAL 4.90.1 (Sep 2026): the desktop broker (WAM) left MSAL core
  for the `Microsoft.Identity.Client.Broker` extension package (`WithBroker(bool)`
  is obsolete-error under the repo's warnings-as-errors); the build takes broker
  where the app has package identity and system-browser loopback everywhere else,
  with one automatic rebuild-and-retry on a broker miss. Unpackaged broker would
  need a per-install SID registration the template cannot ship — loopback stays
  the unpackaged default by construction, not by TODO.
- **2026-10-08 — `DesktopToastService` was already `AppNotificationManager`.**
  ROADMAP's "not adopted" cell is corrected: v0.4.0 did not first-adopt the manager
  — it unified toast-click with protocol/nav handoff (`RouteActivationRequested`,
  pure `ResolveActivation`/`TryExtractRoute`) and documented the which-API table.
  No second toast stack was added. Payload construction needs the OS platform
  (`REGDB_E_CLASSNOTREG` headless), so tests pin the routing decision, not the builder.
- **2026-10-08 — App↔NuGet convergence: PATCH steps to joint 0.5.0 (continued).**
  `0.4.0-beta`/`0.4.4` is a deliberate convergence PATCH (new surface held at
  PATCH so the numbers can meet at `0.5.0`/`0.5.0`); standing MINOR-for-surface
  policy resumes at convergence. CI still passes `-p:Version` from
  `templates-v*` tags; packaging fallback untouched.
- **2026-10-08 — V0.4.0 work-order file is repo-only.** `docs/V0.4.0-ADVANCED-PLAN.md`
  stays out of the template via the parity app-only exclusion list (same rule as
  STATE/WORKFLOW/V0.1.0/V0.2.0/V0.3.0 files): product direction ships (`ROADMAP.md`
  mirrored), session machinery does not.
- **2026-10-09 — v0.5.0 is distribution proof + Store GA, no template-surface change.** Truth-table proof lines, Store listing/WACK/submission receipts, signing docs, nightly ceilings, README table + media. No new `template.json` symbols/values; guards and matrix combos untouched.
- **2026-10-09 — Templates `0.4.5` is a policy-clean content PATCH.** v0.5.0 adds no template surface, so PATCH (not MINOR) is the standing policy — distinct from the V0.3.0/V0.4.0 convergence holds. The joint-number meet moves to the next surface-shipping version; CI still passes `-p:Version` from `templates-v*` tags; packaging fallback untouched.
- **2026-10-09 — Per-combo ceilings ride the existing nightly, not the PR path.** Deferred D2 executed as `weight-ceilings.yml` on the 02:00 UTC schedule (sibling file — the matrix job cannot host an 84-minute publish); single-config `-FailOnJump` stays the PR/main gate. Ceilings seeded from measured v0.5.0 numbers x1.15 rounded up (allon 273.7→315 … minimal 260→299); re-baseline = new file + DECISIONS reason. Both gate branches proven live (OK + BREACH paths).
- **2026-10-09 — Parity skips generated Store drafts.** `new-store-listing.ps1` output (`Store/`, git-ignored) tripped the mirror check on first run; `Store` joined `skipDirs` in both parity copies instead of deleting regenerable drafts.
- **2026-10-09 — Template-machine hygiene with parallel agents.** `dotnet new install/uninstall` entries are per-path: the ceilings script uninstalls only its own source path, never the `DevTem.Templates` package ID (a sibling worktree holds path installs). Background PowerShell jobs do not survive across sessions here — long measurements run foreground in chunks.
- **2026-10-09 — V0.5.0 work-order file is repo-only.** `docs/V0.5.0-ADVANCED-PLAN.md`
  stays out of the template via the parity app-only exclusion list (same rule as
  STATE/WORKFLOW/V0.1.0–V0.4.0 files): product direction ships (`ROADMAP.md` mirrored),
  session machinery does not.
- **2026-10-10 — Joint `0.6.0` meet: app + templates matched from now on.** v0.6.0 ships new template surface (the `slnx` symbol), so MINOR both sides per standing policy — closing the convergence arc deferred through v0.3.0–v0.5.0. Velopack `0.6.0` > `0.5.0`, NuGet `0.6.0` > `0.4.5`, both increasing.
- **2026-10-10 — WB-02 evaluation record: adopt slnx, decline framework + cpm.** `--slnx` adopted (pure file-add, proven: off-scaffolds byte-identical, on-scaffolds substitute cleanly). `--framework` declined: each TF value multiplies the matrix past the 30-minute budget — net10 stays default, retarget is a documented 3-line edit (TEMPLATE-GUIDE). `--cpm` declined with probe evidence: the engine processes bare `#if` only in recognized files (proven: `<!-- -->` unprocessed in .csproj/.txt/.xml probes, bare `#if` unprocessed in .txt) and MSBuild Condition-doubling would noise all 25 version sites in every default scaffold. TemplateSurfaceTests pins all three outcomes; re-adopting either updates tests + this log deliberately.
- **2026-10-10 — No bare `#if`/`#else`/`#endif` text in template sources except real guards.** A `//` comment in the new test file containing a bare `#if` made the engine swallow the file tail to EOF (no `#endif` ever comes); the slnx matrix combo caught it as CS1513. Template sources must keep directive-looking text out of comments/strings — or add a real guard pair.
- **2026-10-10 — init-template rename now covers the manifest + publisher.** `*.appxmanifest` joined the rewrite/scan extensions (the manifest kept template identity after renames: protocol Name, PublisherDisplayName, Identity); new optional `-Publisher` (defaults `CN=<Company>` so the placeholder never survives a rename); `-Validate` v2 checks repo/publisher/scheme/URL with negative-case matrix coverage. The `full` preset is fixed too (it shipped an invalid velopack+msix combo tripping the build guard; now AppInstaller + setup off, matching the msixapp combo).
- **2026-10-10 — Matrix builds the scaffold `.sln` explicitly.** Bare `dotnet build` trips MSB1011 once `--slnx` puts two solution files in the folder; naming the `.sln` is behavior-identical for all other combos. Template README quickstart names its files likewise (plus the slnx note).
- **2026-10-10 — Tooling incidents (process, not product).** (1) `[System.Text.Encoding]::Unicode.GetString` keeps the BOM as U+FEFF while `WriteAllText(Unicode)` adds another — scripts rewriting UTF-16 files must strip `^\uFEFF` first (triple-BOM caught by byte check). (2) `git checkout -- <file>` re-smudges LF blobs to CRLF under `core.autocrlf=true`, breaking byte-compare parity asymmetrically — restore via raw blob bytes instead, and never halfway. (3) .NET regex replacement collapses `$$` and emits stray backslashes (`\$1`, `\}`) — use plain string Replace with count checks for scaffold/matrix edits. (4) Forensics: trust hashes/counts/verdicts over eyeballing transported text (spaces vanish in some outputs) — every claim above was re-proven behaviorally (matrix, unit round-trips, scratch codes).
- **2026-10-10 — V0.6.0 work-order file is repo-only.** `docs/V0.6.0-ADVANCED-PLAN.md`
  stays out of the template via the parity app-only exclusion list (same rule as
  STATE/WORKFLOW/V0.1.0–V0.5.0 files): product direction ships (`ROADMAP.md` mirrored),
  session machinery does not.
- **2026-10-11 — Templates `0.6.2` is a policy-clean content PATCH; the joint-number meet defers one cycle.** v0.7.0 ships no new `template.json` symbols/values (a11y is default-on content: attributes, one loc key, code, tests, docs — a boolean would have no consumer and flag discipline declines it), so PATCH per standing policy, same precedent as v0.5.0 → `0.4.5`. App still MINORs (`0.7.0-beta`, feature batch). The meet resumes at the next surface-shipping version; CI still passes `-p:Version` from `templates-v*` tags; packaging fallback untouched.
- **2026-10-11 — A11y contract is static-proof + manual-protocol, not a Narrator claim.** `A11yAuditTests` enforces names/headings/Raw/live-regions headlessly (5 tests, mirrored); the audit itself caught 3 real gaps during implementation (code-labeled dialog buttons, member-element regex, unnamed status glyph). No Narrator run exists (needs an interactive desktop + human ear) — `docs/accessibility.md` carries the protocol and stays open until filed; the static contract is not presented as a substitute. HC + 200% screenshots stay manual (OS-level display changes, unsafe to automate — v0.1.0 rule); empty/error states captured from the running app via throwaway rig (deleted after).
- **2026-10-11 — Item-template sample pages carry the same a11y contract.** The matrix proved it: added pages land in scaffold `Pages/` (outside the `Templates/` scan exclusion), so ListDetails/ContentGrid/DataGrid/Page/TabView samples got names/headings plus a new `SampleSortLabel` snippet key (EN + TODO-translate ES/FR) wired through `add-page.ps1` `$wantKeys` and the sample `Strings_AreTranslated` test. Live-region asserts skip flag-dropped pages relationally (wizard without setup, Diagnostics without health) — same rule as DocsDriftTests.
- **2026-10-11 — Tooling incidents, continued.** (5) Inline shell commands strip `$variables` in transport — anything with `$` goes in a `.ps1` file, never inline. (6) Non-idempotent script edits double-apply on re-runs (duplicate XAML attributes, tripled snippet lines) — every script edit needs count-checks AND a post-run duplicate audit, not just MISS/OK lines. (7) `(?m)$` does not match before `\r\n` — anchor UTF-16 line ends with `\r?$`. (8) Code-behind keeps the full XAML name (`Foo.xaml.cs`) — resolve siblings by appending `.cs`, never `ChangeExtension`. (9) A code-behind compile error cascades into XAML `WMC0001 Unknown type` for project-local markup extensions — fix the code first before believing the XAML error.
- **2026-10-12 — Templates `0.6.3` is a policy-clean content PATCH; the joint-number meet defers one cycle.** v0.8.0 ships no new `template.json` symbols/values (SettingsExpander is default-on XAML content; telemetry is a template-only guide; booleans without consumers stay declined), so PATCH per standing policy, same precedent as v0.5.0 → `0.4.5` and v0.7.0 → `0.6.2`. App still MINORs (`0.8.0-beta`, feature batch). The meet resumes at the next surface-shipping version; CI still passes `-p:Version` from `templates-v*` tags; packaging fallback untouched.
- **2026-10-12 — Control adopt/decline record (all four gates, measured).** ADOPTED: `SettingsExpander` for the Diagnostics LOGS section (header + live count as header content, five cards + viewer in `Items`, default expanded) — zero new deps (already-referenced SettingsControls 8.2.251219, build 0/0), weight-neutral by construction (no new assemblies; single-config gate green at 273.8 MB), a11y held (audit suite green; ExpandCollapse + named header proven programmatically; both visuals captured). DECLINED: standalone `Expander` package (covered with zero new deps — a new package is unjustified); `WinUICommunity.LandingPages` 7.1.0 (third-party, Win2D native dep, predates the .NET 10/WASDK 1.8 graph); Win2D splash/icon work (no consumer left; PNG + vector-Ellipse pipeline serves). Spike lessons that stand: collapsible content lives in `SettingsExpander.Items` (Content alone never collapses — docs-confirmed); `ByName` matching hits nested same-named cards/combos (ancestor-walk to the ExpandCollapse owner); a view-gate must wrap code-shown elements as a unit (stale file-empty text leaked into live view — fixed with a wrapper panel, never an individual binding that fights code).
- **2026-10-12 — Telemetry envelope is Sentry (sample-only); AOT line unmoved.** AppCenter retired 2025-03-31, so no envelope contest: the opt-in sample (`docs/feature-guides/telemetry-sample.md`, template-only like `crash.md`) uses the in-graph Sentry SDK with the crash guide's privacy pins (DSN-gated, off by default, no-PII context) and only APIs already used in-repo. Defaults phone home never. AOT annual check: unpackaged XAML + NativeAOT still broken upstream (WinAppSDK #6394 In-Progress; trimming gaps per #2478) — annual track stays due 2027-09, no implementation.
- **2026-10-12 — Smoke harness whats-new dismiss fixed (repo-only).** The dialog button is `UpdateClose` "Close", never "OK" — the OK-only search stalled every post-bump run on the modal (v0.7.0 survived on luck + update-flow tests clearing it). Dismiss now clicks the dialog primary by AutomationId with OK fallback. Throwaway capture rigs need in-loop dialog dismissal (the dialog pops after Home loads, not just at launch).
- **2026-10-12 — App and template versions always match; the PATCH fallback is retired (maintainer rule).** Every release tags `vX.Y.Z(-beta)` + `templates-vX.Y.Z`, even for content-only template changes — the MINOR/PATCH-by-surface policy (v0.5.0 → `0.4.5`, v0.7.0 → `0.6.2`, v0.8.0 → `0.6.3`) is superseded. Enforced where future agents look: `AGENTS.md` Versioning (both copies), `ROADMAP.md` §7 rule 4 (both copies), `bump-version.ps1` header (both copies). Executed immediately: `templates-v0.6.3` (already publishing) is followed by `templates-v0.8.0` on identical content with alignment notes — NuGet chain `0.6.2` → `0.6.3` → `0.8.0` stays increasing; latest matches the app. Closed plan files (`V0.5.0`–`V0.8.0`) are historical records and are NOT rewritten.
- **2026-10-15 — V0.9.0 work-order file is repo-only.** `docs/V0.9.0-ADVANCED-PLAN.md` (+ `docs/wiki-draft.md`) stay out of the template via the parity app-only exclusion list (same rule as STATE/WORKFLOW/V0.1.0–V0.8.0 files): product direction ships (`ROADMAP.md` mirrored), session machinery does not.
- **2026-10-15 — v0.9.0 hardening verdicts: re-pinned, no behavior change.** Fixtures added (basic check/checksum-fetch timeouts, checksum-404 refusal, 30s/30min budget pins, producer-format convention); pre-existing pins verified without edits (import caps/versions, registry quoting incl. autostart `BuildRunValue`, secret-scan, Sentry PII allowlist). No `release.yml` change: it has no `basic` leg and adding one would be new behavior — the convention test is the CI-independent check. Smoke hunt: 7+1 w/ 2 transient fails → 9+1 green, then 8+1/1-fail x2 → 9+1 green x2 (occupied-desktop class, names unretained without trx); weight 273.8 MB + v0.8.0 flame carried (no product-code diff).
- **2026-10-15 — Docs IA v2 + media freeze record.** GETTING-STARTED `--slnx` row (re-time = read-through vs live tree, no fresh machine — qualified); TEMPLATE-GUIDE verified daily-only (no move); MAINTAINERS timeless tags + matched-number rule + SSH route; `why-devtem.md` rewritten from the §2 table; `wiki-draft.md` home + unpublished status; CHANGELOG `0.9.0-beta` filled + inert `## [1.0.0] - DRAFT` (release.yml exact-matches on tag); 6 shots frozen at `0.9.0-beta` (`diagnostics.png` re-captured maximized EN dark, rest carried) + `demo.gif` (8-frame app journey, 767KB). Media lessons: `window.Capture()` grabs the screen (crop + intersect overscan), title-bar Maximize + loud assert, settle pages (leaving title gone), minimize-others + restore for always-on-top overlays, re-fetch elements post-nav, analyzers bite throwaway rigs too.
- **2026-10-15 — V1.0 work-order file is repo-only.** `docs/V1.0-ADVANCED-PLAN.md` (+ `docs/marketplace-draft.md`, `docs/awesome-winui-pr.md`, `docs/video-shot-list.md`) stay out of the template via the parity app-only exclusion list (same rule as STATE/WORKFLOW/V0.1.0–V0.9.0 files): product direction ships (`ROADMAP.md` mirrored), session machinery does not.
- **2026-10-15 — v1.0 freeze record.** All §1.2 symbols + defaults frozen (`TemplateSurfaceTests` 8/8 + full matrix green; `--auth`/`--slnx` in nupkg help); engine `constraints` stay host-only by verdict (invalid combos fail at BUILD time via MSBuild guards, proven by `badupd` combos — no engine constraints added); version-reset re-proven on a probe (`bump-version -Version 0.0.1` → build 0/0). One real catch fixed: `EnsureChannelForCurrentBuild_MigratesStaleStableOnBetaBuild` hard-assumed a beta host and went red at `1.0.0` — rewritten channel-agnostic (`MigratesOncePerVersion`, both copies); the beta-only migration path re-proves on the next beta cycle. Standing rule for future tests: never assume the host channel (stable releases exist now).
- **2026-10-15 — v1.0 proof + media + kit record (with a correction).** Presets 5/5 scaffold + build 0/0, production tests 364+9 green; `AppInfo_DefaultChannelMatchesBuild` asserts Stable at `1.0.0` (the stable-default proof); smoke 9+1 green ×2 after 3 transient fails (2 unnamed + `TestToast_ProducesCard` toast-timing — occupied-desktop class); weight 273.8 MB + flame carried (no product-code diff). CORRECTION to the v0.9.0 entry above: `demo.gif` was a single static frame, not 8 frames — `System.Drawing` GIF `SaveAdd` encodes single-frame only on this stack (proven in isolation). Replaced by `demo-tour.png` (8 settled frames, 2×4, 216KB, captured at 1.0.0, visually verified); `demo.gif` deleted from both trees (history in git). Filmstrip lessons: settle = leaving-title-gone PLUS rect-stable across polls (entrance animations paint over black after the title appears); PowerShell `[int]` casts use banker's rounding (`[int]($i/2)` sent frame 3 to row 2 and frame 7 off-canvas — `Floor` fix). Version-text shots re-captured at `1.0.0` (about/settings/diagnostics); social-preview verified version-free; kit drafts unpublished. Post-1.0 triggers (not started): AOT annual due 2027-09; `.resw` on 4th-language request; file activation on named consumer; EF Core on demand; `--winappsdk` on demand.
- **2026-12-07 — v1.1 dependency currency review; no package upgrades made.** `dotnet list package --outdated` reported newer CommunityToolkit controls, Microsoft.Extensions/SQLite, Windows App SDK, Sentry, Serilog, Velopack, and related packages; `dotnet list package --vulnerable` reported no known vulnerable packages. Avoid a broad dependency refresh in this documentation/test-focused milestone because it would add compatibility changes without solving a demonstrated defect. Windows App SDK 1.8 reached end of servicing on 2026-09-24 (2.7.0 is current stable); that is a material exception, so a stable 1.1 release remains blocked until the user either authorizes a v1.1 upgrade or explicitly accepts the servicing risk. A clean vulnerability report does not imply the framework is serviced.
- **2026-12-07 — User-authorized Windows App SDK upgrade in v1.1.** The user chose to expand v1.1 beyond its original framework-free scope to replace the out-of-servicing 1.8 line with Windows App SDK 2.7.0, Microsoft's current stable release. This is the only dependency upgrade in the milestone; the app and generated-project package references must remain matched, and release is contingent on the upgraded scaffold matrix, packaging, UI smoke, publish-weight, and vulnerability checks.
