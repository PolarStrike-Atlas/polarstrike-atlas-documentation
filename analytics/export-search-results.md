---
description: "Export every record a Discover search matches as a CSV, NDJSON or JSON file made on the server, follow the export and download it, or download the rows on the page as CSV."
tags: [Discover, Export]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Export search results

Discover exports results in two ways. **Export** makes one file on the server with every record the search matches, up to 100,000, and keeps it for 24 hours. **CSV** downloads the rows Discover already shows, straight to your browser.

| You want to | Read |
| --- | --- |
| Export every matching record | [Export on the server](#export-on-the-server) |
| Follow an export and download it | [Follow and download an export](#follow-and-download-an-export) |
| Download only the rows on the page | [Download the rows as CSV](#download-the-rows-as-csv) |
| Know how much one export holds | [Limits](#limits) |

## Export on the server

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-export.webp" alt="The Export search results sheet with the query, Window, Columns, Format, Row limit, Queue export and Your exports"></picture><figcaption><p>Export search results</p></figcaption></figure>

Run a filter search in Discover, then select **Export** above the results. The **Export search results** sheet opens.

1. **The query** the export runs. It is the search you last ran.
2. **Window.** The time range of the search.
3. **Columns.** The columns of your results table. Choose them in Discover before you export.
4. **Format.** **CSV (spreadsheet safe)**, **NDJSON (one record per line)** or **JSON array**. For NDJSON and JSON, tick **Export full records instead of the table columns** to keep every field.
5. **Row limit.** 1,000, 10,000, 50,000 or 100,000 rows.
6. **Queue export** starts the export.
7. **Your exports** lists your exports of the last 24 hours, newest first.

The export reads the records newest first, in a fixed order, so no record is repeated or missed. Searches people run on the page keep priority, so a queued export starts when there is room.

{% code title="Windows Data View | account lockouts, a filter search to export" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4740
```
{% endcode %}

A pipeline cannot be exported on the server: download its table with **CSV** instead. See [Download the rows as CSV](#download-the-rows-as-csv).

## Follow and download an export

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-export-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-export-list.webp" alt="Your exports with a queued export waiting for the running one, an export in progress, a ready export and a limited one"></picture><figcaption><p>Your exports</p></figcaption></figure>

1. **A waiting export.** It says why it waits, for example that your other export is still running.
2. **An export in progress.** The bar and the line under it count the records written so far.
3. **A ready export.** Its format, its size and when the file expires.
4. **Limited.** The row limit stopped the export before every matching record was written. Export again with a higher limit for the rest.

| Status | Means |
| --- | --- |
| **Queued** | Waiting to start. **Waiting for capacity** or **Waiting for an Indexer** says why. |
| **Exporting** | Reading the records and writing the file. |
| **Ready** | The file can be downloaded until it expires. |
| **Partial coverage** | An Indexer could not be read for part of the export. The file holds the rest, and the export names what is missing. |
| **Limited** | The row limit cut the file short. |
| **Failed**, **Cancelled**, **Expired** | There is no file. Queue the export again. |

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-export-file-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-export-file.webp" alt="One export open in its sheet with Search, File and Download"></picture><figcaption><p>One export</p></figcaption></figure>

Select an export to open it.

1. **Search.** The query the export ran.
2. **File.** Its **Format**, **Columns** and **Rows**.
3. **Download** saves the file. Atlas checks the file against its recorded digest before it releases it.

## Download the rows as CSV

Select **CSV** above the results to download the rows Discover shows, with your columns. It is quick, but it holds only what the page loaded, up to 10,000 rows. Use **Export** for every matching record.

For a pipeline, select **CSV** above its output table to download the rows it returned. See [Search events in Discover](discover.md#read-a-pipeline-result).

## Limits

| Limit | Value |
| --- | --- |
| Rows in one export | 100,000, or 10,000 unless you choose |
| Columns in one export | 64 |
| Size of one file | 64 MiB |
| Your exports queued or running | 3 |
| Exports running at once | 1 of yours, 2 in the realm |
| Your export files kept at once | 512 MiB |
| How long a file is kept | 24 hours |

## Who can do what

| To | You need |
| --- | --- |
| **Export**, **Queue export**, **Download** | `discover:read` |
| **CSV** | `discover:read` |

You see and download only your own exports. Each export reads only what your data access allows.

## If something goes wrong

Point at an unavailable **Queue export** or **Download** to read why.

| You see | Why | What to do |
| --- | --- | --- |
| **Choose the table columns to export as CSV.** | Your results table has no columns. | Add columns in Discover, or choose NDJSON or JSON with full records. |
| **Run the search first so the export uses the same Indexer semantics.** | The search was not run, or it ran before the Indexers changed. | Select **Search**, then export. |
| A message that exports run filter searches | The query is a pipeline. | Use **CSV** above the pipeline output, or remove the pipeline stages. |
| A message that you already have 3 exports in progress | You reached the number of exports you may have at once. | Wait for one to finish. |
| A message that your retained exports use 512 MiB | Your export files fill your space. | Download what you need and let older exports expire. |
| **Waiting for capacity** | Another export of yours, or two in the realm, are running, or searches need the capacity. | Wait. The export starts on its own. |
| **Waiting for an Indexer** | An Indexer that holds the records cannot be reached. | Wait. If it stays unreachable, the export goes on without it and shows **Partial coverage**. See [Manage Indexers](../data-management/indexers.md). |
| **This export expired and its artifact was deleted. Queue it again.** | The file was kept for 24 hours. | Run the search and export again. |

## Next steps

- [Search events in Discover](discover.md)
- [Act on search results](discover-actions.md)
- [Schedule a saved search](schedule-a-saved-search.md)
