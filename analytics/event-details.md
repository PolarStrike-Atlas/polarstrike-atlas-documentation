---
description: "Open one stored record, read its fields, trace the source, Node, pipeline and Indexers behind it, see the alerts that cite it, read the records around it and add it to a case."
tags: [Discover, Lineage, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Open a record and trace its lineage

**Document details** shows one stored record. It opens over Discover when you select a result row or follow a link to a record. Besides the fields, it shows where the record came from, which alerts cite it and the records stored around it.

| You want to | Read |
| --- | --- |
| Read a record's fields | [Open a record](#open-a-record) |
| Know what a record of PolarStrike means | [Read what the record means](#read-what-the-record-means) |
| See where it came from | [Read the lineage](#read-the-lineage) |
| See the alerts that cite it | [See the alerts that cite it](#see-the-alerts-that-cite-it) |
| Read what happened just before and after | [Read the surrounding events](#read-the-surrounding-events) |
| Keep it as evidence | [Add the record to a case](#add-the-record-to-a-case) |

## Open a record

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-record-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-record.webp" alt="The Document details sheet of one record with its time, Index and field count, the view switcher and the Table view of its fields"></picture><figcaption><p>Document details</p></figcaption></figure>

Run a search in Discover, then select a row.

1. **Time**, **Index** and **Fields**: when the record happened, where it is stored and how many fields it has.
2. **The views**: **Table**, **JSON**, **Lineage**, **Detections**, **Surrounding events** and, when Forecast is licensed, **Ask Forecast**.
3. **A field and its value.** Point at an icon to read it: **Copy field name**, **Add to search: documents with this field**, **Exclude from search: documents with this field**, **Add as column**, then **Copy value**, **Add to search** and **Exclude from search** for the value. The bar shows how common the value is, and **Rare** marks an unusual one.
4. **More actions**: **Copy link to this record**, **Copy record ID** and **Copy JSON**.

**JSON** shows the record exactly as you may read it. Each search button writes StrikeQL into the query and runs the search again.

A copied link opens Discover over the record's Index around the record time, with the record open, even when it is not among the results. Only stored records have a link: the rows of a pipeline are computed, not stored.

## Read what the record means

Records that PolarStrike writes about itself carry a code in `event.code`, such as `NODE-2004`. For these records **Table** starts with the meaning, and the original fields follow below it.

| Row | What it says |
| --- | --- |
| **What happened** | The event in one sentence. A change that did not go through ends with **failed** or **refused**. |
| **What it means** | What that is for your platform. For a change that did not go through, **What was tried** stands here. |
| **Usual cause** | Why it normally happens. |
| **Why it failed** | The reason of a failed action, in words. |
| **What to do** | The next step. |

This works for the Control Plane, Nodes, Indexers, Atlas, Frontier, Keystone, Polaris and Forecast. [Records of the platform](/docs/platform/reference/platform-records.md) lists every code.

## Read the lineage

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-record-lineage-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-record-lineage.webp" alt="The Lineage view of a Windows record with the Source, Node, Pipeline, Index and Indexers steps, then Details and What cannot be shown"></picture><figcaption><p>The lineage of a record</p></figcaption></figure>

Select **Lineage**. It shows what the record itself says, and nothing is guessed from the configuration of today.

1. **The path of the record**: **Source**, **Node**, **Pipeline**, **Index** and **Indexers**. Each name opens its page. The Node shows its **Node Policy** and its **Atlas role**, and the pipeline shows its name, its version and **Read** or **Partly read**.
2. **Details.** What the record says about how it was collected and stored, such as its dataset and when it **Arrived** at an Indexer. When a step of the parser could not read its part, **Step that could not read it** and **Why** stand here too.
3. **What cannot be shown.** Shows only when something is missing, such as a source that no longer exists or a name you may not read.

Further down, **Indexers holding this Index** lists each Indexer that holds the Index now, its status, the records it took and its last record. A record counts only at the Indexer that took it, not at one that keeps a copy. **Retention** shows **Index retention**, **Legal holds** and **Read-only Index**: the rules that apply to the record now.

| Name shown | Means |
| --- | --- |
| **Not written by a Node** | Something other than a Node wrote the record. |
| **Not in the Node inventory** | The Node that wrote the record no longer exists. |
| **Stored as it came** | No pipeline shaped the record. |
| **No longer in Atlas** | The pipeline that shaped it was deleted. |
| **No Indexer is assigned to hold this Index now.** | No Indexer holds the Index at the moment. |

A name you may not read shows as hidden, with the permission it needs. See [Who can do what](#who-can-do-what).

## See the alerts that cite it

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-record-detections-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-record-detections.webp" alt="The Detections view with Create Detection Rule, Add to case and the Alerts citing this record list"></picture><figcaption><p>Detections</p></figcaption></figure>

Select **Detections**.

1. **Create Detection Rule** opens a new rule built from the record's event and Index.
2. **Add to case** keeps this record in a case. See [Add the record to a case](#add-the-record-to-a-case).
3. **Alerts citing this record.** The alerts whose matching records include this one, with their status and the case each is worked in, the newest first. Select one to open it. **Show older alerts** adds the ones before them.

When no alert cites the record, the view reads **No captured alert evidence cites this record**.

## Read the surrounding events

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-record-surrounding-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-record-surrounding.webp" alt="The Surrounding events view with Events per side, Time each side and the records before and after the selected event"></picture><figcaption><p>Surrounding events</p></figcaption></figure>

Select **Surrounding events**. It lists the records stored in the same Index just before and after this one, without the search filter.

1. **Events per side.** 5, 10 or 25.
2. **Time each side.** How far before and after to look.
3. **The records around it.** **Selected event** marks the record you opened. Select another row to read it in the same sheet, then **Back to the first record** to return.

**Surrounding events** shows when you searched one Index or **Everything**, without an inherited filter, or opened the record from a link.

## Add the record to a case

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-record-case-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-record-case.webp" alt="The Add to case sheet of one record with Add to, the case, Why it belongs and Add record"></picture><figcaption><p>Add one record to a case</p></figcaption></figure>

On **Detections**, select **Add to case**.

1. **Add to.** **An open case**, or **New case from this record**.
2. **Case.** The open case. For a new case, the **New case title** and **Priority** show here instead.
3. **Why it belongs.** What the record shows.
4. **Add record** adds it. For a new case, the button reads **Create case with this record**.

The confirmation names the case and offers **View case**. To add many records of a search at once, use **Add to case** in **Search actions**. See [Act on search results](discover-actions.md#keep-records-as-case-evidence) and [Collect and review case evidence](../security/case-evidence.md).

## Who can do what

| To | You need |
| --- | --- |
| Open a record, **Table**, **JSON**, **Surrounding events** | `discover:read` |
| **Lineage**, **Detections**, open a record from a link | `events:read` |
| See the source in the lineage | `collector_sources:read` |
| See the Node name | `nodes:read` |
| See the pipeline and its pack | `pipelines:read` and `packs:read` |
| See the Index holders and retention | `indexes:read` |
| **Create Detection Rule** | `detection_rules:read` and `detection_rules:manage` |
| **Add to case** | `cases:read`, and `cases:update` for an open case or `cases:create` for a new one |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This record link is incomplete.** | The link lacks part of what finds the record. | Open the record again from where you found it. |
| **You cannot open records by link** | Opening a record from a link needs `events:read`. | Search for the record in Discover, or ask for `events:read`. |
| **This event is already attached to the case.** | The case already holds this record. | Open the case to read it. |
| **Reopen the case before attaching more evidence.** | The case is closed. | Reopen the case, or choose another one. |
| **The record changed or its original Index is unavailable. Open it again in Discover.** | The record no longer matches its link, or its Index cannot be read now. | Search for it again in Discover. |

## Next steps

- [Search events in Discover](discover.md)
- [Collect and review case evidence](../security/case-evidence.md)
- [Manage Indexes](../data-management/indexes.md)
- [Configure sources](../data-ingest/sources.md)
