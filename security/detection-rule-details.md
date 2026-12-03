---
description: "Open a Detection Rule, save a draft version, take it through review, deploy or roll it back, retire the rule, and read its execution history."
tags: [Detection Rules, Versions, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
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

The header shows the rule name and description, with a breadcrumb back to **Detection Rules**. Its actions are **Edit draft**, **Enable** or **Disable**, **Run now** and the **More rule actions** menu with **Clone as draft**, **Retire rule** and **Delete rule**. The Control Plane decides which are available; a disabled action shows the reason, such as **Deploy an approved version of this rule first.** or **Configure an execution service account for this rule first.**

Under the header, the rule state shows **Severity**, **Status** (**Enabled**, **Disabled** or **Retired**), **Pending draft** and **Source**: **Installed by a content pack**, **Prebuilt**, **From** and the producer for a rule created from a received detection package (for example from Forecast), or the origin such as `custom` or `sigma`.

The rule workspace groups its views in four areas:

| Area | Views |
| --- | --- |
| **Overview** | The execution trend and **Rule details** (**Author**, **Risk score**, **Revision**, **Runs as**, **Created** and the rest), with the investigation guide, recommended actions, references and tags. **Runs as** names the execution identity, or says the rule has none. See [Enable the rule](detection-rules.md#enable-the-rule). |
| **Definition** | **Detection logic** (the Index patterns and the StrikeQL query, checked against the current field catalog, with the rule type, schedule and thresholds), **Test**, **Exceptions** and **Versions** (version history, review, deployment, rollback, comparison and lifecycle history). |
| **Operations** | **Execution history** (every retained run), **Schedule** (scheduling delays and missed windows), **Gap review**, **Backfills** and **Action delivery**. |
| **Detection results** | **Data coverage**, **Alerts** (every alert the rule created) and **Quality**. |

For **Exceptions**, **Backfills**, **Gap review**, **Data coverage** and **Quality**, see [Tune a Detection Rule](detection-rule-tuning.md).

## The version lifecycle

<figure><picture><source srcset="../.gitbook/assets/atlas-rule-version-lifecycle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-rule-version-lifecycle.svg" alt="A draft is submitted for review, approved or rejected, and an approved version is deployed. Versions created by the editor, a pack or Forecast are deployed as written, and so are Sigma imports when the realm exempts them from review."></picture><figcaption><p>Review states of a Detection Rule version.</p></figcaption></figure>

| Review state | Meaning |
| --- | --- |
| **Draft** | Saved by an editor. It does not run. |
| **In review** | Submitted and waiting for a reviewer. |
| **Approved** | May be deployed. It stays approved after deployment. |
| **Rejected** | Terminal. Save a new draft that addresses the reason. |
| **Superseded** | Terminal. A newer draft replaced it before it was deployed. |
| **Deployed as written** | Captured from a trusted path (rule creation, a pack, a Forecast handoff, or a Sigma import when the realm exempts Sigma imports from review) and deployed without review. By default a Sigma import is a **Draft**. See [Import Sigma rules](import-sigma-rules.md). |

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

1. Open **More rule actions** and select **Retire rule**.
2. Enter the **Reason**, up to 2,000 characters, for example what replaces the detection.
3. Select **Retire rule**.

To retire several rules at once, use **Retire** in the bulk bar of **Detection Rules**. See [Monitor and manage Detection Rules](monitor-detection-rules.md#act-on-rules).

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
