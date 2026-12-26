---
description: "Find an alert, work the triage queue, read what the alert matched and why, add it to a case and close it with a disposition."
tags: [Alerts, Triage, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Investigate and close an alert

A Detection Rule runs its search on a schedule. When the search matches, the rule opens an alert. While the problem lasts, later runs count on in the same alert instead of opening new ones; a new alert opens only after this one was closed. The alert keeps what the first run found, so you can see what happened even after the rule changes. You take the alert, investigate it with its evidence, and close it with a disposition.

| You want to | Read |
| --- | --- |
| Find one alert or narrow the list | [Find an alert](#find-an-alert) |
| Work the alerts that still need someone | [Work the triage queue](#work-the-triage-queue) |
| Change many alerts at once | [Act on several alerts](#act-on-several-alerts) |
| Understand what an alert matched and why | [Read an alert](#read-an-alert) |
| Group alerts into an investigation | [Add the alert to a case](#add-the-alert-to-a-case) |
| Finish the work | [Close the alert](#close-the-alert) |
| Ask threat intelligence about a value | [Ask Forecast about a value](#ask-forecast-about-a-value) |

Open **Security Operations**, then **Alerts**.

## Find an alert

<figure><picture><source srcset="../.gitbook/assets/atlas-alerts-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alerts-list.webp" alt="The Alerts page with the search box, the Status, Severity, Owner and Queue filters, the alert table and the pager"></picture><figcaption><p>Alerts</p></figcaption></figure>

1. **Search titles, rules and entities.** Finds alerts by their title or summary, by the name of the Detection Rule that opened them, or by a user, host or address they are about.
2. **Status** shows only alerts in the states you pick.
3. **Severity** shows only alerts of the severities you pick.
4. **Owner** shows only the alerts assigned to you, or only those nobody has taken.
5. **Queue** switches between the alerts that still need work and the closed ones. See [Work the triage queue](#work-the-triage-queue).
6. The alert title opens the alert.
7. **Table options** chooses the columns and saves the current layout as a view.
8. **Rows per page** shows 10, 25, 50 or 100 alerts. The arrows move between pages.

The newest alerts come first. The search and the filters cover every alert, not only the page on screen. The list updates by itself while it is open. Select **Alert**, **Severity**, **Risk**, **Seen**, **Last seen** or **Created** to sort by that column.

| Column | Shows |
| --- | --- |
| **Alert** | The title the rule gave the alert. |
| **Summary** | What the rule found, in one line. |
| **Severity** | **Critical**, **High**, **Medium** or **Low**, set by the rule. |
| **Status** | Where the alert stands. See [Statuses](#statuses). |
| **Assignee** | Who owns the alert, or **Unassigned**. It reads **Assigned** when you may not see people's names. |
| **Risk** | How risky the rule rates this activity, from 0 to 100. |
| **Matched** | How many events or result rows the run matched. Point at the number to see what was counted. |
| **Seen** | How many runs of the rule found the problem while the alert was open. |
| **Last seen** | When the problem was found last. |
| **Created** | When the problem was found first. It reads **Age** in the triage queue. |

To act on alerts without opening them, tick them. See [Act on several alerts](#act-on-several-alerts). Closing from the list records no disposition; to record one, [close the alert](#close-the-alert) from its page.

### Save a layout as a view

Open **Table options**, then **Views**, to save the current filters, sort and queue as a view. Keep it to yourself, share it with chosen people or share it with everyone in the tenant. From the same menu, apply a saved view, rename it, mark it as a favorite, make it your default or delete it.

## Work the triage queue

<figure><picture><source srcset="../.gitbook/assets/atlas-alerts-queue-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alerts-queue.webp" alt="The Queue filter open on the Alerts page, offering Triage queue and Closed"></picture><figcaption><p>The Queue filter</p></figcaption></figure>

1. **Triage queue** keeps the alerts that still need work: open ones nobody has taken yet, and acknowledged ones someone is working on.
2. **Closed** keeps the alerts that are finished.
3. **Show all** brings both back.

In the triage queue the most urgent alert is on top: every critical alert comes before every high one, and within one severity the highest risk comes first, then the newest. To work it:

1. Choose **Triage queue**.
2. Start at the top row. Select **Assign to me**, then **Acknowledge**, so the team knows you have it.
3. Open the alert and investigate. See [Read an alert](#read-an-alert).
4. [Close the alert](#close-the-alert). It leaves the queue.

When nothing needs work, the table says **Queue clear**. Select **Show every alert** to see the rest. Sorting by a column replaces the urgency order; choose **Triage queue** again to get it back.

## Act on several alerts

<figure><picture><source srcset="../.gitbook/assets/atlas-alerts-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alerts-bulk.webp" alt="Two alerts selected on the Alerts page, with Acknowledge 2, Close 2, Add to case and Clear above the table"></picture><figcaption><p>Two alerts selected</p></figcaption></figure>

1. Tick the alerts you want. The box in the heading ticks every alert on the page.
2. **Acknowledge** takes the selected open alerts. The number says how many it changes.
3. **Close** closes the selected alerts that are not closed yet, after you confirm.
4. **Add to case** puts up to 100 alerts into a new or an existing case. See [Add the alert to a case](#add-the-alert-to-a-case).
5. **Clear** removes the ticks. A new search, filter or page size clears them too.

{% hint style="info" %}
Acknowledging or closing several alerts is all or nothing. If a colleague changed one of them after your page loaded, Atlas changes none of them and tells you so. Tick them again in the updated list.
{% endhint %}

## Read an alert

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-page.webp" alt="An alert page with its action buttons, the summary of severity, status, risk, matches and owner, the section list and the Details section"></picture><figcaption><p>An alert</p></figcaption></figure>

1. **What you can do.** Acknowledge, take ownership, open the matched events in Discover, add the alert to a case, close it and, with Forecast, promote its values to indicators. A button you may not use stays visible and says why when you point at it.
2. **The alert at a glance.** Severity, status, risk, how many events matched, how often the problem was seen, who owns it and whether someone acknowledged it.
3. **Parts of the alert.** Select a part to jump to it.
4. **Details.** The Detection Rule that opened the alert, with a link to it, when the problem was first and last seen, and when the alert last changed.

| Part | What it holds |
| --- | --- |
| **Details** | The rule behind the alert and when the alert changed. |
| **MITRE ATT&CK** | The tactics and techniques the rule is mapped to. Empty when the rule has no mapping. |
| **Matched events** | The records the run matched. See [What it matched](#what-it-matched). |
| **Evidence** | Why it fired: the time window, the rule version and the exact query. See [Why it fired](#why-it-fired). |
| **Threat intelligence** | Forecast indicators that match values in the alert. Only when Forecast is part of your deployment. |
| **Intelligence requests** | Questions about the alert's values that you asked Forecast, with the answers. |
| **History** | Every acknowledgement, assignment, closure and reopening, with who did it. |

### What it matched

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-matches-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-matches.webp" alt="The Matched events section of an alert listing the time, event and Index of each matched record, with the Evidence section below"></picture><figcaption><p>Matched events</p></figcaption></figure>

1. **Event** and **Time** narrow the list.
2. Select a row to open that record's details beside the alert. See [Open a record and trace its lineage](../analytics/event-details.md).
3. **Evidence** follows, with why the rule fired.

The part's title says what was counted. **Matched events** counts records. **Matched output rows** counts the rows a summarizing query returned, for example one row per source address for a password spray rule. **Matched count** with **Unverified** means the kept evidence does not prove the number.

An Index deletes its events after its retention time. The alert keeps a copy of the newest ten events it matched, so they still open here, and the part says that it shows copies. Copies show only to people who may read the events' Index.

To see the matched records with everything around them, select **Open in Discover**. Discover opens with the query and the time window of the run that opened the alert, not the rule as it is today, so a later change to the rule does not change what you see. When those sources have changed since, the button is unavailable and says why; use **Evidence** instead. See [Search events in Discover](../analytics/discover.md).

### Why it fired

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-evidence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-evidence.webp" alt="The Evidence section of an alert with the time window the rule searched, the rule version and the query the alert fired on"></picture><figcaption><p>Why it fired</p></figcaption></figure>

1. **From**, **To** and **Window.** The stretch of time the run searched.
2. **Rule version** and **Rule revision.** Which version of the rule ran, so you can compare it with the rule today.
3. **The query the alert fired on.** The exact search the run used.

Depending on the kind of rule, Evidence shows more:

| Block | Shows |
| --- | --- |
| **Threshold** | The count the rule had to reach. |
| **First seen in** | For a rule that looks for new values: how far back it checked that the value was new. |
| **Events without** | For a rule that looks for missing activity: what stopped arriving. |
| **Fired on** | The values the alert is about, such as the user, host or address. |
| **Sequence** | For a rule that matches steps in order: when the sequence started and how long it took. |
| **Result row** | For a rule that summarizes: every column of the row that fired, such as the source address and the number of failures. |
| **Suppression** | The values that later matches are grouped under while this alert holds them back. |
| **Staged rollout** | When the alert came from a rule version that was still being tried out. |

**No evidence was captured** means the alert holds nothing beyond its matched events.

## Take the alert

1. Select **Assign to me**. You become the owner.
2. Select **Acknowledge**. The status becomes **Acknowledged** and **History** records it.

**Acknowledge** shows only while the alert is open. **Assign to me** hides when you already own the alert or when it is closed. To give the alert to somebody else, choose them in the list beside it; **Unassigned** gives it back to the queue. The person you choose is told, and must be allowed to read alerts.

## Add the alert to a case

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-add-to-case-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-add-to-case.webp" alt="The Add alert to a case sheet with the New case and Existing case tabs, the title, description and priority, and Open case and link alert"></picture><figcaption><p>Add an alert to a case</p></figcaption></figure>

1. **New case** opens a case for this alert. **Existing case** links it to a case you already have.
2. **Title** and **Description** start from the alert. Change them as you like.
3. **Priority** starts from the alert's severity. The case has the severity of its worst alert until someone chooses another one.
4. **Open case and link alert** opens the case. On **Existing case**, find the case by its number or title, then select **Link alert**. Archived and merged cases are not offered.

A message confirms the case with a **View case** link. When you add several alerts, they are linked one at a time. If one is refused, the rest wait, and the sheet shows each alert as **Linked**, **Not linked** or **Not attempted**, with the reason. See [Manage cases](cases.md).

## Close the alert

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-close-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-close.webp" alt="The Close alert dialog with the Disposition list and the Close button"></picture><figcaption><p>Close an alert</p></figcaption></figure>

1. **Disposition.** Say what the alert turned out to be, or leave **Not recorded**.
2. **Close.** The alert leaves the triage queue. Its evidence and history stay.

| Disposition | Choose it when |
| --- | --- |
| **True positive** | The activity is malicious or breaks policy. |
| **False positive** | The rule matched something it should not have. |
| **Benign (authorized activity)** | The activity is real but allowed or expected. |

Your tenant can add its own dispositions in [Atlas settings](../data-management/settings.md). Dispositions show up in the rule's quality figures, which tell you which rules need tuning. See [Tune a Detection Rule](detection-rule-tuning.md).

{% hint style="info" %}
When a rule that Forecast wrote opened the alert, the disposition also goes back to Forecast as a verdict on that intelligence. See [Working with other technologies](../working-with-other-products.md).
{% endhint %}

To bring a closed alert back, select **Reopen alert**, then **Reopen**. It returns to the triage queue with its evidence and history.

## Delete old closed alerts

Atlas keeps every alert unless your tenant chooses otherwise. To delete closed alerts after some time, open **Settings**, then **Detection**, and enter the days in **Delete closed alerts after (days, 0 keeps them)**, 90 at least. Select **Simulate** to see how many alerts the change would delete.

A deleted alert is gone for good, with its history, its copies of the events and the record of what was sent for it. The audit trail keeps how many alerts were deleted and when. These alerts stay:

* Alerts that are open or acknowledged
* Alerts in a case
* Alerts with an event in an Index under a legal hold
* Alerts that something still belongs to, for example a playbook that has not finished

## Work with Forecast

When Forecast runs in the same deployment, the alert page can check the alert's values against Forecast's intelligence and ask Forecast questions about them.

### Check the alert against Forecast intelligence

**Threat intelligence** finds the addresses, domains, links, file hashes and email addresses in the alert and lists every published Forecast indicator that matches one of them, with its severity, confidence, verdict and sharing label. **Open in Forecast** shows the indicator. **No intelligence matches** means none of the values is known to Forecast. **No observables to match** means the alert holds no such values.

### Promote values to Forecast indicators

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-promote-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-promote.webp" alt="The Promote to threat-intel indicators sheet listing a URL and its domain found in an event the alert matched, with TLP marking, Review state, Expiry and Confidence"></picture><figcaption><p>Promote values to Forecast indicators</p></figcaption></figure>

1. The values found in the alert and in the events it matched, such as a web address inside a script and its domain, each with the field it was found in. Untick the ones you do not want. Values that can never be indicators, such as private or loopback addresses, are left out.
2. **TLP marking** says who may see the indicators. It cannot be higher than what your Forecast access allows.
3. **Review state.** **Staged (review only)** waits for a reviewer in Forecast. **Published (matchable)** starts matching at once.
4. **Expiry (days)** and **Confidence.** How long the indicators live and how sure you are.
5. **Promote** creates the indicators. The message says how many were created, merged into existing ones or skipped.

### Ask Forecast about a value

<figure><picture><source srcset="../.gitbook/assets/atlas-alert-ask-forecast-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-alert-ask-forecast.webp" alt="The Ask Forecast sheet with values found in the alert to choose from, the Value and Type fields, an optional question and the Ask Forecast button"></picture><figcaption><p>Ask Forecast about a value</p></figcaption></figure>

Open **Intelligence requests** and select **Ask Forecast**.

1. Choose a value found in the alert, such as a domain, an account or a host.
2. **Value.** Or search the alert, or type any other value.
3. **Type.** Leave **Let Forecast decide**, or say what the value is.
4. **Question.** Optional. What you want to know, for the person who answers in Forecast.
5. **Ask Forecast** sends it.

Only you see the answer. The request stays on the alert: select it to read the answer, **Check for an update** while it waits, or **Send again** if it was not delivered. When nothing in the deployment answers intelligence requests, the section says so.

## Statuses

| Status | Meaning |
| --- | --- |
| **Open** | Nobody has taken it yet. In the triage queue. |
| **Acknowledged** | Someone is working on it. In the triage queue. |
| **Closed** | Finished. Evidence and history stay. **Reopen alert** makes it open again. |

**History** names who made each change: a person, **Service identity** for a change another technology made, such as Polaris writing back a status, or **Detection engine** for the run that opened the alert.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See alerts and their history | `alerts:read` |
| Acknowledge and take ownership | `alerts:ack` or `alerts:manage` |
| Close | `alerts:close` or `alerts:manage` |
| Reopen | `alerts:manage` |
| Add to a new case | `cases:read` and `cases:create` |
| Add to an existing case | `cases:read` and `cases:update` |
| Open in Discover, ask Forecast | `discover:read` |
| See Forecast matches | `forecast:read` |
| Promote values to indicators | `forecast:manage`, and `forecast:publish` to publish them at once |
| See people's names instead of **Assigned** | `users:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Alert not found** | The alert is not in the tenant you are working in. | Check the tenant in the top bar. |
| The alert changed and your action was refused | A colleague changed it after your page loaded. | Look at the updated alert, then repeat the action if it still makes sense. |
| **Acknowledge** is missing | The alert is no longer open. | Nothing to do: someone already has it, or it is closed. |
| You cannot take a closed alert | Closed alerts have no owner. | Select **Reopen alert** first. |
| **Open in Discover** is unavailable | The sources the run searched have changed since. | Read **Evidence** instead. |
| **Assignee** reads **Assigned** | You may not see people's names. | Ask for `users:read`, or read the alert's **History**. |

## Next steps

- [Manage cases](cases.md)
- [Search events in Discover](../analytics/discover.md)
- [Triage entity risk](risk.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Working with other technologies](../working-with-other-products.md)
