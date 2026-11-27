---
description: "Open the lineage of one stored record to see which source, Node, pipeline version and Indexer produced and hold it, its admission receipt and the retention rules that apply now."
tags: [Discover, Lineage, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Trace an event's lineage

The **Event lineage** page explains where one stored record came from and where it is kept. It shows the source and Node that produced the record, the input and pipeline version that processed it, the Index and the Indexers that hold its Backing Index, the Indexer admission receipt and the retention rules that apply now. A Backing Index is the internal storage of an Index on one Indexer.

Lineage reports only what the stored record and its receipt prove. When a fact is unknown or hidden from you, the page says so instead of inferring it from current configuration.

## Before you begin

- Your role grants `events:read`. See [Permissions reference](../reference/permissions.md).
- To see the source and Index sections, your role also grants `collector_sources:read` and `indexes:read`. Without them those values read **Hidden: you need collector_sources:read to see this** or **Hidden: you need indexes:read to see this**. See [Configure sources](../data-ingest/sources.md) and [Manage Indexes](../data-management/indexes.md).
- You have a record to trace, from a Discover search, a case evidence item or a hunt pin. See [Search events in Discover](discover.md).

## Open the lineage of a record

{% tabs %}
{% tab title="From Discover" %}
1. Run a filter search in Discover.
2. Select a row to open **Document details**.
3. Select **Lineage**.
{% endtab %}
{% tab title="From a case or hunt" %}
Open the evidence item in the case, or the pinned record in the hunt, and follow its event link. See [Collect and review case evidence](../security/case-evidence.md) and [Run a hunt](../security/hunts.md).
{% endtab %}
{% endtabs %}

A record is located by its record identity, its Index and its primary time. Pipeline output rows are derived, not stored, so they have no lineage. The breadcrumb reads **Analytics** > **Discover** > **Event** with the first eight characters of the record ID.

The header shows the record ID, the Index and the record time. **Copy record ID** copies the full identity. The badge **Partial read: some holders did not answer** means at least one Indexer holding the Index did not respond while the page was read.

## Read the Lineage tab

| Section | What it proves |
| --- | --- |
| **Provenance gaps** | What this record does not prove, one line per gap, for example an Atlas source that no longer exists or a receipt without an evidence ID. |
| **Source** | The producer the Indexer authenticated for the write: **Producer type**, **Producer**, **Node** and **Node role** (for example `collector`), and the **Atlas source** it names with its **Source type** and **Source lifecycle**. The source name opens the source page. |
| **Input** | The **Input kind**, **Source version**, **Collection instance**, **Runtime**, **Declared destination Index**, **Dataset** and **Sourcetype** that produced the record. |
| **Pipeline version** | The pipeline the Indexer applied before storing the record: **Outcome**, **Configured**, **Selected by**, **Pipeline**, **Parser version**, **Schema version**, **Rollout** and the definition digests. **No pipeline evidence** means the Indexer did not record a pipeline version. |
| **Index and Backing Index** | The **Index**, its **Index status** and **Index ID**, and the **Backing Index holders** table: each **Indexer**, its **Status**, **Records held** and **Last record**. |
| **Receipt** | The Indexer admission receipt: **Evidence ID**, **Item ID**, **Batch ID**, **Received**, **Stored version**, **Raw bytes preserved**, **Payload SHA-256**, **Raw SHA-256**, the receipt and producer contracts, and **Derived from** for a record derived from another. **No receipt** means the record carries no evidence envelope or your read policy hides it. |
| **Retention** | The Index rules that apply now: **Stored at**, **Index retention** in days, **Legal holds** and **Read-only Index**. |

<figure><picture><source srcset="../.gitbook/assets/atlas-event-lineage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-event-lineage.png" alt="Event lineage of a Windows Security logon record showing the collector Node, the Windows pipeline version, the windows Index and its Backing Index holders"></picture><figcaption><p>The lineage of one record from the Windows pack.</p></figcaption></figure>

| Empty state | Meaning |
| --- | --- |
| **Backing Index placement hidden** | You lack `indexes:read`. |
| **No Backing Index placement** | No Indexer holds the Index now, or the Index is not in the Atlas catalog. |
| **Legal holds** shows a count | The Index data cannot be deleted while a hold is active. See [Manage Indexes](../data-management/indexes.md). |
| **Read-only Index** is **Yes** | The Index refuses new writes. |

## Read the Record tab

**Stored record** shows the record as your current read policy returns it, as JSON with its `metadata`, `fields` and `evidence`. Select **Copy** to copy it. Fields your read policy hides are absent.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Event lineage** | `events:read` |
| See the **Source** section values | `collector_sources:read` |
| See the Index status, Index ID, holders and retention | `indexes:read` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **This event link is incomplete** | The link lacks the record identity, the Index or the time. | Open the record again from a Discover row, a case evidence item or a hunt pin. Select **Open Discover**. |
| `CONFLICT` with **Not every Indexer holding this Index answered** | The record may be on an Indexer that is unavailable. | Retry when every holder is online. See [Manage Indexers](../data-management/indexers.md). |
| `NOT_FOUND` | Every holder answered and none holds the record, or retention removed it. | Check the Index retention. See [Manage Indexes](../data-management/indexes.md). |
| `VALIDATION_001` with **index must be one literal Index name** | The link names an Index pattern or an invalid name. | Open the record from Discover again. |
| **The Control Plane returned a different record than the one requested. Reload the page.** | The answer did not match the requested record. | Reload the page. |

## Next steps

- [Search events in Discover](discover.md)
- [Configure sources](../data-ingest/sources.md)
- [Build ingest pipelines](../data-ingest/pipelines.md)
- [Manage Indexes](../data-management/indexes.md)
