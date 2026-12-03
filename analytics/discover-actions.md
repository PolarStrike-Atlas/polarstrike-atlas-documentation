---
description: "Turn a Discover search into hunt or case evidence, a saved search, a dashboard panel or a Detection Rule, run it as a background job, explain and inspect it, and ask Forecast about its values."
tags: [Discover, StrikeQL, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Act on search results

After a search in Discover, the search actions menu turns the search into other work: hunt or case evidence, a saved search, a dashboard panel, a Detection Rule or a background job. It also explains and inspects the search. Every action uses the query, Data View and time range of the search you last ran, not unsent edits in the query box.

## Before you begin

- You can run a search in Discover with `discover:read`. See [Search events in Discover](discover.md).
- Each action needs its own permission, listed in [Permissions](#permissions). See [Permissions reference](../reference/permissions.md).
- To keep records as evidence, an active hunt or an open case exists, or you can create a case. See [Run a hunt](../security/hunts.md) and [Manage cases](../security/cases.md).

## Open the search actions menu

1. Run a search in Discover.
2. Select the wrench icon (**Search actions**) at the right end of the top bar.
3. Choose an action. An action that cannot run now stays in the list; hover it to read why.

Most actions open a sheet titled with the action. Its subtitle shows the query (**Query:**), or **No query filter** for an empty query.

| Action | What it does | Works with a pipeline |
| --- | --- | --- |
| **Add to hunt** | Adds the search, or records from it, to an active hunt. | No |
| **Save as new saved search** | Saves the query, Data View, time range and columns as a new saved search. | Yes |
| **Update saved search** | Saves the search as a new version of the saved search you opened. Shown only when Discover was opened from a saved search. | Yes |
| **Add to dashboard** | Adds the search as a panel to an existing or new dashboard, from a quick form or the visualization editor. | No |
| **Create Detection Rule** | Opens the rule editor with the query and the Data View or Index. | Yes |
| **Add to case** | Keeps returned records as case evidence. | No |
| **Run as background job** | Runs the search on the server beyond the interactive deadline. | Yes |
| **Explain query** | Shows what each Indexer would read, without running the query. | No |
| **Inspect search** | Shows what ran, which Indexers answered, where the time went and how complete the result is. | Yes |
| **Ask Forecast about this search** | Asks Forecast about a value in the results shown. Shown only when Forecast is licensed in your realm. | Yes |

{% hint style="info" %}
A search opened from an alert keeps the alert's original sources. Before you save a search, add a dashboard panel or create a rule, choose a current Data View. Atlas refuses with **Choose a current data view before saving a reusable search, dashboard, visualization, or rule.**
{% endhint %}

## Add the search to a hunt

1. Choose **Add to hunt**. The search must be a filter search that returned records.
2. In **Hunt**, choose an active hunt. A planned hunt reads **Start this hunt before adding results to it.**, and a concluded or archived hunt cannot be chosen.
3. In **What to add**, choose one of:
   - **This search**: the hunt keeps the exact search execution. Optionally choose a **Step**; the search becomes that step's results.
   - **One event**: one returned record.
   - **Selected query results**: up to 100 returned records.
   - **One field value**: one record and a **Field name**. The Control Plane extracts the value from the verified record.
4. If the search returned several pages, choose the **Result page**, then select the **Records**.
5. Enter the **Search title** or **Evidence title**, and the **Investigation note** or **Why this matters**.
6. Select **Add to hunt**. The confirmation **Search added to the hunt.** or **Evidence retained in the hunt.** offers **Open hunt**.

Pinned records keep the exact returned content. New results do not replace them. When Discover was opened from a hunt step, the sheet starts on that hunt and step with **This search** selected. See [Run a hunt](../security/hunts.md).

## Save the search

1. Choose **Save as new saved search**.
2. Keep or change the **Name**. Add a **Description** if useful.
3. Select **Save search**. The confirmation reads **Saved search created.**

The new saved search is private to you. Share, schedule or version it in **Saved Searches**. See [Save and run searches](saved-searches.md).

### Update the saved search you opened

When you open a saved search in Discover, the menu also offers **Update saved search** (**Update saved search template** for a search with parameters).

1. Change the query and run it.
2. Choose **Update saved search**.
3. In **Save a new search version**, enter a **Change note** of up to 2,000 bytes, then select **Save version**.

The action is unavailable, with the reason in its tooltip, when a newer version of the saved search exists (open that version first), when the search is not a Discover search, when the search uses an alert's original sources, or without edit access to the saved search.

## Add the search to a dashboard

1. Choose **Add to dashboard**.
2. In **Dashboard**, pick a dashboard you can edit, or **+ New dashboard…** and enter the **New dashboard name**. Dashboards a pack manages are not listed: duplicate one first to add panels to it.
3. Enter the **Panel title** and choose the **Visualization**: `bar`, `line`, `area`, `donut`, `metric` or `table`.
4. Select **Add panel**, or **Build in the editor** to shape the panel first.

**Build in the editor** opens the visualization editor that dashboards use, filled from the search. Choose the chart type, groups and metrics with the live preview, then select **Apply and close** to add the panel to the dashboard you chose. **Save to library** in the editor's **More actions** menu also keeps the visualization in the library, where any dashboard can add it with **Add from library**. A StrikeQL panel stays on its dashboard and cannot be saved to the library.

The panel lands at the bottom of the dashboard and is saved as a new dashboard version with the change note `Added panel "<title>" from Discover`. If someone saved the dashboard after Discover read it, the save is refused and you add the panel again. See [Build a dashboard](build-a-dashboard.md).

## Create a Detection Rule

1. Choose **Create Detection Rule**. The action is listed only when your role grants `detection_rules:read` and `detection_rules:manage`.
2. The **Create detection rule** sheet opens with the query, the Data View or Index of the search and the tag `discover`.
3. Complete the rule and select **Create rule**.

A pipeline that carries an inherited dashboard scope is refused with **Include the inherited filter in the Detection Rule query before creating it.** Review, deploy and enable the rule in **Detection Rules**. See [Create a Detection Rule](../security/detection-rules.md).

## Keep records as case evidence

1. Choose **Add to case**. The search must be a filter search that returned records.
2. In **Evidence kind**, choose **Separate events** or **One query result**.
3. Select the **Records** to keep, up to 100, or **Select all shown**.
4. Choose **Existing case** and **Select an open case**, or **New case** with a **New case title** and **Priority**.
5. Enter the **Evidence title** and the **Rationale**, then select **Add 3 records to case** (the button counts the records you chose). Select **View case** in the confirmation to open it.

The Control Plane checks each record against the result page that returned it to you, captures the query, its time window and the record content, and fixes them with a SHA-256. Later Index retention does not change the evidence. To add one record by its identity, use **Add to case** in the record's **Detections** view instead. See [Open a record and trace its lineage](event-details.md) and [Collect and review case evidence](../security/case-evidence.md).

## Run a search as a background job

Use a background job when a search is wider than the interactive deadline, for example after `SQL5004`.

1. Choose **Run as background job**. The job is submitted at once and the **Background job** sheet shows its **Status**.
2. While it is `running`, select **Cancel job** to stop it.
3. When it is `done`, select **Load results**, or **Load result** for a pipeline. Page through the results, 100 records a page. **Export CSV** saves up to 10,000 rows of the job's results.

A failed job shows its code and message. Pages stay bound to that execution and to your authorization at the time. **Running jobs** on the **Query History** page lists the background jobs that are still running. See [Review your query history](query-history.md).

## Explain and inspect a search

- **Explain query** shows, for each Indexer, the **Segments to read**, **Records to scan**, **Estimated scan bytes** and **Workload**, then **How the search narrows** from stored segments to the time window, field filters and message terms. It does not run the query. Select **Re-run** after you change the search. It accepts filter queries only.
- **Inspect search** lays out the last run in sections: **What ran** (query, time range, Data View, time basis and kind), **Indexers** (which Indexers answered and the segments they read), **Timing** (**Queued**, **Planning**, **Segment scan**, **Materialize**, **Merge** and **Total**, with a chart), and **Result** (matches, whether the count is exact, coverage, frozen data and warnings). **Copy request** copies the exact request.

See [Keep queries fast](/docs/strikeql/guides/performance.md).

## Ask Forecast about the results

1. Choose **Ask Forecast about this search**. It is unavailable until the search returns results.
2. The sheet lists the distinct values in the results shown, detected indicators and entities first. Ask about one, or type your own question.
3. **Requests and answers** lists the requests you made from Discover in this realm, newest first. Select one to see its receipt and answer.

See [Read received intelligence](../response/received-intelligence.md).

## Export the matching records

Select **Export** on the **Documents** tab to queue a verified file of up to 100,000 records, or **CSV** to download up to 10,000 of the rows Discover has returned. See [Export search results](export-search-results.md).

## Write results with collect or outputlookup

A pipeline that ends with `collect` writes its rows into an Index, and one that ends with `outputlookup` replaces a lookup table. Discover asks **Run this terminal StrikeQL write?** with the target. Select **Run and write** to perform it. If the outcome is unknown, Discover keeps the operation and offers **Check receipt**, **Retry exact write** or **Cancel write**. See [collect](/docs/strikeql/reference/commands/collect.md) and [outputlookup](/docs/strikeql/reference/commands/outputlookup.md).

{% hint style="warning" %}
`outputlookup` replaces the whole target lookup table with the returned rows. A completed write cannot be cancelled.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| **Inspect search**, **Explain query**, **Run as background job** | `discover:read` |
| **Save as new saved search**, **Update saved search** | `logs:saved_searches:manage` |
| **Add to dashboard** | `dashboards:manage` |
| **Save to library** in the visualization editor | `visualizations:manage` |
| **Create Detection Rule** | `detection_rules:read` and `detection_rules:manage` |
| **Add to case** | `cases:update`, and `cases:create` for a new case |
| **Add to hunt** | `hunts:read` and `hunts:manage` |
| **Ask Forecast about this search** | `discover:read`, with Forecast licensed in the realm |
| Run a pipeline that ends with `collect` or `outputlookup` | `indexes:manage` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **Run a search that returns records before adding them to a case.** | The search returned nothing. | Widen the query or time range and search again. |
| **Pipeline output rows are derived, not stored records.** | Cases and hunts keep stored records only. | Run a filter search instead of a pipeline. |
| **Run this query with the current Indexer runtime semantics before creating a background job.** | The search ran before the latest Indexer change. | Run the search again, then submit the job. |
| **Select a data view or Index to save a reusable search.** | The search uses an alert's original sources. | Choose a current Data View and search again. |
| **indexes:manage permission is required for collect and outputlookup** | Your roles cannot write. | Ask for `indexes:manage`, or remove the write command. |

## Next steps

- [Save and run searches](saved-searches.md)
- [Build a dashboard](build-a-dashboard.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Export search results](export-search-results.md)
