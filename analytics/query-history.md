---
description: "Find a search you ran, read what it searched and answered, run it again, link it to a hunt, compare two runs and see the tenant's heaviest searches."
tags: [Query history, Discover]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Review your query history

**Query History** lists the searches you ran, newest first. Each entry is a receipt of a result you really received: what was searched, over which time, what came back and how complete it was. Opening an entry never runs the search again. Your history is yours: nobody else sees it.

| You want to | Read |
| --- | --- |
| Find a search you ran | [Find a past search](#find-a-past-search) |
| See what a search read and answered | [Open an entry](#open-an-entry) |
| Run it again, or link it to a hunt | [Run it again or link it to a hunt](#run-it-again-or-link-it-to-a-hunt) |
| See what changed between two runs | [Compare two entries](#compare-two-entries) |
| Find the searches that load the Indexers | [See the tenant's workload](#see-the-tenants-workload) |

Open **Analytics**, then **Query History**.

## Find a past search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-query-history-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-query-history.webp" alt="Query History with the Search queries box, the Purpose filter, Tenant workload, Running jobs, the list of searches and the pager"></picture><figcaption><p>Query History</p></figcaption></figure>

1. **Search queries** finds entries whose query contains what you type.
2. **Purpose** shows only searches made for the purposes you tick: **Discover**, **Saved search**, **Dashboard**, **Detection rule** or **Investigation**. One stays ticked.
3. **Tenant workload** shows the heaviest searches of everyone in the tenant. See [See the tenant's workload](#see-the-tenants-workload).
4. **Running jobs** lists your background searches while they run. See [Run a search as a background job](discover-actions.md#run-a-search-as-a-background-job).
5. Select a row to open the entry.
6. **Table options** chooses the columns and saves the layout as a view.
7. **Rows per page** and the arrows move through the whole history.

Select **Completed** or **Duration** to sort by it. Search, filter and sort cover your whole history, not only the page on screen.

| Column | Shows |
| --- | --- |
| **Completed** | When the result came back. |
| **Query** | The StrikeQL query, or **No query filter**. |
| **Purpose** | What the search was for, or **Not declared**. |
| **Matched / returned** | How many records matched, and how many came back on that page. |
| **Duration** | How long it took. |
| **Status** | Whether the answer was complete. |

An entry shows only while you may still read the data it searched. When your access changes, entries you can no longer read are held back. A page can then read **No accessible executions on this page**: go back to the first page.

## Open an entry

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-query-execution-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-query-execution.webp" alt="One query history entry with its status, counts and duration, the Query, What it read, What it answered and Rerun"></picture><figcaption><p>A query history entry</p></figcaption></figure>

1. **The result at a glance.** Status, how many records matched and came back, and how long it took.
2. **Query.** The exact query, and a scope filter when the search had one.
3. **What it read.** The source, the time range and whether time meant the event time or the time the Indexer received the record.
4. **What it answered.** When it finished, the counts and **Complete**: whether all data of the range was read.
5. **Rerun** opens Discover with the same search. **More actions** holds **Link to hunt** and **Open in Discover**.

Lower in the sheet, **What it cost** shows the rows scanned, data read from disk, segments scanned and Index parts searched, as the Indexers reported them.

When part of the answer was missing, the entry says **This result is not the whole answer**, with what was left out.

Opening an entry checks your access again. It is a fresh decision, not a copy of the earlier page.

## Run it again or link it to a hunt

- **Rerun** opens Discover with the same query, source and time range. It searches the data as it is now, so the result can differ from the receipt.
- **Open in Discover**, in **More actions**, opens Discover with the same query and source over the last 15 minutes.
- **Link to hunt**, in **More actions**, adds this exact result to a hunt. Choose the **Hunt** and, if you like, the step the result belongs to, keep or change the title, add a note and select **Link search**. See [Run a hunt](../security/hunts.md).

**Rerun** and **Open in Discover** are unavailable for a search that read a pipeline or a rule source, which Discover cannot open.

## Compare two entries

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-query-compare-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-query-compare.webp" alt="Compare query executions with the earlier and the later execution side by side and the lines that differ marked"></picture><figcaption><p>Compare two entries</p></figcaption></figure>

Tick two rows, then select **Compare** above the table.

1. **Earlier execution.** The run that finished first.
2. **Later execution.** The other run, line by line beside it, from the query to the cost figures.
3. **Differs** marks each line that is not the same in both.

**Compare** stays unavailable until exactly two rows are ticked. Your ticks stay when you change pages.

## See the tenant's workload

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-query-workload-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-query-workload.webp" alt="The Tenant query workload sheet with the window, the ranking, the Source and Person filters, the heaviest completed executions and the Active background jobs section"></picture><figcaption><p>Tenant workload</p></figcaption></figure>

Select **Tenant workload**. It is there when you may manage Indexers.

1. **Window** and **Rank by.** The last hour, 6 hours or 24 hours, ranked by duration, rows scanned or bytes read.
2. **Source** and **Person** narrow the list to one kind of search or one person.
3. **Completed executions.** The 50 heaviest searches of everyone in the tenant: search pages, dashboard panels, saved searches and Detection Rules. Open your own to read its receipt with **Open my execution**.
4. **Active background jobs.** The background searches running now. **Cancel my job** stops one of yours.

Use it to find the dashboard panel or Detection Rule that keeps the Indexers busy.

## Who can do what

| To | You need |
| --- | --- |
| Open **Query History**, read entries, compare | `discover:read` |
| **Rerun**, **Open in Discover** | `discover:read` |
| **Link to hunt** | `hunts:read` and `hunts:manage` |
| **Tenant workload** | `indexers:manage` |
| See people's names in **Tenant workload** | `users:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No query history** | You have not run a search in this tenant, or none you can still read. | Select **Open Discover** and run a search. |
| **No matching executions** | Nothing matches the search text and purposes. | Change the search or tick more purposes. |
| **No accessible executions on this page** | Your access changed, so these entries are held back. | Go to the first page. |
| An entry no longer opens | You can no longer read the data it searched. | Run the search again with your current access. |
| **Link to hunt** is unavailable | The entry has no captured result, or you lack the hunt permissions. Point at it to read which. | Run the search again, or ask for `hunts:read` and `hunts:manage`. |

## Next steps

- [Search events in Discover](discover.md)
- [Save and run searches](saved-searches.md)
- [Run a hunt](../security/hunts.md)
