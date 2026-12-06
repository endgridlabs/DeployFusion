# DeployFusion Platform Architecture

Working specification for the evolution of DeployFusion from an application packaging
tool into an enterprise application lifecycle and deployment platform.

**Status:** Phase 0 complete; Phase 1 queue + worker in place; a Phase 3 portal slice exists ahead of order
**Baseline:** v1.0.1, working tree 2026-09-20, 310 tests passing

### What is actually built

| | State |
|---|---|
| `DeployFusion.Core` extracted (34 files, `net10.0`) | **Done** — commit `e0fabd1` |
| Test project references Core instead of linking sources | **Done** |
| `DeployFusion.Portal` — catalog, request, review, decide | **Done, runnable** — commit `10418d0` |
| Injectable secret provider (Finding 02) | **Done** — `ISecretProtector`, DPAPI is now one implementation |
| Roles → discrete permissions (Rule 02) | **Done** — `Permission` flags; `Requester` and `Approver` roles added |
| Headless CLI | **Done** — `DeployFusion.Cli`, drives the engine with no UI |
| Job queue + worker | **Done** — `IJobQueue`, atomic claim, heartbeat, stall recovery; `DeployFusion.Worker` |
| Web API (separate from the portal) | **Not started** — the portal still talks to the queue directly |
| Packaging/deploying an approved request | **Partly** — approval enqueues a job and a worker claims it; the SCCM/Intune executor is stubbed pending a Windows packaging host |

The portal was built ahead of its place in the order at the request of the product owner,
to make the request→approve flow tangible. It stands on Core but not on the API or worker,
so it stores requests directly in its own SQLite database and its identity is a development
stand-in. Both are deliberate, temporary, and marked as such in code.
**Supersedes:** `internal/DeployFusion_Platform_Architecture_Recommendation.docx` (the original
product-direction draft; this file is the reviewable version and should be treated as
canonical once the `.docx` is retired)

---

## 1. Grounding findings

These are measured from the source tree, not estimated. They are the reason the phasing
below looks the way it does.

### 1.1 The automation engine is already portable

No automation class references WPF. Every file that imports `System.Windows` is a window,
a dialog, a value converter, or `ThemeManager`.

| | Lines |
|---|---|
| Engine code, WPF-free | **15,604** |
| Genuinely UI-coupled | 12,812 |

What this buys: extracting the engine into a class library is a project-file move with the
existing test suite behind it, not a refactor. The 310 tests already exercise this code
through individually linked source files, without the WPF project ever being built.

Components that lift unchanged:

| Component | Lines | Note |
|---|---|---|
| `SCCMAutomation.cs` | 2,804 | Pins the worker to Windows (see 1.3) |
| `IntuneAutomation.cs` + `.Management` | 1,747 | |
| `PSADTBuilder.cs` | 1,249 | |
| `AuditDatabase.cs` + `SqlServerAuditRepository.cs` | 975 | Already the Enterprise backbone |
| `SupersedenceManager.cs` | 700 | |
| `BulkPackagingManager.cs` | 696 | Closest thing to a job runner today |
| `WingetService.cs` | 567 | |
| `IntunePayloadBuilder.cs`, `InstallArgsResolver.cs` | 250 | Already pure functions |

### 1.2 Secret storage cannot cross machines — hard blocker

Configuration lives at `C:\ProgramData\EndGrid\DeployFusion\appsettings_v2.json`, with
secrets encrypted through DPAPI at either `LocalMachine` or `CurrentUser` scope
(`ConfigManager.cs`).

Both scopes are dead ends for a multi-node topology:

- `LocalMachine` keys are per-machine — the web server cannot decrypt what the automation
  server wrote.
- `CurrentUser` binds to an interactive profile that a service account may never load.

The replacement store must hold the Entra client secret or certificate, the SQL connection
string, and the Teams flow URL, readable by every node that runs jobs. This is small,
well-understood work, but it is **upstream of the worker existing at all** and cannot be
stubbed or deferred.

> Project guardrail: DPAPI scope must never be widened silently. The desktop app keeps
> DPAPI as its local implementation; the change is to make the store injectable, not to
> broaden the existing one.

### 1.3 The SCCM SDK pins the worker to Windows

`SCCMAutomation.cs` loads the Configuration Manager Admin Console DLLs in-process. The
automation worker must therefore run on Windows with the Admin Console installed, and
cannot be containerised on Linux.

Migrating to the ConfigMgr Admin Service REST API removes that pin, but rewriting a
2,804-line driver is **an independent track, not a step inside this plan**. Keep the SDK in
the worker for the initial phases.

---

## 2. Decisions taken

### 2.1 The desktop application survives

It remains, with its role narrowing from *the product* to *the advanced administration and
engineering client*.

| Surface | Owns |
|---|---|
| **Web portal** | End-user requests, catalog browsing, approvals, deployment status, common administration |
| **Desktop client** | Advanced packaging, troubleshooting, manual SCCM/Intune operations, package testing, detailed logs, emergency deployments |
| **Shared backend** | All business logic, used by both clients |

The 12,812 lines of UI are **not** rewritten up front. The API and worker layer come first;
functionality migrates to the portal incrementally.

### 2.2 Standalone mode remains, as a deliberate edition

| Capability | Standalone | Enterprise |
|---|---|---|
| Desktop application | Yes | Yes |
| Central database | Optional / local | Yes |
| Web portal | No | Yes |
| End-user self-service | No | Yes |
| Approval workflow | Basic / manual | Yes |
| Central catalog | No | Yes |
| Automated workers | Local | Centralised |
| Multi-admin audit | Limited | Yes |

**Hold this line.** Standalone getting no catalog, portal, or self-service is what keeps
every new entity — catalog, requests, policies, jobs, scan results — from needing a second
SQLite implementation alongside the SQL Server one, the way `IAuditRepository` already
carries two.

Consequence to plan for: Standalone's "local workers" means the worker must abstract over
its queue (in-process vs. distributed) from the first commit, or the edition breaks later.

### 2.3 Defender is a signal; the platform owns the verdict

Microsoft Defender is the initial scanning engine, behind a **pluggable** scanner interface
so the platform is never coupled to one product.

A Security Decision Engine evaluates the signals and returns one of three outcomes:

| Outcome | Meaning |
|---|---|
| `PASS` | Security checks satisfy organisational policy |
| `REVIEW` | Not automatically trusted; requires an administrator or security decision |
| `BLOCK` | Malware or policy violation; the package cannot progress |

Signals considered: Defender result, digital signature and certificate validity, publisher
identity, SHA-256 hash, installer type and file characteristics, whether the installer
changed since the last approved version, and whether a valid scan exists at all.

Any override requires an authenticated administrator, a reason, a timestamp, and the
affected file hash and application version, recorded in the audit trail.

Existing primitives to lift rather than rebuild: SHA-256 verification in
`BulkPackagingManager.cs`, and Authenticode signer extraction already implemented as
`VerifySignature` in `IntuneAutomation.cs`.

### 2.4 The catalog is curated, not reflected

WinGet is a discovery source. The organisation's catalog is a controlled inventory.

1. Discover an application and version from WinGet or another approved source.
2. An administrator reviews and promotes it into the company catalog.
3. The administrator sets version, publisher, category, target users or groups, approval
   requirement, security policy, and deployment policy.
4. End users see only what is approved for them.

### 2.5 Application Policy becomes a first-class object

A policy entity connects catalog, security, approval and deployment, so business rules live
in data rather than accumulating in two separate UIs:

- Application and approved versions
- Source and download rules
- Security policy
- Approval policy
- Deployment target and target groups
- Update policy
- Detection and validation rules

**Policies must be versioned, and the policy version pinned to each approval record.** If a
policy changes after an application was approved under the previous one, an unpinned audit
trail can no longer reconstruct which rule the approval was granted under.

---

## 3. Two rules that close the transition risk

These govern the migration window, where the desktop app and the new services coexist.

### 3.1 The API owns writes from the day it exists

Enterprise mode already puts six tables in SQL Server — `AuditLog`, `WingetMappings`,
`AppComponents`, `GlobalSettings`, `UserRoles`, `TeamsApprovalResponses`. Without a rule,
the desktop app and the API become two independent writers against one schema for the whole
migration.

The existing status vocabulary — `PENDING`, `APPROVED`, `APPROVED_REMOTE`, `REJECTED`,
`STALLED`, `FAILED` — was designed for peer desktop instances polling each other, not for a
service that owns a queue.

**Rule:** from the moment the API exists, it is authoritative for all writes. The desktop
app reads and writes through it, even while its own UI stays exactly where it is. This is
compatible with the no-big-bang principle and closes the split-brain window entirely.

### 3.2 Roles become permissions before approval chains are built

Today roles are an ordered ladder, and permissions are numeric comparisons
(`UserRoleService.cs`):

```csharp
public enum UserRole { ReadOnly = 0, Operator = 1, Admin = 2 }

public static bool CanDeploy => _currentRole >= UserRole.Operator;
public static bool CanApprove => _currentRole == UserRole.Admin;
```

A configurable chain such as *Manager approval → IT approval* does not fit that shape. A
Manager approves but does not deploy — orthogonal to Operator, neither above nor below it.
And there is no requester identity at all: the lowest rung, `ReadOnly`, is still an
administrator who happens to be read-only. The portal's entire user population sits outside
this enum.

**The ladder must become discrete permissions or claims before configurable approval chains
are implementable.** It is 95 lines today and cheap to change; it becomes expensive once two
clients depend on it.

The fail-closed behaviour is non-negotiable and must survive the change: if the role store
is unreachable, resolve to the least privilege, never to Admin.

---

## 4. Target architecture

| Component | Responsibility | Status |
|---|---|---|
| **Portal** | End-user catalog, requests, approvals, deployment status, admin workflows | New |
| **API** | Authentication, RBAC, catalog, policies, requests, approvals, audit | New |
| **Worker** | Downloads, packaging, security scanning, SCCM/Intune operations, long-running jobs | Engine exists; host is new |
| **Database** | Applications, versions, requests, approvals, policies, scan results, jobs, audit | Partly exists |
| **Desktop** | Advanced administration, packaging, troubleshooting, engineering operations | Exists |

```
End-user browser
   │  HTTPS
   ▼
Portal  ──────────────┐
                      ▼
              API  (authoritative)
                      │
                      ▼
                 Job queue
                      │
                      ▼
      Worker (Windows + Admin Console)
                      │
    ┌─────────────────┼─────────────────┐
    ▼                 ▼                 ▼
  SCCM SDK      Microsoft Graph       WinGet
```

The web tier never talks to SCCM directly. The SCCM server is not the application server.

Phase 1 may host the portal on IIS on the SCCM server if no dedicated host exists, provided
the Web / API / Worker separation is preserved in code so the move costs a deployment change
rather than a redesign.

---

## 5. Implementation phasing

The ordering principle is **inside out, not front to back**. The portal is the most visible
component and the one that depends on everything else; building it first carries maximum
risk for longest.

### Phase 0 — Extract the engine
*Ships: a headless CLI. No portal.*

- Move the 15,604 WPF-free lines into a class library the desktop app references. No
  behaviour change; the existing suite is the safety net.
- Replace `ConfigManager`'s DPAPI store with an injectable secret provider. DPAPI remains
  the desktop implementation (see 1.2).
- Convert the role ladder to discrete permissions (see 3.2).
- Ship the headless CLI on the extracted library, closing an existing gap immediately.

Phase 0 proves the seam is real before anyone commits to a web tier, and delivers value even
if later phases slip.

> This phase was absent from the original draft, whose Phase 1 introduced the worker while
> Phase 2 moved business logic out of the desktop app. The worker *is* that logic — without
> extraction first it has nothing to run, or it must reference the WPF project.

### Phase 1 — API, queue and worker
*Ships: automation without a desktop.*

- Web API, job queue, Windows worker service.
- Entra authentication; RBAC extended to non-operator identities.
- Apply the write-ownership rule from 3.1 — the desktop app becomes a client.
- Catalog, request, policy and approval-chain tables added to the existing schema.
- Keep the SCCM SDK in the worker; defer Admin Service (see 1.3).

### Phase 2 — Migrate UI-resident logic
*Ships: a thinner desktop client.*

Move logic still living in the `MainWindow` partials down into the shared backend. This is
the genuinely incremental phase.

### Phase 3 — Portal and catalog
*Ships: end-user self-service.*

Catalog browse, search, version choice, request submission, status and history, against an
API that already works. Configurable approval chains land here, on the permission model from
Phase 0.

### Phase 4 — Upload, scanning and validation
*Ships: untrusted-input handling.*

Deliberately last — the only phase that accepts binaries from users.

- Generalise the existing hash and Authenticode checks into an upload gate.
- Security Decision Engine (2.3) with auditable overrides.
- Sandbox test-install, which also closes the long-standing gap that **no generated package
  is ever test-installed before it ships**.
- Isolated packaging host, never the production SCCM infrastructure.

### Phase 5 — Lifecycle automation
*Ships: the full loop.*

Automated version detection, packaging, ring promotion, monitoring and reporting. Much of
this already exists — version monitoring, supersedence chains, deploy rings with promotion,
orphaned-group sweep — and mostly needs orchestrating rather than building.

---

## 6. Still open

| Question | Why it matters |
|---|---|
| **Edition enforcement** | Standalone vs Enterprise becomes a real product boundary, not a settings toggle. Something must enforce it. |
| **Requester identity model** | Whether portal users are Entra identities resolved per request, or provisioned into `UserRoles`. Affects the Phase 0 permission work. |
| **Admin Service migration** | Independent track. Worth scheduling only once the worker is stable. |
| **Queue technology** | Must satisfy both the centralised Enterprise worker and Standalone's in-process mode (2.2). |

---

## 7. Product direction

From **application packaging and installation tool** to **enterprise application lifecycle
and deployment platform**:

```
Discover → Request → Approve → Security Validate → Package
   → Test → Deploy → Monitor → Update → Retire
```

The architectural principle: keep the existing desktop investment while moving core business
capability into a shared backend, so Desktop and Web become two clients of one platform
rather than two independent products.
