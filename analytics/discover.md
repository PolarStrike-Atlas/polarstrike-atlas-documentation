---
description: "Search stored Telemetry and Security Events with StrikeQL in Discover: choose what to search and when, read the records and the histogram, build the query from values, and follow new records in Real Time."
tags: [Discover, Search, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Search events in Discover

Discover is where you search the data Atlas stores. Choose a Data View or an Index, write a StrikeQL query, pick a time range, and Discover shows the matching records with a histogram and the values of every field.

| You want to | Read |
| --- | --- |
| Run a search | [Run a search](#run-a-search) |
| Search one Data View or one Index | [Choose what to search](#choose-what-to-search) |
| Search another period | [Choose the time range](#choose-the-time-range) |
| Understand the results | [Read the results](#read-the-results) |
| Narrow the search with a value you see | [Build the query from values](#build-the-query-from-values) |
| Count and group records | [Read a pipeline result](#read-a-pipeline-result) |
| Watch new records arrive | [Follow new records in Real Time](#follow-new-records-in-real-time) |
| Save, share or export the search | [Act on search results](discover-actions.md) |

## Before you begin

- Your role holds `discover:read`. See [Before you begin](../get-started/before-you-begin.md).
- An Indexer is online and holds data, for example the `windows` Index of the Windows pack. See [Quickstart](../get-started/quickstart.md).

## Run a search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover.webp" alt="Discover with the source control, the StrikeQL query box, the time range, Search, Real Time, the search actions, the field rail and the Documents tab under the histogram"></picture><figcaption><p>Discover</p></figcaption></figure>

Open **Analytics**, then **Discover**.

1. **Data view** or **Index**: what the search reads. See [Choose what to search](#choose-what-to-search).
2. **Search with StrikeQL.** Type the query. Field names and values complete as you type.
3. **Time range.** The period to search. See [Choose the time range](#choose-the-time-range).
4. **Search** runs the query. You can also press Enter. While it runs, the button reads **Stop**: select it to stop and keep the records already received.
5. **Real Time** follows new records as they arrive. See [Follow new records in Real Time](#follow-new-records-in-real-time).
6. **Search actions** saves the search, adds it to a hunt, a case or a dashboard, and more. See [Act on search results](discover-actions.md).
7. **Search field names** finds a field in the field rail. The rail lists every field the matching records hold over the whole time range, not only the page on screen, so it stays the same as you move between pages. Select a field to read its top values.
8. **Documents** lists the matching records, newest first. Select a row to open the record. See [Open a record and trace its lineage](event-details.md).

A query is a filter, such as this one:

{% code title="Windows Data View | successful interactive sign-ins, without computer accounts" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4624" AND NOT user.name = "*$" AND NOT logon_type_id IN (1, 5)
```
{% endcode %}

An empty query matches every record of the source. Add a pipeline after `|` to count and group records instead. See [Read a pipeline result](#read-a-pipeline-result), [Search](/docs/strikeql/reference/syntax/search.md) and [Build tables and charts with pipelines](/docs/strikeql/guides/pipelines-in-practice.md).

**Search** stays unavailable until the query is checked. Point at it to read why, for example while the check runs. A query can be at most 4,096 bytes.

The icons in the query box format the query one stage per line (**Format StrikeQL**) and open a larger editor (**Expand StrikeQL editor**), where the button reads **Run search**. If you leave Discover with a query you did not run, the next visit offers it again, with **Discard** to drop it.

## Choose what to search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover-source.webp" alt="The Discover source picker open on the Data views tab, with the Indexes tab, the search box and the list of Data Views with their Indexes"></picture><figcaption><p>Choose what to search</p></figcaption></figure>

Open the source control at the left of the bar.

1. **Data views** lists the Data Views you can read. A Data View searches several Indexes together, such as **Windows** over the `windows` Index.
2. **Indexes** lists the Indexes, to search one of them alone.
3. **Search data views** filters the list by name or Index pattern.
4. Each Data View shows its Index patterns and how many Indexes it covers. **Everything** covers every Index you can read.

Choosing a source runs the search again. See [Manage Data Views](../data-management/data-views.md).

## Choose the time range

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-time-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover-time.webp" alt="The Discover time range control open with Quick select, the common ranges, the Absolute range tab and the auto-refresh interval"></picture><figcaption><p>Choose the time range</p></figcaption></figure>

Open the time range control.

1. **Quick select.** Choose **Last** or **Next**, an amount and a unit, then select **Apply**.
2. **Common ranges.** One click, from **Last 5 minutes** to **Last 5 years**, and calendar ranges such as **Today** and **Previous week**.
3. **Absolute range.** Set **Start date and time** and **End date and time**, then select **Apply absolute range**.
4. **Auto-refresh interval.** Runs the search again every few seconds or minutes. **Off** stops it. It waits while you read a page other than the first.

You can also choose the range on the histogram. Drag across it to search exactly that stretch, or select a bar to search that bar. See [Time ranges](/docs/strikeql/reference/syntax/time-ranges.md).

## Read the results

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-results-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover-results.webp" alt="The Discover results with the histogram, Hide histogram, the Documents and Field statistics tabs, the interval control, Export, CSV and Table options"></picture><figcaption><p>The results</p></figcaption></figure>

1. **The histogram** counts the matching records over time. Point at a bar to read its time and count.
2. **Hide histogram** folds the chart away to make room for the records. **Show histogram** brings it back.
3. **Documents** lists the records. The tab shows how many matched.
4. **Field statistics** shows the top values and coverage of each field.
5. **Histogram interval** sets the width of each bar, or **Auto interval**. Beside it, **No breakdown** splits the bars by a field you choose.
6. **Export** writes every matching record to a file you download later. See [Export search results](export-search-results.md).
7. **CSV** downloads the records now, up to 10,000.
8. **Table options** chooses the columns and saves the layout as a view.

The count on **Documents** has three forms:

| Count | Means |
| --- | --- |
| `1,204` | Exactly this many records match. |
| `1,204+` | At least this many records match. |
| `~1,204` | About this many records match. Point at it to read **The exact count is not available**. |

The pager under the table moves between pages. **Rows per page** sets the page size. When the total is still being counted, **Last page** waits and says so.

When the answer is not whole, for example because an Indexer did not answer and no other one keeps a copy of its records, a warning sign appears beside the tabs. Select it to read what is missing. Missing records are never counted as zero. When another Indexer answered in its place, the answer is whole, and an information sign tells you about it.

## Build the query from values

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-values-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover-values.webp" alt="The top values of one field open from the field rail, with the Filter for and Filter out buttons of one value"></picture><figcaption><p>A field's top values</p></figcaption></figure>

Select a field in the field rail. **Search field names**, above it, narrows a long list to the field you want.

1. **The top values** of the field, with the share of records that hold each one.
2. **Filter for** keeps only records with this value. Point at a value to show its buttons.
3. **Filter out** leaves out records with this value.

Point at a field in the rail, without selecting it, for more buttons: **Add as column** shows the field in the table, **Filter where field exists** and **Filter where field is missing** keep only records that have, or lack, the field, and **Copy field name** copies it.

Every button writes StrikeQL into the query box and runs the search at once, so the query you see is always the search that ran. A new clause joins the query with `AND`, and a value you filter out is added as `NOT (...)`. Filtering for a value you filtered out replaces that clause instead of adding a contradiction. To remove a clause, edit the query and search again.

The same **Filter for** and **Filter out** buttons are on the **Field statistics** tab and in the record's **Table** view.

## Read a pipeline result

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-discover-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-discover-pipeline.webp" alt="A Discover pipeline result with the Visualization and Statistics views, CSV, the outcome line and the chart of the result"></picture><figcaption><p>A pipeline result</p></figcaption></figure>

A query with a pipeline returns a table instead of records:

{% code title="Windows Data View | the ten most frequent System event IDs" %}
```strikeql
metadata.log_source = "System"
| stats count by metadata.event_code
| sort -count
| head 10
```
{% endcode %}

1. **Visualization** draws the result as a chart, when it can be charted.
2. **Statistics** shows the result as a table.
3. **CSV** downloads the output rows.
4. **The outcome.** How many rows came out, and whether all data of the range was read. When some of it was not, a warning says what is missing.
5. **The result**, one bar or row for each group.

The table holds at most 1,000 rows. Add `sort` and `head` to choose which rows you see.

## Follow new records in Real Time

**Real Time** adds new matching records to the top of the table as they arrive.

1. Run a search with a relative range, such as **Last 15 minutes**.
2. Select **Real Time**. A line above the table reads **Live stream** with the number of records received.
3. **Pause live updates**, in the refresh control, pauses. **Resume live updates** continues from the last record received. **Clear** empties the table.
4. Select **Real Time** again to stop.

Real Time is unavailable for an absolute range (point at it to read **Pick a relative range (e.g. Last 5 minutes) to go live**), for a pipeline and for a search opened from an alert. The table keeps the newest 100 records. When you scroll down, the table holds your place; select **Go to newest** to go back to the top.

## Searches opened from other pages

| Line above the results | Where it comes from | What to do |
| --- | --- | --- |
| **Filter of the dashboard** | **Explore in Discover** on a dashboard panel. The panel's filter is applied. | Keep it, or remove it to search without it. |
| **This search counts back from** a time | An alert. The search ends at the time at which the alert was made, and reads the sources that the rule read. | Select **Count from now** to search up to now. |
| **This investigation belongs to another tenant.** | An alert link from another tenant. | Switch to that tenant and open the alert again. |

## Who can do what

| To | You need |
| --- | --- |
| Open Discover and run searches | `discover:read` |
| Search one Index from the **Indexes** tab | `indexes:read` |
| Use **Real Time**, open a record's **Lineage** and **Detections**, open a record from a link | `events:read` |
| Follow **Open Indexers** when one does not answer | `indexers:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Connect Atlas infrastructure** | No Indexer is enrolled in the tenant. | Enroll an Indexer. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| **No Indexer answers** | The service of every Indexer stopped, or the Control Plane cannot reach them. | Check the service, and the connection from the Control Plane to the address of the Indexer. See [Manage Indexers](../data-management/indexers.md). |
| **No events match this search in** the source | Nothing matches the query in this period. | Widen the time range, select **Clear query**, or **Search every Index**. |
| **Not every Indexer answered, so some fields can be missing in the suggestions.** | An Indexer did not send its list of fields. You can search all the same. | Select **Retry**, or **Open Indexers**. |
| **The search has a mistake** | Its text cannot be read, or it names something that does not exist. | Correct the marked part and search again. See [Search](/docs/strikeql/reference/syntax/search.md). |
| **The search ran out of time** | No Indexer gave an answer for a long time. | Narrow the time range, or select **Run as background job**. See [Run a search as a background job](discover-actions.md#run-a-search-as-a-background-job). |
| **The Indexer has no room for this search now** | Other searches use its memory, or this search holds more at once than one search may. | Search again in a moment, narrow the time range, or choose fewer Indexes. |
| **Records are missing** | An Indexer did not answer, and no other one keeps a copy of its records. | Read below the sentence what is missing. Search again when the Indexer is back. |
| **This record link is incomplete.** | The link lacks part of what finds the record. | Open the record again from where you found it. |

## Next steps

- [Act on search results](discover-actions.md)
- [Open a record and trace its lineage](event-details.md)
- [Export search results](export-search-results.md)
- [Save and run searches](saved-searches.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
