---
description: "Read what is sending data on the Collection page, take a governed source from draft to proven collection, send events to an HTTP collector, and operate a source with pause, quarantine, move and recovery."
tags: [Sources, Data Ingest, Collector, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-29"
---

# Configure sources

A source is one stream of Telemetry that Atlas collects: a Windows Event Log channel on a host, a syslog listener, a log file, an API Atlas polls, an object storage bucket, a Kafka topic or an outside system that pushes events over HTTP. Every source names the runtime that collects it, the parsing pipeline that parses it and the Index it lands in.

Open **Collection** under **Data Ingest** (`/atlas/collector-sources`). The page has five tabs, each with one list:

| Tab | What it holds |
| --- | --- |
| **Sources** | Every governed source, with its readiness, health and destination Index. |
| **Inputs** | What packs and Node Policies collect. See [Add a telemetry input](collector-inputs.md). |
| **HTTP collectors** | The endpoints outside systems send events to. |
| **Failed events** | Records a parsing pipeline could not parse, with replay. See [Fix failed events](fix-failed-events.md). |
| **Parser rollouts** | Each parser version being rolled out to the Indexers. |

Parsing pipelines and event schemas are authored in packs, not on this page. A pack ships its pipeline, and the pack builder authors the pipeline and field model of a custom pack. Every pack parser carries its pack's event schema, built from that field model (an open schema when the pack declares no fields), so a source bound to a pack parser passes the schema activation gate. A parser installed before parsers carried a schema gets one on the pack's next upgrade, or on its own shortly after: bind the parser's current version with **Configure source**. See [Install a pack](packs.md) and [Build a custom pack](build-a-custom-pack.md).

{% hint style="info" %}
Older links keep working. A **Recovery** link opens **Failed events**, a **Pipelines** link opens the **Installed** tab of **Packs** and an **Event schemas** link opens the pack builder. The old **HTTP Collectors** page (`/atlas/collectors`) opens the **HTTP collectors** tab.
{% endhint %}

<figure><picture><source srcset="../.gitbook/assets/atlas-collection-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-collection-flow.svg" alt="A source sends records to a collector Node or to the Control Plane; the Indexer applies the ingest pipeline and writes to an Index that Data Views read"></picture><figcaption><p>The collection path. Node-hosted inputs relay through a collector Node; HTTP push and platform pulls run on the Control Plane.</p></figcaption></figure>

## Before you begin

- Atlas is licensed and enabled. See [Before you begin](../get-started/before-you-begin.md).
- `collector_sources:read` to view the source inventory and collection inputs; `collector_sources:manage` to create, configure, test, activate, pause, quarantine, move, recover or retire a source. Platform pull inputs also need `pullers:manage`. `collectors:read` shows the **HTTP collectors** tab and `collectors:manage` changes it. `pipelines:read` shows **Failed events** and **Parser rollouts**. See [Permissions](../reference/permissions.md).
- For Node-hosted inputs: an enrolled Node assigned to a Node Policy that runs the `collector` role. See the [platform Node documentation](/docs/platform/README.md).
- An Index to write to and an Indexer that hosts it. See [Manage Indexes](../data-management/indexes.md) and [Manage Indexers](../data-management/indexers.md).
- For a governed source: a parsing pipeline version for its destination Index. Installing a pack provides it. See [Install a pack](packs.md).
- For credentials (API tokens, bucket keys, Kafka TLS/SASL): a stored secret and `secrets:manage` to create it.

{% hint style="info" %}
The fastest way to collect a known source is to install its pack. The Windows pack (`windows-security-ingest`) creates one input per Event Log channel, the `windows` Index, the **Windows** Data View, the parsing pipeline and its Detection Rules in one step. For a source no pack covers, build your own pack. See [Install a pack](packs.md) and [Build a custom pack](build-a-custom-pack.md).
{% endhint %}

## Read the tabs

The page shows the tabs you have access to. If you can read none of them, it shows **Source access required**.

### Sources

Each governed source with its readiness, health and destination Index.

| Column | Meaning |
| --- | --- |
| **Source** | The source name. Select it to open the source operations page (`/atlas/sources/<id>`). |
| **Type** | The input kind, for example **HTTP push**, **Windows event log** or **Syslog (TCP)**. |
| **Receives at** | For HTTP push, the Control Plane endpoint `POST <control-plane>/api/v1/source-ingest`, marked **(no credential issued)**, **(credential revoked)** or **(switched off)** when it cannot receive. For other kinds, the runtimes that collect it, or **Not placed on a runtime yet**. |
| **Lifecycle** | Draft, testing, ready, active, paused, quarantined or retired. |
| **Readiness** | The evidence state. See [Readiness states](#readiness-states). |
| **Health** | Healthy, degraded, inactive or unknown. |
| **Instances** | The number of runtime instances. |
| **Destination** | The bound Index, or **Not bound**. |
| **Observed** | When health was last observed. |

Type in **Search sources** to match a name or destination Index. Narrow the list with the **Lifecycle**, **Readiness** and **Type** checklists. The Control Plane searches, filters, sorts and pages the list; select a sortable header to sort it.

### Inputs

What packs and Node Policies collect: Windows Event Log channels, files, syslog listeners and journald on Nodes, and APIs pulled on a schedule. You add inputs by installing a pack or building one in the pack builder, and you change existing inputs here. See [Add a telemetry input](collector-inputs.md).

### HTTP collectors

Endpoints an outside system sends events to, with the token in the `Authorization` header. Nothing is pulled from the sender. A pack with an HTTP push input creates the collector and shows its token once.

| Column | Meaning |
| --- | --- |
| **HTTP collector** | The name the pack gave it. |
| **URL** | The address every HTTP collector receives at, `POST <control-plane>/api/v1/source-ingest`. The token never appears in it: the sender presents it as `Authorization: Bearer <token>`. |
| **Destination Index** | The Index every accepted event goes to. |
| **Status** | **Receiving** or **Switched off**. |
| **Last event** | When the last event arrived, or **Nothing received yet**. |

Search with **Search HTTP collectors**, and filter by **Status** and **Index**.

- To create a collector, select **Build a pack**. The pack builder opens with an HTTP push input ready to configure. See [Build a custom pack](build-a-custom-pack.md).
- Select **Switch off** to stop accepting events without removing the endpoint, and **Switch on** to accept them again.
- Select **Delete** to remove an endpoint. Its token stops working immediately and senders using it can no longer send events. A pack that created it keeps it removed on later upgrades. Select several rows and **Delete selected** to remove them together.

## Send events to an HTTP collector

The install result of a pack with an HTTP push input shows the endpoint's token under **Collector token** with the warning **shown once, copy it now**, and a setup snippet. Copy both before you close the sheet; Atlas keeps only a hash of the token.

{% code title="Push records with the token in a header" %}
```bash
curl -X POST "https://<control-plane-host>/api/v1/source-ingest" \
  -H "Authorization: Bearer <collector-token>" \
  -H "Content-Type: application/json" \
  --data-binary @records.json
```
{% endcode %}

The header form also accepts a gzip body with `Content-Encoding: gzip`. The PolarStrike log forwarder (`polarstrike collect`) sends the token this way and compresses every batch.

{% hint style="warning" %}
Senders set up before this release may still put the token in the URL path (`/api/v1/collect/<token>`). That form is still accepted, but a URL is kept by access logs, proxies and shell history, and it accepts no gzip body. Each use records a **Token in URL** warning on the source's **Health** tab: "Token sent in the URL; send it in the header". Move the sender to the header form above, and replace the token if the URL reached logs you do not control. Batches sent with the header start the warning's recovery.
{% endhint %}

| Body | Result |
| --- | --- |
| JSON array | Each element is one record. |
| JSON object | One record. |
| Newline-delimited text | Each non-empty line is one record. A line that is a JSON object is read as an object; any other line becomes `message`. |

Atlas adds `@timestamp` when a record has none, keeps `message` and `severity`, and folds other top-level keys into the record's fields. The Index's parsing pipeline then parses each record. The response returns `accepted` with the number of records taken into custody. A batch is accepted once it is durable, which can be before it is indexed.

| Limit | Value |
| --- | --- |
| Records per request | 10,000 |
| Request size | 25 MiB, including placement metadata, before and after gzip decoding |

{% hint style="danger" %}
The token authorizes writes to the Index. Treat it as a secret. If it is exposed, delete the endpoint: its token stops working immediately. A governed HTTP push source instead rotates its token with **Rotate sender credential**.
{% endhint %}

## Take a governed source to production

A governed source records its intent first and proves every step before it collects for production.

### Create a draft

1. In **Source inventory**, select **New source draft**.
2. Optional: choose an **Integration**. Choosing a pack opens that pack's install sheet instead of a draft; **Custom source** keeps the draft.
3. Under **Identity**, enter the **Source name** (2 to 120 characters) and choose the **Input kind** and **Environment** (**Production**, **Staging**, **Development**, **Test** or **Lab**).
4. Enter the **Operational purpose** (8 to 500 characters): which security decisions depend on this Telemetry.
5. Under **Governance**, choose **Criticality** (**Low**, **Standard**, **High**, **Critical**) and **Sensitivity** (**Public**, **Internal**, **Confidential**, **Restricted**).
6. Optional: under **Operating expectations**, set **Expected cadence** (seconds, 1 to 31,536,000) and **Expected volume per cadence**.
7. Select **Create draft**. The source operations page opens.

A draft is an intent record only. It does not schedule collection, expose secrets or send data to an Indexer.

### Configure and test

1. On the source operations page, select **Configure**.
2. Under **Destination**, choose the **Destination index** and the **Pipeline version**. The list offers the pipeline versions that write to that Index. To author a parsing pipeline, select **Author parsing in the pack builder** on the **Pipeline** tab.
3. Under **Collection runtime**, choose the **Collector node**. For HTTP push, the **Control-plane receiver** is used instead; no Node or Indexer hosts the endpoint.
4. Fill in the **Input policy** for the input kind and the **Initial collection position**: **New records from collector start** or **Earliest retained history**.
5. Enter the **Change reason** and select **Create testing version**. Nothing collects for production yet.
6. Select **Run connection test**. The collector proves it can reach the source.
7. Select **Evaluate sample**, paste **Sample records** and submit. The result shows how many records **Would store**, **Would drop** or **Would quarantine** under the bound pipeline and schema.

### Activate

1. Select **Activate**. The sheet shows a **Deployment preview** and the **Activation gates**: destination, pipeline, schema, runtime, connection test and sample.
2. When **All pre-deployment gates passed** appears, enter the **Activation reason** and confirm.
3. For HTTP push, copy the **Endpoint** and **Bearer token** now. **Store this sender credential now**: only its digest remains after the sheet closes.

The source becomes **Ready** only after an Indexer returns a durable receipt for the first event. Until then it shows **Awaiting first event**.

<figure><picture><source srcset="../.gitbook/assets/atlas-source-operations-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-source-operations.png" alt="A source operations page showing lifecycle, readiness, runtime instances and first-event proofs"></picture><figcaption><p>A source operations page for an active Windows source.</p></figcaption></figure>

## Readiness states

| Readiness | Meaning |
| --- | --- |
| Draft | The intent exists with no configured runtime. |
| Testing | Connection, sample, parser, schema and destination evidence are still being evaluated. |
| Ready for activation | Every gate passed. Activation waits for operator review. |
| Activating | The configuration is assigned and waits for collector acknowledgement. |
| Activation failed | The assigned collector rejected the configuration. |
| Reassigning, Reassignment failed | A move to another collector is waiting, or was rejected. |
| Awaiting first event | Configuration and liveness are present; no durable Indexer receipt yet. |
| Awaiting schema evidence | Ingestion is proven; fresh schema conformance evidence is not available yet. |
| Ready | A completed Indexer write proves the source delivered data. |
| Degraded | The collector is offline or its credential is revoked, or unresolved failed events or schema drift need action. |
| Pausing, Paused, Pause failed | The pause is waiting, done, or rejected by the collector. |
| Quarantining, Quarantined, Quarantine failed | Collection and downstream publication are being withdrawn, are withdrawn, or the collector rejected it. |
| Retiring, Retired, Retirement failed | Collection is ending, has ended, or the collector rejected it. |

**Health** is separate: **healthy**, **degraded** (open issues, parser failures, a blocked, delayed or silent collector), **inactive** (paused or retired) or **unknown**.

## Operate a source

The source operations page has the tabs **Overview**, **Health**, **Data sample**, **Pipeline**, **Dependencies**, **Policy**, **Replay** and **History**. **Configure** and **Activate** (or **Reactivate** for a paused source) sit in the header; **More source actions** holds the rest:

| Action | Effect |
| --- | --- |
| **Rotate sender credential** | For HTTP push: invalidates the old bearer token and shows a new one once. |
| **Recover source collection** | Inspects the saved checkpoint or delivery and recovers it without discarding collected records. |
| **Move to another collector** | Reassigns an active source to another **Destination collector** in one operation. |
| **Pause collection** | Withdraws the source from its collector, keeping configuration, checkpoints and evidence. Resume with **Reactivate**. |
| **Quarantine source** | Withdraws a suspect source from collection and downstream publication. Every record it delivered stays. |
| **Release from quarantine** | Ends the quarantine. The source returns to **Paused**; reactivate it to resume. |
| **Retire source** | Ends collection permanently. History and receipts stay. You confirm by typing the source name. |

A disabled action shows why when you hover it. Each lifecycle sheet shows a preview with an expiry. If the preview expires, refresh it and confirm again.

### Raise and resolve health issues

On the **Health** tab, select **Raise issue** to record a problem health evaluation did not catch. Choose the **Issue kind** (Data quality, Parsing, Schema drift, Timestamp, Duplication, Volume, Silence, Collection or Integrity), the **Severity** (Info, Warning, High, Critical), a **Root-cause key** such as `parser.timestamp_offset`, and a summary of 10 to 2,000 characters. Open an issue to **Acknowledge issue**, **Waive issue** for a bounded period with a compensating control, or verify recovery.

### Replay retained history

The **Replay** tab replays a bounded window of retained history from the collector. Select **Inspect retained scope**, review the preview (for a Windows source: complete bytes, accessible files, history before the current files), choose **Replay to**, enter the **Operational reason** and select **Start bounded replay**. Replay jobs survive page reloads; **Pause**, **Resume** and **Cancel replay** need a reason of 3 to 500 bytes. Inspection needs an active, paused or degraded source.

To reprocess records a parsing pipeline could not parse, use **Failed events** instead. See [Fix failed events](fix-failed-events.md).

## Permissions

| Action | Permission |
| --- | --- |
| View the source inventory, health and history | `collector_sources:read` |
| View collection inputs | `collector_sources:read` or `pullers:read` |
| Create, configure, test, evaluate, activate, pause, quarantine, release, retire, move, recover, replay a source | `collector_sources:manage` |
| Change a platform pull input | `pullers:manage` |
| View HTTP collectors | `collectors:read` |
| Switch an HTTP collector off or on, delete it | `collectors:manage` |
| View **Failed events** and **Parser rollouts** | `pipelines:read` |
| Select an Index | `indexes:read` |
| Store a credential | `secrets:manage` |
| Send events to an HTTP collector | The endpoint token (no user session) |

Without `collectors:manage`, the endpoint actions stay visible with the tooltip **Requires collectors:manage.**

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `ATLAS_SOURCE_NAME_CONFLICT` | A source with this name exists. | Choose another name. |
| `ATLAS_SOURCE_ACTIVATION_STATE_CONFLICT` | Only a tested or paused source can be activated. | Finish testing first. |
| `ATLAS_SOURCE_ACTIVATION_DESTINATION_REQUIRED` | No active destination Index is bound. | Select **Configure** and bind an Index. |
| `ATLAS_SOURCE_ACTIVATION_RUNTIME_UNAVAILABLE` | No eligible collector Node is assigned. | Assign an online collector Node. |
| `ATLAS_SOURCE_ACTIVATION_CONNECTION_EVIDENCE_REQUIRED` | No passing connection test for this version. | Select **Run connection test**. |
| `ATLAS_SOURCE_ACTIVATION_SAMPLE_EVIDENCE_REQUIRED` | No passing sample for this version. | Select **Evaluate sample**. |
| `ATLAS_SOURCE_ACTIVATION_INPUT_COLLISION` | An input with this identity already runs on the Node. | Remove the duplicate on the **Inputs** tab. |
| `ATLAS_SOURCE_ACTIVATION_PREVIEW_STALE`, `ATLAS_SOURCE_LIFECYCLE_PREVIEW_STALE` | The source changed after the preview. | Refresh the preview and confirm again. |
| `ATLAS_SOURCE_PIPELINE_DESTINATION_MISMATCH` | The pipeline version writes to a different Index. | Bind a pipeline version for the destination Index. |
| `ATLAS_SOURCE_SAMPLE_TOO_LARGE` | The sample exceeds the evaluation bound. | Submit fewer records. |
| `ATLAS_SOURCE_REASSIGNMENT_IN_PROGRESS` | A move is already pending. | Wait for both collectors to acknowledge. |
| `ATLAS_SOURCE_VERSION_CONFLICT` | Someone changed the source meanwhile. | Reload and repeat the change. |
| `ATLAS_SOURCE_INGEST_CREDENTIAL_REQUIRED`, `ATLAS_SOURCE_INGEST_CREDENTIAL_INVALID` | A push to `/api/v1/source-ingest` has no `Authorization: Bearer` header, or the token is not a 48-character token. | Send the token in the header. |
| `COLLECTOR_TOKEN_INVALID` | The token is wrong, or its endpoint was deleted. | Use the token the install result showed. A deleted endpoint stays removed on later upgrades of its pack. |
| `COLLECTOR_NO_RECORDS` | The body contained no records. | Send at least one record. |
| `COLLECTOR_BODY_INVALID` | The body is neither JSON nor UTF-8 text. | Send JSON or UTF-8 lines. |
| `COLLECTOR_RECORD_INVALID` | A record has an ambiguous shape that would overwrite a value, for example a `fields` key that is not an object. | Rename the conflicting key. |
| `COLLECTOR_BODY_TOO_LARGE` | More than 10,000 records or more than 25 MiB. Nothing was accepted. | Split the batch. |
| `COLLECTOR_ENCODING_UNSUPPORTED`, `COLLECTOR_GZIP_INVALID` | The `Content-Encoding` is not `identity` or `gzip`, names more than one encoding, or the gzip body does not decode. | Send one supported encoding with a valid body. |
| `COLLECTOR_DECODER_BUSY` | Too many gzip bodies are being decoded at once. | Keep the batch and retry. |
| `ATLAS_SOURCE_HTTP_PUSH_RECEIVER_UNAVAILABLE` | The endpoint's destination is no longer assigned. | Check that the Index still exists. |
| (HTTP 503) | Durable intake is unavailable or full. | Keep the batch and retry later. |

A Windows channel the collector cannot read shows `Access is denied (0x80070005)` in input health. Run the collector as Local System or add its account to the local Event Log Readers group.

## Next steps

- [Add and manage telemetry inputs](collector-inputs.md)
- [Fix failed events](fix-failed-events.md)
- [Install a pack](packs.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Manage Indexes](../data-management/indexes.md)
