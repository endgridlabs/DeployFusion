# Configuration reference

Where every DeployFusion setting lives, what is shared between machines, and which guide covers
it. Start with **Settings → Check my setup** (or `deployfusion doctor`): it checks most of what is
below and says what to fix.

## At a glance

| What | Where | Shared? | Guide |
|---|---|---|---|
| Install mode, SQL server and database | MSI properties → registry; first-run wizard | Per machine | [README](../README.md) (Installation) |
| SCCM environments, company prefix, approvals, version monitoring | Desktop app, **Settings** | **Enterprise: shared** via SQL | [README](../README.md) (First-Time Setup) |
| Teams webhooks, Teams approval flow | Desktop app, **Settings → Notifications** | **Enterprise: shared** | [TEAMS_NOTIFICATIONS_SETUP.md](TEAMS_NOTIFICATIONS_SETUP.md), [TEAMS_APPROVAL_SETUP.md](TEAMS_APPROVAL_SETUP.md) |
| Intune tenant and client ID | Desktop app, **Settings → Installation Mode** | **Enterprise: shared** | [INTUNE_SETUP.md](INTUNE_SETUP.md) |
| Intune sign-in method, certificate thumbprint, client secret | Desktop app, **Settings → Installation Mode** | **Per machine** | [INTUNE_SETUP.md](INTUNE_SETUP.md) |
| Worker's Intune certificate | Desktop app on the portal server, **Settings → Installation Mode → Worker certificate** | Per machine | [INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md) |
| Roles (Super Admin, Package Admin, Approver, Read Only) | **AD security groups**; group names in Settings → Access Groups | Group names shared | [SECURITY_GROUPS.md](SECURITY_GROUPS.md) |
| SQL and SCCM rights per group | Security configuration tool (Start Menu) or `DeployFusion-SqlSecurity.sql` | Server-side | [SECURITY_GROUPS.md](SECURITY_GROUPS.md) |
| Portal behaviour (uploads, HTTPS redirect, role cache) | `C:\inetpub\wwwroot\deployfusion\appsettings.json` | Portal server | [PORTAL.md § Configuration](PORTAL.md#configuration) |
| Worker behaviour (delivery, alerts, digest, scanning, updates…) | `C:\Program Files\Deploy Fusion\Worker\appsettings.json` | Portal server | [PORTAL.md § Configuration](PORTAL.md#configuration) |
| Requester email / Teams flow | Worker `appsettings.json`, `Worker:Notifications` | Portal server | [REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md) |
| Portal HTTPS certificate | IIS binding; `Set-DeployFusionPortalHttps.ps1` | Portal server | [PORTAL_HTTPS.md](PORTAL_HTTPS.md) |
| Theme, AI assistant, layout | Desktop app, Settings | Per machine | [README](../README.md) |

---

## Desktop app settings

Stored in **`C:\ProgramData\EndGrid\DeployFusion\appsettings_v2.json`** (machine-wide, one file per
computer). The portal's worker reads the same file on the portal server.

### Shared in Enterprise mode

Saving these on any admin machine writes them to the `GlobalSettings` table in SQL; every other
machine picks them up at its next start (the worker when its service restarts).

| Setting | Settings page |
|---|---|
| Environment profiles (SCCM server, site code, shared drive path) and the active profile | Installation Mode |
| Company prefix | Installation Mode |
| Intune tenant ID, Intune client ID | Installation Mode |
| Admin Console path | (detected; settings file) |
| General, Deployments, Version Alerts and Approvals webhook URLs | Notifications |
| Require approval before deploy | Notifications |
| Version monitoring on/off, check interval | Notifications |
| Teams interactive approval on/off, flow URL | Notifications |
| Audit archive folder | Notifications |
| Role group names (Super Admin, Package Admin, Approver, Read Only) | Access Groups |

An empty text value in SQL never overwrites a value a machine already has.

### Per machine (never synced)

| Setting | Why it stays local |
|---|---|
| Use Unattended App Registration (Intune sign-in method) | Depends on a credential only this machine has |
| Intune certificate thumbprint, client secret | The certificate and the DPAPI-encrypted secret only exist here |
| Worker certificate thumbprint | One certificate per portal server |
| Restrict stored secrets to my Windows account (DPAPI scope) | A property of how this machine encrypts |
| SQL *Encrypt* / *Trust server certificate* | Transport settings for this machine's connection |
| AI provider, model and API key | Bring-your-own key, encrypted on this machine |
| Theme, session timeout, window layout, last-seen version | Personal preferences |

---

## Installer properties and registry

| MSI property | Registry value (`HKLM\SOFTWARE\EndGrid\DeployFusion`) | Effect |
|---|---|---|
| `ENTERPRISE=1` | `EnterpriseMode = "1"` | Enterprise only: the first-run wizard skips the mode choice and Standalone is not offered |
| `SQLSERVER=<server>` | `SqlServer` | Pre-fills the SQL server |
| `SQLDB=<name>` (default `EndGrid_DeployFusion`) | `DatabaseName` | Pre-fills the database name |
| `PORTAL=1` | — | Also installs the portal in IIS (`/deployfusion` under the Default Web Site) and the `DeployFusionWorker` service |
| — | `InstallPath` | Installation folder, for detection rules |

Examples:

```powershell
# Admin workstation, Enterprise
msiexec /i EndGridDeployFusion-2.2.0.msi /qn ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion

# Portal server
msiexec /i EndGridDeployFusion-2.2.0.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion /l*v "%TEMP%\DF.log"
```

---

## Portal server files

| File | Contains |
|---|---|
| `C:\Program Files\Deploy Fusion\Worker\appsettings.json` | `Worker:*`: delivery, Teams alerts, requester notifications, weekly digest, scanning, update detection, test install, queue timings. Restart `DeployFusionWorker` after editing |
| `C:\inetpub\wwwroot\deployfusion\appsettings.json` | `Portal:*`: upload limit, HTTPS redirect, role cache, database path. Recycle the app pool after editing |
| `C:\ProgramData\EndGrid\DeployFusion\portal.db` | Requests, jobs and portal state (SQLite). Back it up before upgrades |

**Back up both `appsettings.json` files before upgrading**: an upgrade can replace them with the
new defaults. Every setting, with its default: [PORTAL.md § Configuration](PORTAL.md#configuration).
