---
description: "Find and open Atlas dashboards, narrow every panel with the query and time range, work with one panel, set your default, share a dashboard, restore an earlier version and copy a pack dashboard to change it."
tags: [Dashboards, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Use dashboards

A dashboard is a page of panels over your data: charts, tables, figures and text. Every panel runs with the permissions of the person reading it, so two people can see different numbers on the same dashboard. Packs bring ready-made dashboards, and you can build your own.

| You want to | Read |
| --- | --- |
| Find a dashboard | [Find a dashboard](#find-a-dashboard) |
| Read one and narrow its panels | [Read a dashboard](#read-a-dashboard) |
| Download, inspect or explore one panel | [Work with one panel](#work-with-one-panel) |
| Open a dashboard first every time | [Set your default dashboard](#set-your-default-dashboard) |
| Let others open or change it | [Share a dashboard](#share-a-dashboard) |
| Go back to an earlier version | [Restore an earlier version](#restore-an-earlier-version) |
| Change a pack dashboard | [Copy a dashboard](#copy-a-dashboard) |
| Build your own | [Build a dashboard](build-a-dashboard.md) |

## Find a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboards-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboards-list.webp" alt="The Dashboards page with the search box, the Tags filter, Import JSON, Create dashboard, a dashboard row and Table options"></picture><figcaption><p>Dashboards</p></figcaption></figure>

Open **Analytics**, then **Dashboards**.

1. **Search dashboards** finds a dashboard by its title or description.
2. **Tags** shows only dashboards with the tags you tick.
3. **Import JSON** adds a dashboard from an export. See [Build a dashboard](build-a-dashboard.md#import-a-dashboard).
4. **Create dashboard** starts a new one. See [Build a dashboard](build-a-dashboard.md).
5. Select a row to open the dashboard.
6. **Table options** chooses the columns and saves the layout as a view.

Some tags come from the dashboard itself. Point at one to read what it means.

| Tag | Means |
| --- | --- |
| **Managed** | A pack keeps the dashboard. It changes only with its pack. To change it, copy it. |
| **Global default** | Everyone in the tenant opens it first, unless they chose their own default. |
| **Real Time** | It opens in Real Time: the time range follows the current moment and the panels refresh on their own. |
| **Your default** | It opens first for you. Only you see this tag. |

**Security Platform Essentials**, in every tenant, brings **Security Platform Essentials | Platform Health** and **Security Platform Essentials | Platform Administration**. **Atlas Essentials** adds **Atlas Essentials | Data Ingestion** and **Atlas Essentials | Detection Operations**. Each pack you install adds its own, such as **Windows | Authentication**. See [Install a pack](../data-ingest/packs.md).

## Read a dashboard

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboard.webp" alt="The Platform Activity dashboard with Copy link, Favorite, Full screen, Export, More actions, the StrikeQL query box, the time range, Real Time and the panels"></picture><figcaption><p>A dashboard</p></figcaption></figure>

1. **Copy link** copies the address of the dashboard.
2. **Favorite** keeps it among your favorites.
3. **Full screen** shows only the panels.
4. **Export** downloads the dashboard as a **PDF** report, or as **JSON** to import elsewhere.
5. **More actions**: **Set as my default** (or **Remove as my default**), **Set as global default**, **Duplicate**, **Version history** and, for your own dashboards, **Share with people** and **Delete dashboard**.
6. **The query box** narrows every panel with a StrikeQL filter, as in Discover.
7. **Time range** sets the period of every panel.
8. **Real Time** refreshes every panel over a rolling window, such as **Last 15 minutes**.

Select a value in a chart, then **Filter this dashboard**, to add it to the query and run every panel again. When the dashboard has controls, they sit above the panels: pick values or move a slider to narrow every panel.

## Work with one panel

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboard-panel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboard-panel.webp" alt="A panel's More actions menu open with Maximize, Explore in Discover, Inspect, Download CSV, Download PNG and Save to library"></picture><figcaption><p>A panel's actions</p></figcaption></figure>

Open the panel's **More actions**.

1. **Maximize** shows the panel alone at full size. Press Escape to return.
2. **Explore in Discover** opens Discover with the panel's query, source and time range. The dashboard's filter comes along as **Inherited dashboard scope**. See [Search events in Discover](discover.md).
3. **Inspect** shows the query, the time range and the values the panel returned.
4. **Download CSV** downloads the panel's data.
5. **Download PNG** downloads a chart as an image.
6. **Save to library** keeps the panel as a visualization any dashboard can add.

## Set your default dashboard

Open **More actions** on a dashboard and select **Set as my default**. It then opens first when you open Atlas, and shows **Personal default** next to its title. Select **Remove as my default** to go back to the tenant's default.

**Set as global default** makes it the tenant's default for everyone who has not chosen their own. It shows only to the dashboard's owner and tenant administrators, and the dashboard must be shared with the whole tenant first.

## Share a dashboard

Open **More actions** on a dashboard you own and select **Share with people**.

1. **Visibility.** **Only me**, **Specific users and groups** or **Everyone in the tenant**.
2. **Add people or groups.** Choose **Users** or **Groups**, search by name and add them.
3. Give each one **Can view** or **Can edit**.
4. Select **Save sharing**.

Sharing never widens what people can read: each person's panels run with their own permissions. A pack dashboard is shared by its pack and has no **Share with people**.

## Restore an earlier version

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-dashboard-versions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-dashboard-versions.webp" alt="The Version history of a pack dashboard with its one version, the Saved filter and the note that its pack changes it"></picture><figcaption><p>Version history</p></figcaption></figure>

Open **More actions**, then select **Version history**.

1. **The versions**, newest first, with the change note, the number of panels and when each was saved. Select one to see what it saved: the **Title**, when it was **Saved**, its **Change note** and its **Default time**. It says **This is the current version.** or **The definitions are identical.** when that is so.
2. **Saved** shows only the versions saved in a period.

On a dashboard you can change, select **Restore this version**. Restoring saves a new version equal to the one you chose, and earlier versions stay. Save or reset your own changes first. A pack dashboard keeps its versions readable, but only its pack changes it.

## Copy a dashboard

Open **More actions** and select **Duplicate**. Atlas copies the dashboard into one you own, named after it with **(copy)** at the end, and opens it. Copy a pack dashboard to change it: your copy no longer follows the pack.

## Delete a dashboard

Open **More actions** on a dashboard you own and select **Delete dashboard**, then confirm. Deleting removes every version and cannot be undone. The tenant default, a pack dashboard and a dashboard that a report schedule uses cannot be deleted.

## Who can do what

| To | You need |
| --- | --- |
| Open dashboards and **Version history** | `dashboards:read` |
| See the data in the panels | `discover:read` |
| **Set as my default**, **Favorite** | `dashboards:read` |
| Create, change, share, copy, restore and delete | `dashboards:manage` |
| **Save to library** | `visualizations:manage` |

## If something goes wrong

Point at an unavailable action to read why.

| You see | Why | What to do |
| --- | --- | --- |
| A pack keeps the dashboard and only the pack changes it | It is a pack dashboard. | Select **Duplicate** and change your copy. |
| **You cannot edit this dashboard.** | It is shared with you for viewing, or your role cannot change dashboards. | Ask the owner for **Can edit**, or ask for `dashboards:manage`. |
| **Delete dashboard** is unavailable | Only the owner can delete it, or a report schedule uses it. | Ask the owner, or remove the report schedule first. See [Generate and schedule reports](scheduled-reports.md). |
| A panel says its query took too long | The panel reads more than the time allowed. | Narrow the time range, then retry. |
| **No current result is available** | The panel has not finished, or it failed. | Wait for it to finish, or read the panel's message. |

## Next steps

- [Build a dashboard](build-a-dashboard.md)
- [Generate and schedule reports](scheduled-reports.md)
- [Search events in Discover](discover.md)
- [Write queries for dashboards and reports](/docs/strikeql/guides/dashboards-and-reports.md)
