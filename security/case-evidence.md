---
description: "Review linked alert evidence, capture Discover results, attach one record by its identity, quarantine attachments, request playbook responses and keep stakeholders and tickets on a case."
tags: [Cases, Evidence, SOAR]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Collect and review case evidence

A case keeps five kinds of material: linked alerts, evidence captured from Discover, records attached by their identity, uploaded attachments and response requests. Each one keeps its origin, the revision it was recorded against and a timeline entry. A case cannot close until its linked evidence and response outcomes are reviewed. See [Manage cases](cases.md).

## Before you begin

- A case exists. See [Manage cases](cases.md).
- Your role grants `cases:read` and `cases:update`. Evidence reviews also need `alerts:read`. See [Permissions reference](../reference/permissions.md).
- To add records from Discover, your role grants `discover:read` and you can read the record's Index. See [Search events in Discover](../analytics/discover.md).
- To request a response, your role grants `soar:read` and `soar:run`, and the realm has a versioned playbook. See [Run SOAR playbooks](../response/soar.md).

## Review linked alert evidence

Each linked alert keeps a retained snapshot of its evidence. Before closure or merge, record a decision for its current evidence version.

1. In **Linked alerts**, use the **Review linked evidence** row action.
2. Read the retained snapshot in **Review linked alert evidence**.
3. Choose the **Decision**: **Reviewed for this investigation** or **Exclude with reason**.
4. Enter **Review findings and reason**.
5. Select **Record review**.

When the source alert is gone, the sheet says so and the submit button reads **Acknowledge unavailable evidence**. Acknowledging records the effect of the gap. It does not restore or verify the evidence.

If the alert's evidence changes after your review, the review no longer counts and closure shows `evidence_unreviewed` again.

To remove an alert reference, use **Unlink alert**. To add alerts, use **Add to case** on the [Alerts](alerts.md) page; one sheet adds at most 100 alerts.

## Capture search results from Discover

Use this to keep several records, or one query result, from a search as fixed evidence.

1. In [Discover](../analytics/discover.md), run a search, for example on the Windows pack Index `windows`.
2. Choose **Add to case** in the search actions.
3. Choose the **Evidence kind**: **Separate events** or **One query result**. Select the **Records**, or **Select all shown**.
4. Choose the case target: **Existing case** and pick it in **Select an open case**, or **New case** with a **New case title** and **Priority** (needs `cases:create`).
5. Enter the **Evidence title** (up to 200 characters) and the **Rationale**: why these records matter to the investigation.
6. Select **Add N records to case**. A message confirms **Added N records to CASE-N** with **View case**.

Atlas checks each record against your search execution and fixes its content with a SHA-256 digest. In **Discover evidence**, select an item to read its **Query**, **Window**, **Records**, **Execution** and **Evaluated at**. The content is verified in the browser against its SHA-256 before display.

| Limit | Value |
| --- | --- |
| Records per capture | 1 to 100 |
| Size of one record | 1 MiB |
| Size of one capture | 8 MiB |
| Active evidence items per case | 500 |

To remove an item, select **Remove evidence**, enter the **Reason** and confirm. Removal is refused while the case is on hold or closed.

## Attach one record by its identity

Use this to add a single stored record, for example one opened from an alert or a shared Discover record link, without capturing a search.

1. Open the record's **Document details** sheet in Discover. See [Document details](../analytics/event-details.md).
2. Select **Add to case**.
3. If you can both link and open cases, choose **Add to**: **An open case** or **New case from this record**.
4. For an open case, pick it in **Choose a case**. Closed, archived and merged cases are not offered. For a new case, keep or edit the **New case title** (it starts as `Investigate a record from <Index>`) and choose the **Priority**.
5. Enter **Why it belongs** (up to 4,000 characters).
6. Select **Add record**, or **Create case and add record**. A message confirms **Added the record to CASE-N.** with **View case**.

The case keeps the record by its identity: record ID, Index and time. Atlas reads the record again under your current access before attaching it, and records **Attached an event** on the case **Timeline**. Attaching shares nothing: a case reader resolves the record under their own current access. If attaching fails after a new case was opened, the sheet switches to that case so a retry adds the record to it instead of opening another case.

## Attach files

Uploaded files start in quarantine. Another analyst records the scan result. Only clean files can be downloaded, and every download is audited.

1. In **Attachments**, select **Attach file**.
2. Choose the **File** (up to 64 MiB) and an optional **Description (optional)**.
3. Select **Upload to quarantine**.
4. A second analyst opens the attachment, selects **Record scan result**, chooses the **Decision** (**Release as clean** or **Reject; never serve this content**), enters the **Scan or reputation result** and selects **Release as clean** or **Reject file**.

{% hint style="danger" %}
The uploader cannot release their own file. An attachment that was rejected is never served. The Console verifies every download against the recorded SHA-256 and refuses content that does not match.
{% endhint %}

| Attachment state | Meaning |
| --- | --- |
| **Quarantined** | Uploaded, awaiting a scan decision. Cannot be downloaded. |
| **Clean** | Released by another analyst. **Download** is available. |
| **Rejected** | Refused by review. Never served. |
| **Removed** | Removed with a reason. Only its receipt remains. |

A case holds at most 200 active attachments. The same file cannot be attached twice.

## Request a playbook response

1. In **Responses**, select **Request response**.
2. **Choose playbook**, set the **Dispatch expiry (UTC)** and select the reviewed alert evidence to disclose. Only selected references are disclosed. Raw events, comments and unselected evidence are excluded.
3. Select **Preview response** and read the scope.
4. Select **Confirm and queue response**. Select **Edit request and preview again** to change it first.

A transport receipt proves delivery only. After the playbook runs, record what you verified:

1. Select the response, then **Inspect latest journal**.
2. Choose the **Verified outcome**: **Requested outcome completed**, **Requested outcome failed**, **Effects rolled back** or **Unresolved outcome explicitly accepted**.
3. Enter **Findings and residual uncertainty** and the **Outcome evidence reference**.
4. Select **Record reviewed outcome**.

To stop steps that have not been dispatched, select **Withdraw later dispatch**, enter the **Reason** and confirm. An effect already dispatched may still complete, and withdrawal performs no rollback.

## Keep people and tickets informed

**Stakeholders** lists who is kept informed. Select **Add stakeholder** and choose the **Stakeholder type**:

- **User**: select a user (needs `users:read`).
- **Role**: select a role (needs `roles:read`).
- **External contact**: enter the **Name**, **Email address**, **Organization (optional)** and **Responsibility (optional)**.

Choose the **Notification preference**: **Not notified**, **When the case closes** or **On every status change**. Select **Add stakeholder**.

**External tickets** links tickets that track work for the case. Select **Link ticket**, choose the **System** (**Jira**, **ServiceNow**, **GitHub**, **GitLab** or **Other**), enter the **Ticket key** and **Current status**, and select **Link ticket**. The system and key are fixed once linked; link another ticket separately.

**Synchronized tickets** creates a ticket through an installed integration. The binding keeps the provider's ticket ID, the state the case requests, the last observed state and the delivery or read receipt. Atlas periodically reads Jira and ServiceNow tickets and verifies each requested transition against the same ticket. A closed Jira issue needs a configured **Reopen transition ID** to reopen. A resolved ServiceNow incident can return to In Progress. A closed or canceled incident is terminal. [Jira issue transitions](https://developer.atlassian.com/cloud/jira/platform/rest/v2/api-group-issues/) | [ServiceNow incident reopening](https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/reopen-incident-sow.html)

When a provider response is uncertain, review the receipt and the remote ticket. A known ticket can be read again before an authorized retry. An uncertain creation without a ticket ID stays on hold. Integrations without status readback show their last delivery receipt and the unavailable capability.

## Ask Forecast about an entity

When Forecast runs in the same deployment, **Intelligence requests** asks it what it knows about an indicator or entity in the case. Only the person who asked sees the answer.

1. Under **Intelligence requests**, select a suggestion such as **Ask Forecast about** followed by a value from the case, or select **Ask about another value**.
2. In **Ask about**, choose **An indicator** or **An entity (actor, malware, user, host, process)**. For an indicator, choose the **Indicator type** or leave **Let Forecast decide**.
3. Enter the **Value** and an optional **Question (optional)**.
4. Select **Ask**.

Select a request to read the answer. While it waits, select **Check for an update**; if it was not delivered, select **Send again**. See [Working with other products](../working-with-other-products.md) and the [Forecast documentation](/docs/forecast/README.md).

## Permissions

| Action | Permission |
| --- | --- |
| Read evidence, attachments, responses | `cases:read` |
| **Record review**, **Acknowledge unavailable evidence** | `cases:update` and `alerts:read` |
| **Add to case** from Discover search results, **Remove evidence**, attachments, stakeholders, tickets | `cases:update`; a new case also needs `cases:create` |
| **Add to case** from a record's **Document details** | `cases:read`, `cases:update`, `discover:read` and read access to the record's Index; a new case also needs `cases:create` |
| Bind or retry a synchronized ticket | `cases:read`, `cases:update` and `integrations:read` in the case's realm |
| **Request response** | `cases:update`, `alerts:read`, `soar:read` and `soar:run` |
| **Record reviewed outcome** | `cases:update` and `soar:read` |
| **Withdraw later dispatch** | `cases:update` |
| **Ask Forecast** | `discover:read` and `cases:read` |

## Troubleshooting

| Message | Cause and fix |
| --- | --- |
| `CONFLICT`: `the linked evidence changed; load and review its current snapshot` | Reopen the review and record a decision on the current snapshot. |
| `VALIDATION_001`: `select between 1 and 100 records to add as evidence` | Select 1 to 100 records. |
| `VALIDATION_001`: `the selected records exceed the 8 MiB evidence limit; select fewer records` | Capture fewer records. |
| `CONFLICT`: `a case holds at most 500 active evidence items; remove superseded evidence first` | Remove evidence that is no longer needed. |
| `CONFLICT`: `reopen the case before adding evidence` | The case is closed. Reopen it first. |
| `CONFLICT`: Reopen the case before attaching more evidence. | You attached a record to a closed case. Reopen it first. |
| `CONFLICT`: This event is already attached to the case. | The record is already on the case. No action needed. |
| `CONFLICT`: The record changed or its original Index is unavailable. Open it again in Discover. | Open the record again from Discover and add it again. |
| `VALIDATION_001`: name the record's Index exactly as Discover shows it | The record link carries a malformed Index. Open the record from Discover. |
| `CONFLICT`: `another analyst must release this file; the uploader cannot clear their own upload` | Ask a second analyst to record the scan result. |
| `CONFLICT`: `this attachment is quarantined; it can be downloaded after another analyst releases it` | Wait for the scan decision. |
| `CONFLICT`: `a case holds at most 200 active attachments; remove superseded files first` | Remove superseded attachments. |
| `CASE_ATTACHMENT_TOO_LARGE` | The file exceeds 64 MiB. |
| `CONFLICT`: `response scope, evidence or target changed; preview again before requesting execution` | Select **Edit request and preview again**. |
| `CONFLICT`: `response is still active or its journal changed; inspect it again before recording an outcome` | Select **Inspect latest journal**, then record the outcome. |

## Next steps

- [Manage cases](cases.md)
- [Search events in Discover](../analytics/discover.md)
- [Run SOAR playbooks](../response/soar.md)
