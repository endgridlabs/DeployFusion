# Portal API (v1)

A small JSON API for ServiceNow, Jira, scripts and monitoring, at `https://<server>/deployfusion/api/v1`.
It acts as the signed-in caller exactly as the pages do: Windows authentication, the same roles,
the same validation, and the same approval in the desktop app. There is no approve endpoint.

**Writes need an `X-DeployFusion-Client` header** (any value — your integration's name). Browsers
send Windows credentials to intranet sites by themselves; the header is what stops another web page
from posting here as the user. Bodies must be `application/json`.

| Method | Path | Who | |
|---|---|---|---|
| GET | `/catalog?q=&category=` | anyone signed in | curated catalog |
| GET | `/requests` | anyone | the caller's own requests |
| GET | `/requests/{id}` | owner, or reviewers (Approve) | one request |
| POST | `/requests` | Requester | raise a catalog/WinGet request |
| GET | `/status` | reviewers and packagers (Approve or Deploy) | queue counts, pause, worker health and problems |

`POST /requests` body:

```json
{
  "wingetId": "7zip.7zip",
  "version": "",
  "target": "SCCM",
  "justification": "Needed for the Q4 project",
  "costCenter": "CC-4410",
  "neededBy": "2026-10-15",
  "forPeople": "CONTOSO\\jsmith\nCONTOSO\\akhan",
  "forDevices": "LAB-PC-01"
}
```

Only `wingetId` and `target` are required. `wingetId` must be in the catalog, returned by a portal
WinGet search, or published through the portal before. Responses: `201` with the request;
`400` invalid, `403` no permission, `404` unknown package, `409` duplicate or too many open
requests, `503` the approval database could not be reached (the request is not raised). Errors are
RFC 9457 problem details (`detail` holds the message).

Example (PowerShell, as the current user):

```powershell
Invoke-RestMethod -UseDefaultCredentials -Method Post `
  -Uri https://sccm01/deployfusion/api/v1/requests `
  -Headers @{ 'X-DeployFusion-Client' = 'servicenow' } -ContentType 'application/json' `
  -Body (@{ wingetId = '7zip.7zip'; target = 'SCCM'; justification = 'RITM0012345' } | ConvertTo-Json)
```
