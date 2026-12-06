# DeployFusion documentation

Everything for installing, configuring and running EndGrid DeployFusion **2.3.0**. New here? Start
with the [project README](../README.md), then the guide for what you are setting up.

## Release notes

| Version | Notes |
|---|---|
| **2.3.0** (current) | [Release notes](release-notes/RELEASE_NOTES_2.3.0.md): security hardening, upgrade steps, known issues |
| 2.2.0 | [Release notes](release-notes/RELEASE_NOTES_2.2.0.md) Â· [Announcement](release-notes/RELEASE_ANNOUNCEMENT_2.2.0.md) |
| 2.1.0 | [Release notes](release-notes/RELEASE_NOTES_2.1.0.md) (shipped as part of 2.2.0) |

## Setting up

| Guide | For |
|---|---|
| [Configuration reference](CONFIGURATION.md) | Every setting in the desktop app, portal and worker |
| [Security groups](SECURITY_GROUPS.md) | The four AD roles, and what each may do in the app, portal, SCCM and SQL |
| [Intune sign-in](INTUNE_SETUP.md) | Interactive sign-in, or an app registration with a certificate |
| [Worker Intune certificate](INTUNE_CERTIFICATE_SETUP.md) | The worker's own certificate, so the server publishes with nobody signed in |
| [Teams notifications](TEAMS_NOTIFICATIONS_SETUP.md) | Deployment, version and approval webhooks |
| [Teams approval](TEAMS_APPROVAL_SETUP.md) | Approve and reject from an adaptive card |

## Self-service portal and worker

| Guide | For |
|---|---|
| [Portal quick-start](PORTAL_QUICKSTART.md) | From MSI to a first approved request |
| [Portal guide](PORTAL.md) | Pages Ã— roles, installing, upgrading, configuration |
| [Portal HTTPS](PORTAL_HTTPS.md) | Certificates and the check/bind script |
| [Portal API](PORTAL_API.md) | `/api/v1` for ServiceNow and scripts |
| [Requester notifications](REQUESTER_NOTIFICATIONS.md) | Email and Teams-flow notices to requesters |
| [Test install](TEST_INSTALL.md) | Optional install/uninstall check on a test VM |
| [Worker troubleshooting](WORKER_TROUBLESHOOTING.md) | When a job fails under LocalSystem |

## Security

- [SECURITY.md](../SECURITY.md): trust model, what is protected and how, and reporting a vulnerability
- [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md): bundled components and their licences

## For contributors

- [Platform architecture](PLATFORM_ARCHITECTURE.md): how the app, Core, portal, worker and CLI fit together
