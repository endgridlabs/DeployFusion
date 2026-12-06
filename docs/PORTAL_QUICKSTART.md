# Portal server quick-start

From a bare Windows server to a working DeployFusion portal in about an hour. Each step links
to the full guide; this page is the order to do them in.

**You need:** a domain-joined Windows Server with IIS, the Configuration Manager console, a SQL
Server you can create a database on, and Domain Admin (or delegated) rights to create AD groups.

## 1. Prerequisites (10 min)

```powershell
# IIS with Windows Authentication
Install-WindowsFeature Web-Server, Web-Windows-Auth, Web-Mgmt-Console
```

- Install the **ASP.NET Core Hosting Bundle 10** (the MSI refuses `PORTAL=1` without it).
- Install the **Configuration Manager console** on this server (the worker publishes through it).
- Install **App Installer (WinGet)** so the worker can search and download packages.

## 2. Install (5 min)

```powershell
msiexec /i EndGridDeployFusion-2.2.0.msi PORTAL=1 ENTERPRISE=1 SQLSERVER=<sql-server> SQLDB=EndGrid_DeployFusion /l*v "%TEMP%\DF.log"
```

This puts the portal at `http://<server>/deployfusion` (app pool `DeployFusionPortal`) and the
**DeployFusionWorker** service (LocalSystem) on the server. Admin workstations only need
`ENTERPRISE=1 SQLSERVER=… SQLDB=…`, without `PORTAL=1`.

## 3. Security groups, SQL and SCCM rights (15 min)

Start **DeployFusion** on the server once and finish the setup wizard. Its second page (or
*Start menu → Deploy Fusion Security Configuration*) runs `Configure-DeployFusionSecurity.ps1`, which:

- creates the four AD groups (Super Admin, Package Admin, Approver, Read Only),
- gives them their SQL roles, and gives `DOMAIN\SERVER$` (portal app pool and worker) `df_service`,
- maps the SCCM security roles, including the worker account (`-WorkerAccount`).

Add yourself to the Super Admin group, then **sign out and back in** so the token carries it.
Details: [SECURITY_GROUPS.md](SECURITY_GROUPS.md).

## 4. HTTPS (5 min)

```powershell
cd "C:\Program Files\Deploy Fusion\Portal"
.\Set-DeployFusionPortalHttps.ps1                                   # reports on the certificate on :443 now
.\Set-DeployFusionPortalHttps.ps1 -Thumbprint <thumbprint> -Apply   # binds a trusted one to the Default Web Site
```

On a ConfigMgr server :443 often carries the self-signed "SMS Role SSL Certificate", which no
browser trusts; the script flags it. The portal redirects HTTP to HTTPS once a binding exists.
[PORTAL_HTTPS.md](PORTAL_HTTPS.md).

## 5. Intune (optional, 15 min)

1. Desktop app → **Settings → Worker certificate → Create** (elevated), upload the `.cer` to the
   app registration. [INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md)
2. Grant the app registration `User.Read.All`, `Device.Read.All`, `GroupMember.ReadWrite.All`
   (application permissions, admin consent) so the worker can deliver to people.

## 6. Tell people (5 min)

Desktop app → **Settings → Notifications**: paste a Teams incoming-webhook URL. New portal
requests, reminders (with the Approve/Reject card when Teams approval is on), decisions and
outcomes go to that channel.

Optional, in `C:\Program Files\Deploy Fusion\Worker\appsettings.json`:

| Section | Turn on for |
|---|---|
| `Worker:Notifications` | Emails to requesters (SMTP relay). [REQUESTER_NOTIFICATIONS.md](REQUESTER_NOTIFICATIONS.md) |
| `Worker:Digest` | A weekly summary email to IT (uses the same SMTP relay) |

Restart the worker after editing: `Restart-Service DeployFusionWorker`.

## 7. Check it (5 min)

- Desktop app → **Settings → Check my setup**: every line should be ✔ (or – for what you skipped).
  The same checks from a prompt: `deployfusion doctor` (exit code 3 if something is broken).
- Open `https://<server>/deployfusion`, request **7-Zip** for yourself, approve it from Teams or
  the desktop app's **Approvals** tab, and watch it on the portal's **Jobs** page until it shows
  *Published*. It appears in Software Center within the hour.

If any step fails: [PORTAL.md → Troubleshooting](PORTAL.md#troubleshooting) and
[WORKER_TROUBLESHOOTING.md](WORKER_TROUBLESHOOTING.md).
