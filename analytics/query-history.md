---
description: "Search, filter and sort the searches you completed, open an execution's result receipt, rerun it or open it in Discover, link it to a hunt and compare two executions."
tags: [Query history, Discover, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Review your query history

**Query History** lists the searches and pipelines you completed, newest first. Each entry is a record of an actual returned page: the exact request, the declared purpose, the match count, the number of returned records, the coverage status and a SHA-256 of the result. It is not a browser cache, and opening an entry never reruns the search. The history is personal: other people cannot see your entries.

## Before you begin

- Your role grants `discover:read`. See [Permissions reference](../reference/permissions.md).
- You have run searches in Discover. See [Search events in Discover](discover.md).
- To link an entry to a hunt, your role grants `hunts:read` and `hunts:manage`, and an active hunt exists. See [Run a hunt](../security/hunts.md).

## Find a past search

1. Open **Analytics**, then **Query History**.
2. Type in **Search queries** to find entries whose query text contains what you type.
3. Open **Purpose** and tick the purposes to show: **Discover**, **Saved search**, **Dashboard**, **Detection rule** and **Investigation**. At least one stays ticked.
4. Select the **Completed** or **Duration** column header to sort by it. The server sorts the whole history, not only the page you see.

| Column | Meaning |
| --- | --- |
| **Completed** | When the result page was returned. |
| **Query** | The StrikeQL query of the request, or **No query filter**. |
| **Purpose** | The purpose the search declared, or **Not declared**. |
| **Matched / returned** | The number of matching records reported for the search, and the number of records on that page. |
| **Duration** | How long the search took. |
| **Status** | The coverage of the result: `complete`, `partial` or `unknown`. |

The pager shows **Rows per page** (50, 100, 250 or 500), the range of entries out of the exact total, and **First page**, **Previous page**, **Page** X of Y, **Next page** and **Last page**. A new search or purpose set starts again at the first page. **Table options** holds the saved views of the table.

An entry appears only while your original data access to it remains valid. When access changes, the entry is withheld, so a page can read **No accessible executions on this page**: go to the first page to see the executions you can still access.

<figure><picture><source srcset="../.gitbook/assets/atlas-query-history-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-query-history.png" alt="Query History listing completed searches with their query, purpose, match and returned counts, durations and complete status, under the Search queries field and the Purpose filter"></picture><figcaption><p>Your personal query history.</p></figcaption></figure>

## Open an execution

Select a row. The **Query execution** sheet shows:

| Section | What it shows |
| --- | --- |
| **Query** | The query text. **Copy query** copies it. |
| **Scope** | **Source** (Data View, Index or Indexes), **Time range**, **Time basis**, **Purpose**, **Evaluated at** and **Retained checkpoint**. |
| **Result** | **Status**, **Completed**, **Matched**, **Returned**, **Duration**, **Completeness** and **Result SHA-256**. |
| **Execution metrics** | **Rows scanned**, **Bytes read**, **Segments scanned**, **Shards searched** and **Failed shards**, or **Not reported** when the Indexers reported no measurement. |
| **Captured request** | The exact request as JSON, expanded on demand. |

Opening the sheet checks your access again. The receipt is a fresh access decision, not an offline copy of the earlier response.

## Rerun or reopen a search

The sheet footer has **Close**, **Rerun**, and a **More actions** menu:

- **Rerun** opens Discover with the captured query, source, time range and evaluation clock. The new run searches the data as it is now, so its results can differ from the receipt.
- **Open in Discover** (in **More actions**) opens Discover with the same query and source over the last 15 minutes.

Both are unavailable for an execution that read a pipeline or rule source, which Discover cannot open.

## Link an execution to a hunt

1. Open the entry.
2. Open **More actions** and select **Link to hunt**.
3. In **Link search to hunt**, choose the **Hunt** and, optionally, the **Step** whose results the search becomes. Keep or change the **Search title**, add an **Investigation note**, and select **Link search**.

The hunt keeps a reference to that exact execution. **Link to hunt** is disabled for an entry without a captured execution (**This entry has no captured execution to link.**) and without the hunt permissions (**Linking to a hunt requires hunts:read and hunts:manage.**).

## Compare two executions

1. Tick the checkboxes of two rows. The selection is kept when you change pages.
2. Select **Compare** in the bar above the table. It is disabled until exactly two rows are selected (**Select exactly two executions to compare.**).

**Compare query executions** shows the earlier and the later execution side by side, from **Completed** and **Query** to **Result SHA-256**. Each line that differs is marked **Differs**.

## Watch running jobs and realm workload

The toolbar has two more actions:

- **Running jobs** lists your background searches and pipelines while they run. Open one to inspect or cancel it. See [Act on search results](discover-actions.md).
- **Realm workload**, shown with `indexers:manage`, lists the 50 heaviest completed executions across people in the realm over the **Last hour**, **Last 6 hours** or **Last 24 hours**, ranked by duration, rows scanned or reader bytes, and the active background jobs. **Open my execution** opens the receipt of one of your own entries, and **Cancel my job** stops one of your jobs.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Query History**, read entries and receipts, **Compare** | `discover:read` |
| **Rerun**, **Open in Discover** | `discover:read` |
| **Link to hunt** | `hunts:read` and `hunts:manage` |
| **Realm workload** | `indexers:manage` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **No query history** | You have not completed a search in this realm, or none is still accessible to you. | Select **Open Discover** and run a search. |
| **No matching executions** | No entry matches the search text and purposes. | Change the search or tick more purposes. |
| **No accessible executions on this page** | The entries on this page are withheld because your access changed. | Go to the first page. |
| `NOT_FOUND` when you open an entry | Your access to the original data no longer covers the entry. | Run the search again with your current access. |
| `QUERY_HISTORY_LIMIT_INVALID` | A page size outside 1 to 500 was requested. | Choose 50, 100, 250 or 500 rows. |
| `QUERY_HISTORY_SEARCH_INVALID` | The search text is longer than 200 bytes or contains a control character. | Shorten the search text. |
| `QUERY_HISTORY_PURPOSE_INVALID` | The request named an unknown purpose. | Choose purposes from the **Purpose** filter. |
| `LIST_CURSOR_INVALID`, `LIST_DIRECTION_INVALID`, `LIST_ORDER_INVALID` | A page link or sort no longer matches the list. | Go to the first page and sort again. |
| **This result receipt does not belong to the selected execution.** | The receipt returned does not match the execution. | Reopen the entry from the history. |

## Next steps

- [Search events in Discover](discover.md)
- [Save and run searches](saved-searches.md)
- [Run a hunt](../security/hunts.md)
