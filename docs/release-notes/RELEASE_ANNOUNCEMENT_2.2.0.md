# EndGrid DeployFusion 2.2.0

**Upgrades from:** 2.0.1 and 2.1.0 · **Platform:** Windows 10/11, Windows Server 2019+ (x64) · **Runtime:** .NET 10

The biggest update since 2.0.1. It includes everything built for 2.1, which was not released on
its own. With 2.2.0 the self-service portal works end to end: an approved request is packaged,
published and delivered to the requester's devices, and they are told. Approving, monitoring and
updating apps takes fewer clicks. Intune works for every admin, with or without an app
registration of their own.

---

## Highlights

- **Approved apps reach the requester.** The worker adds their devices to the SCCM collection and their account to the Intune group after publishing.
- **Approve from wherever you are:** the desktop Approvals tab, the portal's Review page, or the Teams card on the alert *and* on every reminder.
- **Intune without an app registration.** Sign in with your own account; no certificate or secret needed.
- **Check my setup.** One click (or `deployfusion doctor`) tells you what is broken and how to fix it.
- **Less routine work for IT:** a weekly digest email, update requests raised automatically for apps you mark safe, and pre-approved apps that go to the top of the queue.

---

## What's new

### Self-service portal and worker

| Feature | What it does |
|---|---|
| **Delivery to the requester** | After publishing, the requester's primary devices (SCCM user device affinity) join the app's *Available* (or *Required*) collection, and their account joins the Intune group. **On by default.** A delivery problem never fails a published job |
| **Requester notifications** | Email and/or a Teams flow: approved, rejected, installer needed, ready, delayed. Each notice is sent once. Off until configured |
| **Install status** | Read back from SCCM (per device) and Intune (counts), shown on *My requests* and *Jobs* |
| **Requests for others** | Up to 25 people and devices per request, delivered to exactly those approved |
| **Removal requests** | *My requests → Remove from my devices*; reviewed like any request |
| **Upload scanning** | Custom installers are scanned with Microsoft Defender and their signature checked, before review and again before packaging. A threat or invalid signature is never packaged |
| **Test install** (optional) | Installs and uninstalls each new SCCM package on a test VM before anyone receives it |
| **Smarter catalog** | Category chips, *Popular in your department*, *Pre-approved* badges, and on each Request page how long approval usually takes and how often the app is approved |
| **Portal JSON API** | `/api/v1` for ServiceNow and scripts, with the same identity, roles and validation as the pages |

### Approvals

| Feature | What it does |
|---|---|
| **Approve on the portal** | Approvers and Super Admins decide on the Review page, with the same rules and audit trail as the desktop app and Teams |
| **Teams alerts for portal requests** | New request, reminders (24 h, up to 3), decision and outcome. Reminders carry the Approve/Reject card and an **Open review** button; the worker applies the answer, so no desktop app has to be open |
| **Pre-approved apps (fast lane)** | Super Admins keep a list of pre-approved catalog apps. Their requests are labelled ⚡ and listed first on Review, in the desktop Approvals tab and on Teams. **A person still approves every one** |
| **Send to Approvals** | Recovers requests raised before 2.0.1 that never reached the approval database (shown as *Not in Approvals*) |

### For IT

| Feature | What it does |
|---|---|
| **Dashboard** | Requests per week (by status), approval times, outcomes and top apps for 7/30/90 days |
| **Worker health** | Last check-in, SCCM/Intune availability, certificate expiry warnings, silent-worker alert |
| **Pause the queue / Retry all failed** | For maintenance windows and recovery, audited |
| **Update detection** | Daily check for newer WinGet versions of portal-published apps, with one-click *Request update* |
| **Safe-to-update apps** | Mark an app safe and the worker raises its update request for the same people and devices, once per version. **Approved by a person like any other** |
| **Weekly IT digest** | One email a week: requests, approval rate and times, failures and causes, top apps, updates available, and what needs attention. Off until configured |

### Desktop app and CLI

| Feature | What it does |
|---|---|
| **Check my setup** | *Settings → Check my setup* (and *About*) checks mode, SQL, SCCM site and console, Intune sign-in and certificate expiry, stored secrets, webhooks, Teams approval and the worker. Read-only; *Copy as text* for a ticket |
| **`deployfusion doctor`** | The same checks from the command line. Exit code **3** when one fails, for monitoring; `--host-only` for build machines |
| **Intune sign-in without an app registration** | Untick *Use Unattended App Registration* and sign in with your own account. Leave the tenant and client ID blank to use Microsoft's *Microsoft Graph Command Line Tools* app. The token carries only your own rights and is kept for the session only |
| **Sign-in method per machine** | In Enterprise mode, whether a machine signs in interactively or unattended is no longer shared through SQL, so one admin's choice cannot break another's |
| **What's new** | Shown once after an upgrade, and from *About* |
| **Dark theme in every dialog** | Message boxes, the schedule dialog and the first-run wizard follow the theme |

---

## Fixes worth knowing

- **Teams webhooks:** setting only the Deployments, Approvals or Version Alerts webhook (and not the
  general one) used to send nothing at all, portal alerts included. Any one webhook now works, and
  each card goes to its own webhook or the general one. Ring promotions and the compliance digest
  go to the Deployments webhook, as documented.
- **Apps with "+" in the WinGet ID** (Notepad++) can be requested on IIS; they gave HTTP 404.11 before.
- **Intune sign-in:** with *Use Unattended App Registration* ticked but no certificate or secret on
  the machine, the desktop app now asks you to sign in instead of failing.

## Security

- **Patched dependencies:** `Microsoft.AspNetCore.Authentication.Negotiate` 10.0.13 (CVE-2026-70179) and `System.Security.Cryptography.Pkcs` 8.0.2 (CVE-2026-84008, CVE-2026-70162). No known vulnerable packages remain.
- **Stricter job authorization:** the worker verifies the requester, recipients and, for removals, the published name against the approved record before it runs anything.
- **Strict recipient validation** (they reach WQL and Graph queries), and Teams cards carry sanitised request text.
- **API writes need the `X-DeployFusion-Client` header** (CSRF defence). There is no approve endpoint.
- **Pre-approval and safe-to-update grant nothing:** they only label, order or raise requests, and the worker never reads the pre-approval list.
- Interactive Intune sign-in uses delegated permissions only and stores no secret; unattended sign-in and the worker still require your own app registration and never fall back to it.

---

## Upgrading

1. **Back up** `C:\ProgramData\EndGrid\DeployFusion\portal.db` and any edited `appsettings.json` (portal and worker).
2. **Decide on delivery.** It is on by default; set `Worker:Delivery:Enabled` to `false` if you are not ready for apps to be targeted at requesters' devices.
3. **Install the MSI** over the previous version with the same properties:
   ```powershell
   # Portal server (desktop app + IIS portal + worker service)
   msiexec /i EndGridDeployFusion-2.2.0.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion

   # Admin workstations
   msiexec /i EndGridDeployFusion-2.2.0.msi ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion
   ```
4. **From 2.0.1:** re-run the security configuration tool (Start Menu → *Deploy Fusion Security Configuration*). It adds one grant so the worker can apply Teams answers.
5. **Re-apply your settings**, add the new worker sections you want (`Notifications`, `TeamsAlerts`, `Scanning`, `Digest`, `TestInstall`), and restart the `DeployFusionWorker` service.
6. **For Intune delivery**, grant `User.Read.All`, `Device.Read.All` and `GroupMember.ReadWrite.All` (application permissions) to your app registration. Publishing works without them; delivery is then skipped.
7. **Open the portal's Review page** and use *Send to Approvals* on any request marked *Not in Approvals*.
8. **Run Settings → Check my setup** on each machine.

**Database:** no SQL Server schema change. `portal.db` upgrades itself on first start, and existing requests are not re-notified.

---

## Downloads and verification

| File | Use |
|---|---|
| `EndGridDeployFusion-2.2.0.msi` | **The installer.** Use it for every install: SCCM/Intune, silent, and by hand |
| `EndGridDeployFusion-2.2.0-Setup.exe` | Branded setup wrapper. **Do not use in this release** (see *Known issues*) |
| `SHA256SUMS.txt` | SHA-256 checksums of both files |
| `DeployFusion-EndGrid-CA.cer` | Public certificate of the EndGrid Labs signing CA, for internal trust (below) |

Both installers are signed by **EndGrid Labs** and timestamped. The signing CA is EndGrid's own,
so Windows trusts the signature only on machines where `DeployFusion-EndGrid-CA.cer` is installed
in **Trusted Root Certification Authorities** and **Trusted Publishers** (deploy it by Group
Policy). Elsewhere the files are still signed, but show an unknown publisher; silent installs
through SCCM or Intune work the same either way.

Check the download before installing:

```powershell
Get-FileHash .\EndGridDeployFusion-2.2.0.msi -Algorithm SHA256     # must match SHA256SUMS.txt
Get-AuthenticodeSignature .\EndGridDeployFusion-2.2.0.msi          # Valid where the CA is trusted; UnknownError
                                                                    # elsewhere. HashMismatch = modified: do not install
```

---

## Known issues

- **`EndGridDeployFusion-2.2.0-Setup.exe` stops at start-up** ("Failed to initialize theme", a
  WiX 5.0.2 bootstrapper issue). Install with the MSI; it has the full setup UI.
- App names containing an apostrophe may fail some older SCCM lookups. Avoid apostrophes in custom request names for now.
- A retried job that fails again is not re-posted to Teams.
- `GET /api/v1/requests` returns only the caller's own requests but has no role check beyond sign-in.
- Automatic update requests, like manual ones, are limited to 25 people and devices; for wider rollouts, deploy the update from the desktop app.
- Delivery depends on SCCM user device affinity; requesters without it get the app published but not targeted, and are told so.

---

## Documentation

[Configuration reference](../CONFIGURATION.md) · [Teams notifications](../TEAMS_NOTIFICATIONS_SETUP.md) · [Teams approval](../TEAMS_APPROVAL_SETUP.md) · [Intune sign-in](../INTUNE_SETUP.md) · [Portal quick-start](../PORTAL_QUICKSTART.md) · [Portal guide](../PORTAL.md) · [Portal API](../PORTAL_API.md) · [Requester notifications](../REQUESTER_NOTIFICATIONS.md) · [Security groups](../SECURITY_GROUPS.md) · [Worker Intune certificate](../INTUNE_CERTIFICATE_SETUP.md) · [Worker troubleshooting](../WORKER_TROUBLESHOOTING.md) · Full notes: [2.2](RELEASE_NOTES_2.2.0.md), [2.1](RELEASE_NOTES_2.1.0.md)
