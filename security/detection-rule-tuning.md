---
description: "Reduce false positives with exceptions, re-run a rule over a past range with a backfill, recover failed windows, watch the rule's data requirements and tune it from analyst outcomes."
tags: [Detection Rules, Tuning, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Tune a Detection Rule

A Detection Rule page has five views for keeping a rule accurate and complete after it is deployed: **Exceptions** (under **Definition**), **Backfills** and **Gap review** (under **Operations**), and **Data coverage** and **Quality** (under **Detection results**). Open a rule in **Detection Rules**, select the area, then the view. Detection health on the Detection Rules page links straight to the right view for each degraded rule. See [Monitor and manage Detection Rules](monitor-detection-rules.md#fix-degraded-rules-in-detection-health).

## Before you begin

- A deployed Detection Rule. See [Create a Detection Rule](detection-rules.md) and [Review and deploy a Detection Rule version](detection-rule-details.md).
- `detection_rules:read` to read the views. `detection_rules:manage` for exceptions and data requirements, `detection_rules:run` for backfills and coverage checks. See [Permissions](../reference/permissions.md).
- `alerts:read` for the **Quality** view, which measures analyst dispositions. See [Investigate and close an alert](alerts.md).
- To choose another person as an owner, `users:read`. See the [Platform documentation](/docs/platform/README.md).

## Add an exception

An exception removes known, accepted activity from the rule's alerts until it expires or is revoked. For a filter rule, each run evaluates `(<query>) AND NOT (<exception>)`. For a pipeline rule, host, entity and field exceptions are matched against the output columns.

1. On **Exceptions**, select **Add exception**.
2. Choose the **Scope**:

   | Scope | Fields | Suggested field |
   | --- | --- | --- |
   | **Host** | **Field**, **Value** | `device.hostname` |
   | **Entity (user or IP)** | **Entity type** (**User** or **IP address**), **Field**, **Value** | `actor.user.name` or `src_endpoint.ip` |
   | **Field equals value** | **Field** (up to 256 characters), **Value** (up to 1,024 characters) | None |
   | **StrikeQL predicate** | **StrikeQL predicate** (up to 2,048 characters) | None |

3. Enter the **Reason** (up to 2,000 characters).
4. Set **Expires**, at most 365 days ahead.
5. Choose the **Accountable owner**: **You** or another user.
6. Select **Add exception**.

Atlas checks the exception against the deployed query before it saves it. A rule holds at most 64 active exceptions. **StrikeQL predicate** exceptions are refused on pipeline rules.

For example, to stop the Windows rule **Password spray from one source** from alerting on a vulnerability scanner at `198.51.100.20`, add an **Entity (user or IP)** exception with **IP address**, field `src_endpoint.ip` and value `198.51.100.20`.

To end an exception early, select **Revoke**, enter a **Reason** and confirm with **Revoke**. The **Status** column shows each exception's state, and **Expires** shows when it ends or when it was revoked.

{% hint style="info" %}
An exception that cannot be applied to a run is recorded on that run, and the run alerts without it. Check **Execution history** after you add an exception to a pipeline rule.
{% endhint %}

## Re-run a past range with a backfill

A backfill runs the deployed version over a past time range, one recorded execution per schedule window. Alerts deduplicate and exceptions apply exactly as in scheduled runs.

1. On **Backfills**, select **Backfill**. The **Backfill detection rule** sheet opens.
2. Set **From** and **To**. One backfill covers at most 90 days and at most 1,000 windows.
3. Enter the **Reason**.
4. Select **Preview**. Check **Windows to run**, **First window**, **Last window**, **Windows already evaluated**, **Existing alerts in range**, **Would dedupe** and **Active exceptions**. If the preview lists reasons under **This backfill cannot start**, resolve them first.
5. Select **Start backfill**.

| State | Meaning |
| --- | --- |
| **Queued** | Waiting to start. |
| **Running** | Windows are being evaluated. |
| **Completed** | Every window ran. |
| **Failed** | A window failed and stopped the backfill. |
| **Cancelled** | Someone cancelled it. Windows already dispatched stay in execution history with their alerts. |
| **Superseded** | A later change replaced it. |

To stop a queued or running backfill, select **Cancel** and confirm with **Cancel backfill**. **Backfill** is disabled while the rule is retired, has no deployed version or has no execution identity.

## Review a failed window

On **Detection health** (select **Detection health** in the **Detection Rules** header), select a rule under **Failed executions** to open **Gap review** for its latest failed window. **Retained execution window** lists the execution, its **Original definition** and **Current definition**, the window start and end, the attempt and the failure. **Recovery review** shows the recovery **State**, **Reason**, **Retry after** and any **Follow-up backfill**. Select **Review backfill** to backfill exactly that window, or **Check recovery** to read its state again.

## Watch the rule's data requirements

**Data coverage** shows whether the data the rule depends on is arriving. Atlas derives requirements from the deployed rule (its Indexes, the fields and event types its query reads, and the rules it depends on), and you can declare more. Atlas rechecks coverage on a schedule, and you can check it yourself.

The summary at the top shows the coverage state as a badge, one sentence on what it means and what to do, how many requirements are in each state, and:

| Detail | Shows |
| --- | --- |
| **Last checked** | When coverage was last evaluated. Hover for the exact time. |
| **Freshness window** | How recent an event must be to count, for example **Events within the last 30 minutes**. Declared requirements can set their own. |
| **Last event seen** | The newest matching event at the last check. |
| **Checked version** | The rule revision and the first eight characters of the deployed version that was checked, for example **Revision 4 \| 3f2a9c1e**. Hover for the full ID. |

| State | Meaning |
| --- | --- |
| **Live** | Every requirement had recent events at the last check. |
| **Degraded** | Some data the rule needs is missing or stale, so it can miss activity. |
| **Blind** | None of the rule's Indexes received events in the freshness window, so it cannot raise alerts. |
| **Unknown** | The last check could not confirm the data: it ran out of time, an Indexer did not answer, or the result is too old. |
| **Not checked yet** | Coverage has not been checked since the rule was deployed or its requirements changed. |
| **Not running** | The rule is disabled, retired or not deployed, so its data is not checked. |

1. Select **Check coverage now**. Atlas asks the Indexers whether each requirement received events in its freshness window, then saves and shows the result. A check takes up to 15 seconds. The icon button beside it, **Reload saved result**, shows the most recent saved result, including scheduled checks, without running a new one.
2. Read **Data requirements**. It lists every requirement, worst first, with its **Requirement**, **Kind**, **State**, **Events in window**, **Last event** and **Detail**. Declared requirements carry the **Declared** marker. Narrow the table with **State** and **Kind**, or with **Search requirements**.
3. To watch an extra dependency, select **Declare requirement** under **Declared data requirements**. Choose **Index receiving events**, **Field present in events** or **Event type arriving** and enter the target, for example the Index `windows` or the field `winlog.event_data.TicketEncryptionType`. Optionally set **Maximum data age in minutes (optional)** and **Minimum Index retention in days (optional)**, the **Accountable owner** and a **Reason (optional)**. Select **Declare requirement**.

| Kind | Requirement |
| --- | --- |
| **Sources** | At least one of the rule's Indexes received events in the window. |
| **Index** | One Index of the rule received events, and keeps them as long as a declared retention requires. |
| **Field** | Events carrying the field arrived. |
| **Event type** | Events with the `field=value` pair arrived. |
| **Rule dependency** | A rule this rule depends on completed a recent window. The cell links to that rule. |

| Requirement state | Meaning |
| --- | --- |
| **Met** | Events arrived within the freshness window at the last check. |
| **Missing** | The check finished and found no matching events in the freshness window, or the Index keeps data for less time than required. |
| **Stale** | The data or dependency is older than the freshness window allows. |
| **Unknown** | The check could not finish for this requirement. It is not counted as missing. **Unconfirmed** rows show under **Unknown** in the filter. |
| **Idle** | This Index had no recent events, but another of the rule's Indexes did. It is shown for completeness and never counts as a failure. Idle rows are greyed out. |

To remove a declared requirement, select its row, choose **Remove**, enter a **Reason** and select **Remove requirement**. The removal keeps your reason.

## Tune from analyst outcomes

**Quality** measures the rule from the dispositions analysts recorded when closing its alerts.

1. Choose the **Outcome window**: **Last 7 days**, **Last 30 days**, **Last 90 days** or **Last 180 days**.
2. Read the metrics:

   | Metric | Definition |
   | --- | --- |
   | **Alerts** | Alerts raised in the window. |
   | **Precision** | True positives ÷ (true + false positives). |
   | **Noise** | False positives and benign ÷ dispositioned alerts. |
   | **Noise trend** | The last 7 days against the 7 before. |
   | **Undetermined** | Alerts closed without a disposition. |
   | **Median time to triage** | Median time from alert creation to its first triage action (acknowledgement or closure). |

3. **Alerts per day by disposition (count)** charts the outcomes. **Outcomes by version** splits them by rule version, so you can see whether a deployed change helped.
4. Under **Tune from outcomes**, review the proposals: **Proposed change**, **Outcome basis**, **Alerts avoided**, **True positives lost** and **Applies**.
5. To act on a proposal, open it, add an optional **Change note (optional)** and select **Create draft version**. Nothing changes in the running rule until that draft is reviewed and deployed.

## Permissions

| Action | Permission |
| --- | --- |
| Read all five views | `detection_rules:read` (**Quality** also needs `alerts:read`) |
| **Add exception**, **Revoke** | `detection_rules:manage` |
| **Backfill**, **Preview**, **Start backfill**, **Cancel** | `detection_rules:run` |
| **Check coverage now** | `detection_rules:run` |
| **Declare requirement**, **Remove** | `detection_rules:manage` |
| **Create draft version** from a proposal | `detection_rules:manage` |

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| `CONFLICT`: this rule already has 64 active exceptions; revoke one first | The active exception limit is reached. | Revoke an exception you no longer need. |
| `VALIDATION_001`: expires_at must be in the future and at most 365 days ahead | The expiry is in the past or too far ahead. | Choose a date within the next 365 days. |
| `CONFLICT`: a different version was deployed while this exception was checked; review it against the current version | A deployment happened while you saved. | Add the exception again. |
| **This backfill cannot start** | The preview found blocking reasons. | Resolve each listed reason, then preview again. |
| `CONFLICT`: The dependency versions or cadence changed after review; preview the backfill again | The rule or its dependencies changed after the preview. | Select **Preview** again. |
| **Outcome quality needs alert access** | You lack `alerts:read`. | Ask for `alerts:read`. |
| **No alerts in this window** | The rule raised no alerts, or none were closed with a disposition. | Choose a longer window, or close alerts with a disposition. |
| `CONFLICT`: the alert outcomes changed while preparing tuning; reload the proposals | Alerts were closed while the proposals were computed. | Open the rule's tuning again. |

## Next steps

- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Investigate and close an alert](alerts.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
