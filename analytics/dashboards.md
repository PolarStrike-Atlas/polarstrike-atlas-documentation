---
description: "Find, open and read Atlas dashboards, set your default, stream panels in Real Time, share a dashboard, restore an earlier version and duplicate a pack dashboard."
tags: [Dashboards, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Use dashboards

A dashboard is a saved view of panels over your data. Each panel is a visualization, a StrikeQL pipeline result, a library visualization or Markdown text. A dashboard also stores a default time range, a query, filters and controls that narrow every panel. Panels always run with each viewer's own data permissions, so two people can see different numbers on the same dashboard.

Packs ship dashboards. Atlas Essentials, which every realm receives, ships eight, and makes **Security Overview** the realm default when the realm has none.

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `dashboards:read` to open dashboards, and `dashboards:manage` to change, share, duplicate or delete them. See [Permissions reference](../reference/permissions.md).
- The panels read Indexes that hold data, for example the Index `windows` of the Windows pack. See [Install a pack](../data-ingest/packs.md).

## Find a dashboard

1. Open **Analytics**, then **Dashboards**.
2. Type in **Search dashboards**, or filter by **Tags**.
3. Select a row to open the dashboard.

The list shows **Title**, **Description**, **Tags**, **Panels** and **Last updated**. Four tags are derived from the dashboard and listed before its own tags:

| Tag | Meaning |
| --- | --- |
| **Managed** | A pack manages the dashboard. Hover the tag to read the pack and its version. It changes only when the pack is installed, upgraded, rolled back or removed. |
| **Global default** | Everyone in the realm opens it first, unless they set their own default. |
| **Real Time** | It opens in Real Time: the time range follows the current moment and the panels refresh on their own. |
| **Your default** | It opens first for you. Only you see this tag. |

<figure><picture><source srcset="../.gitbook/assets/atlas-dashboards-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-dashboards-list.png" alt="The Dashboards list with Atlas Essentials and Windows pack dashboards tagged Managed, and Security Overview tagged Global default"></picture><figcaption><p>The Dashboards list after the Windows pack is installed.</p></figcaption></figure>

### Dashboards that packs ship

| Pack | Dashboards |
| --- | --- |
| Atlas Essentials 1.0.1 | **Security Overview**, **Detections & Alerts**, **Real-Time Operations** (tagged **Real Time**), **Telemetry & Ingest**, **Indexer & Storage**, **Infrastructure & Nodes**, **Platform Activity**, **System Health** |
| Windows 1.7.2 | **Windows \| Overview**, **Windows \| Authentication**, **Windows \| Accounts & Privilege Changes**, **Windows \| Process & Endpoint Activity**, **Windows \| Persistence**, **Windows \| Microsoft Defender**, **Windows \| System Health**, **Windows \| Applications**, **Windows \| Remote Access & Network Controls** |
| Linux SSH authentication 1.4.1 | **Linux SSH \| Overview**, **Linux SSH \| Authentication**, **Linux SSH \| Brute Force and Scanning**, **Linux SSH \| Sessions and Access** |

Each installed pack lists its dashboards on its page. See [Install a pack](../data-ingest/packs.md).

## Open your default dashboard

The route `/console/atlas/dashboards/default` opens, in this order: your own default, the realm's global default, the first pack dashboard, the first dashboard, or the list when there are none.

- To make a dashboard your default, select **Set as my default** in the list row or in the dashboard's **More actions** menu.
- To make it the realm default, select **Set as global default**. Only the dashboard's owner or a realm administrator (`super_admin`, `realm_owner` or `iam_admin`) can, and the dashboard must be shared with the whole realm first.

Select the star (**Favorite**) to keep a dashboard in your favorites.

## Read a dashboard

The header shows the breadcrumb, the dashboard badges (**Your default**, **Global default**, the pack badge for a managed dashboard), and these actions: **Copy link**, **Favorite**, **Full screen**, **Edit** and **More actions**.

Below the title, the toolbar holds the query bar and the time range control. They work as in Discover: change the query or the time range and every panel reruns. See [Search events in Discover](discover.md).

- Select a value in a chart to filter by it: the value is written into the query bar as a StrikeQL clause, the same text Discover writes, and every panel reruns. To exclude the value or remove the filter, edit the query. Filters saved with the dashboard are part of its query when it opens.
- Controls, when the dashboard has them, sit above the panels. Pick values in an options list or move a range slider to narrow every panel. A time slider narrows the time range.
- Select **Real Time** to refresh every panel over the selected rolling window. It needs a relative range such as **Last 15 minutes**. **Real-Time Operations** opens in Real Time.

{% code title="Panel query on Windows | Authentication: failed logons" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id IN (4625, 4771))
```
{% endcode %}

### Act on one panel

Open the panel's **More actions** menu:

| Action | What it does |
| --- | --- |
| **Maximize** | Opens the panel alone at full size. |
| **Explore in Discover** | Opens Discover with the panel's query, source and time range. The dashboard filter arrives as **Inherited dashboard scope**. |
| **Inspect** | Shows the query and data the panel shows: **Records**, **Buckets** or **Columns**, **Took**, and the response. |
| **Download CSV** | Downloads the panel data. |
| **Download PNG** | Downloads a chart panel as an image. |
| **Save to library** | Saves the panel as a library visualization that other dashboards can add. Needs `visualizations:manage`. |

## Share a dashboard

1. Open **More actions** and select **Share with people**, or **Share** in the list row.
2. Choose the **Visibility**: **Everyone in the realm**, **Specific users and groups** or **Only me**.
3. For specific people, use **Add people or groups**: choose **Users** or **Groups**, **Search** by name and add them.
4. Set each grant to **Can view** or **Can edit**.
5. Select **Save sharing**.

Only the owner can change sharing. The realm default dashboard stays visible to the whole realm. Sharing never widens data access: each viewer's panels run with that viewer's permissions.

## Restore an earlier version

Every save records an immutable version.

1. Open **More actions** and select **Version history**.
2. Select a version to see its **Title**, **Saved** time, **Change note**, **Default time** and **Definition SHA-256**. The sheet says when the version is the current one, or when its definition is identical to the current one.
3. Select **Restore this version**, then **Restore version**.

A restore saves a new version with the old definition. The current StrikeQL compiler checks the panel queries again, and no version is deleted. Save or reset unsaved changes before you restore.

## Duplicate a dashboard

Select **Duplicate** in the list row or in **More actions**. Atlas copies the saved definition into a dashboard you own, named `<name> (copy)`, linked to no pack, and opens it ready to edit. Duplicate a pack dashboard to customize it.

## Delete a dashboard

Select **Delete** in the list row, or **Delete dashboard** in **More actions** and type the dashboard name to confirm. Only the owner can delete a dashboard. The realm default, a pack dashboard and a dashboard that report schedules render cannot be deleted.

{% hint style="warning" %}
Deleting a dashboard deletes all its versions. It cannot be undone.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| Open dashboards and **Version history** | `dashboards:read` |
| Edit, share, duplicate, delete, restore a version, set the global default | `dashboards:manage` |
| **Set as my default**, **Favorite** | `dashboards:read` |
| **Save to library** | `visualizations:manage` |
| Run the panel queries | `discover:read` |

## Troubleshooting

A disabled action shows its reason when you hover it. The codes behind those reasons:

| Code | Meaning | Fix |
| --- | --- | --- |
| `PACK_MANAGED_ASSET` | A pack manages the dashboard, for example **This dashboard is managed by the Windows pack 1.7.2. Only installing, upgrading, rolling back or removing that pack changes it. Duplicate it to customize a copy you own.** | Select **Duplicate** and change the copy. |
| `DASHBOARD_VIEW_ONLY` | The dashboard is shared with you for viewing only. | Ask the owner for **Can edit**. |
| `DASHBOARD_OWNER_REQUIRED` | Only the owner can share or delete the dashboard. | Ask the owner. |
| `DASHBOARD_REFERENCED_BY_REPORTS` | Report schedules render this dashboard. | Remove or move those schedules first. See [Schedule a dashboard report](scheduled-reports.md). |
| `DASHBOARD_NOT_REALM_VISIBLE` | A realm default must be visible to the whole realm. | Share it with **Everyone in the realm**. |
| `DASHBOARD_DEFAULT_RESTRICTED` | Only the owner or a realm administrator can set the realm default. | Ask the owner or an administrator. |
| `DASHBOARD_ALREADY_DEFAULT` | It is already the realm default. | No action needed. |
| `DASHBOARD_NO_EARLIER_VERSION` | The dashboard has one version. | Save a change first. |
| `DASHBOARD_BUILTIN_READ_ONLY` | An older built-in dashboard waits for Atlas Essentials to manage it. | Duplicate it to customize a copy you own. |
| `permission_missing` | Your role lacks `dashboards:manage` or `dashboards:read`. | Ask an administrator. |
| `CONFLICT` with **dashboard changed to version** | Someone saved after you loaded it. | Reload, review the change and save again. |

## Next steps

- [Build a dashboard](build-a-dashboard.md)
- [Schedule a dashboard report](scheduled-reports.md)
- [Search events in Discover](discover.md)
- [Write queries for dashboards and reports](/docs/strikeql/guides/dashboards-and-reports.md)
