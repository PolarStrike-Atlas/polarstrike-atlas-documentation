---
description: "Open one stored record in the Document details sheet, share its link, trace which source, Node, pipeline and Indexers produced and hold it, see the alerts that cite it, and add it to a case."
tags: [Discover, Lineage, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Open a record and trace its lineage

The **Document details** sheet shows one stored record from an Index. It opens over Discover, from a result row or from a record link, and has several views: the record's fields, its JSON, where it came from, the detections that cite it, the records around it and a question to Forecast. A Backing Index is the internal storage of an Index on one Indexer.

Lineage reports only what the stored record and its receipt prove. When a fact is unknown or hidden from you, the sheet says so instead of inferring it from current configuration.

## Before you begin

- Your role grants `discover:read`. See [Search events in Discover](discover.md).
- To open the **Lineage** and **Detections** views, or a record from a link, your role also grants `events:read`. See [Permissions reference](../reference/permissions.md).
- Some lineage names need their own read permission, listed in [Permissions](#permissions). Without it the sheet reads, for example, **Hidden: you need collector_sources:read to see this**.

## Open a record

{% tabs %}
{% tab title="From a search" %}
1. Run a search in Discover.
2. Select a row. **Document details** opens over the results.
{% endtab %}
{% tab title="From a link" %}
Open a record link from a case, an alert, a hunt or a copied link. Its address has the form:

```text
/atlas/discover?record=<record id>&index=<index>&at=<record time>
```

Discover searches the record's Index from 15 minutes before to 15 minutes after the record time and opens the record's **Document details** sheet, even when the record is not among the results. A link with `&tab=lineage` or `&tab=detections` opens that view. Older event page links (`/atlas/discover/events/<record id>`) redirect to Discover with the record.
{% endtab %}
{% endtabs %}

A record is located by its record identity, its Index and its primary time. Pipeline output rows are derived, not stored, so they have no lineage and no record link.

The sheet shows the record **Time**, its **Index** and its number of **Fields**. The view buttons stay at the top while you scroll.

| View | What it shows |
| --- | --- |
| **Table** | Every field with its value. Each value has **Add to search** and **Exclude from search**, and each field **Add to search: documents with this field**, **Exclude from search: documents with this field**, **Add as column** and **Copy field name**. Each action writes StrikeQL into the query and runs the search. |
| **JSON** | The record as your read policy returns it, read-only. |
| **Lineage** | Where the record came from and how it was stored. See [Read the lineage](#read-the-lineage). Needs `events:read`. |
| **Detections** | The alerts that cite the record, and the actions that start from it. See [Act on one record](#act-on-one-record). Needs `events:read`. |
| **Surrounding events** | The records stored on the same Index just before and after this one, with the search filter removed. Choose **Events per side** (5, 10 or 25) and **Time each side** (**1 minute**, **15 minutes**, **1 hour** or **24 hours**). Open a row to read that record in the same sheet; **Back to the first record** returns. Offered for record links, and for searches over Indexes or **All PolarStrike Data** that carry no inherited scope or alert sources. |
| **Ask Forecast** | The values in the record, detected indicators and entities first. Ask Forecast about one, or type a question. Shown only when Forecast is licensed in your realm. |

The sheet footer has **Close** and a **More actions** menu with **Copy link to this record**, **Copy record ID** and **Copy JSON**.

## Read the lineage

<figure><picture><source srcset="../.gitbook/assets/atlas-event-lineage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-event-lineage.png" alt="The Lineage view of a Windows Security logon record in the Document details sheet, showing the source, collector Node, Windows pack pipeline, windows Index and the Indexers holding it"></picture><figcaption><p>The lineage of one record from the Windows pack.</p></figcaption></figure>

The **Lineage** view names everything in words first. Identities and digests wait under **Audit details**.

| Section | What it shows |
| --- | --- |
| Provenance flow | Five steps: **Source**, **Node**, **Pipeline**, **Index** and **Indexers**. The **Source** is the Atlas source by name, or the Node Policy input that collected the record (for example **PowerShell channel**, with its pack). The **Node** is the Node by name, with its **Node Policy** and **Atlas role**. The **Pipeline** is the pack that ships it, for example **Windows 1.9.1**, with the pipeline name, version and outcome, or **No pipeline bound**. The **Index** shows its status, and **Indexers** the Indexers that hold it now. Each name opens its page. |
| **Details** | What the record says about how it was collected and stored, for example **Producer type**, **Dataset**, **Sourcetype**, **Source version**, **Pipeline selected by**, **Stored at**, **Received by the Indexer** and **Raw bytes preserved**. Only values the record carries are shown. |
| **What this record does not prove** | Each missing provenance fact once, for example an Atlas source that no longer exists or a catalog hidden from you. When nothing is missing it reads **The record carries every provenance coordinate that applies to it.** |
| **Indexers holding this Index** | The current Backing Index placement: each **Indexer**, its **Status**, **Records held** and **Last record**. It does not show which holder answered this read. |
| **Retention** | The Index rules that apply now: **Index retention** in days, **Legal holds** and **Read-only Index**. |
| **Audit details** | Collapsed. Every identity and digest the record carries, each with a copy button: **Record ID**, **Event reference**, **Node ID**, **Node Policy ID**, **Collection input**, pipeline, parser and schema version IDs, **Definition digest**, **Index ID**, **Evidence ID**, **Item ID**, **Batch ID**, **Payload SHA-256**, **Raw SHA-256** and the receipt and producer contracts. |

When some Indexers holding the Index did not answer, the view reads **Some Indexers holding this Index did not answer, so this read may be incomplete.**

| Name shown | Meaning |
| --- | --- |
| **Not written by a Node** | A producer other than a Node wrote the record. |
| **Not in the Node inventory** | The Node that wrote the record no longer exists. |
| **Pack no longer installed** | The pack that shipped the pipeline is not installed now. |
| **No Indexer is assigned to this Index now.** | No Indexer holds the Index now. |
| **Legal holds** shows a count | The Index data cannot be deleted while a hold is active. See [Manage Indexes](../data-management/indexes.md). |
| **Read-only Index** is **Yes: new writes are refused** | The Index refuses new writes. |

## Act on one record

The **Detections** view lists the **Alerts citing this record**: alerts whose captured matching records include it, with their status. It shows the 50 most recent. Each alert opens its page.

Above the list, two actions start from the record:

- **Create Detection Rule** opens the rule editor seeded from the record's event code or action and its Index. It is offered when the record carries a verified event reference. Saving records a draft rule tied to the record (**Detection Rule draft recorded.**). See [Create a Detection Rule](../security/detection-rules.md).
- **Add to case** attaches the record to a case by its identity.

To add the record to a case:

1. Select **Add to case**.
2. In **Add to**, choose **An open case** or **New case from this record**. You see only the destinations your role allows.
3. For an open case, choose it in **Case**. For a new case, keep or change the **New case title** and choose the **Priority**.
4. Enter **Why it belongs**.
5. Select **Add record**, or **Create case and add record**. The confirmation names the case number and offers **View case**.

A record opened from a link adds the same way as one opened from a search. To add several records of a search at once, use **Add to case** in the search actions menu. See [Act on search results](discover-actions.md) and [Collect and review case evidence](../security/case-evidence.md).

For a delayed Google Workspace record, the view also shows **Delayed Workspace activity** with **Review detection backfill**, to rerun a Workspace Detection Rule over the record's request window.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Document details**, the **Table**, **JSON** and **Surrounding events** views | `discover:read` |
| Open the **Lineage** and **Detections** views, open a record link | `events:read` |
| See the Atlas source in the lineage | `collector_sources:read` |
| See the Index status, holders and retention | `indexes:read` |
| See the Node name | `nodes:read` |
| See a pipeline name from the pipeline catalog | `pipelines:read` |
| See the pack that ships a pipeline | `packs:read` |
| **Create Detection Rule** | `discover:read`, `detection_rules:read` and `detection_rules:manage` |
| **Add to case** | `discover:read`, `cases:read`, and `cases:update` for an open case or `cases:create` for a new case |
| **Review detection backfill** | `detection_rules:read` and `detection_rules:run` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **This record link is incomplete.** | The link lacks the record identity, the Index or the time. | Open the record again from where you found it. |
| **You cannot open records by link** | Opening a record from a link needs `events:read`. | Search for the record in Discover, or ask for `events:read`. |
| `CONFLICT` with **Not every Indexer holding this Index answered** | The record may be on an Indexer that is unavailable. | Retry when every holder is online. See [Manage Indexers](../data-management/indexers.md). |
| `NOT_FOUND` | Every holder answered and none holds the record, or retention removed it. | Check the Index retention. See [Manage Indexes](../data-management/indexes.md). |
| `VALIDATION_001` with **index must be one literal Index name** | The link names an Index pattern or an invalid name. | Open the record from Discover again. |
| **The Control Plane returned a different record than the one requested. Reload the page.** | The answer did not match the requested record. | Reload the page. |
| **This event is already attached to the case.** | The case already holds this record. | Open the case to read it. |
| **Reopen the case before attaching more evidence.** | The case is closed. | Reopen the case, or choose another open case. |
| **The record changed or its original Index is unavailable. Open it again in Discover.** | The record no longer matches its link, or its Index cannot be read now. | Open the record again from a Discover search. |

## Next steps

- [Search events in Discover](discover.md)
- [Collect and review case evidence](../security/case-evidence.md)
- [Configure sources](../data-ingest/sources.md)
- [Manage Indexes](../data-management/indexes.md)
