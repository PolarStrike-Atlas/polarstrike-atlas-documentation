---
description: "Open a case, assign it, track required tasks and holds, regroup it with other cases and close it with a disposition."
tags: [Cases, Security Operations, Investigation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage cases

A case is an investigation record, numbered per realm as `CASE-<n>`. It groups linked alerts, evidence captured from Discover, attachments, tasks, stakeholders, external tickets, response requests, comments and a timeline. A case moves through `open`, `investigating`, `contained` and `closed`. Cases are separate from incidents: an incident links to a case and never copies it. See [Manage incidents](incidents.md).

This page covers the case lifecycle. Evidence, attachments, responses and collaboration are on [Collect and review case evidence](case-evidence.md).

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `alerts:read` to open **Cases** in the navigation and `cases:read` to read cases. Other actions need the permissions in [Permissions](#permissions). See [Permissions reference](../reference/permissions.md).
- To choose an assignee from the user directory, your role grants `users:read`. See the roles section of the [platform documentation](/docs/platform/README.md).
- To close a case, the realm's closure reasons are configured in the `atlas.vocabularies` policy. See [Atlas Settings](../data-management/settings.md).

## Open a case

Atlas creates cases from five places:

| Where | How |
| --- | --- |
| **Cases** | Select **Open case**. |
| [Alerts](alerts.md) | Select alerts and choose **Add to case**. |
| [Incidents](incidents.md) | **Link or create case**, then **Create a case from this incident**. |
| [Hunts](hunts.md) | Conclude a hunt with **Case handoff** set to **Create a case**. |
| [Discover](../analytics/discover.md) | Choose **Add to case** on returned records to capture them as evidence. |

To open a case directly:

1. Open **Security Operations**, then **Cases**.
2. Select **Open case**.
3. In **Open a case**, enter the **Title** (up to 200 characters) and an optional **Description**.
4. Choose the **Priority** (`low`, `medium`, `high`, `critical`) and **Severity** (`info`, `low`, `medium`, `high`, `critical`).
5. Select **Open case**. Atlas confirms with `Case CASE-<n> opened`.

## Find a case

The **Cases** page shows six counts: **Unarchived cases**, **Open**, **Investigating**, **Contained**, **Closed** and **Unassigned**. The list refreshes every 15 seconds.

- **Search all case titles and descriptions** searches every case on the server (up to 1,024 characters).
- **Filter loaded cases**, **Status** and **Priority** filter the rows already loaded.
- **Include archived** adds archived cases to the list.

<figure><picture><source srcset="../.gitbook/assets/atlas-cases-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-cases-list.png" alt="The Cases page with status counts and a table of cases with number, title, status, priority, severity and linked alerts"></picture><figcaption><p>The Cases page with its status counts.</p></figcaption></figure>

## Work a case

The case header shows the title, status, priority and severity badges, and `CASE-<n>` with its open time. **On this page** lists the sections: **Overview**, **Linked alerts**, **Discover evidence**, **Attachments**, **Tasks**, **Stakeholders**, **External tickets**, **Investigation handoffs**, **Intelligence requests**, **Responses**, **Grouping history**, **Comments** and **Timeline**.

Every change is checked against the case revision you reviewed. If another analyst changed the case, reload it with **Refresh case** and repeat the change.

### Follow a handoff or response

Open **Investigation handoffs** in the case. Expand **Items and receiver receipt** to see which items reached the receiving product and the outcome it returned. **Refresh case and receipts** checks for an updated receipt.

For a requested playbook action, open **Responses**. Read **Requested outcome**, **Last recorded outcome** and **Current evidence** on the same row. When an execution journal is available, opening it requires SOAR read access. [Follow a SOAR execution](../response/soar.md#follow-an-execution)

### Assign and edit

1. With `users:read`, use the **Assign** picker and search users. Without it, select **Assign to me** or **Unassign**.
2. Select **Edit** to change the **Title**, **Description**, **Priority** or **Severity**, then select **Save changes**.

### Change the working status

Choose `Status: open`, `Status: investigating` or `Status: contained` in the status menu. The change is recorded on the **Timeline**.

### Track investigation tasks

1. In **Tasks**, select **Add task**.
2. Enter the **Title**, **Description** and **Required result**. Select **Required for case closure** when the case cannot close until the task is done.
3. Optional: choose an **Assignee** and a **Due date (UTC, optional)**.
4. Select **Record task**.

Open the task again to change its **Status**: `open`, `in progress`, `blocked`, `completed` or `waived`. A blocked task needs **Blocker and next action**. A completed task needs **Completion or waiver outcome**. Each change needs a **Reason for this change**. A task past its due date shows **Overdue**.

### Place an investigation hold

1. Select **Hold investigation**.
2. Enter the **Reason** and the **Next review (UTC)** date, which must be in the future.
3. Select **Record hold**.

A hold prevents closure and merge, and blocks removal of case evidence and attachments. It does not change storage retention. When the review date passes, the button reads **Review overdue hold** and the hold stays in force. To release it, select **Review hold**, select **Release this hold**, enter the **Reason** and select **Release hold**.

## Close or reopen a case

1. Choose `Status: closed` in the status menu.
2. In the close dialog, titled `Close case CASE-<n>` with the case number, choose the **Disposition**.
3. Enter **Resolution and actions taken** and **Residual risk and follow-up** (each up to 16,384 characters). The Console asks for both; state none explicitly when there is no residual risk.
4. Select **Close case**.

| Built-in disposition | Meaning | Verdict sent to Forecast |
| --- | --- | --- |
| Resolved | The investigated threat was handled. | `true_positive` |
| False positive | No real threat; the detections fired in error. | `false_positive` |
| Duplicate | Continued in another case. | None |
| Benign | The activity was authorized or expected. | `benign` |

When Forecast runs in the same deployment, closing a case sends that verdict for every Detection Rule tagged `forecast-intel` that raised an alert linked to the case, up to 50 rules. These are rules Forecast authored from its intelligence. A realm code reaches Forecast only through its outcome class in `atlas.vocabularies`. See [Working with other products](../working-with-other-products.md).

Closure is refused until all of these hold:

| Check | Code in the action tooltip |
| --- | --- |
| No investigation hold | `case_held` |
| Every required task is completed or waived | `required_tasks_open` |
| Every linked alert's current evidence is reviewed or excluded, or its unavailability acknowledged | `evidence_unreviewed` |
| Every response outcome is reviewed against its current execution journal | `responses_unreviewed` |
| Every response inherited from merged cases has a current impact review | `response_impacts_unreviewed` |

To reopen, choose another status on a closed case, enter the **Reason for reopening** and select **Reopen case**.

## Merge, split and archive

| Action | Steps | Result |
| --- | --- | --- |
| **Merge** | Search **Find target case**, choose the target, enter the **Reason** (up to 16,384 characters), select **Merge cases**. | Alert and response references are copied into the target and this case closes as a duplicate. The closure checks above apply. The target must not be closed. |
| **Split** | Enter the **New case title**, select 1 to 200 **Alert references to move**, enter the **Reason**, select **Split case**. | The selected references move to a new unassigned case. The new case needs its own evidence reviews. |
| **Reverse grouping** | In **Grouping history** on the source case, select **Reverse grouping**, enter the **Reason**, select **Reverse grouping**. | A merge restores the source status and closure record. A split returns the alert references to the source. **Keep target alert and response references** keeps the copies on the target. |
| **Archive** | On a closed case, select **Archive**, then **Archive case**. | The case leaves the active queue with its history. |
| **Restore** | On an archived case, select **Restore**, then **Restore case**. | The case returns to the queue unchanged. |

Archived and merged cases retain their history and accept no changes. Their action tooltips show `case_retained`.

## Case states

| Badge | Meaning |
| --- | --- |
| `open`, `investigating`, `contained` | Working states. Tasks, holds, evidence and responses can change. |
| `closed` | Closed with a disposition. Reopen to change working content. |
| `archived` | Shown beside the status of an archived closed case. |
| **Merged** | The case was merged into another case. **Open target case** links to it. |

## Permissions

| Action | Permission |
| --- | --- |
| Open **Cases** in the navigation | `alerts:read` |
| Read cases | `cases:read` |
| **Open case** | `cases:create` |
| **Edit**, status changes, close, reopen, tasks, hold, **Merge**, **Reverse grouping** | `cases:update` |
| **Split** | `cases:update` and `cases:create` |
| **Assign**, **Assign to me**, **Unassign** | `cases:assign` |
| Comments and notes | `cases:comment` |
| **Archive**, **Restore** | `cases:delete` |

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **Requires cases:create.** | Your role cannot open cases. Ask a realm administrator. |
| `CONFLICT`: `case changed; reload it and review the latest revision before submitting` | Select **Refresh case** and repeat the change. |
| `CONFLICT`: `archived or merged cases retain their history and cannot be edited` | Restore an archived case first. A merged case continues in its target. |
| `CONFLICT`: `release the investigation hold before closing or merging this case` | Release the hold, then close or merge. |
| `CONFLICT`: `complete or explicitly waive required tasks before closing or merging this case` | Complete or waive each required task. |
| `CONFLICT`: `review each linked alert's current evidence, or acknowledge its unavailability, before closing or merging this case` | Review linked alerts. See [Collect and review case evidence](case-evidence.md). |
| `CONFLICT`: `another active incident owns this entity; resolve that grouping before reopening this case` | An active incident holds the same entity. Resolve that incident's grouping first. |
| `CONFLICT`: `close the case before archiving it` | Close the case, then archive it. |
| `CONFLICT`: `reopen the target case before merging into it` | Reopen the target, or choose another target. |
| `VALIDATION_001`: `a case cannot be merged into itself` | Choose a different target case. |
| `VALIDATION_001`: `select between 1 and 200 linked alerts to split` | Select 1 to 200 alert references. |
| `VALIDATION_001`: `choose a future hold review date` | Enter a review date after the current time (UTC). |
| `VALIDATION_001`: `residual risk is empty, too long, or contains an invalid character` | The realm's **Incidents** policy (`case_closure_requires_residual_risk`) requires a residual risk statement. Enter one of up to 16,384 characters. |
| **Case not found** | The case was deleted or belongs to another realm. |

## Next steps

- [Collect and review case evidence](case-evidence.md)
- [Manage incidents](incidents.md)
- [Alerts](alerts.md)
- [Working with other products](../working-with-other-products.md)
