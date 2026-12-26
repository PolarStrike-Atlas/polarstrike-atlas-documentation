---
description: "Read a Detection Rule's page, save a draft version, take it through review, deploy it live or staged, roll it back, retire the rule, and read the record of every run."
tags: [Detection Rules, Versions, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Review and deploy a Detection Rule version

Every change to a Detection Rule is saved as a new version that never changes afterwards. The rule keeps running its deployed version until another one is deployed, so an edit never changes what the rule detects by itself. A new version is saved as a draft, submitted for review, approved or rejected, and then deployed; if it misbehaves, you roll back to an earlier version.

| You want to | Read |
| --- | --- |
| Find your way around a rule | [Read the rule page](#read-the-rule-page) |
| Change a rule | [Save a draft](#save-a-draft) |
| Review someone's change | [Submit, approve and reject](#submit-approve-and-reject) |
| Put a version into service | [Deploy a version](#deploy-a-version) |
| Watch a staged version | [Promote or roll back a staged version](#promote-or-roll-back-a-staged-version) |
| Go back to an earlier version | [Roll back](#roll-back) |
| Stop a rule for good | [Retire a rule](#retire-a-rule) |
| See what each run did | [Read the executions](#read-the-executions) |

## Read the rule page

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rule-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rule-page.webp" alt="A Detection Rule page with its actions, its severity, status, risk score and the pack that manages it, and the menu of its sections"></picture><figcaption><p>A Detection Rule</p></figcaption></figure>

Select a rule in **Detection Rules** to open its page.

1. **Disable** stops the rule after a confirmation; a disabled rule shows **Enable** instead.
2. **Run now** runs the deployed version once, outside its schedule.
3. **More rule actions** holds **Clone as draft**. On a rule you created it also holds **Retire rule** and **Delete rule**.
4. **Severity**, **Status** (**Enabled**, **Disabled** or **Retired**), **Risk score** and **Managed by**, the pack that installed the rule. On a rule you created, **Draft** stands in its place and reads **Waiting for review or deployment** while a draft is open, and **Edit draft** beside **Disable** opens the rule editor on the pending draft, or on the deployed version when there is no draft.
5. **Rule sections** jumps to a section of the page. All sections sit on one page, in four groups.

A button that is not available names the reason when you point at it, for example **Deploy an approved version of this rule first.**

A rule that a content pack installed belongs to that pack, as the pack's dashboards and report schedules do. Its page shows **Managed by** with the pack's name and version in place of **Draft**, and has no **Edit draft**, **Retire rule** or **Delete rule**. Point at **Managed by** to read what to do instead. You can still enable, disable, run, test and backfill it and add exceptions. To change what it detects, use **Clone as draft** and change the copy. When the Indexers are upgraded, a pack rule keeps running its pack's logic once that logic passes the new checks. A rule you created or cloned stops instead, until you review and save it again.

**Overview** opens with **Recent execution activity**, a chart of the latest runs. Choose what it plots, for example **Run duration (ms)** or **Alerts created**. **Execution outcomes** beside it counts those runs by how they ended, for example **No matches** or **Failed**.

| Group | Sections |
| --- | --- |
| **Rule** | **Overview** (how it has run, its **Details** with **Author** and **Source**, investigation guidance and **ATT&CK mapping**), **Detection logic** (the Index patterns, the StrikeQL query and **Matching and alerting**), **Schedule**, **Exceptions** and **Actions** (the notifications and responses it starts, with their delivery). |
| **Changes** | **Versions**, **Staged rollouts** and **Change history**. A pack rule has no **Staged rollouts**. |
| **Running** | **Executions**, **Test** (count what a version would raise over a past window, without publishing anything), **Backfills** and **Gap review**. |
| **Results** | **Alerts**, **Data coverage**, **Outcomes** and **Tuning**. A pack rule has no **Tuning**. |

A Detection Rule has no owner. The Control Plane runs it with platform access, as it runs report schedules, and enabling or deploying it approves that access with yours. When a platform update retires a permission from a role, rules keep running with the narrower role. Only a change that could widen a role, such as an added permission, stops the rule until someone enables or deploys it again.

**Source** shows **Custom**, **Installed by a content pack**, **Sigma**, or **From** and the technology that sent the rule, for example Forecast. For **Exceptions**, **Backfills**, **Gap review**, **Data coverage**, **Outcomes** and **Tuning**, see [Tune a Detection Rule](detection-rule-tuning.md).

## Save a draft

1. Select **Edit draft**.
2. Change the definition. See [Create a Detection Rule](detection-rules.md).
3. Enter a **Change note** for the reviewer, up to 2,000 characters.
4. Select **Save draft**.

Saving again while a draft is open records a new draft version and supersedes the previous one. A draft identical to the version it was opened from is refused.

## Submit, approve and reject

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rule-versions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rule-versions.webp" alt="The Versions section of a Detection Rule with its deployed version, each version's state, review and origin, and Compare versions"></picture><figcaption><p>Rule versions</p></figcaption></figure>

**Versions** shows the deployed version and every saved version:

1. **Deployed version**, **Pending draft**, **Origin** and **Saved**. While a draft is open, a banner replaces them and says what the draft needs next.
2. **State.** **Deployed** marks the version that runs, **Pending draft** the open draft, and **Earlier** the rest.
3. **Review.** The review state of each version.
4. **Origin.** Where the version came from, for example **Created**, **Edited draft**, a pack and its version, **Sigma import**, **Hunt proposal** with a link to the hunt, or a received package from Forecast.
5. **Compare versions** compares the two newest versions.

Select a version row for its actions: **Review export** shows the version's query and what would be lost in another format, with **Download Atlas JSON and loss report**; **Compare with deployed** compares it with the deployed version; and **Roll back to this version** appears on earlier versions.

To take a draft through review:

1. The banner reads **Version N is a draft**. Select **Compare with vN** to see what changed against the deployed version.
2. Select **Submit for review**, add an optional **Note for the reviewer** and select **Submit**. The banner changes to **Version N is waiting for review**.
3. The reviewer selects **Approve** or **Reject**, enters the **Approval reason** or **Rejection reason** and confirms. The banner reads **Version N is approved** or **Version N was rejected**.

| Review state | Meaning |
| --- | --- |
| **Draft** | Saved by an editor. It does not run. |
| **In review** | Submitted and waiting for a reviewer. |
| **Approved** | May be deployed. It stays approved after deployment. |
| **Rejected** | Final. Save a new draft that addresses the reason. |
| **Superseded** | Final. A newer draft replaced it before it was deployed. |
| **Deployed as written** | Came from a trusted path and was deployed without review: rule creation, a pack, a Forecast handoff, or a Sigma import when your tenant exempts Sigma imports from review. See [Import Sigma rules](import-sigma-rules.md). |

By default an author may approve their own version, and Atlas records it as self-approved. When your tenant requires an independent review, the reviewer must be neither the author nor the submitter. See [Settings](../data-management/settings.md).

### Compare versions

Under **Compare versions**, choose the **Base** and **Compared with** versions. **Changed fields** lists each **Field**, its **Area** (**Detection logic**, **Schedule**, **Alerting** or **Metadata**) and the **Before** and **After** values. **Identical definitions** means both versions run the same definition.

## Deploy a version

When the banner reads **Version N is approved**, select **Deploy**. The **Deploy version N** sheet opens:

1. **Deployment readiness** shows what Atlas checks before the version can run: its data coverage and whether a validation run is required. A **Deployment blocked** message must be resolved first.
2. Under **Validate this version**, optionally set **History in hours** (1 to 2,160) and **Samples** (1 to 24), and select **Run validation**. It samples past windows without creating alerts.
3. Choose the **Deployment mode**: **Live | publish alerts**, or **Staged | record signals for observation**.
4. For a staged deployment, set the **Clean days** (1 to 30), the **Error limit** (1 to 100) and the **Daily output limit**, choose whether to **Promote to live automatically after the clean period**, and enter a **Deployment reason (optional)**. Leave a limit blank to use your tenant's default.
5. Select **Deploy live** or **Deploy staged**.

An enabled rule runs the new version from its next window; running windows finish first. Deploying does not enable a disabled rule. A first deployment leaves the rule disabled until you enable it. See [Enable the rule](detection-rules.md#enable-the-rule).

{% hint style="info" %}
Deploying approves the rule's access to data with your own access.
{% endhint %}

## Promote or roll back a staged version

A staged version replaces the deployed definition but records signals instead of alerts, while Atlas watches its errors and output. **Staged rollouts** lists each rollout with its **Version**, **State**, **Observed execution** (completed and failed runs, clean days, and outputs in the last 24 hours against the daily limit) and **Promotion** (**Automatic** or **Operator approval** after the clean days).

- Select **Promote** on a staged row, add an optional **Promotion reason (optional)** and select **Promote to live**. The version publishes alerts from then on.
- Select **Roll back** on a staged row, enter the **Rollback reason** and confirm. The rule returns to its previous version, or is disabled if this was its first deployment.

When a staged version breaks a limit, Atlas rolls it back by itself.

## Roll back

1. In the **Versions** table, select **Roll back to this version** on an earlier version that was approved or deployed as written.
2. Enter the **Rollback reason** and select **Roll back**.

Rollback only returns to an earlier version. To move forward, deploy the approved draft instead.

**Change history** records each **Draft saved**, **Submitted for review**, **Approved**, **Rejected**, **Deployed**, **Rolled back**, **Retired**, **Exception added**, **Exception revoked**, **Backfill requested** and **Backfill cancelled** event, with **When**, **Version**, **By** and **Reason**.

## Retire a rule

1. Open **More rule actions** and select **Retire rule**.
2. Enter the **Reason**, up to 2,000 characters, for example what replaces the detection.
3. Select **Retire rule**.

To retire several rules at once, use **Retire** in the bulk bar of **Detection Rules**. See [Monitor and manage Detection Rules](monitor-detection-rules.md#act-on-rules).

{% hint style="warning" %}
Retirement is permanent. The rule never runs again and cannot be enabled, edited or deployed. Its pending draft is closed and open backfills are cancelled. Versions, executions and alerts are kept. To remove them, delete the rule instead.
{% endhint %}

## Read the executions

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rule-executions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rule-executions.webp" alt="The Executions section of a Detection Rule with each run's window, trigger, duration, status, outcome, matches and alerts"></picture><figcaption><p>Rule executions</p></figcaption></figure>

Each row is one window, newest first. The pager moves through the retained runs. Here the runs that matched nothing are filtered out.

1. **Trigger.** **Scheduled**, **Manual** (**Run now**) or **Backfill**. The filter keeps the runs started one way.
2. **Outcome.** How the run ended, see below. A failed window adds what became of it: **retry after** a time, **window recovered**, **recovery needs review** or **definition changed**. The filter keeps the outcomes you choose, for example everything but **No matches**.
3. **Matches** and **Alerts.** The events or rows the query matched, and the alerts the run published.
4. **Table options**, then **Columns**, adds the hidden columns: **Suppressed**, **Over the limit**, **Signals**, **Revision**, **Attempt**, **Queries**, **Rows scanned** and **Bytes read**.

**Engine work** is how long the query engine worked on the run, and **Error** gives the reason a run failed. Select a failed scheduled or backfill run to open it under **Gap review**. When some data could not be searched, the run publishes what it found and says what was missing, and the window runs again until it was complete once or its data is no longer stored. Rules that need all of the data, for example averages and absences, publish nothing until then. A manual run does not close a failed scheduled window. See [Review a failed window](detection-rule-tuning.md#review-a-failed-window).

| Outcome | Meaning |
| --- | --- |
| **Running** | The run is in progress. |
| **No matches** | The query matched nothing. |
| **No alert candidates** | Matches did not reach the threshold. |
| **All candidates suppressed** | The grace period suppressed every candidate. |
| **Alert limit reached** | More candidates than **Max alerts per run**. **Over the limit** counts the ones not published. |
| **Alerts created** | Alerts were published. |
| **Signals recorded** | A building-block rule, or a staged version, recorded signals instead of alerts. |
| **Signal limit reached** | More signals than the limit allows. |
| **Failed** | The run failed. **Error** has the reason. |
| **Incomplete publication** | The run did not publish all its results. |
| **Outcome unverified** | No recognised outcome was recorded. |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open the rule, read versions and history | `detection_rules:read` |
| **Edit draft**, **Save draft**, **Submit for review**, **Clone as draft**, **Delete rule** | `detection_rules:manage` |
| **Approve**, **Reject** | `detection_rules:approve` |
| **Deploy**, **Promote**, **Roll back**, **Retire rule**, **Enable**, **Disable** | `detection_rules:deploy` |
| **Run now** | `detection_rules:run` |
| **Test**, **Run validation** | `detection_rules:test` |
| Read **Alerts** and **Outcomes** | `alerts:read` |
| Record a decision on an action under **Actions** | `detection_rules:reconcile_actions` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The review is refused because the reviewer must be independent | Your tenant requires an independent review and you wrote or submitted the version. | Ask another reviewer with `detection_rules:approve`. |
| The draft is refused because it has no changes | The draft is identical to the version it was opened from. | Change the definition before saving. |
| Submit or deploy is refused because the version changed | Another draft replaced it, or it is not approved yet. | Reload **Versions** and act on the current draft. |
| Deploy is refused while a window runs | A window is running or being retried. | Wait for it to finish, or disable the rule. |
| **Rollback returns to an earlier version.** | The version is newer than the deployed one. | Deploy the approved draft instead. |
| **Only a version that was approved or deployed can be rolled back to.** | The version was never approved. | Choose an approved or deployed-as-written version. |
| The rule changed after the page loaded | Someone else changed it. Nothing was changed by your request. | Reload the page and try again. |
| **This rule is retired; its history is read-only.** | The rule is retired. | Clone it to start a new rule. |
| **Detection rule not found** | The rule was deleted, or belongs to another tenant. | Select **Open Detection Rules**. |

## Next steps

- [Tune a Detection Rule](detection-rule-tuning.md)
- [Create a Detection Rule](detection-rules.md)
- [Investigate and close an alert](alerts.md)
