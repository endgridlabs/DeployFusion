# EndGrid DeployFusion 2.1.0 — release notes

**Not released on its own.** Everything below ships in **2.2.0** (see [RELEASE_NOTES_2.2.0.md](RELEASE_NOTES_2.2.0.md)
and the release post [RELEASE_ANNOUNCEMENT_2.2.0.md](RELEASE_ANNOUNCEMENT_2.2.0.md)); install the 2.2.0 MSI. These notes are
the full record of the 2.1 changes · **Branch:** `feature/2.1`

2.1 finishes the self-service loop that 2.0.1 started. In 2.0.1 an approved portal request was
packaged and published, but into empty collections and groups, so the app reached nobody until
IT added members by hand. In 2.1 the app reaches the requester's devices, the requester is told,
and IT can watch, pause and retry the whole pipeline from the portal.

The full portal guide is in [PORTAL.md](../PORTAL.md).

---

## New features

### Portal and worker

| Feature | Details |
|---|---|
| **Delivery to the requester** | After publishing, the worker adds the requester's primary devices (SCCM user device affinity) to `<app> - Available` (or `- Required`), and their Entra account to the Intune `(Available)` group. `Worker:Delivery`, on by default. A delivery failure never fails a published job |
| **Requester notifications** | Email (SMTP relay) and/or an https webhook (e.g. a Power Automate flow to Teams) for approved, rejected, installer needed, ready, delayed. Each notice is sent once. `Worker:Notifications`, off by default. [REQUESTER_NOTIFICATIONS.md](../REQUESTER_NOTIFICATIONS.md) |
| **Install status** | Read back from SCCM (per device) and Intune (counts) every 30 minutes. Shown on *My requests* and *Jobs* |
| **Requests on behalf of others** | Up to 25 people (`DOMAIN\user`) and devices per request. They are part of what is approved and exactly who is delivered to |
| **Removal requests** | *My requests → Remove from my devices*. Once approved, devices move to the app's Uninstall collection (SCCM) or leave the group (Intune) |
| **Upload scanning** | Custom installers are scanned with Microsoft Defender and their Authenticode signature checked while waiting for review, and the approved copy again before packaging. A threat or an invalid signature is never packaged. Optional `RequireSignature`, `RequireMalwareScan` |
| **Test install** (optional) | Each new SCCM package is installed and uninstalled on a disposable test VM over WinRM before anyone receives it. `Worker:TestInstall`, off by default. [TEST_INSTALL.md](../TEST_INSTALL.md) |
| **Update detection** | Daily check for newer WinGet versions of portal-published apps. *Jobs → Updates available → Request update* raises an ordinary request for the same recipients. Nothing is packaged automatically |
| **Teams alerts for portal requests** | The worker posts each new portal request to IT's Teams channel (who, what, reason, link to Review), reminds after 24 h (up to 3 times), and posts the decision and the outcome. With Teams approval on, it sends the Approve/Reject card and applies the answer itself, so no desktop app has to be open. `Worker:TeamsAlerts`, on (uses the webhooks from Settings → Notifications). [REQUESTER_NOTIFICATIONS.md](../REQUESTER_NOTIFICATIONS.md) |
| **Approve from the portal** | Approvers and Super Admins can approve or reject on the Review page, with the same rules and audit trail as the desktop Approvals tab and Teams |
| **Worker health** | Jobs page panel: last check-in, SCCM/Intune availability, certificate expiry warnings, silent-worker alert |
| **Pause / resume the queue** | Super Admin, for maintenance windows. Audited |
| **Retry all failed** | Reruns every failed job exactly as approved. One audit entry lists them |
| **Dashboard** | Requests, approval times, outcomes and top apps for 7/30/90 days |
| **Cost centre and needed-by** | Optional request fields, shown on Review and in the desktop Approvals details |
| **Catalog hints** | *Requested* and *Packaged* badges; a duplicate request for yourself is refused |
| **Portal JSON API** | `/api/v1`: catalog, own requests, raise a request, queue/worker status. Same identity, roles and validation as the pages. [PORTAL_API.md](../PORTAL_API.md) |
| **Send to Approvals** | Recovers requests raised before 2.0.1 that never reached the approval database (see *Bug fixes*) |

## Changes and improvements

- **Package Admins can open Jobs and Dashboard** (Approve *or* Deploy permission). Before, the
  pages opened only for the Approve permission, so the *Retry* and *Request update* buttons meant
  for Package Admins were unreachable. Review is still for Approvers and Super Admins only.
- Portal approval is open to anyone with the **Approve** permission (Approver, Super Admin), matching
  the desktop app and Teams.
- Clearer worker error when the server is not in Enterprise mode, instead of a repeated SQLite
  "no such table: AuditLog" stack trace.
- `Directory.Build.props` skips Source Link's git query off Windows, so builds on a network share
  no longer fail with "Error reading git repository information".
- Removed the redundant `System.Drawing.Common` package from `DeployFusion.Sccm` (NU1510); the
  WindowsForms framework reference already supplies it.

## Bug fixes

| Fix | Symptom |
|---|---|
| **Requests stranded outside the approval database** | Requests raised before 2.0.1 could sit *Pending* in the portal with no approval record behind them (the portal then ignored a failed SQL write). Rejecting one in the portal said "Request #N is not waiting for a decision any more", the desktop Approvals tab never listed it, and it could not be removed. Review now marks them **Not in Approvals**, explains it when you try to decide one, and offers Super Admins **Send to Approvals** |
| Package Admins could not reach Jobs | See *Changes* |
| `Build-Msi.ps1` could not read the version | "The property 'Version' cannot be found": `Directory.Build.props` must keep exactly one `PropertyGroup` |
| Intermittent test failures | `SqliteConnection.ClearAllPools()` in tests disposed other test classes' connections. Replaced with scoped release (0 failures in 40 runs) |
| WQL escaping | Deploy-ring compliance query escaped its literal SQL-style (`''`) instead of WQL-style |
| Duplicate removal requests | Two near-simultaneous *Remove from my devices* clicks could raise two removal requests. The store now refuses a second open removal for the same app in the same statement that adds it |

## Security

- **Dependency updates.** `Microsoft.AspNetCore.Authentication.Negotiate` 10.0.13 in the portal
  (CVE-2026-70179, elevation of privilege when LDAP claim resolution is on; the portal does not
  turn it on, but the package is patched regardless). `System.Security.Cryptography.Pkcs` pinned
  to 8.0.2, which NuGet.Packaging pulls in (CVE-2026-84008, CVE-2026-70162, denial of service).
- **Job authorization is stricter.** The worker now verifies the requester, the on-behalf
  recipients, and for removals the published name and the kind, against the approved record.
  Before, editing a queued job's requester in `portal.db` would still have run it. That was
  harmless before delivery existed, but not after.
- **Recipients are validated strictly** (`DOMAIN\user` and NetBIOS computer names only, at most
  25), because they reach WQL and Graph queries. WQL literals are escaped with backslashes;
  Graph filters are OData-escaped.
- **Uploads are scanned**, and a threat or invalid signature blocks approval and packaging.
  Scanning never approves anything.
- **API writes require `X-DeployFusion-Client`** (CSRF defence: browsers send Windows credentials
  unprompted). Form posts to the API are refused (415). There is no approve endpoint.
- **Send to Approvals cannot approve or duplicate.** It is Super Admin only, runs only for requests
  with no approval record in any state, re-checks the submission rules, and is serialized so two
  clicks cannot create two approvals.
- Requester notification webhooks must be https. SMTP has no password setting, by design (the
  relay trusts the server or its computer account).
- The interactive Teams approval card for a portal request carries the requester's text cleaned
  the same way as the alert cards (no line breaks, control characters or markdown links), so a
  request cannot plant a link on the card approvers act on.
- My requests error messages travel via TempData, not the query string, so a crafted link cannot
  show spoofed text.
- Dependency audit: no known vulnerable NuGet packages (`dotnet list package --vulnerable
  --include-transitive`, NuGet audit on restore).

## Database changes

- **Enterprise SQL database: no schema change.** 2.1 adds one read query (approval entries for a
  given portal request) and **one grant**: `UPDATE` on `TeamsApprovalResponses` for `df_service`, so
  the worker can apply Teams card answers. Re-run the security tool (or `DeployFusion-SqlSecurity.sql`).
- **`portal.db` (SQLite on the portal server): upgraded in place on first start**, nothing to run.
  - `AppRequests`: `NotifiedEvent`, `NotifiedUtc`, `CostCenter`, `NeededBy`, `MalwareVerdict`,
    `SignatureVerdict`, `ScanSummary`, `ScannedSha256`, `ScannedUtc`, `PublishedName`,
    `DeliveredDevices`, `RequestedFor`, `RequestedDevices`, `RelatedRequestId`, `PublishedVersion`.
  - `PackagingJobs`: `Kind`, `PublishedName`, `RequestedFor`, `RequestedDevices`.
  - New tables: `WorkerStatus`, `QueueControl`, `DeploymentStatus`, `PackageUpdates`,
    `PortalApprovalAlerts`, `PortalApprovalAlertsBaseline`.
  - Existing requests are baselined as already notified, so enabling notifications does not
    email anyone about old requests.

## Configuration

New `Worker` sections in `<app>\Worker\appsettings.json`: `Delivery`, `DeploymentStatus`, `Updates`,
`TestInstall`, `Scanning`, `Notifications`, `TeamsAlerts`. Defaults and meaning: [PORTAL.md § Configuration](../PORTAL.md#configuration).

New Graph application permissions for **Intune delivery**: `User.Read.All`, `Device.Read.All`,
`GroupMember.ReadWrite.All` (admin consent). Publishing without them still works; delivery is
then skipped with the 403 in the job log.

## Installing and upgrading

```powershell
# Portal server (desktop app + IIS portal + worker service)
msiexec /i EndGridDeployFusion.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion

# Admin workstations
msiexec /i EndGridDeployFusion.msi ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion
```

Upgrading from 2.0.1:

1. Back up `C:\ProgramData\EndGrid\DeployFusion\portal.db` and your edited `appsettings.json` files
   (worker and portal).
2. Decide on delivery: it is **on by default**. Set `Worker:Delivery:Enabled = false` after the
   upgrade if you are not ready for apps to be targeted at requesters' devices.
3. Install the MSI over 2.0.1 with the same properties, on the portal server and on admin
   workstations.
4. Re-apply your settings, add any new sections you want (notifications, scanning options), and
   restart `DeployFusionWorker`.
5. For Intune delivery, grant the Graph permissions above.
6. Open the portal's Review page. Send any **Not in Approvals** requests to Approvals, or reject
   them once sent.
7. Pilot with a few requesters before announcing the portal widely.

## Verification status

| Area | Status |
|---|---|
| Unit and integration tests (`net10.0`) | **866 passing**, 0 failed, 0 skipped, repeated runs |
| `net10.0-windows` test target (adds WPF converter tests) | Compiles. Run it on Windows before tagging |
| Release build of the whole solution | 0 errors, 0 warnings |
| Portal HTTP smoke test (development identity) | Every page and API endpoint answers as expected for each role; security headers, antiforgery, API CSRF header and fail-closed submission verified |
| Worker start-up (portable build) | Starts all services; refuses jobs it cannot run; clear configuration messages |
| SCCM, Graph/Intune, AD, SMTP, Defender, WinRM | Checked with the 2.2.0 release, which ships these changes |

## Known issues and limitations

- The live-site checks in §14 are still to run. Delivery is the change most likely to need
  adjustment against a real site.
- Delivery depends on SCCM user device affinity. Requesters without it get the app published but
  not targeted; the job log and their note say so.
- App names containing an apostrophe may fail some SCCM WQL lookups (older queries escape quotes
  SQL-style). Pre-existing; avoid apostrophes in custom request names for now.
- Bulk batches are approved in the desktop app only (by design). There is no auto-approval.
