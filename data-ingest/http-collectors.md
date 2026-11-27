---
description: "Create a token-authenticated HTTP endpoint that pushes events straight into an Atlas Index, send records to it, and revoke it."
tags: [HTTP Collectors, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create an HTTP collector

An HTTP collector is an ingest endpoint on the Control Plane for a system that pushes events instead of being read by a Node. Each collector has one destination Index and one token. Every record it accepts goes through that Index's ingest pipeline.

Open **HTTP Collectors** under **Data Ingest** (`/atlas/collectors`).

{% hint style="info" %}
For a source that needs lifecycle evidence (connection test, sample evaluation, activation receipts, credential rotation), create a governed source with the **HTTP push** input kind on the [Sources](sources.md) page instead. An HTTP collector is the direct path: create it and send.
{% endhint %}

## Before you begin

- `collectors:read` to list collectors; `collectors:manage` to create, enable, disable or delete them. See [Permissions](../reference/permissions.md).
- A destination Index. Records are parsed by that Index's pipeline. See [Manage Indexes](../data-management/indexes.md) and [Build ingest pipelines](pipelines.md).
- An Indexer that hosts the Index. See [Indexers](../data-management/indexers.md).

## Create the collector

1. Select **Create collector**.
2. Enter a **Name** that identifies the sender, for example `Production gateway`.
3. Choose the **Destination index**, for example `main`.
4. Select **Create HTTP collector**.
5. The **Connect** sheet shows three values. Copy each before you close it:
   - **One-time collector token**: select **Copy token**. Atlas stores only its hash and cannot show it again.
   - **Push endpoint**: select **Copy endpoint**. The token is part of the path.
   - **Forwarder configuration**: select **Copy configuration** for the PolarStrike forwarder.
6. Select **Done**.

{% hint style="danger" %}
The token authorizes writes to the Index. Treat it as a secret. If it is exposed, delete the collector and create a new one; there is no in-place rotation for an HTTP collector.
{% endhint %}

## Send records

Post a JSON array, a single JSON object, or newline-delimited lines to the push endpoint.

{% code title="Push two records to an HTTP collector" %}
```bash
curl -X POST "https://<control-plane-host>/api/v1/collect/<collector-token>" \
  -H "Content-Type: application/json" \
  --data '[{"message":"Accepted publickey for root from 198.51.100.24 port 52144 ssh2"},{"message":"Failed password for invalid user admin from 203.0.113.9 port 40112 ssh2"}]'
```
{% endcode %}

How Atlas reads each record:

| Body | Result |
| --- | --- |
| JSON array | Each element is one record. |
| JSON object | One record. |
| Newline-delimited text | Each non-empty line is one record. A line that is a JSON object is read as an object; any other line becomes `message`. |

Atlas adds `@timestamp` when a record has none, keeps `message` and `severity`, and folds other top-level keys into the record's fields. The response returns `accepted` with the number of records taken into custody.

### Use the forwarder

The **Forwarder configuration** tails a file and sends its lines with the token read from a file:

{% code title="forwarder.toml" %}
```toml
control_plane_url = "https://<control-plane-host>"
token_file = "/etc/polarstrike/secrets/collector-token"

[[files]]
path = "/var/log/app.log"
```
{% endcode %}

Store the token in the referenced file with owner-only permissions, then run `polarstrike collect --config forwarder.toml`.

| Limit | Value |
| --- | --- |
| Records per request | 10,000 |
| Request size | 25 MiB, including placement metadata |

## Manage collectors

The **HTTP collectors** table lists each collector with its **Status** (**Enabled** or **Disabled**) and **Index**.

- Select **Disable** to stop accepting records without deleting the collector. Select **Enable** to accept them again.
- Select **Delete** to remove it. Its token stops working immediately and senders using it can no longer ingest events. You can select several rows and delete them together.

## Permissions

| Action | Permission |
| --- | --- |
| List collectors | `collectors:read` |
| Create, enable, disable, delete | `collectors:manage` |
| Push records | The collector token (no user session) |

Without `collectors:manage`, the controls stay visible with the tooltip **Requires collectors:manage.**

## Troubleshooting

| Code | HTTP status | Cause | What to do |
| --- | --- | --- | --- |
| `COLLECTOR_NAME_TAKEN` | 409 | Another collector has this name. | Choose another name. |
| `COLLECTOR_FIELDS_REQUIRED` | 400 | Name or destination Index is missing. | Fill in both fields. |
| `COLLECTOR_TOKEN_INVALID` | 401 | The token is wrong, or the collector was deleted. | Use the current token or create a new collector. |
| `COLLECTOR_NO_RECORDS` | 400 | The body contained no records. | Send at least one record. |
| `COLLECTOR_BODY_INVALID` | 400 | The body is neither JSON nor UTF-8 text. | Send JSON or UTF-8 lines. |
| `COLLECTOR_RECORD_INVALID` | 400 | A record has an ambiguous shape that would overwrite a value. | Rename the conflicting key. |
| `COLLECTOR_BODY_TOO_LARGE` | 413 | More than 10,000 records or more than 25 MiB. Nothing was accepted. | Split the batch. |
| `ATLAS_SOURCE_HTTP_PUSH_RECEIVER_UNAVAILABLE` | 409 | The receiver's destination is no longer assigned. | Check that the Index still exists, then recreate the collector. |
| (none) | 503 | Durable intake is unavailable or full. | Keep the batch and retry later. |

## Next steps

- [Configure sources](sources.md)
- [Build ingest pipelines](pipelines.md)
- [Search in Discover](../analytics/discover.md)
