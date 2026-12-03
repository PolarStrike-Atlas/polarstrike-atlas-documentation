---
description: "Enroll an Atlas Indexer, read its status and health, set its ingest limits and query memory in an Indexer Policy, and drain, maintain, rotate or decommission it."
tags: [Indexers, Infrastructure, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Manage Indexers

An Indexer is the runtime that stores Atlas Indexes, applies ingest pipelines and answers searches. Each Indexer belongs to one product permanently; an Atlas Indexer holds Atlas Indexes. Indexers authenticate to the Control Plane with an mTLS identity issued at enrollment and read their configuration from an Indexer Policy.

Atlas provides the Indexers workspace under **Infrastructure**, **Indexers** (`/infrastructure/indexers`). It has five tabs: **Indexers**, **Indexer Policies**, **Indexer Groups**, **Install Tokens** and **Uninstall Tokens**. Ingest limits are set on the **Indexer Policies** tab; the former **Storage policy** page is gone, and its old address opens that tab.

## Before you begin

- `indexers:read` to list and inspect Indexers. Each action below needs its own permission; see the table at the end and [Permissions](../reference/permissions.md).
- A host for the Indexer that meets the platform requirements. See the [platform documentation](/docs/platform/README.md).
- Network reach from the Indexer host to the Control Plane.

## Add an Indexer

Enrollment is real: the Indexer record exists only after the runtime connects with its one-time token.

1. On the **Indexers** tab, select **Add Indexer** and choose the owning product, Atlas. When only Atlas can own Indexers, the button reads **Add Atlas Indexer**. The **Add Atlas Indexer** sheet opens and creates a one-time enrollment token.
2. Choose the **Operating system**, the **Installer format** and the **Indexer version** from the release catalog.
3. Copy the join command, or for the Windows MSI open the installer and complete its enrollment page on the target host.
4. Run the command on the host. The sheet shows **Waiting for Indexer to connect…** and polls the Control Plane.
5. When the sheet confirms that the Indexer connected, it is registered as an Atlas Indexer and listed on the **Indexers** tab.

The token is shown once and cleared when the sheet closes. To enroll another Indexer, open a new sheet for a new token. **Install Tokens** lists outstanding enrollment tokens.

<figure><picture><source srcset="../.gitbook/assets/atlas-indexers-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-indexers.png" alt="The Indexers tab listing two Atlas Indexers with their status"></picture><figcaption><p>The Indexers tab under Infrastructure.</p></figcaption></figure>

## Read the Indexers table

The table lists **Product**, **Name**, **URL**, **Status**, **Version**, **Storage**, **Indexes**, **Ingest**, **Query rate** and **Last heartbeat**. Search with **Search indexers**, and filter by **Product** and **Status**.

- A row whose Indexer has a product is a link: select it to open the Indexer's page at `/infrastructure/indexers/<id>`.
- The row actions are **Open**, **Ingestion controls**, **Rotate storage key** and **Decommission**. An Indexer without a product shows **Assign product** instead of a product name; assign one before you open it.
- Select rows to use **Update…** (a version update) or **Decommission** on several Indexers at once.
- **Decommissioned records** lists Indexers whose decommission was confirmed; **Active inventory** returns to the live list.
- The pager shows **Rows per page** (10, 25, 50 or 100), the range shown, **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**. A disabled pager control names the reason in its tooltip.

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

When the inventory cannot be refreshed, the table keeps the last observation and shows **Indexer inventory is historical. Current health and availability are unknown; refresh before changing placement or lifecycle state.** with **Retry**.

## Read an Indexer

The Indexer's page has a section rail, **Indexer sections**:

| Section | Shows |
| --- | --- |
| **Overview** | **Status**, **Version**, live KPIs and the lifecycle actions. |
| **Indexes** | Indexes synced to this Indexer and whether each is **On this Indexer**. Choose an Index under **Select an Index** to route its data here. |
| **Network identity** | **Hostname**, **Primary IP**, **All IP addresses** and **MAC addresses** from the heartbeat. |
| **Identity & certificate** | **Indexer ID**, **Cert fingerprint**, **Cert serial**, **Cert expires** and **Enrolled**. |
| **Security events** | Enrollment, identity rotation and revocation events, with a link to the full timeline in Discover. |
| **Configuration** | Policy sync state and **Policy assignment**. |
| **Monitoring** | **Version**, **Streams** (the number of Indexes it reports), **Ingest / sec**, **Query / sec**, **Last heartbeat**, **Storage posture**, **Security posture**, **Replication observations**, **Configuration authority** and **Configured inputs**, with any **Inputs not running**. |

## Assign an Index or a policy

- On **Indexes**, choose an Index under **Select an Index** to route its data to this Indexer.
- On **Configuration**, under **Policy assignment**, choose a published Indexer Policy, or **Inherit from groups and tenant defaults**. Save the draft. The Indexer adopts the policy on its next sync.

## Drain and resume ingestion

Use a drain before maintenance. Searches keep working.

1. Under **Ingestion controls**, select **Request drain** and confirm **Drain ingestion**.
2. Read the receipt under **Retained ingestion operations**.
3. To reopen ingestion, select **Request resume** and confirm **Resume ingestion**. The Indexer verifies that the drain still owns its ingestion gate before it reopens.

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
2. Select **Decommission** and confirm. It needs current management access, a revoked identity and a reviewed configuration.

When the Indexer Policy sets **Require an uninstall token to remove assigned Indexers**, removing the software from the host needs a token from **Uninstall Tokens**.

{% hint style="warning" %}
Revoking or decommissioning the only Indexer that holds an Index stops search on that Index. Place the Index on another Indexer first; see [Manage Indexes](indexes.md).
{% endhint %}

## Manage Indexer Policies

An Indexer Policy is the configuration Indexers run. Saving creates a draft; publishing the saved revision changes running configuration.

1. On **Indexer Policies**, select **Create indexer policy**, fill in the sheet and save. Select a policy row to open its page.
2. The policy page has the sections **Information**, **Storage** (segment format, WAL, sync, **Retention (days)**), **Lifecycle Tiers** (warm, cold, frozen, rollups), **Security & Schema** (mTLS, mappings, field and document security), **Query & Ingest** (ingest admission, query governor and jobs, search macros, query audit) and **Operations** (replication, monitoring, secrets, usage), plus **Change history**.
3. Change values, then select **Save draft**. **Discard changes** drops unsaved edits.
4. Publish the saved revision. Use **Staged rollouts** to publish to Indexers in stages, and **Revision history** to review earlier revisions.

If someone saved the policy after you opened it, the save is refused and the page shows **The policy changed while you were editing. Your edits are retained. Load the latest revision and review before saving.** Select **Discard changes** to load the newer revision.

Two Atlas Settings domains also write into every active Atlas Indexer Policy: **Ingest limits and schema** and **Indexes and query workload**. Their values reach Indexers when the policy publishes. See [Change Atlas Settings](settings.md).

## Set ingest limits

Ingest limits live in the Indexer Policy, under **Query & Ingest**, **Ingest admission**. There is no separate storage policy.

| Field | Default | What the Indexer does |
| --- | --- | --- |
| **Max in-flight** | 64 | Ingest requests one Indexer processes at once. Above it, a batch is shed with HTTP 429. |
| **Min free disk (MB)** | 512 | Below this free disk, a batch is refused with HTTP 507 regardless of any quota. `0` turns the guard off. |
| **Per-tenant quota (MiB, 0 = No limit)** | 0 | Stored data per tenant, in MiB. `0` means no limit. |
| **Per-tenant rate (records/s, 0 = No limit)** | 0 | Records per second per tenant. `0` means no limit. |

1. Open the policy on **Indexer Policies** and go to **Query & Ingest**.
2. Under **Ingest admission**, set the fields.
3. Select **Save draft**, then publish the revision.

When an Indexer holds a per-tenant quota, its admission control refuses a batch with HTTP 507 once the tenant's stored bytes reach it. When it holds a per-tenant rate, it sheds a batch above the rate with HTTP 429; bursts of up to two seconds of the rate are absorbed, and one full batch of 10,000 records is always admitted. Collector Nodes keep a refused or shed batch in their delivery spool and retry. What a collector Node does when its spool fills depends on **When the spool is full** in the Node Policy. See [Add a telemetry input](../data-ingest/collector-inputs.md).

Every Indexer the policy applies to adopts the published **Per-tenant quota** and **Per-tenant rate** on its next stream configuration refresh, without a restart. Setting either back to `0` lifts that limit on the same refresh. During a staged rollout, each Indexer enforces the values of the revision published to it.

Two related limits sit in the same policy:

- **Field limit / stream (0 = No limit)**, under **Storage**: the number of fields one Index lists in its field catalog. `0` means no limit, which is the Indexer's own default. A limit leaves later fields out of the catalog used for Discover suggestions and field statistics; the data stays stored and searchable. There is no per-source field limit.
- **Memory budget (bytes, 0 = size from the Indexer's host)**, under **Query governor and jobs**: the memory searches may use. With `0`, each Indexer sizes the budget from its own host when it starts: a quarter of physical memory (or the container limit, when lower), at most half of the memory available at start, and at least 256 MiB unless that exceeds half the host's memory. **Interactive reserve** and **Analytical reserve** set to `0` take a share of that budget.

## Manage Indexer Groups

Every Indexer joins the default group at enrollment. A group targets which policy applies where.

1. On **Indexer Groups**, select **Create group**.
2. Enter a **Name** (for example `cold-tier-indexers`), a **Description**, a **Priority** (higher wins when an Indexer is in several groups) and the **Default Indexer Policy**.
3. Open the group and use **Members** to **Add an indexer** or **Remove** one.

## Permissions

| Action | Permission |
| --- | --- |
| List and inspect Indexers, tokens, groups, policies | `indexers:read`, `indexer_groups:read`, `indexer_policies:read` |
| Issue an enrollment or uninstall token | `indexers:enroll` |
| Assign an Index, assign a policy, set overrides | `indexers:configure` |
| Drain, resume, cancel admission | `indexers:drain` |
| Restore frozen data | `indexers:restore` |
| Request an integrity audit | `indexers:verify` |
| Review a maintenance result | `indexers:maintenance:reconcile` |
| Revoke or rotate identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Rename, assign a product, decommission, update | `indexers:manage` |
| Create, edit, delete a policy, including its ingest limits | `indexer_policies:manage` |
| Publish, roll out, activate a policy | `indexer_policies:activate` |
| Assign a policy | `indexer_policies:assign` |
| Create, edit, delete a group | `indexer_groups:manage` |

## Troubleshooting

| Code or message | Cause | What to do |
| --- | --- | --- |
| `INDEXER_ENROLLMENT_IN_PROGRESS` | Another enrollment with this token is running. | Wait for it to finish. |
| `INDEXER_ENROLLMENT_FAILED` | The runtime could not complete enrollment. | Open a new **Add Indexer** sheet and run the new command. |
| `INDEXER_REVOKED` | The Indexer's identity is revoked. | Enroll a replacement Indexer. |
| `INDEXER_IDENTITY_RECOVERY_REQUIRED` | The identity expired or must be recovered. | Follow the recovery panel in the Indexer's **Identity & certificate** section. |
| `INDEXER_RENEWAL_IN_PROGRESS` | A certificate renewal is already running. | Wait for it to complete. |
| `INDEXER_PLACEMENT_POLICY_CHANGED` | Placement changed during the operation. | Review placement again. |
| `INDEXER_STORAGE_KEY_CUSTODY_UNAVAILABLE` | The key custody service did not answer. | Retry the rotation later. |
| Senders receive HTTP 507 | Free disk on the Indexer is below **Min free disk (MB)**. | Free disk space, add an Indexer, or shorten retention. See [Track cost and capacity](cost-and-capacity.md). |
| Senders receive HTTP 429 | More ingest requests than **Max in-flight** arrive at once. | Raise **Max in-flight**, or add Indexers. |
| **Waiting for Indexer to connect…** does not finish | The host cannot reach the Control Plane, or the command was not run. | Check network reach from the host and run the command again within the token's validity. |

## Next steps

- [Manage Indexes](indexes.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Change Atlas Settings](settings.md)
- [Platform documentation](/docs/platform/README.md)
