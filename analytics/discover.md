---
description: "Search stored Telemetry and Security Events with StrikeQL in Discover, read the results and coverage, filter from fields and stream new records in Real Time."
tags: [Discover, Search, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Search events in Discover

Discover is the Atlas search workspace. You choose a Data View, write a StrikeQL query, pick a time range, and Discover returns the matching records with a histogram and field statistics. A Data View is a named set of Index patterns, for example the `Windows` Data View that the Windows pack creates over the Index `windows`. A record is one stored event in an Index.

<figure><picture><source srcset="../.gitbook/assets/atlas-search-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-search-flow.svg" alt="A Discover search goes from the query to the Control Plane, which resolves the Data View, then to the Indexers that hold the Backing Indexes, back to the Control Plane for the merge, and into the Documents tab, histogram and Field statistics"></picture><figcaption><p>How one Discover search runs.</p></figcaption></figure>

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `discover:read`. Real Time streaming and event lineage also need `events:read`. See [Permissions reference](../reference/permissions.md) and [Assign a role](/docs/platform/identity/assign-a-role.md).
- At least one Atlas Indexer is enrolled and online. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md) and [Manage Indexers](../data-management/indexers.md).
- An Index holds data, for example from the Windows pack. See [Install a pack](../data-ingest/packs.md) and [Manage Indexes](../data-management/indexes.md).
- A Data View covers that Index. See [Manage Data Views](../data-management/data-views.md).

## Run a search

1. Open **Analytics**, then **Discover**.
2. Open the Data View list (**Select data view**) and choose a Data View. Type in **Search data views** to filter the list by name or Index pattern. With no selection, Discover opens the `Everything` Data View that Atlas Essentials creates over every Index (`*`).
3. Type a query in the box labelled **Search with StrikeQL**. Field names autocomplete from the Data View's field catalog.
4. Choose a time range (see [Choose the time range](#choose-the-time-range)).
5. Select **Search**, or press Enter.

{% code title="Successful interactive Windows logons, without computer accounts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
```
{% endcode %}

A query is a filter, or a filter followed by pipeline stages after `|`. A pipeline returns a table instead of records. See [Search](/docs/strikeql/reference/syntax/search.md) and [Build tables and charts with pipelines](/docs/strikeql/guides/pipelines-in-practice.md).

{% code title="Failed logons per source address" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures, dc(actor.user.name) AS accounts by src_endpoint.ip
| sort -failures
```
{% endcode %}

The **Search** button stays disabled until the Control Plane has validated the exact query. Its tooltip names the reason, for example **Wait for the Control Plane to validate this exact StrikeQL document**. A query can be at most 4,096 bytes.

Use the icons in the query box to format the query one pipeline stage per line (**Format StrikeQL, one stage per line**) or to open the full-screen editor (**Expand StrikeQL editor**), where the button reads **Run search**. If you leave Discover with an unsent query, the next visit offers it as **Unsent query from** a time, with **Restore** and **Discard**.

### Generate a query with Ask AI

When an AI model serves your realm, the query box shows **Ask AI**. Describe the search in plain language, for example "failed logins per user, most first". The engine validates the generated StrikeQL before it replaces the query. The control is hidden while no model is configured. See [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).

## Choose the time range

Open the time range control and use one of its tabs:

| Tab | What you set |
| --- | --- |
| **Quick select** | **Last** or **Next**, an amount and a unit, then **Apply**. **Common ranges** lists presets from **Last 5 minutes** to **Last 5 years**, plus **Today**, **Yesterday**, **This week**, **Previous week**, **This month** and **This year**. |
| **Absolute range** | **Start date and time** and **End date and time**, then **Apply absolute range**. The end must be on or after the start. |

The auto-refresh control beside it reruns the search every **5 sec**, **10 sec**, **30 sec**, **1 min**, **5 min** or **15 min**, or stays **Off**. Drag across the histogram to zoom into a narrower range. See [Time ranges](/docs/strikeql/reference/syntax/time-ranges.md).

## Read the results

<figure><picture><source srcset="../.gitbook/assets/atlas-discover-results-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-discover-results.png" alt="Discover showing Windows Security logon events for the last 24 hours with the histogram, the field rail and the Documents tab"></picture><figcaption><p>Discover with the Windows Data View selected.</p></figcaption></figure>

| Area | What it shows |
| --- | --- |
| Histogram | Records per interval. Set the interval (**Auto interval**, or **Millisecond** to **Year**) and an optional breakdown field (**No breakdown** by default). **Show histogram** and **Hide histogram** toggle it. |
| **Documents** tab | The matching records, newest first, with the match count in the tab label. |
| **Field statistics** tab | The top values and coverage of each field in the result. Scalar values only; arrays and nulls are not counted. |
| Field rail | The fields of the Data View. **Search field names**, add a field as a column, or open **Show field values**. **Collapse field rail** hides it. |

The count in the **Documents** label has three forms:

| Count | Meaning |
| --- | --- |
| `1,204` | The exact number of matching records. |
| `1,204+` | A lower bound. At least this many records match. |
| `~1,204` | An estimate. Hover it to read **The exact count is not available**. |

A pipeline replaces the tabs with its output table. Switch between **Visualization** (when the result can be charted) and **Statistics** (the table), and select **CSV** to download the output rows. The interactive table holds at most 1,000 rows; add `sort` and `head` to choose a deterministic subset.

A coverage indicator beside the tabs reports anything that limits the result, for example **These results do not establish complete coverage of the requested data.** or **Frozen data is excluded.** An Indexer that does not answer is reported here, never counted as zero matches.

## Follow an intelligence request

Open **Search actions** and select **My intelligence requests** to review requests you submitted from Discover. The list shows requests for the current realm.

## Filter from fields and values

In the field rail, the **Field statistics** tab or an expanded record, use the field actions:

- **Add to search** or **Exclude from search** for one value.
- Add or exclude documents that have the field at all.
- Add the field as a column, or remove it with **Remove column**.

Each added clause appears as a chip above the results, labelled **Included** or **Excluded**. Select **Remove filter** on a chip to drop it.

## Open a record

Select a row to open **Document details**. The drawer shows the record time, its Index and its field count.

- Switch between **Table** and **JSON**.
- Select **Copy** to copy the record as JSON.
- Select **Lineage** to open the record's source, pipeline, Index and receipt. See [Trace an event's lineage](event-details.md).
- Expand **Ask Forecast about a value in this document** to send an intelligence request about a value in the record to Forecast. See [Read received intelligence](../response/received-intelligence.md) and [Working with other products](../working-with-other-products.md).

## Stream new records in Real Time

**Real Time** streams new matching records into a rolling buffer over the selected relative window, newest first.

1. Run a filter search with a relative range, for example **Last 15 minutes**.
2. Select **Real Time**. The banner reads **Live stream** with the number of records received.
3. Use the pause control in the refresh area to pause and resume from the last delivered checkpoint. Select **Clear** to empty the buffer.
4. Select **Real Time** again to stop.

Real Time is unavailable for an absolute range (tooltip **Pick a relative range (e.g. Last 5 minutes) to go live**), for a pipeline, and for a search opened from an alert. The table keeps at most 500 records. The buffer is not a complete count of the window.

## Searches opened from other pages

| Banner | Where it comes from | What to do |
| --- | --- | --- |
| **Inherited dashboard scope** | **Explore in Discover** on a dashboard panel. The panel's filter is applied. | Keep it, or select **Remove**. |
| **Evaluation clock** | An alert. The search uses the alert's evaluation time and its original sources, shown as **Alert sources** in the Data View control. | Select **Use current clock** to search up to now. Choose a current Data View before saving anything reusable. |
| **This investigation belongs to another tenant.** | An alert link from another realm. | Switch to that realm and reopen the alert. |

## Act on the results

The search actions menu saves the search, adds it to a dashboard, creates a Detection Rule, adds records to a case or hunt, runs a background job and explains the cost. See [Act on search results](discover-actions.md). To export the matching records, see [Export search results](export-search-results.md).

You can also match records against Forecast indicators: when Forecast is licensed, Atlas Indexers apply the `forecast_indicators` lookup to `dst_endpoint.ip` and add the `intel_*` columns to pipeline rows. See [Hunt for Forecast indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md).

## Permissions

| Action | Permission |
| --- | --- |
| Open Discover, validate and run searches, read field statistics | `discover:read` |
| Generate a query with **Ask AI** | `discover:read` |
| Stream in **Real Time**, open **Lineage** | `events:read` |
| Ask Forecast about a value | `discover:read` |
| Follow **Review Indexers** from a coverage warning | `indexers:read` |

## Troubleshooting

| Symptom or code | Cause | Fix |
| --- | --- | --- |
| **Connect Atlas infrastructure** | No Atlas Indexer is enrolled in the realm. | Enroll an Indexer. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| **Restore Indexer coverage** | Every enrolled Indexer is offline, disabled or has an expired certificate. | Open the Indexer and restore it. See [Manage an Indexer](/docs/platform/infrastructure/manage-an-indexer.md). |
| **Field suggestions are disabled until all selected catalog sources respond.** | One or more Indexers did not return the field catalog. | Select **Retry**, or **Review Indexers**. |
| `DISCOVER_READ_NOT_GRANTED` | Your roles do not grant `discover:read`. | Ask an administrator for a role with it. |
| `DISCOVER_READ_DENIED` | A role explicitly denies `discover:read`. | Ask an administrator to remove the denial. |
| `DISCOVER_ACCOUNT_INACTIVE` | Your account is disabled or must change its password. | Sign in again after the account is restored. |
| `SQL1023` | The query exceeds 4,096 bytes. | Shorten the query. |
| `SQL2006`, `SQL4006` | An `index=` source is unknown or outside your authorized Indexes. | Choose a Data View or Index you can read. |
| `SQL5003`, `SQL5004` | The search would scan more than 10,000,000 candidate rows, or it exceeded the query deadline. | Narrow the time range or filter, or use **Run as background job**. See [Act on search results](discover-actions.md). |
| `INDEXER_QUERY_001` | An Indexer refused the query. The message names the diagnostic. | Read the diagnostic, fix the query and run it again. |

Every StrikeQL code is listed in [Error codes](/docs/strikeql/reference/error-codes.md).

## Next steps

- [Act on search results](discover-actions.md)
- [Trace an event's lineage](event-details.md)
- [Export search results](export-search-results.md)
- [Save and run searches](saved-searches.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
