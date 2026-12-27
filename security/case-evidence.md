---
description: "Review linked alert evidence, capture Discover results, attach one record by its identity, quarantine attachments, request playbook responses, keep stakeholders and tickets on a case, and ask Forecast about a value."
tags: [Cases, Evidence, SOAR]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Collect and review case evidence

A case keeps five kinds of material: linked alerts, evidence captured from Discover, records attached by their identity, uploaded attachments and response requests. Each keeps where it came from and when it was added. A case closes only when its linked evidence and its response outcomes are reviewed. See [Manage cases](cases.md).

| You want to | Read |
| --- | --- |
| Review the evidence of linked alerts | [Review linked alert evidence](#review-linked-alert-evidence) |
| Keep search results as evidence | [Capture search results from Discover](#capture-search-results-from-discover) |
| Add one stored record | [Attach one record by its identity](#attach-one-record-by-its-identity) |
| Add a file | [Attach files](#attach-files) |
| Run a playbook from the case | [Request a playbook response](#request-a-playbook-response) |
| Keep people and tickets up to date | [Keep people and tickets informed](#keep-people-and-tickets-informed) |
| Ask threat intelligence about a value | [Ask Forecast about a value](#ask-forecast-about-a-value) |

## Review linked alert evidence

<figure><picture><source srcset="../.gitbook/assets/atlas-security-case-alerts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-case-alerts.webp" alt="The Linked alerts section of a case with each alert's severity, status, source and evidence review, and the actions of one alert: Open alert, Review linked evidence, Open in Discover and Unlink"></picture><figcaption><p>Linked alerts</p></figcaption></figure>

The table shows every alert as it stands now: its severity, its status, how often the problem was seen and when last. **Other cases** names the other cases that work on the same alert. An alert can be in many cases, and closing it in one place closes it everywhere.

Each linked alert keeps a snapshot of its evidence. Before the case closes or merges, record a decision on its current evidence. The **Evidence review** column says whether the alert's current evidence was reviewed, excluded or not yet looked at. Select an alert's row to open its actions:

1. **Open alert** opens the alert itself. **Review evidence** opens the alert's evidence for review, **Open in Discover** searches the alert's records in Discover, and **Remove from the case** takes the alert out of the case.

To review, select **Review evidence**, read the snapshot, choose the **Decision**, **Reviewed for this investigation** or **Exclude with reason**, enter **Review findings and reason** and select **Record review**. When the source alert is gone, the button reads **Acknowledge unavailable evidence**: acknowledging records the gap, and does not restore the evidence. If the alert's evidence changes after your review, review it again.

To add alerts, select them on [Alerts](alerts.md) and choose **Add to case**. One sheet adds at most 100 alerts.

### Add the alerts Atlas suggests

**Alerts that may belong here** lists alerts that are not closed and name the same user, host or address as an alert of this case, the most severe first. **Same as in this case** says what they have in common. Select **Add** to put one into the case, or its row to open it. The list shows 20 alerts; adding one brings the next.

## Capture search results from Discover

Use this to keep several records, or one query result, from a search as fixed evidence.

1. In [Discover](../analytics/discover.md), run a search, for example on the Windows pack Index `windows`.
2. Open **Search actions** and select **Add to case**.
3. Choose the **Evidence kind**: **Separate events** or **One query result**. Select the **Records**, or **Select all shown**.
4. Choose an existing case in **Select an open case**, or a new case with a **New case title** and **Priority**.
5. Enter the **Evidence title**, up to 200 characters, and the **Rationale**: why these records matter.
6. Select **Add N records to case**. A message confirms it, with **View case**.

Atlas checks each record against your search and keeps a fingerprint of its content. Under **Discover evidence**, select an item to read its **Query**, **Window**, **Records** and when it was captured. The content is checked against its fingerprint before it is shown.

The case keeps the content even after its Index deleted the events. Because no Index guards it any more, the content is shown only to people whose role reads whole events, and to the person who added it. Everyone else sees that it exists and who added it.

| Limit | Value |
| --- | --- |
| Records per capture | 1 to 100 |
| Size of one record | 1 MiB |
| Size of one capture | 8 MiB |
| Evidence items per case | 500 |

To remove an item, select **Remove evidence**, enter the **Reason** and confirm. Nothing can be removed while the case is on hold or closed.

## Attach one record by its identity

Use this to add a single stored record, for example one opened from an alert or a shared Discover link, without capturing a search.

1. Open the record's **Document details** in Discover. See [Open a record and trace its lineage](../analytics/event-details.md).
2. Select **Add to case**.
3. In **Add to**, choose **An open case** or **New case from this record**.
4. For an open case, choose it in **Case**. For a new case, keep or change the **New case title** and choose the **Priority**.
5. Enter **Why it belongs**, up to 4,000 characters.
6. Select **Add record**, or **Create case with this record**.

The case keeps the record by its identity: its ID, Index and time. Atlas reads the record again with your current access before attaching it, and it shows under **Attached records**. Attaching shares nothing: each reader of the case sees the record with their own access.

When the Index deletes the event, the case still opens it from its own copy and says so. If your role hides fields, the copy is kept without them.

A record that does not belong to the case can be taken off again. Select it under **Attached records**, choose **Take off the case**, enter the **Reason** and confirm. The case loses its copy, and its history keeps who did it and why. The record in its Index stays, and you can attach it again.

## Attach files

<figure><picture><source srcset="../.gitbook/assets/atlas-security-case-attach-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-case-attach.webp" alt="The Attach file sheet of a case with the file to upload, its description and Upload to quarantine"></picture><figcaption><p>Attach a file</p></figcaption></figure>

An uploaded file starts in quarantine, and another analyst records the scan result before anyone can download it. Under **Attachments**, select **Attach file**, then:

1. **File.** The file to attach, up to 64 MiB. Select **Choose a file**, or drop the file there. The field then shows its name and its size.
2. **Description (optional).** What the file is.
3. **Upload to quarantine** uploads it. If the connection breaks for longer than two minutes, upload the same file again: only the missing part is sent.

A second analyst then opens the attachment, selects **Record scan result**, chooses **Release as clean** or **Reject; never serve this content**, enters the **Scan or reputation result** and confirms.

{% hint style="danger" %}
The uploader cannot release their own file, and a rejected file is never served. Every download is checked against the file's recorded fingerprint, and content that does not match is refused.
{% endhint %}

| Attachment state | Meaning |
| --- | --- |
| **Quarantined** | Uploaded and waiting for a scan decision. It cannot be downloaded. |
| **Clean** | Released by another analyst. **Download** is available. |
| **Rejected** | Refused by review. It is never served. |
| **Removed** | Removed with a reason. Only its receipt remains. |

A case holds at most 200 attachments, and the same file cannot be attached twice.

## Request a playbook response

1. Under **Responses**, select **Request response**.
2. Choose the playbook in **Choose playbook**, set the **Dispatch expiry (UTC)** and select the reviewed alert evidence to share. Only what you select is shared: raw events, comments and other evidence are not.
3. Select **Preview response** and read what will run.
4. Select **Confirm and queue response**, or **Edit request and preview again** to change it.

A delivery receipt proves only that the request arrived. After the playbook runs, record what you verified:

1. Select the response, then **Inspect latest journal**.
2. Choose the **Verified outcome**: **Requested outcome completed**, **Requested outcome failed**, **Effects rolled back** or **Unresolved outcome explicitly accepted**.
3. Enter **Findings and residual uncertainty** and the **Outcome evidence reference**.
4. Select **Record reviewed outcome**.

To stop steps that have not started yet, select **Withdraw later dispatch**, enter the **Reason** and confirm. A step already started may still finish, and nothing is rolled back. See [Run SOAR playbooks](../response/soar.md).

## Keep people and tickets informed

**Stakeholders** lists who is kept informed. Select **Add stakeholder** and choose the **Stakeholder type**: a **User**, a **Role**, or an **External contact** with a **Name**, an **Email address**, an **Organization (optional)** and a **Responsibility (optional)**. Choose the **Notification preference**, **Not notified**, **When the case closes** or **On every status change**, and select **Add stakeholder**.

**External tickets** lists the tickets that track work for the case. Select **Link ticket**, choose the system (**Jira**, **ServiceNow**, **GitHub**, **GitLab** or **Other**), enter the **Ticket key** and **Current status**, and select **Link ticket**. The system and key cannot change once linked.

**Synchronized tickets** creates a ticket through an installed integration and follows it. Atlas reads Jira and ServiceNow tickets back from time to time, and checks each change the case asks for against the same ticket. When a reply from the ticketing system is uncertain, read the receipt and the ticket before you retry.

## Ask Forecast about a value

<figure><picture><source srcset="../.gitbook/assets/atlas-security-intel-ask-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-intel-ask.webp" alt="The Ask Forecast sheet on a case with the values found in the case to choose from, the Value and Type fields and an optional question"></picture><figcaption><p>Ask Forecast about a value</p></figcaption></figure>

When Forecast runs in the same deployment, **Intelligence requests** asks it what it knows about a value in the case. Only you see the answer. Select **Ask Forecast**, then:

1. **What to ask about.** The addresses, hosts and users found in the case. Select one to fill in the value.
2. **Value.** The indicator or entity to ask about.
3. **Type.** What kind of value it is, or **Let Forecast decide**.
4. **Question.** Optionally, what you want to know.
5. **Ask Forecast** sends the request.

Select a request to read the answer. See [Working with other technologies](../working-with-other-products.md) and the [Forecast documentation](/docs/forecast/README.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read evidence, attachments and responses | `cases:read` |
| **Record review**, **Acknowledge unavailable evidence** | `cases:update` and `alerts:read` |
| **Add to case** from search results, **Remove evidence**, attachments, stakeholders, tickets | `cases:update`, and `cases:create` for a new case |
| **Add to case** from **Document details** | `cases:read`, `cases:update`, `discover:read` and access to the record's Index, and `cases:create` for a new case |
| Create or retry a synchronized ticket | `cases:read`, `cases:update` and `integrations:read` |
| **Request response** | `cases:update`, `alerts:read`, `soar:read` and `soar:run` |
| **Record reviewed outcome** | `cases:update` and `soar:read` |
| **Withdraw later dispatch** | `cases:update` |
| **Ask Forecast** | `discover:read` and `cases:read` |
| Add a user or a role as a stakeholder | `users:read` or `roles:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The review is refused because the evidence changed | The alert's evidence changed after you opened it. | Open the review again and decide on the current snapshot. |
| The capture is refused | It holds no record, more than 100, or more than 8 MiB. | Select 1 to 100 records, or fewer large ones. |
| The case refuses more evidence | It holds 500 evidence items, or it is closed. | Remove evidence you no longer need, or reopen the case. |
| The record is already on the case | It was attached before. | Nothing: it is already there. |
| The record changed or its Index is unavailable | The record moved or was deleted since you opened it. | Open it again in Discover and add it again. |
| **The uploader cannot release their own file; another analyst must review it.** | You uploaded the file. | Ask another analyst to record the scan result. |
| **Quarantined: another analyst must release it after a scan before it can be downloaded.** | The file has not been scanned yet. | Wait for the scan decision. |
| The file is refused | It is over 64 MiB, attached already, or the case holds 200 attachments. | Attach a smaller file, or remove superseded ones. |
| The response is refused because something changed | The playbook, the evidence or the target changed after the preview. | Select **Edit request and preview again**. |
| The outcome is refused | The response is still running, or its journal changed. | Select **Inspect latest journal**, then record the outcome. |

## Next steps

- [Manage cases](cases.md)
- [Search events in Discover](../analytics/discover.md)
- [Run SOAR playbooks](../response/soar.md)
