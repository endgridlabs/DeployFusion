# Self-service portal and packaging worker (2.1)

The DeployFusion portal lets people in your domain ask for software. IT reviews each request, and
the packaging worker on the portal server builds the approved app, publishes it to SCCM and/or
Intune, and adds it to the requester's devices. This guide covers what the portal does in 2.1,
how to install and configure it, and who can do what.

Related guides: [PORTAL_API.md](PORTAL_API.md) (JSON API), [PORTAL_HTTPS.md](PORTAL_HTTPS.md)
(certificates), [REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md) (email/Teams),
[TEST_INSTALL.md](TEST_INSTALL.md) (test VM), [INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md)
(worker sign-in to Intune), [SECURITY_GROUPS.md](SECURITY_GROUPS.md) (roles),
[WORKER_TROUBLESHOOTING.md](WORKER_TROUBLESHOOTING.md).

---

## How it fits together

```
 Browser ──Windows sign-in──▶ Portal (IIS, /deployfusion)
                                 │ writes request          │ writes PENDING approval
                                 ▼                         ▼
                           portal.db (SQLite)       Enterprise SQL database (AuditLog)
                                 ▲                         ▲   ▲
                                 │ jobs, status            │   └── Desktop app: Approvals tab, Teams cards
                                 │                         │
                           Packaging worker (Windows service, LocalSystem)
                                 │ applies decisions, packages, publishes, delivers
                                 ▼
                           SCCM site  /  Intune (Graph)
```

- **The approval lives in the Enterprise SQL database**, the same table the desktop app's
  Approvals tab reads. That is why the portal requires Enterprise mode: an approver on another
  workstation must be able to see the request.
- **`portal.db`** (`C:\ProgramData\EndGrid\DeployFusion\portal.db`) holds requests, the packaging
  queue, job logs, worker status, install status and update findings. Only the portal and the
  worker on that server use it.
- **The worker never trusts the queue by itself.** Before it builds a job it matches the job to an
  approved `PORTAL_REQUEST` entry in the SQL database (requester, recipients, version, target), so
  editing `portal.db` cannot authorise anything.

## Request lifecycle

| Kind | Steps |
|---|---|
| **Catalog / WinGet app** | Requested → reviewed (approve/reject) → worker packages from WinGet → published → delivered to the requester's devices |
| **Custom software** | Requested → reviewed → requester uploads the installer → installer scanned → **second review of the file** (SHA-256 checked) → copied, packaged, published, delivered |
| **Removal** (new in 2.1) | Requester asks to remove a published app → reviewed → worker moves their devices from Available/Required to the app's Uninstall collection (SCCM) or out of the group (Intune) |
| **Update** (new in 2.1) | Worker finds a newer WinGet version daily → IT clicks *Request update* on Jobs → an ordinary request for the same people and devices → reviewed → packaged and delivered |

Requests can be decided in three places: the desktop **Approvals** tab, **Teams** approval cards,
or the portal's **Review** page. All three write the same record, with the same rules: nobody
approves their own request, and only one decision can win.

## Pages and who sees them

Roles come from the four AD groups ([SECURITY_GROUPS.md](SECURITY_GROUPS.md)). Every
authenticated domain account is a **Requester**. Local accounts get nothing, and a failed group
lookup drops to Requester.

| Page | Requester | Read Only | Approver | Package Admin | Super Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| **Catalog** (`/`): curated catalog + live WinGet search, *Requested*/*Packaged* badges | ✓ | view | ✓ | ✓ | ✓ |
| **Request** / **Custom request** (`/custom`) | ✓ | – | ✓ | ✓ | ✓ |
| **My requests**: status, live progress, install status, *Remove from my devices*, upload | ✓ | view | ✓ | ✓ | ✓ |
| **Dashboard**: volumes, approval times, top apps (7/30/90 days) | – | – | ✓ | ✓ | ✓ |
| **Jobs**: queue, live logs, worker health, updates available | – | – | ✓ | ✓ | ✓ |
| Jobs → *Retry*, *Retry all failed*, *Request update* | – | – | – | ✓ | ✓ |
| Jobs → *Pause* / *Resume* queue | – | – | – | – | ✓ |
| **Review**: requests awaiting a decision, history | – | – | ✓ | – | ✓ |
| Review → *Decide…* (approve / reject with note) | – | – | ✓ | – | ✓ |
| Review → *Remove* finished requests, *Send to Approvals* | – | – | – | – | ✓ |

Changed in 2.1: Package Admins now see **Dashboard** and **Jobs** (before, the pages opened only
for the Approve permission, so their *Retry* button was unreachable). **Review** stays with
those who can approve.

## What's new for each audience in 2.1

### Requesters

- **The app actually arrives.** After publishing, the worker adds your primary devices (SCCM user
  device affinity) to the app's *Available* collection, or your Entra account to the Intune group.
  It shows up in Software Center / Company Portal, usually within an hour.
- **Install status** on *My requests*, e.g. "PC-0142: installed".
- **Request for someone else** (up to 25 people and devices together, `DOMAIN\user` or computer
  names), with an optional **cost centre** and **needed-by** date.
- **Remove from my devices** on a published app.
- **Notifications** by email or a Teams flow when your request is approved, rejected, needs its
  installer, is ready, or is delayed (if IT turns them on).
- The catalog marks apps you already asked for (*Requested*) and apps already published
  (*Packaged*). Asking for the same app twice for yourself is refused.

### Approvers and Super Admins (Review page)

- **Decide in the portal.** *Decide…* → Approve / Reject, with an optional note the requester sees
  when rejected. Same checks and audit trail as the desktop app; the audit entry reads
  "Approved by … in the portal".
- An uploaded installer shows its **security scan** (Microsoft Defender + Authenticode signature).
  *Approve* is disabled when the scan found a threat or a broken signature.
- **Requests stranded before 2.0.1.** A request raised while the portal could not write to the SQL
  database (before 2.0.1) stays *Pending* with no approval behind it. Nobody can decide it, and
  rejecting it said "not waiting for a decision any more". In 2.1 the Review page marks it
  **Not in Approvals**. A Super Admin clicks **Send to Approvals**, which creates the missing
  approval as if it had just been submitted (raised by the original requester). It can then be
  decided anywhere as usual. Only requests with no approval record in any state are sent.

### Package Admins and Super Admins (Jobs, Dashboard)

- **Worker health**: each worker's last check-in, SCCM and Intune availability, and certificate
  expiry. A worker silent for ~3 minutes is flagged.
- **Pause / Resume** the queue (Super Admin), for maintenance windows. Requests can still be raised
  and approved; their jobs wait.
- **Retry all failed**, after fixing the cause (e.g. a certificate). Each job reruns exactly as
  approved.
- **Updates available**: apps published through the portal that have a newer WinGet version, with
  **Request update** for the same people and devices.
- **Install totals** per published job ("N installed · M failed").

## Installing

### Requirements on the portal server

| | |
|---|---|
| Windows Server with **IIS** | Windows Authentication role service enabled |
| **ASP.NET Core Hosting Bundle 10** | The MSI refuses `PORTAL=1` without it |
| **Configuration Manager console** | For the worker to publish to SCCM |
| **Enterprise mode** | Shared SQL database configured (`ENTERPRISE=1 SQLSERVER=… SQLDB=…`) |
| SQL access for the server | The server's computer account `DOMAIN\SERVER$` (portal app pool and worker) needs `df_service`: run the security configuration tool on the server, or see [SECURITY_GROUPS.md](SECURITY_GROUPS.md) |
| SCCM rights for the worker | `DOMAIN\SERVER$` in the *DeployFusion Package Admin* SCCM role (`-WorkerAccount` in the security tool) |

### Install

```powershell
# Portal server: desktop app + portal in IIS + worker service
msiexec /i EndGridDeployFusion.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion

# Admin workstations: desktop app only (PORTAL=1 is not needed)
msiexec /i EndGridDeployFusion.msi ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion
```

The MSI installs the portal as an IIS application under the Default Web Site:

- files: `C:\inetpub\wwwroot\deployfusion`
- URL: `http(s)://<server>/deployfusion`
- app pool: `DeployFusionPortal`, Windows Authentication on, anonymous off
- worker: Windows service **EndGrid DeployFusion Worker** (`DeployFusionWorker`), LocalSystem,
  automatic start, restarts on failure

Then:

1. **HTTPS.** Bind a certificate to the Default Web Site (`Setup/Portal/Set-DeployFusionPortalHttps.ps1`,
   shipped to `<app>\Portal\`; see [PORTAL_HTTPS.md](PORTAL_HTTPS.md)). The portal redirects HTTP to
   HTTPS once a binding exists.
2. **Intune** (if used): create the worker's own certificate in the desktop app, **Settings → Worker
   certificate**, and upload the `.cer` to the app registration
   ([INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md)).
3. **Intune delivery** (if used): grant the app registration `User.Read.All`, `Device.Read.All`
   and `GroupMember.ReadWrite.All` (application permissions, admin consent). Without them the
   job still succeeds, and its log names Graph's 403.
4. Configure the worker (below) and restart the `DeployFusionWorker` service.

### Upgrading from 2.0.1 or 2.1.0

- Install the 2.2.0 MSI over the previous version with the same properties. There is **no SQL
  schema change**. From 2.0.1, re-run the security configuration tool once (one new grant for the
  worker).
- `portal.db` is upgraded in place on first start: new columns on requests and jobs, new tables
  `WorkerStatus`, `QueueControl`, `DeploymentStatus`, `PackageUpdates` (2.1) and `WorkerMarkers`,
  `PackageUpdatePolicy`, `RequesterDepartments`, `PreApprovedApps` (2.2). Existing requests keep
  their status and are marked as already notified, so turning notifications on does not email
  everyone about old requests.
- **Delivery is on by default.** From the first job after the upgrade, requesters' devices are
  added to the *Available* collection or group. Set `Worker:Delivery:Enabled` to `false` first if
  you are not ready.
- Any requests stranded by the pre-2.0.1 bug show as **Not in Approvals** on Review. Send them to
  Approvals, or reject them there afterwards.
- **Back up your `appsettings.json` edits before upgrading** (worker:
  `C:\Program Files\Deploy Fusion\Worker\appsettings.json`; portal:
  `C:\inetpub\wwwroot\deployfusion\appsettings.json`). The upgrade may replace them with the 2.2
  defaults, which also include the new sections (`Delivery`, `Notifications`, `Scanning`,
  `TestInstall`, `Updates`, `DeploymentStatus`, `TeamsAlerts`, `Digest`). Re-apply your values
  afterwards and restart the worker.

## Configuration

### Worker (`<app>\Worker\appsettings.json`, section `Worker`)

| Setting | Default | What it does |
|---|---|---|
| `CustomInstallerRoot` | ProgramData\…\CustomInstallers | Where approved custom installers are copied (typically the ConfigMgr source share; needs write for `DOMAIN\SERVER$`) |
| `Delivery:Enabled` / `Intent` | `true` / `Available` | Add the requester's devices/account after publishing; `Required` installs without asking |
| `DeploymentStatus:Enabled`, `RefreshInterval`, `FollowDays` | `true`, 30 min, 30 days | Read install status back from SCCM/Intune |
| `Updates:Enabled`, `CheckInterval`, `AutoRequest` | `true`, 1 day, `true` | Look for newer WinGet versions of published apps. For apps a Super Admin marked *safe to update* (Jobs page, 2.2) the worker raises the update request itself, once per version; a person still approves it. `AutoRequest: false` turns that off everywhere. Never packages anything unapproved |
| `Scanning:Enabled`, `RequireSignature`, `RequireMalwareScan`, `DefenderPath` | `true`, `false`, `false`, auto | Defender + signature check of uploads, and again on the approved copy |
| `TestInstall:Enabled`, `Computer`, `TimeoutMinutes`, `RunUninstall` | `false` | Install/uninstall each new SCCM package on a test VM before delivery ([TEST_INSTALL.md](TEST_INSTALL.md)) |
| `TeamsAlerts:Enabled`, `ReminderAfterHours`, `MaxReminders`, `ApprovalCardOnReminders`, `ProcessTeamsResponses` | `true`, 24, 3, `true`, `true` | Post each portal request to IT's Teams channel as it arrives, remind while it waits, post decision and outcome; apply Teams card answers ([REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md#teams-alerts-for-it-workerteamsalerts--on-by-default)) |
| `Notifications:*` | off | Requester email (SMTP relay, no password setting) and/or https webhook ([REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md)) |
| `Digest:Enabled`, `Recipients`, `Day`, `Hour`, `Days` | off, none, Monday, 8, 7 | Weekly email to IT (2.2): requests, approval times, failed jobs, updates available, workers and certificates needing attention. Uses `Notifications:Smtp`; sent once per week across workers |
| `PollInterval`, `HeartbeatInterval`, `StaleAfter`, `MaxAttempts` | 10 s, 15 s, 5 min, 3 | Queue behaviour |

### Portal (`C:\inetpub\wwwroot\deployfusion\appsettings.json`, section `Portal`)

| Setting | Default | What it does |
|---|---|---|
| `MaxUploadMB` | 2048 | Largest custom installer. Raise `web.config` `maxAllowedContentLength` with it |
| `RoleCacheSeconds` | 60 | How long a user's AD group roles are cached |
| `RedirectToHttps`, `HttpsPort` | on outside Development | HTTP → HTTPS redirect |
| `DatabasePath` | ProgramData\…\portal.db | Must match the worker's `QueueDatabasePath` |
| `Authentication` | Windows | `Development` (cookie identity) is refused outside the Development environment |

## Security model (summary)

- Windows authentication only. Every page and API call needs a signed-in domain account. Roles
  come from AD groups, cached for `RoleCacheSeconds`.
- Approvals happen only through the shared approval record, with conditional state changes: no
  self-approval, no bulk batches from the portal, no approve endpoint in the API.
- Anything a requester types that reaches a script or command line (version, target, switches,
  recipients) is validated at submit and again in the worker. Requests cannot carry PSADT
  directives.
- No installer reaches the server before IT approves the request. The file is scanned, and the
  worker copies it only if its SHA-256 matches the one approved.
- API writes need an `X-DeployFusion-Client` header (CSRF). Pages use antiforgery tokens.
  Responses carry CSP, `X-Frame-Options: DENY`, `nosniff` and a same-origin referrer policy.
- Removing requests (Super Admin) backs up `portal.db` first, to `…\DeployFusion\Backups`.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Review: "Request #N is not waiting for a decision any more" | It was decided in the app or Teams. The page updates within the worker's reconcile interval (30 s) |
| Review: **Not in Approvals** / "never reached the approval store" | Raised before 2.0.1. Super Admin → **Send to Approvals** |
| Submitting says the approval database could not be reached | The server's SQL login is missing or lacks `df_service`. The message names the SQL error |
| Worker log: "not in Enterprise mode … no shared approval database" | The server's DeployFusion settings are Standalone/unset. Set Enterprise in the desktop app or reinstall with `ENTERPRISE=1` |
| Jobs: worker "has not reported" | `DeployFusionWorker` stopped or crashed. Check the service and `C:\ProgramData\EndGrid\DeployFusion\Logs` |
| Published, but not in Software Center | Requester has no user device affinity (the job log says so). Add the device to the collection, or request on behalf of the device |
| Intune delivery 403 in the job log | Graph permissions in step 3 of *Install* are missing |
| ConfigMgr step timed out | See [WORKER_TROUBLESHOOTING.md](WORKER_TROUBLESHOOTING.md). The error names the step it stalled at |

## Known limitations

- Everything that touches SCCM, Graph, AD, SMTP, Defender or WinRM has been verified by unit tests
  and on a lab site. Pilot on your own site (a few requesters,
  one app per target) before rolling out.
- Delivery relies on SCCM **user device affinity** for "the requester's devices". Users without
  affinity need IT to add the device, or a request on behalf of the device.
- Bulk batches are still approved in the desktop app only.
- App names containing an apostrophe may fail some SCCM lookups (older WQL queries escape quotes
  the SQL way). Avoid apostrophes in custom request names until this is fixed.
- There is no automatic packaging of new versions. Updates are detected and then requested and
  approved like any other request (2.2: for apps marked *safe to update* the request is raised for
  you, and still waits for an approver).
