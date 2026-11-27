---
description: "Work open alerts in priority order from the Triage Queue: assign, acknowledge and close them singly or in bulk."
tags: [Alerts, Triage, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Work the triage queue

The **Triage Queue** lists every alert in your realm that still needs work, ordered so that the most urgent alert is first. An alert is the record a Detection Rule creates when its query matches. The queue holds alerts in two states: open (unacknowledged) and acknowledged (in progress). Closed alerts leave the queue.

Open **Triage Queue** under **Security Operations** (`/atlas/security/triage`).

<figure><picture><source srcset="../.gitbook/assets/atlas-triage-queue-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-triage-queue.png" alt="The Triage Queue with open alerts from the Windows pack sorted by priority"></picture><figcaption><p>The Triage Queue sorted by priority, with the In queue, Unacknowledged and Critical counters.</p></figcaption></figure>

## Before you begin

- Atlas licensed and enabled for your realm. See [Before you begin](../get-started/before-you-begin.md).
- `alerts:read` to see the queue, `alerts:ack` to assign and acknowledge, `alerts:close` to close. `alerts:manage` grants all three. See [Permissions](../reference/permissions.md).
- At least one enabled Detection Rule that creates alerts, for example a rule from the Windows pack. See [Create a Detection Rule](detection-rules.md) and [Install a pack](../data-ingest/packs.md).
- To see owner names instead of **Assigned**, `users:read`. See the [Platform documentation](/docs/platform/README.md).

## How the queue orders alerts

The **Priority** column is a number computed from the alert's severity and risk score:

`Priority = severity rank × 1000 + risk score`

| Severity | Severity rank | Example priority |
| --- | --- | --- |
| critical | 4 | A critical alert with risk score 90 has priority 4090. |
| high | 3 | The Windows rule **Password spray from one source** (risk score 70) has priority 3070. |
| medium | 2 | A medium alert with risk score 50 has priority 2050. |
| low | 1 | A low alert with risk score 20 has priority 1020. |

Severity always dominates: every critical alert sorts above every high alert. The risk score breaks ties within one severity. The queue opens sorted by **Priority**, highest first. Select any column header to sort by it instead.

The counters above the table show **In queue** (all active alerts in the realm), **Unacknowledged (loaded)** and **Critical (loaded)**. The two "loaded" counters count only the alerts loaded into the table so far.

## Work an alert

1. Start at the top row.
2. Select **Assign to me** (the person icon) to take ownership. The **Owner** column shows your name. The action is hidden when you already own the alert.
3. Select **Acknowledge** (the check mark) to tell the team you are working on it. The **Status** changes from `open` to `acknowledged`. The action is shown only for open alerts.
4. Select the row to open the alert and investigate. See [Investigate and close an alert](alerts.md).
5. When you finish, select **Close** (the cross) and confirm with **Close alert**. The alert leaves the queue.

To record a disposition such as **True positive** or **False positive** when you close, close the alert from its detail page instead. The queue's **Close** records no disposition.

## Work several alerts at once

1. Select the check boxes of the alerts.
2. Select **Acknowledge N** to acknowledge the selected open alerts, or **Close N** to close the selected alerts that are not already closed.
3. For **Close N**, confirm in the dialog.

One bulk action takes at most 500 alerts. With more than 500 selected, the buttons are disabled and show **Select at most 500 alerts per action.**

{% hint style="info" %}
A bulk action is all or nothing. If another analyst changed one of the selected alerts after your list loaded, Atlas changes none of them and reports a conflict. Refresh the list and select again.
{% endhint %}

## Narrow the queue

| Control | Effect |
| --- | --- |
| **Search loaded alerts** | Matches the alert title, summary and Detection Rule ID of loaded rows. |
| **Severity** filter | `critical`, `high`, `medium`, `low`. Select several to combine them. |
| **Workflow** filter | **Unacknowledged** (status `open`) or **In progress** (status `acknowledged`). |
| **Load more alerts** | Loads the next page. While alerts remain unloaded, the toolbar shows **Loaded N of M active alerts in priority order**. |

Search, sorting and filters apply to the loaded rows only. Load more alerts before you rely on a filter result.

The live indicator in the toolbar shows when the list was last refreshed.

## Status badges

| Badge | Meaning |
| --- | --- |
| `open` | Awaiting triage. Shown as **Unacknowledged** in the **Workflow** filter. |
| `acknowledged` | Someone acknowledged the alert. Triage is in progress. |

## Permissions

| Action | Permission |
| --- | --- |
| View the queue | `alerts:read` |
| **Assign to me** | `alerts:ack` or `alerts:manage` |
| **Acknowledge**, **Acknowledge N** | `alerts:ack` or `alerts:manage` |
| **Close**, **Close N** | `alerts:close` or `alerts:manage` |
| Show owner names | `users:read` |

Without the permission, the action is disabled and its tooltip says why, for example **You do not have permission to acknowledge alerts.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Queue clear** | No open or acknowledged alerts exist. | No action needed. New detections appear here in priority order. |
| `CONFLICT`: The alert changed. Refresh its triage state before applying this transition. | Another analyst or the Polaris SIEM connector changed the alert after your list loaded. | Refresh the page and repeat the action. |
| `CONFLICT`: Only an open alert can be acknowledged. Refresh its current state. | The alert was already acknowledged or closed. | Refresh the page. |
| `CONFLICT`: The selected alerts changed. No alerts were changed by this request. Refresh the selection. | One alert in a bulk selection changed. | Refresh and select again. |
| `VALIDATION_001`: at most 500 alerts per bulk operation | More than 500 alerts were sent in one bulk request. | Select at most 500 alerts. |
| `FORBIDDEN` | Your role lacks the permission for the action. | Ask an administrator for `alerts:ack` or `alerts:close`. |
| The **Owner** column shows **Assigned** | You lack `users:read`, so names cannot be resolved. | Ask for `users:read`, or open the alert to see its history. |

## Next steps

- [Investigate and close an alert](alerts.md)
- [Triage entity risk](risk.md)
- [Create a Detection Rule](detection-rules.md)
- [Cases](cases.md)
