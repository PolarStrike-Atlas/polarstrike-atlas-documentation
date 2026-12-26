---
description: "Read stored data, daily growth, the month-end projection and how long each Indexer's disk lasts, then add a storage price for cost and set monthly budgets."
tags: [Cost, Capacity, Budgets, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Track cost and capacity

**Cost & Capacity** turns the data the Indexers report into a capacity picture: how much is stored, how fast it grows, where it will be at month end and how long each Indexer's disk lasts. Capacity needs no setup. Cost figures and budgets appear once you set a storage price, the price of one GiB stored for one month.

| You want to | Read |
| --- | --- |
| See how much is stored and how fast it grows | [Read capacity](#read-capacity) |
| See how long each Indexer's disk lasts | [Check the Indexer disks](#check-the-indexer-disks) |
| See what each Index or source stores and costs | [Read the breakdown](#read-the-breakdown) |
| Turn stored data into cost | [Set the storage price](#set-the-storage-price) |
| Be warned before storage costs too much | [Create a budget](#create-a-budget) |

## Before you begin

- Your role holds `usage:read` to look, and `usage:manage` to set the price and manage budgets. See [Who can do what](#who-can-do-what).
- At least one Indexer reports the data it stores. See [Manage Indexers](indexers.md).
- When forecasts publish and whether budgets notify follow the **Cost and capacity** section of [Atlas Settings](settings.md).

## Read capacity

Open **Cost & Capacity** under **Data Management**. The **Capacity** tab opens first.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-cost-capacity-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-cost-capacity.webp" alt="The Capacity tab of Cost and Capacity: the Month list, How figures are computed, Change storage price, the stored size, growth, month-end projection, disk runway and cost figures, and the stored data chart with its forecast horizon"></picture><figcaption><p>Cost & Capacity shows what the Indexers store, how fast it grows, how long the disks last and what it costs.</p></figcaption></figure>

1. **Month**: the month the cost figures and the breakdown cover, this month or one of the eleven before it.
2. **How figures are computed**: what each figure is measured from and what it assumes.
3. **Change storage price**: set the price of one GiB-month. It reads **Set storage price** until a price exists. See [Set the storage price](#set-the-storage-price).
4. **Next 90 days**: the forecast horizon of the chart: 30, 90, 180 or 365 days.

The first row of figures is about storage and the second about cost. The cost figures appear once a price is set.

| Figure | What it shows |
| --- | --- |
| **Stored now** | The stored size of every Atlas Index, replica copies included. Below it, the number of Indexes, or how many Indexers have not reported recently. |
| **Growth per day** | The slope of a straight line fitted to the daily measurements. **Not forecast yet** until there are enough measured days. |
| **Projected at month end** | The size the forecast expects on the last day of the month, with the days left. |
| **Until the first disk is full** | The shortest days until full of any Indexer, and which Indexer fills first. |
| **Period to date** | The storage cost so far this month, with the days measured. |
| **Projected for the period** | The cost the month is projected to reach. |
| **Monthly run rate** | One month at the size stored now, with the price per GiB-month. |
| **Monthly cost in 90 days** | One month at the size the forecast expects at the end of the horizon. |

**Stored data per day** shows the **Measured** values, then the **Forecast** past today with its **95% interval**. The forecast needs at least seven measured days, and the **Cost and capacity** settings can ask for more. Until then the chart says **The forecast starts once Atlas has 7 measured days. Atlas records one measurement per day.**

## Check the Indexer disks

Select the **Indexer disks** tab. It lists each Indexer's own **On disk**, **Usable room**, **Disk used**, **Left**, **Growth per day** and **Days until full**, soonest first.

- **Usable room** is the size of the disk with the data less the reserve that the Indexer keeps free. **Disk used** is the used part of it, also by other programs, and **Left** is the rest. At 100% the Indexer takes no new logs. See [When the disk of an Indexer fills up](/docs/platform/infrastructure/manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up).
- **Growth per day** is fitted to that Indexer's own daily stored size. It reads **Not growing** when the line is flat or falling.
- **Days until full** divides the room left in the Indexer's last report by its growth. It reads **Disk not reported** or **Not growing** when it cannot be worked out, and **More than 10 years** beyond 3,650 days.

## Read the breakdown

| Tab | What it shows | With a price, also |
| --- | --- | --- |
| **By Index** | Each Index with its **Stored** size, **Share**, **Growth per day**, **Indexers** and **Retention** | **Period to date**, **Projected**, **Monthly run rate** |
| **By source** | Each source with its **Index**, **Estimated from**, **Share of Index** and **Allocated** size | **Monthly run rate** |
| **By tenant** | Each tenant with its **Stored** size, **Indexers** and when it was **Reported** | **Monthly run rate** |

**By source** is an estimate: Atlas does not measure each source's bytes. An Index's measured size is split by the records per second its active sources declare (**Declared volume**), or evenly when any of them declared none (**Even split**). Data no active source routes to an Index is **Unattributed**.

**Growth per day** is forecast for the 20 largest Indexes. The others read **Outside the 20 largest**.

## Set the storage price

1. Select **Set storage price**, or **Change storage price** once a price exists.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-cost-price-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-cost-price.webp" alt="The Storage price sheet: the price per GiB-month, the currency, what everything stored and one TiB cost for a month, the cost of each Index and the Save price button"></picture><figcaption><p>The storage price turns stored data into cost. Measurements never change with it.</p></figcaption></figure>

1. **Price per GiB-month**: what one GiB costs to store for one month, replica copies included, for example `0.023`. Up to six decimal places.
2. **Currency**: a three-letter code such as **USD**.
3. **What it comes to**: what everything stored, one TiB and each Index cost for a month at this price.

Select **Save price** to apply it to the cost figures, forecasts and budgets.

## Create a budget

A budget is a monthly amount for the storage cost of the whole tenant or of one Index. Budgets are evaluated once a price is set.

Select the **Budgets** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-cost-budgets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-cost-budgets.webp" alt="The Budgets tab of Cost and Capacity: the New budget button and three monthly budgets with what they cover, their amount, alert thresholds, what is used and projected, notifications and state"></picture><figcaption><p>A budget warns its owners when storage cost approaches a monthly amount.</p></figcaption></figure>

1. **New budget**: create a budget.
2. **State**: **Within budget**, **At risk**, **Over budget**, **No measurements yet**, **Needs a storage price** or **Disabled**.

Select a budget's name to open it.

To create one:

1. Select **New budget**.
2. Enter a **Name**, at most 120 characters and unique, and the amount a month in the price currency, for example `250.00`.
3. Under **Covers**, choose **Every Atlas Index**, or **One Index** and the **Index**.
4. Enter **Alert at (% of the amount)**: one to eight percentages from 1 to 200, separated by commas. It starts at `50, 80, 100`.
5. Keep **Notify when an alert is reached or the month is projected to exceed the budget** on to be notified.
6. Select **Create budget**.

Atlas compares each budget with the daily measurements. Each threshold is recorded once a month, when the cost so far reaches it. When the projected cost reaches the amount first, Atlas records that too.

Open a budget to see **This month** (**Spent so far** and **Projected at month end**), its **Alerts** and the **Alert history**. Select **Edit budget** to change it, or clear **Evaluate this budget** to keep it without evaluating it. **Delete budget** under **More actions** removes the budget and its alert history; the measurements stay.

## Who can do what

| Action | Permission |
| --- | --- |
| See capacity, cost, the forecast, the breakdown and budgets | `usage:read` |
| Set the storage price; create, edit or delete a budget | `usage:manage` |

Without `usage:manage`, those buttons are greyed out with **Requires usage:manage.** See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Not forecast yet** | There are fewer measured days than the forecast needs. | Wait. Atlas records one measurement a day. |
| **Set a storage price to see cost** | No price is set. | [Set the storage price](#set-the-storage-price). |
| **No Indexer storage reported** | No Indexer has reported what it stores. | Check that the Indexers are online. See [Manage Indexers](indexers.md). |
| **No Atlas Indexes** | No Index has reported stored data yet. | Route data to an Index and wait for an Indexer report. |
| **1 Indexer has not reported recently** under **Stored now** | An Indexer's last report is old, so its data is missing from today's figures. | Check that Indexer on **Indexers**. |
| **Use a three-letter currency code such as USD.** | The currency is not a valid code. | Enter a code such as `USD` or `EUR`. |
| **Enter an amount such as 0.023.** | The price is not a number. | Enter the price with a dot and up to six decimal places. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Manage Indexers](indexers.md)
- [Manage Indexes](indexes.md)
- [Change Atlas Settings](settings.md)
