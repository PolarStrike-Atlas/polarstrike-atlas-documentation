---
description: "Create a Data View that groups Indexes by pattern and sets the default time field Discover, dashboards and Detection Rules search with."
tags: [Data Views, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Manage Data Views

A Data View is a named search scope: one or more Index names or patterns plus a default time field. Discover, saved searches, dashboards and Detection Rules select a Data View instead of listing Indexes each time. A Data View reads data; it does not store any.

Open **Data Views** under **Data Management** (`/atlas/data/data-views`).

## Before you begin

- `data_views:read` to list and inspect Data Views; `data_views:manage` to create, edit, duplicate, refresh or delete them. See [Permissions](../reference/permissions.md).
- At least one Index with data. See [Manage Indexes](indexes.md).
- To pick Indexes from a list in the form, `indexes:read`.

## Data Views that ship with Atlas

**Atlas Essentials**, installed in every realm, creates seven Data Views. Packs add their own.

| Data View | Index patterns | Time field | Installed by |
| --- | --- | --- | --- |
| Main | `main` | `@timestamp` | Atlas Essentials |
| Internal Telemetry | `internal` | `@timestamp` | Atlas Essentials |
| Metrics | `metrics` | `@timestamp` | Atlas Essentials |
| Audit | `audit` | `@timestamp` | Atlas Essentials |
| Alerts | `alerts` | `@timestamp` | Atlas Essentials |
| Security | `security` | `@timestamp` | Atlas Essentials |
| Everything | `*` | `@timestamp` | Atlas Essentials |
| Windows | `windows` (the pack's **Destination index**) | `@timestamp` | Windows pack (`windows-security-ingest`) |

The **Tags** column shows **Managed** for a Data View a pack manages; a Data View you created has no tag. Hover **Managed** to see which pack and version manage it.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-views-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-views.png" alt="The Data Views table with the Atlas Essentials views and the Windows view marked Managed"></picture><figcaption><p>Data Views installed by Atlas Essentials and the Windows pack.</p></figcaption></figure>

## Read the Data Views table

The table lists **Name**, **Tags**, **Index patterns**, **Fields**, **Matched Indexes** and **Last updated**. **Fields** reads **Read live from matched Indexes**: the field catalog is read from the Indexes when the details or Discover open.

- Search with **Search data views** and filter by **Type**: **Custom** or **Managed**.
- Each row is a link to the Data View's details (`?view=<id>`), so a new tab or a shared link opens the same Data View.
- Select rows to use **Read fields from the Indexes** or **Delete** in the bulk bar. Pack-managed Data Views in a selection are skipped.
- The pager shows **Rows per page** (10, 25, 50 or 100), the range shown, **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**.

## Create a Data View

1. Select **Create data view**.
2. Under **Data view identity**, enter the **Name** (1 to 120 characters, unique in the realm) and an optional **Description**.
3. Under **Search scope**, add **Indexes and patterns**: choose Indexes from the list or type a pattern such as `windows` or `*`.
4. Choose the **Default time field**. It starts at `@timestamp`; the list offers the fields of the Indexes you chose. If the field list is unavailable, select **Retry fields**.
5. Select **Create data view**.

To start from an existing view, select **Duplicate** on it and change the copy. This is also how you customize a Managed Data View.

## Inspect a Data View

Select a Data View to open its details in a wide sheet. The footer has **Close**, the primary action **Open in Discover**, and **More actions** with **Edit**, **Duplicate**, **Read fields from the Index** and **Delete**. A pack-managed Data View offers only **Duplicate** and **Read fields from the Index** there.

| Section | Shows |
| --- | --- |
| **Overview** | **Time field**, **Index patterns**, **Fields**, **Matched Indexes**, **Created** and **Updated**. |
| **Fields** | Every field read live from the matched Indexes, with **Type**, **Searchable** and **Aggregatable**, and a search box. Select **Read fields from the Index** after new data arrives with new fields. |
| **Matched Indexes** | Each Index the patterns match, with **Status**, **Reported event copies**, **Reported size** and **Last reported event**. Select an Index to open it in Discover. |

When some Indexers do not answer, **Fields** reads, for example, **1,204 visible | some Indexers did not answer, so the catalog is incomplete**. Storage figures include replica copies; they are not unique search result counts.

{% code title="Search the Windows Data View in Discover" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count by logon_type_id, device.hostname
```
{% endcode %}

See the [StrikeQL reference](/docs/strikeql/README.md) for the query language.

## Delete a Data View

1. Select **Delete** in the sheet's **More actions**, or select several rows and select **Delete** in the bulk bar.
2. Confirm. Saved searches and Detection Rules using this Data View may stop working.

A Data View that a Detection Rule references cannot be deleted. Change those rules to another Data View first.

## Pack-managed Data Views

A Data View a pack installed changes only through that pack: it has no **Edit** or **Delete**, and removing the pack removes it. An edit through the API is refused with `PACK_MANAGED_ASSET`. Duplicate it to own a copy. A Data View that Atlas Essentials has not yet adopted (from an older realm) is read-only until the pack adopts it, which normally happens on the first pass after the Control Plane starts.

## Permissions

| Action | Permission |
| --- | --- |
| List and inspect | `data_views:read` |
| Create, edit, duplicate, refresh fields, delete | `data_views:manage` |
| Choose Indexes from a list | `indexes:read` |

## Troubleshooting

| Message or code | Cause | What to do |
| --- | --- | --- |
| `data view name must be between 1 and 120 characters` | The name is empty or too long. | Shorten the name. |
| `data view must include at least one index pattern` | No Index or pattern was added. | Add at least one. |
| `invalid data view index pattern` | A pattern is empty, longer than 128 characters, or contains other characters. | Use letters, numbers, `.`, `_`, `-` and `*`. |
| `invalid default time field` | The time field is empty or invalid. | Choose a time field from the list. |
| `update the detection rules that reference this data view before deleting it` | A Detection Rule uses the Data View. | Point the rule at another Data View. |
| **This data view is read-only until the Atlas Essentials pack manages it.** | An older built-in view awaits adoption. | Duplicate it to customize a copy. |
| `PACK_MANAGED_ASSET` | A pack manages the Data View. | Duplicate it, or remove the pack. |
| **No fields discovered yet** | None of the matched Indexes has reported a field for these patterns. | Check the source in [Configure sources](../data-ingest/sources.md), then select **Read fields from the Index**. |

## Next steps

- [Search events in Discover](../analytics/discover.md)
- [Manage Indexes](indexes.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Use dashboards](../analytics/dashboards.md)
