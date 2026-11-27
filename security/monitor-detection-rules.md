---
description: "Read the Detection Rules list, filter and sort it on the server, check each rule's health and last response, and run, enable, disable, clone or delete rules in bulk."
tags: [Detection Rules, Health, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Monitor and manage Detection Rules

**Detection Rules** lists every Detection Rule in your realm with its execution health, so you can see at a glance which rules are running on schedule, which failed and which were never deployed. This page explains the list, its states and the actions you can take from it.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`).

<figure><picture><source srcset="../.gitbook/assets/atlas-detection-rules-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-detection-rules.png" alt="The Detection Rules table with Windows pack rules, their severity, status, health and last response"></picture><figcaption><p>Detection Rules with the rules installed by the Windows pack.</p></figcaption></figure>

## Before you begin

- `detection_rules:read` to view the list. `detection_rules:manage` to create, edit, clone and delete rules, `detection_rules:deploy` to enable or disable them, `detection_rules:run` for **Run now**. See [Permissions](../reference/permissions.md).
- Detection Rules, created by you or installed by a pack. See [Create a Detection Rule](detection-rules.md) and [Install a pack](../data-ingest/packs.md).

## Read the list

**Import Sigma rules** and **Create rule** are in the page header. The counters show **Total rules**, **Enabled**, **Open alerts** and **Critical alerts**. Below them, the **MITRE ATT&CK coverage** matrix places every rule of the realm under its tactics and techniques. See [Read MITRE ATT&CK coverage](mitre-coverage.md).

| Column | Shows |
| --- | --- |
| **Rule name** | The name, the **Pack** or **Prebuilt** badge, a **Recall requested** badge, and the tags. |
| **Severity** | `critical`, `high`, `medium`, `low` or `info`. |
| **Risk** | The risk score, 0 to 100, copied to every alert. |
| **Status** | **Enabled**, **Disabled** or **Retired**, and **Draft pending** when a newer version waits for review or deployment. |
| **Health** | The scheduler's state for the deployed revision. |
| **Last response** | The outcome of the last run of the current revision. |
| **Last run** | When the last scheduled window completed, or **Never**. |
| **ATT&CK** | The rule's technique IDs, from its techniques and technique tags such as `attack.t1558.003`; the tactics it states when it has no technique; or **None**. Hover the cell for the technique names. |

The Control Plane filters, searches, sorts and pages the whole list, so every page and every filter covers all rules of the realm:

| Control | Behavior |
| --- | --- |
| **Search name, description or tags** | Matches the text anywhere in a rule's name, description or tags, ignoring case. `%` and `_` match themselves. At most 200 characters. |
| **Severity** | **Critical**, **High**, **Medium**, **Low**, **Info**. |
| **Status** | **Enabled**, **Disabled**, **Retired**. A retired rule counts as **Retired** whatever its enabled flag. |
| **Health** | **Failed**, **Gaps or warnings**, **Never run**, **Schedule current**, **Disabled**: the states of the **Health** column below, judged by the Control Plane when the page loads. |
| **Recall** | **Recall requested**, **No recall requested**. |
| Column headers | Select **Rule name**, **Severity**, **Risk**, **Status**, **Health**, **Last response** or **Last run** to sort; select it again to reverse. **Severity** sorts by weight (critical first), **Health** and **Last response** put the worst first. Rules that tie are ordered by name. The default order is severity, critical first. |
| Pager | 50 rules per page by default (25, 50 or 100). |

Each filter is a checklist with every value ticked, so the list starts with every rule. Untick values to narrow it, or select **Show all** in the filter to tick them all again. The visible page reloads every minute and when you return to the browser tab.

## Review detection health

Open **Detection Rules → Detection health** to trace a failure or a coverage issue to its source.

| Section | What to do |
| --- | --- |
| **Data readiness** | Open an affected collection or coverage dependency. Read its assessment scope and evidence window before deciding whether it covers the source or rule you are investigating. |
| **Failed detection windows** | Select a scheduled or backfill failure from the last 24 hours to open the rule's **Gap review** with the original execution and time range. Review its recovery before requesting a backfill. |
| **Detection quality findings** | Review the last 30 days of outcomes, coverage and execution. Open a finding to reach the rule's **Quality**, **Coverage** or **Schedule** view. These findings require alert read access as well as rule read access. |

To investigate a degraded source, open **Data Ingest → Sources** and select the affected source. [Configure sources](../data-ingest/sources.md)

## Health states

| Health | Meaning |
| --- | --- |
| **Schedule current** | The current revision completed its last scheduled window on time. This confirms execution, not source freshness or detection effectiveness. |
| **Awaiting scheduled success** | The current revision has no completed scheduled window yet. Manual runs and older revisions do not count. |
| **Catch-up pending** | The next scheduled window is overdue. The cell shows how far behind, for example **behind 4m**. This measures scheduling delay, not missing events. |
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

## Act on rules

Select a rule to open its page, where the header offers **Edit draft**, **Enable** or **Disable**, **Run now**, **Retire**, **Clone** and **Delete**. See [Review and deploy a Detection Rule version](detection-rule-details.md).

To act on several rules, select their check boxes. The bar above the table offers:

| Bulk action | Effect |
| --- | --- |
| **Enable** or **Disable** | Starts or stops the schedule of each selected rule. **Disable** asks for confirmation because it opens a detection coverage gap. |
| **Run now** | Queues an immediate run of each deployed version. A manual run does not close a failed scheduled window. |
| **Clone** | Creates a disabled custom rule named `[Copy] <rule name>` with the same definition. The copy has no execution identity. |
| **Delete selected** | Deletes the rules, their executions and open alerts after confirmation. A pack may protect its rules. |

One message reports how many succeeded and how many failed, for example a protected pack rule. The selection stays while you page and clears when you change the search, a filter, the sort or the page size.

{% hint style="warning" %}
**Delete** removes the rule's execution history and open alerts. To stop a rule for good and keep its record, use **Retire** on the rule page instead. See [Review and deploy a Detection Rule version](detection-rule-details.md).
{% endhint %}

## Rules from packs

A pack installs its Detection Rules with the **Pack** badge. The Windows pack (`windows-security-ingest`, version 1.7.2) ships 80 rules, and the Linux SSH authentication pack (`linux-ssh`, version 1.4.1) ships 19. Pack rule queries contain `_index = "${index}"`. The installer replaces `${index}` with the Index you chose, so the query on the rule page already names it, for example `_index = "windows"`. To change a pack rule, use **Edit draft** or **Clone**. See [Install a pack](../data-ingest/packs.md).

## Detection packages from Forecast

**Received detection packages** at the bottom of the page lists detection content Forecast delivered to Atlas:

| Outcome | Meaning |
| --- | --- |
| **New disabled draft rule** | The package created a new, disabled rule whose first version is a draft. |
| **Draft version on an existing rule** | The package added a draft version to a rule it targets. |
| **Recalled \| rule retired** | Forecast recalled the package, and the new rule was retired. |
| **Recalled \| draft version withdrawn** | Forecast recalled the package, and the draft version was withdrawn. |

A live rule whose package Forecast withdrew shows **Recall requested**, with the recall reason in its tooltip. Review whether it should keep running. Select a package to see its **Package SHA-256**, the **Draft version** and the **Producer test cases**. Test the draft before you approve it. See [Working with other products](../working-with-other-products.md).

## Import Sigma rules

**Import Sigma rules** translates Sigma YAML to StrikeQL, shows each rule's query or the reason it was not translated, and imports the translated rules as disabled Detection Rules. Their versions show the origin **Sigma import**. See [Import Sigma rules](import-sigma-rules.md).

## Permissions

| Action | Permission |
| --- | --- |
| View the list and the received packages | `detection_rules:read` |
| **Create rule**, **Edit draft**, **Clone**, **Delete**, **Delete selected** | `detection_rules:manage` |
| **Enable**, **Disable** | `detection_rules:deploy` |
| **Run now** | `detection_rules:run` |
| **Import Sigma rules** and its preview | `sigma:translate` |
| Import the previewed Sigma rules | `sigma:import` |

A control you lack the permission for is disabled, and its tooltip names the permission, for example **Requires the detection_rules:run permission.** A retired rule's actions show **This rule is retired; it never runs again and its history is read-only.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **No detection rules** | The realm has no rules. | Create a rule or install a pack. |
| **No rules match** | The search or filters exclude every rule. | Change the search, or select **Show all** in each filter. |
| `VALIDATION_001`: severity must list `critical`, `high`, `medium`, `low` or `info` | A request named a filter value the list does not know. The same applies to `status`, `health`, `recall`, `sort` and `order`. | Use the values listed above. |
| **Rule statistics are unavailable right now.** | The statistics request failed. | Retry. If it persists, check `detection_rules:read`. |
| A bulk action reports **N succeeded, M failed** | Some rules refused the action, for example a protected pack rule. | Open the failed rules to read the reason. |
| `VALIDATION_001`: disable the policy before deleting a prebuilt rule | The prebuilt rule is enabled. | Disable it, then delete it. |
| **Failed** health | The last run of the current revision failed. | Open the rule's **Execution history**. See [Review and deploy a Detection Rule version](detection-rule-details.md). |
| **Retry pending** or **Recovery held** | A scheduled window failed. | Select the failed window under **Detection health** to open **Gap review**. See [Tune a Detection Rule](detection-rule-tuning.md). |

## Next steps

- [Create a Detection Rule](detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
