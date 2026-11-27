---
description: "Open a Detection Rule, save a draft version, take it through review, deploy or roll it back, retire the rule, and read its execution history."
tags: [Detection Rules, Versions, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review and deploy a Detection Rule version

Every change to a Detection Rule creates a new immutable version. The rule keeps running its deployed version until you deploy another one, so an edit never changes detection behavior by itself. This page covers the rule page, the version review workflow, retirement and the execution record.

Select a rule in **Detection Rules** to open its page (`/atlas/security/detection-rules/<rule ID>`).

## Before you begin

- `detection_rules:read` to open a rule. See [Permissions](../reference/permissions.md).
- `detection_rules:manage` to save and submit drafts, `detection_rules:approve` to approve or reject, `detection_rules:deploy` to deploy, roll back, retire, enable and disable.
- An existing rule. See [Create a Detection Rule](detection-rules.md).
- To read your realm's review policy, access to Atlas settings. See [Settings](../data-management/settings.md).

## The rule page

The header shows the rule name, the severity, **Enabled**, **Disabled** or **Retired**, and these badges where they apply:

| Badge | Meaning |
| --- | --- |
| **Draft pending** | A newer version waits for review or deployment. |
| **Pack** | A content pack installed the rule. |
| **Prebuilt** | The rule ships with Atlas. |
| **From** *producer* | The rule was created from a received detection package, for example from Forecast. |

The header actions are **Edit draft**, **Enable** or **Disable**, **Run now**, **Retire**, **Clone** and **Delete**. The Control Plane decides which are available; a disabled action shows the reason in its tooltip, such as **Deploy an approved version of this rule first.**

The band shows **Risk score**, **Last scheduled success** (with the revision it ran), **Retained executions** and **Open alerts**.

| Tab | Contents |
| --- | --- |
| **About** | **Overview** (**Author**, **Severity**, **Risk score**, **Source**, **Revision**, **Runs as**, **Created**, **Updated**), the package origin, and **Classification** with the rule's tactics, techniques and tags. **Runs as** names the execution identity, or says the rule has none. See [Enable the rule](detection-rules.md#enable-the-rule). |
| **Definition** | **Query** (Index patterns and the **StrikeQL Query**, checked against the current field catalog) and **Schedule & Thresholds** (**Rule type**, type settings, **Schedule type**, **Interval** or **Cron**, **Lookback**, **Next window**, **Max alerts / run**, **Notify on alert**, **Data view**, **Grace period**). |
| **Versions** | Version history, review, deployment, rollback, comparison and lifecycle history. |
| **Exceptions**, **Backfills**, **Gap review**, **Data coverage**, **Quality** | Tuning and recovery. See [Tune a Detection Rule](detection-rule-tuning.md). |
| **Schedule** | Scheduling delays and missed windows of this rule. |
| **Execution history** | Every retained run. |
| **Alerts** | Every alert the rule created. |

## The version lifecycle

<figure><picture><source srcset="../.gitbook/assets/atlas-rule-version-lifecycle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-rule-version-lifecycle.svg" alt="A draft is submitted for review, approved or rejected, and an approved version is deployed. Versions created by the editor, a pack, Sigma import or Forecast are deployed as written."></picture><figcaption><p>Review states of a Detection Rule version.</p></figcaption></figure>

| Review state | Meaning |
| --- | --- |
| **Draft** | Saved by an editor. It does not run. |
| **In review** | Submitted and waiting for a reviewer. |
| **Approved** | May be deployed. It stays approved after deployment. |
| **Rejected** | Terminal. Save a new draft that addresses the reason. |
| **Superseded** | Terminal. A newer draft replaced it before it was deployed. |
| **Deployed as written** | Captured from a trusted path (rule creation, a pack, Sigma import or a Forecast handoff) and deployed without review. |

<figure><picture><source srcset="../.gitbook/assets/atlas-rule-versions-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-rule-versions.png" alt="The Versions tab of a Windows pack Detection Rule with the deployed version and its review state"></picture><figcaption><p>The Versions tab of a pack rule.</p></figcaption></figure>

In the **Versions** table, **Deployed** marks the version that runs and **Pending draft** marks the open draft. **Origin** shows where a version came from, for example a pack slug and version, **Sigma import**, or **Hunt proposal** with a link to the hunt.

## Save a draft

1. Select **Edit draft**. The editor opens on the pending draft, or on the deployed version if there is no draft.
2. Change the definition.
3. Enter a **Change note** for the reviewer, up to 2,000 characters.
4. Select **Save draft**.

Saving again while a draft is pending records a new draft version and supersedes the previous one.

## Submit, approve and reject

1. On **Versions**, the banner reads **Version N is a draft**. Select **Compare with vN** to see the field-by-field changes against the deployed version.
2. Select **Submit for review**, add an optional **Note for the reviewer** and select **Submit**. The banner changes to **Version N is waiting for review**.
3. The reviewer selects **Approve** or **Reject**, enters the **Approval reason** or **Rejection reason** (required) and confirms.

By default an author may review their own version, and Atlas records it as self-approved. When the realm setting `detection_rules.require_independent_review` is on, the reviewer must be neither the author nor the submitter, and Atlas refuses a self-review with `DETECTION_RULE_REVIEW_SEPARATION`.

## Deploy a version

1. When the banner reads **Version N is approved**, select **Deploy**.
2. Read the dialog. For an existing rule it says version N replaces the deployed version; running windows finish first and unresolved retry windows stay in execution history.
3. Select **Deploy**.

An enabled rule runs the new version from its next window. A disabled rule stays disabled. A first deployment leaves the rule disabled until it has an execution identity and you enable it.

## Roll back

1. In the **Versions** table, select **Roll back** on an earlier version that was approved or deployed as written.
2. Enter the **Rollback reason** and confirm.

Rollback only returns to an earlier version. To move forward, deploy the approved pending draft instead.

## Compare versions

Under **Compare versions**, choose the **Base** and **Compared with** versions. **Changed fields** lists each **Field**, its **Area** (**Detection logic**, **Schedule**, **Alerting** or **Metadata**) and the **Before** and **After** values. **Identical definitions** means both versions run the same definition.

**Lifecycle history** records each **Draft saved**, **Submitted for review**, **Approved**, **Rejected**, **Deployed**, **Rolled back**, **Retired**, **Exception added**, **Exception revoked**, **Backfill requested** and **Backfill cancelled** event, with who did it and why.

## Retire a rule

1. Select **Retire**.
2. Enter the **Reason**, up to 2,000 characters, for example what replaces the detection.
3. Select **Retire rule**.

{% hint style="warning" %}
Retirement is permanent. The rule never runs again and cannot be enabled, edited or deployed. Its pending draft is closed and open backfills are cancelled. Versions, executions and alerts are kept. To remove them, delete the rule instead.
{% endhint %}

## Read the execution history

Each row is one window, newest first, and the row itself is the full record: selecting it opens nothing. **Window end** shows the window and whether the run was **Scheduled**, **Manual** or **Backfill**, with its revision and attempt. The other columns are **Run time**, **Duration**, **Status** (with the outcome), **Matches**, **Alerts created**, **Suppressed**, **Limited** and **Error**; hover a cut-off value to read it in full. The pager below the table moves through the retained runs, 100 per page.

| Outcome | Meaning |
| --- | --- |
| **Running** | The run is in progress. |
| **No matches** | The query matched nothing. |
| **No alert candidates** | Matches did not reach the threshold. |
| **All candidates suppressed** | The grace period suppressed every candidate. |
| **Alert limit reached** | More candidates than **Max alerts per run**. The **Limited** column counts the unpublished candidates. |
| **Alerts created** | Alerts were published. |
| **Failed** | The run failed. The **Error** column has the reason. |
| **Incomplete publication** | The run did not publish all its results. |
| **Outcome unverified** | No recognized outcome was recorded. |

A failed window shows its recovery state: **Retry after** a time, **Window recovered**, **Recovery needs review**, or **Definition changed; window retained in history**. A manual run does not close a failed scheduled window.

## Permissions

| Action | Permission |
| --- | --- |
| Open the rule, read versions and history | `detection_rules:read` |
| **Edit draft**, **Save draft**, **Submit for review**, **Clone**, **Delete** | `detection_rules:manage` |
| **Approve**, **Reject** | `detection_rules:approve` |
| **Deploy**, **Roll back**, **Retire**, **Enable**, **Disable** | `detection_rules:deploy` |
| **Run now** | `detection_rules:run` |

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| `DETECTION_RULE_REVIEW_SEPARATION` | The realm requires an independent reviewer and you authored or submitted the version. | Ask another reviewer with `detection_rules:approve`. |
| `VALIDATION_001`: the draft has no changes from the version it was opened from | The draft is identical to its base. | Change the definition before saving. |
| `CONFLICT`: only the rule's pending draft can be submitted for review; reload the versions | The version is no longer the pending draft. | Reload **Versions**. |
| `CONFLICT`: version N is in_review; only an approved version can be deployed | The version is not approved yet. | Approve it first. |
| `CONFLICT`: wait for the running or recovering window, or disable the rule before deploying | A window is running or being retried. | Wait for it to finish, or disable the rule. |
| `CONFLICT`: version N was never approved or deployed; it cannot be rolled back to | The target version was never approved. | Choose an approved or deployed-as-written version. |
| `CONFLICT`: the rule changed after this view loaded. Reload it before deploying; this request changed nothing | Someone changed the rule. | Reload the page. |
| **This rule is retired; it never runs again and its history is read-only.** | The rule is retired. | Clone it to start a new rule. |
| `NOT_FOUND`, or **Detection rule not found** | The rule was deleted or belongs to another realm. | Return to **Detection Rules**. |

## Next steps

- [Tune a Detection Rule](detection-rule-tuning.md)
- [Create a Detection Rule](detection-rules.md)
- [Investigate and close an alert](alerts.md)
