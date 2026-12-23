---
description: "Create and manage Data Views: named sets of Indexes that Discover, dashboards and Detection Rules search together, each with its time field."
tags: [Data Views, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Manage Data Views

A Data View is a named set of Indexes to search together, and the time field their events are read by. People choose a Data View in Discover, dashboards and Detection Rules instead of listing Indexes each time. A Data View reads data; it stores none.

| You want to | Read |
| --- | --- |
| Find a Data View | [Find a Data View](#find-a-data-view) |
| See what a Data View searches | [Open a Data View](#open-a-data-view) |
| Create a Data View | [Create a Data View](#create-a-data-view) |
| Change a Data View a pack installed | [Data Views a pack manages](#data-views-a-pack-manages) |
| Delete a Data View | [Delete a Data View](#delete-a-data-view) |

## Find a Data View

Open **Data Views** under **Data Management**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-data-views-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-data-views.webp" alt="The Data Views page: a search box, the Type filter, the Create data view button and the Data Views with their tags, Index patterns, fields, matched Indexes and last change"></picture><figcaption><p>Data Views lists every search scope people choose in Discover, dashboards and Detection Rules.</p></figcaption></figure>

1. **Search data views**: type part of a name, an Index pattern or a time field.
2. **Type**: show only **Custom** Data Views, which people created, or only **Managed** ones, which a pack installed.
3. **Create data view**: add a Data View. See [Create a Data View](#create-a-data-view).
4. **Managed**: a pack installed this Data View and keeps it up to date. Hover the tag to see which pack and version.

**Fields** reads **Read live from matched Indexes**: the fields are read from the Indexes when you open the Data View or search it. **Matched Indexes** counts the Indexes its patterns match now. Select a row to open the Data View.

Security Platform Essentials, which every realm has, installs these Data Views. Packs add their own, for example **Windows** from the Windows pack.

| Data View | Index patterns | Time field |
| --- | --- | --- |
| Platform Logs | `internal` | `@timestamp` |
| Metrics | `metrics` | `@timestamp` |
| Audit | `audit` | `@timestamp` |
| Everything | `*` | `@timestamp` |

The searches people ran are in **Audit**, with the `data_stream` `polarstrike.indexer.access`.

A realm from an earlier release may still hold the retired Indexes `main`, `security`, `access` or `alerts`. An upgrade removes their Data Views. Search what they hold through **Everything** until you delete them. See [Retired Indexes](indexes.md#retired-indexes).

## Open a Data View

Select a Data View to open its sheet.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-data-view-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-data-view-sheet.webp" alt="The sheet of the Everything Data View: the section list, its Index patterns, the Indexes it matches, its time field, the pack that manages it, More actions and the Open in Discover button"></picture><figcaption><p>Open a Data View to see which Indexes it searches and who manages it.</p></figcaption></figure>

1. **Overview**, **Fields** and **Matched Indexes**: the sections of the Data View.
2. **Index patterns**: the Index names and patterns it searches. `*` matches every Index.
3. **Matched Indexes**: the Indexes the patterns match now. **Time field** follows.
4. **Managed by**: the pack that installed the Data View, for a managed one.
5. **More actions**: **Edit**, **Duplicate**, **Read fields from the Index** and **Delete**. A managed Data View offers only **Duplicate** and **Read fields from the Index**.
6. **Open in Discover**: search this Data View in Discover.

| Section | What it shows |
| --- | --- |
| **Overview** | **What it searches** (patterns, matched Indexes, time field) and **About** (**Managed by**, **Created**, **Changed**). |
| **Fields** | Every field read from the matched Indexes, with its **Type**, and whether it is **Searchable** and **Aggregatable**. Select **Read fields from the Index** under **More actions** after new fields arrive. |
| **Matched Indexes** | Each matched Index with its **Status**, **Reported event copies**, **Reported size** and **Last reported event**. Replica copies are counted. |

When some Indexers do not answer, **Fields** says that the catalog is incomplete, for example **1,204 visible \| some Indexers did not answer, so the catalog is incomplete**.

{% code title="Windows Data View | successful sign-ins per logon type and host" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4624"
| stats count by logon_type_id, device.hostname
```
{% endcode %}

See the [StrikeQL reference](/docs/strikeql/README.md) for the query language.

## Create a Data View

1. On **Data Views**, select **Create data view**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-data-view-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-data-view-create.webp" alt="The Create data view sheet with the name Windows hosts, a description, one pattern chosen in Indexes and patterns and the windows Index it matches, the Default time field and the Create data view button"></picture><figcaption><p>A Data View names the Indexes to search together and the time field to read them by.</p></figcaption></figure>

1. **Name**: what people choose it by, 1 to 120 characters, unique in the realm.
2. **Description**: optional, what it is for.
3. **Indexes and patterns**: choose Indexes from the list, or type a pattern such as `win*`. A pattern uses letters, numbers, `.`, `_`, `-` and `*`.
4. **Default time field**: the field events are read by, `@timestamp` to start with. The list offers the fields of the Indexes you chose.
5. **Create data view**: create it.

To start from an existing Data View, select **Duplicate** on it and change the copy.

## Data Views a pack manages

A Data View a pack installed changes only through that pack. It has no **Edit** or **Delete**, and uninstalling the pack removes it. To change one, select **Duplicate** and change the copy, or change the pack's settings. See [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md).

A built-in Data View from an older realm can show **This data view is read-only until the Security Platform Essentials pack manages it.** Security Platform Essentials takes it over shortly after the Control Plane starts.

## Delete a Data View

1. Select **Delete** under **More actions** in the Data View sheet. To delete several, select their rows and select **Delete** in the bar that appears.
2. Confirm. Managed Data Views in a selection are skipped.

A Data View that a Detection Rule uses cannot be deleted. Move those rules to another Data View first. Saved searches and dashboards that use it stop working.

## Who can do what

| Action | Permission |
| --- | --- |
| See Data Views and their fields | `data_views:read` |
| Create, edit, duplicate, read fields again, delete | `data_views:manage` |
| Choose Indexes from the list when you create one | `indexes:read` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No fields discovered yet** | None of the matched Indexes has reported a field for these patterns. | Check that a source sends to them. See [Configure sources](../data-ingest/sources.md). Then select **Read fields from the Index**. |
| **No matching Indexes** | No Index matches the patterns now. | Edit the patterns, or create the Index. |
| **This data view is read-only until the Security Platform Essentials pack manages it.** | A built-in Data View from an older realm is waiting for Security Platform Essentials. | Duplicate it to change a copy. |
| **You have read-only access to data views.** | Your role cannot change Data Views. | Ask an administrator for `data_views:manage`. |
| The delete is refused because a Detection Rule uses it | A Detection Rule reads this Data View. | Move the rule to another Data View first. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Search events in Discover](../analytics/discover.md)
- [Manage Indexes](indexes.md)
- [Create a Detection Rule](../security/detection-rules.md)
- [Use dashboards](../analytics/dashboards.md)
