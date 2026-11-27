---
description: "Save a Discover search, turn it into a dashboard panel, visualization or Detection Rule, keep records as case or hunt evidence, and run it as a background job."
tags: [Discover, StrikeQL, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Act on search results

After a search in Discover, the search actions menu turns the current query into reusable work: a saved search, a dashboard panel, a visualization, a Detection Rule, case or hunt evidence, or a background job. Every action uses the query, Data View and time range of the search you last ran, not unsent edits in the query box.

## Before you begin

- You can run a search in Discover with `discover:read`. See [Search events in Discover](discover.md).
- Each action needs its own permission, listed in [Permissions](#permissions). See [Permissions reference](../reference/permissions.md).
- To keep records as evidence, a case or hunt exists or you can create one. See [Manage cases](../security/cases.md) and [Run a hunt](../security/hunts.md).

## Open the search actions menu

1. Run a search in Discover.
2. Hover or select the search actions control (**Search actions**) at the right end of the top bar.
3. Choose an action. Each opens a sheet titled with the action. Its subtitle shows the query (**Query:**), or **No query filter** for an empty query.

| Action | What it creates | Works with a pipeline |
| --- | --- | --- |
| **Save search** | A saved search with the query, Data View, time range and columns. | Yes |
| **Add to dashboard** | A query-driven panel on an existing or new dashboard. | No |
| **Create visualization** | A visualization in the library, built in the dashboard visualization editor. | No |
| **Create alert rule** | A Detection Rule from the query. | No |
| **Add to case** | Case evidence from returned records. | No |
| **Pin to hunt** | Hunt evidence from returned records. | No |
| **Run as background job** | A server-side run beyond the interactive deadline. | Yes |
| **Explain query (cost preview)** | A read plan per Indexer, without running the query. | No |
| **Inspect search** | The request, timings and counts of the last run. | Yes |

{% hint style="info" %}
A search opened from an alert keeps the alert's original sources. Before you save a search, dashboard panel, visualization or rule, choose a current Data View. Atlas refuses with **Choose a current data view before saving a reusable search, dashboard, visualization, or rule.**
{% endhint %}

## Save the search

1. Choose **Save search**.
2. Keep or change the **Name**. Add a **Description** if useful.
3. Select **Save search**. The confirmation reads **Saved search created.**

The new saved search is private to you. Share, schedule or version it in **Saved Searches**. See [Save and run searches](saved-searches.md).

## Add the search to a dashboard

1. Choose **Add to dashboard**.
2. In **Dashboard**, pick a dashboard, or **+ New dashboard…** and enter the **New dashboard name**.
3. Enter the **Panel title** and choose the **Visualization**: `bar`, `line`, `area`, `donut`, `metric` or `table`.
4. Select **Add panel**.

The panel lands at the bottom of the dashboard and is saved as a new dashboard version with the change note `Added panel "<title>" from Discover`. If someone saved the dashboard after Discover read it, the save is refused and you add the panel again. Refine the panel in the dashboard editor. See [Build a dashboard](build-a-dashboard.md).

## Create a visualization

**Create visualization** opens the same editor that dashboards use, filled from the query. Choose the chart type, groups and metrics, then select **Save to library** or **Apply and close**. Both store the visualization in the library, where any dashboard can add it with **Add from library**. A search over several Index patterns cannot be saved to the library: save the patterns as a Data View first.

## Create a Detection Rule

1. Choose **Create alert rule**.
2. Enter the **Rule name**.
3. Set **Severity** (`low`, `medium`, `high` or `critical`, default `medium`) and **Risk score** (0 to 100, default 50).
4. Set **Interval seconds** and **Lookback seconds** (at least 30 each, default 300).
5. Select **Create alert rule**. The confirmation reads **Alert rule created.**

The rule takes the query and Data View of the search, the description `Created from Discover.` and the tag `discover`. Review, deploy and enable it in **Detection Rules**. See [Create a Detection Rule](../security/detection-rules.md) and [Review and deploy a Detection Rule version](../security/detection-rule-details.md).

## Keep records as case or hunt evidence

{% tabs %}
{% tab title="Add to case" %}
1. Choose **Add to case**. The search must have returned records.
2. In **Evidence kind**, choose **Separate events** or **One query result**.
3. Select the **Records** to keep, or **Select all shown**.
4. In **Case target**, choose **Existing case** and **Select an open case**, or **New case** with a **New case title** and **Priority**.
5. Enter the **Evidence title** and the **Rationale**, then select **Add 3 records to case** (the button counts the records you chose). Select **View case** in the confirmation to open it.

The Control Plane checks each record against the result page that returned it to you, captures the query, its time window and the record content, and fixes them with a SHA-256. Later Index retention does not change the evidence. See [Collect and review case evidence](../security/case-evidence.md).
{% endtab %}
{% tab title="Pin to hunt" %}
1. Choose **Pin to hunt**. The search must be a filter search that returned records.
2. Choose a hunt that is not concluded, then the **Result page** and the **Evidence type**: **One event**, **Selected query results** or **One field value**.
3. Select the **Records**: exactly one, or up to 100 for **Selected query results**. For **One field value**, enter the **Field name**; the Control Plane extracts the value from the verified record.
4. Enter the **Evidence title** and **Why this matters**, then select **Pin to hunt**. The confirmation **Evidence retained in the hunt.** offers **Open hunt**.

Pins keep the exact returned content. New results do not replace them. See [Run a hunt](../security/hunts.md).
{% endtab %}
{% endtabs %}

## Run a search as a background job

Use a background job when a search is wider than the interactive deadline, for example after `SQL5004`.

1. Choose **Run as background job**. The job is submitted at once and the sheet shows its **Status**.
2. While it is `running`, select **Cancel** to stop it.
3. When it is `done`, select **Load results**, or **Load result** for a pipeline. Page through the results; **Download page CSV** saves the page you see.

A failed job shows its code and message, for example `SQL5003: scan ceiling exceeded`. Pages stay bound to that execution and to your authorization at the time.

## Check the cost and timing of a query

- **Explain query (cost preview)** shows what each Indexer would read for the query, without running it. Select **Re-run** after you change the search. It accepts filter queries only.
- **Inspect search** shows **Matches**, **Took** in ms, **Segments scanned** and **Fields**, a timing breakdown (**Planning**, **Segment scan**, **Materialize + serialize**, **CP merge and bind**, **Other server time**) and the exact **Request** as JSON.

See [Keep queries fast](/docs/strikeql/guides/performance.md).

## Export the matching records

Select **Export** on the **Documents** tab to queue a verified file of up to 100,000 records, or **CSV** to download the rows Discover has returned. See [Export search results](export-search-results.md).

## Write results with collect or outputlookup

A pipeline that ends with `collect` writes its rows into an Index, and one that ends with `outputlookup` replaces a lookup table. Discover asks **Run this terminal StrikeQL write?** with the target. Select **Run and write** to perform it. If the outcome is unknown, Discover keeps the operation and offers **Check receipt** or **Cancel write**. See [collect](/docs/strikeql/reference/commands/collect.md) and [outputlookup](/docs/strikeql/reference/commands/outputlookup.md).

{% hint style="warning" %}
`outputlookup` replaces the whole target lookup table with the returned rows. A completed write cannot be cancelled.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| **Inspect search**, **Explain query (cost preview)**, **Run as background job** | `discover:read` |
| **Save search** | `logs:saved_searches:manage` |
| **Add to dashboard** | `dashboards:manage` |
| **Create visualization** (save to the library) | `visualizations:manage` |
| **Create alert rule** | `detection_rules:manage` |
| **Add to case** | `cases:update`, or `cases:create` for a new case |
| **Pin to hunt** | `hunts:read` and `hunts:manage` |
| Run a pipeline that ends with `collect` or `outputlookup` | `indexes:manage` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **Run a search that returns records before adding them to a case.** | The search returned nothing. | Widen the query or time range and search again. |
| **Pipeline output rows are derived, not stored records.** | Cases and hunts keep stored records only. | Run a filter search instead of a pipeline. |
| **Run this query with the current Indexer runtime semantics before creating a background job.** | The search ran before the latest Indexer change. | Run the search again, then submit the job. |
| **indexes:manage permission is required for collect and outputlookup** | Your roles cannot write. | Ask for `indexes:manage`, or remove the write command. |

## Next steps

- [Save and run searches](saved-searches.md)
- [Build a dashboard](build-a-dashboard.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Export search results](export-search-results.md)
