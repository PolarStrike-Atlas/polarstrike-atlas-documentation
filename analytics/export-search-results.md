---
description: "Export every record a Discover search matches as a CSV, NDJSON or JSON file made on the server, follow the export and download it, or download the rows on the page as CSV."
tags: [Discover, Export]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Export search results

Discover exports results in two ways. **Export** makes one file on the server with every record the search matches and keeps it for 24 hours. **CSV** downloads the rows Discover already shows, straight to your browser.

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
3. **Columns.** The columns of your results table. Choose them in Discover before you export. The time of a record is the column `_time`.
4. **Format.** **CSV (spreadsheet safe)**, **NDJSON (one record per line)** or **JSON array**. For NDJSON and JSON, tick **Export full records instead of the table columns** to keep every field.
5. **Row limit.** 1,000, 10,000, 50,000 or 100,000 rows, or **Every matching record**.
6. **Queue export** starts the export. **Space for your export files** above it shows how much your files take and how much there is.
7. **Your exports** lists your exports of the last 24 hours, newest first.

The export reads the records newest first, in a fixed order, so no record is repeated or missed. Searches people run on the page keep priority, so a queued export starts when there is room.

{% code title="Windows Data View | account lockouts, a filter search to export" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4740"
```
{% endcode %}

A pipeline cannot be exported on the server: download its table with **CSV** instead. See [Download the rows as CSV](#download-the-rows-as-csv).

## Follow and download an export

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-export-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-export-list.webp" alt="Your exports with a queued export waiting for the running one, an export in progress, a ready export and a limited one"></picture><figcaption><p>Your exports</p></figcaption></figure>

1. **A waiting export.** It says why it waits, for example that your other export is still running.
2. **An export in progress.** The bar and the line under it count the records written so far.
3. **A ready export.** Its format, its size and when the file expires.
4. **Limited** and **Incomplete.** The export stopped before every matching record was written. The line below says why: its row limit was reached, or the space for your export files was used up.

| Status | Means |
| --- | --- |
| **Queued** | Waiting to start, or to go on after a long export let another tenant's export run. It keeps what it has written. **Waiting for capacity** says why. |
| **Exporting** | Reading the records and writing the file. |
| **Ready** | The file can be downloaded until it expires. |
| **Partial coverage** | Some records could not be read, because their Indexer did not answer and no other one keeps a copy of them. The file holds the rest, its name ends with `-incomplete`, and the export names what is missing. |
| **Limited** | The file ends at the row limit you chose. |
| **Incomplete** | The space for your export files was used up. The file holds the newest records up to there, and its name ends with `-incomplete`. |
| **Failed**, **Cancelled**, **Expired** | There is no file. Queue the export again. |

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-export-file-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-export-file.webp" alt="One export open in its sheet with Search, File and Download"></picture><figcaption><p>One export</p></figcaption></figure>

Select an export to open it.

1. **Search.** The query the export ran.
2. **File.** Its **Format**, **Columns** and **Rows**.
3. **Download** saves the file. Atlas checks each part of the file against its recorded digest before it sends that part.

## Download the rows as CSV

Select **CSV** above the results to download the rows Discover shows, with your columns. It is quick, but it holds only what the page loaded, up to 10,000 rows. Use **Export** for every matching record.

For a pipeline, select **CSV** above its output table to download the rows it returned. See [Search events in Discover](discover.md#read-a-pipeline-result).

## Limits

| Limit | Value |
| --- | --- |
| Rows in one export | The row limit you choose, 10,000 unless you change it |
| Columns in one export | 64 |
| Your exports queued or running | 3 |
| Exports running at once | 1 of yours, 2 in the tenant. Together, exports take at most half of the Control Plane's background work |
| Space for export files | 512 MiB for each person, unless an administrator changes it in **Atlas Settings**, **Search exports**. When the database is large, more: a tenant's export files may take up to a quarter of its size |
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
| **Run the search again before you export it.** | The search was not run, or it ran before the Indexers changed. | Select **Search**, then export. |
| A message that exports run filter searches | The query is a pipeline. | Use **CSV** above the pipeline output, or remove the pipeline stages. |
| A message that you already have 3 exports in progress | You reached the number of exports you may have at once. | Wait for one to finish. |
| **Your export files use all their space. Wait until one of them expires.** | Older files fill the space. | Queue the export again when older files have expired. A file is kept for 24 hours. Or ask an administrator to raise the space in **Atlas Settings**, **Search exports**. See [Change Atlas Settings](../data-management/settings.md). |
| **Incomplete** | The file needed more space than was left. | Choose fewer columns or a shorter time range, wait until older files have expired, or ask an administrator for more space. Then export again. |
| **Waiting for capacity** | Another export of yours, or two in the tenant, are running, as many exports run as the Control Plane takes at once, or searches need the capacity. | Wait. The export starts on its own. |
| **Waiting for an Indexer** | No Indexer that holds the records can be reached. | Wait. If it stays so, the export goes on without these records and shows **Partial coverage**. See [Manage Indexers](../data-management/indexers.md). |
| **This export expired and its artifact was deleted. Queue it again.** | The file was kept for 24 hours. | Run the search and export again. |

## Next steps

- [Search events in Discover](discover.md)
- [Act on search results](discover-actions.md)
- [Schedule a saved search](schedule-a-saved-search.md)
