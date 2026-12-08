---
description: "Read the Detection Rules list and its health, filter it, act on several rules at once, and use Detection health to fix what keeps rules from detecting, cause by cause."
tags: [Detection Rules, Health, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Monitor and manage Detection Rules

**Detection Rules** lists every Detection Rule of your realm with its health, so you can see which rules run on schedule, which failed and which never ran. **Detection health** gathers what keeps rules from detecting by cause, such as a field missing from events, and says what fixes each cause.

| You want to | Read |
| --- | --- |
| See your rules and how they run | [Read the list](#read-the-list) |
| Narrow the list | [Filter and sort](#filter-and-sort) |
| Enable, disable or retire several rules | [Act on rules](#act-on-rules) |
| Find out why rules do not detect | [Fix degraded rules in Detection health](#fix-degraded-rules-in-detection-health) |
| Understand a health state | [Health states](#health-states) |

Open **Security Operations**, then **Detection Rules**.

## Read the list

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-list.webp" alt="The Rules tab of Detection Rules with Import Sigma rules, Create rule, the Workflow filter, and rules with their severity, risk, status, health, last response and last run"></picture><figcaption><p>Detection Rules</p></figcaption></figure>

1. **Rules** lists every rule. **ATT&CK coverage** shows which MITRE ATT&CK techniques your rules cover (see [Read MITRE ATT&CK coverage](mitre-coverage.md)), and **Detection health** what keeps rules from detecting.
2. **Import Sigma rules** turns Sigma rules into Detection Rules. See [Import Sigma rules](import-sigma-rules.md).
3. **Create rule** writes a new rule. See [Create a Detection Rule](detection-rules.md).
4. **Workflow** shows one queue at a time. See [Filter and sort](#filter-and-sort).
5. **Status.** **Enabled**, **Disabled** or **Retired**. **Draft pending** says a newer version waits for review or deployment, and **Recall requested** that the producer withdrew the package behind the rule.
6. **Health.** Whether the deployed version runs on schedule, and how far behind it runs. See [Health states](#health-states).
7. **Last response.** What the last run of the deployed version found. See [Last response](#last-response).

Select a rule to open its page. See [Review and deploy a Detection Rule version](detection-rule-details.md). The other columns show the **Risk** score copied to every alert, the **Last run**, the **Origin** (**Custom**, **Pack**, **Prebuilt** or **Sigma**), the rule's **ATT&CK** techniques and its **Tags**. The list reloads every minute and when you come back to the browser tab.

## Filter and sort

Atlas filters, searches and sorts the whole list, so every page covers every rule of the realm. **Search name, description or tags** finds a rule by any part of its name, description or tags.

| Filter | Shows |
| --- | --- |
| **Workflow** | One queue: **Active** (deployed rules that run on their schedule), **Drafts**, **Awaiting review**, **Degraded coverage**, **Schedule gaps**, **Quality debt** or **Retired**. |
| **Severity** | **Critical**, **High**, **Medium**, **Low**, **Info**. |
| **Status** | **Enabled**, **Disabled**, **Retired**. |
| **Health** | **Failed**, **Gaps or warnings**, **Never run**, **Schedule current**, **Disabled**. |
| **Data coverage** | **Live**, **Degraded**, **Blind**, **Unknown**, **Pending**, **Not running**. See [Watch the rule's data requirements](detection-rule-tuning.md#watch-the-rules-data-requirements). |
| **Origin** | **Custom**, **Pack**, **Prebuilt**, **Sigma**. |
| **Recall** | **Recall requested**, **No recall requested**. |

Each filter starts with every value ticked. Untick values to narrow the list, or select **Show all** to tick them all again. **Quality debt** is listed only when you may read alerts. Select a column header such as **Severity**, **Health** or **Last run** to sort by it, and again to reverse the order. The list starts with the most severe rules first. The filters stay in the page address, so a link to the page keeps them.

## Act on rules

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-bulk.webp" alt="Three Detection Rules selected, with Enable, Disable, Retire, Run now, Clone and Delete selected in the bar above the table"></picture><figcaption><p>Act on several rules</p></figcaption></figure>

Select the check boxes of the rules, then choose an action in the bar above the table:

1. **Disable**, **Enable** and **Retire** open a sheet that lists the selected rules with their **Current status**. Select the button at its foot, for example **Enable 3 rules**. **Retire** also needs a **Retirement reason**.
2. **Delete selected** deletes the rules after you confirm.

**Run now** runs each deployed version once, now, and **Clone** creates a disabled custom copy of each rule.

After **Enable**, **Disable** or **Retire**, the sheet becomes **Rule command results**, with each rule's outcome and reason. A rule that changed since you selected it is left as it is. A command takes at most 100 rules. The selection stays while you page, and clears when you change the search, a filter or the sort.

To act on one rule, open it and use the buttons on its page. See [Review and deploy a Detection Rule version](detection-rule-details.md).

{% hint style="warning" %}
**Delete selected** removes the rules with their executions and open alerts. To stop a rule for good and keep its record, retire it instead.
{% endhint %}

## Fix degraded rules in Detection health

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-health-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-health.webp" alt="The Detection health tab listing what keeps Detection Rules from detecting, by cause, with what it affects, what is wrong and the rules affected"></picture><figcaption><p>Detection health</p></figcaption></figure>

1. **Detection health** reads the coverage checks of running rules, the data readiness of sources and Indexes, the windows that failed in the last 24 hours and the quality findings of the last 30 days, and folds them into causes.
2. **Cause** shows only one cause.
3. **Cause.** What keeps the rules from detecting. A field missing from events shows once with every rule it affects, instead of once per rule.
4. **Affects.** The field, Index, source, event type or rule the cause is about.
5. **What is wrong.** What Atlas found, for example **Not present in any event in the last 15 min**.
6. **Rules.** The rules it affects.
7. **Latest failed window.** For a failed run, the window that was not searched.

**Search causes, fields, Indexes and rules** finds a row by any of its values. Causes that stop detection outright come first. The page reads everything again every minute.

Select a row to see what fixes it:

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-health-cause-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-health-cause.webp" alt="A field missing from events open in its sheet with what is wrong, what fixes it, the rules it affects and the button that opens the place to fix it"></picture><figcaption><p>One cause and its fix</p></figcaption></figure>

1. **What is wrong.** What Atlas found, in full.
2. **What to fix.** What to change, and where.
3. **Rules affected.** Each rule with its own check. Select a rule to open it.
4. The button at the foot opens the place to fix it, for example **Open Packs**, **Open Collection** or **Open Indexes**.

| Cause | What fixes it |
| --- | --- |
| **Failed executions** | A scheduled or backfill window failed in the last 24 hours, so it was not searched. Open the rule's gap review, read the error, then retry or backfill the window. |
| **Silent or paused sources** | A source is paused, quarantined, degraded or has not delivered a first event. Open the source to resume collection or resolve its health issue. |
| **Indexes without data** | No event reached the Index within the rules' freshness window. Check the sources that write to it, or edit the rule to read an Index that receives the data. |
| **Fields missing from events** | Events arrive, but none carries the field. Install or update the pack that parses it, check the source's parser, or edit the rules to use the field your data carries. |
| **Event types not seen** | No event of the type arrived. Enable the collection that produces it, for example a Windows channel or audit policy. |
| **Dependency rules not completing** | The rule reads the output of another rule that has not completed a window recently. Fix that rule first. |
| **Index retention too short** | The Index keeps data for less time than the rule looks back. Raise the Index retention, or shorten the lookback. |
| **Runs behind schedule** | The rule has not run on schedule. Check its schedule, and whether the access recorded when it was enabled still holds. |
| **Coverage not established** | No current coverage check exists for the rule. Open the rule's data coverage and check it. |
| **Quality findings** | Analyst outcomes show the rule needs tuning: it is noisy, imprecise, never fires or is stale. See [Tune from analyst outcomes](detection-rule-tuning.md#tune-from-analyst-outcomes). |
| **Other data requirements** | A declared data requirement is not met. Open the rule's data coverage to see it. |

A note above the table says when you see less than everything, for example **Sources are not named: that needs the collector_sources:read permission.** When nothing needs attention, the page shows **No degraded Detection Rules**.

## Health states

| Health | Meaning |
| --- | --- |
| **Schedule current** | The deployed version completed its last scheduled window on time. This confirms the run, not that data arrives or that the rule detects well. |
| **Awaiting scheduled success** | The deployed version has not completed a scheduled window yet. Manual runs do not count. |
| **Catch-up pending** | The next scheduled window is overdue. |
| **Alert limit reached** | The last run found more candidates than **Max alerts per run**. |
| **Warning**, **Outcome unverified**, **Unscheduled**, **Execution time unverified** | The last run or the schedule needs a look. Point at the cell for the detail. |
| **Failed** | The last run reported an error. Point at the cell to read it. |
| **Retry pending**, **Recovery held** | A scheduled window failed. Atlas retries it after a delay, or holds it until someone reviews it. |
| **Disabled** | The rule is off. |

## Last response

| Last response | Meaning |
| --- | --- |
| **Alerts created** | The run matched and created alerts. |
| **No matches** | The query matched nothing. |
| **No alert candidates** | The query matched, but no group reached the threshold. |
| **Suppressed** | The grace period suppressed every candidate. |
| **Warning**, **Failed** | The run warned or failed. Point at the badge for the error. |
| **Not run yet** | The deployed version has not run. |

## Rules from packs

A pack installs its rules with the origin **Pack**, for example the Windows pack and the Linux SSH authentication pack. Its rules read the Index you chose when you installed the pack. A pack rule changes only with its pack: to adapt one, open it and select **Clone as draft**. See [Install a pack](../data-ingest/packs.md).

A rule that Forecast delivered keeps its package origin. When Forecast withdraws the package of a live rule, the rule shows **Recall requested**: decide whether it should keep running. See [Working with other products](../working-with-other-products.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See the list and Detection health | `detection_rules:read` |
| See **Quality debt** and quality findings | `alerts:read` |
| See source names on Detection health | `collector_sources:read` |
| Create, clone or delete rules | `detection_rules:manage` |
| Enable, disable or retire rules | `detection_rules:deploy` |
| **Run now** | `detection_rules:run` |
| Check Sigma rules | `sigma:translate` |
| Import Sigma rules | `sigma:import` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No detection rules** | The realm has no rules yet. | Create a rule, import Sigma rules, or install a pack. |
| **No rules match** | The search or filters leave out every rule. | Select **Clear filters**, or **Show all** in each filter. |
| **Select up to 100 rules.** | A command takes at most 100 rules. | Select fewer rules. |
| **Enter a retirement reason.** | **Retire** needs a reason. | Fill in **Retirement reason**. |
| A rule shows as failed in **Rule command results** | It refused the command, for example because it has no deployed version, or it changed after you selected it. | Read its reason, reload the list and try again. |
| **Detection rule read access is required** | You may not read Detection Rules. | Ask an administrator for `detection_rules:read`. |
| **Coverage checks could not be read**, **Failed executions could not be read** | Part of Detection health did not load. The other causes still show. | Select **Retry** under the message. |

## Next steps

- [Create a Detection Rule](detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Import Sigma rules](import-sigma-rules.md)
