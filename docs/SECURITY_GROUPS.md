# Access control: AD security groups

DeployFusion roles come from Active Directory group membership. The same groups are granted
the matching rights in SCCM and SQL Server, so what the app allows and what the platform
allows line up:

```
AD group  →  DeployFusion role  →  app permissions  →  SCCM role + SQL database role
```

| AD group | Role | In the app | SCCM | SQL role |
|---|---|---|---|---|
| `EndGrid_DeployFusion_SuperAdmin` | Super Admin | Everything: approve, delete, rollback, supersedence, settings, Access Groups | Application Administrator | `df_admin` |
| `EndGrid_DeployFusion_PackageAdmin` | Package Admin | Package, deploy, submit bulk batches for approval | **DeployFusion Package Admin**: Application Administrator without Delete | `df_packager` |
| `EndGrid_DeployFusion_Approver` | Approver | Approve and reject. Execution runs on the requester's machine | **None**: approving only changes the database | `df_approver` |
| `EndGrid_DeployFusion_ReadOnlyAdmin` | Read Only | View apps, deployments, audit log | Read-only Analyst | `df_reader` |
| *(none)*, any domain account | Requester | Portal only: request applications | — | — |

Every SCCM grant is limited to the `DeployFusion` security scope. No two groups share an SCCM
role. An Approver-only account has Package App, Manage Apps, Intune, Bulk Import,
Multi-Package, Migration and Deployment Rings disabled, because it holds no SCCM rights to use them.

- **No group, no access.** In Enterprise mode, a user in none of the four groups cannot open
  the desktop app. It explains why, lists the groups, and closes. Nothing falls back to Admin.
  The old `UserRoles` table did: any name without a row was Admin. It is no longer read.
- **Several groups add up.** Permissions are the union. Someone in both Package Admin and
  Approver can deploy and approve, but not their own requests.
- **Groups are domain groups.** Local and built-in groups (`BUILTIN\…`, `NT AUTHORITY\…`,
  `<machine>\…`) are never honoured, and local accounts get nothing. A bare group name is
  qualified with the user's own domain. Write `DOMAIN\Group` to name another domain.
- **Changes need a new logon token.** Windows reads membership at sign-in, so someone added
  to a group must sign out and back in before DeployFusion sees it. The portal picks it up
  within its role cache window (`Portal:RoleCacheSeconds`, default 60).
- **Group names are shared settings.** They live in the `GlobalSettings` table, which only
  `df_admin` can write, and are edited in **Settings → Access Groups** (Super Admin only).
  That screen shows whether each group resolves in AD, and can check any user's access by UPN.
- **If group membership can't be read** (domain unreachable), the desktop app falls back to
  Read Only and flags the badge amber. The portal falls back to Requester.
- **Approvers never deploy.** An Approver's approval, whether in the app or in Teams, is
  handed to the requester's machine (`APPROVED_REMOTE`). It runs there under the requester's
  SCCM rights. Rollback, supersedence and settings are Super Admin only.

## Rolling it out

The order matters. If you upgrade DeployFusion before the groups exist and have members,
everyone is locked out.

### First-run setup

The first time DeployFusion opens in Enterprise mode, the wizard walks through the whole setup
as the admin who opened it:

1. **SQL Server and database.** It connects and creates the database.
2. **SCCM server and site code.** It tests the connection. This is optional for Intune-only use.
3. **Security setup:**
   - **Domain:** detected from the machine.
   - **OU:** where missing groups are created. **Browse** lists the domain's OUs; the default
     is the Users container.
   - **Group names:** editable.
   - **Portal and worker access:** shown only when the portal is installed on this machine.
     It grants the IIS app pool its SQL login, and the worker its SQL login and the SCCM
     Package Admin role. The login names depend on where SQL runs:
     - Always: the server's computer account, `DOMAIN\SERVER$`. SQL Server sees the portal and
       worker as this account over the network, and can do so even when SQL runs on the same server.
     - Also, with SQL on the same server: `IIS APPPOOL\DeployFusionPortal` and `NT AUTHORITY\SYSTEM`.
     - The tool finds an installed portal by itself, so a run from the Start Menu grants these too.
   - **Check Configuration** shows the ✓ / • / ✗ list, then offers the three choices below.
     *Configure automatically* also makes you the first member of the Super Admin group if
     it's new or empty. You then have to sign out of Windows and back in, and DeployFusion says so.

The same screen is also available in two other places:
- **Settings → Access Groups → Run Security Setup**
- **the access-denied message**, which offers *Open Security Setup*. That's the way in when
  a silent `ENTERPRISE=1 SQLSERVER=…` install skipped the wizard and no groups exist yet.
  Setup runs with your own rights, so offering it to anyone grants nothing.

The MSI itself never touches AD, SCCM or SQL. Its actions run as LocalSystem, which can do
none of this.

### The security configuration tool

The wizard is a front end for `Configure-DeployFusionSecurity.ps1`, which ships in
`C:\Program Files\Deploy Fusion\Security\` and on the Start Menu as *Deploy Fusion Security
Configuration*. The tool is what gets exported for other teams, so the wizard, a re-run and
the exported scripts all work the same way.

It fills in the SQL server, database, site code and company prefix from DeployFusion's own
settings, then:

1. **Checks, read-only.** It reports every item as ✓ configured, • configuration required, or
   ✗ blocked, with the reason:
   - **AD:** module, domain, whether each group exists and is a *security* group, and your
     right to create groups in the target OU. If the Super Admin group is new or empty, it
     offers to add you as its first member; otherwise nobody could open DeployFusion.
   - **SCCM:** connection, whether you are Full Administrator, the scope, the Package Admin
     role (and that it lacks Delete), each group's administrative user (right role, scope and
     collections, nothing extra; none for Approver), and existing apps outside the scope.
   - **SQL:** connection, sysadmin, database, tables and roles, each group's login, user and
     role membership, the role group names in shared settings, and leftover `db_owner`-style grants.
2. **Offers three choices:**
   - `[1] Configure automatically`: lists the exact changes, asks Y/N, applies them, logs
     each as Created / Configured / Removed / Failed, then checks everything again and
     prints the final report.
   - `[2] Use existing configuration`: changes nothing.
   - `[3] Skip and configure manually`: exports a folder for the admins who own each system:
     - `1-AD-Administrators.ps1` and `2-SCCM-Administrators.ps1` run this same tool limited
       to their area; it still checks and asks before changing anything.
     - `3-SQL-DBA.sql` is the plain T-SQL script with the values filled in.

Run it again at any time. It only changes what is missing or wrong. The log is in
`C:\ProgramData\EndGrid\DeployFusion\Logs\SecurityConfiguration-*.log`.

```powershell
# Report only (exit code 0 = configured, 3 = changes required, 2 = blocked)
.\Configure-DeployFusionSecurity.ps1 -Mode Check
# Export for other teams
.\Configure-DeployFusionSecurity.ps1 -Mode Export -ExportPath C:\Temp\DFSecurity
# Service accounts, when the portal/worker are installed (SQL on another server shown)
.\Configure-DeployFusionSecurity.ps1 -WorkerAccount 'CONTOSO\WEB01$' `
    -PortalSqlLogin 'CONTOSO\WEB01$' -WorkerSqlLogin 'CONTOSO\WEB01$'
```

The tool needs:
- **Windows PowerShell 5.1**
- **RSAT Active Directory module**, for the AD part
- **Configuration Manager console**, for the SCCM part
- **Permissions:**
  - right to create groups in the OU (`-GroupOU`, default the domain's Users container)
  - SCCM Full Administrator
  - SQL sysadmin

Anything you lack shows as ✗ blocked, with the export as the way forward.

### Order

1. Open DeployFusion and complete the first-run wizard's security step. Alternatively, run the tool,
   or have the three teams run the exported scripts.
2. **Add people to the groups.** The old `UserRoles` table is a starting point; the SQL
   script prints it. Map the old roles like this:
   - Admin → SuperAdmin or Approver (decide per person: approving and administering are
     now separate)
   - Operator → PackageAdmin
   - ReadOnly → ReadOnlyAdmin
3. **Upgrade DeployFusion** on the other machines. Open it as a Super Admin and check that
   **Settings → Access Groups** shows ✅ for all four groups. Then use *Check a user's access*
   on one person per role.
4. **Verify with a real user per role:**
   - A Package Admin can package, and can submit a bulk batch but not approve it.
   - An Approver can approve that batch, which then runs on the requester's machine.
   - A Read Only user can browse, but every action is disabled.
   - Someone in no group gets the access-denied message.
5. **Remove legacy access.** The tool never removes these, because they are not
   DeployFusion's:
   - Re-run the SQL script with `RemoveLegacyGrants = 1`.
   - If the database owner is a person, move ownership to `sa`.
   - In SCCM, delete the per-user administrative users packagers had before.

## What each layer enforces (Stage 1)

| Action | App | SCCM | SQL |
|---|---|---|---|
| Deploy / package | Package Admin, Super Admin | DeployFusion Package Admin, Application Administrator | — |
| Delete apps | Super Admin | Application Administrator only (Package Admin's role lacks Delete) | — |
| Approve | Approver, Super Admin | — | `UPDATE AuditLog`: approver, **packager**, admin |
| Change role groups / shared settings | Super Admin | — | `df_admin` only |
| Purge audit history | Super Admin | — | `df_admin` only (`DELETE`) |

**Known Stage 1 gaps.** These are enforced by the app but not yet by the platform:

- **Package Admins can still approve directly in SQL.** They need `UPDATE` on `AuditLog` to
  record their own jobs' progress, and table-level grants can't restrict that to their own
  rows or to columns other than `Status`. So a Package Admin connecting with SSMS could approve
  a batch. The app refuses it; SQL doesn't yet.
- **`AuditLog.Operator` is written by the client**, so the recorded requester can be forged
  the same way.
- **The Package Admin role's missing Delete is unverified on a real site.** The tool builds
  it by copying *Application Administrator* and clearing the Delete bit on Application and
  Package. On first use, open the role in the console and confirm Delete is the only
  difference.

**Stage 2** closes the SQL gaps. It moves every status change, approval and settings write
into stored procedures that check the caller's group server-side (`IS_MEMBER`) and stamp
`SUSER_SNAME()` as the operator, then removes direct table writes.

## Service accounts

- **Portal (IIS app pool)** and **worker (LocalSystem)** get `df_service`: they can read,
  publish requests, and record job status. If SQL is on another server, both connect as the
  web server's machine account (`DOMAIN\SERVER$`).
- **The worker needs the content share.** It downloads the installer from WinGet and builds
  the package in the active profile's *Default Destination Path*, which is also the wizard's
  *Content share* field. That must be a UNC share, and `DOMAIN\SERVER$` needs **Modify** on
  it (share and NTFS permissions), because LocalSystem reaches the network as the computer
  account.
- **The worker needs WinGet as LocalSystem.** It finds `winget.exe` in the App Installer package
  folder. If App Installer was only installed for one user, provision it for all users.
- **The worker publishes to SCCM under its own account.** Give that account the Package
  Admin SCCM role (`-WorkerAccount`). Approved portal requests are packaged with its rights,
  not the approver's.
- **Teams approval flow** gets `df_teams_flow` (insert responses only). Responders are checked
  against the groups by UPN, and anyone in Approver or Super Admin may approve.
