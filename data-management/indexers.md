---
description: "Add an Atlas Indexer with a one-time join command, read its health and the Indexes it holds, set its ingest limits in an Indexer Policy, and drain, maintain, revoke or decommission it."
tags: [Indexers, Infrastructure, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-15"
---

# Manage Indexers

An Indexer stores Atlas Indexes, applies ingest pipelines and answers searches. Each Indexer belongs to one product and one tenant for good, so an Atlas Indexer holds the Atlas Indexes of its tenant. Indexers prove who they are to the Control Plane with a certificate issued when they join, and run the configuration of an Indexer Policy.

| You want to | Read |
| --- | --- |
| See every Indexer and whether it is online | [Find an Indexer](#find-an-indexer) |
| Add an Indexer | [Add an Indexer](#add-an-indexer) |
| See what one Indexer holds and how it runs | [Open an Indexer](#open-an-indexer) |
| Limit how much an Indexer accepts | [Set ingest limits](#set-ingest-limits) |
| Pause ingest for maintenance | [Drain and resume ingestion](#drain-and-resume-ingestion) |
| Take an Indexer out of service | [Decommission an Indexer](#decommission-an-indexer) |

## Before you begin

- Your role holds `indexers:read` to look. Each action needs its own permission; see [Who can do what](#who-can-do-what).
- To add an Indexer: a host that can reach the Control Plane, and an Indexer package published under **System**, **Software**.
- To decide where Indexers run and how many copies to keep, see [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md).

## Find an Indexer

Open **Indexers** under **Infrastructure**. The page has five tabs: **Indexers**, **Indexer Policies**, **Indexer Groups**, **Install Tokens** and **Uninstall Tokens**. Type part of a name, address, status or version in **Search indexers**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexers.webp" alt="The Indexers tab under Infrastructure: the Product and Status filters, Decommissioned records, the Add Indexer button and two Indexers with their name, address, status, version, storage, Indexes and rates"></picture><figcaption><p>The Indexers tab lists every Indexer, the product it belongs to and whether it is online.</p></figcaption></figure>

1. **Product**: show only the Indexers of one product.
2. **Status**: show only Indexers in some states.
3. **Decommissioned records**: list the Indexers whose decommission was confirmed. **Active inventory** returns to the live list.
4. **Add Indexer**: add one. With more than one product it asks **Which product will own it?**; with only Atlas it reads **Add Atlas Indexer**. See [Add an Indexer](#add-an-indexer).
5. **Name**: select an Indexer to open its page. An Indexer without a product shows **Assign product** among its row actions instead; assign one before you open it.
6. **Status**: the state the Control Plane last observed.

| Status | Meaning |
| --- | --- |
| **Online** | Heartbeats arrive on time. |
| **Starting** | The Indexer is starting and has not reported full health. |
| **Degraded** | The Indexer reports a problem, for example inputs that are not running. |
| **Draining** | Ingestion is drained. Searches still run. |
| **Offline** | Heartbeats stopped. |
| **Unknown** | No current observation. |
| **Unenrolled**, **Disabled** | The Indexer does not accept work. |
| **Revoked** | Its identity is revoked, so it can no longer sign in. |
| **Decommissioned** | It was removed from service after its identity was revoked. |

The row actions are **Open**, **Ingestion controls**, **Rotate storage key** and **Decommission**. Select rows to decommission or update several Indexers at once.

## Add an Indexer

The Indexer record is created only when the runtime connects with its one-time token.

1. On the **Indexers** tab, select **Add Atlas Indexer**, or **Add Indexer** and then **Atlas Indexer**. The sheet opens and creates a one-time enrollment token.
2. Choose the package as below and run the command on the host.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-add.webp" alt="The Add Atlas Indexer sheet: the operating system, package and version of the Indexer package and the join command with its one-time token"></picture><figcaption><p>The sheet creates a one-time token and builds the join command for the package you choose.</p></figcaption></figure>

1. **Operating system**: **Linux** or **Windows**. A system with no published package reads **(not published)**.
2. **Package**: the format to install, for example **DEB package** or **MSI installer**.
3. **Version**: the published version and architecture.
4. **Run in a root shell**: the join command, with the token in it. For the MSI installer, open it on the host and enter the details its enrollment page asks for.

Keep the sheet open while the command runs on the host.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-waiting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-waiting.webp" alt="The Add Atlas Indexer sheet scrolled to the join command: Copy command, the sheet waiting for the Indexer to connect and the Cancel button"></picture><figcaption><p>Run the join command on the host. The Indexer is added only when it connects with this token.</p></figcaption></figure>

1. **Copy command**: copies the join command. Run it on the host as root, or in PowerShell as Administrator on Windows.
2. **Waiting for Indexer to connect…**: the sheet polls the Control Plane. When the Indexer connects it shows **Indexer connected!** and the Indexer appears on the **Indexers** tab.
3. **Cancel**: closes the sheet. A token no Indexer has used stops working.

The token is shown once and cleared when the sheet closes; closing the sheet before the Indexer connects invalidates an unused token. To add another Indexer, open the sheet again for a new token. **Install Tokens** lists the enrollment tokens still outstanding.

## Open an Indexer

Select an Indexer on the **Indexers** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-page.webp" alt="The page of the Atlas Indexer polarstrike-indexer-01: Actions, its health, ingest and query rates, storage and heartbeat, the section list and the Indexes placed on it"></picture><figcaption><p>An Indexer's page shows its health, the Indexes it holds, its policy and its identity.</p></figcaption></figure>

1. **Actions**: **Rename**, **Update…**, **Ingestion controls**, **Rotate storage key**, **View audit in Discover** and **Decommission**.
2. **Health**: **Healthy**, or **Degraded** when processor or memory use reaches 75%, with the current use below it. **Ingest**, **Query rate**, **Storage**, **Indexes** and **Heartbeat** follow.
3. **Product indexes**: every Atlas Index, and which are placed on this Indexer.
4. **Policy**: the Indexer Policy it runs and whether it has applied it, its host overrides and its ingestion controls.
5. **Indexes**: the Indexes placed on this Indexer, with their **Status**, **Published events**, **Published size** and **Last event**. To place another Index here, choose it under **Assign an Atlas index to this Indexer** and select **Assign**.

| Section | What it shows |
| --- | --- |
| **Indexes** | The Indexes placed here. |
| **Product indexes** | Every Index of its product, and which are placed here. |
| **Policy** | The one Indexer Policy it runs, under **Policy assignment**; **Host overrides**, the settings it keeps over its policy; and **Ingestion controls**. |
| **Network** | **Interfaces** the host reports, and **Where it accepts connections**. |
| **Monitoring** | Live runtime and certificate telemetry, the **Configured inputs** and any **Inputs not running**, and **Indexer maintenance**. |
| **Security** | Enrollment, identity and revocation events. **Full timeline in Discover** opens all of them. |
| **Identity** | **Cert fingerprint**, **Cert serial**, **Cert expires** and **Enrolled**, with **Revoke identity**. |

To change the policy, select **Change policy** in **Policy**, choose a published Indexer Policy or **Inherit from groups and tenant defaults**, and select **Save configuration**. The Indexer adopts it on its next sync.

## Manage Indexer Policies

An Indexer Policy is the configuration Indexers run. Saving creates a draft; publishing the saved revision changes what the Indexers run.

1. On **Indexer Policies**, select a policy to open it, or **Create indexer policy** to add one.
2. Use the section list: **Information**, **Storage**, **Lifecycle Tiers**, **Security & Schema**, **Query & Ingest**, **Operations** and **Change history**.
3. Change values and select **Save draft**. **Discard changes** drops unsaved edits.
4. Select **Publish to indexers**. **Staged rollouts** publishes to Indexers in stages, and **Revision history** shows earlier revisions.

The **Ingest limits and schema** and **Indexes and query workload** sections of [Atlas Settings](settings.md) also write into every active Atlas Indexer Policy.

## Set ingest limits

Ingest limits live in the Indexer Policy, under **Query & Ingest**, **Ingest admission**.

1. On **Indexer Policies**, open the policy.
2. Select **Query & Ingest** and set the fields as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-policy.webp" alt="The Query and Ingest section of an Indexer Policy: the section list, Ingest admission with Max in-flight, Min free disk, the per-tenant quota and rate, and the Publish to indexers and Save draft buttons"></picture><figcaption><p>Ingest limits live in the Indexer Policy, under Query &#x26; Ingest.</p></figcaption></figure>

1. **Query & Ingest**: ingest admission, query concurrency, memory budgets, jobs, search macro limits and query audit.
2. **Ingest admission**: backpressure, the disk floor, tenant quotas and tenant ingest rates.
3. **Max in-flight**: ingest requests one Indexer processes at once, 64 by default. Above it, a batch is turned away and the sender retries. **Min free disk (MB)** follows: below this free disk, 512 MB by default, every batch is refused. `0` turns the guard off.
4. **Per-tenant quota (MiB, 0 = No limit)**: stored data per tenant. Once a tenant's stored data reaches it, its batches are refused. **Per-tenant rate (records/s, 0 = No limit)** follows: records per second per tenant. Bursts of up to two seconds of the rate are absorbed, and one full batch of 10,000 records is always admitted.
5. **Publish to indexers**: send the saved revision to the Indexers.
6. **Save draft**: save your changes as a draft revision.

Collector Nodes keep a refused batch in their delivery spool and retry. What a Node does when its spool fills depends on **When the spool is full** in its Node Policy. See [Add a telemetry input](../data-ingest/collector-inputs.md).

Each Indexer adopts a published quota and rate on its next configuration refresh, without a restart. Setting either back to `0` lifts that limit on the same refresh. During a staged rollout, each Indexer enforces the revision published to it.

Two related limits sit in the same policy:

- **Field limit per Index (0 = No limit)**, under **Storage**: how many fields one Index lists in its field catalog. Later fields are left out of Discover suggestions and field statistics, but stay stored and searchable.
- **Memory budget (bytes, 0 = size from the Indexer's host)**, under **Query & Ingest**: the memory searches may use. With `0`, each Indexer sizes it from its own host when it starts.

## Group Indexers

Every Indexer joins the default group when it is added. A group decides which policy applies to its members.

1. On **Indexer Groups**, select **Create group**.
2. Enter a **Name**, a **Description**, a **Priority** (higher wins when an Indexer is in several groups) and the **Default Indexer Policy**.
3. Open the group and use **Members** to **Add an indexer**.

## Drain and resume ingestion

A drain stops ingest before maintenance. Searches keep working.

1. Open the Indexer and go to **Ingestion controls** in **Policy**, or select it under **Actions**.
2. Select **Request drain**, and **Request drain** again in **Drain ingestion**. Accepted work finishes first; the receipt appears under **Retained ingestion operations**.
3. To reopen ingest, select **Request resume** on the drain's receipt, and **Request resume** again in **Resume ingestion**.

An Indexer that has not reported support for this shows **The indexer has not reported support for durable drain and resume.**

## Maintain an Indexer

Under **Indexer maintenance** in **Monitoring**:

- **Request integrity audit** checks the digests and chain of custody of stored segments. Its receipt reports gaps in evidence apart from mismatches.
- Under **Frozen archives**, select **Load archived partitions**, then **Request restore** on a partition to bring frozen data back for search.

Every request is kept under **Retained operation history** until its result is known.

## Decommission an Indexer

{% hint style="warning" %}
Revoking or decommissioning the only Indexer that holds an Index stops search on that Index. Place the Index on another Indexer first. See [Review placement](indexes.md#review-placement).
{% endhint %}

1. In **Identity**, select **Revoke identity**, type the Indexer name and select **Revoke**. New requests from it are refused; work already sent and stored data remain.
2. Reassign its Index placements and let its commands and policy rollouts finish.
3. Select **Decommission** under **Actions**, type the Indexer name and select **Decommission**.

Decommission keeps the record, its recovery keys and its history. It does not stop the host or erase its data. When the Indexer Policy requires an uninstall token, removing the software from the host needs one from **Uninstall Tokens**.

## Who can do what

| Action | Permission |
| --- | --- |
| See Indexers, tokens, groups and policies | `indexers:read`, `indexer_groups:read`, `indexer_policies:read` |
| Add an Indexer; issue an uninstall token | `indexers:enroll` |
| Assign an Index or a policy; set host overrides | `indexers:configure` |
| Drain and resume | `indexers:drain` |
| Restore frozen data | `indexers:restore` |
| Request an integrity audit | `indexers:verify` |
| Review a maintenance result | `indexers:maintenance:reconcile` |
| Revoke an identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Rename, assign a product, update, decommission | `indexers:manage` |
| Create, edit or delete a policy, including its ingest limits | `indexer_policies:manage` |
| Publish or roll out a policy | `indexer_policies:activate` |
| Create, edit or delete a group | `indexer_groups:manage` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Indexer package is published** in the sheet | No Indexer package is published on this Control Plane. | Publish one under **System**, **Software**, then open the sheet again. |
| **Only this machine reaches this address** | You opened the Console at a loopback address, so the command points at it. | Open the Console at the Control Plane's own address and add the Indexer from there. |
| **Waiting for Indexer to connect…** does not finish | The host cannot reach the Control Plane, or the command was not run. | Check that the host reaches the address the sheet names, and run the command again before the token expires. |
| **Indexer inventory is historical. Current health and availability are unknown; refresh before changing placement or lifecycle state.** | The list could not be refreshed. | Select **Retry**. |
| Senders' batches are refused | Free disk on the Indexer is below **Min free disk (MB)**, or a tenant reached its quota. | Free disk space, add an Indexer or shorten retention. See [Track cost and capacity](cost-and-capacity.md). |
| Senders' batches are turned away and retried | More requests than **Max in-flight** arrive at once, or a tenant is above its rate. | Raise the limit, or add Indexers. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md)
- [Manage Indexes](indexes.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Change Atlas Settings](settings.md)
