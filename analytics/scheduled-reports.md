---
description: "Schedule PDF and CSV reports from dashboards, saved searches, cases and readiness assessments, approve pack reports, preview and run them, and read every run and delivery."
tags: [Reports, Dashboards, Delivery]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Generate and schedule reports

A report turns a dashboard, a saved search, a case or a readiness assessment into a PDF or CSV file, hourly, daily or weekly. Each run keeps its file, so people can download it later, and it can be emailed to recipients. Packs bring report schedules that wait for your approval.

| You want to | Read |
| --- | --- |
| Find a report | [Find a report schedule](#find-a-report-schedule) |
| Schedule a new report | [Schedule a report](#schedule-a-report) |
| Start a report a pack brought | [Approve a pack report](#approve-a-pack-report) |
| Check a report before it is sent | [Preview and run a report](#preview-and-run-a-report) |
| Read its runs and deliveries | [Read runs and deliveries](#read-runs-and-deliveries) |
| Change who receives it | [Change the recipients](#change-the-recipients) |
| Stop it | [Pause, retire or delete a report](#pause-retire-or-delete-a-report) |

## Find a report schedule

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-reports-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-reports.webp" alt="The Reports page with the search box, the Status and Format filters, Schedule report and the report schedules"></picture><figcaption><p>Reports</p></figcaption></figure>

Open **Analytics**, then **Reports**.

1. **Search report schedules** finds a report by its name or source.
2. **Status** shows only reports in the states you tick.
3. **Format** shows only **PDF** or **CSV** reports.
4. **Schedule report** starts a new one. See [Schedule a report](#schedule-a-report).
5. Select a row to open the report.
6. **Table options** chooses the columns and saves the layout as a view.

| Status | Means |
| --- | --- |
| **Active** | The report runs on its schedule. |
| **Paused** | The report is stopped until someone resumes it. A report Atlas paused says why. |
| **Not approved yet** | Nobody has approved it yet, so it does not run. See [Approve a pack report](#approve-a-pack-report). |
| **Retired** | Stopped for good. Its runs and files stay. |

## Schedule a report

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-report-schedule-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-report-schedule.webp" alt="The Schedule report sheet with the name, source type, source, frequency, time range, format, local time option and Schedule report"></picture><figcaption><p>Schedule report</p></figcaption></figure>

Select **Schedule report**.

1. **Name.** How the report is listed and named in emails.
2. **Source type.** **Dashboard**, **Saved search**, **Case** or **Readiness assessment**.
3. **The source.** The dashboard, saved search, case or assessment to report on.
4. **Frequency**, **Time range** and **Format.** How often it runs (**Hourly**, **Daily** or **Weekly**), the period each run covers, such as the last 24 hours, and the file it makes (**PDF** or **CSV**).
5. **Run at a local time** sets the **Local time** and **Time zone** of a daily or weekly report, and the days it runs.
6. **Schedule report** saves it and starts the schedule.

Below these, **Run each missed window after an outage** decides what happens after downtime: off, the report runs once for the latest missed period; on, it runs every missed period in order, up to 24. **Recipients** takes email addresses separated by commas. Leave it empty to keep the files for download only.

Saving approves access to the source and starts the schedule. The platform keeps the report running, independent of your account, and data access rules still apply to what it reads.

| Source | The report holds |
| --- | --- |
| **Dashboard** | The dashboard drawn over the report's time range. |
| **Saved search** | The results of the saved search version you approved. A later change to the saved search does not change the report. |
| **Case** | The case's status, priority, severity, linked alerts and dates. |
| **Readiness assessment** | The assessment's status, when it was evaluated and when it expires. |

## Approve a pack report

A pack's reports arrive with **Not approved yet**. Open the report, select **More actions**, then **Resume**. Resuming approves it, and it runs on its schedule from then on.

The pack sets the name, source, format, frequency and time range of its reports. You can change the recipients and what happens after an outage. For other changes, select **Duplicate** and change your copy. See [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md).

## Preview and run a report

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-report-details-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-report-details.webp" alt="A report open in its sheet with the Schedule section, the recipients, Run now and More actions"></picture><figcaption><p>A report</p></figcaption></figure>

Select a row to open the report.

1. **Schedule.** The source, **Frequency**, **Local delivery time**, **Time range**, **Format**, **Next run**, **Lifecycle**, what happens **After an outage**, the **Skipped windows** and **Health**.
2. **Recipients.** Who receives each run by email.
3. **Run now** runs the report and sends it to the recipients.
4. **More actions**: **Generate fresh preview**, **Pause** or **Resume**, **Edit recipients**, **Edit schedule**, **Duplicate**, **Run each missed window after an outage** (or **Run once after an outage**), **Retire** and **Delete**. A pack report has no **Retire** or **Delete**.

**Generate fresh preview** renders the report without sending it. When it is ready, open it to read the file. Preview before the first **Run now** of a new report.

## Read runs and deliveries

**Generated runs**, further down the report, lists every run. Filter by **Status** and by kind: **All runs**, **Delivered runs** or **Previews**.

| Run status | Means |
| --- | --- |
| **Queued** | Waiting to start. |
| **Rendering** | The file is being made. |
| **Sending** | The file is ready and is being emailed. |
| **Completed** | The file is ready and every recipient accepted it. |
| **Delivery incomplete** | The file is ready, but some recipients did not accept it. |
| **Rendering error** | The file could not be made. The reason shows under the status. |

On a run, download the file, open **Delivery receipts** to see each recipient's outcome, **Retry delivery** to send the same file again, or **Withdraw artifact** to remove the file. Retrying never renders the report again. For a recipient whose outcome is unknown, tick **I understand the recipient may receive a duplicate** first.

{% hint style="warning" %}
Withdrawing a file cannot be undone: nobody can download or receive it again. Its receipts stay.
{% endhint %}

## Change the recipients

Open the report, select **More actions**, then **Edit recipients**. Add each address with **Add recipient**, remove the ones that should stop receiving it, and save. This works on pack reports too. An empty list keeps the report running for download only.

Recipients receive a saved search, case or assessment report only when they may read that source themselves.

## Pause, retire or delete a report

- **Pause** stops the schedule. **Resume** starts it again.
- **Retire** stops it for good, with an optional reason. It stays listed with its runs and files.
- **Delete** removes the schedule. Its runs stay, but the schedule cannot come back.

A pack report goes away with its pack. To stop one sooner, pause it.

## Who can do what

| To | You need |
| --- | --- |
| See reports, runs and receipts, and download files | `reports:read` |
| Schedule, approve, change, pause, retire and delete | `reports:manage` |
| **Run now**, **Generate fresh preview**, **Retry delivery** | `reports:run` |
| Choose a dashboard, saved search, case or assessment as the source | Read access to that source |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Schedule report** is unavailable: **You have read-only access to reports.** | Your role cannot change reports. | Ask for `reports:manage`. |
| **Not approved yet** | A pack brought the report and nobody approved it. | Resume it. See [Approve a pack report](#approve-a-pack-report). |
| A run reads **Delivery incomplete** | Some recipients did not accept the email. | Open **Delivery receipts**, check the address, then **Retry delivery**. |
| **The saved recipient list needs repair.** | The list holds entries that are not valid addresses. | Open **Edit recipients**, tick **Remove unsupported entries when I save** and save. |
| A pack field cannot be changed | The pack sets it. | Change the recipients, or **Duplicate** the report and change your copy. |

## Next steps

- [Use dashboards](dashboards.md)
- [Schedule a saved search](schedule-a-saved-search.md)
- [Build a dashboard](build-a-dashboard.md)
- [Configure SMTP](/docs/platform/administration/configure-smtp.md)
