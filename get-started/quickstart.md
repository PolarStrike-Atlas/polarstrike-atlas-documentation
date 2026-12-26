---
description: "Collect Windows event logs with a collector Node and the Windows pack, search them in Discover, open the pack dashboards and switch on Detection Rules."
tags: [Atlas, Quickstart, Windows, Packs]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Quickstart

This quickstart takes one Windows host from collection to alerts. You install the **Windows** pack on a collector Node, check that its events arrive, search them in Discover, open the pack dashboards and switch on its Detection Rules. Plan about 30 minutes.

## Before you begin

- Atlas is licensed and your role holds `packs:manage`, `discover:read`, `dashboards:read` and `detection_rules:read`. The built-in **Security engineer** role holds all four. See [Before you begin](before-you-begin.md).
- An Indexer is enrolled and online. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md).
- A Node Policy that runs the `collector` role is published, and the Windows host is enrolled into it as a Node. See [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md) and [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).

## Step 1: Install the Windows pack

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-quickstart-pack-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-quickstart-pack.webp" alt="The Catalog tab of Packs with the Windows pack card"></picture><figcaption><p>The Windows pack in the catalog</p></figcaption></figure>

Open **Data Ingest**, then **Packs**.

1. Stay on the **Catalog** tab.
2. Select the **Windows** card. The pack opens on **Overview**, which lists what it installs.

On the pack, open **Configuration** and keep the defaults unless you know you need something else. In **Collector Node policy (required)**, choose the Node Policy your Windows host runs: each policy shows how many Nodes run it. Then select **Install**.

The **Pack installed** sheet lists what the pack created: the event log inputs, the pipeline, the `windows` Index, the **Windows** Data View, the dashboards, the saved searches, the report and the Detection Rules. The rules start switched off. See [Install a pack](../data-ingest/packs.md) for every option.

{% hint style="info" %}
**Security Platform Essentials** is already installed in every tenant. It brings the Data Views over the built-in Indexes and the dashboards **Platform Health** and **Platform Administration**. You do not install it, and it cannot be removed.
{% endhint %}

## Step 2: Check that events arrive

The Node picks up the new inputs within a minute and starts reading each event log channel.

1. Open **Data Ingest**, then **Collection**. The Windows inputs are on the **Inputs** tab. See [Add and manage telemetry inputs](../data-ingest/collector-inputs.md).
2. Open **Data Management**, then **Indexes**, and find `windows`. Its record count and last record time grow as events arrive. See [Manage Indexes](../data-management/indexes.md).

## Step 3: Search the events in Discover

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-quickstart-discover-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-quickstart-discover.webp" alt="Discover over the Windows Data View for the last 24 hours, with a pipeline that counts events per channel and event ID"></picture><figcaption><p>Windows events in Discover</p></figcaption></figure>

Open **Analytics**, then **Discover**.

1. Open the source control and choose the **Windows** Data View.
2. Set the time range to **Last 24 hours**.
3. Type the query below.
4. Select **Search**.
5. **Statistics** shows the table the pipeline returned.

{% code title="Windows Data View | events per channel and event ID" %}
```strikeql
metadata.log_source IN ("Security", "System", "Application")
| stats count by metadata.log_source, metadata.event_code
| sort -count
```
{% endcode %}

The table counts the events of each channel and event ID. When it has rows for `Security`, the Node, the pack and the Indexer work end to end. To read single events, remove everything from the first `|` on and search again, then open a row. See [Search events in Discover](../analytics/discover.md).

## Step 4: Open the pack dashboards

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-quickstart-dashboard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-quickstart-dashboard.webp" alt="The Dashboards page filtered to Windows, with the Windows | Authentication dashboard and its Managed tag"></picture><figcaption><p>The Windows pack dashboards</p></figcaption></figure>

Open **Analytics**, then **Dashboards**.

1. Type `Windows` in the search box.
2. Open **Windows | Authentication** to see sign-in successes and failures by account, source address and sign-in type.
3. **Managed** says the pack keeps the dashboard.

To change a pack dashboard, duplicate it and change your copy. See [Use dashboards](../analytics/dashboards.md).

## Step 5: Switch on Detection Rules

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-quickstart-rules-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-quickstart-rules.webp" alt="The installed Windows pack open on Assets and readiness, with the switch of each Detection Rule"></picture><figcaption><p>Switch on a pack rule</p></figcaption></figure>

Open **Data Ingest**, then **Packs**, select the **Installed** tab and open **Windows**.

1. **Assets and readiness** lists what the pack installed, with its state.
2. Each Detection Rule of the pack has a switch. Turn on the switch of a rule, for example the one for brute force against a single account.

The rule now runs on its schedule, and its matches open alerts. Switching a rule on approves its data access with yours: it can read only what you can read. See [Monitor and manage Detection Rules](../security/monitor-detection-rules.md).

## Step 6: Work the alerts

1. Open **Security Operations**, then **Alerts**, and choose **Triage queue** in the **Queue** filter.
2. Select **Assign to me** on the top alert, then open it.
3. Read **Matched events** and **Evidence**, then close the alert with a disposition.

See [Investigate and close an alert](../security/alerts.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Node policy runs the collector role** in **Collector Node policy (required)** | No Node Policy has the `collector` role yet. | Add the role to a Node Policy and publish it. See [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md). |
| **This Node policy has unpublished edits** | The policy has saved changes that are not published. A pack changes the published version. | Publish or discard those edits, then install the pack. |
| Discover finds nothing in **Windows** | The Node has not picked up the inputs yet, or no Indexer holds the `windows` Index. | Check the Node under **Infrastructure**, then where the Index is stored. See [Manage Indexers](../data-management/indexers.md). |
| The pack opens with **Configure** instead of **Install** | The Windows pack is already installed. | Open it from the **Installed** tab. |

## Next steps

- [How Atlas works](../concepts/how-atlas-works.md)
- [Search events in Discover](../analytics/discover.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Install a pack](../data-ingest/packs.md)
