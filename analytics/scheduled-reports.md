---
description: "Generate PDF and CSV reports from dashboards, Discover saved searches, incidents, cases or readiness assessments. Manage recipients, access and pack-installed schedules."
tags: [Reports, Dashboards, Delivery]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Generate and schedule reports

Open **Analytics** → **Reports** to preview a report, generate one immediately or schedule future runs. Each run records its source and outcome. A successful render produces a downloadable PDF or CSV artifact and a SHA-256 digest. Add recipients when you need email delivery.

<figure><picture><source srcset="../.gitbook/assets/atlas-reports-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-reports.png" alt="Atlas Reports displaying the Daily Windows Authentication Review schedule"></picture><figcaption><p>The Windows pack installs the Daily Windows Authentication Review schedule.</p></figcaption></figure>

## Before you begin

- Your role grants `reports:read` to see reports, `reports:manage` to create and change them, and `reports:run` to run, preview and retry deliveries. See [Permissions reference](../reference/permissions.md).
- Your role grants `discover:read`: the report runs with your Discover permissions. See [Search events in Discover](discover.md).
- Choose a source you can currently read in the same realm. To create a dashboard first, see [Build a dashboard](build-a-dashboard.md).
- To email reports, an administrator has configured SMTP. See [Configure SMTP](/docs/platform/administration/configure-smtp.md).
- For a dashboard report that runs as a service account, the account must exist and you must be able to delegate it. See [Create a service account](/docs/platform/identity/create-a-service-account.md).

## Schedule a report

1. Open **Analytics**, then **Reports**.
2. Select **Schedule report**.
3. Enter the **Name** (up to 160 characters).
4. Choose the source type and use its picker to select the record. The choices and the information included are listed below.
5. Choose the **Format** (**CSV** or **PDF**), **Time range** and **Frequency** (**Hourly**, **Daily** or **Weekly**).
6. For a daily or weekly schedule with a fixed local start, select **Run at a local time**. Enter **Local time** and an IANA **Time zone**, such as `Europe/Paris`. Daily schedules can run on selected days or every day. Weekly schedules require one weekday. A local time skipped by a daylight-saving change is omitted. A repeated time runs once.
7. Choose how to handle missed windows. Add recipients if you want email delivery. Leave the list empty to generate artifacts for authorized download.
8. Select **Schedule report**. Open the schedule and use **Generate fresh preview** to inspect a run before sending anything.

| Source type | What the report contains |
| --- | --- |
| **Dashboard** | The selected dashboard rendered over the report's time range using the approved dashboard queries. |
| **Saved search** | Results from the approved version of a Discover saved search. Details show the approved version. An edit to the saved search does not silently change the report. |
| **Incident** or **Case** | The record reference and revision, status, priority, severity, linked-alert count and dates. Open the original record for notes, evidence or attachments. |
| **Readiness assessment** | The selected assessment's status, evaluation and expiry times, evaluator version and truncation flag. Open the assessment for its underlying findings. |

Saving a new schedule assigns you as its owner and approves the source. A saved search or operational record requires a human owner with current access. For email from these sources, use an active realm member's verified primary address. The recipient needs access to the original source and, for saved searches, to the reported data. Preview and download use the viewer's current access.

| After an outage | Behavior |
| --- | --- |
| Off (default) | The report runs once for the most recent missed window and records the older ones as skipped. |
| On | The report runs every missed window in order, up to 24. Use it when each window matters. |

## Change recipients on the original schedule

1. Find the schedule in **Reports**. Choose **Edit recipients** from its row or its details.
2. Add each address with **Add recipient**. Use **Remove** beside an address to stop future delivery to it. Clearing the list keeps artifact generation enabled.
3. Select **Save recipients**. Reopen the schedule and check the list under **Recipients**. If another operator changed the schedule while you were editing it, reopen the current revision before trying again.

This also works on the original schedule installed by a pack. Its schedule ID and run history are preserved. Saving recipients on an unapproved pack schedule keeps it paused until you approve it. Use **Edit schedule** for the other editable settings. Use **Duplicate** → **Create copy** only when you want a separate schedule with its own owner and run history.

For older schedules with invalid or duplicate entries, the editor lists the recognized email addresses and counts the entries that need removal. Review the replacement list and select **Remove unsupported entries when I save** before saving.

## After installing or upgrading a pack

A new pack report starts without an owner or a next run. Open it in **Reports**, review its dashboard and recipients, then choose **Resume** to approve it under your permissions. Use **Preview**, inspect the artifact, then use **Run now** if you want to generate a run for the configured recipients.

When a pack upgrade retains a report under its existing pack key, Atlas updates the original schedule. Its ID, run history and recipient list stay with it through reconfiguration, upgrade and rollback. This includes an empty list and addresses that happen to match an older pack default. Changes to what the report renders can pause the schedule for review. Review the updated dashboard and choose **Resume** when ready. Newly added reports start with their own empty recipient lists. [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md)

## Read the report list

The list shows **Name**, **Tags**, **Report source**, **Frequency**, **Time range**, **Format**, **Status** and **Last run**. Filter by **Status** and **Format**.

| Status | Meaning |
| --- | --- |
| **Active** | The schedule runs. |
| **Paused** | The schedule is stopped. It resumes with **Resume**. A report the system paused shows why. |
| **Not approved yet** | Nobody has approved the report, so it cannot run. Resume it to run it with your permissions. |
| **Retired** | Permanently stopped. Runs and artifacts are kept for review. |

Under the status, a health summary appears when the latest run needs attention, for example **The latest artifact rendered but some recipients did not accept it.**

## Run and preview a report

- **Run now** queues a run for the configured recipients. Its link opens as soon as Atlas stores the request.
- **Preview** on the report row or **Generate fresh preview** in the schedule queues a preview without email delivery. When it completes, select **Open saved preview** to inspect the verified artifact.
- To reopen an existing preview of the current schedule revision, use **Open saved preview from** under **Generated runs**. Its timestamp identifies the original evaluation window. Generate a fresh preview to see newer data.

The run shows **Queued**, **Rendering**, and its eventual outcome. Reopening its link or refreshing the page resumes the status view. Atlas checks the requester's current access and the approved settings before the queued render starts. A retired report, missing execution identity or another active render prevents a fresh run.

If the connection ends while submitting, reopen the same page. **Check request again** looks up the original click. Inspect **Generated runs** and its delivery receipts before starting another delivery.

## Choose who the report runs as

Select a report to open its details. **Runs as** shows the **Owner**.

- To become the owner, pause the report and select **Take over**. Approval binds the report to your permissions and its approved source.
- To run a dashboard report as a service account, pause it, select **Use a service account instead (advanced)** and choose the account under **Service account (advanced)**. Choosing one requires permission to delegate it.

When the owner's account is disabled or loses Discover access, or the service account becomes unavailable, Atlas pauses the report and shows **Paused because its access stopped** with the reason.

## Review runs and deliveries

**Generated runs** in the report details lists every run. Filter by **Status** and **Kind** (**All runs**, **Delivered runs**, **Previews**).

| Run status | Meaning |
| --- | --- |
| **Rendering** | The artifact is being rendered. |
| **Sending** | The artifact rendered and is being delivered. |
| **Completed** | The artifact rendered and every recipient accepted it. |
| **Delivery incomplete** | The artifact rendered but some recipients did not accept it. |
| **Rendering error** | The run failed to render. The error shows under the status. |

Run actions:

- **Download** saves the artifact.
- **Delivery receipts** shows the **Artifact** SHA-256 and each attempt per recipient: **Sending**, **Accepted**, **Failed** or **Unconfirmed**.
- **Retry delivery** sends the same artifact again to the recipients you choose. It never renders the report again. For an **Unconfirmed** recipient, select **I understand the recipient may receive a duplicate**.
- **Withdraw artifact** removes the artifact's bytes, with a **Reason**. The SHA-256 and delivery receipts are kept.

{% hint style="warning" %}
Withdrawing an artifact cannot be undone: it can no longer be downloaded or delivered.
{% endhint %}

## Retire or delete a report

- **Retire** stops the schedule permanently, with an optional **Reason**. The report stays listed, and its runs, artifacts and delivery receipts stay available.
- **Delete** removes the schedule. Existing runs remain available, but the schedule cannot be restored. Confirm with **Delete schedule**.

To retire a pack-managed schedule permanently, remove its pack. To stop just the schedule, choose **Pause**. The pack controls the report's name, dashboard, format, frequency and time range. You can edit its recipients, choose its execution identity, change missed-window handling, or duplicate the schedule for a custom definition.

## Permissions

| Action | Permission |
| --- | --- |
| See report schedules, runs and receipts, download artifacts | `reports:read` |
| Schedule, duplicate, pause, resume, take over, retire, delete, withdraw an artifact | `reports:manage` |
| **Run now**, **Preview**, **Retry delivery** | `reports:run` |
| **Create new dashboard** in the schedule sheet | `dashboards:manage` |
| Choose a service account | `service_accounts:read` and `service_accounts:delegate` |

## Troubleshooting

| Code | Meaning | Fix |
| --- | --- | --- |
| `REPORT_EXECUTION_IDENTITY_REQUIRED` | Nobody has approved the report. | Resume it, or take it over. |
| `REPORT_OWNER_INACTIVE` | The owner's account is disabled, deleted or must change its password. The report paused. | Take it over to run it with your permissions. |
| `REPORT_OWNER_ACCESS_REVOKED` | The owner no longer has Discover access in this realm. | Take it over. |
| `REPORT_SERVICE_ACCOUNT_UNAVAILABLE` | The service account is disabled, expired or lost Discover access. | Choose another account, or run it with your permissions. |
| `REPORT_OWNER_REQUIRED` | Another person owns the report. | Take it over, or ask the owner. |
| `REPORT_PAUSE_REQUIRED` | The identity changes only while the report is paused. | Pause it first. |
| `REPORT_RUN_IN_PROGRESS` | The report is rendering or delivering. | Wait until the run finishes. |
| `REPORT_RENDER_BUSY` | The Control Plane could not start the render within its capacity window. | Retry after an active render completes. |
| `REPORT_INCOMPLETE_INPUT` | Atlas could not establish complete input coverage for an aggregate panel. | Check the panel's time range and Indexer coverage, then rerun the report. Top-N selections and estimated metrics are identified in the artifact when their inputs are complete. |
| `REPORT_RECIPIENT_SOURCE_ACCESS_REQUIRED` | An address could not be matched to a verified primary address with access to the report's source. | Check the recipient's address, realm membership and source permissions, then retry delivery. |
| `REPORT_RETIRED` | The report is retired. | Duplicate it to schedule a new one. |
| `REPORT_NOTHING_TO_RETRY` | Every recipient accepted the artifact, or the run had no recipients. | No action needed. |
| `REPORT_PREVIEW_NOT_DELIVERED` | Previews are never delivered. | Select **Run now**. |
| `REPORT_RUN_PREDATES_RECEIPTS` | The run predates artifact digests and delivery receipts. | Render a new run. |
| `REPORT_ARTIFACT_WITHDRAWN` | The artifact was withdrawn and its bytes removed. | Render a new run. |
| `PACK_MANAGED_ASSET` | A pack controls the field you tried to change. | Edit recipients on the original. For a different source, format or frequency, duplicate the schedule. |
| `REPORT_RECORD_ACCESS_REVOKED` or `REPORT_RECORD_SOURCE_UNAVAILABLE` | The reader lost access or the source is unavailable in this realm. | Check access to the incident, case or assessment before retrying. |
| `REPORT_RECORD_SOURCE_CHANGED` | The source record changed while Atlas was rendering. | Review the current record and start a fresh run. |
| `DASHBOARD_REFERENCED_BY_REPORTS` (on a dashboard) | Report schedules render the dashboard you try to delete. | Delete or move the schedules first. |

## Next steps

- [Use dashboards](dashboards.md)
- [Build a dashboard](build-a-dashboard.md)
- [Schedule a saved search](schedule-a-saved-search.md)
- [Configure SMTP](/docs/platform/administration/configure-smtp.md)
