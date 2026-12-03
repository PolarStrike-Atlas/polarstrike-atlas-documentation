---
description: "Read stored data, daily growth, the month-end projection and how long each Indexer's disk lasts, then add a storage price for cost and set monthly budgets."
tags: [Cost, Capacity, Budgets, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Track cost and capacity

**Cost & Capacity** turns the stored bytes that Indexers report into a capacity picture first: how much is stored, how fast it grows, where it will be at month end and how long each Indexer's disk lasts. Capacity works without any setup. Cost figures appear only once you set a storage price, the price of one GiB stored for one month. Monthly budgets follow.

Open **Cost & Capacity** under **Data Management** (`/atlas/cost`).

## Before you begin

- `usage:read` to view capacity, cost, forecasts and budgets; `usage:manage` to set the storage price and to create, edit or delete budgets. See [Permissions](../reference/permissions.md).
- At least one Indexer reporting storage observations. See [Manage Indexers](indexers.md).
- Indexes with data. See [Manage Indexes](indexes.md).
- When forecasts publish and whether budgets notify follow the **Cost and capacity** policy in [Atlas Settings](settings.md).

## Read capacity

The **Capacity** section opens the page.

| Figure | What it shows |
| --- | --- |
| **Stored now** | The stored bytes of every Atlas Index, replica copies included. The hint names the number of Indexes, or how many Indexers have not reported recently. |
| **Growth per day** | The slope of a straight line fitted to the daily measurements. It reads **Not forecast yet** until there are enough measured days. |
| **Projected at month end** | The stored bytes the forecast expects on the last day of this month, with the days left. |
| **Until the first disk is full** | The shortest days-until-full of any Indexer, and which Indexer fills first. |

<figure><picture><source srcset="../.gitbook/assets/atlas-cost-forecast-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-cost-forecast.png" alt="The Capacity section of Cost and Capacity with the stored, growth, month-end and disk figures, the stored data chart with its forecast and 95% interval, and the Indexer disks table"></picture><figcaption><p>Capacity: stored data, its forecast and how long each Indexer's disk lasts.</p></figcaption></figure>

### Stored data per day

The chart **Stored data per day** shows the **Measured** daily values, then the **Forecast** past today with its **95% interval**. Choose the horizon in the list beside it: **Next 30 days**, **Next 90 days** (the default), **Next 180 days** or **Next 365 days**.

The forecast needs at least seven measured days; the **Cost and capacity** policy can require more. Until then the chart shows only the measurements, with the line **The forecast starts once Atlas has 7 measured days. Atlas records one measurement per day.** (the number is the one the policy sets).

### Indexer disks

The **Indexer disks** table lists each Indexer's own figures: **Indexer**, **Stored**, **Disk size**, **Free**, **Growth per day** and **Days until full**, soonest first.

- **Growth per day** is fitted to that Indexer's own daily stored bytes. It reads **Not growing** when the line is flat or falling.
- **Days until full** divides the free disk from the Indexer's last heartbeat by its growth. Instead of a number it reads **Disk size not reported**, **Not growing** or **Not known**, and **More than 10 years** beyond 3,650 days.

## Read the storage breakdown

The breakdown has three tabs. Before a price is set it is titled **Storage breakdown** and shows bytes only; with a price it is **Storage and cost breakdown** and adds cost columns.

| Tab | Columns | With a price, also |
| --- | --- | --- |
| **By Index** | **Index**, **Stored**, **Share**, **Growth per day**, **Indexers**, **Retention** | **Period to date**, **Projected**, **Monthly run rate** |
| **By source** | **Source**, **Index**, **Basis**, **Share of Index**, **Allocated** | **Monthly run rate** |
| **By data realm** | **Data realm**, **Stored**, **Indexers**, **Reported** | **Monthly run rate** |

**By source** is an estimate: Atlas does not meter bytes per source. Each Index's measured bytes are split by its active sources' declared records per second (**Declared volume**), or evenly when any of them declared none (**Even split**). **Growth per day** is forecast for the 20 largest Indexes; the others read **Outside the 20 largest**.

## Set the storage price

Without a price, the **Cost** section shows **Set a storage price to see cost**.

1. Select **Set storage price** in the page header (or **Change storage price** once a price exists).
2. In the **Storage price** sheet, enter the **Price per GiB-month** (for example `0.023`, up to six decimal places) and choose the **Currency**. **What it comes to** shows what each Index costs for a month at that price.
3. Select **Save price**.

The price reprices attribution, forecasts and budgets. The measurements themselves do not change. **How these figures are computed**, at the end of the page, lists the method and assumptions behind each figure.

## Read cost

With a price set, the **Cost** section shows four figures for the chosen month:

| Figure | What it shows |
| --- | --- |
| **Period to date** | Accrued storage cost this month, with the number of days measured. |
| **Projected for the period** | The cost the month is projected to reach. |
| **Monthly run rate** | The cost of one month at the current stored size, with the price per GiB-month. |
| **Monthly cost in 90 days** | The monthly cost at the forecast's stored size at the end of the horizon. The number follows the horizon you chose. |

Choose a **Month** in the page header (the current month or one of the previous eleven) to read the breakdown and cost for that month.

## Create a budget

A budget is a monthly storage budget for the whole realm or for one Index. Budgets are evaluated once a storage price is set.

1. Under **Budgets**, select **New budget**.
2. Enter a **Name** (at most 120 characters, unique).
3. Enter the **Amount a month** in the price currency, for example `250.00`.
4. Enter **Alert at (% of the amount)**: up to eight percentages from 1 to 200, separated by commas. The default is `50, 80, 100`.
5. Under **Covers**, choose **Every Atlas Index** or **One Index** and select the **Index**.
6. Keep **Notify when an alert is reached or the month is projected to exceed the budget** on to receive notifications.
7. Select **Create budget**.

Atlas evaluates budgets from daily snapshots. Each threshold is recorded once per month when accrued cost reaches it. When the projected cost for the month reaches the budget before accrued cost does, Atlas also records a forecast crossing.

The **Cost budgets** table shows **Budget**, **Covers**, **Monthly amount**, **Alerts at**, **Notifications** and **State**, and with a price **Used** and **Projected**. **State** is **Within budget**, **At risk**, **Over budget**, **No measurements yet**, **Needs a storage price** or **Disabled**.

## Review or change a budget

1. Select a budget row. Its sheet shows the state, amount and projection beside the name, **This month** (spent so far and projected, against the amount), **Alerts** (each alert as an amount, **Notifications**, **Last changed**) and **Alert history**, which lists every alert with when it was raised, the accrued and projected cost, the budget and its notification.
2. Select **Edit budget** to change it. Clear **Evaluate this budget** to keep a budget without evaluating it.
3. To remove a budget, select **Delete budget** in **More actions** and confirm. The budget and its alert history are removed; storage cost and usage measurements are kept.

## Permissions

| Action | Permission |
| --- | --- |
| View capacity, cost, forecast, breakdown, budgets | `usage:read` |
| Set the storage price; create, edit, delete a budget | `usage:manage` (the Console shows **Requires usage:manage.** otherwise) |

## Troubleshooting

| Code or message | Cause | What to do |
| --- | --- | --- |
| `COST_BUDGET_NAME_TAKEN` | A budget with this name exists. | Choose another name. |
| `COST_BUDGET_CHANGED` | Someone changed the budget after you opened it. | Reload it and repeat the edit. |
| `thresholds must hold one to eight percentages between 1 and 200` | Too many thresholds, or a value out of range. | Enter one to eight values from 1 to 200. |
| `currency must be a three-letter ISO 4217 code such as USD` | The currency is not a valid code. | Enter a code such as `USD` or `EUR`. |
| `Atlas Index '<name>' does not exist in this realm` | The budget names an unknown Index. | Choose an existing Index. |
| `choose the current month or a past month` | The request asked for a future month. | Choose this month or an earlier one. |
| **Not forecast yet** | Fewer measured days than the forecast needs. | Wait for more daily snapshots. |
| **No Indexer storage reported** | No Indexer has reported the data it stores. | Check that the Indexers are online. See [Manage Indexers](indexers.md). |
| **No Atlas Indexes** | No Index has reported stored bytes. | Route data to an Index and wait for an Indexer report. |

## Next steps

- [Manage Indexers](indexers.md)
- [Manage Indexes](indexes.md)
- [Change Atlas Settings](settings.md)
