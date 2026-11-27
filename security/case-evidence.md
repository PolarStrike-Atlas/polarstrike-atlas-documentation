---
description: "Review linked alert evidence, capture Discover results, quarantine attachments, request playbook responses and keep stakeholders and tickets on a case."
tags: [Cases, Evidence, SOAR]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Collect and review case evidence

A case keeps four kinds of material: linked alerts, evidence captured from Discover, uploaded attachments and response requests. Each one keeps its origin, the revision it was recorded against and a timeline entry. A case cannot close until its linked evidence and response outcomes are reviewed. See [Manage cases](cases.md).

## Before you begin

- A case exists. See [Manage cases](cases.md).
- Your role grants `cases:read` and `cases:update`. Evidence reviews also need `alerts:read`. See [Permissions reference](../reference/permissions.md).
- To request a response, your role grants `soar:read` and `soar:run`, and the realm has a versioned playbook. See [SOAR](../response/soar.md).
- To capture search results, you can run searches in Discover. See [Discover](../analytics/discover.md).

## Review linked alert evidence

Each linked alert keeps a retained snapshot of its evidence. Before closure or merge, record a decision for its current evidence version.

1. In **Linked alerts**, use the **Review linked evidence** row action.
2. Read the retained snapshot in **Review linked alert evidence**.
3. Choose the **Decision**: **Reviewed for this investigation** or **Exclude with reason**.
4. Enter **Review findings and reason**.
5. Select **Record review**.

When the source alert is gone, the sheet says so and the submit button reads **Acknowledge unavailable evidence**. Acknowledging records the effect of the gap. It does not restore or verify the evidence.

If the alert's evidence changes after your review, the review no longer counts and closure shows `evidence_unreviewed` again.

To remove an alert reference, use **Unlink alert**. To add alerts, use **Add to case** on the [Alerts](alerts.md) page; one command links at most 200 alerts.

## Capture evidence from Discover

1. In [Discover](../analytics/discover.md), run a search, for example on the Windows pack Index `windows`.
2. Choose **Add to case**.
3. Choose the **Evidence kind**: **Separate events** or **One query result**. For events, select the **Records** (or **Select all shown**).
4. Choose the **Case target**: **Existing case** and select an open **Case**, or **New case** with a **New case title** and **Priority** (needs `cases:create`).
5. Enter the **Evidence title** and select **Add N records to case**.

Atlas checks each record against your search execution and fixes its content with a SHA-256 digest. In **Discover evidence**, select an item to read its **Query**, **Window**, **Records**, **Execution** and **Evaluated at**. The content is verified in the browser against its SHA-256 before display.

| Limit | Value |
| --- | --- |
| Records per capture | 1 to 100 |
| Size of one record | 1 MiB |
| Size of one capture | 8 MiB |
| Active evidence items per case | 500 |

To remove an item, select **Remove evidence**, enter the **Reason** and confirm. Removal is refused while the case is on hold or closed.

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

**Synchronized tickets** creates a ticket through an installed integration. The binding keeps the provider's ticket ID, the state the case requests, the last observed state and the delivery or read receipt. Atlas periodically reads Jira and ServiceNow tickets and verifies each requested transition against the same ticket. A closed Jira issue needs a configured **Reopen transition ID** to reopen. A resolved ServiceNow incident can return to In Progress. A closed or canceled incident is terminal. [Jira issue transitions](https://developer.atlassian.com/cloud/jira/platform/rest/v2/api-group-issues/) · [ServiceNow incident reopening](https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/reopen-incident-sow.html)

When a provider response is uncertain, review the receipt and the remote ticket. A known ticket can be read again before an authorized retry. An uncertain creation without a ticket ID stays on hold. Integrations without status readback show their last delivery receipt and the unavailable capability.

**Intelligence requests** asks Forecast about an indicator or entity in the case, as on an incident. See [Ask Forecast about an entity](incidents.md#ask-forecast-about-an-entity).

## Permissions

| Action | Permission |
| --- | --- |
| Read evidence, attachments, responses | `cases:read` |
| **Record review**, **Acknowledge unavailable evidence** | `cases:update` and `alerts:read` |
| **Add to case** from Discover, **Remove evidence**, attachments, stakeholders, tickets | `cases:update` |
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
| `CONFLICT`: `another analyst must release this file; the uploader cannot clear their own upload` | Ask a second analyst to record the scan result. |
| `CONFLICT`: `this attachment is quarantined; it can be downloaded after another analyst releases it` | Wait for the scan decision. |
| `CONFLICT`: `a case holds at most 200 active attachments; remove superseded files first` | Remove superseded attachments. |
| `CASE_ATTACHMENT_TOO_LARGE` | The file exceeds 64 MiB. |
| `CONFLICT`: `response scope, evidence or target changed; preview again before requesting execution` | Select **Edit request and preview again**. |
| `CONFLICT`: `response is still active or its journal changed; inspect it again before recording an outcome` | Select **Inspect latest journal**, then record the outcome. |
| `CONFLICT`: `reopen the case before adding evidence` | The case is closed. Reopen it first. |

## Next steps

- [Manage cases](cases.md)
- [Discover](../analytics/discover.md)
- [SOAR](../response/soar.md)
- [Manage incidents](incidents.md)
