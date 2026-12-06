# Teams notifications — setup guide

DeployFusion posts cards to Microsoft Teams channels: deployment results, approvals, portal
requests, version updates and more. This guide sets up the channels and says which card goes
where.

Two related features have their own guides:

- **Approve/Reject buttons on the card** (Teams interactive approval, Enterprise): [TEAMS_APPROVAL_SETUP.md](TEAMS_APPROVAL_SETUP.md)
- **Telling requesters** (email and/or their own Teams flow): [REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md)

---

## What goes where

There are four webhook URLs in **Settings → Notifications**. Each card goes to its own webhook
when that is set, and to the **general** webhook otherwise.

| Card | Webhook | Sent by |
|---|---|---|
| Deployment result (SCCM/Intune publish succeeded or failed) | **Deployments** | Desktop app |
| Deployment or bulk batch **rejected** | **Deployments** | Desktop app |
| Deploy Ring promotion (Pilot → Early → Broad → Production) | **Deployments** | Desktop app |
| Compliance digest (*Audit Log → Send digest*) | **Deployments** | Desktop app |
| Portal request **outcome** (published, or the job failed) | **Deployments** | Worker (portal server) |
| Bulk batch waiting for approval (Enterprise) | **Approvals** | Desktop app |
| Portal request **new**, **reminder**, **decision** (with *Open review* button) | **Approvals** | Worker |
| Uploaded installer **failed its scan** (Defender or signature) | **Approvals** | Worker |
| Newer WinGet version of a deployed or portal-published app | **Version Alerts** | Desktop app (Manage Apps monitoring) and worker (daily check) |

Point all four at one channel, or split them: for example *Approvals* to the approvers' channel
and the rest to an IT operations channel. Leave all four blank to turn notifications off.

---

## 1. Create a webhook in Teams (Workflows)

Teams creates incoming webhooks with **Workflows**. Do this once per channel you want cards in:

1. In Teams, open the channel → **⋯ (More options)** → **Workflows**.
2. Choose the template **"Post to a channel when a webhook request is received"**.
3. Name it (for example *DeployFusion — Approvals*), confirm the **team** and **channel**, and
   create it.
4. **Copy the URL** it shows. It is an `https://` address. Keep it safe: anyone who has it can post
   to that channel.

DeployFusion sends standard Adaptive Card messages (`type: message` with an
`application/vnd.microsoft.card.adaptive` attachment), which is what this template expects.

> **Older "Incoming Webhook" connector URLs** also accept these cards for as long as Microsoft
> keeps that connector running. Create new webhooks with Workflows.

---

## 2. Enter the URLs in DeployFusion

**Settings → Notifications:**

| Field | Use |
|---|---|
| **Teams Webhook URL** (general) | Catch-all for every card with no webhook of its own. |
| **Webhook URL — Deployments** | Deployment results, rejections, ring promotions, compliance digest, portal outcomes. |
| **Webhook URL — Version Alerts** | Newer WinGet versions. |
| **Webhook URL — Approvals** | Bulk approvals, portal requests, failed scans. |

Click **🔔 Test** next to the general URL to post a test card, then **Save Settings**.

**Enterprise mode:** the four URLs are shared settings. Saving them on one admin machine stores
them in the SQL database, and every other admin machine picks them up the next time
DeployFusion starts. The **worker** on the portal server reads them when the service starts:
**restart `DeployFusionWorker`** after changing a webhook so its cards use the new URL.

**Check my setup** (Settings or About) shows each webhook that is set and warns about any that
is not `https://`. It never posts a card.

---

## 3. Portal request alerts (the worker)

On the portal server, the worker posts each new portal request to the **Approvals** webhook,
reminds while it waits, and posts the decision and the outcome. Settings live in
`C:\Program Files\Deploy Fusion\Worker\appsettings.json`, section `Worker:TeamsAlerts`:

| Setting | Default | What it does |
|---|---|---|
| `Enabled` | `true` | Post portal request alerts at all |
| `PortalUrl` | *(Notifications:PortalUrl)* | Portal address for the **Open review** button and links, e.g. `https://sccm01.contoso.com/deployfusion`. Without it the cards have no button |
| `ReminderAfterHours` | `24` | Remind after this long without a decision; `0` turns reminders off |
| `MaxReminders` | `3` | Reminders per request |
| `ApprovalCardOnReminders` | `true` | Re-send the Approve/Reject card with each reminder (needs Teams interactive approval) |
| `ProcessTeamsResponses` | `true` | Apply Approve/Reject answers from Teams on the worker, so no desktop app has to be open |

Restart `DeployFusionWorker` after editing the file.

---

## 4. Verify

1. **Settings → Notifications → 🔔 Test**: a test card appears in the general channel.
2. Publish an app from the desktop app: a *Deployment* card appears in the Deployments channel
   (or the general one).
3. Portal server: raise a portal request as a test user. Within about a minute a *New portal
   request* card with **Open review** appears in the Approvals channel.

---

## Troubleshooting

| Symptom | Check |
|---|---|
| No cards at all | At least one of the four URLs is set and saved. The desktop app's log shows `Webhook returned <status> for '<card>'` or `Webhook failed for '<card>'` for each post Teams refused |
| Desktop cards arrive, portal cards do not | Restart `DeployFusionWorker` (it reads webhooks at start), and check `Worker:TeamsAlerts:Enabled` is `true`. Network errors appear in the worker log as `Posting '<card>' to Teams failed`; a card Teams refuses is tried again on the next pass |
| Cards have no **Open review** button | Set `Worker:TeamsAlerts:PortalUrl` (or `Worker:Notifications:PortalUrl`) to the portal's `https://` address |
| "Webhook did not return a success response" on Test | The URL was copied incompletely, the workflow was turned off or deleted, or a proxy blocks `*.logic.azure.com` / `*.powerplatform.com` from this machine |
| Check my setup warns "Not an https:// URL" | Use the `https://` URL Teams gave you; card contents would otherwise cross the network in clear text |
| Wrong channel | Each card goes to its own webhook if set, else the general one (table above) |

## Security notes

- A webhook URL is a credential for posting to the channel. In Enterprise mode it is stored in
  the shared SQL settings, which every DeployFusion role can read; treat that database as
  sensitive, and rotate the webhook (delete and recreate the workflow) if it leaks.
- Card text that comes from requesters is cleaned before posting (no line breaks, control
  characters or markdown links), so a request cannot plant a link on a card approvers act on.
- Buttons on cards only ever open `http(s)://` addresses (the portal's own).
