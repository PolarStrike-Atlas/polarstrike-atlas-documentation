---
description: "Create a Data View that groups Indexes by pattern and sets the default time field Discover, dashboards and Detection Rules search with."
tags: [Data Views, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage Data Views

A Data View is a named search scope: one or more Index names or patterns plus a default time field. Discover, saved searches, dashboards and Detection Rules select a Data View instead of listing Indexes each time. A Data View reads data; it does not store any.

Open **Data Views** under **Data Management** (`/atlas/data/data-views`).

## Before you begin

- `data_views:read` to list and inspect Data Views; `data_views:manage` to create, edit, duplicate or delete them. See [Permissions](../reference/permissions.md).
- At least one Index with data. See [Manage Indexes](indexes.md).
- To pick Indexes from a list in the form, `indexes:read`.

## Data Views that ship with Atlas

**Atlas Essentials**, installed in every realm, creates six Data Views. Packs add their own.

| Data View | Index patterns | Time field | Installed by |
| --- | --- | --- | --- |
| Main | `main` | `@timestamp` | Atlas Essentials |
| Internal Telemetry | `internal` | `@timestamp` | Atlas Essentials |
| Metrics | `metrics` | `@timestamp` | Atlas Essentials |
| Audit | `audit` | `@timestamp` | Atlas Essentials |
| Alerts | `alerts` | `@timestamp` | Atlas Essentials |
| Everything | `*` | `@timestamp` | Atlas Essentials |
| Windows | `windows` (the pack's **Destination index**) | `@timestamp` | Windows pack (`windows-security-ingest`) |
| Security | `security` | `@timestamp` | Frontier, when it is part of the installation: gateway, engine and policy decisions |

The **Type** column shows **Managed** for a Data View a pack manages and **Custom** for one you created. Hover **Managed** to see which pack and version manage it.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-views-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-views.png" alt="The Data Views table with the Atlas Essentials views and the Windows view marked Managed"></picture><figcaption><p>Data Views installed by Atlas Essentials and the Windows pack.</p></figcaption></figure>

## Create a Data View

1. Select **Create data view**.
2. Under **Data view identity**, enter the **Name** (1 to 120 characters, unique in the realm) and an optional **Description**.
3. Under **Search scope**, add **Indexes and patterns**: choose Indexes from the list or type a pattern such as `windows` or `*`.
4. Choose the **Default time field**, normally `@timestamp`.
5. Save.

To start from an existing view, select **Duplicate** on it and change the copy. This is also how you customize a Managed Data View.

## Inspect a Data View

Select a Data View to open its details.

| Tab | Shows |
| --- | --- |
| **Overview** | **Index patterns**, **Time field**, **Description**, **Created** and **Updated**. |
| **Fields** | Every field discovered in the matched Indexes, with a search box. Select **Refresh fields** to discover new fields after a new source starts sending. |
| **Matched indexes** | Each Index the patterns match, with reported storage. Select an Index to open it in Discover. |

Storage figures include replica copies; they are not unique search result counts.

Select **Open in Discover** to search with the Data View selected.

{% code title="Search the Windows Data View in Discover" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count by logon_type_id, device.hostname
```
{% endcode %}

See the [StrikeQL reference](/docs/strikeql/README.md) for the query language.

## Delete a Data View

1. Select **Delete** on the Data View, or select several rows and select **Delete data views**.
2. Confirm. Saved searches and Detection Rules using this Data View may stop working.

A Data View that a Detection Rule references cannot be deleted. Change those rules to another Data View first.

## Pack-managed Data Views

A Data View a pack installed changes only through that pack. An edit or delete is refused with `PACK_MANAGED_ASSET`. Duplicate it to own a copy, or change the pack with **Configure** on the **Packs** page. A Data View that Atlas Essentials has not yet adopted (from an older realm) is read-only until the pack adopts it.

## Permissions

| Action | Permission |
| --- | --- |
| List, inspect, refresh fields | `data_views:read` |
| Create, edit, duplicate, delete | `data_views:manage` |
| Choose Indexes from a list | `indexes:read` |

## Troubleshooting

| Message or code | Cause | What to do |
| --- | --- | --- |
| `data view name must be between 1 and 120 characters` | The name is empty or too long. | Shorten the name. |
| `data view must include at least one index pattern` | No Index or pattern was added. | Add at least one. |
| `invalid data view index pattern` | A pattern is empty, longer than 128 characters, or contains other characters. | Use letters, numbers, `.`, `_`, `-` and `*`. |
| `invalid default time field` | The time field is empty or invalid. | Choose a time field from the list. |
| `update the detection rules that reference this data view before deleting it` | A Detection Rule uses the Data View. | Point the rule at another Data View. |
| `this data view is read-only until the Atlas Essentials pack manages it` | An older built-in view awaits adoption. | Duplicate it to customize a copy. |
| `PACK_MANAGED_ASSET` | A pack manages the Data View. | Duplicate it, or reconfigure the pack. |
| **No fields discovered yet** | No data has arrived in the matched Indexes, or fields were not refreshed. | Check the source in [Configure sources](../data-ingest/sources.md), then select **Refresh fields**. |

## Next steps

- [Search in Discover](../analytics/discover.md)
- [Manage Indexes](indexes.md)
- [Detection Rules](../security/detection-rules.md)
- [Dashboards](../analytics/dashboards.md)
