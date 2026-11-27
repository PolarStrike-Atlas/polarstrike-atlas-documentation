---
description: "Assign, progress, regroup and close Atlas incidents, link them to cases and ask Forecast about their entities."
tags: [Incidents, Security Operations, Response targets]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Manage incidents

Each realm numbers its incidents as `INC-<n>`. You can open an incident directly or accept a proposal backed by alerts or a Hunt finding. The incident workspace brings together its owner, priority, response target, timeline and linked evidence. See [Review incident proposals](incident-candidates.md).

Alert proposals take their severity from member alerts. When you open an incident directly, you choose its severity and priority. Priority controls the order in which analysts work incidents.

<figure><picture><source srcset="../.gitbook/assets/atlas-case-lifecycle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-case-lifecycle.svg" alt="Alerts and Hunt findings become proposals, accepted proposals become incidents, and incidents link to cases whose closure sends a verdict to Forecast"></picture><figcaption><p>From alerts to proposals, incidents and cases.</p></figcaption></figure>

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `incidents:read`. Changes need `incidents:update`, and assignment needs `incidents:assign`. See [Permissions reference](../reference/permissions.md).
- To open an incident yourself, your role also needs `incidents:triage`.
- To resolve or close, the realm's incident dispositions are configured in the `atlas.vocabularies` policy. See [Atlas Settings](../data-management/settings.md).

## Work the queue

To open an incident, choose **Create incident** in the **Incidents** tab. Enter a title and the reason for opening it, choose severity and priority, then submit. The incident opens unassigned with a realm response target and a timeline entry that records your decision. Its first alert observation appears when an alert is attached. If the response is interrupted, use **Confirm previous changes** in the queue to recover the result.

**Export queue** downloads the full filtered queue across pages. Narrow the filters if they match more than 1,000 incidents. In an incident, **Export evidence package** downloads its displayed revision with incident history. Alert references and correlation components require `alerts:read`. A linked case reference requires `cases:read`. Restricted alert sections appear as JSON `null`. Each package supports up to 2,000 alert references, 2,000 correlations and 2,000 history entries, with an overall size limit of 8 MiB. Atlas records the export digest in its audit history.

1. Open **Security Operations**, then **Incidents**. The **Incidents** tab opens on the **Active** view, sorted by **Priority**.
2. Use the toolbar:
   - **View**: **Active**, **Assigned to me**, **Unassigned**, **Response target at risk**, **Resolved**, **Closed** or **Merged**. Clear it to list **All incidents**.
   - **Status**: `Open`, `Investigating`, `Contained`, `Resolved`, `Closed` or `Merged`.
   - Queue order: **Priority**, **Newest first**, **Oldest first**, **Response target** or **Recently updated**.
   - **Search titles and entities**: up to 200 characters.
3. Use **Table options** to save the queue layout, view, status, owner and order. Open **Manage views** there to edit, share or delete a saved view. Search text stays local to the current queue.
4. Select a row to open the incident. The breadcrumb returns you to the queue with its filters intact.

**Priority** order puts breached response targets first, then severity and priority. Ties are broken by compiler confidence, deadline and age.

<figure><picture><source srcset="../.gitbook/assets/atlas-incidents-queue-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-incidents-queue.png" alt="The Incidents queue showing INC numbers, status, severity, priority and response target state"></picture><figcaption><p>The active incident queue sorted by priority.</p></figcaption></figure>

### Assign several incidents

1. Select up to 100 rows.
2. Select **Assign selected**.
3. Choose the owner and select **Assign selected** in the sheet.

Each incident is assigned against the revision shown when you selected it. Incidents that changed are listed under **Items not applied**. **Retry the same assignment** applies the assignment to those items again.

## Review service levels and workload

Open **Incidents → Service levels**. Choose 24 hours, 7 days, 30 days or 90 days. **Compare previous period** shows how incident volume and response measures changed from the preceding period of the same length. Incidents are grouped by opening date. Compare median times to acknowledge, contain and resolve them. A measure with no observations shows **Not measured**.

Under **Analyst workload**, select an owner to open their active incidents, or select **Unassigned queue** to review incidents waiting for assignment. Use the **Incidents** tab with the active view and **Priority** order to work the highest-priority incidents across owners.

## Lifecycle and response targets

| Status | Meaning | Allowed next status |
| --- | --- | --- |
| `open` | Accepted, not yet worked. | `investigating`, `contained`, `resolved`, `closed` |
| `investigating` | Under active analysis. | `contained`, `resolved`, `closed` |
| `contained` | The threat is contained; work continues. | `investigating`, `resolved`, `closed` |
| `resolved` | Active work ended with a disposition. The last reversible state. | `investigating` (with a reason), `closed` |
| `closed` | Final. No further change or evidence. | None |
| `merged` | Final. Its alerts and work continue in the target incident. | Left only by **Unmerge** |

The response target is set from severity by the compiler policy: 60 minutes for `critical`, 240 for `high`, 1,440 for `medium` and 4,320 for `low` by default.

| Response target state | Meaning |
| --- | --- |
| `none` | No target applies. |
| `on track` | The deadline is ahead. |
| `at risk` | Less than 25 percent of the target time remains. |
| `breached` | The deadline passed while the incident is active. |
| `met` | Resolved or closed by the deadline. |
| `missed` | Resolved or closed after the deadline. |

## Work an incident

The incident page header shows `INC-<n>: <title>`, the status and severity badges, and the priority. Each action button explains why it is unavailable when the incident state or your permissions block it.

### Assign, edit and add notes

1. Select **Assign**, search **Find an owner**, choose the **Owner** and select **Save change**. Choose **Unassigned queue** to return the incident to the unassigned queue. Only accounts with incident access in the realm are offered, and assignment grants no access.
2. Select **Edit** to change the **Title** (up to 400 characters) or the **Priority**, then **Save change**.
3. On the **Timeline** tab, select **Add note**, enter the **Note** (up to 16,384 characters) and select **Save change**.

### Change the status

1. Select **Change status**.
2. Choose the **New status**. The list contains only the transitions the incident allows now.
3. For `resolved` or `closed`, choose a **Disposition**. The built-in dispositions are **True positive**, **Benign** and **False positive**. A disposition the realm retired stays selectable when it is already recorded.
4. Enter the **Reason / resolution note**. It is required when you reopen a resolved incident.
5. Select **Save change**, or **Close incident permanently** when the new status is `closed`.

{% hint style="warning" %}
Closing is final. A closed incident accepts no changes and no new evidence. Its history remains available.
{% endhint %}

Reopening a resolved incident keeps the original response deadline.

### Link or create a case

1. Under **Investigation case**, select **Link or create case**.
2. Choose the **Case action**:
   - **Link an existing case**: search in **Find a case** and select the **Destination case**. Closed, archived and merged cases are not offered.
   - **Create a case from this incident**: Atlas creates a case with the incident's title, severity and priority and references to its available alerts.
3. Select **Save change**.

Linking replaces any previous link. The previous case and the link history remain. See [Manage cases](cases.md).

### Ask Forecast about an entity

When Forecast runs in the same deployment, **Intelligence requests** asks it what it knows about an indicator or entity in the incident. The answer is given within the access of the person who asked.

1. Under **Intelligence requests**, select a suggestion such as **Ask Forecast intelligence about** followed by an IP address or domain from the incident entities, or select **Ask about another value**.
2. In **Ask about**, choose **An indicator** or **An entity (actor, malware, campaign)**. For an indicator, choose the **Indicator type**.
3. Enter the **Value** (up to 512 characters) and an optional **Question** (up to 2,000 characters).
4. Select **Ask**.

| Request state | Meaning |
| --- | --- |
| **Sending** | The request is being delivered. |
| **Waiting for an answer** | Forecast accepted the request. Select it, then **Check for an update**. |
| **Answered** | The answer is shown to the person who asked. |
| **Refused** | Forecast refused it with a code, for example `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` when the asker has no Forecast clearance. |
| **Not delivered** | Forecast was unavailable. Select **Send again**; the request keeps its id. |

See [Working with other products](../working-with-other-products.md) and the [Forecast documentation](/docs/forecast/README.md).

## Regroup alerts

Use **Merge**, **Split** and the **Detach alert** row action to change which alerts an incident holds, and **Unmerge** to reverse a merge. Each decision is recorded on the **Grouping decisions** tab. See [Regroup incident alerts](regroup-incidents.md).

When new correlated evidence matches an accepted incident, **Additional evidence awaiting review** appears. Select **Review proposed extension** to decide it. A pending extension blocks **Merge**.

## Recover an interrupted change

If a response is lost after you submit, **Confirm previous changes** appears above the queue or the incident. Select **Check result** to read the outcome. Select **Retry original change** to resend it, or **Abandon change** and then **Resolve and abandon** to stop a delayed request. If the change already committed, its original result is returned.

## Permissions

| Action | Permission |
| --- | --- |
| View the queue, an incident and its timeline | `incidents:read` |
| **Assign**, **Assign selected** | `incidents:assign` |
| **Edit**, **Change status**, **Add note**, **Merge**, **Unmerge**, **Split**, **Detach alert** | `incidents:update` |
| **Link an existing case** | `incidents:update` and `cases:read` |
| **Create a case from this incident** | `incidents:update` and `cases:create` |
| Open the linked case | `cases:read` |
| Open a member alert | `alerts:read` |
| **Ask Forecast** | `discover:read` and `incidents:read` |
| Show owner names under **Service levels → Analyst workload** | `users:read` |

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| `CONFLICT`: `the incident changed (revision N); reload it and review the latest revision before submitting` | Someone changed the incident. Reload and repeat the change. |
| `CONFLICT`: `an incident cannot move from <status> to <status>` | The transition is not allowed. Choose a status the list offers. |
| `CONFLICT`: `INC-<n> is closed; closed incidents are final and keep their history` | Closed incidents cannot change. Open a new investigation instead. |
| `VALIDATION_001`: `choose a disposition this realm offers (Atlas Settings, Vocabularies) to resolve or close an incident` | Choose a disposition from the list, or add one to the `atlas.vocabularies` policy. |
| `VALIDATION_001`: `give the reason for reopening a resolved incident` | Enter the reason when moving `resolved` to `investigating`. |
| **No product that answers intelligence requests is part of this deployment.** | Forecast is not composed with this Control Plane. |
| `EXCHANGE_RECEIVER_UNAVAILABLE` (503) | Forecast did not answer. Select **Send again** later. |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID`, `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The value or question is empty, malformed or too long. Correct it and ask again. |
| Merge, unmerge or split refused | See the troubleshooting table in [Regroup incident alerts](regroup-incidents.md#troubleshooting). |
| **The pending-command journal cannot be read.** | Browser session storage is blocked. Restore it before submitting another decision. |

## Next steps

- [Manage cases](cases.md)
- [Regroup incident alerts](regroup-incidents.md)
- [Review incident proposals](incident-candidates.md)
- [Review Vela proposals](vela-proposals.md)
- [Working with other products](../working-with-other-products.md)
