---
description: "Create an Index, set its storage lifecycle and retention, place legal holds, redact records, and delete an Index under dual control."
tags: [Indexes, Retention, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Manage Indexes

An Index is the storage target for Telemetry in Atlas. Every record lands in exactly one Index, and every search, Data View and Detection Rule reads from Indexes. Each Index has a storage lifecycle (Hot, Warm, Cold, Frozen, Deleted) and is stored on one or more Indexers. Internally each Index is backed by a Backing Index on the Indexers that hold it.

Open **Indexes** under **Data Management** (`/atlas/data/indexes`).

## Before you begin

- `indexes:read` to list and inspect Indexes; `indexes:manage` to create, edit and change retention. Holds, redaction, placement and deletion need their own permissions; see the table at the end. See [Permissions](../reference/permissions.md).
- At least one enrolled Indexer, because an Index is stored on Indexers. See [Manage Indexers](indexers.md).

## Index types

| Badge | Indexes | Rules |
| --- | --- | --- |
| **Default** | `main` | Receives platform Telemetry. Cannot be deleted or made read-only. |
| **System** | The built-in Indexes `internal`, `metrics`, `audit` and `alerts` | Receive platform Telemetry. Cannot be edited, deleted or made read-only. You can duplicate them. |
| No badge | Indexes you or a pack created, for example `windows` from the Windows pack or `syslog` from the Syslog pack | Full lifecycle. |

When Frontier is part of the installation, the platform also creates the system Index `security` for Frontier gateway, engine and policy decisions, with a 30-day retention. See [Working with other products](../working-with-other-products.md).

Badges **Read-only** and **Legal hold** appear on an Index in those states.

<figure><picture><source srcset="../.gitbook/assets/atlas-indexes-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-indexes.png" alt="The Indexes table with main, system Indexes and the windows Index"></picture><figcaption><p>The Indexes table. Badges mark the Default and System Indexes.</p></figcaption></figure>

## Read the Indexes table

The table lists **Name** (with its badges), **Description**, **Retention**, **Tiering** and **Last updated**. **Tiering** abbreviates the active stages, for example `W7 · C30 · F90` for Warm after 7 days, Cold after 30 and Frozen after 90.

- Search with **Search indexes** and filter by **Type**: **User** or **System**.
- The row actions are **Edit**, **Duplicate**, **Open in Discover** and **Delete**. A disabled action names the reason in its tooltip, for example **Built-in system indexes can't be deleted.**
- Select a row to open the Index's details.
- The pager shows **Rows per page** (10, 25, 50 or 100), the range shown, **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**.

## Create an Index

1. Select **Create index**.
2. Under **Index identity**, enter the **Index name**. Use letters, numbers, `.`, `_` and `-`, start with a letter or number, at most 255 characters. The name is permanent: it identifies retained data and placement, so to rename, create a new Index.
3. Optional: enter a **Description**.
4. Under **Storage lifecycle**, set **Warm after**, **Cold after**, **Frozen after** and **Delete after** in days. A stage set to `0` is skipped. Active stages must not decrease (Warm ≤ Cold ≤ Frozen) and each must be below the Delete day.
5. Select **Create index**.

**Delete after** is the retention: 30 days by default, and the Control Plane keeps it between 1 and 3,650 days. Cold and Frozen take effect only on Indexers that have those tier destinations configured; otherwise the stage is skipped. After creation the sheet shows **Route logs to this index**: send Telemetry with `index: "<name>"` from a Node, an integration or the ingest API. Select **Done**, or **Create another** in **More actions**.

{% hint style="info" %}
Packs create the Index they need. Installing the Windows pack creates `windows` unless you set another **Destination index** at install. See [Install a pack](../data-ingest/packs.md).
{% endhint %}

## Inspect an Index

Select an Index to open its details in a wide sheet. The footer has **Close**, the primary action **Edit**, and **More actions** with **Delete**, **Duplicate**, **Change retention** and **Open in Discover**.

The sheet shows these sections:

| Section | Shows |
| --- | --- |
| **Overview** | **Description**, **Retention**, **Tiering**, **Status**, **Created** and **Updated**. |
| **Reported storage** | **Reported event copies**, **Reported size**, **Indexers** and **Last reported event**. The totals include replica copies, so they are not a unique event count. |
| **Fields** | The fields discovered in the Index. |
| **Field mappings** | Field types declared for the Index. |
| **Latest events** | The latest records stored in the Index. Select one to open it in Discover. |
| **Keyed documents** | Documents read and changed by exact key. |
| **Placement** | Shards and replicas with their desired and observed Indexer. |
| **Redact records** | Permanent removal of matching records. |
| **Read-only mode**, **Legal holds**, **Governance history** | Governance state and its history. |

## Change retention

1. Open the Index, then select **Change retention** in **More actions**.
2. Set the **Proposed lifecycle**, then select **Preview change**.
3. Read the preview: **Current cutoff**, **Proposed cutoff**, **Stored records**, **Removed at next sweep**, **Newly past retention**, **In held days**, and the **Age-out by day** and **Storage tiers** charts.
4. Select **Apply change**.

If you change a value after the preview, the sheet asks you to preview again. Records under a legal hold are kept past retention. The **Edit** sheet does not change lifecycle values on an existing Index; use **Change retention**.

## Make an Index read-only

A read-only Index stays searchable. Pull sources, HTTP push endpoints, failed event replays, pack installs and Node routes stop writing to it.

1. Open the Index and select **Make read-only** under **Read-only mode**.
2. Enter a **Reason** (at most 1,000 characters) and confirm.

Select **Make writable** to reverse it. Records refused while the Index was read-only are not recovered automatically. `main` and system Indexes cannot be made read-only.

## Place a legal hold

A legal hold keeps records from deletion and retention until it is released under the same authority.

1. Open the Index and select **Place hold** under **Legal holds**.
2. Under **Hold covers**, choose **The whole Index** or **A time range of the Index** with **From (UTC)** and **To (UTC)**. Whole hours are kept.
3. Optional: limit the hold to **Sources (optional)** (one per line, for example a host name) and **Sourcetypes (optional)**.
4. Under **Authority**, enter the **Authority reference** (for example `MATTER-2026-0142`), **Authorised by** and the **Reason**.
5. Select **Hold**.

The hold applies on every Indexer that stores the Index. Each Indexer reports **Applied**, **Not applied yet**, **Still applied** or **Cleared**. Select **Release hold** to end it. **Governance history** records read-only changes, retention changes and holds.

## Redact records

**Redact records** permanently removes records that match a filter from the Index on every Indexer that holds them. Segments are rewritten. This cannot be undone and is refused with `INDEX_LEGAL_HOLD_ACTIVE` while the Index has an active legal hold.

## Manage keyed documents

**Keyed documents** reads and changes application documents by exact key (1 to 1,024 printable characters). Apply an RFC 7396 merge patch with **Apply patch**, create a document with **Create if absent**, or select **Delete document** to write a conditional tombstone. **Retained document operations** lists each change with its custody state.

## Review placement

**Placement** shows each shard and replica with its **Desired** and **Observed** Indexer. When assignments are incomplete, select **Reconcile index placement** to review the assignment and backfill plan before it runs. A plan that would lose data requires **Accept permanent data loss**.

## Delete an Index

1. Select **Delete** on the row or in the sheet's **More actions**. To delete several, select rows and select **Delete** in the bulk bar.
2. Confirm by typing the Index name (one Index) or `DELETE` (several). Built-in and default Indexes in a selection are skipped.

When dual-control deletion is enabled on the Control Plane, the request appears under **Deletions awaiting approval (dual control)**. A different administrator selects **Approve & delete** or **Reject**. Approval purges the data on every Indexer and cannot be undone.

{% hint style="warning" %}
Deletion removes the Index and its routing and purges its stored events from every Indexer that holds them. Detection Rules and Data Views that target it may stop working. `main` and system Indexes cannot be deleted, and an Index with an active legal hold cannot be deleted until every hold is released.
{% endhint %}

### Cryptographic erase

**Request cryptographic erase** requests irreversible removal of the whole tenant's stored data by destroying its keys. Another administrator must approve it with **Approve & erase**. Progress appears under **Cryptographic erase approvals and progress**.

## Permissions

| Action | Permission |
| --- | --- |
| List Indexes, read details, holds and governance history | `indexes:read` |
| Create, edit, duplicate, change retention, make read-only | `indexes:manage` |
| Place or release a legal hold | `indexes:hold` |
| Redact records | `indexes:redact` |
| Reconcile placement | `indexes:placement` |
| Delete an Index | `indexes:delete` |
| Approve a deletion under dual control | `indexes:delete:approve` |
| Request a cryptographic erase | `indexes:crypto_erase` |
| Approve a cryptographic erase | `indexes:crypto_erase:approve` |

## Troubleshooting

| Code or message | Cause | What to do |
| --- | --- | --- |
| `INDEX_LEGAL_HOLD_ACTIVE` | The Index has an active legal hold. | Release every hold before deleting or redacting. |
| `INDEX_READ_ONLY` | A write targeted a read-only Index. | Select **Make writable**, or route the source to another Index. |
| `INDEX_READ_ONLY_REFUSED` | You tried to make `main` or a system Index read-only. | Not allowed for built-in Indexes. |
| `INDEX_RETENTION_PREVIEW_REQUIRED`, `INDEX_RETENTION_PREVIEW_STALE` | Retention changed without a current preview. | Select **Preview change** again. |
| `INDEX_MUTATION_PENDING` | A redaction, deletion or hold change is still running. | Wait for it, then retry. |
| `INDEX_MUTATION_SCOPE_CHANGED` | The Indexers holding the Index changed. | Start the operation again. |
| `index name is already reserved` | The name is reserved or in use. | Choose another name. |
| `the default 'main' index cannot be deleted` | `main` cannot be deleted. | Shorten its retention to remove old data. |

## Next steps

- [Manage Data Views](data-views.md)
- [Manage Indexers](indexers.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Search events in Discover](../analytics/discover.md)
