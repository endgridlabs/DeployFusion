# EndGrid DeployFusion 2.2.0 — release notes

**Released:** October 2026 · **Upgrades from:** 2.1.0, 2.0.1

2.2.0 is the release that ships the 2.1 work as well: 2.1.0 was not released on its own. Its
changes are in [RELEASE_NOTES_2.1.0.md](RELEASE_NOTES_2.1.0.md), and the combined release post
is [RELEASE_ANNOUNCEMENT_2.2.0.md](RELEASE_ANNOUNCEMENT_2.2.0.md).

2.2 is about saving the people who run DeployFusion a few steps a day. Approvers can decide from
the Teams reminder, IT gets the week in one email, routine updates request themselves, and
requesters can see what to expect before they ask.

---

## New features

### Portal and worker

| Feature | Details |
|---|---|
| **Approve from the Teams reminder** | Reminders for waiting portal requests now carry the interactive Approve/Reject card (when Teams approval is on), not just the first post. Every *New request* and *Still waiting* card has an **Open review** button. An answer to any copy of the card is applied once; the request must still be pending. `Worker:TeamsAlerts:ApprovalCardOnReminders`, on |
| **Weekly IT digest** | One email a week: requests raised, approved/rejected and approval rate, median time to decision and to publish, failed jobs and their commonest causes, most requested apps, updates available, and anything needing attention (silent workers, worker certificates expiring within 30 days, requests waiting over two days). Sent once per week across workers; a failed send is retried. `Worker:Digest`, off; uses `Worker:Notifications:Smtp` |
| **Safe-to-update apps** | Super Admins mark published apps *safe to update* on the Jobs page. When WinGet has a newer version the worker raises the update request itself, for the same people and devices, once per version. **It is still approved by a person**, like any other request. `Worker:Updates:AutoRequest` turns the policy off everywhere |
| **What to expect, on the Request page** | "Requests for this app are usually decided within 4 h. 92% of requests for this app are approved. Usually ready 1.2 days after asking." Per-app figures only from three decided requests up; otherwise the portal-wide decision time |
| **Popular in your department** | The catalog shows what colleagues in the same AD department asked for (two or more colleagues, last 180 days). Departments are read from AD by the worker; the portal itself needs no directory rights |
| **Pre-approved apps (fast lane)** | Super Admins keep a list of pre-approved catalog apps on the Review page (per app: target, whether on-behalf requests count, a note). Requests for them are labelled *⚡ Pre-approved app (policy set by …)* and listed **first** on the Review page, in the desktop Approvals tab and on the Teams card, and the catalog and Request page show a *Pre-approved* badge. **A person still approves every one**: the policy grants nothing, the worker never reads it, and custom software and removals are never pre-approved |
| **Category chips and category search** | The catalog's categories are one-click chips with icon and count, and searching matches category names too |

### Desktop app

| Feature | Details |
|---|---|
| **What's new** | Shown once after an upgrade (not on a fresh install), and from **About → What's new** |
| **Check my setup** | **Settings → Check my setup** (and About): mode, SQL database, SCCM site and console, Intune sign-in and certificate expiry, stored secrets, webhooks (set and https), Teams approval flow, and the packaging worker's heartbeat. Read-only: nothing is posted or changed. *Copy as text* for a ticket |
| **Dark theme in dialogs** | Message dialogs, the schedule dialog and the first-run wizard now use the theme's colours (UI review E1/E2) |
| **Intune sign-in without an app registration** | For admins who can create Intune apps and groups but not app registrations or certificates. With *Use Unattended App Registration* off, you sign in with your own account; leave the tenant and client ID blank and DeployFusion uses Microsoft's **Microsoft Graph Command Line Tools** public client (`14d82eec-204b-4c2f-b7e8-296a70dab67e`) and any work or school account (`organizations`). The token is delegated (only your own Intune rights), kept in memory for the session, and no secret is stored. Your tenant must have consented to that app for `DeviceManagementApps.ReadWrite.All` and `Group.ReadWrite.All`. Unattended sign-in, the worker and Enterprise certificates are unchanged: they still need your own app registration, and the worker never signs in interactively |

### CLI

- `deployfusion doctor` runs the same setup checks as the desktop app and exits with code **3**
  when one fails, so monitoring can act on it. It is read-only: the settings file is not
  rewritten. `doctor --host-only` reports the host alone and skips the setup checks (CI and build
  machines, which have no settings).
- Fix: the CLI was built with invariant globalization, which Microsoft.Data.SqlClient refuses, so
  anything in it that touched the Enterprise database failed with "Globalization Invariant Mode is
  not supported".

### Release

- `Setup/Release/New-ReleaseAssets.ps1`: after `Build-Msi.ps1`, produces versioned file names,
  `SHA256SUMS.txt`, a signature check (`-RequireSigned` for public releases) and a winget manifest
  (`EndGridLabs.DeployFusion`), and prints the `gh release create` command. Nothing is uploaded.
- [PORTAL_QUICKSTART.md](../PORTAL_QUICKSTART.md): a one-page portal server set-up.
- `Build-Msi.ps1 -SignCertThumbprint` now signs the **Setup EXE** as well as the MSI: the Burn
  engine is detached, signed and reattached, then the EXE is signed, all SHA-256 with an RFC 3161
  timestamp. It no longer needs the Windows SDK (signtool is used when present, otherwise
  `Set-AuthenticodeSignature`). `Setup/Release/New-TestSigningCertificate.ps1` creates a
  self-signed certificate for internal test builds; it is trusted only where its `.cer` is deployed.

## Changes

- `PortalRequestApproval.PayloadFor` / `DetailsFor` (Core) build the approval payload for both the
  portal and the worker, so an update request raised by the worker is exactly what the worker
  later verifies its job against.
- Requests raised by the update watcher are recorded as requested by `DeployFusion update watcher`
  (not an account: it cannot sign in, approve, or be emailed).
- `portal.db` gains four tables, created on first start: `WorkerMarkers`, `PackageUpdatePolicy`,
  `RequesterDepartments`, `PreApprovedApps`. No SQL Server schema change. The approval payload gains
  an optional `PreApproval` label, which older desktop apps simply ignore.

- **Enterprise: the Intune sign-in method is per machine.** *Use Unattended App Registration* is no
  longer synced through SQL; the tenant and client ID still are. Each machine keeps the value it
  has when upgraded. Before, one admin changing it switched every admin machine, and machines
  without their own secret or certificate could no longer sign in.
- The worker records each portal-published app's WinGet ID in the shared `WingetMappings` table,
  and the desktop Intune tab picks those up (a mapping made on the desktop wins). Without it a
  portal-published Intune app showed no WinGet ID and could not be update-checked. The worker's
  `df_service` role already has the rights.

## Security

- `Microsoft.AspNetCore.Authentication.Negotiate` 10.0.13 (portal): CVE-2026-70179, elevation of
  privilege when LDAP claim resolution is on (the portal does not turn it on).
- `System.Security.Cryptography.Pkcs` pinned to 8.0.2 (pulled in by NuGet.Packaging):
  CVE-2026-84008 and CVE-2026-70162, denial of service in `SignedCms` / `EnvelopedCms`.

## Bug fixes

- **Teams cards were not sent with only a specific webhook set.** Notifications only went out when
  the general *Teams Webhook URL* was filled in; with just the Deployments, Approvals or Version
  Alerts webhook, nothing was posted (portal Teams alerts included), while *Check my setup* showed
  the webhook as fine. Any one webhook now enables notifications. Ring promotions and the
  compliance digest now go to the Deployments webhook (they always used the general one).
- New guides: [CONFIGURATION.md](../CONFIGURATION.md) (every setting, shared or per machine),
  [TEAMS_NOTIFICATIONS_SETUP.md](../TEAMS_NOTIFICATIONS_SETUP.md) (webhooks with Teams Workflows, which
  card goes where) and [INTUNE_SETUP.md](../INTUNE_SETUP.md) (interactive, unattended and worker sign-in).
- **Intune sign-in stopped instead of asking you to sign in.** With *Use Unattended App
  Registration* ticked but no certificate or secret on the machine (often left ticked from an
  earlier setup), the Intune tab failed with "neither a certificate thumbprint nor an App Secret
  is configured" and no sign-in page ever opened. The desktop app now signs you in with your own
  account in that case and says why in the log; Settings warns when unattended is combined with
  Microsoft's public client or a `common`/`organizations` tenant, which only work interactively;
  *Check my setup* shows it as a warning with the fix. The worker never falls back.
- **Apps with "+" in their WinGet ID could not be requested.** Opening Notepad++ (or any WinGet
  search result with a "+") from the catalog gave IIS *HTTP Error 404.11 — double escape
  sequence*, because the ID was part of the URL path and IIS request filtering refuses "+" there.
  The Request page now takes the ID in the query string (`/request?id=…`), which that filter does
  not apply to; old `/request/<id>` links still work. IIS's double-escape protection is unchanged.

- **Interactive Intune sign-in could not be set up.** The tenant and client ID boxes sat inside the
  unattended section of Settings, so they disappeared with *Use Unattended App Registration* off,
  and sign-in then stopped with "Client ID or Tenant ID is missing". They are now shown in both
  modes (see *Intune sign-in without an app registration*).
- **Safe to update could hide an update.** The Jobs page showed *Auto* (and no *Request update*)
  for every app marked safe, even when the watcher had raised nothing: more than 25 recipients,
  nobody left with the app, automatic requests off on the worker, or the request rejected. The
  badge now follows the request that is actually open; otherwise *Request update* stays, and
  requesting a version that is already open is refused.

- **Dashboard "Requests per week" drew the wrong bars.** The Jobs page's progress-bar style (`.bar span`)
  also matched the chart, so every week's date label became a full-height bar: quiet weeks looked
  full and the busiest week split in two. The chart now has its own styles and each week always shows
  a complete column, with an empty week shown as **0** on an empty track, not as a gap. Each column
  is split by where the requests are now (published, approved, waiting, rejected), with a legend, and
  the chart is also shown for a period with no requests at all.
- **Dashboard "Most requested" cut off its numbers.** The Requests, People and Published columns ran
  off the card, so the counts were hidden. The table now fits its card on desktop and phone.

## Upgrading

Same as 2.1: install the MSI over the previous version with the same properties, and re-apply
your `appsettings.json` edits. New worker settings: `TeamsAlerts:ApprovalCardOnReminders`,
`Updates:AutoRequest`, `Digest`.

## Known issues

Carried over from 2.1 (see its notes): apostrophes in some SCCM WQL lookups; a retried job that
fails again is not re-posted to Teams; `GET /api/v1/requests` has no permission check beyond
sign-in (it returns only the caller's own requests).

**By decision:** pre-approved apps do not skip review (the owner chose the fast lane over
auto-approval, 7 Oct 2026). The policy lives in `portal.db` and is only ever a label and a queue order.
