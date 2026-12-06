# DeployFusion Security & Trust Model

_This documents what DeployFusion's controls do and do not protect against, so deployments
can be planned around the real boundaries. Last updated 2026-11-19 (v2.3.0 security hardening)._

## Summary

DeployFusion is a **desktop client** that automates SCCM and Intune operations using the
operator's (or a configured service principal's) credentials. Its in-app controls — roles,
approvals, audit — govern the **workflow**, not the platform: SCCM RBAC and Entra ID app
permissions remain the authoritative enforcement layer underneath.

## RBAC (in-app roles)

- Roles come from **AD security group membership** (Super Admin / Package Admin / Approver /
  Read Only), resolved from the logon token at startup
  (`DeployFusion.Core/RoleGroups.cs`). Full model and rollout:
  [docs/SECURITY_GROUPS.md](docs/SECURITY_GROUPS.md).
- **No group, no access.** Enterprise users in none of the groups cannot open the app. There
  is no implicit Admin anywhere. Local and built-in groups are never honoured.
- **Fail-closed:** if membership cannot be read, the session drops to Read Only and the UI
  says so. Role resolution results are written to the security log.
- **Trust boundary:** the same groups are granted matching SCCM roles and SQL database roles
  (`Setup/Security/`), so the platform enforces the boundary too, not just the WPF client.
  Stage 1 gaps: Package Admins hold `UPDATE` on `AuditLog`, so could approve via SSMS, and
  `AuditLog.Operator` is client-supplied. For **portal requests** both are closed in 2.3 by
  approval attestation (below): the worker builds nothing unless the SQL server itself recorded
  an approver holding Approve, or the decision carries the portal's seal. For desktop bulk
  batches, Stage 2 (stored procedures with server-side group checks) remains the plan.
- Treat SCCM security roles and the Entra app registration's Graph permissions as the
  real ceiling; keep them least-privilege.

## Approvals

- In Enterprise mode, **bulk deletes always require approval**; bulk deploys require it when
  "Require approval before deploy" is on. Single-app actions never do (by design).
  See `ApprovalPolicy` in DeployFusion.Core.
- Approval claims are **atomic** (`UPDATE … WHERE Status='PENDING'`), so two approvers
  cannot both execute the same batch.
- The requester cannot approve their own request (self-approval block).
- Approvers hold no SCCM rights; their approvals execute on the requester's machine.
- Approvals/rejections are recorded in the audit DB and mirrored to the Windows Event Log
  (source `DeployFusion`, Application log) for SIEM collection.
- Teams interactive approval writes decisions through the shared SQL DB; unknown or
  duplicate decisions are ignored (see docs/TEAMS_APPROVAL_SETUP.md).

## Secrets

| Secret | Storage | Scope |
|---|---|---|
| Intune client secret | **Not stored.** Held in memory for the session, DPAPI-encrypted (`CurrentUser`, DeployFusion entropy), and erased when the app closes | this Windows session only |
| AI API key (BYOK) | same | same |
| Graph sign-in tokens | MSAL's in-memory cache; accounts and tokens removed when the app closes | this process only |
| Certificate private key (unattended sign-in) | Windows certificate store; DeployFusion stores only the thumbprint | the store's own ACLs |
| Decision seal key | `%ProgramData%\EndGrid\DeployFusion\Keys\decision-seal.key`, created by the worker | readable by SYSTEM, Administrators and `IIS APPPOOL\DeployFusionPortal` only |
| SQL credentials | not stored — integrated security / connection string | — |

- **Since 2.3 no secret persists after DeployFusion exits.** The client secret and AI key are never
  serialized to a settings file; on close (and on a fatal error) the app clears them from memory,
  removes every MSAL account and token, and scrubs the settings files again. A client secret is
  therefore entered once per session; unattended sign-in that must survive a restart uses a
  certificate.
- Earlier versions stored them on disk, by default under LocalMachine DPAPI in a file every local
  user could read. 2.3 removes those copies: the desktop app from the user's file and (when it may)
  the machine-wide file at every start and exit, and the worker from the machine-wide file at start
  (logged). **Rotate an Intune client secret that was stored by 2.2 or earlier.**
- Limits: .NET strings cannot be overwritten in place, so plaintext briefly held while a secret
  is used (in MSAL, or a password box) is released to the garbage collector rather than zeroed;
  Windows reclaims all process memory at exit. While the app is running, a process with the same
  user's rights could still read its memory — that is outside what an application can prevent.
- The worker never uses a stored secret: it signs in with its own machine certificate.
- Secrets are never written to logs, never exported (settings export redacts them), and
  never synced to the shared SQL DB.

## Machine data folder

`%ProgramData%\EndGrid\DeployFusion` holds the settings the worker (SYSTEM) and portal read, so
being able to write to it would mean being able to tell a SYSTEM service which SQL server holds
approvals and which PowerShell module to import. Since 2.3:

| Path | Who may write |
|---|---|
| `DeployFusion\` (incl. `appsettings_v2.json`) | SYSTEM, Administrators. Users and IIS_IUSRS read. |
| `Logs\` | as above; anyone may also add a file and change only files they added (CREATOR OWNER). Privileged processes write `DeployFusion-yyyyMMdd.log`, everyone else `DeployFusion-yyyyMMdd.<account>.log`. |
| `Portal\` (request queue database, upload staging) | as above, plus IIS_IUSRS modify |
| `Tools\`, `WorkerTemp\`, `WorkerDownloads\`, `CustomInstallers\`, `Keys\` | SYSTEM and Administrators only |

- The MSI sets this with explicit security descriptors (no inheritance from ProgramData), and the
  worker applies it again at every start, which also repairs an install upgraded from 2.2 (earlier
  installers granted `BUILTIN\Users` write and `IIS_IUSRS` modify on the whole folder).
- A non-elevated desktop user's settings changes are saved to their own profile; only an
  administrator (elevated) changes what the worker and portal use, and the app says so.
- Setup Checks / `deployfusion doctor` fail when anyone else can write to the folder or when an
  old secret is still in it.
- The worker's work files (package staging, `.intunewin` output, the PSADT template cache,
  generated scripts) go to `WorkerTemp\`, emptied at start, never to `C:\Windows\Temp`, where any
  local user may create files before Windows Server 2025.

## Graph (Intune) authentication

- **Preferred for unattended use: certificate auth.** Set the certificate thumbprint in
  Settings; the app uses the cert from `CurrentUser\My` or `LocalMachine\My` (private key ACLs
  apply) and ignores the client secret. Rotate by importing a new cert and updating the
  thumbprint. The portal's worker uses its **own** machine certificate (Settings → Worker
  certificate), never an admin's secret.
- Client-secret auth remains available for unattended mode.
- **Interactive (delegated) sign-in** is the default and needs no app registration: with blank
  tenant and client IDs it uses Microsoft's *Microsoft Graph Command Line Tools* public client and
  the `organizations` authority. The token carries only the signed-in admin's own Intune and Entra
  rights, is kept in memory for the session, and no secret is stored. The worker never signs in
  interactively and never falls back to it.
- The sign-in method is chosen **per machine** and is not synced through SQL, since the
  credential it needs never leaves the machine.
- All Graph calls honor 429/`Retry-After` with capped exponential backoff.

## Self-service portal and worker

- **Identity:** Windows authentication. Every domain account is a Requester; anything more comes
  from the same AD groups. A failed group lookup drops to Requester; local accounts get nothing.
- **The worker trusts the approval store, not the queue.** `portal.db` is writable by IIS app
  pools, so each job is checked against its approved `PORTAL_REQUEST` entry in SQL (requester,
  recipients, application name, version, target, installer hash) before anything is packaged.
- **Approval attestation (2.3).** Every process on the portal server connects to SQL as the
  server's computer account, so a row saying "approved" proves nothing by itself. A trigger
  (`trg_AuditLog_AttestDecision`, installed by `Setup/Security/DeployFusion-SqlSecurity.sql`)
  records on the server which SQL login moved each entry to `APPROVED`; clients cannot set it.
  The worker builds a portal request only when either:
  - that login is a person (not a computer or service account) who holds **Approve** in AD and is
    not the requester — approvals in the desktop app; or
  - the decision carries an HMAC-SHA256 seal over the entry, its exact payload and the approver,
    made with the decision seal key — approvals in the portal or from the Teams card, which the
    portal and worker record on a person's behalf. No other application pool can read the key.
  Without the trigger the worker refuses every portal job and names the script to run.
  Residual: a SYSTEM or Administrators compromise of the portal server, or of SQL Server, is out
  of scope; so is replaying a decision that was really approved (it re-runs the same approved
  request).
- **Self-approval** is blocked by account in the portal, the desktop app and Teams. Teams
  compares the account AD resolves the responder's UPN to, since a UPN's local part is often not
  the account name.
- **Requests are validated twice** (portal and worker): versions, targets, silent switches,
  recipients (`DOMAIN\user` and NetBIOS names, at most 25), hidden characters. Requests can never
  carry PSADT directives.
- **Custom installers** are uploaded only after the request is approved, approved a second time
  as a file (SHA-256), and scanned with Microsoft Defender plus an Authenticode check before review
  and again before packaging.
- **Pre-approved apps and safe-to-update** grant nothing: they label, order or raise requests,
  and a person still approves each one. The worker never reads the pre-approval list.
- **API writes** require the `X-DeployFusion-Client` header (CSRF defence); there is no approve
  endpoint.

## SQL transport

- `Encrypt=True` and, since 2.3, `TrustServerCertificate=False` by default: the SQL Server must
  present a certificate the client trusts. Settings files from earlier versions keep the value
  they were saved with; when it is still true, Setup Checks fails and the worker logs a security
  warning at every start. **Install a trusted certificate on SQL Server and turn the setting off.**

## Audit & logging

- Audit trail: SQLite (standalone) or SQL Server (Enterprise), parameterized queries,
  365-day retention with archive-before-purge; PENDING entries are never purged.
- Rolling operational log: `%ProgramData%\EndGrid\DeployFusion\Logs\DeployFusion-yyyyMMdd.log`
  (SYSTEM and elevated processes) and `DeployFusion-yyyyMMdd.<account>.log` (everyone else),
  30-day retention. A shared log file not owned by SYSTEM or Administrators is set aside
  (`.untrusted-<time>`) rather than appended to.
- Teams and notification webhooks are posted to over HTTPS only, and an AI API key is only sent
  to an https:// endpoint (or http to this machine).
- Security events (role resolution, approval decisions, unattended auth failures) also go
  to the Windows Application event log, source `DeployFusion`. Creating the source needs
  one elevated launch; until then events land in the file log only.
- CSV exports neutralize formula injection; compliance reports are self-contained HTML.

## Installer & supply chain

- Release builds sign the **MSI and the Setup EXE** (its Burn engine and the EXE itself),
  SHA-256 with an RFC 3161 timestamp (`Build-Msi.ps1 -SignCertThumbprint …`, or
  `triggerbuild.ps1`). Current releases are signed by the internal **EndGrid Labs** CA ("DeployFusion
  by EndGrid"): Windows trusts them only where that CA's `.cer` is deployed to Trusted Root and
  Trusted Publishers. Until a publicly trusted certificate is in place, every release also
  publishes `SHA256SUMS.txt` so downloads can be checked with `Get-FileHash`. CI builds compile
  against a stub SDK and are **never shippable** (stub members throw).
- Downloaded installers are SHA256-verified against the WinGet manifest hash before packaging.
- `IntuneWinAppUtil.exe` is verified before **every** use, not only when downloaded: WinVerifyTrust
  (valid signature, trusted chain), signer `O=Microsoft Corporation`, issued by Microsoft's code
  signing CA. A copy that fails is deleted and downloaded again. It is kept per account (the
  worker's in a SYSTEM/Administrators-only folder).
- Generated PowerShell and WQL: values are escaped for the context they land in (single-quoted,
  double-quoted, comment line, WQL literal); request text never becomes a PSADT directive.
- PowerShell is started by its full System32 path, and the worker (SYSTEM) runs winget only from
  System32 or the App Installer package folder, never by a name resolved through PATH.
- CI: least-privilege workflow token, actions pinned to commits, no persisted checkout
  credentials, a build-failing check for vulnerable NuGet packages, CodeQL (security-extended),
  and Dependabot for NuGet and Actions.

## Reporting a vulnerability

Open a private security advisory on the GitHub repository (Security → Advisories → Report a
vulnerability) rather than a public issue. Include reproduction steps and the app version.

## Related documents

- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — bundled third-party components (PSAppDeployToolkit,
  winget-cli, etc.) and their licenses.
- [README.md § Data & Privacy](README.md#-data--privacy) — what personal data the audit log and AI
  assistant handle, and who's the data controller in each deployment mode.
