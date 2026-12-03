---
description: "Find an alert, work the triage queue, read the alert's evidence and ATT&CK mapping, open the matching records in Discover, add it to a case and close it with a disposition."
tags: [Alerts, Triage, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Investigate and close an alert

An alert is the record a Detection Rule creates when a scheduled run of its StrikeQL query matches. The alert keeps the evidence of that run: the matched records or output rows, the rule's ATT&CK mapping and a risk score. **Alerts** lists every alert in your realm, including closed ones, with their full triage history. Its **Triage queue** view lists only the alerts that still need work, most urgent first.

Open **Alerts** under **Security Operations** (`/atlas/security/alerts`).

<figure><picture><source srcset="../.gitbook/assets/atlas-detection-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-detection-flow.svg" alt="A Detection Rule run creates an open alert, which is triaged, closed with a disposition, added to a case, adds entity risk and, for Forecast rules, sends a verdict to Forecast"></picture><figcaption><p>Where an alert comes from and where its triage leads.</p></figcaption></figure>

## Before you begin

- Atlas licensed and enabled for your realm. See [Before you begin](../get-started/before-you-begin.md).
- `alerts:read` to list and open alerts. `alerts:ack` to acknowledge and assign, `alerts:close` to close, `alerts:manage` to reopen. `alerts:manage` also grants acknowledge and close. See [Permissions](../reference/permissions.md).
- `discover:read` for **Open in Discover** and for intelligence requests. See [Search events in Discover](../analytics/discover.md).
- `cases:read`, plus `cases:update` to link alerts to an existing case or `cases:create` to open a new case from them. See [Manage cases](cases.md).
- An enabled Detection Rule that creates alerts, for example a rule from the Windows pack. See [Create a Detection Rule](detection-rules.md) and [Install a pack](../data-ingest/packs.md).
- `users:read` to see owner names instead of **Assigned**.

## Find an alert

The table lists every alert, newest first, one server page at a time. It refreshes every 15 seconds; the live indicator in the toolbar shows when it last refreshed.

| Column | Shows |
| --- | --- |
| **Alert** | The alert title. |
| **Summary** | The alert summary, or the Detection Rule ID when the alert has none. |
| **Severity** | `critical`, `high`, `medium` or `low`, copied from the rule. |
| **Status** | `open`, `acknowledged`, `closed` or `suppressed`. |
| **Assignee** | The owner, **Assigned** when you cannot read user names, or **Unassigned**. |
| **Risk** | The alert's risk score, 0 to 100, copied from the rule. |
| **Matched** | The match count. Hover it to see what was counted. |
| **Created** | When the run created the alert. The column reads **Age** in the **Triage queue** view. |

Narrow the list with the toolbar. The server answers every control, so a filter always covers every alert, not only the page on screen.

| Control | Effect |
| --- | --- |
| **Search titles, rules and entities** | Matches the alert title and summary, the name of the Detection Rule that raised it, and the entity values (user, host, address) it added risk to. Up to 200 characters. |
| **View** | **Triage queue**. See [Work the triage queue](#work-the-triage-queue). |
| **Status** | **Open**, **Acknowledged**, **Closed** or **Suppressed**. |
| **Severity** | **Critical**, **High**, **Medium** or **Low**. |

Select a column heading to sort by it: **Alert**, **Severity**, **Risk** or **Created**. Select **Clear filters** in the empty state to reset the search and filters. The pager at the foot of the table offers **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**, with 10, 25, 50 or 100 rows per page. Each row is a link to the alert.

To keep a layout, open **Table options** and save the current view. A saved view keeps the **View**, status, severity and sort, and is **Private**, shared with **Selected readers** or shared with the **Realm**. Open **Saved views** from the same menu to apply, rename, share, favorite or delete a view, or to make it your default.

### Act on rows

Each row offers **Assign to me**, **Acknowledge** and **Close**:

- **Assign to me** is hidden when you already own the alert or when it is closed.
- **Acknowledge** is shown only for open alerts. The status changes to `acknowledged`.
- **Close** asks **Close this alert and record it as resolved?** and closes with **Close alert**. It records no disposition; to record one, close the alert from its page.

Select the check boxes of several alerts for the bulk actions:

| Bulk action | What it does | Limit |
| --- | --- | --- |
| **Acknowledge N** | Acknowledges the selected open alerts. | 500 alerts |
| **Close N** | Closes the selected alerts that are not closed, after a confirmation. | 500 alerts |
| **Add to case** | Opens a new case with the alerts, or links them to an existing case. See [Add the alert to a case](#add-the-alert-to-a-case). | 100 alerts |

With more than 500 selected, **Acknowledge N** and **Close N** are disabled with **Select at most 500 alerts per action.** A search, filter or page-size change clears the selection.

{% hint style="info" %}
A bulk acknowledge or close is all or nothing. If another analyst changed one of the selected alerts after your page loaded, Atlas changes none of them and reports a conflict. Select again from the refreshed list.
{% endhint %}

## Work the triage queue

The **Triage queue** view lists the alerts that still need work: status `open` (unacknowledged) or `acknowledged` (in progress). Closed and suppressed alerts leave it. The old **Triage Queue** address (`/atlas/security/triage`) opens this view.

1. In **Alerts**, open **View** and choose **Triage queue**. The address becomes `/atlas/security/alerts?queue=triage`, so you can bookmark or share it.
2. Start at the top row. The queue is ordered by severity (`critical` first), then risk score (highest first), then age (newest first). Every critical alert sorts above every high alert; the risk score orders alerts of one severity.
3. Select **Assign to me** to take ownership, then **Acknowledge** to tell the team you are working on it.
4. Open the row to investigate. See [Read the alert](#read-the-alert).
5. Close the alert from its page to record a disposition, or with **Close** on the row. The alert leaves the queue.

<figure><picture><source srcset="../.gitbook/assets/atlas-alerts-triage-queue-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alerts-triage-queue.png" alt="The Alerts page with the Triage queue view applied, listing open and acknowledged alerts highest severity first"></picture><figcaption><p>The Triage queue view of Alerts.</p></figcaption></figure>

While the view is on, **Status** offers only **Open** and **Acknowledged**. **Clear filters** keeps the view. When nothing needs triage, the table shows **Queue clear**; select **Show every alert** to leave the view. Sorting by a column replaces the queue order and leaves the view; choose the view again to return to it.

## Read the alert

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-detail-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-detail.png" alt="An alert page with the severity and status badges, the KPI band, the section rail and the action buttons"></picture><figcaption><p>An alert from a Windows pack Detection Rule.</p></figcaption></figure>

The alert page opens with the title and the summary, the action buttons, and a band showing **Severity**, **Status**, **Risk score**, the match count, **Owner** and **Acknowledged**. The breadcrumb returns to **Alerts**. **Alert sections** on the left jumps to each section.

| Section | Contents |
| --- | --- |
| **Details** | Status, severity, risk score, match count, **Policy** (the Detection Rule ID), **Alert ID**, **Dedup key**, **Execution ID**, and the created, updated, acknowledged and closed times. Copy buttons sit next to the IDs. |
| **MITRE ATT&CK** | The tactics and techniques of the rule that raised the alert. Empty when the rule has no mapping. |
| Match section | What the run matched. Its title depends on the rule (see the next table). |
| **Evidence** | Every evidence field the run captured, then **Raw evidence (JSON)**. |
| **Threat intelligence** | Shown only when Forecast is part of your deployment. Published Forecast indicators that match observables in the alert. See [Check the alert against Forecast intelligence](#check-the-alert-against-forecast-intelligence). |
| **AI Triage** | An on-demand summary of the alert. See [Summarize an alert with AI](#summarize-an-alert-with-ai). |
| **Intelligence requests** | Questions to Forecast about values in the alert. See [Ask Forecast about an indicator](#ask-forecast-about-an-indicator). |
| **History** | Every acknowledgement, assignment, closure and reopening, with who did it and the previous status. |

The match section's title tells you what the count measures:

| Title | Meaning |
| --- | --- |
| **Matched events** | Records matched by a filter query. |
| **Matched output rows** | Rows returned by a pipeline query. For example, the Windows rule **Password spray from one source** produces one row per source address. |
| **Pipeline count** | The value of the pipeline's numeric `count` column. |
| **Matched count** with the value **Unverified** | The retained evidence does not establish the count. |

When the run captured record identities, the match section lists up to 10 of them as `<Index> · <record ID>` with the record time. Each one opens Discover with that record's **Document details** sheet. See [Document details](../analytics/event-details.md). Older alerts that grouped a field value (threshold and new-term rules) list the value with **Open in Discover**.

For a pipeline rule, the evidence holds every column of the output row. An alert from **Password spray from one source** carries `src_endpoint.ip`, `accounts`, `failures` and `targeted_accounts`.

## Investigate the matching records

Select **Open in Discover** in the action bar. Discover opens with the query and the time window of the run that created the alert, restored from the retained evidence. Atlas uses the evidence, not the rule's current definition, so a later edit to the rule does not change what you see. Discover shows the **Evaluation clock** banner over the search. See [Search events in Discover](../analytics/discover.md).

When the context cannot be restored, for example because the original sources changed, **Open in Discover** is disabled and its tooltip gives the reason. Inspect the **Evidence** section instead.

## Assign and acknowledge

1. Select **Assign to me** to take ownership.
2. Select **Acknowledge**. The status changes to `acknowledged` and **History** records the change.

**Acknowledge** appears only while the alert is `open`. **Assign to me** is hidden when you already own the alert or when it is closed.

## Add the alert to a case

1. Select **Add to case** on the alert page, or select alerts in the list and choose **Add to case**.
2. Choose the **New case** or **Existing case** tab.
3. For a new case, keep or edit the **Title**, enter an optional **Description** and choose the **Priority** (`low`, `medium`, `high` or `critical`). The priority starts from the alert's severity. The case takes the alert's severity, or the highest severity of several alerts. Select **Open case and link alert** (**Open case and link alerts** for several).
4. For an existing case, choose it in **Select a case** (search by case number, such as `case-12`, or by title). Archived and merged cases are not offered. Select **Link alert** (**Link N alerts** for several).

A message confirms **Alert added to CASE-N** with a **View case** link. When you link several alerts, each is linked in turn. If one is refused, the rest are not attempted, and the sheet lists each alert as **Linked**, **Not linked** or **Not attempted** with its code and reason.

## Close the alert with a disposition

1. Select **Close alert**.
2. In **Disposition**, choose one of the realm's alert dispositions or leave **Not recorded**.
3. Select **Close**.

The built-in dispositions are:

| Disposition | Use when |
| --- | --- |
| **True positive** | The activity is confirmed malicious or violates policy. |
| **False positive** | The rule fired on activity it should not match. |
| **Benign (authorized activity)** | The activity is real but authorized or expected. |

Your realm can add its own dispositions under [Settings](../data-management/settings.md). Dispositions feed the rule's **Quality** tab. See [Tune a Detection Rule](detection-rule-tuning.md).

{% hint style="info" %}
For an alert raised by a rule that Forecast authored (tag `forecast-intel`), Atlas also sends the disposition to Forecast as a verdict on that intelligence. See [Working with other products](../working-with-other-products.md).
{% endhint %}

To return a closed or suppressed alert to the active queue, select **Reopen alert** and confirm with **Reopen**. Its evidence and history stay.

## Summarize an alert with AI

In **AI Triage**, select **Summarize with AI**. The summary describes what happened, why it matters and suggested next steps, grounded on the alert, its Detection Rule and the attributed entity's risk score. Select **Regenerate** for a new summary. Verify the summary before you act on it.

If the section shows **Assistant not configured**, an administrator must set `assistant.base_url` and `assistant.model` in the platform settings. See the [Platform documentation](/docs/platform/README.md).

## Ask Forecast about an indicator

When Forecast is part of your deployment, **Intelligence requests** offers up to four buttons such as **Ask Forecast about 203.0.113.45** for values found in the alert, and **Ask about another value**. When the alert holds no suggested value, the single button reads **Ask Forecast**. Only the person who asked sees the answer.

1. Select a suggestion or **Ask about another value**.
2. Under **Ask about**, choose **An indicator** or **An entity (actor, malware, user, host, process)**.
3. For an indicator, optionally choose the **Indicator type**, or leave **Let Forecast decide**. Enter the **Value** and an optional **Question (optional)**.
4. Select **Ask**.

The request and its answer stay on the alert. Select a request to see the answer, then **Check for an update** while it is pending, or **Send again** if it was not delivered. If no product answers intelligence requests, the section says so and the buttons are disabled.

## Check the alert against Forecast intelligence

When Atlas and Forecast run in the same deployment, the alert page gains a **Threat intelligence** section after **Evidence** and a **Promote to indicators** button in the action bar. Forecast extracts the IP addresses, domains, URLs, hashes and email addresses from the alert's evidence and matches them against its published, unrevoked indicators.

**Threat intelligence** lists each match with **Indicator**, **Severity**, **Confidence**, **Verdict** and the TLP marking, and **Open in Forecast**. When the evidence holds no such values, it shows **No observables to match**. When none of them matches, it shows **No intelligence matches**.

To turn the alert's observables into Forecast indicators:

1. Select **Promote to indicators**. The sheet **Promote to threat-intel indicators** opens with the promotable observables.
2. Clear the observables you do not want.
3. Set **TLP marking** (it cannot exceed your Forecast clearance), **Review state**, **Expiry (days)** and **Confidence**.
4. Select **Promote N indicators**. The message reports how many indicators were created, merged into existing ones, or skipped.

**Review state** offers **Staged (review only)** and **Published (matchable)**. A staged indicator waits for review in Forecast; a published one is matched at once.

## Status and history

| Status | Meaning |
| --- | --- |
| `open` | Awaiting triage. Listed in the **Triage queue** view. |
| `acknowledged` | Triage is in progress. Listed in the **Triage queue** view. |
| `closed` | Closed. Evidence and triage history are retained. |
| `suppressed` | Retained without triage. **Reopen alert** returns it to `open`. |

**History** names the actor of each change: a user, **Service identity** (a machine change, such as a status written back by the Polaris SIEM connector) or **Detection engine**.

## Permissions

| Action | Permission |
| --- | --- |
| List and open alerts, read history | `alerts:read` |
| **Acknowledge**, **Acknowledge N**, **Assign to me** | `alerts:ack` or `alerts:manage` |
| **Close**, **Close N**, **Close alert** | `alerts:close` or `alerts:manage` |
| **Reopen alert** | `alerts:manage` |
| **Add to case**, existing case | `cases:read` and `cases:update` |
| **Add to case**, new case | `cases:read` and `cases:create` |
| **Open in Discover** | `discover:read` |
| **Summarize with AI** | `detection_alerts:read` |
| Intelligence requests | `discover:read`, plus read access to the alert |
| **Threat intelligence** matches | `forecast:read` |
| **Promote to indicators** | `forecast:manage`; **Published (matchable)** also needs `forecast:publish` |
| Show user names in **Assignee**, **Owner** and **History** | `users:read` |

A disabled action shows the reason in its tooltip, for example **You do not have permission to acknowledge alerts.** On the alert page the reason comes from the Control Plane for this alert and your access.

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Alert not found** | The alert does not exist in the selected tenant. | Check the realm you are signed in to. |
| **Queue clear** | No open or acknowledged alerts exist. | No action needed. New alerts arrive highest severity first. |
| `CONFLICT`: The alert changed. Refresh its triage state before applying this transition. | Someone changed the alert after the page loaded. | Reload the page and repeat the action. |
| `CONFLICT`: Only an open alert can be acknowledged. Refresh its current state. | The alert is no longer open. | Reload the page. |
| `CONFLICT`: Reopen the alert before changing its owner. | The alert is closed. | Select **Reopen alert**, then assign it. |
| `CONFLICT`: The alert's ownership or status changed. Refresh before assigning it. | A concurrent assignment or status change. | Reload and assign again. |
| `CONFLICT`: The selected alerts changed. No alerts were changed by this request. Refresh the selection. | One alert in a bulk selection changed. | Select again from the refreshed list. |
| `CONFLICT`: the original alert source context is unavailable or changed | The sources the run read changed after the alert was created. | Use the **Evidence** section. |
| `CONFLICT`: The write-back belongs to another Atlas feed. Reconcile the source before continuing. | A Polaris SIEM connector wrote back a status with a feed that does not own the alert. | Reconcile the connector in Polaris. |
| `VALIDATION_001`: at most 500 alerts per bulk operation | More than 500 alerts were sent in one bulk request. | Select at most 500 alerts. |
| **Assistant not configured** | No language model endpoint is set. | Set `assistant.base_url` and `assistant.model`. |
| The **Assignee** column shows **Assigned** | You lack `users:read`, so names cannot be resolved. | Ask for `users:read`, or open the alert to see its history. |

## Next steps

- [Manage cases](cases.md)
- [Search events in Discover](../analytics/discover.md)
- [Triage entity risk](risk.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Working with other products](../working-with-other-products.md)
