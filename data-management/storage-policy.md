---
description: "Set the per-tenant storage quota and ingest rate that the Control Plane pushes to every Indexer."
tags: [Storage policy, Indexers, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set the storage policy

The storage policy holds two ingest ceilings for your tenant: a storage quota and an ingest rate. The Control Plane stores them and pushes them to every Indexer, which adopts them live on its next sync. No Indexer restart is needed.

Open **Storage policy** under **Data Management** (`/atlas/data/storage-policy`).

## Before you begin

- `indexers:read` to see **Storage policy** in the navigation and `storage:read` to load the policy. See [Permissions](../reference/permissions.md).
- `retention:manage` to save a change.
- At least one enrolled Indexer that receives the policy. See [Indexers](indexers.md).

## Set the ceilings

1. Open **Storage policy**. The **Ingest storage policy** card shows the current values. When both are empty it reads **No ingest limits set yet, so this tenant's ingest is unlimited.**
2. Enter the **Storage quota (MiB per tenant)**: the stored bytes your tenant may hold on an Indexer.
3. Enter the **Ingest rate (records/sec per tenant)**: the sustained records per second your tenant may write.
4. Select **Save policy**.

Values must be whole numbers of 0 or more. Leave a field blank to clear it; the Indexer then keeps the value it already uses (its built-in default or the last value it adopted). Enter `0` to switch the limit off on every Indexer.

| Field | Blank | `0` | A positive number |
| --- | --- | --- | --- |
| **Storage quota (MiB per tenant)** | The Indexer keeps its current quota. | No quota. | Ingest is refused once stored bytes reach the quota. |
| **Ingest rate (records/sec per tenant)** | The Indexer keeps its current rate. | No rate limit. | Ingest above the rate is shed. Bursts of up to two seconds of the rate are absorbed, and one full batch of 10,000 records is always admitted. |

## What senders see when a ceiling is reached

| Condition | Indexer response | Effect |
| --- | --- | --- |
| Stored bytes reached the quota | HTTP 507 | The batch is refused. Collector Nodes keep it in their delivery spool and retry. |
| Sustained rate exceeded | HTTP 429 | The batch is shed. Collector Nodes keep it in their delivery spool and retry. |
| Free disk below the Indexer's floor | HTTP 507 | The batch is refused regardless of the quota. |

What a collector Node does when its spool fills depends on **When the spool is full** in the Node Policy: **Drop oldest (keep newest telemetry)** or **Pause inputs (lose nothing buffered)**. See [Add a telemetry input](../data-ingest/collector-inputs.md).

{% hint style="warning" %}
A quota below the data you already store makes the Indexer refuse every new batch for your tenant until retention removes data or you raise the quota. Check current storage on [Cost and capacity](cost-and-capacity.md) before you lower it.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| See **Storage policy** in the navigation | `indexers:read` |
| Read the policy | `storage:read` |
| Save the policy | `retention:manage` |

## Troubleshooting

| Message | Cause | What to do |
| --- | --- | --- |
| **Limits must be whole numbers ≥ 0, or blank to clear.** | A field holds a decimal, a negative number or text. | Enter a whole number or clear the field. |
| **The current policy did not load. Retry it before saving.** | The policy request failed. | Select retry on the error, then save. |
| `quota_mb must be >= 0`, `ingest_rate_limit must be >= 0` | A negative value reached the API. | Send 0 or a positive number. |

## Next steps

- [Cost and capacity](cost-and-capacity.md)
- [Indexers](indexers.md)
- [Manage Indexes](indexes.md)
