---
description: "Open and find cases, work several at once, track response targets, export the list, and close, regroup or archive a case."
tags: [Cases, Security Operations, Investigation, Response targets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Manage cases

A case is one investigation, numbered per tenant as CASE-1, CASE-2 and so on. A letter behind the number, as in CASE-42-B, says that the case was opened while two buildings of the platform could not reach each other; it is part of the number. A case groups linked alerts, evidence from Discover, attachments, tasks, stakeholders, external tickets, response requests, comments and a history, with an owner, a priority and a response target. A case moves through **Open**, **Investigating**, **Contained** and **Closed**.

| You want to | Read |
| --- | --- |
| Find a case or narrow the list | [Find a case](#find-a-case) |
| Start a case | [Open a case](#open-a-case) |
| Change many cases at once | [Work several cases at once](#work-several-cases-at-once) |
| Know when a case is due | [Response targets](#response-targets) |
| Work one case | [Work a case](#work-a-case) |
| Finish the investigation | [Close or reopen a case](#close-or-reopen-a-case) |
| Combine or divide cases | [Merge, split and archive](#merge-split-and-archive) |

Open **Security Operations**, then **Cases**. Evidence, attachments, responses and collaboration are on [Collect and review case evidence](case-evidence.md). Incidents are now cases, and old **Incidents** links open **Cases**.

## Find a case

<figure><picture><source srcset="../.gitbook/assets/atlas-security-cases-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-cases-list.webp" alt="The Cases page with Open case, the Status, Priority, Owner, Response target and Record filters, Export, and cases with their status, priority, response target, severity, owner and alerts"></picture><figcaption><p>Cases</p></figcaption></figure>

1. **Open case** starts a case. See [Open a case](#open-a-case).
2. **Priority** and **Status** show only the cases of one priority or status.
3. **Owner** shows the cases **Assigned to me**, or the **Unassigned** cases that are not closed.
4. **Response target** with **At risk or breached** shows the active cases that have used three quarters of their response target.
5. **Response target.** The target's state with the time left, or how far past due it is. See [Response targets](#response-targets).

**Record** shows the **Current** cases, or the **Archived** ones too. **Export** downloads the filtered list; see [Export the case list](#export-the-case-list). **Search titles and descriptions** searches every case. The **Owner** column shows **You**, the owner's name, **Assigned** when you may not see people's names, or **Unassigned**. Select a column header to sort; the order and every filter cover all cases, not only the page shown. The list refreshes every 15 seconds, and each row opens its case.

## Open a case

<figure><picture><source srcset="../.gitbook/assets/atlas-security-cases-open-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-cases-open.webp" alt="The Open a case sheet with the title, description, priority and severity of a new case"></picture><figcaption><p>Open a case</p></figcaption></figure>

Select **Open case**, then:

1. **Title.** What is being investigated, up to 200 characters.
2. **Description.** What you know so far.
3. **Priority.** **Low**, **Medium**, **High** or **Critical**. It sets the response target.
4. **Severity.** **As its alerts**, **Info**, **Low**, **Medium**, **High** or **Critical**. **As its alerts** keeps it at the severity of the worst alert in the case.
5. **Open case** opens the case and takes you to it.

Cases also start from other places:

| Where | How |
| --- | --- |
| [Alerts](alerts.md) | Select alerts, or open one, and choose **Add to case**. |
| [Hunts](hunts.md) | Hand a hunt's conclusion or its findings to a new case. |
| [Discover](../analytics/discover.md) | **Add to case** on search results, or in a record's **Document details**, can open a new case. See [Collect and review case evidence](case-evidence.md). |
| [Risk](risk.md) | **Add to case** on a notable. |

## Work several cases at once

1. Select the check boxes of the cases. The selection survives paging; changing the search, a filter, the sort or the page size clears it.
2. Choose an action in the bar above the table:

| Action | What you choose | What to know |
| --- | --- | --- |
| **Assign selected** | The **Owner**: **Unassigned queue**, **Me** or another active user. Then **Assign N cases**. | Assigning grants no access: the owner must be able to read cases. They get one notification for all the cases. |
| **Change status** | The **New status**. Closing needs a **Disposition**, **Resolution and actions taken** and **Residual risk and follow-up**; reopening needs a **Reason for reopening**. **Close their alerts too** is on when you close. Then **Move N cases to** the status. | Holds, open required tasks and unreviewed evidence are checked for each case. |
| **Archive** | **Archive N cases**. | Only closed cases can be archived. Archived cases leave the list and accept no changes until restored. |
| **Restore** | **Restore N cases**, when the selection holds an archived case. | Restored cases return to the list with their history. |

One action takes at most 100 cases. Each sheet lists the selected cases with what the action does to each. Archived and merged cases, and cases already in the requested state, are skipped. A case that changed since you selected it is left unchanged, and the result lists every case that was not changed with the reason.

## Export the case list

Select **Export** to download the filtered list, across every page, as a JSON file. The export covers at most 1,000 cases: with more, **Export** says **Narrow the list to 1,000 or fewer cases to export it.** If the download is interrupted, select **Export** again and the same export is returned. To export one case, see [Export a case](#export-a-case).

## Response targets

Every case gets a response target when it opens: a due time set from its priority, counted from the moment the case opened. Changing the priority of an open case sets the target of the new priority, still counted from opening.

| Priority | Default target |
| --- | --- |
| **Critical** | 60 minutes |
| **High** | 240 minutes |
| **Medium** | 1,440 minutes |
| **Low** | 4,320 minutes |

An administrator can change the targets, from 5 to 43,200 minutes each, in Atlas Settings. A lower priority cannot have a shorter target. See [Change Atlas Settings](../data-management/settings.md).

| State | Meaning |
| --- | --- |
| **On track** | The due time is ahead. |
| **At risk** | Three quarters of the target is used. |
| **Breached** | The due time passed while the case is active. |
| **Met** | Closed by the due time. |
| **Missed** | Closed after the due time. |
| **No response target** | Opened before response targets applied, or merged into another case, whose target applies. |

The tenant can also notify when three quarters of a target is used, and escalate a breached target to the tenant's queue.

## Work a case

<figure><picture><source srcset="../.gitbook/assets/atlas-security-case-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-case-page.webp" alt="A case with its status menu, owner, Edit, Merge, Split, Archive, Hold investigation and Export evidence package, its status, priority, severity, linked alerts, assignee and response target, and links to its sections"></picture><figcaption><p>A case</p></figcaption></figure>

1. **Case status.** Moves the case to **Status: open**, **Status: investigating**, **Status: contained** or **Status: closed**.
2. **Assign.** The owner. Search for a person, or choose yourself. Without access to people's names, choose **Assign to me** or **Unassign**. The new owner is told with a notification.
3. **Edit** changes the **Title**, **Description**, **Priority**, **Severity** or **Tags**. With the severity **As its alerts**, the case always has the severity of its worst alert, and **Medium** while it has none.
4. **Merge**, **Split** and **Archive** regroup the case. See [Merge, split and archive](#merge-split-and-archive).
5. **Hold investigation** places a hold. See [Place an investigation hold](#place-an-investigation-hold).
6. **Export evidence package** downloads the case. See [Export a case](#export-a-case).
7. **Response target.** Its state, and when the case is or was due.
8. The section links jump to **Linked alerts**, **Discover evidence**, **Attached records**, **Attachments**, **Tasks**, **Comments** and **History**.

The menu below lists every section, in groups: **Overview**; **Linked alerts**, **Discover evidence**, **Attached records** and **Attachments**; **Tasks**, **Stakeholders** and **External tickets**; **Investigation handoffs**, **Intelligence requests** and **Responses**; **Grouping history**, **Comments** and **History**. Every change is checked against the version of the case you see: if someone else changed it, reload it and repeat the change.

### Follow a handoff or response

A new handoff has **Open for**: one, three, seven or thirty days. After that time the technology that receives it no longer takes up what still waits. Open **Investigation handoffs** and select a handoff to see its **Items** and the answer of the technology that received it. An updated answer appears by itself.

For a playbook action you requested, open **Responses** and compare **Requested outcome**, **Last recorded outcome** and **Current evidence** on the same row. Opening its execution journal needs access to SOAR. See [Follow an execution](../response/soar.md#follow-an-execution).

### Track investigation tasks

1. Under **Tasks**, select **Add task**.
2. Enter the **Title**, **Description** and **Required result**. Select **Required for case closure** when the case may not close until the task is done.
3. Optionally, choose an **Assignee** and a **Due date (UTC, optional)**.
4. Select **Record task**.

The person you give a task to is told with a notification. Open a task to change its **Status**: open, in progress, blocked, completed or waived. A blocked task needs **Blocker and next action**, and a completed or waived one needs **Completion or waiver outcome**. Each change needs a **Reason for this change**. A task past its due date shows **Overdue**.

### Place an investigation hold

1. Select **Hold investigation**.
2. Enter the **Reason** and the **Next review (UTC)**, which must be in the future.
3. Select **Record hold**.

A hold stops the case from being closed or merged, and its evidence and attachments from being removed. It does not change how long data is kept. When the review date passes, the button reads **Review overdue hold** and the hold stays. To release it, select **Review hold**, check **Release this hold**, enter the **Reason** and select **Release hold**.

### Export a case

**Export evidence package** downloads the case as a JSON file: its history, alert references, evidence receipts and tasks as you see them. Captured record content and attachments are not included, and neither are alert details if you may not read alerts. A package holds at most 2,000 entries of each kind and 8 MiB.

### Changes Vela proposes

When Vela serves your tenant, it can propose a change to one case: a new status, a new priority or a note. Nothing changes until someone approves the proposal in **Approvals**, and the change is then made as that person. See [Approve or reject a request](/docs/platform/approvals/decide-a-request.md) and [Atlas tools for Vela](/docs/vela/atlas/vela-in-atlas.md).

## Close or reopen a case

1. In **Case status**, choose **Status: closed**.
2. In **Close case**, choose the **Disposition**.
3. Enter **Resolution and actions taken** and **Residual risk and follow-up**, each up to 16,384 characters. Say so explicitly when there is no residual risk.
4. **Close N alerts too** is on: the alerts of the case close with it and take the disposition. Switch it off to leave them as they are. It shows only when an alert of the case is still open and you may close alerts.
5. Select **Close case**.

Two kinds of alert stay open, and the sheet names them before you close: an alert that is also in another open case, for example **2 of 7 alerts are also in CASE-57 and stay open.**, and an alert this case left out as evidence. **History** says how many alerts closed with the case.

| Disposition | Choose it when |
| --- | --- |
| **Resolved** | The threat was handled. |
| **False positive** | There was no real threat; the detections fired in error. |
| **Duplicate** | The work continues in another case. |
| **Benign** | The activity was authorized or expected. |

A case closes only when it has no investigation hold, every required task is completed or waived, the current evidence of every linked alert is reviewed or excluded, and every response outcome is reviewed. Until then **Case status** is unavailable and says what is left, for example **Review the current evidence of 6 linked alerts, or acknowledge its unavailability, before closing this case.**

When Forecast runs in the same deployment, closing a case tells Forecast the verdict for the Forecast rules whose alerts are linked to the case: **Resolved** as a true positive, **False positive** and **Benign** as such. See [Working with other technologies](../working-with-other-products.md).

To reopen a closed case, choose another status, enter the **Reason for reopening** and select **Reopen case**.

## Merge, split and archive

| Action | Steps | Result |
| --- | --- | --- |
| **Merge** | Find the target case, choose it, enter the **Reason** and select **Merge cases**. | The alerts and responses are copied into the target, and this case closes as a duplicate. The closing checks apply, and the target may not be closed. |
| **Split** | Enter the **New case title**, select 1 to 200 **Alert references to move**, enter the **Reason** and select **Split case**. | The selected alerts move to a new, unassigned case, which needs its own evidence reviews. |
| **Reverse grouping** | Under **Grouping history**, select **Reverse grouping**, enter the **Reason** and confirm. | A merge gives the source case back its status; a split returns the alerts. **Keep target alert and response references** keeps the copies on the target. |
| **Archive** | On a closed case, select **Archive**, then **Archive case**. | The case leaves the list with its history. |
| **Restore** | On an archived case, select **Restore**, then **Restore case**. | The case returns to the list unchanged. |

Archived and merged cases keep their history and accept no changes. A merged case shows **Merged** and links to the case it was merged into.

## Review case history

**History** lists every change, newest first, with **Time**, **Change**, **By**, **Status after** and **Details**. A change that did not touch the status shows **Not recorded**. Select an entry to read the recorded change and any link to a source or target case. Discussion stays under **Comments**, newest first; **Show older comments** reads on.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open **Cases** and read cases | `cases:read` |
| **Export**, **Export evidence package** | `cases:read`, and `alerts:read` for alert details in a package |
| **Open case** | `cases:create` |
| **Edit**, change the status, close, reopen, tasks, holds, **Merge**, **Reverse grouping** | `cases:update` |
| **Split** | `cases:update` and `cases:create` |
| **Assign**, **Assign to me**, **Unassign**, **Assign selected** | `cases:assign` |
| Close the alerts together with the case | `alerts:close` |
| See the alerts of a case and the suggested ones | `alerts:read` |
| Comment | `cases:comment` |
| **Archive**, **Restore** | `cases:delete` |
| See owner names and choose another owner | `users:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Requires cases:create.** | Your role cannot open cases. | Ask an administrator for the permission. |
| **Case access changed. Reload first.** | Your account, tenant or permissions changed after the page opened. | Reload the page. |
| **Select at most 100 cases.** | One action takes at most 100 cases. | Select fewer. |
| **Narrow the list to 1,000 or fewer cases to export it.** | The list is too long to export. | Add filters. |
| **Release the investigation hold before closing this case.** | The case is on hold. | Review and release the hold. |
| **Complete or explicitly waive 1 required task before closing this case.** | A required task is still open. | Complete or waive it. |
| **Review the current evidence of 6 linked alerts, or acknowledge its unavailability, before closing this case.** | Linked evidence is not reviewed. | Review it. See [Review linked alert evidence](case-evidence.md#review-linked-alert-evidence). |
| **Archived or merged cases retain their history and cannot be changed.** | The case is archived or merged. | Restore an archived case. Work a merged case in its target. |
| Your change is refused because the case changed | Someone else changed it first. | Reload the case and repeat the change. |
| The merge is refused | The target is this case, or it is closed. | Choose another case, or reopen the target. |

## Next steps

- [Collect and review case evidence](case-evidence.md)
- [Investigate and close an alert](alerts.md)
- [Run a hunt](hunts.md)
- [Working with other technologies](../working-with-other-products.md)
