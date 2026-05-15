---
refs: []
---
<!-- machine metadata â€” agents only, humans skip this block -->

<!-- CONFLUENCE_TITLE: Access Control: Read-Only Project Access -->

**Status:** Draft |
**Owner:** @Andrey Nikolaev |
**Updated:** 2026-05-04 |
**Target:** hci-storage-7.3-u1 |
**Jira:** [VSTOR-127517](https://virtuozzo.atlassian.net/browse/VSTOR-127517)

---

## Problem

Technical support engineers and partner staff need to access end-customer project environments for troubleshooting.
Virtuozzo Infrastructure currently offers no read-only or view-only permission level for self-service users.
The only option today is to grant full project-member access, which is too broad for support and monitoring use cases.
Without a scoped-down permission, support workflows are either blocked or rely on over-privileged access.

## Scope

**In:**

1. **Read-only project member access** â€”
   Implement changes that would allow to configure project member user to have read-only level access to a project they are assigned to.
   Priority: HIGH

   > **Note:** Administrators can configure an IdP to provision project members with read-only permission.
   > For example, when in ACPC someone logs in to Partner Console with 'Read-only admin' permission, then
   > impersonates end-customer, it should be possible for such user to open embedded VI SSP as a project member with read-only access.
   > See [Adding identity providers](https://docs.virtuozzo.com/virtuozzo_infrastructure_7_3_admins_guide/#adding-identity-providers.html) for the IdP configuration mechanism.

2. **Admin Panel UI for permission management** â€”
   Add ability to control the read-only permission per project member in the Admin Panel.
   Priority: HIGH

3. **`vinfra` CLI for permission management** â€”
   Add CLI commands to set/unset the read-only permission on project members.
   Priority: HIGH

4. **Audit logging for read-only user sessions** â€”
   Log login and logout events for users with read-only permission.
   Priority: MEDIUM

5. **Read-only enforcement in Migrator tab** â€”
   Hide source connection secrets and prevent starting, modifying, or cancelling migrations for read-only users in the self-service Migrator tab.
   Priority: MEDIUM

   > **Note:** The Migrator (see [VSTOR-100722](https://virtuozzo.atlassian.net/browse/VSTOR-100722)) is a self-service tab that lets users connect to source systems (VMware, OpenStack, VHI) and migrate VMs into Cyberframe.
   > Source connections store credentials, which must not be exposed to read-only users.

**Out:**

1. **New roles** â€”
   No new roles are introduced; read-only is a permission within existing roles.

2. **Read-only for Domain Administrators and System Administrators** â€”
   Read-only is scoped to project members only to keep the initial implementation simple.

3. **Granular per-resource permissions** â€”
   No fine-grained ACLs on individual VMs or volumes.
   The permission applies to the user's full scope within their project.

4. **Detailed activity audit** â€”
   Tracking what read-only users viewed beyond login/logout is out of scope.

## Teams Involved

1. **Backend** â€”
   Implement the read-only permission flag in the permission model.
   Expose it via API.
   Add `vinfra` CLI commands.
   Implement audit logging for login/logout.

2. **Frontend** â€”
   Add read-only permission controls to the Admin Panel UI.
   Enforce read-only state in the self-service panel (hide mutating actions).

3. **Compute** â€”
   Ensure compute operations correctly enforce the read-only permission.
   Block create/modify/delete actions for read-only users.

4. **Storage Services** â€”
   Ensure S3 operations in self-service become read-only for users with the read-only permission.

5. **Migrator** â€”
   Ensure the self-service Migrator tab hides source connection secrets and blocks mutating operations (start/modify/cancel migration) for read-only users.

## Observable Success

1. **Partners can use read-only users for support and monitoring:**
   - A support engineer receives a ticket from an end-customer.
     They log in to the customer's project with a read-only user,
     review VM states and network configuration, identify the issue,
     and guide the customer â€” all without being able to accidentally change anything.
   - A monitoring team member notices a discrepancy between SSP and their monitoring dashboard.
     They log in to the project with read-only access,
     confirm the actual resource states, and close the investigation.

2. **Partner adoption** â€”
   At least 10 partners providing public cloud or VPS services repurpose users to read-only access.

**Measurement timeline:** 3 months after GA release

## Five Quality Vectors

**Efficiency**

1. There MUST be no traceable performance difference between read-only requests from a read-write user and a read-only user â€” the permission check should not add observable overhead.

**Reliability**

1. Existing users MUST retain their current access level on upgrade â€” a silent permission change could lock out active users and cause incidents.

**Performance**

1. Permission enforcement MUST NOT require additional network calls beyond what exists today â€” adding round-trips to the auth path would compound latency under load.

**Security**

1. Read-only MUST be enforced at the API level across all entry points (SSP, `vinfra` CLI, compute API) â€” UI-only enforcement is insufficient since users can call the API directly.
2. Read-only users MUST NOT be able to escalate their own permissions â€” the permission can only be changed by an administrator.

**Versatility**

1. The permission MUST work uniformly across all service types available to project members (compute, S3, Migrator) â€” partial coverage would force workarounds.

## Product Analytics

**PA-001: Existing users switched to read-only** â€”
Track how many users had their access type changed to read-only after the feature ships.
Answers: are partners adopting this for users they previously had to grant full access?

**PA-002: Partner adoption** â€”
Track the number of partners that have at least one read-only user in any of their clusters.
Answers: are we on track for the Observable Success target of 10 partners within 3 months of GA?

**PA-003: Read-only users per domain** â€”
Track the number of read-only users per domain and how many distinct projects they are assigned to.
Answers: are partners reusing a single read-only user across projects, or creating a dedicated read-only user per project?

## Acceptance Criteria

### 1. Read-only permission flag

**AC-001: Read-only user cannot perform operations on compute resources**
- **Given** a user with read-only permission assigned to a project
- **When** they attempt to create, modify, or delete any resource (VM, volume, network, etc.)
- **Then** the operation MUST be denied with an appropriate error

**AC-002: Read-only user can view all project resources**
- **Given** a user with read-only permission assigned to a project
- **When** they request to list or view compute resources (for example VMs, volumes, networks) or S3 buckets
- **Then** the response MUST be identical to what a read-write user would see

**AC-003: Read-only enforcement applies to all entry points**
- **Given** a user with read-only permission
- **When** they attempt a mutating operation via SSP, `vinfra` CLI, or compute API
- **Then** the operation MUST be denied regardless of entry point

**AC-004: Read-only applies to project members only**
- **Given** a Domain Administrator or System Administrator
- **When** an attempt is made to apply the read-only permission
- **Then** the operation MUST be rejected â€” read-only is only available for project members

**AC-005: S3 operations are read-only**
- **Given** a read-only user accessing S3 in the self-service panel
- **When** they attempt to create, modify, or delete buckets or objects
- **Then** the operation MUST be denied

**AC-006: Read-only users can be provisioned via IdP**
- **Given** an identity provider configured with a mapping rule that results in read-only access for matching users
- **When** a federated user logs in and matches that rule
- **Then** the user MUST be provisioned with read-only access to the configured project

**AC-007: Existing users are not affected by upgrade**
- **Given** an existing deployment with active users
- **When** the system is upgraded to a version containing the read-only feature
- **Then** the system MUST NOT change any existing user's permission level

### 2. Admin Panel UI for permission management

**AC-008: Administrator can change project member access to read-only**
- **Given** an administrator in the Admin Panel viewing a user's settings
- **When** they switch access type to read-only on a user for a given project
- **Then** the user MUST lose ability to perform mutating operations in that project

**AC-009: Administrator can change project member access to full**
- **Given** an administrator in the Admin Panel viewing a read-only user's settings
- **When** they switch access type to full on a user for a given project
- **Then** the user MUST gain full access to resources in that project

**AC-010: Read-only state is visible in the UI**
- **Given** a user with read-only permission logs in to SSP
- **When** the UI loads
- **Then** mutating controls MUST be hidden
- **And** a clear indication MUST be shown that the user has view-only access

### 3. `vinfra` CLI for permission management

**AC-011: CLI can assign a user to a project with read-only access**
- **Given** an administrator using the `vinfra` CLI
- **When** they assign a user to a project with the read-only permission
- **Then** the user MUST be created with read-only access to that project

**AC-012: CLI can assign a user to a project with full access**
- **Given** an administrator using the `vinfra` CLI
- **When** they assign a user to a project with standard permissions
- **Then** the user MUST be created with full access and the specified permissions

### 4. Audit logging for read-only user sessions

**AC-013: Login events are logged for read-only users**
- **Given** a user with read-only permission
- **When** they log in
- **Then** the event MUST be recorded with timestamp, user ID, and project

**AC-014: Logout events are logged for read-only users**
- **Given** a user with read-only permission
- **When** they log out or their session expires
- **Then** the event MUST be recorded with timestamp, user ID, project, and session duration

### 5. Read-only enforcement in Migrator tab

**AC-015: Read-only user cannot start a migration**
- **Given** a user with read-only permission viewing the Migrator tab
- **When** they attempt to start a migration
- **Then** the operation MUST be denied

**AC-016: Read-only user cannot view source connection secrets**
- **Given** a user with read-only permission viewing a configured source connection in the Migrator tab
- **When** the connection details are loaded
- **Then** password MUST NOT be returned to the client or shown in the UI

**AC-017: Read-only user cannot modify or cancel a migration**
- **Given** a user with read-only permission viewing an existing or in-progress migration
- **When** they attempt to modify configuration or cancel the migration
- **Then** the operation MUST be denied

## Changelog

1. **2026-05-04:** Extended read-only enforcement to the Migrator self-service tab â€” secrets must be hidden and migrations must not be modifiable by read-only users â€” @Andrey Nikolaev