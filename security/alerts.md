---
description: "Find an alert, read its evidence and ATT&CK mapping, open the matching events in Discover, add it to a case and close it with a disposition."
tags: [Alerts, Triage, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Investigate and close an alert

An alert is the record a Detection Rule creates when a scheduled run of its StrikeQL query matches. The alert keeps the evidence of that run: the matched events or output rows, the rule's ATT&CK mapping and a risk score. **Alerts** lists every alert in your realm, including closed ones, with their full triage history.

Open **Alerts** under **Security Operations** (`/atlas/security/alerts`). To work only the alerts that still need triage, use the [Triage Queue](triage-queue.md).

<figure><picture><source srcset="../.gitbook/assets/atlas-detection-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-detection-flow.svg" alt="A Detection Rule run creates an open alert, which is triaged, closed with a disposition, added to a case, adds entity risk and, for Forecast rules, sends a verdict to Forecast"></picture><figcaption><p>Where an alert comes from and where its triage leads.</p></figcaption></figure>

## Before you begin

- Atlas licensed and enabled for your realm. See [Before you begin](../get-started/before-you-begin.md).
- `alerts:read` to list and open alerts. `alerts:ack` to acknowledge and assign, `alerts:close` to close, `alerts:manage` to reopen. See [Permissions](../reference/permissions.md).
- `discover:read` for **Open in Discover** and for intelligence requests. See [Search events in Discover](../analytics/discover.md).
- `cases:update` to link an alert to an existing case, `cases:create` to open a new case from it. See [Cases](cases.md).
- An enabled Detection Rule that creates alerts. See [Create a Detection Rule](detection-rules.md).

## Find an alert

The counters above the table show **Total**, **Open (loaded)**, **Acknowledged (loaded)** and **Closed (loaded)**. The table opens sorted by **Created**, newest first.

| Column | Shows |
| --- | --- |
| **Alert** | The alert title, with the summary (or the Detection Rule ID) below it. |
| **Severity** | `critical`, `high`, `medium` or `low`, copied from the rule. |
| **Status** | `open`, `acknowledged` or `closed`. |
| **Assignee** | The owner, or **Unassigned**. |
| **Risk** | The alert's risk score, 0 to 100, copied from the rule. |
| **Matched** | The match count. Hover it to see what was counted. |
| **Created** | When the run created the alert. |

Use **Search loaded alerts**, the **Status** filter and the **Severity** filter to narrow the list. They apply to loaded rows; select **Load more alerts** to load the next page. Select a row to open the alert.

The row actions **Assign to me**, **Acknowledge** and **Close** work as in the Triage Queue, including bulk **Acknowledge N** and **Close N** for at most 500 selected alerts.

## Read the alert

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-detail-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-detail.png" alt="An alert page with the severity and status badges, the KPI band, the section rail and the action buttons"></picture><figcaption><p>An alert from a Windows pack Detection Rule.</p></figcaption></figure>

The alert page opens with the title, the severity and status badges, and the summary. The band below shows **Risk score**, **Severity**, **Status**, the match count, **Created** and **Updated**. The section rail on the left jumps to each section.

| Section | Contents |
| --- | --- |
| **Details** | Status, severity, risk score, match count, **Policy** (the Detection Rule ID), **Alert ID**, **Dedup key**, **Execution ID**, and the created, updated, acknowledged and closed times. Copy buttons sit next to the IDs. |
| **MITRE ATT&CK** | The tactics and techniques of the rule that raised the alert. Empty when the rule has no mapping. |
| Match section | The matched event IDs, each with **Open in Discover**. Its title depends on the rule (see the next table). |
| **Evidence** | Every evidence field the run captured, then the **Raw evidence** JSON. |
| **Threat intelligence** | Shown only when Forecast is part of your deployment. Published Forecast indicators that match observables in the alert. See [Check the alert against Forecast intelligence](#check-the-alert-against-forecast-intelligence). |
| **AI Triage** | An on-demand summary of the alert. See [Summarize an alert with AI](#summarize-an-alert-with-ai). |
| **Intelligence requests** | Questions to Forecast about values in the alert. See [Ask Forecast about an indicator](#ask-forecast-about-an-indicator). |
| **History** | Every acknowledgement, assignment, closure and reopening, newest first, with who did it. |

The match section's title tells you what the count measures:

| Title | Meaning |
| --- | --- |
| **Matched events** | Events matched by a filter query. |
| **Matched output rows** | Rows returned by a pipeline query. For example, the Windows rule **Password spray from one source** produces one row per source address. |
| **Pipeline count** | The value of the pipeline's numeric `count` column. |
| **Matched count** with the value **Unverified** | The retained evidence does not establish the count. |

For a pipeline rule, the evidence holds every column of the output row. An alert from **Password spray from one source** carries `src_endpoint.ip`, `accounts`, `failures` and `targeted_accounts`.

## Investigate the matching events

Select **Open in Discover**. Discover opens with the query and the time window of the run that created the alert, restored from the retained evidence. Atlas uses the evidence, not the rule's current definition, so a later edit to the rule does not change what you see.

If the button reads **Discover context unavailable**, the text below it gives the reason, for example when the original sources changed. Inspect the **Evidence** section instead.

## Assign and acknowledge

1. Select **Assign to me** to take ownership.
2. Select **Acknowledge**. The status changes to `acknowledged` and **History** records the change.

**Acknowledge** appears only while the alert is `open`. **Assign to me** is hidden when you already own the alert or when it is closed.

## Add the alert to a case

1. Select **Add to case**.
2. Choose **New case** or **Existing case**.
3. For a new case, enter the **Title**, an optional **Description** and the **Priority** (`low`, `medium`, `high` or `critical`). The case inherits the alert's severity. Select **Open case & link alert**.
4. For an existing case, pick it in **Select a case** (search by case number, such as `case-12`, or by title). Archived and merged cases are not offered. Select **Link alert**.

A message confirms **Alert added to CASE-N** with a **View case** link.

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

To return a closed alert to the queue, select **Reopen alert** and confirm with **Reopen**. Its evidence and history stay.

## Summarize an alert with AI

In **AI Triage**, select **Summarize with AI**. The summary describes what happened, why it matters and suggested next steps, grounded on the alert, its Detection Rule and the attributed entity's risk score. Select **Regenerate** for a new summary. Verify the summary before you act on it.

If the section shows **Assistant not configured**, an administrator must set `assistant.base_url` and `assistant.model` in the platform settings. See the [Platform documentation](/docs/platform/README.md).

## Ask Forecast about an indicator

When Forecast is part of your deployment, **Intelligence requests** offers buttons such as **Ask Forecast intelligence about 203.0.113.45** for values found in the alert, and **Ask about another value**. When the alert holds no suggested value, the single button reads **Ask Forecast intelligence**.

1. Select a suggestion or **Ask about another value**.
2. Under **Ask about**, choose **An indicator** or **An entity (actor, malware, campaign)**.
3. Optionally choose the **Indicator type**, then enter the **Value** (up to 512 characters) and an optional **Question (optional)** (up to 2,000 characters).
4. Select **Ask**.

The request and its answer stay on the alert. Forecast answers within your own access. Select a request to see the answer, then **Check for an update** while it is pending, or **Send again** if it was not delivered. If no product answers intelligence requests, the section says so and the buttons are disabled.

## Check the alert against Forecast intelligence

When Atlas and Forecast run in the same deployment, the alert page gains a **Threat intelligence** section after **Evidence** and a **Promote to indicators** button in the action bar. Forecast extracts the IP addresses, domains, URLs, hashes and email addresses from the alert's evidence and matches them against its published, unrevoked indicators.

**Threat intelligence** lists each match with **Type**, **Indicator**, **Severity**, **Confidence**, **Verdict** and **TLP**. When the evidence holds no such values, it shows **No observables to match**.

To turn the alert's observables into Forecast indicators:

1. Select **Promote to indicators**. The sheet **Promote to threat-intel indicators** opens with every promotable observable selected. Values Forecast cannot promote are listed under **Skipped** with the reason.
2. Clear the observables you do not want.
3. Set **TLP marking** (it cannot exceed your Forecast clearance), **Review state**, **Expiry (days)** (1 to 3,650, default 90) and **Confidence** (0 to 100, default 70).
4. Select **Promote N indicators**. The message reports how many indicators were created, merged into existing ones, or skipped.

**Review state** offers **Staged (review only)** to everyone and **Published (matchable)** only to users who may publish in Forecast. A staged indicator waits for review in Forecast; a published one is matched at once.

## Status and history

| Status | Meaning |
| --- | --- |
| `open` | Awaiting triage. |
| `acknowledged` | Triage is in progress. |
| `closed` | Closed. Evidence and triage history are retained. |
| `suppressed` | Retained without triage. **Reopen alert** returns it to `open`. |

**History** names the actor of each change: a user, **Service identity** (a machine change, such as a status written back by the Polaris SIEM connector) or **Detection engine**.

## Permissions

| Action | Permission |
| --- | --- |
| List and open alerts, read history | `alerts:read` |
| **Acknowledge**, **Assign to me** | `alerts:ack` or `alerts:manage` |
| **Close alert** | `alerts:close` or `alerts:manage` |
| **Reopen alert** | `alerts:manage` |
| **Add to case**, existing case | `cases:update` |
| **Add to case**, new case | `cases:create` |
| **Open in Discover** | `discover:read` |
| **Summarize with AI** | `detection_alerts:read` |
| Intelligence requests | `discover:read`, plus read access to the alert |
| **Threat intelligence** matches | `forecast:read` |
| **Promote to indicators** | `forecast:manage`; **Published (matchable)** also needs `forecast:publish` |
| Show user names in **Assignee** and **History** | `users:read` |

A disabled action shows the reason in its tooltip, as the Control Plane reports it for this alert and your access.

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| `NOT_FOUND`, or **Alert not found** | The alert does not exist in the selected tenant. | Check the realm you are signed in to. |
| `CONFLICT`: The alert changed. Refresh its triage state before applying this transition. | Someone changed the alert after the page loaded. | Reload the page and repeat the action. |
| `CONFLICT`: Only an open alert can be acknowledged. Refresh its current state. | The alert is no longer open. | Reload the page. |
| `CONFLICT`: Reopen the alert before changing its owner. | The alert is closed. | Select **Reopen alert**, then assign it. |
| `CONFLICT`: The alert's ownership or status changed. Refresh before assigning it. | A concurrent assignment or status change. | Reload and assign again. |
| `CONFLICT`: the original alert source context is unavailable or changed | The sources the run read changed after the alert was created. | Use the **Evidence** section. |
| `CONFLICT`: The write-back belongs to another Atlas feed. Reconcile the source before continuing. | A Polaris SIEM connector wrote back a status with a feed that does not own the alert. | Reconcile the connector in Polaris. |
| **Assistant not configured** | No language model endpoint is set. | Set `assistant.base_url` and `assistant.model`. |
| **No product that answers intelligence requests is part of this deployment.** | Forecast is not composed with Atlas. | No action in Atlas. |

## Next steps

- [Work the triage queue](triage-queue.md)
- [Cases](cases.md)
- [Search events in Discover](../analytics/discover.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Working with other products](../working-with-other-products.md)
