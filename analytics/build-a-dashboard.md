---
description: "Create a dashboard, add chart, table and text panels from the builder or a StrikeQL pipeline, add controls that filter every panel, set its options and save it as a new version."
tags: [Dashboards, Visualizations, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Build a dashboard

You build a dashboard in edit mode: add panels, arrange them, add controls that filter every panel, then save. Every save keeps a new version. A pack dashboard cannot be changed: copy it first with **Duplicate**. See [Use dashboards](dashboards.md#copy-a-dashboard).

| You want to | Read |
| --- | --- |
| Start a dashboard | [Create a dashboard](#create-a-dashboard) |
| Add a chart, table or figure | [Add a visualization](#add-a-visualization) |
| Draw a StrikeQL pipeline | [Use a StrikeQL pipeline](#use-a-strikeql-pipeline) |
| Add saved visualizations or text | [Add a library visualization or text](#add-a-library-visualization-or-text) |
| Let readers filter every panel | [Add controls](#add-controls) |
| Name it and set how its panels look | [Set dashboard options](#set-dashboard-options) |
| Keep your changes | [Save the dashboard](#save-the-dashboard) |
| Bring in a dashboard from another tenant | [Import a dashboard](#import-a-dashboard) |

## Create a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-create-dashboard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-create-dashboard.webp" alt="The Create dashboard sheet with the Template field and Create dashboard"></picture><figcaption><p>Create dashboard</p></figcaption></figure>

Open **Analytics**, then **Dashboards**, and select **Create dashboard**.

1. **Template.** **Blank dashboard**, or a dashboard to copy, such as one a pack brought.
2. **Create dashboard** creates it and opens it.

You can also start in Discover: **Add to dashboard** in **Search actions** adds a search as a panel. See [Act on search results](discover-actions.md#add-the-search-to-a-dashboard).

## Edit a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboard-edit-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboard-edit.webp" alt="A dashboard in edit mode with Create visualization, Add panel, Add from library, Controls, Settings, View mode and Save"></picture><figcaption><p>Edit mode</p></figcaption></figure>

Open your dashboard and select **Edit**. The title reads **Editing** and the name.

1. **Create visualization** adds a chart, table or figure. See [Add a visualization](#add-a-visualization).
2. **Add panel** chooses between **Visualization**, **From library** and **Markdown text**.
3. **Add from library** adds a saved visualization.
4. **Controls** adds filters for every panel. See [Add controls](#add-controls).
5. **Settings** sets the name, tags and options. See [Set dashboard options](#set-dashboard-options).
6. **View mode** leaves edit mode. Your changes stay until you save or reset them.
7. **Save** keeps your changes as a new version. See [Save the dashboard](#save-the-dashboard).

Drag a panel to move it, and drag its corner to resize it. In edit mode, a panel's **More actions** also holds **Edit visualization** (or **Edit text**), **Panel settings**, **Duplicate** and **Remove**. **Panel settings** sets the panel's title and description, its own time range and query, and **Value drilldowns** that open Discover, another dashboard or a web address from a value.

## Add a visualization

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-viz-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-viz-editor.webp" alt="The visualization editor beside the dashboard, with the live preview first, then the source, the Builder and StrikeQL switch, the filter and Apply and close"></picture><figcaption><p>The visualization editor</p></figcaption></figure>

Select **Create visualization**.

1. **The preview** follows every change. It comes first in the sheet, and the form follows it in the same scrolling column. **Test query** shows how many records matched and how many groups came back.
2. **Source.** **All indexes**, **One index**, **Several indexes** or a Data View.
3. **Builder** or **StrikeQL**: build the panel step by step, or write a pipeline. See [Use a StrikeQL pipeline](#use-a-strikeql-pipeline).
4. **Filter.** A StrikeQL filter for the records to count. `*` counts every record.
5. **Apply and close** adds the panel. **Nothing is saved until you apply.**

Lower in the form:

| Part | What it sets |
| --- | --- |
| **Visualization** | The kind of chart: **Table**, **Metric**, **Bar**, **Line**, **Area**, **Donut**, **Heat map**, **Treemap**, **Gauge**, **Scatter** or **Map**. |
| **Group by** | **Time, one group per interval**, **Top values of a field**, or **Nothing, one value**. **Break down by** adds a second split. |
| **Metric** | Its **Aggregation**, such as **Count of records**, **Unique count** or **Average**, and the **Field** it reads. **Add metric** adds another. |

Under **Display**, set the **Panel title** and its **Width**. **Use its own time range** gives the panel a period other than the dashboard's. Chart options depend on the kind, such as **Stack series**, **Show legend**, **Value labels** or **Thresholds** for a gauge.

**Series colors**, under **Display** on a bar, line, area or scatter chart, and **Slice colors** on a donut, set the color of each series or slice the result has. Choose a preset or **Custom RGB**:

| Choice | What it gives |
|---|---|
| **Automatic** | The next color of the chart palette, in order of size. A severity takes its severity color, and its square in the list shows that color. |
| **Severity** | **Critical**, **High**, **Medium**, **Low** or **Informational**, the colors every severity badge uses. |
| **Outcome** | **Failure**, **Warning** or **Success**. |
| **Chart palette** | **Color 1** to **Color 10**, or **Grey** for values that are not a category of their own. |
| **Custom RGB** | Any color, picked or typed as `#rrggbb`. |

A preset follows the light and the dark theme; a custom color is the same in both. A color is saved under the series name, so it stays when the order of the series changes, and a saved color for a series the current result does not have stays listed until you clear it. Series that are severities are drawn worst first, with the vendor words for the same levels, such as **Severe** or **Moderate**, read as their level. An area chart of several series stacks them: each series sits on the ones before it, so its line is their running total, not its own value. Turn off **Stack series** to draw each line at its own value; a line chart never stacks. On a stacked area, the series drawn first is in front, so a zero series never hides another. Reports and exports use the same colors.

A panel grouped by time covers every interval of its period. An interval without records counts zero for **Count of records**, a sum or **Unique count**, and has no value for an average, a minimum or a maximum, so the line breaks there. Each value is drawn at the middle of its interval. Hover the chart to see the exact time under the pointer and the interval it falls in, which the chart shades. The first and the last interval end where the period does.

{% code title="Windows Data View | successful interactive sign-ins, as on the Authentication dashboard" %}
```strikeql
(metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code = "4624") AND NOT user.name = "*$" AND NOT logon_type_id IN (1, 5)
```
{% endcode %}

## Use a StrikeQL pipeline

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-viz-strikeql-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-viz-strikeql.webp" alt="The visualization editor in StrikeQL mode with a timechart pipeline of events per Event Log channel, its Format button and the preview drawn from it"></picture><figcaption><p>A StrikeQL panel</p></figcaption></figure>

Select **StrikeQL** beside **Data**. What you built so far is written as the pipeline that computes it.

1. **StrikeQL pipeline.** Change the pipeline. It must only read: commands that write, or replace the records, are refused, so the dashboard's filters keep working.
2. **Format** puts each stage on its own line.
3. **The preview** draws the result.

**Test pipeline**, below the editor, runs the pipeline and shows the rows and columns it returns. Under **Visualization**, lower in the form, only the kinds that fit the result can be chosen. Point at another to read what it needs, for example a time column. **Table** always fits.

{% code title="Windows Data View | sign-in outcomes per hour" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code IN ("4624", "4625") AND NOT user.name = "*$"
| eval outcome = if(metadata.event_code = "4624", "Success", "Failure")
| timechart span=1h count by outcome
```
{% endcode %}

A `timechart` panel covers every interval of its period, as a builder panel does: intervals with no records are added, so the line drops to zero there instead of joining the points either side of the gap. `count`, `sum` and `dc` give zero for such an interval, and an average, a minimum or a maximum gives no value. A `timechart ... by` field draws one series per value, and **Series colors** sets their colors.

**Builder** comes back only while the pipeline says no more than the builder can: a filter, then `stats`, `timechart`, or `stats ... by` a field with `sort` and `head`. A StrikeQL panel stays on its dashboard and cannot go to the library. See [Write queries for dashboards and reports](/docs/strikeql/guides/dashboards-and-reports.md).

## Add a library visualization or text

{% tabs %}
{% tab title="From the library" %}
Select **Add from library** and choose a saved visualization. The panel stays linked: a change to the saved visualization reaches every dashboard that uses it. Changing the panel on this dashboard unlinks it and keeps the change here only.

To keep a panel in the library, open its **More actions** and select **Save to library**.
{% endtab %}
{% tab title="Text" %}
Select **Add panel**, then **Markdown text**. Enter the **Panel title** and the text, with headings, lists and links, then select **Apply and close**.

Pack dashboards use a text panel such as **How to read this dashboard** to explain their panels.
{% endtab %}
{% endtabs %}

## Add controls

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-add-control-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-add-control.webp" alt="The Add control sheet with the data view, the field, the control type, the minimum width and Add control"></picture><figcaption><p>Add a control</p></figcaption></figure>

Select **Controls**, then **Add control**. A control filters every panel by the values of one field.

1. **Data view**, or **Use an index name** to name one Index.
2. **Field.** The field readers filter by, such as `device.hostname`.
3. **Control type.** **Options list** to pick values, **Range slider** for a number between two bounds, or **Values from a query** to offer only the values a StrikeQL query returns.
4. **Minimum width.** **Small**, **Medium** or **Large**. **Expand width to fit available space** lets it grow.
5. **Add control** adds it to the dashboard.

**Add time slider control** adds a slider that narrows the time range. **Add StrikeQL control** opens the same sheet with **Values from a query** chosen. **Settings**, in the same menu, sets how controls work together, such as **Chain controls** and **Apply selections automatically**.

To give readers a starting selection, pick values in the control and save the dashboard.

## Set dashboard options

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboard-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboard-settings.webp" alt="The Dashboard settings sheet with the title, tags and description, how panels look and share time, the time chart annotations and Apply"></picture><figcaption><p>Dashboard settings</p></figcaption></figure>

Select **Settings**.

1. **Title**, **Tags** and **Description**: how people find the dashboard.
2. **Panels.** **Show panel titles**, **Use margins between panels**, and what panels share: **Sync color palettes** keeps a value's color the same in every panel, **Sync the cursor** and **Sync tooltips** show them on every chart at once. **Store time with the dashboard** keeps the current time range and opens the dashboard with it.
3. **Time chart annotations.** **Add layer** marks events, such as deployments, on every chart drawn over time. Give each layer a **Name** and a **Filter**.
4. **Apply** keeps the settings in your changes. Save the dashboard to keep them.

## Save the dashboard

Select **Save**. The **Save version** sheet says which version it will be. Enter a **Change note (optional)**, such as `Added the failed sign-ins panel`, then select **Save version**, or **Save without a note**.

**Reset** drops every change since the last save. If someone saved the dashboard while you edited it, reload it and make your change again.

| Limit | Value |
| --- | --- |
| Panels on one dashboard | 256 |
| Filters, and controls | 128 each |

## Import a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-import-dashboard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-import-dashboard.webp" alt="The Import dashboard sheet with Export file, Or paste the export and Import dashboard"></picture><figcaption><p>Import dashboard</p></figcaption></figure>

On **Dashboards**, select **Import JSON**.

1. **Export file.** Select **Choose a file** and choose a file you exported with **Export**, then **JSON**, or drop it there. The button beside the name of the file takes it away again.
2. **Or paste the export** instead of choosing a file.
3. **Import dashboard** creates a dashboard you own from it.

Atlas checks the export against this tenant first. When a Data View or library visualization it needs is missing here, **What blocks the import** says which, and **Choose a data view** lets you pick one of yours instead.

## Who can do what

| To | You need |
| --- | --- |
| Create, change, import and save dashboards | `dashboards:manage` |
| See the data in the preview and the panels | `discover:read` |
| Add a library visualization | `visualizations:read` |
| **Save to library** | `visualizations:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Edit** is unavailable: **You cannot edit this dashboard.** | It is shared with you for viewing, or your role cannot change dashboards. | Ask the owner for **Can edit**, or copy it with **Duplicate**. |
| There is no **Edit** | A pack keeps the dashboard. | Copy it with **Duplicate**. |
| A chart kind is unavailable in StrikeQL mode | The result lacks what that chart needs. | Point at it to read what is missing, or choose **Table**. |
| **Save this multi-index source as a data view before adding the panel to the visualization library.** | Library visualizations read one Index or one Data View. | Create a Data View. See [Manage Data Views](../data-management/data-views.md). |
| **No supported visualization** | The panel was imported in a form the dashboard cannot chart. | Select **Rebuild panel** and build it again. |

## Next steps

- [Use dashboards](dashboards.md)
- [Generate and schedule reports](scheduled-reports.md)
- [Build tables and charts with pipelines](/docs/strikeql/guides/pipelines-in-practice.md)
- [Act on search results](discover-actions.md)
