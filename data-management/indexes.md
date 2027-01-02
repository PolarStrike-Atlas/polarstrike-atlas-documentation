---
description: "Create an Index, set how long it keeps data and where the data moves, place legal holds, delete records, and delete or restore an Index."
tags: [Indexes, Retention, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-02"
---

# Manage Indexes

An Index is where Atlas stores Telemetry. Every record lands in one Index, and every search, Data View and Detection Rule reads from Indexes. Each Index keeps its data for a set number of days. Its older data can move to a second place on the Indexers that hold it. Every Atlas Indexer of the tenant has every Atlas Index, and each record is taken by one of them. Others can keep copies of it. See [What several Indexers mean](#what-several-indexers-mean).

| You want to | Read |
| --- | --- |
| Find an Index and see what it holds | [Find an Index](#find-an-index), [Open an Index](#open-an-index) |
| Create an Index | [Create an Index](#create-an-index) |
| Keep data longer or for less time | [Change retention](#change-retention) |
| Stop anything writing to an Index | [Make an Index read-only](#make-an-index-read-only) |
| Keep records for a legal matter or an investigation | [Place a legal hold](#place-a-legal-hold) |
| Delete some records, or a whole Index | [Delete records](#delete-records), [Delete an Index](#delete-an-index) |
| Get a deleted Index back | [Restore an Index](#restore-an-index) |
| Delete all data of the tenant | [Erase the data of the tenant](#erase-the-data-of-the-tenant) |

## Find an Index

Open **Indexes** under **Data Management**. Without Atlas, the same page is under **Infrastructure**; see [Indexes without Atlas](#indexes-without-atlas). Type part of a name or description in **Search indexes**, or use **Type** to show only **User** Indexes, which you or a pack created, or only **System** Indexes. **Create index** adds one; see [Create an Index](#create-an-index).

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexes-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexes.webp" alt="The Indexes page: a search box, the Type filter, the Create index button and the Indexes with their description, retention, cold day and last change"></picture><figcaption><p>Indexes lists every Index in the tenant. A badge marks the system Indexes.</p></figcaption></figure>

1. **Request cryptographic erase**: delete all records of the tenant and destroy its key. A second administrator must approve. See [Erase the data of the tenant](#erase-the-data-of-the-tenant).
2. **System**: marks a built-in Index. **Read-only** and **Legal hold** badges appear beside a name when either applies.

Select a row to open the Index. **Stored on** names the kind of Indexer that keeps the Index. **Cold after** shows after how many days data moves to the object storage, for example `30d`. **Never** means that data stays on the disks of the Indexers until it is deleted.

Each row also has **Edit**, **Duplicate**, **Open in Discover** and **Delete**. An action you cannot use is greyed out, and its tooltip says why, for example **Built-in system indexes can't be edited.** **Bin** appears beside **Create index** as soon as a deleted Index lies in it.

| Badge | Indexes | What you can do with them |
| --- | --- | --- |
| **System** | `internal`, `metrics` and `audit` | Receive what the platform writes about itself. Cannot be edited, deleted or made read-only. You can duplicate them. |
| Only **Read-only** | Indexes you made read-only | You can search and delete them. See [Make an Index read-only](#make-an-index-read-only). |
| None | Indexes you or a pack created, for example `windows` from the Windows pack | Everything on this page |

### System Indexes

| Index | What it holds | Kept for |
| --- | --- | --- |
| `internal` | What the Control Plane, Nodes, Indexers and technologies report about themselves | 14 days |
| `metrics` | Their measurements | 30 days |
| `audit` | What people did, changed, searched or were refused | 1 year |

What an application finds or decides, alerts and their history included, is kept in no Index. Atlas shows its alerts on the **Alerts** page.

None of them counts toward your license. Every record carries a code. See [Records of the platform](/docs/platform/reference/platform-records.md).

System Indexes belong to the platform, so every tenant has them whatever technologies it uses. They lie on the Indexers of the first technology of the tenant that has Indexers: Atlas, or Forecast in a tenant without Atlas. **Stored on** shows on whose Indexers each Index lies.

- When you add Atlas later, System Indexes stay on the Forecast Indexers. Nothing moves by itself, and what is stored there is still found.
- When you remove the last Indexer that keeps them, they go to the technology that is first then, by themselves. What only the removed Indexers held is gone.
- In a tenant with neither Atlas nor Forecast, nothing stores them. Each Node keeps its Telemetry in its own buffer, as long as there is room. **Indexes** and **Indexers** say so, and what helps.

A search in Discover that reads a System Index on Forecast Indexers together with an Index on Atlas Indexers is refused. Search the System Indexes alone.

## What several Indexers mean

The Atlas Indexers of a tenant work together as one. Some take new records, and others keep copies of what those took. While none that takes new records can be reached, one with copies takes them in their place.

| What you do | What happens with several Indexers |
| --- | --- |
| Search | One of them answers for all. Each record is found once, however many Indexers keep it. While one is away, those with copies of its records answer for it. |
| Delete records | The search is counted on every Indexer, and one order goes to all of them. Copies are deleted with the record. |
| Place a legal hold | Every Indexer gets the hold, those with copies too. |
| Erase the data of the tenant | Every Indexer deletes everything, its copies too. |
| Add an Indexer | It gets all holds and deletions before it stores its first record, so no deleted record comes back with it. |

## Indexes without Atlas

Indexes belong to the platform, not to Atlas. When your deployment has no license for Atlas, no Control Plane runs it, or it is switched off for the tenant, open **Infrastructure**, **Indexes**. You create, change, hold and delete Indexes there as on this page. What needs the search of Atlas is missing: **Fields**, **Latest events**, **Deleted records** and **Open in Discover**.

When Atlas opens again, **Indexes** is back under **Data Management**, and the page under **Infrastructure** leads there.

## Open an Index

Select an Index to open its sheet.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-sheet.webp" alt="The sheet of the windows Index: its type, stored size, events and retention, the section list, the storage lifecycle, the stored data the Indexers reported, More actions and the Edit button"></picture><figcaption><p>Open an Index to see how long it keeps data and what the Indexers store.</p></figcaption></figure>

1. **Kept for**: how many days the Index keeps data. Beside it, **Type**, **Stored** and **Events** show what kind of Index it is and what the Indexers store.
2. **Overview**, **Fields**, **Latest events**, **Deleted records**, **Legal holds** and **History**: the sections of the Index. Select one to open it.
3. **Storage lifecycle**: the stages data passes through as it ages, **Hot** and **Cold**, and the day it is **Deleted**.
4. **Stored data**: **Records**, **Size**, **Indexers** and **Latest event**, as the Indexers hold them at this moment. Each record counts once. What copies take on the disks is not in this size. When an Indexer does not answer, the sheet says how many did, because then there is more.
5. **More actions**: **Delete**, **Duplicate**, **Change retention** and **Open in Discover**.

**Edit** changes the description. The name never changes, and its days change through **Change retention**.

| Section | What it shows |
| --- | --- |
| **Overview** | The storage lifecycle, the stored data, **About** (**Status**, **Created**, **Changed**) and **Writing**, which says whether the Index is read-only. |
| **Fields** | Every field the Index holds, with its **Type**. |
| **Latest events** | The newest records of the last 30 days. |
| **Deleted records** | Records that somebody deleted from this Index, and how far each Indexer is. See [Delete records](#delete-records). |
| **Legal holds** | Holds on the Index and where each one applies. See [Place a legal hold](#place-a-legal-hold). |
| **History** | Changes of writing and retention, deletions and legal holds, each with the person who made it. |

## Create an Index

1. On **Indexes**, select **Create index**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-create.webp" alt="The Create index sheet with the name proxy_logs, a description, Cold switched on, the Deleted after field, the Keep for presets and the Create index button"></picture><figcaption><p>A new Index needs a name and a storage lifecycle. The name cannot change later.</p></figcaption></figure>

1. **Name**: letters, numbers, `.`, `_` and `-`, starting with a letter or number, at most 255 characters. Nodes, sources and packs write to an Index by its name, so it cannot change later.
2. **Description**: optional, what the Index holds.
3. **Cold**: switch it on to move data to the object storage of your Indexers after a number of days. Every search still finds it there. While no object storage is set, data stays on the disks of the Indexers. See [Move old records to an object storage](/docs/platform/infrastructure/object-storage-for-old-records.md).
4. **Deleted**: after how many days data is removed for good, 30 by default. Atlas keeps at most 3,650 days.
5. **Keep for**: a quick choice of 7, 30, 90, 180 or 365 days.
6. **Create index**: create the Index.

The cold day must come before the delete day. Once the Index exists, the sheet shows **Send events to it**: set the Index name on a Node input, a source or an integration. Select **Done**, or **Create another** under **More actions**.

{% hint style="info" %}
Packs create the Index they need. Installing the Windows pack creates `windows` unless you choose another Index when you install it. See [Install a pack](../data-ingest/packs.md).
{% endhint %}

## Change retention

1. Open the Index and select **Change retention** in **Storage lifecycle**, or under **More actions**.
2. Change the values. Atlas works out what they do to the stored records as you go.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-retention-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-retention.webp" alt="The Change retention sheet of the windows Index with Keep for 365 days chosen, the lifecycle now and after the change, what changes for the stored records and the Apply change button"></picture><figcaption><p>Change retention works out what the new values do to the stored records before you apply them.</p></figcaption></figure>

1. **Deleted**: the new number of days after which data is removed for good. Under each value you changed, the sheet shows the value now, for example **Now 30 days**.
2. **Keep for**: a quick choice of 7, 30, 90, 180 or 365 days.
3. **After the change**: the lifecycle after the change, drawn on one scale with the lifecycle **Now**.
4. **What changes**: what the new values do: **Kept for**, **Removed from tomorrow on**, **Newly past retention**, **Stored now**, **Oldest kept**, **In the cutoff day** and **In held days**. Further down, **Records by day** colours every stored day by what the new values do to it, followed by **Object storage**, when its day changes, and **What depends on it**.
5. **Apply change**: apply exactly the values you reviewed. When records would be removed, first tick **I reviewed what is moved and removed** under **Confirm**.

### When the records go

A shorter time removes nothing at once:

- **A day passes first.** An Indexer removes nothing until it has run for 24 hours after the change. Until then you can make the time longer again, and nothing is lost.
- **Every record stays at least 7 days after it arrived**, also when it was old already.
- **Records go in whole files.** An Indexer deletes a file when its newest record is past the days of the Index, so older records in it stay as long.

Until a record goes, every search finds it. A search that still reads a file finishes first. Removed records cannot be restored.

Records under a legal hold are kept past retention.

The days of the `audit` Index also hold for what ended in Atlas: the query history, runs of reports and their deliveries, exports, replays, connection tests, samples, the history of sources and packs, the searches for new indicators that found nothing, and the failures and missed times of Detection Rules that were searched later. They leave the database after the same time. The newest one of each source, report and pack always stays, and so does the result of a scheduled search as long as its run is listed. A legal hold on the `audit` Index keeps all of them.

## Make an Index read-only

A read-only Index stays searchable, but nothing is stored in it. What is meant for it waits where it is, and holds up no other Index:

| What writes to it | While it is read-only |
| --- | --- |
| Nodes | Keep the records on their own disk, as long as there is room |
| Ports of an Indexer that write to it | Are closed |
| Rules of a parser that send lines to it | Leave the lines in the Index they came for |
| Sources and replays | Stop |
| HTTP collectors | Refuse the records |
| Pack installs | Cannot use it |

1. Open the Index. Under **Writing** on **Overview**, select **Make read-only**.
2. Enter the **Reason**. It is kept in the Index's history and the audit trail.
3. Select **Make read-only**.

Select **Make writable** to reverse it. What waited on the Nodes is stored then. What an HTTP collector refused is not recovered. System Indexes cannot be made read-only.

## Place a legal hold

A legal hold keeps records past their retention, and nobody can delete them until it is released under the same reference. Every Indexer that keeps the Index gets the hold, also one that keeps copies, was away or joins later.

1. Open the Index, select **Legal holds**, then **Place hold**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-index-hold-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-index-hold.webp" alt="The Place a legal hold sheet: Hold covers set to the whole Index, the Authority, the reference MATTER-2026-0142, who authorised it, the reason and the Place hold button"></picture><figcaption><p>A legal hold keeps records past retention until it is released under the same reference.</p></figcaption></figure>

1. **Hold covers**: **The whole Index**, or **A time range of the Index** with **From (UTC)** and **To (UTC)**. A time range can be narrowed to **Sources (optional)** and **Datasets (optional)**. An Indexer keeps whole files, so the other records in the same files stay too.
2. **Authority**: **Legal matter**, **Regulatory request**, **Internal investigation** or **Atlas case**. For a case, choose the **Case**; the hold then shows on the case.
3. **Authority reference**: the matter, case or request number, for example `MATTER-2026-0142`. You need it again to release the hold.
4. **Authorised by**: who required the hold.
5. **Reason**: kept with the hold and in the audit trail.
6. **Place hold**: place the hold.

The hold names every Indexer with what it does: **Holds the records**, **Waits for the order** or **Not known**, when the Indexer does not answer. To end a hold, select **Release** on it, enter its **Authority reference** and a **Reason**, then select **Release hold**.

An Index with an active hold cannot be deleted, and neither can the data of the tenant. A hold cannot be placed on an Index in the bin: restore the Index first.

## Delete records

Delete single records when they must not stay, for example personal data that somebody asked you to erase. You count them first, then confirm the number.

1. Open the Index, select **Deleted records**, then **Delete records**.
2. Write a search that finds the records, without a pipe, for example `user.name = "jdoe"`. Narrow it with **From (UTC, optional)** and **To (UTC, optional)**.
3. Select **Count records**. Nothing is deleted yet.
4. Read the number, enter the **Reason**, and select the button that names the number, for example **Delete 12 records**.

When the number is another one by then, because new records arrived, nothing is deleted and you count again. Changing the search or the time needs a new count too. Each record counts once, also when several Indexers keep it.

Nobody finds the records any more as soon as each Indexer has the order. They leave the disks an hour or more later, and until then **Stop** brings back what is still there.

| State | What it means |
| --- | --- |
| **Waits for the order** | An Indexer does not have the order yet. |
| **Not found any more** | No search finds the records. They are still on the disks. |
| **Off the disks** | The records are gone for good. |
| **Kept by a legal hold** | A hold keeps the records. They are deleted when it is released. |
| **Needs a person** | An Indexer did not carry it out, or there was nothing for it to delete. It says why. |
| **Stopped** | Somebody stopped the deletion. |
| **Not known** | The Indexer does not answer now. |

- Every Indexer of the technology has to answer, those with copies too. Otherwise nothing is deleted.
- Records that arrive after the count are never deleted by it, even when the search would find them.
- One deletion takes at most 10 million records.
- Records of the `audit` Index cannot be deleted this way.
- `*`, every record, needs both ends of a time. To delete everything, delete the Index.

{% hint style="info" %}
The search is never kept, because it can name the person whose records these are. The reason is kept in the history of the Index and in the audit trail, so name no person in it.
{% endhint %}

## Delete an Index

1. Select the Index, then **More actions** and **Delete**. To delete several, select their rows and select **Delete** in the bar that appears.
2. **Days in the bin**: how long the Index can be restored, 30 by default. With `0` it is deleted for good at once.
3. Type the Index name to confirm (or `DELETE` for several), then select **Delete**. System Indexes in a selection are skipped.

A deleted Index is not found by any search, and nothing new is stored in it. Until its day comes, its data stays on the disks and its name stays taken. An Index with an active legal hold cannot be deleted: release every hold first.

When deletion needs a second administrator, the page shows **A deletion is waiting for a second administrator**. Another administrator selects **Review**, reads the **Days in the bin**, then selects **Approve** and **Approve and delete**, or **Reject**.

{% hint style="warning" %}
Detection Rules and Data Views that read a deleted Index may stop working.
{% endhint %}

## Restore an Index

1. On **Indexes**, select **Bin**. It is there while a deleted Index lies in it.
2. Read **Deleted for good on**, and select **Restore** on the Index.

The Index is back with every record that is not past its days, and with its history.

## Erase the data of the tenant

**Cryptographic erase**, above the list of Indexes, deletes all records of the tenant on every Indexer and destroys its key on the Control Plane. Nothing brings them back.

1. Release every legal hold of the tenant.
2. Select **Request cryptographic erase**, type `ERASE` and select **Request erase**.
3. A different administrator selects **Approve and erase**.

From then on nobody can search the records or open saved results, and nothing new is stored. Each Indexer deletes the records an hour after it has the order, at the earliest. The page shows how many Indexers are done, and why another one is not. An Indexer that was removed earlier no longer takes an order: wipe its disks by hand. Backups and exported copies need separate handling.

## Who can do what

| Action | Permission |
| --- | --- |
| See Indexes, their details, holds and history | `indexes:read` |
| Create, edit, duplicate, change retention, make read-only | `indexes:manage` |
| Place or release a legal hold | `indexes:hold` |
| Count and delete records, stop a deletion | `indexes:redact` |
| Delete and restore an Index, approve a deletion | `indexes:delete`, `indexes:delete:approve` |
| Request and approve a cryptographic erase | `indexes:crypto_erase`, `indexes:crypto_erase:approve` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Use letters, numbers, and . _ - only (start with a letter or number)** | The name has other characters. | Change the name. |
| **Cold must be below the Delete day.** | The cold day is on or after the delete day. | Set an earlier cold day, or keep the data longer. |
| **Release every legal hold before deleting this index.** | The Index has an active legal hold. | Release the holds first, under the same authority reference. |
| **Built-in system indexes can't be edited.** | You opened a system Index. | Duplicate it to own a copy. |
| **What the change would do could not be worked out. Try again first.** | The Indexers did not answer while the retention change was worked out. | Select **Retry**. If it keeps failing, check the Indexers in [Manage Indexers](indexers.md). |
| **No fields yet** | No events were stored in the Index yet. | Check that a source sends to it. See [Configure sources](../data-ingest/sources.md). |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Manage Data Views](data-views.md)
- [Manage Indexers](indexers.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Configure sources](../data-ingest/sources.md)
