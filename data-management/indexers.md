---
description: "Add an Atlas Indexer with a one-time join command, read its health and the Indexes it holds, set its ingest limits in an Indexer Policy, and drain, maintain, revoke or decommission it."
tags: [Indexers, Infrastructure, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Manage Indexers

An Indexer stores Atlas Indexes, applies ingest pipelines and answers searches. Each Indexer keeps the records of one technology and one tenant for good, so an Atlas Indexer holds the Atlas Indexes of its tenant. The [System Indexes](indexes.md#system-indexes) belong to the platform and lie on Atlas Indexers, or on Forecast Indexers in a tenant without Atlas. The leading Control Plane looks after all Indexers, so this page works without Atlas too. Indexers prove who they are to the Control Plane with a certificate issued when they join, and run the configuration of an Indexer Policy.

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
- To add an Indexer: a host that can reach the Control Plane on port 8443 and port 8453, and a package of the Atlas Indexer published under **System**, **Software**. What the host needs is in [Before you begin](/docs/platform/before-you-begin.md).
- Port 8444 of that host open for your Nodes and the Control Plane. Setup opens it in the firewall of Windows. On Linux, open it yourself.
- To decide where Indexers run and how many copies to keep, see [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md).

## Find an Indexer

Open **Indexers** under **Infrastructure**. The page has five tabs: **Indexers**, **Indexer Policies**, **Indexer Groups**, **Enrollment Tokens** and **Uninstall Tokens**. Type part of a name, address, status or version in **Search indexers**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexers.webp" alt="The Indexers tab under Infrastructure: the Type and Status filters, Decommissioned records, the Add Indexer button and two Indexers with their name, address, status, version, storage, Indexes and rates"></picture><figcaption><p>The Indexers tab lists every Indexer, its type and whether it is online.</p></figcaption></figure>

1. **Type**: show only **Atlas Indexer** or **Forecast Indexer**.
2. **Status**: show only Indexers in some states.
3. **Decommissioned records**: list the Indexers whose decommission was confirmed. **Active inventory** returns to the live list.
4. **Add Indexer**: add one. When there is more than one kind, it asks **Which Indexer?**; with only Atlas it reads **Add Atlas Indexer**. See [Add an Indexer](#add-an-indexer).
5. **Name**: select an Indexer to open its page.
6. **Status**: the state the Control Plane last observed.

| Status | Meaning |
| --- | --- |
| **Online** | Heartbeats arrive on time. |
| **Starting** | The Indexer is starting and has not reported full health. |
| **Degraded** | The Indexer reports a problem, for example inputs that are not running. |
| **Draining** | Ingestion is drained. Searches still run. |
| **Offline** | Heartbeats stopped. |
| **Needs an update** | Its version does not fit this Control Plane, which turns its reports away. |
| **Unknown** | No current observation. |
| **Unenrolled**, **Disabled** | The Indexer does not accept work. |
| **Revoked** | Its identity is revoked, so it can no longer sign in. |
| **Decommissioned** | It was removed from service after its identity was revoked. |

Select an Indexer to open its page. Tick several to decommission or update them at once.

## Add an Indexer

The Indexer appears in the list only when its host connects with the one-time token.

1. On the **Indexers** tab, select **Add Atlas Indexer**, or **Add Indexer** and then **Atlas Indexer**. The sheet opens and creates a one-time enrollment token.
2. Choose the package as below and run the command on the host.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-add.webp" alt="The Add Atlas Indexer sheet: the operating system, package and version of the Indexer package and the join command with its one-time token"></picture><figcaption><p>The sheet creates a one-time token and builds the join command for the package you choose.</p></figcaption></figure>

1. **Operating system**: **Linux** or **Windows**. A system with no published package reads **(not published)**.
2. **Package**: the format to install, for example **DEB package** or **MSI installer**.
3. **Version**: the published version and architecture.
4. **Run in a root shell**: the join command, with the token in it. For the MSI installer, open it on the host and enter the values that the sheet shows on its page **Connect to the Control Plane**. The file of a private certificate authority is chosen there with a button and not typed. See [Install an MSI](/docs/platform/infrastructure/install-by-hand.md#install-an-msi).

Keep the sheet open while the command runs on the host.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-waiting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-waiting.webp" alt="The Add Atlas Indexer sheet scrolled to the join command: Copy command, the sheet waiting for the Indexer to connect and the Cancel button"></picture><figcaption><p>Run the join command on the host. The Indexer is added only when it connects with this token.</p></figcaption></figure>

1. **Copy command**: copies the join command. Run it on the host as root, or in PowerShell as Administrator on Windows. It downloads the package from the Control Plane, checks it, installs it and joins the host.
2. **Waiting for the Atlas Indexer to connect…**: the sheet asks the Control Plane every few seconds. When the Indexer connects it shows **Atlas Indexer connected** and the Indexer appears on the **Indexers** tab.
3. **Cancel**: closes the sheet. A token no Indexer has used stops working.

Under **Settings of the host**, you can give the Indexer a name, a public address and a data folder, for example on another drive. Fill them in before you copy the command, because they are a part of it. Setup never moves data later. What each one means, and what happens when it is empty, is in [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md#run-the-join-command-and-wait).

The token is shown once and cleared when the sheet closes; closing the sheet before the Indexer connects invalidates an unused token. To add another Indexer, open the sheet again for a new token. **Enrollment Tokens** lists the ones that are still open.

To set another port, or for a host that cannot download from the Control Plane, install the package yourself. See [Install a component by hand](/docs/platform/infrastructure/install-by-hand.md#choose-more-values).

## Open an Indexer

Select an Indexer on the **Indexers** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-page.webp" alt="The page of the Atlas Indexer polarstrike-indexer-01: Actions, its health, ingest and query rates, storage and heartbeat, the section list and the Indexes placed on it"></picture><figcaption><p>An Indexer's page shows its health, the Indexes it holds, its policy and its identity.</p></figcaption></figure>

1. **Actions**: **Rename**, **Update…**, **Commands on the host**, **Ingestion controls**, **Rotate storage key**, **View audit in Discover** and **Decommission**.
2. **Health**: **Healthy**, or **Degraded** when processor or memory use reaches 75%, with the current use below it. **Ingest**, **Query rate**, **Storage** with the used part of its disk and the room left, **Indexes** and **Heartbeat** follow.
3. **All indexes**: every Atlas Index, and which are placed on this Indexer.
4. **Policy**: the Indexer Policy it runs and whether it has applied it, its host overrides and its ingestion controls.
5. **Indexes**: the Indexes placed on this Indexer, with their **Status**, **Published events**, **Published size** and **Last event**. To place another Index here, choose it under **Assign an Atlas index to this Indexer** and select **Assign**.

| Section | What it shows |
| --- | --- |
| **Indexes** | The Indexes placed here. |
| **All indexes** | Every Index of its technology, and which are placed here. |
| **Policy** | The one Indexer Policy it runs, under **Policy assignment**; **Host overrides**, the settings it keeps over its policy; and **Ingestion controls**. |
| **Network** | **Interfaces** the host reports, and **Where it accepts connections**. |
| **Monitoring** | Live runtime and certificate telemetry, **Share of the host**, the **Configured inputs** and any **Inputs not running**, and **Indexer maintenance**. |
| **Security** | Enrollment, identity and revocation events. **Full timeline in Discover** opens all of them. |
| **Identity** | **Cert fingerprint**, **Cert serial**, **Cert expires** and **Enrolled**, with **Revoke identity**. |

An Atlas Indexer and a Forecast Indexer can run on one host. Each plans with an equal part of its processors and memory. **Share of the host** shows how many Indexers the host has and what this one plans with. An Indexer counts them when it starts, so restart the first one after you add the second.

When the Indexer cannot use a folder outside its installation, for example because its drive is missing, **This Indexer cannot use one of its folders.** stands at the top of its page. Below it, each folder has what to do.

**One Index takes no new logs on this Indexer.** stands there when the Indexer cannot run the parser of an Index, for example because the parser needs a newer Indexer. The page names each Index with the reason, and the page of the Index says it too. New logs of that Index wait where they are sent from, and nothing is stored half read.

To change the policy, select **Change policy** in **Policy**, choose a published Indexer Policy or **Inherit from groups and tenant defaults**, and select **Save configuration**. The Indexer adopts it on its next sync.

## Manage Indexer Policies

An Indexer Policy is the configuration Indexers run. Saving creates a draft; publishing the saved revision changes what the Indexers run.

1. On **Indexer Policies**, select a policy to open it, or **Create indexer policy** to add one.
2. Use the section list: **Information**, **Storage**, **Cold tier & Integrity**, **Security & Schema**, **Query & Ingest**, **Operations** and **Change history**.
3. Change values and select **Save draft**. **Discard changes** drops unsaved edits.
4. Select **Publish to indexers**. **Staged rollouts** publishes to Indexers in stages, and **Revision history** shows earlier revisions.

The **Ingest limits and schema** and **Indexes and query workload** sections of [Atlas Settings](settings.md) also write into every active Atlas Indexer Policy.

A policy that an earlier version of the platform saved can hold a setting that this version no longer has. The Indexers still get their settings, and a save of the policy takes the setting out. Publishing a saved draft that still holds it asks you to open the policy and save it again. A setting that you add and that this version does not know is refused by its name. See [A policy from an earlier version](/docs/platform/infrastructure/publish-an-indexer-policy.md#a-policy-from-an-earlier-version).

## Set ingest limits

Ingest limits live in the Indexer Policy, under **Query & Ingest**, **Ingest limits**.

1. On **Indexer Policies**, open the policy.
2. Select **Query & Ingest** and set the fields as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-policy.webp" alt="The Query and Ingest section of an Indexer Policy: the section list, Ingest admission with Max in-flight, Min free disk, the per-tenant quota and rate, and the Publish to indexers and Save draft buttons"></picture><figcaption><p>Ingest limits live in the Indexer Policy, under Query &#x26; Ingest.</p></figcaption></figure>

1. **Query & Ingest**: ingest limits, query concurrency, memory budgets, jobs, search macro limits and query audit.
2. **Ingest limits**: backpressure, the disk floor, tenant quotas and tenant ingest rates.
3. **Max in-flight**: ingest requests one Indexer processes at once, 64 by default. Above it, a batch is turned away and the sender retries. **Min free disk (MB)** follows: the reserve that stays free on the disk with the data, 512 MB by default. The size of the disk less this reserve is the room that **Disk used** counts. At 100% every batch is refused. `0` turns the guard off.
4. **Per-tenant quota (MiB, 0 = No limit)**: stored data per tenant. Once a tenant's stored data reaches it, its batches are refused. **Per-tenant rate (records/s, 0 = No limit)** follows: records per second per tenant. Bursts of up to two seconds of the rate are absorbed, and one full batch of 10,000 records is always admitted.
5. **Publish to indexers**: send the saved revision to the Indexers.
6. **Save draft**: save your changes as a draft revision.

Collector Nodes keep a refused batch on their own disk and send it again. When too many logs wait for this Indexer, the inputs that send to it and can wait stop reading and go on at the same place later. See [When logs wait on the Node](../data-ingest/collector-inputs.md#when-logs-wait-on-the-node).

Each Indexer adopts a published quota and rate on its next configuration refresh, without a restart. Setting either back to `0` lifts that limit on the same refresh. During a staged rollout, each Indexer enforces the revision published to it.

Two related limits sit in the same policy:

- **Field limit per Index (0 = No limit)**, under **Storage**: how many fields one Index lists in its field catalog. Later fields are left out of Discover suggestions and field statistics, but stay stored and searchable.
- **Memory budget (bytes, 0 = size from the Indexer's host)**, under **Query & Ingest**: the memory searches may use. With `0`, each Indexer sizes it from its own share of the host when it starts.

## Group Indexers

Every Indexer joins the default group when it is added, whatever its technology. A group decides which policy applies to its members.

1. On **Indexer Groups**, select **Create group**.
2. Enter a **Name**, a **Description**, a **Priority** (higher wins when an Indexer is in several groups) the **Technology** and the **Default Indexer Policy**. A group for **All technologies** takes every Indexer and only policies for **All technologies**; one for Atlas takes Atlas Indexers. The technology cannot change later.
3. Open the group and use **Members** to **Add an indexer**.

## Drain and resume ingestion

A drain stops ingest before maintenance. Searches keep working.

1. Open the Indexer and go to **Ingestion controls** in **Policy**, or select it under **Actions**.
2. Select **Request drain**, and **Request drain** again in **Drain ingestion**. Accepted work finishes first; the result appears under **Retained ingestion operations**.
3. To reopen ingest, select **Request resume** on the drain's result, and **Request resume** again in **Resume ingestion**.

An Indexer that has not reported support for this shows **The indexer has not reported that it can drain and resume.**

## Maintain an Indexer

Under **Indexer maintenance** in **Monitoring**, **Request integrity audit** checks the digests and the recorded history of stored segments. Its result reports gaps in evidence apart from mismatches.

Every request is kept under **Retained operation history** until its result is known.

Two things are done on the host, with the service stopped:

- Copy the stored data to a safe place, or bring back hours that are missing. See [Copy and restore the data](/docs/platform/reference/commands.md#copy-and-restore-the-data).
- Renew the certificate of an Indexer that was off for so long that it expired. You approve the new one under **Identity renewal** in **Identity**. See [Renew an expired certificate](/docs/platform/reference/commands.md#renew-an-expired-certificate).

## Decommission an Indexer

{% hint style="warning" %}
Revoking or decommissioning the only Indexer that holds an Index stops search on that Index. Place the Index on another Indexer first. See [Review placement](indexes.md#review-placement).
{% endhint %}

1. In **Identity**, select **Revoke identity**, type the Indexer name and select **Revoke**. New requests from it are refused; work already sent and stored data remain.
2. Reassign its Index placements and let its commands and policy rollouts finish. Records that still wait for it go to the Indexers that get the Indexes, and none of them is stored twice.
3. Select **Decommission** under **Actions**, type the Indexer name and select **Decommission**.

Decommission keeps the record, its recovery keys and its history. It does not stop the service or erase the data on the host. Remove the software there, and erase the data when nobody needs it any more. See [Remove software from a host](/docs/platform/infrastructure/remove-software.md).

When the Indexer Policy requires an uninstall token, make one under **Indexers**, **Uninstall Tokens**. An Indexer that keeps data under a legal hold is neither removed nor erased. Release the hold first. See [Place a legal hold](indexes.md#place-a-legal-hold).

## Who can do what

| Action | Permission |
| --- | --- |
| See Indexers, tokens, groups and policies | `indexers:read`, `indexer_groups:read`, `indexer_policies:read` |
| Add an Indexer; issue an uninstall token | `indexers:enroll` |
| Assign an Index or a policy; set host overrides | `indexers:configure` |
| Drain and resume | `indexers:drain` |
| Request an integrity audit | `indexers:verify` |
| Review a maintenance result | `indexers:maintenance:reconcile` |
| Revoke an identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Rename, update, decommission | `indexers:manage` |
| Create, edit or delete a policy, including its ingest limits | `indexer_policies:manage` |
| Publish or roll out a policy | `indexer_policies:activate` |
| Create, edit or delete a group | `indexer_groups:manage` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Atlas Indexer package is published** in the sheet | This Control Plane has no package of the Atlas Indexer. | Publish it under **System**, **Software**, then open the sheet again. See [Publish installer artifacts](/docs/platform/infrastructure/publish-installers.md). |
| **Only this machine reaches this address** | You opened the Console at a loopback address, so the command points at it. | Open the Console at the Control Plane's own address and add the Indexer from there. |
| **Nothing stores the Telemetry of your Nodes.** | No Indexer keeps the System Indexes yet. | Do what the sentence says: add the Indexer it names, or a license for a technology that has Indexers. The Nodes send what is still in their buffers. |
| **Waiting for the Atlas Indexer to connect…** does not finish | The host cannot reach the Control Plane, or the command was not run. | Read the last sentence of the command on the host, and run it again before the token expires. See [Troubleshoot enrollment](/docs/platform/troubleshooting/troubleshoot-enrollment.md). |
| The command says that another Indexer already has this name | The name of the host, or the one you entered, is taken. | Enter another name under **Settings of the host** and run the new command. When it was this host before, revoke the old Indexer first. The token still works. |
| The command says that the address can be reached only from its own computer | The host has no name that others know. | Enter its name or address as the public address under **Settings of the host** and run the new command. The token still works. |
| The Indexer is online, but Nodes cannot send to it | Port 8444 is closed on its host or on the way. | Open it for your Nodes and the Control Plane. |
| An Indexer reads **Offline** | Its service stopped, or it cannot reach the Control Plane on port 8453. | Select **Commands on the host** under **Actions** for its status, a restart and its log. |
| The log of an Indexer says that the Control Plane refused a request, or has the record `INDEXER-2013`, **The kept list of Control Planes cannot be read** | The Control Plane did not accept what the Indexer asked for, and the log has the reason. Or the Indexer could not read the file with its list of Control Planes and asks the addresses of its settings instead. | See [When the Control Plane refuses a request](/docs/platform/troubleshooting/troubleshoot-enrollment.md#when-the-control-plane-refuses-a-request). |
| An Indexer reads **Needs an update** | Its version is too old, or too new, for this Control Plane. Searches leave out what it stores, and it gets no new configuration. | Install the version that fits on its host. The Console cannot send the update, because the Control Plane turns its reports away. See [Update by hand](/docs/platform/infrastructure/update-software.md#update-by-hand). |
| **One Index takes no new logs on this Indexer.** | The Indexer cannot run the parser of that Index. | [Update the Indexer](/docs/platform/infrastructure/update-software.md), or correct the parser. The logs that wait are stored as soon as the parser runs. |
| **This list may be out of date. Refresh it before you make changes.** | The list could not be refreshed. | Select **Retry**. |
| Senders' batches are refused | **Disk used** of the Indexer is at 100%, or a tenant reached its quota. | Make the disk larger, add an Indexer or keep fewer days. See [When the disk of an Indexer fills up](/docs/platform/infrastructure/manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up). |
| Senders' batches are turned away and retried | More requests than **Max in-flight** arrive at once, or a tenant is above its rate. | Raise the limit, or add Indexers. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md)
- [Manage Indexes](indexes.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Change Atlas Settings](settings.md)
