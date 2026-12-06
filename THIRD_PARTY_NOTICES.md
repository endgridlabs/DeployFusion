# Third-Party Notices

DeployFusion itself is MIT-licensed (see [LICENSE](LICENSE)). This file credits the
third-party software embedded in, bundled with, or shipped alongside DeployFusion — as
distinct from NuGet packages resolved at build time, which carry no redistribution
obligation beyond normal dependency use and are listed at the bottom for completeness.

## Embedded in PSADT.zip

`PSADT.zip` (embedded resource, generates the deployment wrapper script — shipped
exactly as published upstream, never modified) contains:

| Component | License | Notes |
|---|---|---|
| [PSAppDeployToolkit](https://psappdeploytoolkit.com/) (v3 and v4 frontends) | [LGPL-3.0](https://www.gnu.org/licenses/lgpl-3.0.html) | The deployment toolkit itself. Its `COPYING.Lesser` license file ships inside the archive unmodified. PSADT runs as a separate PowerShell/EXE process on the target endpoint rather than being statically linked into `DeployFusion.exe`, so this is aggregation, not a combined work — DeployFusion's own MIT license is unaffected. |
| [Newtonsoft.Json](https://www.newtonsoft.com/json) | MIT | JSON parsing used internally by PSADT's compiled helper binaries. |
| [iNKORE.UI.WPF.Modern](https://github.com/iNKORE-NET/UI.WPF.Modern) | MIT | Fluent-style WPF controls used by PSADT's UI dialogs (ships with per-locale resource satellite assemblies). |
| PSADT.dll, PSADT.ClientServer.\*, and bundled `System.*` BCL back-ports | MIT | PSADT's own compiled runtime and its .NET BCL polyfills for older Windows/PowerShell versions. |

## Bundled in the installer

| Component | License / Source | Notes |
|---|---|---|
| [Windows Package Manager (winget-cli)](https://github.com/microsoft/winget-cli) — `AppInstaller.msixbundle` | Microsoft, source MIT | Fetched at build time from the latest `microsoft/winget-cli` GitHub release by `Build-Msi.ps1` and bundled unmodified so the installer can silently provision WinGet on machines that don't already have it. |
| Microsoft VCLibs / Windows App Runtime — `Dependencies.zip` | Microsoft redistributable | Runtime prerequisites for the App Installer package above (x86/x64/arm64), also fetched from the same official release. These are Microsoft's standard app-runtime redistributables, meant to be bundled by third-party installers. |

## Bundled brand assets (`appicons/`)

`appicons/` ships per-application icons — including other vendors' product logos —
sourced via `Download-AppIcons.ps1` from the local Windows registry/executables or, as a
fallback, `logo.clearbit.com` / `icon.horse`. These are the respective vendors'
**trademarks**, not open-source-licensed material — there's no copyright license to
attach. They're used solely to visually identify the application being packaged (e.g.,
showing 7-Zip's own icon next to a 7-Zip deployment), which is standard nominative fair
use; no endorsement by, or affiliation with, those vendors is implied or intended. If
you're redistributing a build of DeployFusion under your own brand, review this folder
against your own trademark policy.

## Direct build-time dependencies (NuGet)

Resolved by the .NET SDK at build time, not vendored into the repo — listed here for
transparency:

| Package | License | Publisher |
|---|---|---|
| Microsoft.Identity.Client (MSAL.NET) | MIT | Microsoft |
| NuGet.Packaging | Apache-2.0 | .NET Foundation |
| Microsoft.Data.Sqlite | MIT | Microsoft |
| SQLitePCLRaw.lib.e_sqlite3 | MIT / Public Domain (SQLite core) | Community |
| Microsoft.Data.SqlClient | MIT | Microsoft |
| System.Management | MIT | Microsoft (.NET runtime) |
| System.DirectoryServices.AccountManagement | MIT | Microsoft (.NET runtime) |

---

Questions about a specific component's licensing can be opened as a
[GitHub issue](https://github.com/endgridlabs/DeployFusion/issues).
