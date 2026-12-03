---
description: "Collect Windows event logs with a collector Node and the Windows pack, search them in Discover, open the pack dashboards and switch on Detection Rules."
tags: [Atlas, Quickstart, Windows, Packs]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Quickstart

This quickstart takes one Windows host from enrollment to alerts. You install the **Windows** pack (`windows-security-ingest`) on a collector Node, confirm the events arrive in the Index `windows`, search them in Discover, open the pack dashboards and switch on Detection Rules. Plan about 30 minutes.

## Before you begin

- Atlas is licensed and your role holds `packs:manage`, `discover:read`, `dashboards:read` and `detection_rules:read`. The built-in `security_admin` role holds all four. See [Before you begin](before-you-begin.md) and [Permissions](../reference/permissions.md).
- An Indexer is enrolled and online. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md).
- A Node Policy that runs the `collector` role is published, and a Windows host is enrolled into it as a Node. See [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md) and [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
- To switch on Detection Rules, an active service account with `discover:read` that you are allowed to delegate (`service_accounts:delegate`). See [Create a service account](/docs/platform/identity/create-a-service-account.md).

## Step 1: Install the Windows pack

1. Open **Data Ingest**, then **Packs**, and select the **Catalog** tab.
2. Select the **Windows** card. The pack sheet opens on **Overview**.
3. Open the **Configuration** tab. Keep **Primary channel** on `Security` and **Destination index** on `windows`. Switch on **Collect Sysmon** only if Sysmon runs on the host.
4. For **Collector Node policy (required)**, choose the Node Policy your Windows Node runs. The picker shows each policy that runs the `collector` role with its Node count.
5. Select **Install**.

The **Pack installed** sheet lists what the pack created: one `windows_event_log` input per channel, the `windows` pipeline, the **Windows** Data View, the Windows dashboards, the Detection Rules (switched off until they have an execution identity) and the scheduled reports. See [Install a pack](../data-ingest/packs.md) for every option.

{% hint style="info" %}
**Atlas Essentials** is already installed in every realm. It ships the Data Views over the built-in Indexes `main`, `internal`, `metrics`, `audit` and `alerts`, and dashboards such as **Security Overview**. You do not install it yourself, and it cannot be uninstalled.
{% endhint %}

## Step 2: Confirm that events arrive

The Node applies the new policy revision within a few heartbeats and starts reading each channel from its checkpoint.

1. Open **Data Ingest**, then **Collection**. The Windows inputs appear on the **Inputs** tab. See [Configure sources](../data-ingest/sources.md) for the readiness states.
2. Open **Data Management**, then **Indexes**, and select `windows`. The document count and last ingest time grow as events arrive. See [Manage Indexes](../data-management/indexes.md).

## Step 3: Search the events in Discover

1. Open **Analytics**, then **Discover**.
2. In **Select data view**, choose **Windows**.
3. Set the time range to **Last 15 minutes**.
4. Enter this query in **Search with StrikeQL** and select **Search**:

{% code title="Windows events per channel and event ID" %}
```strikeql
winlog.channel IN ("Security", "System", "Application")
| stats count by winlog.channel, winlog.event_id
| sort -count
```
{% endcode %}

The table lists each channel and event ID with its count. Select a row in the **Documents** tab of a filter-only query to read one event and its parsed fields, such as `actor.user.name`, `src_endpoint.ip` and `logon_type_id`.

<figure><picture><source srcset="../.gitbook/assets/atlas-quickstart-discover-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-quickstart-discover.png" alt="Discover with the Windows Data View selected, showing a table of event counts per Windows channel and event ID for the last 15 minutes"></picture><figcaption><p>Windows events from the collector Node, counted per channel and event ID.</p></figcaption></figure>

{% hint style="success" %}
If the table has rows for `Security`, the Node, the pack pipeline and the Indexer work end to end. If it is empty, see [Troubleshooting](#troubleshooting).
{% endhint %}

## Step 4: Open the pack dashboards

1. Open **Analytics**, then **Dashboards**.
2. Type `Windows` in **Search dashboards**.
3. Open **Windows | Authentication** to see logon successes and failures by account, source address and logon type.

The dashboards are tagged **Managed** because the pack owns them. To change one, duplicate it. See [Use dashboards](../analytics/dashboards.md).

## Step 5: Switch on Detection Rules

A Detection Rule runs only with an execution identity: the service account whose Discover permissions every scheduled run uses. Atlas refuses to switch on a rule that has none, so the pack rules stay off until you assign one.

1. Open **Data Ingest**, then **Packs**, select the **Installed** tab and open **Windows**.
2. On the **Overview** tab, find **Assets and readiness**.
3. Turn on the **Switch** of a rule that reads the `Security` channel, for example **Brute force against a single account**, **User account created** or **Scheduled task created**.
4. The first time, Atlas asks you to **Choose an execution account for** the rule. Choose the service account in **Execution account (required)** and select **Assign and enable**.

The rule now runs on its schedule. Its matches become alerts. See [Monitor and manage Detection Rules](../security/monitor-detection-rules.md) for the health of each rule.

## Step 6: Work the alerts

1. Open **Security Operations**, then **Alerts**, and choose the **Triage queue** view.
2. Select **Assign to me** on the top alert, then open it.
3. Read **Matched events** and **Evidence**, then close it with a disposition such as **True positive** or **False positive**.

See [Work the triage queue](../security/alerts.md#work-the-triage-queue) and [Investigate and close an alert](../security/alerts.md).

## Troubleshooting

| Symptom | Cause | What to do |
| --- | --- | --- |
| **Collector Node policy (required)** lists no policy | No Node Policy runs the `collector` role, or the policy has an unpublished draft. | Add the role and publish the policy. See [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md). |
| Discover returns no rows for **Windows** | The Node has not applied the revision, or no Indexer hosts the `windows` Index. | Check the Node on **Infrastructure**, then the Index placement. See [Manage Indexers](../data-management/indexers.md). |
| `PACK_RULE_EXECUTION_ACCOUNT_REFUSED` when you enable a rule | You may not delegate the account, or it cannot read the rule's data. | Grant the account a role with `discover:read`, or choose another account. |
| `PACK_ALREADY_INSTALLED` | The Windows pack is already installed. | Open it from the **Installed** tab and select **Configure** under **More actions**. |

More codes: [Error codes](../reference/error-codes.md).

## Next steps

- [How Atlas works](../concepts/how-atlas-works.md)
- [Search events in Discover](../analytics/discover.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Install a pack](../data-ingest/packs.md)
