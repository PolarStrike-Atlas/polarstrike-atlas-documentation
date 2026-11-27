---
description: "Review the Discover result pages you completed, check their result receipts, run a search again and link an execution to a hunt."
tags: [Query history, Discover, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review your query history

**Query History** lists the Discover result pages you completed, newest first. Each entry is a record of an actual returned page: the exact request, the match count, the number of returned records, the coverage status and a SHA-256 of the result. It is not a browser cache, and opening an entry never reruns the search. The history is personal: other people cannot see your entries.

## Before you begin

- Your role grants `discover:read`. See [Permissions reference](../reference/permissions.md).
- You have run searches in Discover. See [Search events in Discover](discover.md).
- To link an entry to a hunt, your role grants `hunts:read` and `hunts:manage`, and a hunt exists. See [Run a hunt](../security/hunts.md).

## Find a past search

1. Open **Analytics**, then **Query History**.
2. Browse the table. Use the pager to move to older entries, and choose 10, 25, 50 or 100 rows per page (50 by default).

| Column | Meaning |
| --- | --- |
| **Completed** | When the result page was returned. |
| **Query** | The StrikeQL query of the request. |
| **Matched** | The number of matching records reported for the search. |
| **Returned** | The number of records on that page. |
| **Duration** | How long the search took, in ms. |
| **Status** | The coverage of the result: `complete`, `partial` or `unknown`. |

An entry appears only while your original data access to it remains valid. When access changes, the entry is withheld, so a page can read **No accessible executions on this page**: continue to the next page to look for older entries.

<figure><picture><source srcset="../.gitbook/assets/atlas-query-history-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-query-history.png" alt="Query History listing completed Discover searches on the Windows Data View with their match counts, durations and complete status"></picture><figcaption><p>Your personal query history.</p></figcaption></figure>

## Open an execution

Select a row. The sheet **Query execution** shows:

- **Captured request**: the exact request as JSON, with the Data View or Index, the query, the time range and the columns.
- **Result receipt**: **Completed**, **Status**, **Matched**, **Returned** and **Result SHA-256**.

Opening the sheet checks your access again. The receipt is a fresh access decision, not an offline copy of the earlier response.

## Run a search again

In **Query execution**, select **Run this search again**. Discover opens with the captured request. The new run searches the data as it is now, so its results can differ from the receipt.

## Link an execution to a hunt

1. Open the entry.
2. Select **Link to hunt** in the sheet footer.
3. In **Link query to hunt**, choose the hunt, keep or change the **Query title**, add an **Investigation note**, and select **Link query**.

The hunt keeps a reference to that exact execution. **Link to hunt** is disabled for an entry without a captured execution (**This entry has no captured execution to link.**) and without the hunt permissions (**Linking to a hunt requires hunts:read and hunts:manage.**).

## Permissions

| Action | Permission |
| --- | --- |
| Open **Query History** and read entries and receipts | `discover:read` |
| **Run this search again** | `discover:read` |
| **Link to hunt** | `hunts:read` and `hunts:manage` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **No query history** | You have not completed a Discover search in this realm, or none is still accessible to you. | Select **Open Discover** and run a search. |
| **No accessible executions on this page** | The entries on this page are withheld because your access changed. | Go to the next page. |
| `NOT_FOUND` when you open an entry | Your access to the original data no longer covers the entry. | Run the search again with your current access. |
| `VALIDATION_001` with **limit must be 1..100** | A page size outside 1 to 100 was requested. | Choose 10, 25, 50 or 100 rows. |
| **This result receipt does not belong to the selected execution.** | The receipt returned for a hunt link does not match the execution. | Reopen the entry from the history. |

## Next steps

- [Search events in Discover](discover.md)
- [Save and run searches](saved-searches.md)
- [Run a hunt](../security/hunts.md)
