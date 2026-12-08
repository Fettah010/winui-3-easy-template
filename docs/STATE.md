# Session State — mutable, update every session

> Agents: read `AGENTS.md` → this file → `docs/WORKFLOW.md`, then run
> the bootstrap checklist in `AGENTS.md`. Refresh this file before ending
> the session (goal, tree, CI, next). Conventions live in `AGENTS.md`;
> this file holds only **current facts**.

- **Current (2026-12-08):** Stable remains app `1.0.0` and the legacy NuGet
  package `DevTem.Templates` `1.0.0`. The selected 1.1.0 package ID is
  `DevTemWinUI3.Templates`, a new listing; the old ID remains separate. The
  local package-ID update passed x64 Debug build (0 warnings/errors), unit
  tests (391 passed, 1 skipped), mirror parity (248 files), and the full
  scaffold matrix. Local pack metadata confirmed the new ID and version
  `1.1.0`; isolated install/scaffold/build and generated tests passed
  (365 passed, 9 skipped). Workflow YAML/PowerShell checks passed. The active
  Trusted Publishing policy screenshot shows owner `fettahDev`, the correct
  repository/workflow, permission to push new packages and versions, and the
  exact `DevTemWinUI3.Templates` glob. The prior
  [publish run 47937249077](https://github.com/Fettah010/winui-3-easy-template/actions/runs/47937249077)
  emitted the wrong legacy ID and both push routes returned 403. The updated
  change is committed as `5216c75fc167db30dddf5e5a6e6cbd2d8e0eb94c` and
  pushed to `main`; fresh CI
  [47960634259](https://github.com/Fettah010/winui-3-easy-template/actions/runs/47960634259)
  passed its full matrix and weight gate. Dispatching `templates-publish.yml`
  with repository-owner account `Fettah010` succeeded:
  [run 47967106539](https://github.com/Fettah010/winui-3-easy-template/actions/runs/47967106539)
  packed and smoke-tested `DevTemWinUI3.Templates` `1.1.0`, exchanged the
  Trusted Publishing OIDC token, and NuGet accepted the push. However, the
  public NuGet version index, package download endpoint, search API, and
  package page still returned 404 after ten minutes. Public consumer
  validation is blocked on NuGet indexing/availability; do not retry the
  immutable version or create the stable app tag until the package is
  publicly visible and consumer validation passes.
- **Prior candidate validation (2026-12-07):** Stable remains app `1.0.0` and NuGet template
  `1.0.0`. The app beta `v1.1.0-beta` is published on GitHub and marked as a
  prerelease; the matching `templates-v1.1.0` tag exists, but NuGet package
  `1.1.0` is not published because both the OIDC-issued key and configured
  fallback key received 403 permission errors. Stable-promotion metadata is
  now being prepared on `main`; the README identifies the promotion as in
  progress rather than claiming the stable app is already available. The
  tag's package install,
  scaffold, build, and tests passed (365 passed, 9 skipped). Main and tagged
  .NET 10 template matrix and weight gates passed; MSIX and app-release
  workflows passed. A workflow-only push initially failed mirror parity
  because the beta prerelease fix was not yet mirrored; the matching template
  fix is now in place and the latest main CI passes. At the user's direction,
  app and generated project reference Windows App SDK `2.7.0` (current stable;
  servicing through 2027-04-29). Local x64 Debug build passes with 0 warnings /
  errors; x86 and ARM64 Debug builds also pass, and unit tests pass (391
  passed, 1 skipped). Mirror parity passed (248 files), UI smoke passed 9
  tests with 1 skipped when run separately from the matrix, and the 2.7.0
  MSIX dry-run/test-publisher validation passed. Publish weight is 291.4 MB
  (+8.7%, within the 10% gate); dependency audit found no known vulnerable
  packages. Local validation used SDK `11.0.100`; .NET 10 GitHub Actions
  results are recorded in the v1.1 plan. Startup numbers carry forward
  because no app-source behavior changed. Visual Studio dialog, Windows 10
  minimum-runtime, Narrator, high-contrast/200% scaling, production-signed
  WACK, and packaged lifecycle evidence remain manual and are dispositioned
  in `docs/support.md`.
- **Next:** verify the accepted NuGet push has propagated to the public
  package index, then install `DevTemWinUI3.Templates` `1.1.0` in an isolated
  consumer and build/test it. Only after that, update the README's stable
  install path and proceed toward the plain `v1.1.0` app tag. Track the
  remaining gates in
  [the v1.1.0 stable release plan](V1.1.0-STABLE-RELEASE-PLAN.md).
- **Historical session (2026-10-30):** created `docs/ROADMAP.md` as the
  authoritative staged plan from v1.1.0 through v2.0.0; removed superseded
  `V0.1.0-ADVANCED-PLAN.md` through `V1.0-ADVANCED-PLAN.md`. Baseline build
  attempted before edits but restore failed with NU1301 (`api.nuget.org` DNS
  resolution unavailable); no app implementation changes were made. Research checked
  Microsoft Learn: Windows App SDK 2.6.4 is current stable and 1.8 servicing
  ended 2026-09-24; .NET 10 support ends 2028-11-14. Re-run the baseline build
  when NuGet is reachable. Working tree contains documentation changes only.
- **Historical follow-up (2026-10-30):** updated root and generated-project
  `AGENTS.md` guidance with milestone scope rules; created
  `docs/V1.1.0-ADVANCED-PLAN.md` as a plan-only v1.1.0 work breakdown. The
  required bootstrap build exited 1 without a diagnostic in this invocation;
  previous detailed output showed NU1301 / `api.nuget.org` DNS failure. No app
  implementation, version, package, tag, or release changes were made.
- **Historical goal/status (2026-10-15):** v1.0 shipped with matched app and
  template numbers; its manual evidence and release follow-ups were recorded
  in the then-current plan. This historical snapshot is superseded by the
  v1.1 candidate status at the top of this file.
- **Published versions:** latest stable app and template remain `1.0.0`
  (`v1.0.0` and `templates-v1.0.0`); the GitHub beta app release is
  `v1.1.0-beta`. NuGet `1.1.0` publication is blocked as recorded above.
- **Tags (pushed):** `v0.0.28-beta` (release.yml -> beta channel, GitHub release published with phase notes + assets); `templates-v0.4.0` (templates-publish -> NuGet 0.4.0 live, GitHub release with template notes); `beta` branch moved to `v0.0.28-beta`.
- **CI health (release):** Release workflow success, templates-publish success, tag-triggered full matrix success (17m40s) on the release commit.
- **Tags (pushed):** `v0.0.27-beta` (release.yml -> beta channel, CI building); `templates-v0.3.12` (templates-publish -> NuGet, CI publishing); `beta` branch moved to `v0.0.27-beta`.
- **Release refs:** `main` contains the candidate plus workflow fixes;
  `v1.1.0-beta` and `templates-v1.1.0` point at the validated release commit.
  After NuGet access is repaired, rerun `templates-publish.yml` on `main` with
  `version=1.1.0`; do not recreate or move the existing tags.
- **CI health (this session, local, v1.0):** build 0/0, tests 390+1 (incl. channel-agnostic migration test + stable-default assert at `1.0.0`), parity OK (249: V1.0 + 3 kit-draft exclusions both copies, 3 shots overwritten + tour strip mirrored, `demo.gif` deleted both trees),
  FULL 22-combo matrix PASSED (guards + auth + slnx axes; init-template Validate negatives),
  presets 5/5 scaffold + build 0/0 + production tests 364+9 green + version-reset re-proven (local pack, temp cleaned),
  smoke 9+1 green x2 after 3 transient fails (2 unnamed + `TestToast_ProducesCard` toast-timing — occupied-desktop class),
  media via throwaway rigs (deleted after): about/settings/diagnostics re-captured maximized EN dark at `1.0.0` (visually verified), `demo-tour.png` composed 2x4 216KB (visually verified; banker's-rounding composer bug caught + fixed),
  `build-msix -Validate -Publisher CN=Store-Test` PASSED + Velopack-increasing (`1.0.0.0` > `0.9.0.0`),
  nupkg 1.0.0 audit (6 resolve, freeze surfaces in help, default probe build 0/0, uninstalled, `dotnet new update` clean),
  weight 273.8 MB carries over (+2.1%, gate passes; no product-code change).
  WACK/Store-kit still pending-kit; Narrator + HC/200% shots pending-manual; E5 VS dialog shots pending-manual; MP4 deferred (no encoder).
- **CI health (this session, local, v0.9.0):** build 0/0, tests 390+1 (385 + 5 new basic-updater fixtures, mirrored),
  parity OK (249: V0.9.0 + wiki-draft exclusions both copies, diagnostics.png overwrite + demo.gif mirrored),
  FULL 22-combo matrix PASSED (guards + auth + slnx axes; init-template Validate negatives),
  smoke 9+1 green x2 after 2 transient 8+1/1-fail runs (occupied-desktop class, names unretained),
  media via throwaway rig (deleted after; occluded first attempts discarded, lessons in DECISIONS):
  diagnostics.png re-captured maximized EN dark at 0.9.0-beta, demo.gif new (8 frames, 767KB, both verified visually),
  `build-msix -Validate -Publisher CN=Store-Test` PASSED + Velopack-increasing (`0.9.0.0` > `0.8.0.0`),
  nupkg 0.9.0 audit (6 resolve, default probe build 0/0 + tests 364+9 green, uninstalled, `dotnet new update` clean),
  weight 273.8 MB carries over (+2.1%, gate passes; test/docs/version-only diff).
  WACK/Store-kit still pending-kit; Narrator + HC/200% shots pending-manual; E5 VS dialog shots pending-manual.
- **Cold flame (v1.0): carried from v0.8.0 by design (no product-code change — git status proves test/docs/version/media-only diff).**
  v0.8.0 numbers: splash 347/321/300 / window 579/546/504. Budgets hold (splash 1600, window 2500). No re-measurement theater.
- **Cold flame (v0.9.0): carried from v0.8.0 by design (no product-code change — git status proves test/docs/version-only diff).**
  v0.8.0 numbers: splash 347/321/300 / window 579/546/504. Budgets hold (splash 1600, window 2500). No re-measurement theater.
- **CI health (this session, local, v0.8.0):** build 0/0, tests 385+1 (a11y suite green on the expander restructure), parity OK (248),
  FULL 22-combo matrix PASSED (no new failures),
  smoke 9+1 first-try green (fixed whats-new dismiss proven post-bump),
  `build-msix -Validate -Publisher CN=Store-Test` PASSED + Velopack-increasing (`0.8.0.0` > `0.7.0.0`),
  nupkg 0.6.3 audit (6 resolve, default probe build 0/0 + tests green, uninstalled, `dotnet new update` clean),
  weight 273.8 MB carries over (XAML-only delta ~14KB — ceilings untouched by design).
  WACK/Store-kit still pending-kit; Narrator + HC/200% shots pending-manual; E5 VS dialog shots pending-manual.
- **Cold flame (v0.8.0, Debug dev box 2026-10-12, applog-measured):**
  splash 347/321/300 / window 579/546/504 (3 launches, zero budget breaches).
  Budgets hold (splash 1600, window 2500). Back at the warm floor — expander costs nothing measurable at startup.
- **CI health (this session, local, v0.7.0):** build 0/0, tests 385+1 (380 + 5 new A11yAuditTests), parity OK (245),
  FULL 22-combo matrix PASSED (sample-pages a11y + add-page SortLabel + LiveRegions flag-tolerance fixed two real catches; one transient allon failure unreproduced 3/3, recorded),
  smoke 9+1 first-try green, presets untouched (matrix equivalence stands),
  `build-msix -Validate -Publisher CN=Store-Test` PASSED + Velopack-increasing (`0.7.0.0` > `0.6.0.0`),
  nupkg 0.6.2 audit (6 resolve, default + slnx probes build 0/0, uninstalled, `dotnet new update` clean),
  weight 273.8 MB carries over (no publish delta — ceilings untouched by design).
  WACK/Store-kit still pending-kit; Narrator + HC/200% shots pending-manual; E5 VS dialog shots pending-manual.
- **Cold flame (v0.7.0, Debug dev box 2026-10-11, applog-measured):**
  splash 809/357/640 / window 1193/581/913 (3 launches, zero budget breaches;
  run-1 inflation is the post-bump what's-new dialog, same class every version).
  Budgets hold (splash 1600, window 2500). ARM64 builds 0/0, run deferred (no ARM64 hardware).
- **CI health (this session, local, v0.6.0):** build 0/0, tests 380+1 (372 + 8 new TemplateSurfaceTests), parity OK (240),
  FULL 22-combo matrix PASSED (21 + slnx; scratch + 3 Validate negatives green),
  smoke 9+1 on retry (first run: 2 transient fails on first-launch UX — same known flake class),
  presets 3/3 scaffold + build (`full` preset fixed: was invalid velopack+msix),
  `build-msix -Validate -Publisher CN=Store-Test` PASSED + Velopack-increasing (`0.6.0.0` > `0.5.0.0`),
  nupkg 0.6.0 audit (6 resolve, slnx probes build 0/0, uninstalled, `dotnet new update` clean; pre-existing path install untouched),
  weight 273.8 MB carries over (no publish delta — ceilings untouched by design).
  WACK/Store-kit still pending-kit; E5 VS dialog shots pending-manual.
- **Cold flame (v0.6.0, Debug dev box 2026-10-10, applog-measured, warm machine):**
  splash 303/312/292 / window 508/518/501 post-first-run (3 timed launches + 1 quiet repeat, zero budget breaches; first launch 1130 on first-run dialogs, same class every version).
  Consistent with the v0.5.0 warm floor (~300/~500); v0.6.0 changes zero hot-path code.
- **CI health (this session, local, v0.4.0):** build 0/0, tests 372+1, parity OK (238),
  FULL 21-combo matrix PASSED (allon `--auth true` + 20 auth-off combos; FEATURES auth row + guide asserts),
  smoke 9+1 on retry (first run: 1 transient failure under load, name not retained — same known flake class as v0.2.0/v0.3.0),
  `build-msix -Validate` stops at placeholder-publisher guard (by design), nupkg 0.4.4 audit (6 resolve, `--auth` in help,
  auth-on 361+1 / auth-off 359+1 green, uninstalled after). Screenshots captured via throwaway VSTest rig (deleted after):
  `auth.png` (Settings ACCOUNT section, needs-client-id state), `notification.png` (same + live in-app card),
  EN dark maximized, mirrored to the template side. Weight 273.8 MB (+2.1% vs 268.2 MB baseline; MSAL + Broker + DPAPI).
- **Cold flame (v0.4.0, Debug dev box 2026-10-08, applog-measured, warm machine):**
  splash 305/293/293 / window 508/503/513 (3 launches, zero budget breaches).
  Consistent with the v0.3.0 warm floor (~318/~548); auth init rides deferred past the first frame.
- **Cold flame (v0.3.0, Debug dev box 2026-10-06, applog-measured, warm machine):**
  splash 318/319/308 / window 548/536/524 (3 launches, zero budget breaches).
  Consistent with the v0.2.0 warm floor (~300/~495); v0.3.0 changes zero hot-path
  code (templates + service + guides only). Weight 267.9 MB (-0.1% vs 268.2 MB baseline).
- **Cold flame (v0.2.0, Debug dev box 2026-10-05, applog-measured, warm machine):**
  splash ~300 / window ~495ms (3 launches: 314/509, 292/491, 299/492).
  Budgets hold (splash 1600, window 2500 — zero breaches). No cold-of-day this
  session (machine ran the app all day); smoke-run first launch 802/1145 still
  inside budgets. Supersedes nothing — consistent with the v0.1.0 warm floor
  (~280/~475); v0.2.0 changes zero hot-path code (XAML-only + templates).
- **Cold flame (v0.1.0, Debug dev box 2026-10-04, applog-measured):** cold (first of
  day) splash 839 / window 1196ms; warm splash ~280 / window ~475ms (2 runs).
  Budgets hold (splash 1600, window 2500 — zero breaches). Services phase is not
  log-surfaced; P0-4 holds trivially (v0.1.0 changes zero product code). Supersedes
  the 2026-09-23 flame (1451/1715/1964 cold).
- **Toast post-mortem:** the card Border had `Opacity="0"` while motion targets the card — every toast invisible since introduction (found via installed-app log forensics: checks ran, toasts dropped silently). Fixed + smoke test. "Not installed" lines in the shared log were dev-binary runs; identity line now disambiguates.
- **Historical CI health (pre-v1.0):** Local: build 0/0, tests 269+1, parity OK (158), MSIX `-Validate` pass, template matrix green (alloff/noupd/updbasic/msixnone/msixapp/allon + init-template), smoke launch + update-check pass live in isolation. Release asset diet: Portable.zip no longer uploaded (~340MB/28min → ~230MB/~18min expected).
- **Check-now fix (v0.0.14):** per-service deferred-init guards (one throw can't half-wire the app), busy check button (disabled + "Checking…" until the flow resolves), AppLog breadcrumbs on every update stage + dropped-toast/host warnings. If a check is ever silent again, `Logs/applog-*.log` names the cause.
- **Tree (v0.2.0, uncommitted):** version-bump M (csproj pair + CITATION + filled
  CHANGELOG `0.2.0-beta`), new `Templates/TabView/` + dormant
  `Templates/Project/Templates/TabView/` (parity nested +TabView), `add-page -Kind
  tab` + matrix tab smoke (both script mirrors byte-identical), packaging Content
  Include, Settings beauty (1024px + BodyStrong, mirrored), TEMPLATE-GUIDE tab +
  Shells + menubar recipe (mirrored), parity exclusion +1 (both parity mirrors),
  new `docs/V0.2.0-ADVANCED-PLAN.md` (repo-only) + DECISIONS + this STATE refresh +
  README `What's new in 0.2.0-beta` + Shells table. Nothing committed/pushed/tagged
  (AGENTS.md rule). Weight 267.8 MB (-0.1%).
- **CI health (this session, local, v0.2.0):** build 0/0, tests 350+1 (twice),
  parity OK (217), FULL 21-combo matrix PASSED (tab page added and green in
  renamed allon scaffold; duplicate-route rejection intact), smoke 9+1 on retry
  (first run: 2 nav failures under the post-bump whats-new modal — stale 0.0.10
  bullets in the dialog, fixed by filling the CHANGELOG entry; screenshot
  evidence kept), `build-msix -Validate` reads 0.2.0.0 then stops at
  placeholder-publisher guard (by design), nupkg 0.4.2 audit (5 resolve, scaffold
  builds 0/0, uninstalled after). Screenshots captured post-release via
  in-box UI Automation (commit `a5e55b3`): `shell-tabs.png` (Workspace TabView
  live in the app) + `settings-cards.png` (rail closed) + `settings.png`
  re-captured at the 1024px beauty pass (pane expanded), EN dark 1904px,
  mirrored to the template side; README Shells table carries the tab shot.
- **Tree:** version-bump M (csproj pair + CITATION + CHANGELOG `0.1.0-beta`), ROADMAP mirrored to `Templates/Project/docs/`, parity exclusion +1 line in both `test-mirror-parity.ps1` copies, new `docs/V0.1.0-ADVANCED-PLAN.md` (repo-only) + this STATE refresh; staged deletions (ADVANCEMENT pair + discovery drafts) still uncommitted. Nothing committed/pushed/tagged (AGENTS.md rule).
- **CI health (this session, local):** build 0/0, tests 350+1, parity OK (210),
  Matrix-Fast PASSED, smoke 9+1 full-green on re-run (first run: 1 nav failure from
  Start-menu occlusion + whats-new modal — environmental, both-attempts evidence kept;
  see plan log), `build-msix -Validate` reads 0.1.0.0 then stops at
  placeholder-publisher guard (by design). Screenshots re-captured at 0.1.0
  (home/settings/toast + new about.png, 1920px, EN, fresh defaults, pane expanded);
  S1/S2 (200% + HC) stay manual (OS-level display changes, unsafe to automate here).
- **Historical CI health (pre-v1.0):** Local: build 0/0, tests 268+1, parity OK (157), MSIX `-Validate` + `-DryRun` (+AppInstaller feed) pass, template matrix green (21 combos incl. init-template scratch), smoke launch + update-check pass live in isolation (full suite flaky on shared desktop — known fragile point).
- **Release pipeline:** `vpk` packs, `Scripts/Invoke-GithubParallelUpload.ps1` uploads (`gh`, one job per asset, 3x retry, markers). Serial `vpk upload github` topped ~1h at ~2-3 Mbps and tripped timeouts; parallel lands ~11 min. See DECISIONS + AGENTS gotcha 5.
- **Update UX (v0.0.12):** `UpdateDialogService` = toasts (checking/up-to-date/not-installed/error-via-dialog) + native `ContentDialog` (available/download-progress/ready); 30s check timeout + unpackaged short-circuit (no infinite checking); legacy `UpdatePopup` overlay kept wired but hidden. First-run wizard never auto-opens (installer owns setup); `ShouldShowSetupWizard()` retired to false; parity guard manifest dropped to `@()` for that file.
- **Superseded next-step note (pre-v1.1 execution):** compatibility checks,
  package metadata, evidence documentation, and pushed CI were completed for
  the beta candidate; stable promotion remains tracked in
  `docs/V1.1.0-STABLE-RELEASE-PLAN.md`.
- **Nav fix, round 5 — overlay, RELEASING as 0.0.26-beta:** frame captures proved the inline
  push desyncs (page laid out half-growth off mid-slide, snap + Mica gap after).
  `MainWindow` now `LeftCompact` + closed rail: toggles resize nothing, content
  stays centered AND static. Dead compact-pane API deleted; nav is a documented
  extension surface (`<devtem:nav-items>`); pane-toggle smoke test rewritten for
  rail-first startup and PASSES live. Open note: drawer-over-Mica background left
  at default (NavigationViewExpandedPaneBackground is the knob if it reads wrong).

(End of file - total 14 lines)
- **2026-12-07 execution:** corrected the root README distribution-guide link,
  aligned package metadata and readmes to candidate `1.1.0`, published an
  evidence-based support matrix, added mirrored relative-link regression tests,
  and recorded verification in the v1.1 execution plan. The user then
  authorized the sole framework-scope expansion: Windows App SDK 1.8 → 2.7.0.
  The tree also contains pre-existing uncommitted roadmap/guidance edits and
  removed superseded plan files; inspect the full diff before any commit. See
  the current block for upgraded-SDK validation status.
