---
description: "Add telemetry inputs, take a governed source from draft to proven collection, and operate it with pause, quarantine, move and recovery."
tags: [Sources, Data Ingest, Collector, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure sources

A source is one stream of Telemetry that Atlas collects: a Windows Event Log channel on a host, a syslog listener, a log file, an API Atlas polls, an object storage bucket or a Kafka topic. Every source names the runtime that collects it, the ingest pipeline that parses it and the Index it lands in.

Open **Sources** under **Data Ingest** (`/atlas/collector-sources`). The page has five tabs:

| Tab | What it holds |
| --- | --- |
| **Sources** | Governed sources with lifecycle, readiness and health. Select a source to open its operations page (`/atlas/sources/<id>`). |
| **Inputs** | The telemetry inputs that collector Node policies and the platform run, including inputs that packs installed. See [Add a telemetry input](collector-inputs.md). |
| **Pipelines** | Ingest pipelines. See [Build ingest pipelines](pipelines.md). |
| **Event schemas** | Versioned event contracts that pipelines bind to. See [Build ingest pipelines](pipelines.md). |
| **Recovery** | Open **Rollout observation** to inspect a pipeline deployment, or review dead letters. See [Build ingest pipelines](pipelines.md). |

<figure><picture><source srcset="../.gitbook/assets/atlas-collection-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-collection-flow.svg" alt="A source sends records to a collector Node or to the Control Plane; the Indexer applies the ingest pipeline and writes to an Index that Data Views read"></picture><figcaption><p>The collection path. Node-hosted inputs relay through a collector Node; HTTP push and platform pulls run on the Control Plane.</p></figcaption></figure>

## Before you begin

- Atlas is licensed and enabled. See [Before you begin](../get-started/before-you-begin.md).
- `collector_sources:read` to view sources and inputs; `collector_sources:manage` to create, configure, test, activate, pause, quarantine, move, recover or retire them. Platform pull inputs (HTTP pull, object store, Kafka) also need `pullers:manage`. See [Permissions](../reference/permissions.md).
- For Node-hosted inputs: an enrolled Node assigned to a Node Policy that runs the `collector` role. See the [platform Node documentation](/docs/platform/README.md).
- An Index to write to and an Indexer that hosts it. See [Manage Indexes](../data-management/indexes.md) and [Indexers](../data-management/indexers.md).
- For governed sources: an ingest pipeline version and an event schema version. Installing a pack provides both. See [Install a pack](packs.md) and [Build ingest pipelines](pipelines.md).
- For credentials (API tokens, bucket keys, Kafka TLS/SASL): a stored secret and `secrets:manage` to create it.

{% hint style="info" %}
The fastest way to collect a known source is to install its pack. The Windows pack (`windows-security-ingest`) creates one input per Event Log channel, the `windows` Index, the **Windows** Data View, the parsing pipeline and 80 Detection Rules in one step. See [Install a pack](packs.md).
{% endhint %}

## Take a governed source to production

A governed source records its intent first and proves every step before it collects for production.

### Create a draft

1. On the **Sources** tab, select **New source draft**.
2. Under **Identity**, enter the **Source name** (2 to 120 characters) and choose the **Input kind** and **Environment** (**Production**, **Staging**, **Development**, **Test** or **Lab**).
3. Enter the **Operational purpose** (8 to 500 characters): which security decisions depend on this Telemetry.
4. Under **Governance**, choose **Criticality** (**Low**, **Standard**, **High**, **Critical**) and **Sensitivity** (**Public**, **Internal**, **Confidential**, **Restricted**).
5. Optional: under **Operating expectations**, set **Expected cadence** (seconds, 1 to 31,536,000) and **Expected volume per cadence**.
6. Select **Create draft**.

### Configure and test

1. Open the source and select **Configure**.
2. Under **Destination**, choose the **Destination index** and the **Pipeline version**.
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
| Awaiting first event | Configuration and liveness are present; no durable Indexer receipt yet. |
| Awaiting schema evidence | Ingestion is proven; fresh schema conformance evidence is not available yet. |
| Ready | A completed Indexer write proves the source delivered data. |
| Degraded | The collector is offline or its credential is revoked, or unresolved dead letters or schema drift need action. |
| Pausing, Paused, Pause failed | The pause is waiting, done, or rejected by the collector. |
| Quarantining, Quarantined, Quarantine failed | Collection and downstream publication are being withdrawn, are withdrawn, or the collector rejected it. |
| Retiring, Retired, Retirement failed | Collection is ending, has ended, or the collector rejected it. |

**Health** is separate: **healthy**, **degraded** (open issues, parser failures, a blocked, delayed or silent collector), **inactive** (paused or retired) or **unknown**.

## Operate a source

The source operations page has the tabs **Overview**, **Health**, **Data sample**, **Pipeline**, **Dependencies**, **Policy**, **Replay** and **History**. **Configure** and **Activate** (or **Reactivate** for a paused source) sit in the header; **More source actions** holds the rest:

| Action | Effect |
| --- | --- |
| **Pause collection** | Withdraws the source from its collector, keeping configuration, checkpoints and evidence. Resume with **Reactivate**. |
| **Quarantine source** | Withdraws a suspect source from collection and downstream publication. Every record it delivered stays. |
| **Release from quarantine** | Ends the quarantine. The source returns to **Paused**; reactivate it to resume. |
| **Retire source** | Ends collection permanently. History and receipts stay. You confirm by typing the source name. |
| **Move to another collector** | Reassigns an active source to another **Destination collector** in one operation. |
| **Rotate sender credential** | For HTTP push: invalidates the old bearer token and shows a new one once. |
| **Recover source collection** | Inspects the saved checkpoint or delivery and recovers it without discarding collected records. |

Each lifecycle sheet shows a preview with an expiry. If the preview expires, refresh it and confirm again.

### Raise and resolve health issues

On the **Health** tab, select **Raise issue** to record a problem health evaluation did not catch. Choose the **Issue kind** (Data quality, Parsing, Schema drift, Timestamp, Duplication, Volume, Silence, Collection or Integrity), the **Severity** (Info, Warning, High, Critical), a **Root-cause key** such as `parser.timestamp_offset`, and a summary of 10 to 2,000 characters. Open an issue to **Acknowledge issue**, **Waive issue** for a bounded period with a compensating control, or verify recovery.

### Replay retained history

The **Replay** tab replays a bounded window of retained history from the collector. Select **Inspect retained scope**, review the preview (for a Windows source: complete bytes, accessible files, history before the current files), choose **Replay to**, enter the **Operational reason** and select **Start bounded replay**. Replay jobs survive page reloads; **Pause**, **Resume** and **Cancel replay** need a reason of 3 to 500 bytes. Inspection needs an active, paused or degraded source.

## Permissions

| Action | Permission |
| --- | --- |
| View sources, inputs, health, history | `collector_sources:read` |
| Create, configure, test, evaluate, activate, pause, quarantine, release, retire, move, recover, replay | `collector_sources:manage` |
| Add or change a platform pull input (HTTP pull, object store, Kafka) | `pullers:manage` |
| Test a platform pull input | `pullers:test` |
| Select an Index | `indexes:read` |
| Store a credential | `secrets:manage` |

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `ATLAS_SOURCE_NAME_CONFLICT` | A source with this name exists. | Choose another name. |
| `ATLAS_SOURCE_ACTIVATION_STATE_CONFLICT` | Only a tested or paused source can be activated. | Finish testing first. |
| `ATLAS_SOURCE_ACTIVATION_DESTINATION_REQUIRED` | No active destination Index is bound. | Select **Configure** and bind an Index. |
| `ATLAS_SOURCE_ACTIVATION_RUNTIME_UNAVAILABLE` | No eligible collector Node is assigned. | Assign an online collector Node. |
| `ATLAS_SOURCE_ACTIVATION_CONNECTION_EVIDENCE_REQUIRED` | No passing connection test for this version. | Select **Run connection test**. |
| `ATLAS_SOURCE_ACTIVATION_SAMPLE_EVIDENCE_REQUIRED` | No passing sample for this version. | Select **Evaluate sample**. |
| `ATLAS_SOURCE_ACTIVATION_INPUT_COLLISION` | An input with this identity already runs on the Node. | Remove the duplicate input on the **Inputs** tab. |
| `ATLAS_SOURCE_ACTIVATION_PREVIEW_STALE`, `ATLAS_SOURCE_LIFECYCLE_PREVIEW_STALE` | The source changed after the preview. | Refresh the preview and confirm again. |
| `ATLAS_SOURCE_PIPELINE_DESTINATION_MISMATCH` | The pipeline version writes to a different Index. | Bind a pipeline version for the destination Index. |
| `ATLAS_SOURCE_SAMPLE_TOO_LARGE` | The sample exceeds the evaluation bound. | Submit fewer records. |
| `ATLAS_SOURCE_REASSIGNMENT_IN_PROGRESS` | A move is already pending. | Wait for both collectors to acknowledge. |
| `ATLAS_SOURCE_VERSION_CONFLICT` | Someone changed the source meanwhile. | Reload and repeat the change. |

A Windows channel the collector cannot read shows `Access is denied (0x80070005)` in input health. Run the collector as Local System or add its account to the local Event Log Readers group.

## Next steps

- [Add a telemetry input](collector-inputs.md)
- [Build ingest pipelines](pipelines.md)
- [Install a pack](packs.md)
- [Manage Indexes](../data-management/indexes.md)
