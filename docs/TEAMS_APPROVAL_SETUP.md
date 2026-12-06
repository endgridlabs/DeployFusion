# Teams Interactive Approval — Setup Guide

Approve or reject DeployFusion deployment batches **directly from a Microsoft Teams card**,
without opening the app. Requires **Enterprise mode** (shared SQL Server audit database).

## How it works

```
DeployFusion (requester)                Power Automate                    Shared SQL Server
────────────────────────                ──────────────                    ─────────────────
Queue batch → PENDING ──HTTP POST──▶ HTTP trigger
                                     Post Adaptive Card in Teams
                                     …waits for Approve / Reject…
                                     INSERT decision ────────────────▶ TeamsApprovalResponses
                                                                              │
Any running DeployFusion ◀──────────── 60 s approval poller ◀────────────────┘
  validates role + self-approval, then:
  Approve → APPROVED_REMOTE → executes on the requester's machine
  Reject  → REJECTED (+ Teams rejection notification)
```

DeployFusion never opens an inbound port: the flow writes into the shared database and the
existing approval poller picks the decision up within one tick (~60 s). Every decision is
validated **inside DeployFusion** before it is applied:

- The responder must hold the **Approve** permission: members of the **Approver** or **Super
  Admin** AD group (see [SECURITY_GROUPS.md](SECURITY_GROUPS.md)). DeployFusion looks the Teams
  responder's UPN up in Active Directory and reads their group membership; there is no separate
  role list to maintain. Anyone else's answer is skipped, and so is any answer whose groups
  cannot be read (fail-closed).
- **Self-approval is blocked** — the requester cannot approve their own batch or request.
- Each response is applied **exactly once**, even with several DeployFusion instances running.
- A decision loses gracefully if someone already approved/rejected in-app or on the portal.

### Portal requests

Portal requests use the same flow. The **DeployFusion worker** on the portal server sends each
new portal request to it (as well as posting the request to the approvals webhook), and reads the
answers back itself, so a portal request can be approved from Teams with no desktop app open.
Approve sets `APPROVED_REMOTE` for the portal server, where the worker packages it.

- **Reminders carry the card too (2.2).** While a request waits, each reminder (after 24 h, up to
  3 times) posts a fresh Approve/Reject card and an **Open review** button. Answering any copy
  applies once; later answers are logged as "no longer pending".
  `Worker:TeamsAlerts:ApprovalCardOnReminders` (on by default).
- **Pre-approved apps** (fast lane) arrive titled *⚡ Pre-approved app request*. They still need
  an approver's answer like any other.
- The worker's SQL role (`df_service`) needs `UPDATE` on `TeamsApprovalResponses`: run the
  security configuration tool once after upgrading from 2.0.1. See `Worker:TeamsAlerts` in
  [REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md).

## 1. Create the flow (Power Automate)

Create a new **Instant / Automated cloud flow** with these steps:

### a. Trigger — *When an HTTP request is received*

Method `POST`, request body schema:

```json
{
  "type": "object",
  "properties": {
    "jobId":        { "type": "integer" },
    "appName":      { "type": "string" },
    "target":       { "type": "string" },
    "environment":  { "type": "string" },
    "requestedBy":  { "type": "string" },
    "machine":      { "type": "string" },
    "requestedUtc": { "type": "string" },
    "appList":      { "type": "string" }
  }
}
```

### b. Action — *Post adaptive card and wait for a response* (Microsoft Teams)

Post in your approvals channel. Card JSON (uses dynamic content from the trigger):

```json
{
  "type": "AdaptiveCard",
  "version": "1.4",
  "body": [
    { "type": "TextBlock", "size": "Medium", "weight": "Bolder",
      "text": "🔔 DeployFusion — Approval Required" },
    { "type": "FactSet", "facts": [
      { "title": "Batch",        "value": "@{triggerBody()?['appName']}" },
      { "title": "Target",       "value": "@{triggerBody()?['target']}" },
      { "title": "Environment",  "value": "@{triggerBody()?['environment']}" },
      { "title": "Requested by", "value": "@{triggerBody()?['requestedBy']}" },
      { "title": "Machine",      "value": "@{triggerBody()?['machine']}" },
      { "title": "Job #",        "value": "@{triggerBody()?['jobId']}" }
    ]},
    { "type": "TextBlock", "text": "@{triggerBody()?['appList']}", "wrap": true },
    { "type": "Input.Text", "id": "comment", "placeholder": "Optional comment…" }
  ],
  "actions": [
    { "type": "Action.Submit", "title": "✅ Approve", "data": { "decision": "approve" } },
    { "type": "Action.Submit", "title": "❌ Reject",  "data": { "decision": "reject"  } }
  ]
}
```

### c. Action — *Insert row (V2)* (SQL Server connector)

Insert into `TeamsApprovalResponses` in the DeployFusion database
(the table is created automatically by DeployFusion):

| Column         | Value (dynamic content)                                     |
|----------------|-------------------------------------------------------------|
| `JobId`        | `triggerBody()?['jobId']`                                    |
| `Decision`     | the card response `data.decision` (`approve` / `reject`)     |
| `RespondedBy`  | the card **responder's UPN/email** (from the Teams action)   |
| `Comment`      | the card response `data.comment`                             |
| `RespondedUtc` | `utcNow()`                                                   |

Leave `Processed` / `ProcessedOutcome` unset (they default).

> The SQL connection should use a least-privilege login: map it to the **`df_teams_flow`**
> database role, which the security configuration tool creates with `SELECT` and `INSERT` on
> `TeamsApprovalResponses` only.

## 2. Configure DeployFusion

Settings → **Notifications**:

1. Enable **“Approve / reject directly from Microsoft Teams”**.
2. Paste the flow's **HTTP trigger URL** into *Power Automate Flow URL*.
3. Save. In Enterprise-managed installs both values sync from the central database.

## 3. Verify

1. On machine A, queue a bulk batch for approval (Enterprise + *Require approval* on).
2. The card appears in the Teams channel; a **different admin** clicks **Approve**.
3. Within ~60 s machine A's poller logs `✅ Teams approval…` and executes the batch
   (status `APPROVED_REMOTE` → `EXECUTING` → `SUCCESS` in the Audit Log).
4. Repeat with **Reject** — the entry flips to `REJECTED` and the rejection notification
   posts to the deployments webhook.
5. Negative checks: the requester approving their own batch, and a responder in neither the
   Approver nor the Super Admin group, are both skipped with a warning in the log, and the batch
   stays `PENDING`.

## Troubleshooting

- **Nothing happens after clicking Approve** — check the flow run history (did the SQL
  insert succeed?), then the DeployFusion log for `⚠ Teams approval response … skipped`.
  The skip reason is also stored on the response row (`ProcessedOutcome`).
- **“Responder role … does not permit approving”** — add the responder to the **Approver** (or
  Super Admin) AD group. Their Teams sign-in (UPN) must be the same account's AD
  `userPrincipalName`.
- **“Responder role could not be verified”** — the machine applying the answer (a desktop app,
  or the worker for portal requests) could not read the responder's groups from AD. Check that
  it can reach a domain controller; the decision is not applied until it can.
- **Batch stuck in APPROVED_REMOTE** — DeployFusion must be running on the requester's
  machine; execution happens there because that machine holds the installer files.
  If it never runs, the stall sweep flags it `STALLED` after 2 h for re-queue.
