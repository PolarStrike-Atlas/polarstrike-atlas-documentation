---
description: "Turn a Discover search into a saved search, a dashboard panel, case or hunt evidence or a Detection Rule, run it as a background job, and see how it ran."
tags: [Discover, StrikeQL, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Act on search results

After a search in Discover, **Search actions** turns it into other work: a saved search, a dashboard panel, evidence in a case or a hunt, a Detection Rule or a background job. Every action uses the search you last ran, not changes in the query box you have not run yet. The sheets act on the search in the search bar, so none of them repeats the query.

| You want to | Read |
| --- | --- |
| Keep the search to run again | [Save the search](#save-the-search) |
| Chart it on a dashboard | [Add the search to a dashboard](#add-the-search-to-a-dashboard) |
| Keep records as case evidence | [Keep records as case evidence](#keep-records-as-case-evidence) |
| Add it to a hunt | [Add the search to a hunt](#add-the-search-to-a-hunt) |
| Alert on it | [Create a Detection Rule](#create-a-detection-rule) |
| Run a search too wide for the page | [Run a search as a background job](#run-a-search-as-a-background-job) |
| See how a search ran | [Inspect a search](#inspect-a-search) |
| Export the records | [Export search results](export-search-results.md) |

## Open the search actions

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-actions-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-actions-menu.webp" alt="The Discover search actions menu open with Add to hunt, Save as new saved search, Add to dashboard, Create Detection Rule, Add to case, Run as background job and Inspect search"></picture><figcaption><p>Search actions</p></figcaption></figure>

Run a search, then select **Search actions**, the wrench at the right end of the bar.

1. **Add to hunt** adds the search, or records from it, to a hunt.
2. **Save as new saved search** keeps the search to run again.
3. **Add to dashboard** adds the search to a dashboard as a panel.
4. **Create Detection Rule** opens a new rule with this query. It shows when you may manage Detection Rules.
5. **Add to case** keeps records as evidence in a case.
6. **Run as background job** starts the search at once, on the server, and keeps it running after you leave the page.
7. **Inspect search** shows how the last run went.
9. **Search by ingestion time** runs the search again over the time each record was stored instead of the time its event happened. Use it to find records that arrived late. The page says so while it is on, and **Search by event time** goes back. Pipelines, the live view and searches opened from an alert read by event time.

When Forecast is licensed, **Ask Forecast about this search** asks Forecast about a value in the results. When you opened a saved search, **Update saved search** saves your change as its next version. An action that cannot run now stays in the list: point at it to read why.

A search opened from an alert keeps the sources the alert read. Choose a current Data View before you save it, add it to a dashboard or create a rule from it.

## Save the search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-action-save-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-action-save.webp" alt="The Save search sheet with the Name and Description fields and Save search"></picture><figcaption><p>Save search</p></figcaption></figure>

Select **Save as new saved search**.

1. **Name.** Keep the suggested name or type your own.
2. **Description.** What the search is for. Optional.
3. **Save search** saves it.

The saved search keeps the source, the query, the time range and the columns. It is private to you until you share it. See [Save and run searches](saved-searches.md).

When you opened a saved search and changed it, choose **Update saved search** instead. Enter a **Change note**, then select **Save version**. It is unavailable when someone saved a newer version: open that version first.

## Add the search to a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-action-dashboard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-action-dashboard.webp" alt="The Add to dashboard sheet with the Dashboard, Panel title and Visualization fields, More actions and Add panel"></picture><figcaption><p>Add to dashboard</p></figcaption></figure>

Select **Add to dashboard**.

1. **Dashboard.** A dashboard you can change, or **+ New dashboard…** with a **New dashboard name**. Dashboards a pack manages are not listed.
2. **Panel title.** The name the panel shows.
3. **Visualization.** `bar`, `line`, `area`, `donut`, `metric` or `table`.
4. **More actions**, then **Build in the editor**, opens the panel in the dashboard editor first, to choose its groups and metrics with a live preview.
5. **Add panel** adds it to the bottom of the dashboard and saves a new version of the dashboard.

If someone saved the dashboard while the sheet was open, add the panel again. See [Build a dashboard](build-a-dashboard.md).

## Keep records as case evidence

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-action-case-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-action-case.webp" alt="The Add to case sheet with the evidence kind, the records to keep and the button that adds them"></picture><figcaption><p>Add to case</p></figcaption></figure>

Select **Add to case**. The search must be a filter that returned records.

1. **Separate events** keeps each record as its own piece of evidence. **One query result** keeps them together as one result.
2. **Records.** Pick up to 100, or **Select all shown**.
3. The button at the bottom adds them and counts the records you chose.

Lower in the sheet, choose **Existing case** and **Select an open case**, or **New case** with a **New case title** and a **Priority**. Then enter the **Evidence title** and the **Rationale**: what the records are and why they matter.

The case keeps the exact records, the query and its time window, so later retention of the Index does not change the evidence. Select **View case** in the confirmation to open it. See [Collect and review case evidence](../security/case-evidence.md).

## Add the search to a hunt

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-action-hunt-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-action-hunt.webp" alt="The Add to hunt sheet with the hunt, What to add, the Search title, the Investigation note and Add to hunt"></picture><figcaption><p>Add to hunt</p></figcaption></figure>

Select **Add to hunt**. The search must be a filter that returned records.

1. **Hunt.** An active hunt. A planned hunt must be started first.
2. **What to add.** **This search** keeps the whole search. **One event**, **Selected query results** (up to 100) or **One field value** keep records from it.
3. **Search title**, or **Evidence title** for records.
4. **Investigation note**, or **Why this matters** for records.
5. **Add to hunt** adds it. The confirmation offers **Open hunt**.

The hunt keeps the exact content you saw. New results never replace it. See [Run a hunt](../security/hunts.md).

## Create a Detection Rule

Select **Create Detection Rule**. The **Create detection rule** sheet opens with the query and the source of the search. Finish the rule there. See [Create a Detection Rule](../security/detection-rules.md).

## Run a search as a background job

Use a background job for a search that takes long, for example after **The search ran out of time**. It goes on after you leave the page.

1. Select **Run as background job**. The job starts at once, and the **Background job** sheet shows its **Status**.
2. While it runs, **Cancel job** stops it. Nothing is kept.
3. When it is done, load its results and page through them, or export up to 10,000 rows.

**Running jobs**, on the **Query History** page, lists your jobs while they run. See [Review your query history](query-history.md).

## Inspect a search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-action-inspect-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-action-inspect.webp" alt="The Inspect search sheet with What ran, its time range, Data View and time basis, and Copy request"></picture><figcaption><p>Inspect search</p></figcaption></figure>

Select **Inspect search**.

1. **What ran.** The time range, Data View, time basis and kind of search. The query is the one in the search bar. A search opened from a saved search or an alert can also carry an **Inherited filter** that is not in the bar.
2. **Copy request** copies the exact search, query included, to share with support.

**Result**, lower in the sheet, shows how many records or rows came out, how long the server worked, whether every record of the range was searched, and what the Indexers said about it. **Indexers that did not answer** appears when there are some. The result is still whole when others keep copies of their records.

To see how a query would run before it runs, end it with `| explain`. See [explain](/docs/strikeql/reference/commands/explain.md) and [Keep queries fast](/docs/strikeql/guides/performance.md).

## Write results with collect or outputlookup

A pipeline that ends with `collect` writes its rows into an Index. One that ends with `outputlookup` writes them into a lookup table. Its source is a Data View or an Index, not the records of an alert.

Discover asks before it writes, with the target named. Select **Run and write** to go on. See [collect](/docs/strikeql/reference/commands/collect.md) and [outputlookup](/docs/strikeql/reference/commands/outputlookup.md).

{% hint style="warning" %}
`outputlookup` can replace everything that the lookup table holds. A finished write cannot be undone.
{% endhint %}

When no answer came for a write, a line above the results says that it is not known whether the rows were written. Select **Send again**: rows that were written are not written twice. **Set aside** forgets the write. Look in the Index or the lookup table first, because the same search can then write its rows a second time.

## Who can do what

| To | You need |
| --- | --- |
| **Inspect search**, **Run as background job** | `discover:read` |
| **Save as new saved search**, **Update saved search** | `logs:saved_searches:manage` |
| **Add to dashboard** | `dashboards:manage` |
| **Create Detection Rule** | `detection_rules:read` and `detection_rules:manage` |
| **Add to case** | `cases:update`, and `cases:create` for a new case |
| **Add to hunt** | `hunts:read` and `hunts:manage` |
| Run a pipeline that ends with `collect` or `outputlookup` | `indexes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Run a search that returns records before adding them to a case.** | The search returned nothing. | Widen the query or the time range and search again. |
| **Pipeline output rows are derived, not stored records. Add records to a case from a filter search.** | Cases and hunts keep stored records only. | Run a filter instead of a pipeline. |
| **Select a data view or Index to save a reusable search.** | The search uses the sources of an alert. | Choose a current Data View and search again. |
| **A search that writes needs a data view or an Index as its source. This one reads the records of an alert.** | The search was opened from an alert. | Choose a Data View or an Index, then run it. |
| **Start this hunt before adding results to it.** | The hunt is still planned. | Start the hunt, then add the search. |

## Next steps

- [Save and run searches](saved-searches.md)
- [Build a dashboard](build-a-dashboard.md)
- [Export search results](export-search-results.md)
- [Create a Detection Rule](../security/detection-rules.md)
