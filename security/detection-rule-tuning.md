---
description: "Leave known activity out of a Detection Rule with exceptions, run it again over a past range with a backfill, recover failed windows, watch its data requirements and tune it from analyst outcomes."
tags: [Detection Rules, Tuning, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Tune a Detection Rule

After a Detection Rule is deployed, its page keeps it accurate and complete: **Exceptions** leave known activity out, **Backfills** and **Gap review** cover time it missed, **Data coverage** watches the data it needs, and **Outcomes** and **Tuning** show how analysts closed its alerts. Open a rule in **Detection Rules** and select the section in **Rule sections**.

| You want to | Read |
| --- | --- |
| Stop alerts on known, accepted activity | [Add an exception](#add-an-exception) |
| Run the rule over a past range | [Run a past range again with a backfill](#run-a-past-range-again-with-a-backfill) |
| Recover a run that failed | [Review a failed window](#review-a-failed-window) |
| Check that the rule's data arrives | [Watch the rule's data requirements](#watch-the-rules-data-requirements) |
| Watch data the rule does not list itself | [Declare a data requirement](#declare-a-data-requirement) |
| Improve the rule from how its alerts were closed | [Tune from analyst outcomes](#tune-from-analyst-outcomes) |

**Detection health** on the Detection Rules page links straight to the right section for each degraded rule. See [Monitor and manage Detection Rules](monitor-detection-rules.md#fix-degraded-rules-in-detection-health).

## Add an exception

<figure><picture><source srcset="../.gitbook/assets/atlas-security-tuning-exception-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-tuning-exception.webp" alt="The Add exception sheet leaving one host out of a Detection Rule, with the scope, field, value, reason, expiry and accountable owner"></picture><figcaption><p>Add an exception</p></figcaption></figure>

An exception leaves known, accepted activity out of the rule's alerts until it expires or is revoked. Under **Exceptions**, select **Add exception**, then:

1. **Scope.** **Host**, **Entity (user or IP)**, **Field equals value** or **StrikeQL predicate**. **Entity (user or IP)** adds an **Entity type**: **User** or **IP address**. **StrikeQL predicate** asks for **Events to leave out** instead of a field and value.
2. **Field.** The field to match, up to 256 characters. Atlas fills it in for **Host** (`device.hostname`) and for **Entity (user or IP)** (`actor.user.name` or `src_endpoint.ip`).
3. **Value.** The value to leave out, up to 1,024 characters.
4. **Reason.** Why these matches are expected and safe, up to 2,000 characters.
5. **Expires.** When the exception stops applying, at most 365 days ahead.
6. **Accountable owner.** **You**, or another active user who answers for the exception until it expires.
7. **Add exception** saves it.

Atlas checks the exception against the deployed query before it saves it. A rule holds at most 64 active exceptions, and a pipeline rule takes no **StrikeQL predicate** exception: host, entity and field exceptions are matched against its output columns.

For example, to stop the Windows rule **Password spray from one source** from alerting on a vulnerability scanner at 198.51.100.20, add an **Entity (user or IP)** exception with **IP address**, the field `src_endpoint.ip` and the value 198.51.100.20.

To end an exception early, select it, choose **Revoke**, enter a **Reason** and select **Revoke**. The **Status** column shows each exception's state.

{% hint style="info" %}
An exception that cannot be applied to a run is recorded on that run, and the run alerts without it. After you add an exception to a pipeline rule, check its next runs under **Executions**.
{% endhint %}

## Run a past range again with a backfill

<figure><picture><source srcset="../.gitbook/assets/atlas-security-tuning-backfill-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-tuning-backfill.webp" alt="The Backfill detection rule sheet with the range to run again, the reason, the Preview button and Start backfill"></picture><figcaption><p>Run a past range again</p></figcaption></figure>

A backfill runs the deployed version over a past time range, one recorded run per schedule window. Alerts are deduplicated and exceptions apply exactly as in scheduled runs. Under **Backfills**, select **Preview backfill**, then:

1. **From.** The start of the range.
2. **To.** The end of the range. One backfill covers at most 90 days and at most 1,000 windows.
3. **Reason.** Kept with every run the backfill starts.
4. **Preview** shows what would run: **Windows to run**, **First window**, **Last window**, **Windows already evaluated**, **Existing alerts in range**, **Would dedupe** and **Active exceptions**. If it lists reasons under **This backfill cannot start**, resolve them first.
5. **Start backfill** starts it once the preview is clean.

| State | Meaning |
| --- | --- |
| **Queued** | Waiting to start. |
| **Running** | Windows are being evaluated. |
| **Completed** | Every window ran. |
| **Failed** | A window failed and stopped the backfill. |
| **Cancelled** | Someone cancelled it. Windows already started stay under **Executions** with their alerts. |
| **Superseded** | A later change replaced it. |

To stop a queued or running backfill, select **Cancel** and confirm with **Cancel backfill**. A retired rule, or one with no deployed version, cannot be backfilled.

## Review a failed window

On **Detection health**, select a cause of the kind **Failed executions** and open its execution gap, or select a failed scheduled or backfill run under **Executions**. **Gap review** on the rule shows the failed run under **Retained execution window**, with its **Original definition**, the window, the attempt and the failure. **Recovery review** shows the recovery **State**, **Reason**, **Retry after** and any **Follow-up backfill**. Select **Review backfill** to backfill exactly that window.

## Watch the rule's data requirements

**Data coverage** shows whether the data the rule depends on is arriving. Atlas works out requirements from the deployed rule (its Indexes, the fields and event types its query reads, and the rules it depends on), and you can declare more. Atlas checks coverage on a schedule, and you can check it yourself with **Check coverage now**.

The summary shows the coverage state, what it means and what to do, how many requirements are in each state, and:

| Detail | Shows |
| --- | --- |
| **Last checked** | When coverage was last checked. Point at it for the exact time. |
| **Freshness window** | How recent an event must be to count, for example **Events within the last 30 minutes**. A declared requirement can set its own. |
| **Last event seen** | The newest matching event at the last check. |
| **Checked version** | The rule revision and deployed version that were checked. |

| State | Meaning |
| --- | --- |
| **Live** | Every requirement had recent events at the last check. |
| **Degraded** | Some data the rule needs is missing or stale, so it can miss activity. |
| **Blind** | None of the rule's Indexes received events in the freshness window, so it cannot raise alerts. |
| **Unknown** | The last check could not confirm the data: it ran out of time, an Indexer did not answer, or the result is too old. |
| **Not checked yet** | Coverage has not been checked since the rule was deployed or its requirements changed. |
| **Not running** | The rule is disabled, retired or not deployed, so its data is not checked. |

**What it needs** lists every requirement, worst first, with its **Requirement**, **Kind**, **State**, **Events in window**, **Last event** and **Detail**. Declared requirements carry the **Declared** marker. Narrow it with **State**, **Kind** or **Search requirements**.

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
| **Missing** | The check found no matching events in the freshness window, or the Index keeps data for less time than required. |
| **Stale** | The data or the dependency is older than the freshness window allows. |
| **Unknown** | The check could not finish for this requirement. It does not count as missing. |
| **Idle** | This Index had no recent events, but another of the rule's Indexes did. It never counts as a failure and is greyed out. |

## Declare a data requirement

<figure><picture><source srcset="../.gitbook/assets/atlas-security-tuning-requirement-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-tuning-requirement.webp" alt="The Declare data requirement sheet with the kind of requirement, the Index, the maximum data age, the minimum retention, the accountable owner and the reason"></picture><figcaption><p>Declare a data requirement</p></figcaption></figure>

Declare a requirement when the rule depends on data its query does not show, or when the data must be kept for a time. Under **Data coverage**, open **Declared requirements** and select **Declare requirement**, then:

1. **Requirement.** **Index receiving events**, **Field present in events** or **Event type arriving**.
2. **Index**, **Field path** or **Event type (field=value)**. The target, for example the Index `windows`, the field `unmapped.EventData.TicketEncryptionType` or `metadata.log_source=Security`.
3. **Maximum data age in minutes (optional).** How recent its events must be. Left empty, it follows the rule's schedule.
4. **Minimum Index retention in days (optional).** For an Index only: how long it must keep its data.
5. **Accountable owner.** Who answers for the requirement. The owner needs read access to Detection Rules in this tenant.
6. **Reason (optional).** Why the rule depends on this data.
7. **Declare requirement** saves it. The current observation is discarded until the next check.

**Declared requirements** lists each one with its **Maximum age**, **Minimum retention**, **Owner**, **Reason** and when it was declared. A rule declares at most 64 requirements. To remove one, select **Remove** on its row, enter a **Reason** and select **Remove requirement**.

## Tune from analyst outcomes

**Outcomes** measures the rule from the dispositions analysts recorded when they closed its alerts. Choose the **Period**: **Last 7 days**, **Last 30 days**, **Last 90 days** or **Last 180 days**.

| Under **Over time** | Shows |
| --- | --- |
| **Alerts**, **Open**, **Closed** | The rule's alerts in the period, and how many are still open. |
| **Precision** | True positives divided by true and false positives. |
| **Noise** | False positives and benign alerts divided by the alerts with an outcome. |
| **Time to triage** | The median time from an alert to its first acknowledgement or closure. |
| **Closed without an outcome** | Alerts closed with no disposition, when there are any. |

**By version** splits the outcomes by rule version, with **True positive**, **False positive**, **Benign**, **Undetermined**, **Precision** and **Median time to triage**, so you can see whether a deployed change helped.

**Tuning** lists the changes the outcomes suggest, each with its **Proposed change**, **Why**, **Outcome basis**, **Alerts avoided**, **True positives lost**, **State** (**Ready to draft** or **Blocked**) and the **Reason** when blocked. To act on one, select **Create draft** on its row, add a **Change note (optional)** and select **Create draft version**. The running rule does not change until that draft is reviewed and deployed. See [Review and deploy a Detection Rule version](detection-rule-details.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the sections | `detection_rules:read`, and `alerts:read` for **Outcomes** and **Tuning** |
| **Add exception**, **Revoke** | `detection_rules:manage` |
| **Preview backfill**, **Start backfill**, **Cancel** | `detection_rules:run` |
| **Check coverage now** | `detection_rules:run` |
| **Declare requirement**, **Remove** | `detection_rules:manage` |
| **Create draft version** from a proposal | `detection_rules:manage` |
| Choose another person as an owner | `users:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The exception is refused because the rule has 64 active exceptions | The limit is reached. | Revoke an exception you no longer need. |
| The expiry is refused | It is in the past, or more than 365 days ahead. | Choose a time within the next 365 days. |
| The exception is refused because another version was deployed | Someone deployed while you saved. | Add the exception again. |
| **This backfill cannot start** | The preview found blocking reasons. | Resolve each listed reason, then select **Preview** again. |
| **A rule may declare at most 64 active data requirements; remove one first.** | The limit is reached. | Remove a requirement you no longer need. |
| **Outcome quality needs alert access** | You may not read alerts. | Ask an administrator for `alerts:read`. |
| **No alerts in this window** | The rule raised no alerts in the period, or none were closed with a disposition. | Choose a longer period, or close alerts with a disposition. |
| **This rule is retired; its history is read-only.** | A retired rule never changes again. | Clone it to make a new rule. |

## Next steps

- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Investigate and close an alert](alerts.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
