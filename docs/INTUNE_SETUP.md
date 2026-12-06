# Intune sign-in — setup guide

DeployFusion publishes Win32 apps to Intune through Microsoft Graph. There are three ways it can
sign in; pick per machine.

| | **A. Interactive** | **B. Unattended** | **C. Worker certificate** |
|---|---|---|---|
| Who | An admin at the desktop app | An admin machine that publishes without a sign-in prompt | The portal's packaging worker (a service) |
| Needs an app registration of your own | **No** | Yes | Yes |
| Credential | Your own account (browser sign-in) | Certificate (recommended) or client secret | Machine certificate on the portal server |
| Rights used | **Yours** (delegated) | The app registration's (application) | The app registration's (application) |
| Set up in | Settings → Installation Mode | Settings → Installation Mode | Settings → Worker certificate ([INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md)) |

The choice between A and B is **per machine**: the *Use Unattended App Registration* box is not
shared through the Enterprise database, because the certificate or secret it needs never leaves
the machine. The tenant ID and client ID **are** shared in Enterprise mode.

---

## A. Interactive sign-in (no certificate, no app registration)

For admins who can create Intune apps and groups but cannot create app registrations or upload
certificates — typical for Standalone installs.

1. **Settings → Installation Mode** (the Intune fields): leave **Use Unattended App Registration** *unticked*.
2. Leave **Directory (Tenant) ID** and **Application (Client) ID** **blank**. DeployFusion then
   signs in through Microsoft's own **Microsoft Graph Command Line Tools** app
   (`14d82eec-204b-4c2f-b7e8-296a70dab67e`, the app `Connect-MgGraph` uses) with any work or school
   account (`organizations`).
   *Or* enter your tenant and a public-client app registration of your own (see below).
3. **Save Settings**. The first time you publish to Intune (or open *Manage Intune Apps*), a browser
   sign-in opens. Sign in with your work account.

What it can do is exactly what **your** account can do: the token is delegated and carries
your own Intune and Entra rights, so your role must allow creating Win32 apps and security groups.
The token is kept in memory for the session only; nothing is stored.

**Permissions requested:** `DeviceManagementApps.ReadWrite.All` and `Group.ReadWrite.All`
(delegated). Most tenants require an admin to consent to these once:

> If sign-in shows **"Need admin approval"**, ask a Global Administrator (or Privileged Role /
> Cloud Application Administrator) to consent for the organisation, for example:
> ```powershell
> Connect-MgGraph -Scopes "DeviceManagementApps.ReadWrite.All","Group.ReadWrite.All"
> ```
> and tick **Consent on behalf of your organization** in the prompt. Or in Entra:
> *Enterprise applications → Microsoft Graph Command Line Tools → Permissions → Grant admin consent*.

**Using your own app registration instead** (if your organisation does not allow the Microsoft
Graph Command Line Tools app): create an app registration with **Authentication → Add a platform →
Mobile and desktop applications → `http://localhost`**, set **Allow public client flows = Yes**,
add the two delegated permissions above, grant consent, and enter its tenant and client ID.

> **Safety net:** if *Use Unattended App Registration* is ticked but this machine has no
> certificate or secret, the desktop app signs you in interactively instead of failing, and
> says so in the log. Settings warns when unattended is combined with Microsoft's client ID or a
> `common` / `organizations` tenant, which can only ever sign in interactively.

---

## B. Unattended sign-in (your app registration)

For admin machines that should publish without a sign-in prompt.

### 1. Create the app registration (once, by an Entra admin)

1. [entra.microsoft.com](https://entra.microsoft.com) → **App registrations → New registration**,
   e.g. `DeployFusion-Automation`, single tenant. Note the **Directory (tenant) ID** and
   **Application (client) ID**.
2. **API permissions → Add a permission → Microsoft Graph → Application permissions:**

   | Permission | Needed for |
   |---|---|
   | `DeviceManagementApps.ReadWrite.All` | Create and manage Win32 apps |
   | `Group.ReadWrite.All` | Create the app's assignment groups |
   | `User.Read.All`, `Device.Read.All`, `GroupMember.ReadWrite.All` | **Portal delivery only**: add the requester to the app's group. Without them the app is published and delivery is skipped |

3. **Grant admin consent**.
4. **Certificates & secrets:** upload a certificate's public `.cer` (recommended), or create a
   client secret and copy its *value* (shown once).

### 2. Configure the machine

**Settings → Installation Mode** (the Intune fields): tick **Use Unattended App Registration**, enter the tenant ID (your tenant,
not `common`) and client ID, then **either**

- **Certificate thumbprint** (recommended): the certificate must be in this account's
  `CurrentUser\My` or in `LocalMachine\My`, with a private key this account can open. Rotate by
  importing a new one and changing the thumbprint; no secret ever sits in configuration.
- **Client Secret**: encrypted with Windows DPAPI. With **Restrict stored secrets to my Windows
  account** ticked, only your Windows account on this machine can decrypt it (recommended on
  shared servers); otherwise any account on the machine can.

**Save Settings**, then **Settings → Check my setup**: *Intune sign-in* should be ✔, and an
*Intune certificate* line shows the expiry date (⚠ within 30 days, ✖ when expired).

---

## C. The portal's worker

The worker runs as LocalSystem and cannot use an admin's secret or an interactive sign-in. Give
it its own certificate: **Settings → Worker certificate** on the portal server. Step by step:
[INTUNE_CERTIFICATE_SETUP.md](INTUNE_CERTIFICATE_SETUP.md). It uses the tenant and client ID from
option B, and never falls back to interactive sign-in.

---

## Troubleshooting

| Message | Cause and fix |
|---|---|
| **Need admin approval** | The tenant has not consented to the app's permissions. See *A* above (or grant consent on your own app registration) |
| No browser opens; *"neither a certificate thumbprint nor an App Secret is configured"* | Versions before 2.2.0 with *Use Unattended App Registration* ticked and no credential. Untick it to sign in interactively, or add a certificate or secret |
| **Settings warns: Unattended sign-in needs an app registration** | Unattended is ticked with Microsoft's client ID or a `common`/`organizations` tenant. Untick it, or enter your own app registration |
| **Stored secrets cannot be decrypted here** | The secret was saved under another Windows account (CurrentUser scope) or another machine. Enter it again here, or use a certificate |
| **Certificate … was not found** | The thumbprint is not in `CurrentUser\My` or `LocalMachine\My`, or this account cannot open its private key |
| `AADSTS7000215` / `AADSTS7000222` | The client secret is wrong or expired. Create a new one in Entra |
| `AADSTS700027` | The certificate is not uploaded to the app registration, or does not match |
| **403 Forbidden** from Graph | Missing permission or consent: add it to the app registration (B) or have your account's Intune role checked (A) |

**Check my setup** (Settings or About; `deployfusion doctor` on the command line) reports the
sign-in mode, whether unattended sign-in can work on this machine, certificate expiry and whether
stored secrets are readable here.
