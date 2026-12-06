# EndGrid DeployFusion 2.3.0

**Released:** December 2026 · **Upgrades from:** 2.0.1, 2.1.0 and 2.2.0 · **Platform:** Windows 10/11,
Windows Server 2019+ (x64) · **Runtime:** .NET 10 (bundled)

2.3.0 is a security release. It closes every finding of the pre-audit security review. An
approval can no longer be forged in the database. Secrets are never written to disk. The
portal server's data folder is locked down to SYSTEM and Administrators. It also fixes the
problems found while rolling 2.3 out on a production site.

Several fixes change who may write what on the portal server. **Read [Upgrading](#upgrading)
before you install it.** The full trust model is in [SECURITY.md](../../SECURITY.md).

---

## Highlights

- **Approvals are attested by SQL Server.** A server-side trigger records the login that approved
  each portal request. The worker acts only on approvals made by a person with Approve, or sealed
  by the portal or worker with a key no other application pool can read.
- **No secrets on disk.** The Intune client secret and AI key are kept for the session only and
  erased when DeployFusion closes. Unattended sign-in uses a certificate.
- **The worker signs in on its own.** *Settings → Worker certificate* creates the worker's
  certificate on the portal server. Portal requests are packaged and published to Intune with no
  admin signed in and no app left open.
- **A locked-down server.** `C:\ProgramData\EndGrid\DeployFusion` is writable only by SYSTEM and
  Administrators. The worker's work files live in a private `WorkerTemp\`.
- **Verified tools.** `IntuneWinAppUtil.exe` is checked with WinVerifyTrust and Microsoft's signing
  chain before every use.

---

## What changes for people

- **Admins on the portal server** change the settings the worker and portal use only when they run
  DeployFusion **as administrator**. Without elevation, a save applies to their own account, and
  the app says so.
- **Enter the Intune client secret once per session**, or switch unattended sign-in to a
  certificate (*Settings → Intune → certificate thumbprint*), which needs nothing re-entered.
  Secrets saved by earlier versions are removed from disk when 2.3 first starts.
- **Portal and Teams approvals** need the worker to have run once, because it creates the seal key.
  Until then, the portal asks approvers to use the desktop app.
- **Webhooks must use HTTPS.** An `http://` URL fails *Check my setup* and receives nothing.
- **Log files** written by non-elevated processes are named `Logs\DeployFusion-yyyyMMdd.<account>.log`.

---

## Security fixes

| Severity | Finding | Fix |
|---|---|---|
| Critical | `C:\ProgramData\EndGrid\DeployFusion` was writable by every local user and IIS application pool, and the SYSTEM worker reads its settings there | SYSTEM and Administrators only. The portal database has its own `Portal\` folder, and logs have a per-creator `Logs\` folder. The MSI sets the ACLs and the worker reapplies them at start |
| High | Every process on the portal server connects to SQL as `DOMAIN\SERVER$`, so any of them could forge an approval | Approval attestation: a trigger records the approving login. The worker requires a person with Approve, or an HMAC seal |
| High | `IntuneWinAppUtil.exe` was checked by subject name only, and a copy already on disk ran unchecked as SYSTEM | WinVerifyTrust, a Microsoft Corporation signer and Microsoft's code-signing CA, before every use, from a per-account folder |
| High | The worker's work files used fixed names in `C:\Windows\Temp` | Moved to `WorkerTemp\` (SYSTEM and Administrators), which is emptied at start |
| High | The Intune secret and AI key used LocalMachine DPAPI, in a file every user could read | Held in memory for the session only, under CurrentUser DPAPI with entropy, and erased at exit along with MSAL tokens. Old copies are scrubbed |
| Medium | Teams self-approval compared only the UPN local part | Compares the account AD resolves the UPN to, against both the operator and the requester |
| Medium | About 40 WQL queries used PowerShell quote-doubling | `WqlLiteral` escaping everywhere. Site code, server and console path are also escaped in generated scripts |
| Medium | SQL `TrustServerCertificate` defaulted to true | Defaults to false. *Check my setup* fails and the worker warns while it is on |
| Low | Add-on names, job app names, `http://` webhooks and AI URLs, and bare `powershell.exe`/`winget` lookups | Context-specific escaping, app name bound to the approval, HTTPS only, full System32 paths |
| Low | CI used a default-scope token and unpinned actions | Least-privilege token, SHA-pinned actions, a vulnerable-package gate, CodeQL and Dependabot |

---

## Other fixes in 2.3.0

- **Portal requests failed to submit** with *"The target table 'AuditLog' … cannot have any enabled
  triggers if the statement contains an OUTPUT clause without INTO clause"*. The audit insert now
  uses `OUTPUT … INTO`, which works alongside the attestation trigger.
- **Settings could not be saved when the SCCM connection test failed to run**, for example with
  *"Method not found: … WqlConnectionManager.Connect"*. Save now offers *Save Anyway* instead of
  discarding every change, including a newly entered client secret.
- **Builds no longer ship stub SCCM libraries.** `Build-Msi.ps1` refuses to package when the
  Configuration Manager console is not found, instead of silently compiling against the in-repo
  stubs, which produced an installer whose SCCM features failed at runtime. The console under
  `E:\ConfigMgr\AdminConsole\bin` is now detected, and `$env:AdminConsoleBinPath` overrides it.
- **MSI installers kept an EXE uninstall command.** When WinGet serves an MSI for an app the
  known-app table lists as an EXE (Google Chrome), the worker and Bulk Import now take the MSI's own
  uninstall (by product code) along with its `/qn` install switch.
- **What's new** shows the 2.3.0 highlights once after the upgrade.

---

## Upgrading

1. **Back up** `C:\ProgramData\EndGrid\DeployFusion\portal.db` (or `...\Portal\portal.db`) and any
   edited `appsettings.json` for the portal and worker.
2. **Re-run the SQL security script** against the DeployFusion database, as a sysadmin:
   `Scripts\DeployFusion-SqlSecurity.sql`, or the *Deploy Fusion Security Configuration* tool. It
   adds two columns and the `trg_AuditLog_AttestDecision` trigger. **Until it has run, the worker
   refuses every portal job** and says so. Needs SQL Server 2016 SP1 or later.
3. **Install the MSI** over the previous version, with the same properties:
   ```powershell
   # Portal server (desktop app + IIS portal + worker service)
   msiexec /i EndGridDeployFusion-2.3.0.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion

   # Admin workstations
   msiexec /i EndGridDeployFusion-2.3.0.msi ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion
   ```
4. **Let the worker start.** At start it repairs folder permissions, moves the portal database to
   `...\DeployFusion\Portal\`, creates the decision seal key for the `DeployFusionPortal` app pool
   (set `Worker:PortalAppPool` if yours differs), and deletes any secret left in the machine-wide
   settings file.
5. **Set up the worker certificate** on the portal server. Run DeployFusion **as administrator** and
   go to *Settings → Worker certificate → Create certificate…*. Upload the `.cer` to your app
   registration (*Certificates & secrets*), then click *Test sign-in & restart worker*. Details are
   in [INTUNE_CERTIFICATE_SETUP.md](../INTUNE_CERTIFICATE_SETUP.md).
6. **Rotate the Intune client secret** if 2.2 or earlier saved one. Any local account could decrypt it.
7. **Turn off "Trust server certificate"** (*Settings → Enterprise database*) once SQL Server
   presents a certificate your machines trust.
8. **Run *Settings → Check my setup*** (or `deployfusion doctor`) on the portal server. Expect no
   failures under *Data folder permissions* and *SQL certificate*.

---

## Downloads and verification

| File | Use |
|---|---|
| `EndGridDeployFusion-2.3.0.msi` | **The installer.** Use it for every install: SCCM/Intune, silent, and by hand |
| `EndGridDeployFusion-2.3.0-Setup.exe` | Branded setup wrapper. Prefer the MSI (see *Known issues*) |
| `SHA256SUMS.txt` | SHA-256 checksums of both files |
| `DeployFusion-EndGrid-CA.cer` | Public certificate of the EndGrid Labs signing CA, for internal trust |

```powershell
Get-FileHash .\EndGridDeployFusion-2.3.0.msi -Algorithm SHA256   # must match SHA256SUMS.txt
Get-AuthenticodeSignature .\EndGridDeployFusion-2.3.0.msi        # Valid where the EndGrid CA is trusted
```

---

## Known issues

- **`Setup.exe` may stop at start-up** with "Failed to initialize theme" (WiX 5 bootstrapper).
  Install with the MSI, which has the full setup UI.
- **Desktop bulk batches** (not portal requests): a Package Admin with direct SSMS access can still
  approve a batch. This is closed in Stage 2 (stored procedures).
- Approval attestation trusts SQL Server and the portal server's SYSTEM and Administrators.
- A decision that really was approved can be replayed, re-running the same approved request.
- The desktop app on the portal server asks for the client secret again after it is closed. This is
  by design. The worker, which does the unattended work, uses its own certificate.

---

## Documentation

[Documentation index](../README.md) · [Portal quick-start](../PORTAL_QUICKSTART.md) ·
[Intune certificate](../INTUNE_CERTIFICATE_SETUP.md) · [Security groups](../SECURITY_GROUPS.md) ·
[Worker troubleshooting](../WORKER_TROUBLESHOOTING.md) · Earlier releases:
[2.2.0](RELEASE_NOTES_2.2.0.md), [2.1.0](RELEASE_NOTES_2.1.0.md)
