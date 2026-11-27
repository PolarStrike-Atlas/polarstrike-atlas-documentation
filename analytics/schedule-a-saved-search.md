---
description: "Run a saved search on a recurrence, alert yourself when a threshold is met, keep result copies, deliver them to HTTPS integrations and replay a failed window."
tags: [Saved searches, Schedules, Delivery]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Schedule a saved search

A schedule runs a saved search on a recurrence. Each run searches its own fixed window that ends at the scheduled boundary, records a run summary, can notify you when a threshold is met, and can keep a copy of the returned rows for later review or delivery. A schedule runs with the live access of the person who created it.

## Before you begin

- A saved search of type `discover` exists. See [Save and run searches](saved-searches.md).
- Your role grants `logs:saved_searches:schedule` to add and change schedules, `logs:read` to read them, and `discover:read` to read retained results. See [Permissions reference](../reference/permissions.md).
- For automatic delivery, an administrator has added an enabled HTTPS JSON integration. See [Add an integration](/docs/platform/administration/add-an-integration.md).
- For threshold notifications, you read your Console notifications. See [Notification center](/docs/platform/notifications/notification-center.md).

## Add a schedule

1. Open **Analytics**, then **Saved Searches**.
2. On the saved search, select **Schedules and runs**. The sheet **Saved-search schedules** opens.
3. Select **Add schedule**.
4. Enter the **Schedule name** and leave **Enabled** selected.
5. Choose the **Recurrence**:
   - **Fixed interval**: set **Interval (seconds)**, from 300 (5 minutes) to 604800 (7 days).
   - **Daily**, **Weekly** or **Monthly**: set the **Timezone** as an IANA name such as `Europe/London` or `UTC`, and the **Local time**.
6. Set the **Search window (seconds)**: each window ends at the scheduled boundary, also after an outage.
7. Set **Allowed late start (seconds)**. A run that first starts later than this records its window as missed.
8. Set the **Execution budget (seconds)**, from 5 to 300 across all attempts.
9. In **Definition**, choose **Pin a saved version** and its **Version**, or **Follow the current version**.
10. Set the **Returned-record limit** (1 to 1000).
11. Optional: choose a **Threshold comparison** (**Greater than**, **At least**, **Less than**, **At most**, **Equal to**, **Not equal to**) and a **Matching-record threshold**, and select **Notify me when the threshold is met**.
12. Under **Run history retention**, set **Maximum finished summaries** (10 to 5000) and **Summary lifetime (seconds)** (3600 to 31536000).
13. Under **Retained results**, set the **Result lifetime (seconds)**: `0` keeps no copies, otherwise 3600 (1 hour) to 2592000 (30 days).
14. Select **Preview next runs** to see the next five boundaries and their windows, then select **Save schedule**.

{% hint style="info" %}
A threshold notification is delivered to your Console notifications only after a complete, exact result. A result copy holds at most the returned-record limit and 8 MiB; a limited result stays labelled as a prefix.
{% endhint %}

### How a schedule behaves

| Situation | Behavior |
| --- | --- |
| First run | Immediately for a new fixed interval, or at the next matching local time. An unchanged schedule keeps its next boundary. |
| After an outage | Missed boundaries are skipped forward, not replayed. One overdue boundary may still run within the allowed late start. |
| Concurrent runs | One run per schedule. A later firing waits for the active run to finish. |
| Access lost | The run fails with `SAVED_SEARCH_SCHEDULE_OWNER_UNAUTHORIZED` and the schedule pauses until its owner enables it again. |
| Failures | Invalid authority or parameters pause the schedule. Five consecutive failures also pause it. |

A saved search can have up to 20 schedules. Sharing a saved search never shares its scheduled results.

## Read the run history

1. In **Saved-search schedules**, select **Run history** on the schedule.
2. Select a run to see its **Status**, **Scheduled** time, **Window start**, **Window end**, **Saved version**, **Schedule revision**, **Duration**, **Notification delivered**, **Result copy expires**, and **Failure code** with **Failure** for a failed run.
3. Use **Open retained rows** or **Inspect captured result** to read the output, or **Link execution to hunt** to attach it to a hunt.

| Run status | Meaning |
| --- | --- |
| `queued` | Claimed for its boundary and waiting to start. |
| `running` | Searching its window. |
| `succeeded` | Finished. The summary, and the copy if retention is on, are kept. |
| `failed` | The search or its authority failed. The failure code says why. |
| `cancelled` | Stopped before it finished. |

### Replay a failed window

Open a `failed` run without a successor and use **Replay failed window**. The replay searches the same window with the original inputs. It needs retained original inputs and no other active execution.

## Review retained results

Select **Retained results** on the schedule. Result copies stay until their own expiry, even after run summaries are pruned, and opening one does not rerun the query. Each copy shows its **Run**, **Saved version**, **Window**, **Retained rows**, **Output**, **Expires** and **SHA-256**. Opening a copy checks your current data access again.

Select **Export this result** to download the copy. **Retained-result storage** shows **Your stored copies**, **Your stored bytes**, the **Per-result limit**, the **Shared realm limits** and the **Next expiry**. While storage is full, new copies cannot be published; existing copies stay intact.

## Deliver results automatically

1. In **Saved-search schedules**, select **Configure automatic delivery** on the schedule.
2. Select **Enable automatic delivery**.
3. Optional: select **Deliver only when the run meets its threshold**. Otherwise every successful retained result is delivered, including an empty one.
4. Under **Destinations**, add up to eight enabled HTTPS JSON integrations that accept the entire retained result.
5. Select **Save delivery settings**.

Delivery sends the retained JSON output of successful runs, so the schedule needs a result lifetime above `0`. Retries resend the stored result and never run the search again. To send one result by hand, open it and select **Deliver this result**; each send keeps its own attempts with **Outcome**, **HTTP response** and **Destination receipt**.

{% hint style="warning" %}
A dispatched result cannot be recalled. Saving a changed delivery policy stops only the older sends that have not started.
{% endhint %}

## Pause or remove a schedule

Select **Pause schedule**. The schedule's creator and the saved search owner can pause it. Select **Remove unused schedule** to delete a schedule that has never run. A schedule with run history cannot be deleted: pause it instead.

If a change does not confirm, the sheet shows **Unconfirmed schedule change**. Select **Check outcome** before making another change. **Cancel unconfirmed operation** stops an unfinished request but does not undo a committed change.

## Permissions

| Action | Permission |
| --- | --- |
| Add, edit, preview, pause or remove a schedule | `logs:saved_searches:schedule` |
| Change automatic delivery, deliver or replay a result | `logs:saved_searches:schedule` |
| Read schedules and run history | `logs:read` |
| Read retained results and delivery attempts, export a result | `discover:read` |
| Link a run to a hunt | `hunts:read` and `hunts:manage` |

Only the schedule's creator can change its settings or read its result history.

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| `SAVED_SEARCH_SCHEDULE_OWNER_UNAUTHORIZED` | The schedule owner lost the account, realm access, permission or share. The schedule paused. | Restore the access, then enable the schedule again. |
| `SAVED_SEARCH_SCHEDULE_CHANGED` | The schedule was disabled, changed or removed after the run was queued. | Check the schedule settings. |
| `SAVED_SEARCH_SCHEDULE_UNSUPPORTED` | No product in this deployment runs schedules for the search type. | Schedule a Discover saved search. |
| `SAVED_SEARCH_OWNER_REQUIRED` | Only the schedule's creator can change it or read its history. | Ask the creator. |
| `VALIDATION_001` with **schedule name must be 1 to 160 bytes** | The name is empty or too long. | Enter a shorter name. |
| `VALIDATION_001` with **max_results must be between 1 and 1000** | The returned-record limit is out of range. | Enter 1 to 1000. |
| `CONFLICT` with **this schedule has execution history; pause it instead of deleting it** | The schedule has run. | Pause it. |
| `CONFLICT` with **only a failed run without a successor can be replayed** | The run succeeded or was already replayed. | Open its latest attempt. |
| `CONFLICT` with **this older run did not retain its original inputs** | The run predates input retention. | Run the saved version as a new search. |

## Next steps

- [Save and run searches](saved-searches.md)
- [Schedule a dashboard report](scheduled-reports.md)
- [Run a hunt](../security/hunts.md)
- [Add an integration](/docs/platform/administration/add-an-integration.md)
