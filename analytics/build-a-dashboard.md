---
description: "Create a dashboard, add visualization panels from the builder or a StrikeQL pipeline, library and Markdown panels, add controls that filter every panel, and save the result as a new version."
tags: [Dashboards, Visualizations, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Build a dashboard

You build a dashboard in edit mode. You add panels, arrange them on a 12-column grid, add controls that filter every panel, and save. Each save records a new version with an optional change note. This page covers your own dashboards: a pack dashboard cannot be edited, so duplicate it first. See [Use dashboards](dashboards.md).

## Before you begin

- Your role grants `dashboards:manage`. Saving a panel to the visualization library also needs `visualizations:manage`. See [Permissions reference](../reference/permissions.md).
- Your role grants `discover:read`, so the editor can preview panel queries. See [Search events in Discover](discover.md).
- An Index or a Data View holds the data the panels read, for example the `Windows` Data View of the Windows pack. See [Manage Data Views](../data-management/data-views.md).

## Create a dashboard

1. Open **Analytics**, then **Dashboards**.
2. Select **Create dashboard**. Atlas creates a dashboard named `New Dashboard` and opens it.
3. Select **Edit**. The title reads **Editing New Dashboard**, and the toolbar adds **Create visualization**, **Add panel**, **Add from library** and **Controls**.
4. Select **Settings** to set the **Title**, **Description** and **Tags**, then **Apply**.

An empty dashboard in edit mode shows **Add to the workspace** with the same three building blocks: **Add panel**, **Add from library** and **Add controls**.

You can also start from Discover: **Add to dashboard** in the search actions menu adds the current search as a panel to a new or existing dashboard. See [Act on search results](discover-actions.md).

## Add a visualization panel

A visualization is one panel type. You define its data one of two ways, and draw it as any visual type, **Table** included.

1. Select **Create visualization**, or **Add panel** and then **Visualization**.
2. Under **Data**, choose the **Source**: **All indexes**, **One index**, **Several indexes** or a **Data view**.
3. Choose how to define the data with the **Builder** | **StrikeQL** switch beside **Data**:
   - **Builder**: enter a StrikeQL filter in **Filter** (`*` for every record), then set the metrics and grouping in the steps below.
   - **StrikeQL**: write the full pipeline. See [Use a StrikeQL pipeline](#use-a-strikeql-pipeline).
4. Under **Visualization**, choose the visual: **Table**, **Metric**, **Bar**, **Line**, **Area**, **Donut**, **Heat map**, **Treemap**, **Gauge**, **Scatter** or **Map**.
5. With the builder, in **Group by**, choose **Time, one group per interval**, **Top values of a field** or **Nothing, one value**. For top values, choose the field and **Top values** (1 to 10,000). Add **Break down by** for a second split.
6. With the builder, add metrics. For each, choose the **Aggregation**: **Count of records**, **Unique count**, **Average**, **Sum**, **Minimum**, **Maximum**, **Median**, **Percentile**, **Standard deviation** or **Variance**, and the **Field** when the aggregation reads one. Set a **Label** to rename it in legends, axes and table headers. Select **Add metric** under the last metric for another.
7. Under **Display**, set the **Panel title** and **Width**. Select **Use its own time range** to fix the panel to a range other than the dashboard's.
8. Select **Apply and close**.

The preview follows every change. **Test query** shows **Matching records**, **Groups returned** and **Fields in source**. Nothing is saved until you apply. A query error shows its StrikeQL code, for example `SQL2004`.

{% code title="How people authenticate (Windows | Authentication)" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id = 4624) AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
```
{% endcode %}

The pack panel above is a **Donut** with **Top values of a field** on `auth_protocol` (6 values) and **Count of records**. A **Metric** over the failed logon filter with **Unique count** of `src_endpoint.ip` gives the pack's **Sources with failures** panel.

Chart options depend on the type: **Stack series**, **Horizontal bars**, **Donut hole**, **Show legend**, **Value labels**, **Goal or maximum**, and **Thresholds** with the tones **Good**, **Warning** and **Critical** for a gauge.

### Use a StrikeQL pipeline

With **StrikeQL**, the panel draws the exact result of a read-only pipeline.

1. Select **StrikeQL** beside **Data**. The builder's settings are written as the pipeline that computes them, so you keep working from where you were.
2. Edit the **StrikeQL pipeline**. **Format** in the editor's header puts one stage on each line.
3. Select **Test pipeline**. The result shows **Output rows**, **Rows returned** and **Columns**.
4. Under **Visualization**, the visuals that fit the result's columns are available. The others are unavailable, and their tooltip says why, for example **Needs a time column, for example from timechart.** **Table** always fits.
5. Select **Apply and close**.

**Builder** is available again only while the pipeline says exactly what the builder can: a filter, then `stats`, `timechart span=...`, or `stats ... by <field> | sort -<metric> | head <n>`. Otherwise its tooltip says what the builder cannot express. A StrikeQL panel stays on its dashboard: the visualization library keeps builder visualizations.

A StrikeQL panel from a pack dashboard keeps **Automatic** as its visual: a line for a time column, a donut or bars for groups, one number for one value, otherwise a table. Choose another visual to fix it.

{% code title="Logon outcomes per hour" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625) AND NOT actor.user.name = "*$"
| eval outcome = if(winlog.event_id = "4624", "Success", "Failure")
| timechart span=1h count by outcome
```
{% endcode %}

The Control Plane checks the pipeline and an Indexer runs the preview. A panel pipeline must be read-only, so `collect` and `outputlookup` are refused, and it cannot replace or append input rows, because the dashboard filters must stay effective. See [timechart](/docs/strikeql/reference/commands/timechart.md) and [Write queries for dashboards and reports](/docs/strikeql/guides/dashboards-and-reports.md).

## Add a library visualization or text

{% tabs %}
{% tab title="From the library" %}
1. Select **Add from library**. The **Visualization library** opens.
2. Choose a saved visualization.

The panel stays linked: edits to the library visualization reach every dashboard that uses it. If you change the linked panel on this dashboard, applying keeps your change on this dashboard only and unlinks the panel. To store a panel in the library, open its **More actions** menu and select **Save to library**. Deleting a library visualization makes dashboards that reference it fall back to their stored copy.
{% endtab %}
{% tab title="Markdown text" %}
1. Select **Add panel**, then **Markdown text**. The sheet **Add text panel** opens.
2. Enter the **Panel title** and the **Markdown** for headings, context and links. No query is run.
3. Select **Apply and close**.

Pack dashboards use a text panel, for example **How to read this dashboard**, to explain their panels.
{% endtab %}
{% endtabs %}

## Arrange and configure panels

Drag a panel to move it and drag its corner to resize it. A panel is at least 2 of the 12 grid columns wide. In edit mode, the panel's **More actions** menu adds:

- **Edit visualization** or **Edit text**.
- **Panel settings**: **Show title**, **Title**, **Description**, **Apply custom time range** with **From** and **To**, and a panel **Query**. Select **Apply**.
- **Duplicate**, which adds a copy named `<title> (copy)`.
- **Remove**.

## Export a dashboard

In view mode, select **Export**, then **PDF**. The PDF is saved and opens in a new tab. It holds every panel as it reads now, in the style of an Atlas report. It waits for panels that are still searching. **JSON** saves the dashboard itself, to import elsewhere. To send a dashboard on a schedule, see [Scheduled reports](scheduled-reports.md).

## Add controls

Controls narrow every panel by a selected value of a field.

1. Select **Controls**, then **Add control**.
2. Choose the source: a **Data view**, or **Use an index name** and enter the **Index**.
3. Choose the **Field** and an optional **Label**.
4. Choose the **Control type**:
   - **Options list**: pick from the field's values.
   - **Range slider**: filter a numeric field between a low and a high bound.
   - **Values from a query**: the option list is the distinct values of the field within the results of a **Values query (StrikeQL)**. **Add StrikeQL control** opens the sheet with this type selected.
5. Set the **Minimum width** (**Small**, **Medium** or **Large**) and, if wanted, **Expand width to fit available space**.
6. Select **Add control**.

To set a default selection, pick a value in the control and save the dashboard. Otherwise every viewer starts from all values. Each Windows pack dashboard has one control, **Host**, an options list on `device.hostname`.

Select **Controls**, then **Add time slider control** to narrow the time range with a slider. **Controls**, then **Settings** opens **Control settings**: **Label position**, **Apply global filters to controls**, **Apply global time range to controls**, **Validate user selections**, **Chain controls**, **Apply selections automatically**, and **Delete all**.

## Set dashboard options

Select **Settings** in edit mode. Besides the title, description and tags:

| Option | Effect |
| --- | --- |
| **Store time with dashboard** | Saves the current time range as the dashboard default. |
| **Use margins between panels** | Spaces the grid. |
| **Show panel titles** | Shows or hides every panel title. |
| **Sync color palettes across panels** | The same value keeps its color in every panel. |
| **Sync cursor across panels** | Shows the hover position on every chart at once. |
| **Sync tooltips across panels** | Shows the tooltips of every chart at once. |

## Save the dashboard

1. Select **Save**. The sheet **Save version** says which version it saves.
2. Enter a **Change note (optional)**, for example `Added the failed sign-ins panel`, and select **Save version**, or select **Save without a note**.

Select **Reset** to discard unsaved changes, or **View mode** to leave edit mode. While changes are unsaved, the header shows **Unsaved changes**.

| Limit | Value |
| --- | --- |
| Panels per dashboard | 256 |
| Filters, controls | 128 each |
| Saved definition | 512 KiB |
| Name | 160 bytes |
| Description | 4,000 bytes |
| Change note | 2,000 bytes |

## Permissions

| Action | Permission |
| --- | --- |
| Create, edit and save a dashboard | `dashboards:manage` |
| Save a panel to the library, edit or delete a library visualization | `visualizations:manage` |
| Add a library visualization | `visualizations:read` |
| Preview panel queries | `discover:read` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **Edit** is disabled | The dashboard is view-only for you, a pack manages it, or you lack `dashboards:manage`. The tooltip names the reason. | Ask for **Can edit**, or duplicate the dashboard. See [Use dashboards](dashboards.md). |
| `CONFLICT` with **dashboard changed to version** | Someone saved after you opened it. | Reload, review the change and save again. |
| `VALIDATION_001` with **dashboard panels exceed the limit of 256** | Too many panels. | Split the dashboard. |
| `VALIDATION_001` with **dashboard definition exceeds the 512 KiB limit** | The panels, filters, options and controls together are too large. | Remove panels or shorten queries. |
| `CONFLICT` with **dashboard StrikeQL bindings changed; save the dashboard again** | The Indexer query semantics changed while you edited. | Save again. |
| `VALIDATION_001` with **dashboard pipelines cannot replace or append input rows** | A pipeline panel uses a command that replaces or appends input rows. | Rewrite the pipeline so it reads the dashboard's records. |
| **Save these index patterns as a data view before adding the visualization to the library.** | Library visualizations need a single Index or a Data View. | Create a Data View. See [Manage Data Views](../data-management/data-views.md). |
| **This panel has no supported visualization** | The stored panel has a shape the dashboard cannot chart. | Edit the panel and rebuild it. |

## Next steps

- [Use dashboards](dashboards.md)
- [Schedule a dashboard report](scheduled-reports.md)
- [Build tables and charts with pipelines](/docs/strikeql/guides/pipelines-in-practice.md)
- [Act on search results](discover-actions.md)
