---
description: "Export the records a Discover search matches as a verified CSV, NDJSON or JSON file on the server, or download the returned rows as CSV in your browser."
tags: [Discover, Export]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Export search results

Discover exports search results in two ways. **Export** queues a job on the Control Plane that reads every matching record, up to 100,000, in the search's fixed order and writes one file with a SHA-256 digest. **CSV** downloads the rows Discover has already returned, up to 10,000, in your browser.

## Before you begin

- Your role grants `discover:read`. See [Permissions reference](../reference/permissions.md).
- You have run a filter search in Discover. Exports read records, so a pipeline search cannot be exported on the server. See [Search events in Discover](discover.md).

## Export on the server

1. Run a filter search in Discover, for example over the `Windows` Data View.
2. On the **Documents** tab, select **Export**. The sheet **Export search results** opens.
3. Under **New export**, check the **Query**, **Window** and **Columns**.
4. Choose the **Format**: **CSV (spreadsheet safe)**, **NDJSON (one record per line)** or **JSON array**. For NDJSON and JSON, you can select **Export full records instead of the table columns**.
5. Choose the **Row limit**: 1,000, 10,000, 50,000 or 100,000 rows.
6. Select **Queue export**.
7. Follow the export under **Your exports**. When it is **Ready**, select **Download**.

The export runs in the search's fixed record order, newest first. Its file keeps a SHA-256 digest and expires after 24 hours. To stop an export, select **Cancel export**: it stops after its current page, and no file is kept.

{% code title="A filter search to export: Windows account lockouts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4740
```
{% endcode %}

### Export status

| Status | Meaning |
| --- | --- |
| **Queued** | Waiting to start. A waiting reason shows its code, for example `EXPORT_WAITING_USER_LIMIT`. |
| **Exporting** | Reading pages from the Indexers. A progress bar shows the share done. |
| **Ready** | The file can be downloaded until it expires. |
| **Partial coverage** | Some data was not covered, for example an Indexer did not answer. |
| **Limited** | The row limit cut the output. |
| **Failed**, **Cancelled**, **Expired** | No file is available. Queue the export again. |

### Limits

| Limit | Value |
| --- | --- |
| Rows per export | 100,000 (10,000 by default) |
| Columns per export | 64 |
| File size | 64 MiB |
| Exports in progress per user | 3 |
| Exports running at once | 1 per user, 2 per realm |
| Retained export files per user | 512 MiB |
| File lifetime | 24 hours |

Interactive searches keep priority over exports. A queued export starts when capacity frees up.

## Download the returned rows as CSV

Select **CSV** on the **Documents** tab to download the rows Discover has returned so far, up to 10,000, with the columns you chose. Coverage may be limited to what the page loaded. Use **Export** for a complete, verified file.

For a pipeline search, select **CSV** above the output table to download its rows.

## Permissions

| Action | Permission |
| --- | --- |
| **Export**, **Queue export**, **Download**, **Cancel export** | `discover:read` |
| **CSV** | `discover:read` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| `CONFLICT` with **the Indexer query semantics changed since you validated this search** | The Indexers changed between the search and the export. | Run the search again, then queue the export. |
| `CONFLICT` with **you already have 3 exports in progress** | The per-user limit is reached. | Wait for an export to finish, or cancel one. |
| `CONFLICT` with **your retained exports use 512 MiB** | Your export files fill the per-user budget. | Download what you need and let older exports expire. |
| `VALIDATION_001` with **exports run filter searches** | The query is a pipeline. | Use **CSV** above the pipeline result, or remove the pipeline stages. |
| `VALIDATION_001` with **export at most 64 columns** | Too many columns are selected. | Remove columns in Discover. |
| `EXPORT_WAITING_USER_LIMIT` | You already have an export running. | Wait, or cancel the running export. |
| `EXPORT_WAITING_REALM_LIMIT`, `EXPORT_WAITING_CAPACITY` | Two exports already run in the realm, or interactive searches use the capacity. | Wait. The export starts when capacity frees up. |
| `EXPORT_WAITING_INDEXER_CAPACITY`, `EXPORT_WAITING_INDEXER_UNAVAILABLE` | An Indexer that holds the data is busy or unavailable. | Wait, or check the Indexer. See [Manage Indexers](../data-management/indexers.md). |
| `EXPORT_NOT_READY` | The export is still running. | Wait until it is **Ready**. |
| `EXPORT_EXPIRED` | The file passed its 24 hours and was deleted. | Queue the export again. |
| `EXPORT_NOT_PRODUCED` | The export failed or was cancelled before it wrote a file. | Queue the export again. |

## Next steps

- [Search events in Discover](discover.md)
- [Act on search results](discover-actions.md)
- [Schedule a saved search](schedule-a-saved-search.md)
