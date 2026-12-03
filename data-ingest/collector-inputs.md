---
description: "Add telemetry inputs with a pack, the pack builder or a Node Policy, then review, edit, test, switch off or remove them on the Inputs tab of Collection."
tags: [Sources, Collector, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-29"
---

# Add and manage telemetry inputs

A telemetry input is one thing a collector reads: a log file, an Event Log channel, a syslog listener, the systemd journal, the macOS unified log, an API, a bucket or a Kafka topic. Inputs live in a Node Policy's Atlas collector role, or on the platform for pull inputs. Every input you have appears on the **Inputs** tab of **Collection** (`/atlas/collector-sources?tab=inputs`), where you review and change it. For a governed source with test and activation evidence, see [Configure sources](sources.md).

## Before you begin

- `collector_sources:read` (or `pullers:read`) to view inputs; `collector_sources:manage` to edit, switch off, switch on or remove a Node-hosted input. Platform pull inputs (HTTP API poll, object store, Kafka topic) need `pullers:manage`. See [Permissions](../reference/permissions.md).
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
| `puller` | HTTP API poll | Platform (the Control Plane fetches it) or a collector Node |
| `object_store` | Object store (S3/GCS/Azure) | Platform or a collector Node |
| `kafka` | Kafka topic | Platform or a collector Node |

An HTTP collector is not a collection input: an outside system sends to it. It is listed on the **HTTP collectors** tab. See [Configure sources](sources.md#http-collectors).

## Add an input

Choose the path that fits the input:

| Path | Use it for |
| --- | --- |
| **Install source pack** on the **Inputs** tab | A source a catalog pack covers. The picker lists the catalog packs that declare inputs, with their input count and **Installed** for packs you already have. Choosing one opens its install sheet. See [Install a pack](packs.md). |
| **Build a pack** on the **Inputs** tab | A source no catalog pack covers. The pack builder authors the inputs together with their parsing pipeline, field model, Index and content. See [Build a custom pack](build-a-custom-pack.md). |
| The Node Policy editor | An input added straight to a Node Policy, without a pack. See [Add an input in a Node Policy](#add-an-input-in-a-node-policy). |

When the tab is empty it reads **No collection inputs** and offers **Build a pack**.

### Add an input in a Node Policy

The Atlas section of the Node Policy editor (**Infrastructure**, **Nodes**, **Policies** tab) holds the collector role's settings.

1. Open the Node Policy that runs the `collector` role and open its Atlas section.
2. Under **Inputs**, select **Add input**.
3. Enter the **Input name**, choose the **Kind** and fill in its connection setting, for example **Path or glob** (`/var/log/nginx/*.log`), **Listen address** (`0.0.0.0:5514`) or **Event Log channel** (`Security`, `Microsoft-Windows-Sysmon/Operational`).
4. Enter the **Target Index** and, optionally, the **Source type**.
5. Publish the policy. The assigned Nodes pick up the input when they apply the new revision.

The same section sets how the role reads and delivers:

| Setting | Meaning |
| --- | --- |
| **Read interval (seconds)** | How often collectors read their inputs, from 1 to 3,600. |
| **When the spool is full** | **Drop oldest (keep newest telemetry)** evicts the oldest buffered segments; **Pause inputs (lose nothing buffered)** stops reading until the spool drains. |
| **Node read cap (KiB/s)** | Aggregate read rate across every input on the Node. `0` means unlimited. |
| **Pack input templates** | Inputs a pack contributes as templates, with their parameter overrides. |

A Node Policy can hold several product roles at once. The same Node can run the Atlas `collector` role next to the Frontier `gateway`, Keystone `scanner`, Breaker `breaker` or Polaris `executor` role. See [Working with other products](../working-with-other-products.md).

## Review the inputs

<figure><picture><source srcset="../.gitbook/assets/atlas-collection-inputs-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-collection-inputs.png" alt="The Collection inputs section of the Sources tab listing the Windows pack inputs with their type, placement, Node Policy, Index and status"></picture><figcaption><p>Collection inputs with the inputs the Windows pack installed on a collector Node Policy.</p></figcaption></figure>

| Column | Meaning |
| --- | --- |
| **Source** | The input name. |
| **Type** | The input kind. |
| **Runs on** | **Collector** or **Platform**. |
| **Policy** | The Node Policy that runs a collector input. |
| **Origin** | Where it reads from: a path, a listen socket, a channel or a URL. |
| **Index** | The destination Index. |
| **Status** | **Enabled** or **Disabled**. |
| **Last run**, **Health** | For platform inputs, the last run and **ok**, **error** or **not run yet**. Collector inputs show **Not tracked** here; each Node reports their activity on its own page. |

Search with **Search collection inputs**, and filter by **Type**, **Policy** (when more than one collector policy exists), **Runs on** and **Status**.

If a Node Policy has unpublished edits, the section shows **Unpublished edits in** followed by the policy names. Publish or discard them in Node Policies before you change those inputs.

## Change an input

Select a row to open the input sheet. It shows the **Source coordinate** (placement, status, input kind, origin, destination Index), **Operational evidence** and, for an adapter, its **Adapter policy**.

- Select **Edit input** to change it. The sheet is titled **Edit** followed by the name. The name, type and placement are fixed; change the **Connection**, the **Collection policy** and the **Destination index**, then select **Save changes**.
- Under **More actions**, select **Test parsing**, **Disable** or **Enable**, or **Remove**. Removing an input leaves its indexed events in place; Nodes stop the input when they apply the new policy.
- For a platform pull input, **More actions** also offers **Migrate to a collector**, which moves collection from the Control Plane to a collector Node. Once migrated, the row reads **View migration** and the source owns collection.

The same actions are on each row: **Edit**, **Disable** or **Enable**, and **Remove**. A disabled action names the reason, for example **Requires collector_sources:manage.** or **Publish or discard the pending draft of** a policy **before changing its inputs.**

### Collection policy settings

Open **Advanced (sourcetype, event-time, multiline, filters, enrichment)** in the **Collection policy** section of a Node-hosted input:

| Setting | Use |
| --- | --- |
| **Source type** | Blank means `atlas.collector.<name>`. |
| **Preserve raw event**, **Start at end of file** | Keep the raw record; for a file, begin at its current end. |
| **Extract event time** | Read the event time with a **Timestamp format**, **Timestamp regex** and **Timestamp timezone** instead of the ingest time. |
| **Multiline events** | Group lines with a **Multiline pattern**, **Multiline negate**, **Multiline max lines** and **Multiline timeout ms**. |
| **File encoding** | The character encoding of a file input. See [Set the encoding of a file input](#set-the-encoding-of-a-file-input). |
| **Excluded file pattern**, **Excluded event pattern** | Skip matching files or drop matching events. |
| **Ignore older than**, **Rotation drain** | Skip old files; keep reading a rotated file for a while. |
| **Read throttle** | A per-input read rate. |
| **Journald max priority** | The highest journald priority collected. |

For a platform pull input, an edit that changes the source coordinate, extraction, initial position or destination needs **Begin a new collection generation and reset its checkpoint**. Existing indexed records remain. Leave it off for credential rotation, renaming or schedule changes. **Test fetch**, under **More actions**, checks an HTTP API poll before you save.

## Test parsing

Select **Test parsing** in the toolbar, or on an input, to run sample lines through an Index's active ingest pipeline without storing anything.

1. Choose the **Index**.
2. Paste **Sample events (one per line)**.
3. Select **Run test**. The result shows the parsed fields and routing.

**Test parsing** appears when you can read Indexes. Running it needs `pipelines:simulate`; without it the button reads **Parser simulation is unavailable in this scope.** The install result of a pack links here with **Test parsing on the Sources page**.

## Set the encoding of a file input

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
| View inputs | `collector_sources:read` or `pullers:read` |
| Edit, enable, disable or remove a Node-hosted input | `collector_sources:manage` |
| Edit, enable, disable or remove a platform pull input | `pullers:manage` |
| Migrate a platform pull input to a collector | `collector_sources:manage` and `pullers:manage` |
| Run **Test parsing** | `indexes:read` and `pipelines:simulate` |
| Install a source pack, or a pack from the pack builder | `packs:manage` |
| Add an input in a Node Policy | Node Policy management |

## Next steps

- [Configure sources](sources.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Install a pack](packs.md)
- [Search events in Discover](../analytics/discover.md)
