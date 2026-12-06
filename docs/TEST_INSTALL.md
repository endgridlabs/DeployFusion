# Test install before delivery

`Worker:TestInstall` makes the worker install each newly published SCCM package on a test machine
— and uninstall it again — before anyone's device is added. If either step fails, the job fails
with the exit code and the package reaches nobody (it exists in SCCM, targeted at empty
collections). Off by default.

## Why

Nothing else ever runs a generated package before it ships. A wrong silent switch shows a window
and waits; a bad uninstall breaks every later removal and upgrade. Both are caught here.

## Setting it up

1. **A disposable test machine.** A VM you can revert to a clean snapshot — packages really are
   installed on it. Windows version and architecture like your fleet's.
2. **WinRM** enabled on it (`Enable-PSRemoting -Force`), reachable from the portal server.
3. **Rights:** the worker runs as LocalSystem, which the network sees as the server's computer
   account. Add `DOMAIN\SERVER$` to the test machine's local **Administrators**.
4. In the worker's `appsettings.json`:

   ```json
   "TestInstall": { "Enabled": true, "Computer": "TESTVM01", "TimeoutMinutes": 30, "RunUninstall": true }
   ```

5. Restart the `DeployFusionWorker` service.

Check it from the server first, as SYSTEM (e.g. `psexec -s powershell`):
`Invoke-Command -ComputerName TESTVM01 { hostname }` must answer.

## What it does

1. Publishes to SCCM as usual (content share, application, deployments to empty collections).
2. Opens a PowerShell remoting session to the test machine and copies the package folder from the
   content share to `C:\Windows\Temp\DeployFusionTest\<package>` (`Copy-Item -ToSession`, so no
   second hop is needed).
3. Runs `Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent`, then the same
   with `Uninstall`. Exit codes 0, 3010 and 1641 are success; a run past `TimeoutMinutes` is
   killed and counted as a failure.
4. Removes the copy. On success, delivery and Intune publishing continue.

It covers SCCM and Both targets (the SCCM package folder is what is tested). It checks exit codes;
it does not yet evaluate the detection rule on the test machine.

A failure fails the attempt; the worker retries up to `MaxAttempts` like any failure, so fix the
switches (or package the app by hand) and use *Retry packaging* on the Jobs page.
