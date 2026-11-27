---
description: "Add a telemetry input to a collector Node policy or the platform, and configure the collector role's reading and delivery settings."
tags: [Sources, Collector, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add a telemetry input

A telemetry input is one thing a collector reads: a log file, an Event Log channel, a syslog listener, the systemd journal, the macOS unified log, an API, a bucket or a Kafka topic. Inputs live in a Node Policy's Atlas collector role, or on the platform for pull inputs. Use the **Inputs** tab of **Sources** (`/atlas/collector-sources?tab=inputs`) to add them directly. For a governed source with test and activation evidence, see [Configure sources](sources.md).

## Before you begin

- `collector_sources:read` to view inputs; `collector_sources:manage` to add, edit, disable or remove them. Platform pull inputs (HTTP API poll, object store, Kafka topic) also need `pullers:manage`. See [Permissions](../reference/permissions.md).
- For Node-hosted inputs: an enrolled Node assigned to a Node Policy that runs the `collector` role. See the [platform Node documentation](/docs/platform/README.md).
- A destination Index. See [Manage Indexes](../data-management/indexes.md).
- For credentials (API tokens, bucket keys, Kafka TLS/SASL): a stored secret and `secrets:manage` to create it.

## Input kinds

| Input kind | Label in the Console | Runs on |
| --- | --- | --- |
| `windows_event_log` | Windows Event Log | Collector Node (Windows) |
| `file` | File tail | Collector Node |
| `syslog_udp`, `syslog_tcp` | Syslog (UDP listener), Syslog (TCP listener) | Collector Node or Indexer |
| `journald` | journald | Collector Node (Linux) |
| `macos_unified_log` | macOS unified log | Collector Node (macOS) |
| `http_pull` | HTTP API poll | Platform (the Control Plane fetches it) |
| `object_store` | Object store (S3/GCS/Azure) | Platform |
| `kafka` | Kafka topic | Platform |
| `http_push` | HTTP push | Control Plane receiver, created at activation |

<figure><picture><source srcset="../.gitbook/assets/atlas-sources-inputs-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-sources-inputs.png" alt="The Inputs tab listing telemetry sources with policy, placement and status"></picture><figcaption><p>The Inputs tab with the inputs the Windows pack installed on a collector Node policy.</p></figcaption></figure>

## Add an input

Use the **Inputs** tab to add an input directly to a collector Node policy or to the platform.

1. Open **Sources**, select the **Inputs** tab, then select **Add source**. To start from a pack instead, select **Install source pack**.
2. Under **Identity and placement**, enter a **Name** such as `nginx-access`.
3. Choose where it runs: **A collector Node** or **Platform (the control plane fetches it)**. For a collector Node, choose the **Collector policy**. If none exists, select **Create one in Node Policies**.
4. Choose the **Type** and fill in **Connection**. For example, a file tail needs **Path or glob** (`/var/log/nginx/*.log`); a Windows Event Log input needs the **Event Log channel** (`Security`, `Microsoft-Windows-Sysmon/Operational`).
5. Under **Collection policy**, choose the **Destination index**.
6. Optional: open **Advanced (sourcetype, event-time, multiline, filters, enrichment)** to set the source type, event time extraction, multiline grouping, excluded files, dropped events, read throttle and static fields.
7. Save the input. It appears in **Telemetry sources** with its **Policy**, **Runs on** and **Status**.

Select **Test parsing** on an input to run sample lines through the Index's pipeline without storing them. Use **Disable**, **Enable** or **Remove** to change an input.

### Configure the collector role in a Node Policy

Collector inputs belong to a Node Policy. The Atlas section of the Node Policy editor (Infrastructure, **Nodes**, **Policies** tab) shows **Reading and delivery** and **Inputs**:

| Setting | Meaning |
| --- | --- |
| **Read interval (seconds)** | How often collectors read their inputs. |
| **When the spool is full** | **Drop oldest (keep newest telemetry)** or **Pause inputs (lose nothing buffered)**. |
| **Node read cap (KiB/s)** | Aggregate read rate across every input on the Node. `0` means unlimited. |
| **Inputs** | Each input with **Input name**, **Kind**, connection settings, **Target Index** and **Enabled**. Select **Add input** to add one. |

A Node Policy can hold several product roles at once. The same Node can run the Atlas `collector` role next to the Frontier `gateway`, Keystone `scanner`, Breaker `breaker` or Polaris `executor` role. See [Working with other products](../working-with-other-products.md).

### Set the encoding of a file input

Select **File encoding** in the file input settings. Pack authors use the same values in the optional `inputs[].charset` field. To offer a choice at install time, use a whole enum parameter such as `${encoding}` with supported values and a default or required selection. Each file matched by a glob must use the configured encoding.

| Value | Choose it for |
| --- | --- |
| `utf-8` (default) | UTF-8 files, including files with an initial UTF-8 byte-order mark. |
| `utf-16` | Files that start with a UTF-16 byte-order mark. Each file can declare its own byte order, including after rotation. |
| `utf-16le` or `utf-16be` | Files whose little-endian or big-endian order is known. A matching initial byte-order mark is optional. |
| `windows-1252` | A producer configured for Windows code page 1252. All 256 byte positions are preserved, including the five unassigned positions as C1 controls. |

A file input for a producer configured for UTF-16 little-endian could use this pack manifest entry.

```json
{ "kind": "file", "target": "collector", "paths": ["C:/Logs/*.log"], "charset": "utf-16le" }
```

Multiline patterns, exclusions and timestamps operate on decoded text. The collector identifies complete LF or CRLF records in the selected encoding. Checkpoints and evidence hashes use the original file bytes, including the byte-order mark and line endings. With a live start, a line already in progress is collected when its terminating newline arrives. A partial character or open line remains at its record boundary across restart.

An invalid complete record or conflicting UTF-16 byte-order mark raises a read issue and holds that file's position. Confirm the producer's encoding and correct the input or source file. When changing a producer's encoding, rotate to a new file so the old file can finish under its original policy. For a BOM-less UTF-16 file, set the explicit byte order.

## Permissions

| Action | Permission |
| --- | --- |
| View inputs | `collector_sources:read` |
| Add, edit, enable, disable, remove an input | `collector_sources:manage` |
| Add or change a platform pull input | `pullers:manage` |
| Test a platform pull input | `pullers:test` |
| Choose a destination Index from the list | `indexes:read` |

## Next steps

- [Configure sources](sources.md)
- [Build ingest pipelines](pipelines.md)
- [Install a pack](packs.md)
- [Search in Discover](../analytics/discover.md)
