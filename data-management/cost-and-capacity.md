---
description: "Read storage cost by Index, source and data realm, forecast storage growth, and set monthly budgets that notify you before they are exceeded."
tags: [Cost, Capacity, Budgets, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Track cost and capacity

**Cost & Capacity** turns the stored bytes that Indexers report into a storage cost, a growth forecast and monthly budgets. Cost is computed from one price you set: the price of one GiB stored for one month.

Open **Cost & Capacity** under **Data Management** (`/atlas/cost`).

## Before you begin

- `usage:read` to view cost, forecasts and budgets; `usage:manage` to set the storage price and to create, edit or delete budgets. See [Permissions](../reference/permissions.md).
- At least one Indexer reporting storage observations. See [Indexers](indexers.md).
- Indexes with data. See [Manage Indexes](indexes.md).
- Budget notifications follow the cost governance policy in [Atlas Settings](settings.md).

## Set the storage price

Without a price the page shows **No storage price set** and reports bytes only.

1. Select **Set storage price** (or **Change storage price** once a price exists).
2. In the **Storage price** sheet, enter the **Currency** as a three-letter ISO 4217 code (for example `USD`) and the **Price per GiB-month** (for example `0.023`, up to six decimal places).
3. Select **Save price**.

The section **How these figures are computed** explains the method behind each figure.

The price reprices attribution, forecasts and budgets. The measurements themselves do not change.

## Read the forecast

The chart **Stored bytes per day | measured and projected** shows **Measured** daily values, the **Projected** line and its **95% interval**. The projection is a least-squares line through daily measurements.

Choose the **Horizon**: **30 days**, **90 days**, **180 days** or **365 days**. The figures beside the chart show **Growth per day**, **Stored in** the horizon, **Monthly cost then** and **Days measured**.

A forecast needs at least seven days of measurements. With fewer, the page shows **Not enough history to forecast**.

<figure><picture><source srcset="../.gitbook/assets/atlas-cost-forecast-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-cost-forecast.png" alt="The stored bytes chart with measured values, the projection and its 95% interval"></picture><figcaption><p>Measured and projected stored bytes over a 90-day horizon.</p></figcaption></figure>

## Read cost attribution

| Tab | What it attributes |
| --- | --- |
| **By Index** | Storage cost of each Atlas Index, for example `windows`, `syslog` and `main`. |
| **By source (estimated)** | Estimated cost of each active source whose active version names a destination Index. |
| **By data realm** | Stored bytes per data realm, as Indexers report them. |

Indexers report stored bytes including replica copies.

## Create a budget

A budget is a monthly storage budget for the whole realm or for one Index.

1. Under **Budgets**, select **New budget**.
2. Enter a **Name** (at most 120 characters, unique).
3. Enter the **Monthly amount** in the price currency, for example `250.00`.
4. Under **Covers**, choose **Every Atlas Index** or **One Index** and select the **Index**.
5. Enter the **Thresholds (%)**: one to eight percentages from 1 to 200. The default is `50, 80, 100`.
6. Keep **Notify when a threshold is reached or the month is projected to exceed the budget** on to receive notifications.
7. Save.

Atlas evaluates budgets from daily snapshots. Each threshold is recorded once per month when accrued cost reaches it. When the projected cost for the month reaches the budget before accrued cost does, Atlas also records a forecast crossing. **Threshold history** lists every crossing.

The **Cost budgets** table shows each budget's **Period**, **Accrued**, **Monthly amount**, **Thresholds**, **Notifications** and **Last changed**. Clear **Evaluate this budget** in the budget form to keep a budget without evaluating it.

Choose a **Month** (the current month or a past one) at the top of the page to see **Stored now**, **Period to date**, **Projected for the period** and **Monthly run rate** for that month.

To remove a budget, select **Delete**. The budget and its alert history are removed; cost and usage measurements are kept.

## Permissions

| Action | Permission |
| --- | --- |
| View cost, forecast, attribution, budgets | `usage:read` |
| Set the storage price; create, edit, delete a budget | `usage:manage` (the Console shows **Requires usage:manage.** otherwise) |

## Troubleshooting

| Code or message | Cause | What to do |
| --- | --- | --- |
| `COST_BUDGET_NAME_TAKEN` | A budget with this name exists. | Choose another name. |
| `COST_BUDGET_CHANGED` | Someone changed the budget after you opened it. | Reload it and repeat the edit. |
| `thresholds must hold one to eight percentages between 1 and 200` | Too many thresholds, or a value out of range. | Enter one to eight values from 1 to 200. |
| `currency must be a three-letter ISO 4217 code such as USD` | The currency is not a valid code. | Enter a code such as `USD` or `EUR`. |
| `Atlas Index '<name>' does not exist in this realm` | The budget names an unknown Index. | Choose an existing Index. |
| `choose the current month or a past month` | Evaluation asked for a future month. | Choose this month or an earlier one. |
| **Not enough history to forecast** | Fewer than seven days of measurements. | Wait for more daily snapshots. |
| **No Atlas Indexes** | No Index has reported stored bytes. | Route data to an Index and wait for an Indexer report. |

## Next steps

- [Set the storage policy](storage-policy.md)
- [Manage Indexes](indexes.md)
- [Atlas Settings](settings.md)
