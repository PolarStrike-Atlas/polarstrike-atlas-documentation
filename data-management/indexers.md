---
description: "Enroll an Atlas Indexer, read its status and health, assign Indexes and policies, and drain, maintain, rotate or decommission it."
tags: [Indexers, Infrastructure, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage Indexers

An Indexer is the runtime that stores Atlas Indexes, applies ingest pipelines and answers searches. Each Indexer belongs to one product permanently; an Atlas Indexer holds Atlas Indexes. Indexers authenticate to the Control Plane with an mTLS identity issued at enrollment and read their configuration from an Indexer Policy.

Atlas provides the Indexers workspace under **Infrastructure**, **Indexers** (`/infrastructure/indexers`). It has five tabs: **Indexers**, **Indexer Policies**, **Indexer Groups**, **Install Tokens** and **Uninstall Tokens**. An Indexer's detail page opens at `/atlas/infrastructure/indexers/<id>`.

## Before you begin

- `indexers:read` to list and inspect Indexers. Each action below needs its own permission; see the table at the end and [Permissions](../reference/permissions.md).
- A host for the Indexer that meets the platform requirements. See the [platform documentation](/docs/platform/README.md).
- Network reach from the Indexer host to the Control Plane.

## Add an Indexer

Enrollment is real: the Indexer record exists only after the runtime connects with its one-time token.

1. On the **Indexers** tab, select **Add Indexer** and choose the owning product, Atlas. The **Add Atlas Indexer** sheet opens and creates a one-time enrollment token.
2. Choose the **Operating system**, the **Installer format** and the **Indexer version** from the release catalog.
3. Copy the join command, or for the Windows MSI open the installer and complete its enrollment page on the target host.
4. Run the command on the host. The sheet shows **Waiting for Indexer to connect…** and polls the Control Plane.
5. When the sheet confirms that the Indexer connected, it is registered as an Atlas Indexer and listed on the **Indexers** tab.

The token is shown once and cleared when the sheet closes. To enroll another Indexer, open a new sheet for a new token. **Install Tokens** lists outstanding enrollment tokens.

<figure><picture><source srcset="../.gitbook/assets/atlas-indexers-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-indexers.png" alt="The Indexers tab listing two Atlas Indexers with their status"></picture><figcaption><p>The Indexers tab under Infrastructure.</p></figcaption></figure>

## Indexer status

| Status | Meaning |
| --- | --- |
| Online | Heartbeats arrive on time and the Indexer reports healthy. |
| Starting | The Indexer is starting and has not reported full health. |
| Degraded | The Indexer reports a problem, for example partial health or inputs that are not running. |
| Draining | Ingestion is drained; searches still run. |
| Offline | Heartbeats stopped. |
| Unknown | No current observation. |
| Unenrolled, Disabled | The Indexer is not accepting work. |
| Revoked | Its identity is revoked; it can no longer authenticate. |
| Decommissioned | It was removed from service after revocation. |

An Indexer whose product is not recorded shows **Needs classification**. Select **Assign product** to record it.

## Read an Indexer

Open an Indexer to see its sections:

| Section | Shows |
| --- | --- |
| **Overview** | Live KPIs, vitals and lifecycle actions. |
| **Indexes** | Indexes synced to this Indexer and their placement (**Placed on this Indexer**, **Not placed**). |
| **Network** | **Hostname**, **Primary IP**, all IP and MAC addresses from the heartbeat. |
| **Identity** | **Indexer ID**, **Cert fingerprint**, **Cert serial**, **Cert expires**, **Enrolled**. |
| **Security events** | Enrollment, identity rotation and revocation events. Select **Full timeline in Discover**. |
| **Configuration** | Policy sync state and the policy assignment. |
| **Monitoring** | **Version**, **Streams**, **Ingest / sec**, **Query / sec**, **Last heartbeat**, storage and security posture, replication, and **Configured inputs** with any **Inputs not running**. |

## Assign an Index or a policy

- On **Indexes**, choose an Index under **Select an Index** to route its data to this Indexer.
- On **Configuration**, under **Policy assignment**, choose a published Indexer Policy, or **Inherit from groups and tenant defaults**. Save the draft. The Indexer adopts the policy on its next sync.

## Drain and resume ingestion

Use a drain before maintenance. Searches keep working.

1. Under **Ingestion controls**, select **Drain ingestion**, then **Request drain**.
2. Read the receipt under **Retained ingestion operations**: **Requested**, **Dispatched**, **Completed**.
3. To reopen ingestion, select **Resume ingestion**, then **Request resume**. The Indexer verifies that the drain still owns its ingestion gate before it reopens.

An Indexer that has not reported support for durable drain and resume shows that instead of the controls.

## Run maintenance

Under **Indexer maintenance**:

- **Request integrity audit** checks the chain of custody of stored segments.
- Under **Frozen archives**, load the archive inventory, choose an archived partition and select **Request restore** to bring frozen data back for search.

Each request is retained under **Retained operation history** with its receipt. An operator review of a result needs `indexers:maintenance:reconcile`.

## Rotate keys and identity

- **Rotate storage key** publishes a new at-rest data key while keeping earlier keys for existing data. Control Plane publication and Indexer adoption are recorded separately.
- **Revoke identity** revokes the Indexer's certificates and bound service key. New authenticated requests from it are rejected. Already dispatched work and stored data remain. To replace it, enroll a new Indexer.

## Decommission an Indexer

1. Revoke the Indexer's identity.
2. Select **Decommission**. It needs current management access, a revoked identity and a reviewed configuration.

When the Indexer Policy sets **Require an uninstall token to remove assigned Indexers**, removing the software from the host needs a token from **Uninstall Tokens**.

{% hint style="warning" %}
Revoking or decommissioning the only Indexer that holds an Index stops search on that Index. Place the Index on another Indexer first; see [Manage Indexes](indexes.md).
{% endhint %}

## Manage Indexer Policies

An Indexer Policy is the configuration Indexers run. Saving creates a draft; publishing the saved revision changes running configuration.

1. On **Indexer Policies**, select **Create indexer policy**.
2. Fill in the sections: **Information**, **Storage** (segment format, WAL, sync, **Retention (days)**), **Lifecycle Tiers** (warm, cold, frozen, rollups), **Security & Schema** (mTLS, mappings, field and document security), **Query & Ingest** (admission, **Per-tenant quota (MB, 0=off)**, **Per-tenant rate (eps, 0=off)**, query governor, jobs, search macros, audit) and **Operations** (replication, monitoring, secrets).
3. Save, then publish the revision. Use **Staged rollouts** to publish to Indexers in stages, and **Revision history** and **Change history** to review changes.

If someone saved the policy after you opened it, the save is refused with **policy changed since review; reload it before trying again**. Select **Discard changes** to load the newer revision.

## Manage Indexer Groups

Every Indexer joins the default group at enrollment. A group targets which policy applies where.

1. On **Indexer Groups**, select **Create group**.
2. Enter a **Name** (for example `cold-tier-indexers`), a **Description**, a **Priority** (higher wins when an Indexer is in several groups) and the **Default Indexer Policy**.
3. Open the group and use **Members** to **Add an indexer** or **Remove** one.

## Permissions

| Action | Permission |
| --- | --- |
| List and inspect Indexers, tokens, groups, policies | `indexers:read`, `indexer_groups:read`, `indexer_policies:read` |
| Issue an enrollment or uninstall token | `indexers:enroll` (the Console also checks `indexers:manage`) |
| Assign an Index, assign a policy, set overrides | `indexers:configure` |
| Drain, resume, cancel admission | `indexers:drain` |
| Restore frozen data | `indexers:restore` |
| Request an integrity audit | `indexers:verify` |
| Review a maintenance result | `indexers:maintenance:reconcile` |
| Revoke or rotate identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Rename, decommission, other changes | `indexers:manage` |
| Create, edit, delete a policy | `indexer_policies:manage` |
| Publish, roll out, activate a policy | `indexer_policies:activate` |
| Assign a policy | `indexer_policies:assign` |
| Create, edit, delete a group | `indexer_groups:manage` |

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `INDEXER_ENROLLMENT_IN_PROGRESS` | Another enrollment with this token is running. | Wait for it to finish. |
| `INDEXER_ENROLLMENT_FAILED` | The runtime could not complete enrollment. | Open a new **Add Indexer** sheet and run the new command. |
| `INDEXER_REVOKED` | The Indexer's identity is revoked. | Enroll a replacement Indexer. |
| `INDEXER_IDENTITY_RECOVERY_REQUIRED` | The identity expired or must be recovered. | Follow the recovery panel on the Indexer's **Identity** section. |
| `INDEXER_RENEWAL_IN_PROGRESS` | A certificate renewal is already running. | Wait for it to complete. |
| `INDEXER_PLACEMENT_POLICY_CHANGED` | Placement changed during the operation. | Review placement again. |
| `INDEXER_STORAGE_KEY_CUSTODY_UNAVAILABLE` | The key custody service did not answer. | Retry the rotation later. |
| **Waiting for Indexer to connect…** does not finish | The host cannot reach the Control Plane, or the command was not run. | Check network reach from the host and run the command again within the token's validity. |

## Next steps

- [Manage Indexes](indexes.md)
- [Set the storage policy](storage-policy.md)
- [Cost and capacity](cost-and-capacity.md)
- [Platform documentation](/docs/platform/README.md)
