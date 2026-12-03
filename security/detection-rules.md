---
description: "Create a Detection Rule with a StrikeQL query, test it against your telemetry, schedule it, give it an execution identity and enable it."
tags: [Detection Rules, StrikeQL, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Create a Detection Rule

A Detection Rule runs a StrikeQL query on a schedule and creates an alert when the query matches. Each run reads a time window ending at the scheduled time: the lookback window. Atlas keeps every version of a rule, and only the deployed version runs.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`). To read the list and its health states, see [Monitor and manage Detection Rules](monitor-detection-rules.md).

Packs install ready-made rules, such as the rules of the Windows pack. Create your own rule when no pack covers the activity, clone a pack rule to adapt it, or start from a search in Discover (see [Start from Discover](#start-from-discover)).

## Before you begin

- Atlas licensed and enabled for your realm. See [Before you begin](../get-started/before-you-begin.md).
- `detection_rules:read` to view rules, `detection_rules:manage` to create them and `detection_rules:deploy` to enable them. See [Permissions](../reference/permissions.md).
- `discover:read` for **Test query** in the editor. See [Search events in Discover](../analytics/discover.md).
- Telemetry in an Index, for example the `windows` Index of the Windows pack or the `linux_auth` Index of the Linux SSH authentication pack. See [Install a pack](../data-ingest/packs.md) and [Manage Indexes](../data-management/indexes.md).
- Optionally, a Data View to scope the rule. See [Manage Data Views](../data-management/data-views.md).
- To give a rule an execution identity, an active service account with `discover:read` that you may delegate (`service_accounts:delegate`), and `service_accounts:read` to list the accounts in the editor. See the [Platform documentation](/docs/platform/README.md).
- Working knowledge of StrikeQL filters and pipelines. See [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md).

## Create a rule

<figure><picture><source srcset="../.gitbook/assets/atlas-rule-editor-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-rule-editor.png" alt="The Create detection rule sheet with the Essentials and Detection logic sections and the StrikeQL query editor"></picture><figcaption><p>The rule editor with a StrikeQL query and the Test query button.</p></figcaption></figure>

1. Select **Create rule** in the page header. The **Create detection rule** sheet opens; its footer holds **Cancel** and **Create rule**.
2. Under **Essentials**, enter the **Rule name** (up to 160 characters) and an optional **Description**. Choose the **Severity** and the **Risk score**, from 0 to 100. The defaults are `medium` and 50. Add **Tags**, pressing Enter or a comma after each.
3. Under **Detection logic**, choose the **Rule type** (see [Rule types](#rule-types)) and write the **StrikeQL query** (up to 4,096 characters). The editor checks the query as you type and marks errors.
4. Set **Scope**: **Index patterns** (blank selects all Indexes) or **Data view**.
5. Under **Schedule**, choose the **Schedule type**: **Interval** with **Run every (seconds)**, or **Cron** with a 5-field **Cron expression** such as `*/5 * * * *`. Set the **Lookback window (seconds)**. Both default to 300 seconds.
6. Under **Alerting & suppression**, set **Max alerts per run** (default 100) and **Notify on alert**. Turn on **Grace period (throttle)** to suppress repeats for **Grace period (seconds)** (default 3600), optionally per value of **Throttle by fields**. With it off, the lookback window is the grace period.
7. Under **MITRE ATT&CK**, select the **Tactics** and enter the **Techniques**, such as `T1110.003`. The coverage matrix places the rule from its techniques, under the tactics you select when they apply. See [Read MITRE ATT&CK coverage](mitre-coverage.md).
8. Under **Investigation guidance**, add an **Investigation guide**, **Recommended actions** and **Reference URLs** for the analysts who triage the alerts.
9. Under **Execution identity**, choose the service account the rule runs as in **Runs as**. You can also leave **No execution identity** and choose one later. See [Enable the rule](#enable-the-rule).
10. Select **Test query**. The editor runs the query over the lookback window ending now and reports how many events match.
11. Select **Create rule**.

{% hint style="info" %}
A new rule is always created disabled. Its first version is deployed as written, so it needs no review, but it does not run until it has an execution identity and you enable it. See [Enable the rule](#enable-the-rule).
{% endhint %}

### Example queries

{% tabs %}
{% tab title="Filter query" %}
A filter query creates one alert per run when anything matches. This is the Linux SSH authentication pack rule **Direct root login over SSH**:

{% code title="Query rule | direct root login over SSH" %}
```strikeql
_index = "linux_auth" AND (ssh.event = "accepted" AND actor.user.name = "root")
```
{% endcode %}
{% endtab %}
{% tab title="Pipeline query" %}
A pipeline creates one alert per output row, up to **Max alerts per run**. This is the Windows pack rule **Password spray from one source**:

{% code title="Query rule | password spray from one source" %}
```strikeql
_index = "windows" AND (winlog.channel = "Security" AND winlog.event_id IN (4625, 4771))
  AND NOT src_endpoint.ip IN ("-", "127.0.0.1", "::1")
| stats dc(actor.user.name) AS accounts, count AS failures, values(actor.user.name) AS targeted_accounts by src_endpoint.ip
| where accounts >= 10
```
{% endcode %}
{% endtab %}
{% endtabs %}

A rule query must be read-only: the editor refuses a terminal effect such as `collect` or `outputlookup` with **Detection rules are read-only and cannot execute a terminal StrikeQL effect.** See [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md) and [stats](/docs/strikeql/reference/commands/stats.md).

### Rule types

| Rule type | Alerts when | Query shape | Type fields |
| --- | --- | --- | --- |
| **Query** | Each matching event, or each pipeline output row. | Filter, or a read-only pipeline. | None. |
| **Threshold** | Matches reach a count. | Filter. | **Threshold field** (blank counts rows) and **Alert when count ≥** (at least 1). |
| **New terms** | A value appears for the first time. | Filter. | **Group field** and **Baseline window (days)**, 1 to 365, default 7. |
| **Sequence** | Ordered events happen for one entity. | Filter. | **Sequence key fields** (1 to 4), 2 to 8 **Stages**, **Complete within (seconds)** (at most the lookback), optional **Ends an open chain**. |
| **Correlation** | Several conditions match one entity. | Filter. | **Correlate on fields** (1 to 3), 1 to 6 **Conditions** (events or another rule's signals), **Conditions that must match**, **Events in the listed order**, **Require distinct values**. |
| **Building block** | Never. It records signals for correlation rules. | Filter. | **Entity field** and **Minimum events per entity**. |
| **Anomaly** | An entity's event count departs from its own baseline. | Filter. | **Entity field**, **Anomalous above (standard deviations)** (up to 100), **Minimum events**, **Training window (hours)** (4 to 2,000 lookback windows, at most 90 days), **Alert on entities absent from training**. |
| **Indicator match** | An event field holds a live Forecast indicator. | Filter that selects the candidate events. | 1 to 8 **Fields to match**, each with its **Indicator kinds** (for example **IP address**, **Domain**, **SHA-256 hash** or **Windows account SID**), and an optional **Minimum confidence** from 0 to 100. |

An Indicator match rule compares each mapped field with Forecast's live indicators through the `forecast_indicators` lookup, so it follows indicators as Forecast publishes and revokes them without an edit. For Windows account SIDs, map `actor.user.uid`. See [Working with other products](../working-with-other-products.md).

Alerts from Threshold, New terms, Sequence, Correlation and Anomaly rules name the entity they are about, so they add risk to that entity. See [Triage entity risk](risk.md).

## Start from Discover

- In Discover, open the tools menu (**Search actions**) and select **Create Detection Rule**. The **Create detection rule** sheet opens with the search's query, its Data View or Indexes as the scope, and the tag `discover`. A search that inherited a dashboard filter must include that filter in its query first. See [Act on search results](../analytics/discover-actions.md).
- In a record's **Document details** sheet, open the **Detections** view and select **Create Detection Rule** to record a draft from that record. The sheet shows the record's Index as **Source Index** and has no **Runs as** choice; the draft goes through review like any other version. See [Trace an event's lineage](../analytics/event-details.md).

## Enable the rule

Enabling needs a deployed version and an execution identity: the service account whose Discover permissions each run uses. Until the rule has one, **Enable** is disabled with the tooltip **Configure an execution service account for this rule first.**

{% tabs %}
{% tab title="Console" %}
1. Open the rule and select **Edit draft**. For a new rule, use **Runs as** in the **Create detection rule** sheet.
2. Under **Execution identity**, read **Currently**: the account the rule runs as, or **No execution identity**.
3. In **Runs as**, choose an active, unexpired service account, or **No execution identity (clear it)** to remove the current one. Type part of a name in **Search service accounts** when the realm has more than 100 active accounts.
4. Select **Save draft**. When only the identity changed, Atlas saves the identity without a new draft version.

**Runs as** is unavailable, with the reason shown under it, when the rule is enabled (**Disable the rule before changing the account it runs as.**), when you lack `service_accounts:read` (**Choosing the account needs the service_accounts:read permission.**), or when the realm has no active service account (**No active service account exists in this realm. Create one under Management, Service accounts, then choose it here.**). The rule page shows the identity as **Runs as** in **Rule details** on its **Overview**.
{% endtab %}
{% tab title="Pack rules" %}
When you install or change a pack, choose the **Execution account** in the pack sheet. Atlas assigns it to the pack's recommended rules that have none. See [Install a pack](../data-ingest/packs.md).
{% endtab %}
{% tab title="API" %}
Assign the identity through the Control Plane API while the rule is disabled:

{% code title="Assign an execution service account" %}
```http
PUT /api/v1/detection-rules/{rule_id}/execution-identity
Content-Type: application/json

{"expected_revision": 1, "change": {"operation": "assign", "service_account_id": "<service account ID>"}}
```
{% endcode %}

`expected_revision` is the rule's current **Revision** from **Rule details** on its **Overview**. Send `{"operation": "clear"}` as the change to remove the identity.
{% endtab %}
{% endtabs %}

Changing the identity needs `detection_rules:manage` and `service_accounts:delegate` on both the current and the chosen account.

Then select **Enable** on the rule page. To enable several rules, select them in **Detection Rules**, choose **Enable** in the bulk bar, review the rules in the sheet and select the submit button, for example **Enable 3 rules**. See [Monitor and manage Detection Rules](monitor-detection-rules.md#act-on-rules). Atlas validates the query again before each rule starts.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Detection Rules** | `detection_rules:read` |
| **Create rule** | `detection_rules:manage` |
| **Create Detection Rule** from Discover or a record | `detection_rules:read` and `detection_rules:manage`, and `discover:read` for a record |
| **Test query** | `discover:read` |
| List service accounts in **Runs as** | `service_accounts:read` |
| Change the execution identity | `detection_rules:manage` and `service_accounts:delegate` on the current and the chosen account |
| **Enable** | `detection_rules:deploy` |

Without `detection_rules:manage`, **Create rule** is disabled with **Requires the detection_rules:manage permission.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Test query** is disabled with **Wait for an Indexer to bind the selected source's runtime semantics.** | No Indexer has reported the field semantics of the selected Indexes. | Check that an Indexer serves the Index. See [Indexers](../data-management/indexers.md). |
| **Create rule** is disabled with **A confirmed StrikeQL validation is required before saving the rule.** | The query has errors or is still being checked. | Fix the marked errors and wait for validation. |
| **Query rules require a read-only filter, contributor pipeline, or retrieval pipeline.** | The pipeline shape is not allowed for a rule. | Rewrite the query as a filter or an aggregating pipeline. |
| **No events match in the last 300s: widen the query or lookback.** | The test found no events. | Check the Index and time range in Discover, or widen the lookback. |
| `CONFLICT`: deploy a version of this rule before enabling it | The rule has no deployed version. | Deploy an approved version. See [Review and deploy a Detection Rule version](detection-rule-details.md). |
| **Configure an execution service account for this rule first.** | The rule has no execution identity. | Assign one (see [Enable the rule](#enable-the-rule)). |
| `VALIDATION_001`: execution service account is missing, inactive, expired, or outside this active realm | The chosen service account cannot run the rule. | Choose an active, unexpired account in this realm. |
| `FORBIDDEN` when assigning the identity | You may not delegate the account, or it lacks `discover:read`. | Ask an administrator for `service_accounts:delegate`, or grant the account `discover:read`. |
| **The rule was saved, but its execution identity was not changed:** followed by a code | The draft was saved, then the identity command failed, for example with `FORBIDDEN` or `CONFLICT`. | Fix the cause named by the code, then open **Edit draft** and save the identity again. |
| `CONFLICT`: reload the rule and disable it before changing its execution identity | The rule is enabled, or changed after the editor opened. | Disable the rule, reload it and change the identity again. |
| `CONFLICT`: detection rule changed; reload before enabling | The rule changed after the page loaded. | Reload and enable again. |
| `VALIDATION_001`: schedule has no valid next execution | The cron expression never fires. | Correct the **Cron expression**. |
| `INDEXER_QUERY_001` | The Indexer refused or failed the query during a run or test. | Read the message, fix the query, and see [Errors and limits](/docs/strikeql/guides/errors-and-limits.md). |

## Next steps

- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Investigate and close an alert](alerts.md)
