# Support and known limitations

This page describes the evidence available for the DevTem reference app and
the generated project template. It is not a runtime guarantee for an app after
its owner changes the generated source. Evidence was reviewed on 2026-12-08;
manual gates below remain open until their listed evidence is recorded.

## Platform and architecture

| Area | Declared target | Evidence in this review | Limitation |
| --- | --- | --- | --- |
| Windows | `net10.0-windows10.0.19041.0`; README minimum is Windows 10 build 19041 | Automated checks run on Windows 11 Pro build 26300 | The minimum Windows build has not been runtime-tested here |
| x64 | Configured and the primary release runtime | Windows App SDK 2.7.0 Debug build passed with 0 warnings/errors; unit tests passed (391 passed, 1 skipped); UI smoke passed (9 passed, 1 skipped); public NuGet consumer generated-project tests passed (365 passed, 9 skipped); main .NET 10 matrix and weight gate passed | Runtime validation is on this Windows 11 host; minimum Windows version and ARM64 runtime remain untested |
| x86 | Configured in the project and solution | Windows App SDK 2.7.0 Debug build passed with 0 warnings/errors | Runtime not tested |
| ARM64 | Configured in the project and solution | Windows App SDK 2.7.0 Debug build passed with 0 warnings/errors | No ARM64 device or runtime validation was available |
| .NET | .NET 10 target | App and generated project target .NET 10 | This machine used SDK 11.0.100; the .NET 10 SDK itself was not installed |

The project also sets `TargetPlatformMinVersion` to Windows 10 build 17763,
while its target framework and public README use build 19041. Until a
minimum-version runtime test resolves that difference, use Windows 10 build
19041 as the documented target and do not infer support for earlier builds.
The Windows App SDK is Microsoft-supported only on Windows releases that are
still within their own lifecycle. Windows 10 Home and Pro reached end of
support on 2025-10-14; LTSC editions follow their separate lifecycles. The
19041 target is a compatibility declaration, not a claim that every Windows
10 edition remains serviced. See the [Windows 10 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro).

## Framework servicing

The published 1.0.0 app uses Windows App SDK 1.8.260804001; its servicing ended
on 2026-09-24. At the user's direction, the 1.1.0 candidate and generated
template now target Windows App SDK 2.7.0. Microsoft's
[release-channel servicing table](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-channels)
lists 2.7.0 as the current stable release, with servicing through 2027-04-29;
see the [2.7.0 release notes](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-notes/windows-app-sdk-2-0?pivots=stable#version-270).
The SDK upgrade is a major framework change. Local build and test results are
recorded below and in the changelog; they do not prove runtime compatibility
on the minimum Windows version or across all architectures. The upgraded
dependency audit (`dotnet list package --vulnerable`) reported no known
vulnerable packages; this does not replace runtime or servicing checks.

## Distribution and updates

| Path | Evidence level | Remaining limit |
| --- | --- | --- |
| NuGet `DevTemWinUI3.Templates` / `dotnet new` | Public 1.1.0 package page and version index verified; installed from NuGet, scaffolded, built with 0 warnings/errors, and generated tests passed (365 passed, 9 skipped). `DevTem.Templates` 1.0.0 remains a separate historical listing. | Visual Studio's New Project presentation is a separate manual check |
| GitHub template | Full 22-combination matrix and mirror parity (248 files) passed on Windows App SDK 2.7.0 | The generated app owner maintains their copy; template updates do not flow into it automatically |
| Portable / Velopack | x64 installer and stable feed were published for 1.0.0 | A fresh install, update, rollback, and uninstall lifecycle was not repeated for this candidate |
| `--updates basic` / `none` | Scaffold and build paths are covered by the template matrix | No live GitHub-feed update was exercised in this review |
| MSIX / AppInstaller / Store | Windows App SDK 2.7.0 MSIX dry-run and preflight passed with a test publisher | WACK is installed but was not run: no production publisher/signing identity was available. Store certification and a real packaged install/update/uninstall were not performed |

The NuGet package is the `dotnet new` distribution and uses the same template
engine as Visual Studio; it is not a VSIX. Visual Studio Community 2026
18.12.1 is installed, but the New Project dialog presentation has not yet
been manually reviewed or captured.

## Remaining manual gates

| Gate | Owner | Reason | User impact | Next evidence |
| --- | --- | --- | --- | --- |
| Windows 10 build 19041 runtime | Maintainer | Current runtime checks were on Windows 11 build 26300 | Minimum-OS compatibility remains unverified | Run the app and representative install/update flow on a clean Windows 10 19041 environment |
| Narrator | Maintainer + human reviewer | Automated audits cannot judge spoken names, order, or interruption quality | Assistive-technology experience is not yet validated | Follow the Narrator protocol in `Templates/Project/docs/accessibility.md` and record dated notes |
| High contrast and 200% scaling | Maintainer | Requires interactive OS display settings; no screenshots were captured | Visual and text scaling behavior at these settings is unverified | Capture the accessibility matrix and note OS build, theme, scale, size, and language |
| Visual Studio New Project | Maintainer | Visual Studio 2026 is installed, but its dialog was not manually checked | IDE title/description/icon rendering and first-run project path are not confirmed | Install the candidate package in VS, verify title/description/language/icon and generated output, and retain screenshots |
| WACK / Store install lifecycle | Maintainer with production publisher identity | WACK is installed; no production signing or Store publisher identity was available for a valid package run | Store certification and installed-package lifecycle behavior are unverified | Build and sign with the real publisher identity, run WACK, then record install/update/data-retention/uninstall results |

## Accessibility evidence

The source-level accessibility contract is covered by automated audits for
names, headings, keyboard order, and live-region wiring. It is not a
substitute for assistive-technology review. A human Narrator pass, high
contrast screenshots, and 200% scaling screenshots remain open manual
validation items; no such evidence is claimed here. Follow
[`accessibility.md`](../Templates/Project/docs/accessibility.md) and attach
the dated results before describing those checks as complete.

## Consumer feedback and privacy

As of 2026-12-07, the repository had no GitHub issues or Discussions to triage
for this milestone. No independent NuGet feedback or direct consumer reports
were available in this review, so this is not evidence that no users have
friction. The template does not enable usage telemetry by default; optional
crash reporting remains DSN-gated.

## Release checks

For each release, verify the current `main` CI run, the tagged app and NuGet
package workflows, the published package metadata, and the final nupkg from a
consumer scaffold. Do not describe a matrix build or MSIX preflight as proof
of a real install, Store certification, or accessibility review.
