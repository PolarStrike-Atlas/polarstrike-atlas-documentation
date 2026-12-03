---
description: "Search stored Telemetry and Security Events with StrikeQL in Discover, read the results and coverage, build the query from fields and values, and stream new records in Real Time."
tags: [Discover, Search, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Search events in Discover

Discover is the Atlas search workspace. You choose a Data View, write a StrikeQL query, pick a time range, and Discover returns the matching records with a histogram and field statistics. A Data View is a named set of Index patterns, for example the `Windows` Data View that the Windows pack creates over the Index `windows`. A record is one stored event in an Index.

<figure><picture><source srcset="../.gitbook/assets/atlas-search-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-search-flow.svg" alt="A Discover search goes from the query to the Control Plane, which resolves the Data View, then to the Indexers that hold the Backing Indexes, back to the Control Plane for the merge, and into the Documents tab, histogram and Field statistics"></picture><figcaption><p>How one Discover search runs.</p></figcaption></figure>

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `discover:read`. Real Time streaming, the **Lineage** and **Detections** views of a record and record links also need `events:read`. See [Permissions reference](../reference/permissions.md) and [Assign a role](/docs/platform/identity/assign-a-role.md).
- At least one Atlas Indexer is enrolled and online. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md) and [Manage Indexers](../data-management/indexers.md).
- An Index holds data, for example from the Windows pack. See [Install a pack](../data-ingest/packs.md) and [Manage Indexes](../data-management/indexes.md).
- A Data View covers that Index. See [Manage Data Views](../data-management/data-views.md).

## Run a search

1. Open **Analytics**, then **Discover**.
2. Open the source control at the left of the top bar. It reads **Data view** or **Index**, whichever the search reads. On the **Data views** tab, type in **Search data views** to filter the list by name or Index pattern, then choose a Data View. To search one Index, open the **Indexes** tab and choose it. With no selection, Discover opens the `Everything` Data View that Atlas Essentials creates over every Index (`*`).
3. Type a query in the box labelled **Search with StrikeQL**. Field names and values autocomplete from the Data View's field catalog.
4. Choose a time range (see [Choose the time range](#choose-the-time-range)).
5. Select **Search**, or press Enter. While a search runs, the button reads **Stop**: select it to stop the search and keep the records already received.

{% code title="Successful interactive Windows logons, without computer accounts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
```
{% endcode %}

A query is a filter, or a filter followed by pipeline stages after `|`. A pipeline returns a table instead of records. An empty query searches every record of the source. See [Search](/docs/strikeql/reference/syntax/search.md) and [Build tables and charts with pipelines](/docs/strikeql/guides/pipelines-in-practice.md).

{% code title="Failed logons per source address" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures, dc(actor.user.name) AS accounts by src_endpoint.ip
| sort -failures
```
{% endcode %}

The **Search** button stays disabled until the Control Plane has validated the exact query. Its tooltip names the reason, for example **Wait for the Control Plane to validate this exact StrikeQL document**. A query can be at most 4,096 bytes.

### Format and expand the query

The icons in the query box format the query one pipeline stage per line (**Format StrikeQL, one stage per line**) and open the full-screen editor (**Expand StrikeQL editor**), where the button reads **Run search**.

The full-screen editor header names the field catalog it completes from, for example **214 fields in Windows**. It lists every field of the source. A field that a filter cannot search is still listed, with a note, and the header tooltip counts those fields. Press Escape or select **Exit expanded query editor** to return to the bar.

If you leave Discover with an unsent query, the next visit offers it as **Unsent query from** a time, with **Restore** and **Discard**.

### Generate a query with Ask AI

When an AI model serves your realm, the query box shows **Ask AI**. Describe the search in plain language, for example "failed logins per user, most first", and select **Generate query**. The engine validates the generated StrikeQL before it replaces the query. The control is hidden while no model is configured. See [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).

## Choose the time range

Open the time range control and use one of its tabs:

| Tab | What you set |
| --- | --- |
| **Quick select** | **Last** or **Next**, an amount and a unit, then **Apply**. **Common ranges** lists presets from **Last 5 minutes** to **Last 5 years**, plus **Today**, **Yesterday**, **This week**, **Previous week**, **This month** and **This year**. |
| **Absolute range** | **Start date and time** and **End date and time**, then **Apply absolute range**. The end must be on or after the start. |

The auto-refresh control beside it reruns the search every **5 sec**, **10 sec**, **30 sec**, **1 min**, **5 min** or **15 min**, or stays **Off**. Auto-refresh waits while you read a page other than the first. See [Time ranges](/docs/strikeql/reference/syntax/time-ranges.md).

You can also choose the range on the histogram:

- Drag across the histogram to search exactly the range between the two ends of the drag. The range is not snapped to bucket edges, and the new search is bucketed more finely.
- Select a bar to search exactly that bucket.

## Read the results

<figure><picture><source srcset="../.gitbook/assets/atlas-discover-results-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-discover-results.png" alt="Discover showing Windows Security logon events for the last 24 hours with the histogram, the field rail and the Documents tab"></picture><figcaption><p>Discover with the Windows Data View selected.</p></figcaption></figure>

| Area | What it shows |
| --- | --- |
| Histogram | Records per interval. Set the interval (**Auto interval**, or **Millisecond** to **Year**) and an optional breakdown field (**No breakdown** by default). Hover the chart to read the exact time under the pointer and the interval that contains it, or **No data in this interval**. **Show histogram** and **Hide histogram** toggle it. |
| **Documents** tab | The matching records, newest first, with the match count in the tab label. |
| **Field statistics** tab | The top values and coverage of each field. The line above the list names its basis: all the examined records, or the newest matching records when the statistics are a sample. Scalar values only; arrays and nulls are not counted. |
| Field rail | The fields in the current results. **Search field names**, add a field as a column, or open **Show field values**. **Collapse field rail** hides it. |

The count in the **Documents** label has three forms:

| Count | Meaning |
| --- | --- |
| `1,204` | The exact number of matching records. |
| `1,204+` | A lower bound. At least this many records match. |
| `~1,204` | An estimate. Hover it to read **The exact count is not available**. |

The pager under the table shows the range of records on the page, **Rows per page** (50, 100, 250 or 500), and **First page**, **Previous page**, **Page** with the page number, **Next page** and **Last page**. Type a page number and press Enter to go to that page. While Discover reads its way to a distant page it shows **Reading page** with the page number; select **Stop going to that page** to cancel. A disabled control says why in its tooltip, for example **The total is still being counted, so the last page is not known yet.**

**Table options** at the right of the bar above the table holds the saved views of the documents table.

A pipeline replaces the tabs with its output table. Switch between **Visualization** (when the result can be charted) and **Statistics** (the table), and select **CSV** to download the output rows. The interactive table holds at most 1,000 rows; add `sort` and `head` to choose a deterministic subset.

A coverage indicator beside the tabs reports anything that limits the result, for example **These results do not establish complete coverage of the requested data.** or **Frozen data is excluded.** An Indexer that does not answer is reported here, never counted as zero matches.

## Build the query from fields and values

Discover has no separate filter bar. Every field and value action writes StrikeQL into the query box and runs the search at once, so the query you see is always the search that ran.

| Where | Actions |
| --- | --- |
| Field rail, on a field | **Add as column**, **Filter where field exists**, **Filter where field is missing**, **Copy field name**. **Show field values** lists the top values with **Filter for** and **Filter out**. |
| **Field statistics** tab, on a top value | **Filter for** and **Filter out** the value. |
| **Document details**, **Table** view | **Add to search** or **Exclude from search** for a value, **Add to search: documents with this field** or **Exclude from search: documents with this field**, **Add as column** or **Remove column**. |

Each action adds one clause to the query with `AND`. An excluded value is added as `NOT (...)`. Filtering for a value you excluded, or the reverse, replaces that clause instead of adding a contradiction. To remove a clause, edit the query and search again.

## Open a record

Select a row to open **Document details**. See [Open a record and trace its lineage](event-details.md). The sheet shows the record time, its Index and its field count, and switches between the **Table**, **JSON**, **Lineage**, **Detections**, **Surrounding events** and **Ask Forecast** views.

A record has its own link: `/atlas/discover?record=<id>&index=<index>&at=<time>`. Opening it searches the record's Index around the record time and opens its **Document details** sheet, even when the record is not among the results. Select **Copy link to this record** in the sheet's **More actions** menu to share it.

## Stream new records in Real Time

**Real Time** streams new matching records into a rolling buffer over the selected relative window, newest first.

1. Run a filter search with a relative range, for example **Last 15 minutes**.
2. Select **Real Time**. The banner reads **Live stream** with the number of records received.
3. Use the pause control in the refresh area to pause and resume from the last delivered checkpoint. Select **Clear** to empty the buffer.
4. Select **Real Time** again to stop.

Real Time is unavailable for an absolute range (tooltip **Pick a relative range (e.g. Last 5 minutes) to go live**), for a pipeline, for a search opened from an alert and for a search with an evaluation clock. The table keeps the newest 500 records by default. The **Stream buffer limit** in your account preferences sets it between 100 and 5,000. The buffer is not a complete count of the window. When you scroll down, the table holds your reading position; select **Go to newest** to return to the top.

## Searches opened from other pages

| Banner | Where it comes from | What to do |
| --- | --- | --- |
| **Inherited dashboard scope** | **Explore in Discover** on a dashboard panel. The panel's filter is applied. | Keep it, or select **Remove**. |
| **Evaluation clock** | An alert. The search uses the alert's evaluation time and its original sources, shown as **Alert sources** in the source control. | Select **Use current clock** to search up to now. Choose a current Data View before saving anything reusable. |
| **This investigation belongs to another tenant.** | An alert link from another realm. | Switch to that realm and reopen the alert. |

## Act on the results

The search actions menu (the wrench icon, **Search actions**) adds the search to a hunt, a case or a dashboard, saves it, creates a Detection Rule, runs a background job, explains and inspects the search, and asks Forecast about its values. See [Act on search results](discover-actions.md). To export the matching records, see [Export search results](export-search-results.md).

You can also match records against Forecast indicators: when Forecast is licensed, Atlas Indexers apply the `forecast_indicators` lookup to `dst_endpoint.ip` and add the `intel_*` columns to pipeline rows. See [Hunt for Forecast indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md).

## Permissions

| Action | Permission |
| --- | --- |
| Open Discover, validate and run searches, read field statistics | `discover:read` |
| Generate a query with **Ask AI** | `discover:read` |
| Stream in **Real Time**, open the **Lineage** and **Detections** views, open a record link | `events:read` |
| Ask Forecast about a value | `discover:read` |
| Follow **Review Indexers** from a coverage warning | `indexers:read` |

## Troubleshooting

| Symptom or code | Cause | Fix |
| --- | --- | --- |
| **Connect Atlas infrastructure** | No Atlas Indexer is enrolled in the realm. | Enroll an Indexer. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| **Restore Indexer coverage** | Every enrolled Indexer is offline, disabled or has an expired certificate. | Open the Indexer and restore it. See [Manage an Indexer](/docs/platform/infrastructure/manage-an-indexer.md). |
| **Field suggestions are disabled until all selected catalog sources respond.** | One or more Indexers did not return the field catalog. | Select **Retry**, or **Review Indexers**. |
| **This record link is incomplete.** | The link lacks the record identity, the Index or the time. | Open the record again from where you found it. Select **Dismiss** to keep searching. |
| `DISCOVER_READ_NOT_GRANTED` | Your roles do not grant `discover:read`. | Ask an administrator for a role with it. |
| `DISCOVER_READ_DENIED` | A role explicitly denies `discover:read`. | Ask an administrator to remove the denial. |
| `DISCOVER_ACCOUNT_INACTIVE` | Your account is disabled or must change its password. | Sign in again after the account is restored. |
| `SQL1023` | The query exceeds 4,096 bytes. | Shorten the query. |
| `SQL2006`, `SQL4006` | An `index=` source is unknown or outside your authorized Indexes. | Choose a Data View or Index you can read. |
| `SQL5002` | The query needs more memory that cannot move to disk than the Indexer's whole query memory budget, or it passed a fixed working-set bound such as the column count. | Narrow the time range or filter, or use an approximate aggregation. |
| `SQL5004` | The search exceeded the Indexer's interactive query deadline. | Narrow the time range or filter, or use **Run as background job**. See [Act on search results](discover-actions.md). |
| `INDEXER_QUERY_001` | An Indexer refused the query. The message names the diagnostic. | Read the diagnostic, fix the query and run it again. |

Every StrikeQL code is listed in [Error codes](/docs/strikeql/reference/error-codes.md).

## Next steps

- [Act on search results](discover-actions.md)
- [Open a record and trace its lineage](event-details.md)
- [Export search results](export-search-results.md)
- [Save and run searches](saved-searches.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
