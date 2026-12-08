---
description: "Run a saved search on a schedule, be notified when it matches enough records, keep copies of its results, read every run, replay a failed window and deliver results to HTTPS integrations."
tags: [Saved searches, Schedules, Delivery]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Schedule a saved search

A schedule runs a saved search again and again, each time over its own fixed window, such as the last hour. It can notify you when the search matches enough records, keep a copy of what it returned and send that copy to an HTTPS integration. A schedule runs with the live access of the person who created it.

| You want to | Read |
| --- | --- |
| See the schedules of a saved search | [Open the schedules](#open-the-schedules) |
| Run a saved search on a schedule | [Add a schedule](#add-a-schedule) |
| Be told when it finds something | [Set the threshold and what is kept](#set-the-threshold-and-what-is-kept) |
| Read what each run found | [Read the run history](#read-the-run-history) |
| Send results to another system | [Deliver results automatically](#deliver-results-automatically) |
| Stop a schedule | [Pause or remove a schedule](#pause-or-remove-a-schedule) |

## Before you begin

- The search is saved from Discover. See [Save and run searches](saved-searches.md).
- You may change the saved search: you own it, or it is shared with you with **Edit definition**.
- For automatic delivery, an administrator has added an HTTPS JSON integration. See [Add an integration](/docs/platform/administration/add-an-integration.md).

## Open the schedules

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-schedules-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-schedules.webp" alt="The Saved-search schedules sheet with Add schedule and two schedules with their state, who they run as, recurrence, next run and last outcome"></picture><figcaption><p>Saved-search schedules</p></figcaption></figure>

Open **Analytics**, then **Saved Searches**. Select the saved search, then **More actions** and **Schedules and runs**.

1. **Add schedule** starts a new one. See [Add a schedule](#add-a-schedule).
2. **A schedule.** Select it to read its settings. **Edit schedule** and **More actions** hold everything you can do with it.
3. **State.** **Enabled**, **Paused**, or **Paused after failure** when Atlas paused it.
4. **Runs as.** **You**, or **Another operator** for a schedule someone else created.
5. **Next run** and **Last outcome**: when it runs next and how its last run ended.

Only the person who created a schedule can change its settings or read its runs. The owner of the saved search can also pause it. A saved search holds up to 20 schedules, and sharing the saved search never shares their results.

## Add a schedule

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-schedule-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-schedule-editor.webp" alt="The Schedule saved search sheet with the name, Enabled, the recurrence, the search window, the allowed late start, the execution budget, More actions and Save schedule"></picture><figcaption><p>Schedule saved search</p></figcaption></figure>

Select **Add schedule**. The **Schedule saved search** sheet opens.

1. **Schedule name.** How the schedule is listed and named in notifications.
2. **Enabled.** Clear it to save the schedule without running it.
3. **Recurrence.** **Fixed interval** with an **Interval (seconds)** from 300 (5 minutes) to 604800 (7 days), or **Daily**, **Weekly** or **Monthly** at a **Local time** in a **Timezone**, such as `Europe/London` or `UTC`. **Weekdays** or **Days of the month** pick the days, separated by commas.
4. **Search window (seconds).** How far back each run searches. Each window ends at the run's scheduled time, also after an outage.
5. **Allowed late start (seconds).** A run that cannot start within this time is recorded as a missed window.
6. **Execution budget (seconds).** How long a run may take, from 5 to 300.
7. **More actions**, then **Preview next runs**, shows the next five run times and the window each one searches. Preview before you save.
8. **Save schedule** saves it.

| Situation | What happens |
| --- | --- |
| First run | At once for a new fixed interval, or at the next matching local time. |
| After an outage | Missed run times are skipped, not run late. One overdue run may still start within the allowed late start. |
| A run is still going | The next run waits for it. A schedule runs one search at a time. |
| You lose access | The run fails and the schedule pauses until you enable it again. |
| Five failures in a row | The schedule pauses. |

## Set the threshold and what is kept

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-schedule-threshold-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-schedule-threshold.webp" alt="Further down the Schedule saved search sheet: Definition, Returned-record limit, the threshold, Notify me when the threshold is met and the saved version with its host parameter"></picture><figcaption><p>Definition and threshold</p></figcaption></figure>

Further down the same sheet:

1. **Definition.** **Pin a saved version** keeps one **Version**, whatever changes later. **Follow the current version** runs the saved search as it is at each run.
2. **Returned-record limit.** How many records a run keeps, from 1 to 1000.
3. **Threshold comparison** and **Matching-record threshold**, for example **Greater than** `0`: when a run counts as a match.
4. **Notify me when the threshold is met** sends you a Console notification. It is sent only after a complete, exact result.
5. **Version 3**, or the version you chose: the query each run uses, with a field for each parameter, such as **host**. Required parameters need a value.

Below these:

- **Run history retention.** **Maximum finished summaries** (10 to 5000) and **Summary lifetime (seconds)**: how many runs are listed, and for how long.
- **Retained results.** **Result lifetime (seconds)**: how long a copy of each run's records is kept. `0` keeps no copies; otherwise from 3600 (1 hour) to 2592000 (30 days).

A copy holds at most the returned-record limit and 8 MiB. A copy cut short says so. Automatic delivery needs copies, so keep the result lifetime above `0` to deliver results.

## Read the run history

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-schedule-runs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-schedule-runs.webp" alt="The Run history sheet of a schedule with Retained results and its runs with their status, matched records, coverage and whether the threshold was met"></picture><figcaption><p>Run history</p></figcaption></figure>

Open the schedule, select **More actions**, then **Run history**.

1. **Retained results** lists the kept copies of every run, until each one expires.
2. **A run.** Select it to read its window, saved version, duration, whether you were notified and why it failed.
3. **Status.** **succeeded**, **failed**, **queued** or **running**. **Missed window** and **Budget exceeded** say why a run did not finish.
4. **Matched.** How many records the run matched.
5. **Threshold met.** **Yes** when the run met the threshold.

On a run, **More actions** holds **Open retained rows** to read its kept copy, **Inspect captured result**, **Link execution to hunt** and **Deliveries**. Opening a copy never runs the search again, and it checks your current data access first.

### Replay a failed window

Open a failed run and select **Replay failed window**. A new run searches the same window with the same saved version, inputs and threshold, with your current data access. The failed run stays in the history, and the schedule itself does not change.

## Deliver results automatically

Open the schedule, select **More actions**, then **Configure automatic delivery**.

1. Tick **Enable automatic delivery**.
2. Optional: tick **Deliver only when the run meets its threshold**. Otherwise every successful run is delivered, even one that found nothing.
3. Under **Destinations**, choose up to eight HTTPS JSON integrations.
4. Select **Save delivery settings**.

Delivery sends the kept copy of each successful run. A retry sends the same copy again and never runs the search again. **Delivery history**, in the schedule's **More actions**, lists every send with its outcome.

{% hint style="warning" %}
A delivered result cannot be recalled. Saving new delivery settings stops only the sends that have not started.
{% endhint %}

## Pause or remove a schedule

Open the schedule and select **More actions**:

- **Pause schedule** stops future runs. Run history stays. Select **Edit schedule** and tick **Enabled** to start it again.
- **Remove unused schedule** deletes a schedule that has never run. A schedule with run history cannot be deleted: pause it instead.

## Who can do what

| To | You need |
| --- | --- |
| See schedules and their runs | `logs:read` |
| Add, change, preview, pause or remove a schedule, replay a run, change delivery | `logs:saved_searches:schedule`, and edit access to the saved search |
| Open retained results and deliveries | `discover:read` |
| **Link execution to hunt** | `hunts:read` and `hunts:manage` |

## If something goes wrong

Point at an unavailable action to read why.

| You see | Why | What to do |
| --- | --- | --- |
| **Add schedule** is unavailable: **Requires scheduling permission and edit access.** | Your role cannot schedule searches, or you may only view this saved search. | Ask for `logs:saved_searches:schedule`, or for edit access to the saved search. |
| **Save schedule** is unavailable: **Preview the next runs for these settings before saving.** | The settings changed since the last preview. | Select **More actions**, then **Preview next runs**, then save. |
| **Run history** is unavailable: **Result history is private to the executing user.** | Someone else created the schedule. | Ask the person who created it. |
| **Paused after failure** | The run failed five times in a row, or its creator lost access. | Open a run to read why, fix it, then enable the schedule again. |
| **Remove unused schedule** is unavailable | The schedule has run. | Pause it instead. |
| **Replay failed window** is unavailable | The run did not keep its original inputs, or another run is active. | Wait for the active run to finish, or run the saved search again in Discover. |

## Next steps

- [Save and run searches](saved-searches.md)
- [Generate and schedule reports](scheduled-reports.md)
- [Run a hunt](../security/hunts.md)
- [Add an integration](/docs/platform/administration/add-an-integration.md)
