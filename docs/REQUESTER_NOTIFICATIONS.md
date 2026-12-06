# Requester notifications, delivery and deployment status

How a portal request reaches the person who asked, and how they find out. All of it runs in the
DeployFusion worker service on the portal server; settings are in the worker's `appsettings.json`
under `Worker:`. Restart the `DeployFusionWorker` service after changing them.

## Delivery (`Worker:Delivery`) — on by default

After a request is published, the worker adds the people and devices it was for to the new
application's deployment:

| Target | What is added | Where |
|---|---|---|
| SCCM | each person's primary devices (user device affinity), and any named devices | `<package> - Available` (or `- Required`) device collection, as direct members; a collection refresh is requested |
| Intune | each person's Entra ID account (UPN read from AD), and any named devices | `<package> (Available)` (or `(Required)`) group |

- `Intent`: `Available` (default: offered in Software Center / Company Portal) or `Required`
  (installs itself at the next policy cycle).
- A person with more than 5 affinity devices is left for IT to assign by hand (shared and admin
  accounts). A person with no affinity is reported, not guessed at.
- Delivery never fails a published job. What could not be done is written to the job log and the
  requester is told "IT still has to assign it".
- Intune delivery needs these Graph application permissions on the app registration:
  `User.Read.All`, `Device.Read.All`, `GroupMember.ReadWrite.All` (or `Group.ReadWrite.All`,
  which publishing already uses).

Without delivery (before 2.1) apps were published to empty collections and groups and reached
nobody until IT added members.

## Notifications (`Worker:Notifications`) — off until configured

The requester is told when their request is **approved**, **rejected**, needs its **installer
uploaded**, is **published** (with where to find it), or is **delayed** by a packaging failure.
Removals have their own wording. Each notice is sent once; what was sent is stored on the request.

| Setting | |
|---|---|
| `Enabled` | `true` to start sending |
| `PortalUrl` | e.g. `https://sccm01.contoso.com/deployfusion` — links in the messages |
| `Smtp:Host`, `Port`, `EnableSsl`, `From` | an internal relay |
| `Smtp:UseDefaultCredentials` | authenticate as the server's computer account. There is deliberately no password setting |
| `LookUpEmailInDirectory` | read the requester's `mail` attribute from AD (default on) |
| `EmailAddressTemplate` | fallback, e.g. `{user}@contoso.com` (`{domain}` also available) |
| `WebhookUrl` | optional https:// endpoint, e.g. a Power Automate flow that chats the requester in Teams |

The webhook receives JSON: `source`, `event`, `requestId`, `account`, `email`, `subject`, `text`, `link`.

Upgrading does not flood anyone: requests that exist when 2.1 first starts are marked as already
told (only a later *published* is announced).

## Teams alerts for IT (`Worker:TeamsAlerts`) — on by default

The notices above go to the **requester**. These go to **IT's Teams channel**, through the
webhooks set in the desktop app (Settings → Notifications). Without a webhook nothing is posted.

| When | Card | Webhook |
|---|---|---|
| A portal request arrives (also an uploaded installer, a removal) | 🔔 who asked, what, for whom, reason, cost centre, needed-by, link to the portal's Review page | Approvals |
| It is still waiting after `ReminderAfterHours` (24) | ⏰ *Still waiting*, how long; at most `MaxReminders` (3) times | Approvals |
| Approved / rejected — in the desktop app, on the portal or on the Teams card | ✅ / ❌ with who decided | Approvals |
| Published, or packaging failed | ✅ / ❌ with the result, link to *Jobs* to retry | Deployments |

- With **Teams interactive approval** on (Settings → Teams approval flow, see
  [TEAMS_APPROVAL_SETUP.md](TEAMS_APPROVAL_SETUP.md)), a new request also gets the Approve/Reject
  card, and with `ProcessTeamsResponses` (default on) the **worker applies the answer** — no
  desktop app has to be open. Same checks as the app: Approve permission from AD groups, no
  self-approval, applied once. The worker's SQL role needs `UPDATE` on `TeamsApprovalResponses`:
  re-run the security tool after upgrading (`DeployFusion-SqlSecurity.sql` grants it).
- Each card is posted once; a webhook that refuses is retried on the next pass (every minute).
- On upgrade, requests **already waiting** are posted (nobody has seen them); requests already
  decided or finished are not.
- Requester text is shown as plain text: line breaks and link syntax are removed.
- The desktop app no longer posts its own rejection card for portal requests — the worker does.

| Setting | Default | |
|---|---|---|
| `Enabled` | `true` | |
| `PortalUrl` | empty | links on the cards; empty uses `Notifications:PortalUrl` |
| `ReminderAfterHours` | `24` | `0` = no reminders |
| `MaxReminders` | `3` | |
| `ProcessTeamsResponses` | `true` | apply Teams card answers in the worker |

## Deployment status (`Worker:DeploymentStatus`) — on by default

Every 30 minutes, for requests published in the last 30 days, the worker reads back:

- SCCM: per-device state from `SMS_AppDeploymentAssetDetails` — shown to the requester for their
  own devices ("PC-0142: installed") on *My requests*, and as totals on *Jobs*.
- Intune: install counts from the app's install summary — totals on *Jobs*.

## Update detection (`Worker:Updates`) — on by default

Once a day the worker asks WinGet for newer versions of apps published through the portal. They
are listed on *Jobs → Updates available* and alerted to the version-update webhook. **Request
update** raises an ordinary request for everyone who has the current version; it is approved in
the desktop app like any other. Nothing is packaged automatically.

## Removal requests

On *My requests* a published app has **Remove from my devices**. That raises a removal request,
approved in the desktop app like any other; the worker then moves the devices/accounts from the
Available and Required deployments into Uninstall. One removal per published request.
