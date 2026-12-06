# Worker certificate for Intune publishing

If you use the self-service portal, the **DeployFusion worker** publishes approved requests to
Intune. It needs its own certificate to sign in. This page explains the one-time setup.

## Who needs this

| Machine | Needs a certificate? |
|---|---|
| **The server that runs the DeployFusion worker** (where the portal is installed) | **Yes, one certificate** |
| Admin workstations running the DeployFusion app | No |
| Portal users and approvers | No |
| Client devices receiving apps | No |

If you run the worker on more than one server, give each server its own certificate, all uploaded
to the same app registration.

## Why a certificate

The worker is a Windows service running as **LocalSystem**. When you save the Intune client
secret with *Restrict stored secrets to my Windows account* enabled, only your Windows account can
decrypt it, and the worker fails with:

> the stored Intune client secret could not be decrypted by DOMAIN\SERVER$ …

A certificate in the server's machine store has no such tie to one person's account. Its private
key never leaves the server and can't be exported. The worker can use it, and so can administrators
on that server; ordinary accounts can't. Nobody's password or profile is involved, and rotating it
is a matter of uploading a new certificate.

The worker's certificate is separate from the *Certificate Thumbprint* field that desktop
admins can use for themselves. Only the worker reads the worker certificate, so setting it never
changes how the DeployFusion app signs in on that server.

## Before you start

- The DeployFusion app is installed **on the worker server**. That's where the portal and worker
  run, typically your ConfigMgr server.
- An Entra app registration with the **application** permissions
  `DeviceManagementApps.ReadWrite.All` and `Group.ReadWrite.All`, with admin consent granted.
  This is the same app DeployFusion already uses for Intune.
- The **Directory (tenant) ID** and **Application (client) ID** are entered in DeployFusion
  Settings. They're under *Use Unattended App Registration*.
- You can approve an administrator (UAC) prompt on the server, and you can add a certificate to
  the app registration in Entra (Application Administrator, Cloud Application Administrator, or
  owner of the app).

## Setup from Settings (recommended)

On the worker server, open DeployFusion → **Settings** → **Worker certificate (portal packaging
service)**.

1. **Click Create certificate…** and approve the administrator prompt. DeployFusion then:
   - creates `CN=DeployFusion Worker (<SERVER>)` in `LocalMachine\My` (RSA 2048, SHA-256, valid 2
     years, private key non-exportable)
   - saves its thumbprint as the worker certificate
   - exports the **public** certificate to `C:\ProgramData\EndGrid\DeployFusion\Certificates\`,
     shows it in File Explorer, and copies its path to the clipboard
   - opens your app registration in the Entra admin center
2. **In Entra**, go to **Certificates & secrets → Certificates → Upload certificate**, choose the
   `.cer` file, and click **Add**.
3. **Back in DeployFusion, click Test sign-in & restart worker** and approve the prompt.
   DeployFusion signs in to Entra with the certificate, exactly as the worker will. If it works, it
   restarts the worker so the worker starts using the certificate. It also warns you if the app is
   missing one of the permissions above.

That's it. Portal requests for **Intune** or **Both** now publish.

The status line under the thumbprint shows whether the certificate is present and when it expires.
It warns from 30 days before expiry.

> **Why DeployFusion doesn't upload the certificate for you:** adding a certificate to an app
> registration needs the `Application.ReadWrite.All` Graph permission, which lets a program change
> *any* app in your tenant. DeployFusion's own permissions are limited to Intune apps and groups,
> and it should stay that way. The upload is a one-time, three-click step.

## Setup by hand (PowerShell)

Use this if you prefer scripts, or want to use a certificate from your own CA. Run it in an
**elevated** PowerShell on the worker server. The script ships with DeployFusion in
`<install folder>\Intune\`.

```powershell
cd "C:\Program Files\Deploy Fusion\Intune"   # the default install folder; adjust if you changed it

# 1. Create the certificate and export the public .cer
.\New-DeployFusionWorkerCertificate.ps1 -Mode Create
#    -> prints the thumbprint and the .cer path. Upload the .cer in Entra
#       (App registrations -> your app -> Certificates & secrets -> Certificates).

# 2. Test sign-in, and restart the worker if it works
.\New-DeployFusionWorkerCertificate.ps1 -Mode Test -Thumbprint <thumbprint> `
    -TenantId <tenant-id> -ClientId <client-id> -RestartWorker
```

Then put the thumbprint into **Settings → Worker certificate thumbprint** and save.

**Using a certificate from your own CA:** import it into `LocalMachine\My` *with* its private key,
make sure the private key is readable by SYSTEM (`certlm.msc` → the certificate → *All Tasks →
Manage Private Keys*), upload its public part to the app registration, and paste its thumbprint
into Settings.

## Do and don't

- **Do** copy and upload the `.cer` file freely. It contains only the public certificate.
- **Don't** export the certificate *with its private key* (`.pfx`) to move it to another machine.
  Whoever holds that file can publish to your tenant. Create a separate certificate on each server
  instead.
- **Don't** put the worker certificate's thumbprint in the desktop *Certificate Thumbprint* field.
  That field is for admins' own sign-in; a non-elevated admin can't use a machine-store key.

## Renewing or replacing the certificate

1. In Settings, click **Create certificate…** again. The old certificate keeps working until you
   remove it.
2. Upload the new `.cer` in Entra, then click **Test sign-in & restart worker**.
3. Delete the **old** certificate from the app registration in Entra. Optionally remove it from the
   server:
   ```powershell
   .\New-DeployFusionWorkerCertificate.ps1 -Mode Remove -Thumbprint <old-thumbprint>
   ```
   `-Mode Remove` only removes certificates DeployFusion created.

## Troubleshooting

| What you see | What it means |
|---|---|
| *Entra does not recognise this certificate for the app yet* (AADSTS700027) | The `.cer` hasn't been uploaded to **this** app registration, or was uploaded moments ago. Wait a few minutes and test again. |
| *No application with this client ID exists* (AADSTS700016) | The Application (client) ID in Settings is wrong, or belongs to another tenant. |
| *Signed in, but the app is missing application permission(s)* | Add the listed permissions as **Application** permissions and grant admin consent. |
| Worker log: *Intune publishing is unavailable: the worker certificate cannot be used…* | The thumbprint in Settings doesn't match a certificate in `LocalMachine\My` on the worker server, or the certificate has no private key there. |
| *Worker not on this computer* when clicking Create | You're on a workstation. Do this on the server where the portal and worker are installed. |

The worker checks its Intune sign-in when it starts and writes the result to the Application event
log (source *DeployFusionWorker*). Look there first if Intune jobs fail.
