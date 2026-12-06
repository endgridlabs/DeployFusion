# Serving the portal over HTTPS

The portal is an IIS application under the **Default Web Site** (`https://<server>/deployfusion`).
It has no certificate of its own. It is served with the certificate bound to that site's port 443,
which on a ConfigMgr site server is the same binding the management point and distribution point use.

## Can I use the MECM server certificate?

**Yes, if it is a certificate from your internal CA. Not if it is ConfigMgr's self-signed one.**

| What is on :443 | Suitable? | Why |
|---|---|---|
| A PKI-issued web server certificate (HTTPS-mode site systems use one, often from a "ConfigMgr Web Server" template) | **Yes**, if it passes the checks below | Domain machines already trust your CA, so browsers show no warning. |
| **SMS Role SSL Certificate**, the self-signed certificate ConfigMgr creates in HTTP / Enhanced HTTP mode | **No** | No browser trusts it. This is the usual cause of the warning users see today. |

For browsers to show no warning, the certificate needs:

- **Server Authentication** in Enhanced Key Usage (1.3.6.1.5.5.7.3.1).
- **Every name users type** in the Subject Alternative Name: the server FQDN, and any alias
  such as `deployfusion.contoso.com`. A certificate issued only for `sccm01.contoso.com` warns
  anyone who browses to an alias.
- **A chain to a root that domain machines trust.** An enterprise CA root is distributed by Group Policy automatically.
- **RSA 2048 or larger, and not SHA-1 signed.**
- **Its private key on the server.**

**Things to know before you change it:**

- **Changing or renewing the binding affects ConfigMgr too.** It also serves the MP/DP roles, so clients in HTTPS mode see the new certificate. Agree the change with whoever owns the ConfigMgr site. Never swap the certificate just for the portal.
- **Renewal is the same event.** When the web server certificate is renewed, whoever rebinds it for ConfigMgr rebinds it for the portal too. There is nothing portal-specific to remember.
- **You can use a different certificate for the portal,** for a friendly name ConfigMgr's certificate doesn't cover. That needs its own IIS site, or an SNI binding for that host name. Adding the alias to the SAN of the existing certificate is usually simpler.

## Check, then bind

`Set-DeployFusionPortalHttps.ps1` is installed to `<DeployFusion install folder>\Portal\` and lives in the repo at `Setup/Portal/`.
Run it elevated on the portal server. It changes nothing unless you pass `-Apply`.

```powershell
# What is the portal served with now, and would a browser trust it?
.\Set-DeployFusionPortalHttps.ps1

# Check a candidate certificate, including an alias users will browse to
.\Set-DeployFusionPortalHttps.ps1 -Thumbprint <thumbprint> -HostName deployfusion.contoso.com

# Bind it (asks first if it replaces the certificate ConfigMgr is using)
.\Set-DeployFusionPortalHttps.ps1 -Thumbprint <thumbprint> -Apply
```

To find thumbprints, run `Get-ChildItem Cert:\LocalMachine\My | Format-List Subject, FriendlyName, Thumbprint, NotAfter, DnsNameList`.

If the script reports **SMS Role SSL Certificate**, request a web server certificate from your
CA for the server FQDN and any aliases, then bind that one.

## What the portal does itself

- **Redirects `http://` to `https://`** once the site has an HTTPS binding (`Portal:RedirectToHttps`,
  on by default outside Development). Under IIS the port is detected automatically. With no
  binding yet, nothing is redirected, so the portal stays reachable while you sort out the certificate.
- **Sends HSTS** (30 days) on HTTPS responses. Browsers then use HTTPS for this host name
  without asking. That covers the whole host name, not only `/deployfusion`, so any other
  HTTP-only site on the same name will also be opened over HTTPS by browsers that visited the
  portal. ConfigMgr clients don't use HSTS, so they are unaffected.

`-RequireSsl` makes IIS refuse `http://` for `/deployfusion` outright, with a 403.4 error. It is
optional. The redirect already moves users to HTTPS, and with `-RequireSsl` an old `http://` link
shows an error page instead of redirecting. Never set Require SSL on the whole site; that breaks
HTTP clients of the ConfigMgr roles.

## Verify

1. On a domain workstation, browse to `https://<server FQDN>/deployfusion` and to each alias. The padlock should show no warning.
2. Browse to `http://<server FQDN>/deployfusion`. You should land on the `https://` URL.
3. Check a ConfigMgr client still talks to its MP (`ClientLocation.log`, `LocationServices.log`) if the site certificate was changed.
