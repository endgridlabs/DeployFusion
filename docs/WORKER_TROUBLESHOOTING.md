# Worker troubleshooting

The DeployFusion worker runs as a Windows service under **LocalSystem**, on the server with the
portal. Most worker failures come from that account doing something for the first time that
works fine from an admin's desktop session. This page covers the common ones.

Where to look:
- **Portal → Jobs** shows the job's failure and, under *Show what the worker did*, every step.
- The **Application event log**, source *DeployFusionWorker*, has what the worker checks at startup.
- The desktop app's **Audit Log** has the approval entry the job reports to.

---

## "PowerShell script timed out … while loading the ConfigMgr PowerShell module"

**What it means.** SCCM publishing uses the Admin Console SDK for most steps, and the
ConfigurationManager PowerShell module for a few: adding the deployment type, removing an
application, and legacy packages. As SYSTEM, the first load of that module can be slow or stall.
The usual cause is certificate revocation checks on its signed files with no internet or proxy
route for the SYSTEM account.

Since v2.0.1 the worker gives these scripts at least **5 minutes** and runs them with
`-ExecutionPolicy Bypass`. If it still times out, the error names the step it was on.

**A job killed mid-publish can leave a half-built application in SCCM:** the application exists
but has no deployment type and no deployments. **Retry packaging** on the Jobs page removes it
and builds it again once the cause is fixed.

### Time the module load as SYSTEM

Run in an elevated PowerShell on the worker server. It runs a short test as SYSTEM through a
scheduled task, so no extra tools are needed, and writes the timings to `C:\Temp\cm-test.log`.
Replace the site code and server with yours.

```powershell
$site = 'MC1'; $server = 'SCCM01.contoso.com'           # your site code and SMS Provider
New-Item -ItemType Directory C:\Temp -Force | Out-Null
@"
`$sw = [Diagnostics.Stopwatch]::StartNew()
`$log = 'C:\Temp\cm-test.log'
"Started `$(Get-Date -Format s) as `$(whoami)" | Out-File `$log
try {
    Import-Module (Join-Path (Split-Path `$env:SMS_ADMIN_UI_PATH -Parent) 'ConfigurationManager.psd1') -Force
    "Module loaded after `$([int]`$sw.Elapsed.TotalSeconds) s" | Out-File `$log -Append
    if (-not (Get-PSDrive -Name '$site' -ErrorAction SilentlyContinue)) {
        New-PSDrive -Name '$site' -PSProvider CMSite -Root '$server' | Out-Null }
    Set-Location '$($site):\'
    "Site drive ready after `$([int]`$sw.Elapsed.TotalSeconds) s" | Out-File `$log -Append
    (Get-CMSite | Select-Object -First 1 -ExpandProperty SiteName) | Out-File `$log -Append
    "Finished after `$([int]`$sw.Elapsed.TotalSeconds) s" | Out-File `$log -Append
} catch { "FAILED after `$([int]`$sw.Elapsed.TotalSeconds) s: `$(`$_.Exception.Message)" | Out-File `$log -Append }
"@ | Set-Content C:\Temp\cm-test.ps1

$action = New-ScheduledTaskAction -Execute powershell.exe -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\Temp\cm-test.ps1'
Register-ScheduledTask -TaskName DeployFusion-CMTest -Action $action -User 'NT AUTHORITY\SYSTEM' -RunLevel Highest -Force | Out-Null
Start-ScheduledTask -TaskName DeployFusion-CMTest
Start-Sleep -Seconds 20; Get-Content C:\Temp\cm-test.log      # run this line again until "Finished" or "FAILED"
Unregister-ScheduledTask -TaskName DeployFusion-CMTest -Confirm:$false
```

**Reading the result:**

| Log says | Meaning / fix |
|---|---|
| `Finished after` well under a minute | The module is fine as SYSTEM; the earlier failure was the old 60–90 s limit. Retry the job. |
| `Module loaded after` several minutes | Revocation checks with no route out. Give SYSTEM a proxy (`netsh winhttp set proxy <proxy:port>`, or `netsh winhttp import proxy source=ie` from an admin session), or allow the server to reach `crl.microsoft.com` and `ctldl.windowsupdate.com`. Run the test again: the second load should be quick. |
| Stops after `Started` and never continues | The load is blocked outright, most often by the same revocation issue. Apply the same fix. |
| `FAILED … not authorized` or `Access denied` | The server's computer account (`DOMAIN\SERVER$`) lacks an SCCM role. Run the security tool (Settings → Access Groups); it assigns *DeployFusion Package Admin* to the worker. |

---

## "cannot authenticate to Graph unattended"

The worker has no Intune credential it can use. Set up the worker certificate:
[INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md).

## "Refused: … is not what approval #N approved" / "the job names no approval"

A job in the queue didn't match an approval in the approval database, so the worker didn't build
it. This is deliberate (see `docs/internal/TEST_REPORT_2026-09-27.md`, SEC-05). If it happened to a real
request, raise the request again rather than editing the queue.

## Jobs stay "Queued"

The worker isn't running, or it can't publish anything. Its startup event log entry says why:
no ConfigMgr console and no Intune credential means it claims no jobs at all.
