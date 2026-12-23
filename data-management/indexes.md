---
description: "Create an Index, set how long it keeps data and where the data moves, place legal holds, redact records, and delete an Index under dual control."
tags: [Indexes, Retention, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Manage Indexes

An Index is where Atlas stores Telemetry. Every record lands in one Index, and every search, Data View and Detection Rule reads from Indexes. Each Index keeps its data for a set number of days and moves it through storage stages on the Indexers that hold it.

| You want to | Read |
| --- | --- |
| Find an Index and see what it holds | [Find an Index](#find-an-index), [Open an Index](#open-an-index) |
| Create an Index | [Create an Index](#create-an-index) |
| Keep data longer or for less time | [Change retention](#change-retention) |
| Stop anything writing to an Index | [Make an Index read-only](#make-an-index-read-only) |
| Keep records for a legal matter or an investigation | [Place a legal hold](#place-a-legal-hold) |
| Remove some records, or a whole Index | [Redact records](#redact-records), [Delete an Index](#delete-an-index) |
| Spread an Index over more Indexers | [Review placement](#review-placement) |

## Find an Index

Open **Indexes** under **Data Management**. Type part of a name or description in **Search indexes**, or use **Type** to show only **User** Indexes, which you or a pack created, or only **System** Indexes. **Create index** adds one; see [Create an Index](#create-an-index).

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexes-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexes.webp" alt="The Indexes page: a search box, the Type filter, the Create index button and the Indexes with their description, retention, storage stages and last change"></picture><figcaption><p>Indexes lists every Index in the realm. Badges mark the system and retired Indexes.</p></figcaption></figure>

1. **Request cryptographic erase**: destroy the realm's Control Plane key and the encryption keys on every Indexer, so that none of its stored data can be read again. A second administrator must approve. See [Delete an Index](#delete-an-index).
2. **Retired**: marks `main` or `security` in a realm that held them before they were retired. See [Retired Indexes](#retired-indexes).
3. **System**: marks a built-in Index. **Read-only** and **Legal hold** badges appear beside a name when either applies.

Select a row to open the Index. **Tiering** shows the storage stages in use, for example `W7 | C30 | F90` for Warm after 7 days, Cold after 30 and Frozen after 90. **None** means data stays in the first stage until it is deleted.

Each row also has **Edit**, **Duplicate**, **Open in Discover** and **Delete**. An action you cannot use is greyed out, and its tooltip says why, for example **Built-in system indexes can't be edited.**

| Badge | Indexes | What you can do with them |
| --- | --- | --- |
| **System** | `internal`, `metrics` and `audit` | Receive what the platform writes about itself. Cannot be edited, deleted or made read-only. You can duplicate them. |
| **Retired** | `main`, `security`, `access` and `alerts`, in a realm that held them | Take no new records and stay read-only. You can search and delete them. |
| None | Indexes you or a pack created, for example `windows` from the Windows pack | Everything on this page |

### System Indexes

| Index | What it holds | Kept for |
| --- | --- | --- |
| `internal` | What the Control Plane, Nodes, Indexers and products report about themselves | 14 days |
| `metrics` | Their measurements | 1 year |
| `audit` | What people did, changed, searched or were refused | 1 year |

What an application finds or decides, alerts and their history included, is kept in no Index. Atlas shows its alerts on the **Alerts** page.

None of them counts toward your license. Every record carries a code. See [Records of the platform](/docs/platform/reference/platform-records.md).

### Retired Indexes

Earlier releases had four more built-in Indexes. `main` and `security` held product data: every product integration now writes to its own pack's Index, and Indexers refuse new records for these two names. `access` held who searched which data, which is now in `audit`, and `alerts` held every change of an alert, which no Index keeps now. In a realm that held them, each one is read-only and Node routes skip it. What it holds stays searchable until you delete the Index. Once it is deleted, you can use the name `access` or `alerts` for an Index of your own.

## Open an Index

Select an Index to open its sheet.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-sheet.webp" alt="The sheet of the main Index: its type, stored size, events and retention, the section list, the storage lifecycle, the stored data the Indexers reported, More actions and the Edit button"></picture><figcaption><p>Open an Index to see how long it keeps data and what the Indexers store.</p></figcaption></figure>

1. **Kept for**: how many days the Index keeps data. Beside it, **Type**, **Stored** and **Events** show what kind of Index it is and what the Indexers store.
2. **Overview**, **Fields**, **Latest events**, **Placement**, **Documents**, **Redact**, **Legal holds** and **History**: the sections of the Index. Select one to open it.
3. **Storage lifecycle**: the stages data passes through as it ages, **Hot**, **Warm**, **Cold** and **Frozen**, and the day it is **Deleted**.
4. **Stored data**: **Event copies**, **Size**, **Indexers** and **Latest event**, as the Indexers last reported them. Replica copies are counted, so this is not a count of unique events.
5. **More actions**: **Delete**, **Duplicate**, **Change retention** and **Open in Discover**.

**Edit** changes the description. The name never changes, and the storage stages change through **Change retention**.

| Section | What it shows |
| --- | --- |
| **Overview** | The storage lifecycle, the stored data, **About** (**Status**, **Created**, **Changed**) and **Writing**, which says whether the Index is read-only. |
| **Fields** | Every field the Index holds, with its **Type** and **Declared type**. |
| **Latest events** | The newest records of the last 30 days. |
| **Placement** | How the Index is spread over Indexers. See [Review placement](#review-placement). |
| **Documents** | **Keyed documents**: read one document by its exact key and change it. A change applies only to the revision you read. |
| **Redact** | Remove records that match a filter. See [Redact records](#redact-records). |
| **Legal holds** | Holds on the Index and where each one applies. See [Place a legal hold](#place-a-legal-hold). |
| **History** | Read-only changes, retention changes and legal holds. |

## Create an Index

1. On **Indexes**, select **Create index**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-create.webp" alt="The Create index sheet with the name proxy_logs, a description, the Warm stage switched on, the Deleted after field, the Keep for presets and the Create index button"></picture><figcaption><p>A new Index needs a name and a storage lifecycle. The name cannot change later.</p></figcaption></figure>

1. **Name**: letters, numbers, `.`, `_` and `-`, starting with a letter or number, at most 255 characters. Nodes, sources and packs write to an Index by its name, so it cannot change later.
2. **Description**: optional, what the Index holds.
3. **Warm**: switch a stage on to move data there after a number of days. **Warm** merges and compresses data, **Cold** moves it to the cold volume and **Frozen** archives it to object storage. A stage applies only on Indexers that have that storage.
4. **Deleted**: after how many days data is removed for good, 30 by default. Atlas keeps at most 3,650 days.
5. **Keep for**: a quick choice of 7, 30, 90, 180 or 365 days.
6. **Create index**: create the Index.

The stages must not go backwards: Warm comes before Cold, Cold before Frozen, and each before the delete day. Once the Index exists, the sheet shows **Send events to it**: set the Index name on a Node input, a source or an integration. Select **Done**, or **Create another** under **More actions**.

{% hint style="info" %}
Packs create the Index they need. Installing the Windows pack creates `windows` unless you choose another Index when you install it. See [Install a pack](../data-ingest/packs.md).
{% endhint %}

## Change retention

1. Open the Index and select **Change retention** in **Storage lifecycle**, or under **More actions**.
2. Change the values. Atlas works out what they do to the stored records as you go.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-retention-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-retention.webp" alt="The Change retention sheet of the main Index with Keep for 365 days chosen, the lifecycle now and after the change, what changes for the stored records and the Apply change button"></picture><figcaption><p>Change retention works out what the new values do to the stored records before you apply them.</p></figcaption></figure>

1. **Deleted**: the new number of days after which data is removed for good. Under each value you changed, the sheet shows the value now, for example **Now 30 days**.
2. **Keep for**: a quick choice of 7, 30, 90, 180 or 365 days.
3. **After the change**: the lifecycle after the change, drawn on one scale with the lifecycle **Now**.
4. **What changes**: what the new values do: **Kept for**, **Removed at the next sweep**, **Newly past retention**, **Stored now**, **Oldest kept**, **In the cutoff day**, **In held days** and **Tenants with their own**. Further down, **Records by day** colours every stored day by what the new values do to it, followed by **Storage stages** and **What depends on it**.
5. **Apply change**: apply exactly the values you reviewed. When records would be removed, first tick **I reviewed what is moved and removed** under **Confirm**. Removed records cannot be restored.

Records under a legal hold are kept past retention.

## Make an Index read-only

A read-only Index stays searchable, but nothing writes to it: sources, HTTP collectors, pack installs and Node routes stop writing.

1. Open the Index. Under **Writing** on **Overview**, select **Make read-only**.
2. Enter the **Reason**. It is kept in the Index's history and the audit trail.
3. Select **Make read-only**.

Select **Make writable** to reverse it. Records refused while the Index was read-only are not recovered. System Indexes cannot be made read-only, and a retired Index cannot be made writable.

## Place a legal hold

A legal hold keeps records past retention and stops deletion, redaction and key erasure until it is released under the same reference.

1. Open the Index, select **Legal holds**, then **Place hold**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-hold-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-hold.webp" alt="The Place a legal hold sheet: Hold covers set to the whole Index, the Authority, the reference MATTER-2026-0142, who authorised it, the reason and the Place hold button"></picture><figcaption><p>A legal hold keeps records past retention until it is released under the same reference.</p></figcaption></figure>

1. **Hold covers**: **The whole Index**, or **A time range of the Index** with **From (UTC)** and **To (UTC)**. A time range can be narrowed to **Sources (optional)** and **Sourcetypes (optional)**; stored hours cannot keep only some records, so every hour the hold touches is kept whole.
2. **Authority**: **Legal matter**, **Regulatory request**, **Internal investigation** or **Atlas case**. For a case, choose the **Case**; the hold then shows on the case.
3. **Authority reference**: the matter, case or request number, for example `MATTER-2026-0142`. You need it again to release the hold.
4. **Authorised by**: who required the hold.
5. **Reason**: kept with the hold and in the audit trail.
6. **Place hold**: place the hold.

The hold applies on every Indexer that stores the Index. Each Indexer reports **Applied**, **Not applied yet**, **Still applied**, **Cleared** or **Not reported**. To end a hold, select **Release** on it, enter its **Authority reference** and a **Reason**, then select **Release hold**.

## Redact records

**Redact** removes the records that match a StrikeQL filter from every Indexer that stores the Index, for good. Write the filter, wait for it to be validated, then select **Redact** and confirm. A filter that matches everything is refused: delete the Index instead. Redaction is refused while the Index has an active legal hold.

## Review placement

**Placement** shows how the Index is spread over Indexers: **Shards** split the Index, and **Copies of each shard** keep each shard on that many Indexers. The table lists each Indexer with the shards it should hold (**Wanted**), what it **Reported**, its **State** and any **Problem**.

To change the spread, select **Change placement**, set **Shards** and **Copies of each shard**, then select **Save placement**. Saving records what you want; the data moves when a reconciliation runs. Select **Preview reconciliation** to read the assignment plan before anything moves. When a shard was held only by a revoked Indexer, the plan asks you to tick **Accept permanent data loss**: that shard restarts empty, and its records can come back only from a backup of the revoked Indexer.

## Delete an Index

1. Select **Delete** on the row, or under **More actions** in the Index sheet. To delete several, select their rows and select **Delete** in the bar that appears.
2. Type the Index name to confirm (or `DELETE` for several), then select **Delete**. Default and system Indexes in a selection are skipped.

When deletion needs a second administrator, the page shows **A deletion is waiting for a second administrator**. Another administrator selects **Review**, then **Approve** and **Approve & delete**, or **Reject**. Approval purges the data on every Indexer and cannot be undone.

{% hint style="warning" %}
Deleting an Index removes it and its routing, and purges its stored events from every Indexer. Detection Rules and Data Views that read it may stop working. An Index with an active legal hold cannot be deleted until every hold is released.
{% endhint %}

**Cryptographic erase**, above the list of Indexes, removes all of the tenant's stored data for good by destroying its keys. Select **Request cryptographic erase**, type `ERASE` and select **Request erase**; a different administrator must approve it with **Approve & erase**. Backups and other copies need separate handling.

## Who can do what

| Action | Permission |
| --- | --- |
| See Indexes, their details, holds and history | `indexes:read` |
| Create, edit, duplicate, change retention, make read-only | `indexes:manage` |
| Place or release a legal hold | `indexes:hold` |
| Redact records | `indexes:redact` |
| Change and reconcile placement | `indexes:placement` |
| Delete an Index, approve a deletion | `indexes:delete`, `indexes:delete:approve` |
| Request and approve a cryptographic erase | `indexes:crypto_erase`, `indexes:crypto_erase:approve` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Use letters, numbers, and . _ - only (start with a letter or number)** | The name has other characters. | Change the name. |
| **Warm ≤ Cold ≤ Frozen, and each must be below the Delete day.** | The stages go backwards, or one is on or after the delete day. | Change the days so each stage comes after the one before it. |
| **Release every legal hold before deleting this index.** | The Index has an active legal hold. | Release the holds first, under the same authority reference. |
| **Built-in system indexes can't be edited.** | You opened a system Index. | Duplicate it to own a copy. |
| **What the change would do could not be worked out. Try again first.** | The Indexers did not answer while the retention change was worked out. | Select **Retry**. If it keeps failing, check the Indexers in [Manage Indexers](indexers.md). |
| **No fields discovered yet** | No events were stored in the Index yet. | Check that a source sends to it. See [Configure sources](../data-ingest/sources.md). |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Manage Data Views](data-views.md)
- [Manage Indexers](indexers.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Configure sources](../data-ingest/sources.md)
