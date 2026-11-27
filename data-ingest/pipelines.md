---
description: "Create an ingest pipeline version, simulate it against a sample, roll it out to Indexers, and recover failed records from dead letters."
tags: [Pipelines, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Build ingest pipelines

An ingest pipeline turns raw records into searchable fields before they are written to an Index. Each pipeline binds to one destination Index. Its definitions are immutable versions: you create a candidate, simulate it against a sample, then roll it out to the Indexers that host the Index. The previous version stays in history for rollback.

Open **Sources** under **Data Ingest** and select the **Pipelines**, **Event schemas** or **Recovery** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-pipeline-stages-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-pipeline-stages.svg" alt="A raw record passes routing rules, a processor chain and OCSF normalization, then lands in the Index or the dead-letter Index"></picture><figcaption><p>The stages a pipeline applies to every record, in order.</p></figcaption></figure>

## Before you begin

- `pipelines:read` to view pipelines, schemas and recovery evidence; `pipelines:author` to create pipelines, versions and schemas; `pipelines:simulate` to simulate; `pipelines:deploy` to roll out or roll back; `pipelines:replay` to reprocess dead letters. See [Permissions](../reference/permissions.md).
- A destination Index. See [Manage Indexes](../data-management/indexes.md).
- An Indexer that hosts the Index. Rollouts target Indexers. See [Indexers](../data-management/indexers.md).
- Sample records from the source. See [Configure sources](sources.md).

{% hint style="info" %}
Packs ship their own pipelines, marked **Source pack** in the **Origin** column. The Windows pack's `pipelines/windows.json` parses every Event Log channel into `winlog.*` and normalized fields. A pack-owned pipeline changes only through the pack; see [Install a pack](packs.md).
{% endhint %}

## Create a pipeline

1. On the **Pipelines** tab, select **New pipeline**.
2. Under **Identity**, enter the **Name** (for example `Windows security events`), choose the **Destination Index**, add a **Description** and optionally an **Event schema**.
3. Under **Routing**, select **Add rule** for each ordered StrikeQL condition evaluated against the raw record. Each rule has **When** and an **Action**: **Drop**, **Route to Index**, **Set field** or **Tag field**. Without rules every record continues to the processor chain.
4. Under **Processor chain**, select **Add processor** and choose a **Processor type**. Use **Move up** and **Move down** to order them.
5. Optional: under **OCSF normalization**, turn on **Normalize to OCSF**, choose the **Event class** (for example **Authentication**) and **Activity ID**, turn on **Build OCSF observables**, and add **Field mappings**.
6. Under **Failure policy**, choose the **Disposition**: **Send to dead-letter Index** (choose the **Dead-letter Index**) or **Drop without storage**.
7. Under **Change control**, enter the **Reason**, then select **Create candidate**.

### Processor types

| Processor | Use |
| --- | --- |
| JSON, Key/value, CEF, LEEF, Syslog, Windows Event | Parse a structured format. |
| Dissect | Split by a pattern such as `%{timestamp} %{level} %{message}`. |
| Grok | Match patterns such as `%{IPV4:client_ip} %{WORD:method}`. |
| Date | Parse a timestamp with **Accepted formats** such as `%Y-%m-%dT%H:%M:%S%.fZ`. |
| Rename field, Set value, Remove fields | Shape fields. |
| Lowercase, Uppercase, Search and replace, Split value, Convert type | Normalize values. |
| GeoIP | Add location fields for an IP address field. |
| Fingerprint | Hash fields into a stable identifier. |
| Redact | **Hash**, **Mask** or **Drop field** for sensitive values. |

## Simulate and roll out a version

1. Open the pipeline. The detail shows **Active** and **Candidate** versions and the **Version history**.
2. Select **Simulate candidate**. Paste the **Sample manifest** and select **Run simulation**. The run writes no Telemetry, metrics, detections or dead letters. The **Comparison** lists **Changed records**, **New failures** and **Fixed failures** against the active definition.
3. Select **Preview rollout**. The sheet lists the **Indexer targets**, the evidence and any blockers.
4. Enter the **Reason** (at least 3 characters) and confirm. The rollout receipt records the reason and you.

To return to an earlier version, select **Prepare rollback to version** in **Version history**, then confirm the rollback the same way.

| Pipeline state | Meaning |
| --- | --- |
| No executable version | The pipeline has neither an active nor a candidate version. |
| Candidate only | The candidate must be evaluated before its first rollout. |
| Active | The active immutable definition is materialized for Indexers. |
| Active with candidate | The active version serves while a candidate awaits evaluation. |
| Retired | History is kept; no definition is active. |

The **State** filter groups pipelines as **Healthy** or **Needs attention**. A draft pipeline that was never rolled out can be removed with **Delete draft**.

## Define an event schema

An event schema is a versioned contract that pipeline candidates bind to.

1. On the **Event schemas** tab, select **New schema**.
2. Enter the **Name** (for example `OCSF authentication event`), choose the **Compatibility** (**Backward**, **Forward**, **Full** or **None**) and a **Description**.
3. Choose whether to **Allow undeclared fields**.
4. Under **Contract fields**, select **Add field** for each **Field path** (for example `actor.user.name`), with **Type** and **Format**.
5. Save, then activate the version. Select **New version** later to change the contract.

### Review schema drift

When Indexers observe records that do not match the bound schema, the pipeline shows drift. Select **Review schema drift**. Each replica reports **Unobserved**, **Conformant**, **Incomplete**, **Drifted** or **Divergent**, with missing fields, unexpected fields and type mismatches. Record a decision with a note of 3 to 2,000 characters:

- **Expected**: the observed shape is accepted for this parser version.
- **Schema change required**: publish a new event schema version.
- **Parser fix required**: create and roll out a corrected pipeline version.

## Recover failed records

The **Recovery** tab has two views.

| View | States |
| --- | --- |
| **Rollout observation** | **Pending observation**, **Awaiting targets**, **Completed**, **Failed**, **Cancelled** |
| **Dead letters** | **Unresolved**, **Resolved**, **Ignored** |

To reprocess dead letters, select up to 25 records and select **Reprocess selected**, or open one record to **Prepare bounded replay**. Choose the **Target parser version** and the **Destination policy**: **Quarantine for review (recommended)** into a **Quarantine Index**, or the **Original destination index**. Enter a reason of at least 3 characters. The replay runs a no-store preview first; detection evaluation and notifications stay off.

## Permissions

| Action | Permission |
| --- | --- |
| View pipelines, schemas, rollouts, dead letters | `pipelines:read` |
| Create a pipeline, version or event schema; delete a draft; record a drift decision | `pipelines:author` |
| Simulate a candidate | `pipelines:simulate` |
| Roll out, activate or roll back | `pipelines:deploy` |
| Reprocess dead letters | `pipelines:replay` |

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `PIPELINE_DEFINITION_INVALID` | A processor or routing rule is invalid. | Correct the definition and create the candidate again. |
| `PIPELINE_DEFINITION_TOO_LARGE` | The definition exceeds 256 KiB. | Reduce the definition, for example fewer event templates or mappings. |
| `PIPELINE_EVALUATION_REQUIRED` | The candidate has not been simulated. | Select **Simulate candidate**. |
| `PIPELINE_EVALUATION_NEW_FAILURES` | The simulation found records that newly fail. A rollout is blocked until the newest simulation reports zero new failures. | Fix the candidate, create a new version and simulate again. |
| `PIPELINE_EVALUATION_STALE` | The active version changed after the simulation. | Simulate again. |
| `PIPELINE_ROLLOUT_PREVIEW_STALE`, `PIPELINE_ROLLOUT_TARGET_CHANGED` | Indexer targets changed after the preview. | Preview the rollout again. |
| `PIPELINE_VERSION_ALREADY_ACTIVE` | The version is already active. | No action needed. |
| `PIPELINE_SCHEMA_VERSION_NOT_ACTIVE` | The bound schema version is not active. | Activate the schema version first. |
| `PIPELINE_PACK_OWNED` | The pipeline belongs to an installed pack. | Change it through the pack. |
| `PIPELINE_ACTIVATED` | A draft that was rolled out cannot be deleted. | Keep it in history. |
| `PIPELINE_REPLAY_BATCH_INVALID` | No record, a duplicate, or more than 25 dead letters are selected. | Select 1 to 25 records. |
| `PIPELINE_REPLAY_QUARANTINE_INDEX_REQUIRED` | Quarantine replay has no Quarantine Index. | Choose a Quarantine Index. |
| `PIPELINE_REPLAY_DESTINATION_IS_DEAD_LETTER` | The replay destination is the dead-letter Index. | Choose another Index. |

## Next steps

- [Configure sources](sources.md)
- [Manage Indexes](../data-management/indexes.md)
- [Search in Discover](../analytics/discover.md)
- StrikeQL reference: [/docs/strikeql](/docs/strikeql/README.md)
