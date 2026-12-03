---
description: "Read the Detection Rules list, filter and sort it on the server, act on rules in bulk, and use Detection health to fix degraded rules by cause."
tags: [Detection Rules, Health, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Monitor and manage Detection Rules

**Detection Rules** lists every Detection Rule in your realm with its execution health, so you can see which rules run on schedule, which failed and which were never deployed. **Detection health** groups the rules that need attention by cause, such as a missing field or a silent source, and says what fixes each cause.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`).

<figure><picture><source srcset="../.gitbook/assets/atlas-detection-rules-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-detection-rules.png" alt="The Detection Rules table with Windows pack rules, their severity, status, health, origin, ATT&CK techniques and tags"></picture><figcaption><p>Detection Rules with the rules installed by the Windows pack.</p></figcaption></figure>

## Before you begin

- `detection_rules:read` to view the list and Detection health. `detection_rules:manage` to create, edit, clone and delete rules, `detection_rules:deploy` to enable, disable or retire them, `detection_rules:run` for **Run now**. See [Permissions](../reference/permissions.md).
- `alerts:read` to see quality findings and the **Quality debt** queue. `collector_sources:read` to see source names on Detection health.
- Detection Rules, created by you or installed by a pack. See [Create a Detection Rule](detection-rules.md) and [Install a pack](../data-ingest/packs.md).

## Read the list

The page header holds **Detection health**, **Import Sigma rules** and **Create rule**. The counters show **Total rules**, **Enabled**, **Open alerts** and **Critical alerts**.

Below the counters, **MITRE ATT&CK coverage** is collapsed to one summary line, for example **42 techniques mapped | 30 live | 8 degraded | 4 blind**. Select **Show matrix** to open the matrix and **Hide matrix** to close it. The Console remembers your choice in this browser. See [Read MITRE ATT&CK coverage](mitre-coverage.md).

| Column | Shows |
| --- | --- |
| **Rule name** | The rule name. |
| **Severity** | `critical`, `high`, `medium`, `low` or `info`. |
| **Risk** | The risk score, 0 to 100, copied to every alert. |
| **Status** | **Enabled**, **Disabled** or **Retired**, with **Draft pending** when a newer version waits for review or deployment, and **Recall requested** when the producer withdrew the package behind the rule. Hover **Recall requested** to read the recall reason. |
| **Health** | The scheduler's state for the deployed revision, and how far behind schedule it runs, for example **behind 4m**. |
| **Last response** | The outcome of the last run of the current revision. |
| **Last run** | When the last scheduled window completed, or **Never**. |
| **Origin** | **Custom**, **Pack**, **Prebuilt** or **Sigma**. |
| **ATT&CK** | The rule's technique IDs, or the tactics it states when it maps no technique, or **None**. |
| **Tags** | The rule's tags, or **None**. |

Select a row to open the rule page. See [Review and deploy a Detection Rule version](detection-rule-details.md).

## Filter, search and sort

The Control Plane filters, searches, sorts and pages the whole list, so every page and every filter covers all rules of the realm.

| Control | Behavior |
| --- | --- |
| **Search name, description or tags** | Matches the text anywhere in a rule's name, description or tags, ignoring case. `%` and `_` match themselves. At most 200 characters. |
| **Workflow** | One queue at a time: **Active**, **Drafts**, **Awaiting review**, **Degraded coverage**, **Schedule gaps**, **Quality debt** or **Retired**. **Quality debt** reads alert outcomes and is listed only with `alerts:read`. |
| **Severity** | **Critical**, **High**, **Medium**, **Low**, **Info**. |
| **Status** | **Enabled**, **Disabled**, **Retired**. A retired rule counts as **Retired** whatever its enabled flag. |
| **Health** | **Failed**, **Gaps or warnings**, **Never run**, **Schedule current**, **Disabled**: the states of the **Health** column, judged by the Control Plane when the page loads. |
| **Data coverage** | **Live**, **Degraded**, **Blind**, **Unknown**, **Pending**, **Not running**. |
| **Origin** | **Custom**, **Pack**, **Prebuilt**, **Sigma**. |
| **Recall** | **Recall requested**, **No recall requested**. |
| Column headers | Select **Rule name**, **Severity**, **Risk**, **Status**, **Health**, **Last response** or **Last run** to sort; select it again to reverse. **Severity** sorts by weight, **Health** and **Last response** put the worst first. The default order is severity, critical first. |

Each multi-value filter is a checklist that starts with every value ticked, so the list starts with every rule. Untick values to narrow it, or select **Show all** in the filter to tick them all again. When the filters exclude every rule, **No rules match** offers **Clear filters**. The filters live in the page address, so a link to the page keeps them.

The table shows 10 rules per page by default; choose 10, 25, 50 or 100 in **Rows per page**. Move with **First page**, **Previous page**, **Next page** and **Last page**; the pager shows **Page X of Y**. The visible page reloads every minute and when you return to the browser tab.

## Act on rules

Each row has icon actions: **Run now**, **Edit draft**, **Enable** or **Disable**, **Clone** and **Delete**. **Disable** and **Delete** ask for confirmation. A disabled action names the permission or reason in its tooltip, for example **Requires the detection_rules:run permission.** or **This rule is retired; it never runs again and its history is read-only.**

To act on several rules, select their check boxes. The bar above the table offers:

| Bulk action | Effect |
| --- | --- |
| **Enable**, **Disable**, **Retire** | Opens a sheet that lists the selected rules with their **Current status** and **Revision**. Each rule changes against the revision shown; a rule that changed since is reported and left as it is. **Retire** needs a **Retirement reason** and permanently stops the rules while keeping their history. At most 100 rules per command. |
| **Run now** | Queues an immediate run of each deployed version. A manual run does not close a failed scheduled window. |
| **Clone** | Creates a disabled custom rule with the same definition for each selected rule. The copy has no execution identity. |
| **Delete selected** | Deletes the rules, their executions and open alerts after confirmation. A pack may protect its rules. |

After **Enable**, **Disable** or **Retire**, the sheet becomes **Rule command results**: a line such as **12 changed | 1 unchanged | 2 failed.** and a table with each rule's **Outcome**, **Code** and **Reason**. Rules that failed keep their previous state. Select a row to open that rule.

**Run now**, **Clone** and **Delete selected** report in one message how many rules succeeded and how many failed. The selection stays while you page and clears when you change the search, a filter, the sort or the page size.

{% hint style="warning" %}
**Delete** removes the rule's execution history and open alerts. To stop a rule for good and keep its record, use **Retire** instead.
{% endhint %}

## Fix degraded rules in Detection health

Select **Detection health** in the page header (`/atlas/security/detection-rules?tab=health`). The page reads the coverage checks of running rules, the data readiness of sources and Indexes, the failed windows of the last 24 hours and, with `alerts:read`, the quality findings of the last 30 days. It folds them into causes, so a field missing from events appears once with every rule it affects, instead of once per rule.

The first card, **Rules need attention**, counts the distinct rules across all causes. Each other card names a cause and its rule count; select it to jump to that cause. The page reads everything again every minute.

| Cause | What fixes it |
| --- | --- |
| **Failed executions** | A scheduled or backfill window failed in the last 24 hours, so it was not searched. Open the rule's execution gap, read the error, then retry or backfill the window. |
| **Silent or paused sources** | A source is paused, quarantined, degraded or has not delivered a first event. Open the source to resume collection or resolve its health issue. |
| **Indexes without data** | No event reached the Index within the rules' freshness window. Check the sources that write to it, or edit the rule to read an Index that receives the data. |
| **Fields missing from events** | Events arrive, but none carries the field. Install or update the pack that parses it, check the source's parser, or edit the rules to use the field your data carries. |
| **Event types not seen** | No event of the type arrived. Enable the collection that produces it, for example a Windows channel or audit policy. |
| **Dependency rules not completing** | The rule reads the output of another rule that has not completed a window recently. Fix the dependency rule first. |
| **Index retention too short** | The Index keeps data for less time than the rule looks back. Raise the Index retention or shorten the lookback. |
| **Runs behind schedule** | The rule has not run on schedule. Check its execution identity and schedule. |
| **Coverage not established** | No current coverage check exists, so Atlas cannot say whether the data arrives. Open the rule's coverage and refresh it. |
| **Quality findings** | Analyst outcomes show the rule needs tuning: **Noisy outcomes**, **Low precision**, **Never fired** or **Stale definition**. |
| **Other data requirements** | A declared data requirement is not met. Open the rule's coverage to see it. |

Causes that stop detection outright come first. Each cause section shows how many rules and targets it affects, the fix, and buttons such as **Open Sources**, **Open Indexes** or **Open Packs**.

- When a cause names rules, its table lists **Rule** and **What happened**; select a row to open the rule at the right view. **Failed executions** adds **Latest failed window**.
- When a cause names a field, event type, Index, source or finding, its table lists that target, **What is wrong**, **Rules affected** and **Rules**. Select a row to open a sheet with **What is wrong**, **What to fix** and the rules it affects, each with its own check. The sheet's primary button opens the place to fix it, for example the source or the Index.

Notes under the causes say what limits the view, for example **Sources are not named: that needs the collector_sources:read permission.** or **Quality findings are not shown: they need the alerts:read permission.** The page lists at most 2,000 rules that need attention and the latest 500 failed windows, and says so when it reaches either bound. When nothing needs attention, it shows **No degraded Detection Rules**.

## Health states

| Health | Meaning |
| --- | --- |
| **Schedule current** | The current revision completed its last scheduled window on time. This confirms execution, not source freshness or detection effectiveness. |
| **Awaiting scheduled success** | The current revision has no completed scheduled window yet. Manual runs and older revisions do not count. |
| **Catch-up pending** | The next scheduled window is overdue. This measures scheduling delay, not missing events. |
| **Alert limit reached** | The last run found more candidates than **Max alerts per run**. |
| **Warning**, **Outcome unverified**, **Unscheduled**, **Execution time unverified** | The last run or the schedule needs review. Hover the cell for the detail. |
| **Failed** | The last run of the current revision reported an error. Hover the cell to read it. |
| **Retry pending** or **Recovery held** | A scheduled window failed. It is retried after a delay, or held until someone reviews it. |
| **Disabled** | The rule is off. |

## Last response

| Last response | Meaning |
| --- | --- |
| **Alerts created** | The run matched and published alerts. |
| **No matches** | The query matched nothing. |
| **No alert candidates** | The query matched, but no group reached the threshold. |
| **Suppressed** | Every candidate was suppressed by the grace period. |
| **Warning** or **Failed** | The run warned or failed. Hover the badge for the error. |
| **Not run yet** | The current revision has not run. |

## Rules from packs

A pack installs its Detection Rules with the origin **Pack**, for example the Windows pack (`windows-security-ingest`) and the Linux SSH authentication pack (`linux-ssh`). Pack rule queries contain `_index = "${index}"`. The installer replaces `${index}` with the Index you chose, so the query on the rule page already names it, for example `_index = "windows"`. To change a pack rule, use **Edit draft** or **Clone**. See [Install a pack](../data-ingest/packs.md).

A rule that Forecast delivered keeps its package origin on the rule page. When Forecast withdraws the package of a live rule, the rule shows **Recall requested**. Review whether it should keep running. See [Working with other products](../working-with-other-products.md).

## Permissions

| Action | Permission |
| --- | --- |
| View the list and Detection health | `detection_rules:read` |
| **Quality debt** queue, quality findings on Detection health | `alerts:read` |
| Source names on Detection health | `collector_sources:read` |
| **Create rule**, **Edit draft**, **Clone**, **Delete**, **Delete selected** | `detection_rules:manage` |
| **Enable**, **Disable**, **Retire** | `detection_rules:deploy` |
| **Run now** | `detection_rules:run` |
| **Import Sigma rules** and its check | `sigma:translate` |
| Import the checked Sigma rules | `sigma:import` |

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **No detection rules** | The realm has no rules. | Create a rule, import Sigma rules, or select **Open Packs** and install a pack. |
| **No rules match** | The search or filters exclude every rule. | Select **Clear filters**, or **Show all** in each filter. |
| `VALIDATION_001`: severity must list `critical`, `high`, `medium`, `low` or `info` | A request named a filter value the list does not know. The same applies to `status`, `health`, `coverage`, `source`, `sort` and `order`. | Use the values listed above. |
| `VALIDATION_001`: Unknown detection rule workflow. | A link named a workflow queue that does not exist. | Choose a queue in **Workflow**. |
| **Rule statistics are unavailable right now.** | The statistics request failed. | Retry. If it persists, check `detection_rules:read`. |
| **The coverage summary is unavailable. Open to retry.** | The ATT&CK coverage summary did not load. | Select **Show matrix**, then **Try again**. |
| **Select up to 100 rules.** | A bulk command carries at most 100 rules. | Select fewer rules. |
| **Enter a retirement reason.** | **Retire** needs a reason. | Enter the **Retirement reason**. |
| A rule reports `failed` in **Rule command results** | The rule refused the command, for example `deploy a version of this rule before enabling it`, or it changed after you selected it. | Read the **Code** and **Reason**, reload the rule and try again. |
| `VALIDATION_001`: disable the policy before deleting a prebuilt rule | The prebuilt rule is enabled. | Disable it, then delete it. |
| **Detection rule read access is required** on Detection health | Your role lacks `detection_rules:read`. | Ask an administrator for the permission. |
| **Coverage checks could not be read**, **Failed executions could not be read** | One of the Detection health reads failed. The other causes still show. | Select **Retry** in the message. |

## Next steps

- [Create a Detection Rule](detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Import Sigma rules](import-sigma-rules.md)
