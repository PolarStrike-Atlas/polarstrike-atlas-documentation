---
description: "Open and find cases, work several at once, track response targets, export the list, and close, regroup or archive a case."
tags: [Cases, Security Operations, Investigation, Response targets]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Manage cases

A case is an investigation record, numbered per realm as `CASE-<n>`. It is the one place an analyst works an investigation: it groups linked alerts, evidence captured from Discover, attachments, tasks, stakeholders, external tickets, response requests, comments and a timeline, with an owner, a priority and a response target. A case moves through `open`, `investigating`, `contained` and `closed`.

Incidents are folded into cases, and the response target the incident queue carried is carried by the case. Old **Incidents** links open **Cases**.

This page covers the case list and the case lifecycle. Evidence, attachments, responses and collaboration are on [Collect and review case evidence](case-evidence.md).

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `cases:read` to open **Cases** and read cases. Other actions need the permissions in [Permissions](#permissions). See [Permissions reference](../reference/permissions.md).
- To choose an owner from the user directory and see owner names, your role grants `users:read`. See the roles section of the [platform documentation](/docs/platform/README.md).
- To close a case, the realm's closure reasons are configured in the `atlas.vocabularies` policy, and response targets in the **Incidents** policy. See [Change Atlas Settings](../data-management/settings.md).

## Open a case

Cases are opened from these places:

| Where | How |
| --- | --- |
| **Cases** | Select **Open case**. |
| [Alerts](alerts.md) | Select alerts, or open one, and choose **Add to case**. |
| [Hunts](hunts.md) | Hand a hunt's conclusion or a finding to a new case. |
| [Discover](../analytics/discover.md) | **Add to case** on search results captures them as evidence; **Add to case** in a record's **Document details** sheet attaches that one record. Both can open a new case. See [Collect and review case evidence](case-evidence.md). |

To open a case directly:

1. Open **Security Operations**, then **Cases**.
2. Select **Open case**.
3. In **Open a case**, enter the **Title** (up to 200 characters) and an optional **Description**.
4. Choose the **Priority** (`low`, `medium`, `high`, `critical`) and **Severity** (`info`, `low`, `medium`, `high`, `critical`).
5. Select **Open case**. Atlas confirms with `Case CASE-<n> opened` and opens the case.

## Find a case

**Cases** is one list of every case in the realm.

<figure><picture><source srcset="../.gitbook/assets/atlas-cases-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-cases-list.png" alt="The Cases page with the case counts and a table of cases with number, title, status, priority and response target"></picture><figcaption><p>The Cases tab with its counts and response targets.</p></figcaption></figure>

The **Cases** tab opens with seven counts over unarchived cases: **Unarchived cases**, **Open**, **Investigating**, **Contained**, **Closed**, **Unassigned** and **Targets at risk** (at risk or breached). Select a count to show exactly the cases it counted; select it again to show every unarchived case.

The table below lists one server page at a time, newest first, and refreshes every 15 seconds.

| Column | Shows |
| --- | --- |
| **Case** | `CASE-<n>`. |
| **Title** | The case title. |
| **Status** | `open`, `investigating`, `contained` or `closed`, with **Merged** or **Archived** beside it when that applies. |
| **Priority** | `low` to `critical`. |
| **Response target** | The target state with the time left, the time past due or the target. See [Response targets](#response-targets). |
| **Severity** | `info` to `critical`. |
| **Owner** | **You**, the owner's name, **Assigned** when you cannot read user names, or **Unassigned**. |
| **Tags** | The case tags. |
| **Alerts** | The number of linked alerts. |
| **Updated**, **Opened** | When the case last changed and when it opened. |

Select a column header to sort by **Case**, **Title**, **Status**, **Priority**, **Response target** (earliest due first), **Severity**, **Updated** or **Opened**. The server sorts and filters, so the order and every filter cover all cases, not only the page on screen.

| Control | Effect |
| --- | --- |
| **Search titles and descriptions** | Searches every case's title and description, up to 1,024 characters. |
| **Status**, **Priority** | One value each. |
| **Owner** | **Assigned to me** or **Unassigned** (no owner and not closed). |
| **Response target** | **At risk or breached**: active cases with three quarters of their response target used. |
| **Include archived** | Adds archived cases to the list. |

The pager at the foot of the table offers **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**, with 10, 25, 50 or 100 rows per page. Each row is a link to the case.

## Work several cases at once

1. Select the check boxes of the cases. The selection survives paging; changing the search, a filter, the sort or the page size clears it.
2. Choose a bulk action:

| Action | Sheet | Rule |
| --- | --- | --- |
| **Assign selected** | Choose the **Owner**: **Unassigned queue**, **Me** or, with `users:read`, an active user. Select **Assign N cases**. | Assignment does not grant access: the owner must be able to read cases. |
| **Change status** | Choose the **New status**. Closing needs a **Disposition**, **Resolution and actions taken** and **Residual risk and follow-up**. Reopening a closed case needs a **Reason for reopening**; otherwise **Note (optional)**. Select **Move N cases to** the status. | Holds, open required tasks and unreviewed evidence are checked per case. |
| **Archive** | Select **Archive N cases**. | Only closed cases can be archived. Archived cases leave the list and accept no changes; they can be restored. |
| **Restore** | Shown when the selection holds an archived case. Select **Restore N cases**. | Restored cases return to the list with their history. |

One bulk action takes at most 100 cases. Each sheet lists the selected cases with the **Reviewed revision** and what **This command** does to each one. Archived and merged cases, and cases already in the requested state, are skipped before anything is sent.

Each case is changed against the revision shown when you selected it. A case that changed since then is reported and left unchanged. The result lists every case that was not changed as **Already so**, **Not applied** or **Skipped**, with its code and reason.

## Export the case list

Select **Export** in the toolbar to download the filtered case list, across every page, as a JSON file. The export covers at most 1,000 cases: with more, **Export** is disabled with **Narrow the list to 1,000 or fewer cases to export it.** If the download is interrupted, select **Export** again: the same export is returned.

To export one case, see [Export a case](#export-a-case).

## Response targets

Every case gets a response target when it opens: a due time set from its priority by the realm's **Cases** policy, measured from the moment the case opened. Changing the priority of an open case sets the target for the new priority, still measured from opening.

| Default target | Priority |
| --- | --- |
| 60 minutes | `critical` |
| 240 minutes | `high` |
| 1,440 minutes | `medium` |
| 4,320 minutes | `low` |

Change the targets in the **Incidents** policy (**Critical response target (minutes)** and the others, 5 to 43,200 minutes each; a lower priority cannot have a shorter target). See [Change Atlas Settings](../data-management/settings.md).

| State | Meaning |
| --- | --- |
| **On track** | The due time is ahead. |
| **At risk** | Three quarters of the target is used. |
| **Breached** | The due time passed while the case is active. |
| **Met** | Closed by the due time. |
| **Missed** | Closed after the due time. |
| **No response target** | Opened before response targets applied, or merged into another case. The target of a merged case belongs to the case it was merged into. |

The **Incidents** policy can also notify when three quarters of a target is used and escalate a breached target to the realm queue.

## Work a case

The case header shows the title and `CASE-<n> | opened <time>`, with the status menu, **Assign**, **Edit**, **Merge**, **Split**, **Archive** (or **Restore**), **Hold investigation** and **Export evidence package**. The band below shows **Status**, **Priority**, **Severity**, **Linked alerts**, **Assignee** and **Response target** with its due time. **Case sections** lists the sections: **Overview**, **Linked alerts**, **Discover evidence**, **Attachments**, **Tasks**, **Stakeholders**, **External tickets**, **Investigation handoffs**, **Intelligence requests**, **Responses**, **Grouping history**, **Comments** and **History**.

Every change is checked against the case revision you reviewed. If another analyst changed the case, reload it and repeat the change.

### Follow a handoff or response

Open **Investigation handoffs** in the case. Expand **Items and receiver receipt** to see which items reached the receiving product and the outcome it returned. An updated receipt appears by itself.

For a requested playbook action, open **Responses**. Read **Requested outcome**, **Last recorded outcome** and **Current evidence** on the same row. When an execution journal is available, opening it requires SOAR read access. See [Follow a SOAR execution](../response/soar.md#follow-an-execution).

### Assign and edit

1. With `users:read`, use the **Assign** picker and search users. Without it, select **Assign to me** or **Unassign**.
2. Select **Edit** to change the **Title**, **Description**, **Priority**, **Severity** or **Tags**, then select **Save changes**. The tag `incident` and tags starting with `entity:` belong to the risk engine and cannot be removed.

### Change the working status

Choose `Status: open`, `Status: investigating` or `Status: contained` in the status menu. The change is recorded on the **History**.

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

### Export a case

Select **Export evidence package** to download the case as a JSON file: its history, alert references, evidence receipts and tasks at the revision on screen. Captured record content and attachments are not exported. Without `alerts:read`, the alerts section is `null`. A package holds at most 2,000 entries of each kind and 8 MiB.

## Changes Vela proposes

When Vela serves your realm, it can propose a change to one case: a new status, a new priority or a note. A proposal changes nothing until an operator approves it in the shared **Approvals** inbox. Approval runs the ordinary case command as the approving operator, who needs `cases:update`, and the change is checked against the case revision Vela saw. Proposals staged against an incident before incidents were folded into cases can still be read and declined, but never apply. See [Approve or reject a request](/docs/platform/approvals/decide-a-request.md) and [Atlas tools for Vela](/docs/vela/atlas/vela-in-atlas.md).

## Close or reopen a case

1. Choose `Status: closed` in the status menu.
2. In the sheet titled `Close case CASE-<n>`, choose the **Disposition**.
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
| **Archive** | On a closed case, select **Archive**, then **Archive case**. Several closed cases can be archived from the list. | The case leaves the active list with its history. |
| **Restore** | On an archived case, select **Restore**, then **Restore case**. | The case returns to the list unchanged. |

Archived and merged cases retain their history and accept no changes. Their action tooltips show `case_retained`.

## Case states

| Badge | Meaning |
| --- | --- |
| `open`, `investigating`, `contained` | Working states. Tasks, holds, evidence and responses can change. |
| `closed` | Closed with a disposition. Reopen to change working content. |
| **Archived** | Shown beside the status of an archived closed case. |
| **Merged** | The case was merged into another case. **Open target case** links to it. |

## Review case history

**History** lists changes newest first with **Time**, **Change**, **By**, **Status after** and
**Details**, matching Alert and Hunt history. Status is the one recorded for that event; older entries
without a recorded state show **Not recorded**. Select an entry to see its case revision, recorded
details and any links to a source or target case. Discussion remains in **Comments**.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Cases**, read cases | `cases:read` |
| **Export**, **Export evidence package** | `cases:read`; alert details in a package also need `alerts:read` |
| **Open case** | `cases:create` |
| **Edit**, status changes, **Change status**, close, reopen, tasks, hold, **Merge**, **Reverse grouping** | `cases:update` |
| **Split** | `cases:update` and `cases:create` |
| **Assign**, **Assign to me**, **Unassign**, **Assign selected** | `cases:assign` |
| Comments and notes | `cases:comment` |
| **Archive**, **Restore** | `cases:delete` |
| Approve a change Vela proposed | `cases:update` |
| Show owner names | `users:read` |

The `incidents:*` permissions are retired.

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **Requires cases:create.** | Your role cannot open cases. Ask a realm administrator. |
| **Case access changed. Reload first.** | Your account, realm or permissions changed after the page opened. Reload the page. |
| **Select at most 100 cases.** | A bulk action takes at most 100 cases. Select fewer. |
| **Narrow the list to 1,000 or fewer cases to export it.** | Add filters until the list holds 1,000 cases or fewer. |
| `CONFLICT`: `case changed; reload it and review the latest revision before submitting` | Reload the case and repeat the change. |
| `CONFLICT`: `archived or merged cases retain their history and cannot be edited` | Restore an archived case first. A merged case continues in its target. |
| `CONFLICT`: `release the investigation hold before closing or merging this case` | Release the hold, then close or merge. |
| `CONFLICT`: `complete or explicitly waive required tasks before closing or merging this case` | Complete or waive each required task. |
| `CONFLICT`: `review each linked alert's current evidence, or acknowledge its unavailability, before closing or merging this case` | Review linked alerts. See [Collect and review case evidence](case-evidence.md). |
| `CONFLICT`: `another active incident owns this entity; resolve that grouping before reopening this case` | Another active grouping holds the same entity. Resolve that grouping first. |
| `CONFLICT`: `close the case before archiving it` | Close the case, then archive it. |
| `CONFLICT`: `reopen the target case before merging into it` | Reopen the target, or choose another target. |
| `CONFLICT`: `the queue changed during export. Retry with the same operation ID` | Select **Export** again. |
| `VALIDATION_001`: `a case cannot be merged into itself` | Choose a different target case. |
| `VALIDATION_001`: `select between 1 and 200 linked alerts to split` | Select 1 to 200 alert references. |
| `VALIDATION_001`: `choose a future hold review date` | Enter a review date after the current time (UTC). |
| `VALIDATION_001`: `residual risk is empty, too long, or contains an invalid character` | The realm's **Incidents** policy requires a residual risk statement. Enter one of up to 16,384 characters. |
| `VALIDATION_001`: `preserve the risk engine's incident and entity tags` | Keep the `incident` and `entity:` tags when you edit the tags. |
| `VALIDATION_001`: `the case export exceeds 8 MiB` | The case is too large to export as one package. |
| **Case not found** | The case was deleted or belongs to another realm. |

## Next steps

- [Collect and review case evidence](case-evidence.md)
- [Investigate and close an alert](alerts.md)
- [Run a hunt](hunts.md)
- [Working with other products](../working-with-other-products.md)
