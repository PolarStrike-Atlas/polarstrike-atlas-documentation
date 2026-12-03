---
description: "Find the records a parsing pipeline could not parse, group them by source, pipeline or error, fix the pipeline, replay the records through the new version, and follow or cancel a parser rollout."
tags: [Failed events, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-28"
updatedAt: "2026-11-29"
---

# Fix failed events

A failed event is a record a parsing pipeline could not process: a format it did not expect, a field it could not convert, or a processor error. The record is kept in the failed events Index under its retention and access policy, and Atlas lists safe evidence about it. Once you fix the pipeline, you replay the records through the new parser version.

Open **Collection** under **Data Ingest** and select the **Failed events** tab (`/atlas/collector-sources?tab=failed-events`). It lists the failed records, one row each or grouped, with replay. The **Parser rollouts** tab beside it (`?tab=rollouts`) lists each rollout of a new parser version to the Indexers, the usual cause of a change in failures.

<figure><picture><source srcset="../.gitbook/assets/atlas-failed-events-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-failed-events.png" alt="The Failed events tab of Collection with failed records grouped by error, showing each group's failed events, records and unresolved count"></picture><figcaption><p>Failed events grouped by error.</p></figcaption></figure>

## Before you begin

- Your role grants `pipelines:read`; without it the **Failed events** and **Parser rollouts** tabs are not shown. Replay needs `pipelines:replay`. Cancelling a parser rollout needs `pipelines:deploy`. See [Permissions](../reference/permissions.md).
- To choose a quarantine Index for replayed records, `indexes:read`.
- To fix a pipeline: `packs:manage` to configure or upgrade the pack that ships it, or to install a new version of a custom pack. See [Upgrade, roll back or remove a pack](pack-lifecycle.md) and [Build a custom pack](build-a-custom-pack.md).

## Read the failed events

The list opens filtered to **Unresolved** records, most recent failure first.

| Column | Meaning |
| --- | --- |
| **Pipeline** | The pipeline the record failed under. A pack-owned pipeline reads as its pack's name and version, for example `Windows v1.9.1`. **Uninstalled pack** names a pipeline whose pack is gone, and **Unattributed** a record with no pipeline. |
| **Source** | The source that delivered it, **Removed source**, or **Not recorded**. |
| **Index** | The destination Index. |
| **Processor** | The processor that failed, or **Pipeline** when the failure was not in one processor. |
| **Failure** | The failure text. |
| **Occurrences** | How many times the same record failed. |
| **State** | **Unresolved**, **Resolved** or **Ignored**. |
| **Last seen** | The last failure. |

Narrow the list:

- **Search failed events** matches a pipeline, Index or failure text.
- The **State** checklist chooses **Unresolved**, **Resolved** and **Ignored**.
- The **Pipeline** filter lists the pipelines the failed events name, each with its count.
- Select the **Pipeline**, **Occurrences** or **Last seen** header to sort. The Control Plane filters, sorts and pages the list.

A link with `?pipeline=<pipeline id>` opens the tab filtered to that pipeline.

### Group the failed events

Open the **Group by** filter and choose **Source**, **Pipeline** or **Error**. The Control Plane counts every matching record, so a group's numbers are exact.

| Column | Meaning |
| --- | --- |
| **Source**, **Pipeline** or **Error** | The group. Errors are grouped by their failure text with whitespace collapsed. |
| **Index** (or **Where**, grouped by error) | Where the group's records were going. |
| **Failed events** | The number of failures in the group. |
| **Records** | The number of distinct records. |
| **Unresolved** | The records still unresolved. |
| **Last failure** | The most recent failure. |

At most the 500 largest groups are listed. When there are more, the list says **The 500 largest of** the total **groups. Search or filter to reach the rest.**

Select a group to open it. The sheet lists the group's records with the same columns and filters, paged by the Control Plane. **Replay all** replays the whole group in one batch; **Open source**, under **More actions** of a source group, opens that source's operations page.

### Open a failed event

Select a record to open the **Failed event** sheet:

| Section | What it shows |
| --- | --- |
| **Failure evidence** | **State**, **Pipeline**, **Index**, **Reason**, **Failed processor**, **Occurrences**, **Last seen** and **First seen**. |
| **Safe preview** | The record's fields, with sensitive values hidden. |
| **Replay boundary** | The raw record stays under Indexer retention and access policy; replay uses only these evidence coordinates and never copies the payload into the Control Plane. |

## Fix the pipeline

Replay runs the records through a parser version you choose, so publish the fix first:

| The pipeline belongs to | Fix it with |
| --- | --- |
| A catalog or imported pack | **Upgrade** to a version that parses the records, or change its parameters with **Configure**. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| A custom pack | **Edit in pack builder** on the installed pack, correct the processors under **Parsing**, check the samples in **Live preview**, and install the new version. See [Build a custom pack](build-a-custom-pack.md). |

Installing or upgrading the pack rolls the new parser version out to the Indexers. Follow it on the **Parser rollouts** tab. See [Follow a parser rollout](#follow-a-parser-rollout).

## Replay one failed event

1. Open the record and select **Replay after a fix**. **Prepare bounded replay** opens with **Failed under** (the version it failed under) and **Replay scope** (**1 retained evidence item**).
2. Choose the **Target parser version**: an immutable version of the record's pipeline.
3. Choose the **Destination policy**:
   - **Quarantine for review (recommended)** writes the result to a **Quarantine Index** you choose. The list leaves out the failed events Index and the record's original Index.
   - **Original destination index** writes it to the Index the record was going to.
4. Enter the **Reason**, at least 3 characters. It is stored with the replay plan and you.
5. Select **Prepare review**. The Indexer that retains the record previews the replay without storing anything, and the sheet shows the target parser, destination, retention, access policy, retaining Indexer and the output shape.
6. Select **Run bounded replay**. When it finishes, the footer reads **Durable receipt recorded** and the sheet shows the write result.

**Detection evaluation** and **Notifications** stay **Suppressed** for a replay. Changing any choice after the review clears it, so you review again before running.

## Replay many failed events

1. Select up to 25 records of one pipeline, in the list or in a group, then select **Replay selected**. For a group of one pipeline with at most 25 records, select **Replay all** instead.
2. In **Replay** followed by the count, choose the **Target parser version** and the **Destination policy**, and enter a **Reason** of 3 to 500 characters.
3. Select **Preview** followed by the number of items. Each record is previewed on the Indexer that retains it. The **Review** column shows the disposition and destination, or the refusal code.
4. Select **Replay** followed by the number of reviewed events. Only reviewed records run, each bound to its own reviewed scope. The **Outcome** column shows each result, and the footer counts completed and refused records.

**Replay selected** and **Replay all** are unavailable, with the reason, when the selection spans several pipelines or includes records with no pipeline (**Select failed events of one pipeline.**), or holds more than 25 records (**Select at most 25 failed events per batch.**).

## Follow a parser rollout

The **Parser rollouts** tab lists each rollout, most recently updated first.

| Column | Meaning |
| --- | --- |
| **Pipeline** | The pipeline, named after its pack. |
| **Index** | The Index it parses. |
| **State** | **Pending observation**, **Awaiting targets**, **Completed**, **Failed** or **Cancelled**. |
| **Target** | The parser version being rolled out, for example `v3`. |
| **Observed** | The Indexers that report the version, out of those assigned. |
| **Failed** | The Indexers that failed to apply it. |
| **Updated** | The last change. |

Search with **Search parser rollouts** (pipeline, Index or reason) and filter with the **State** checklist. A link with `?rollout=<rollout id>` opens that rollout.

Select a rollout to open **Parser rollout of** followed by the pipeline. It shows the **Rollout coordinate**, the **Target observation** (**Assigned**, **Observed**, **Failed**), the **Indexer observations** with each Indexer's observed version and effective digest, and the **Audit evidence** (reason, requester, start and completion).

### Cancel a parser rollout

1. Open the rollout and select **Cancel rollout** under **More actions**. Only a rollout that is still **Awaiting targets** or **Pending observation** can be cancelled; use a rollback for a finished one.
2. Enter the **Reason (recorded with the cancellation and its revert)**, 3 to 500 characters.
3. Select **Cancel rollout**, or **Keep rollout** to leave it running.

If an earlier version was active, a revert rollout restores it on every eligible Indexer. If this was the pipeline's first activation, the Index stops receiving the parser and the version returns to candidate review; records keep arriving and are stored unparsed.

## Permissions

| Action | Permission |
| --- | --- |
| View failed events, groups and parser rollouts | `pipelines:read` |
| Replay one or many failed events | `pipelines:replay` |
| Cancel a parser rollout | `pipelines:deploy` |
| Choose a quarantine Index | `indexes:read` |
| Fix a pack's pipeline | `packs:manage` |

## Troubleshooting

| Symptom or code | Cause | What to do |
| --- | --- | --- |
| **Replay requires evidence attributed to a pipeline.** | The record names no pipeline (**Unattributed**). | Replay needs a pipeline's parser versions, so this record cannot be replayed. |
| **No Indexer currently reports retaining this record.** | No online Indexer holds the record. | Bring the Indexer back online, or accept that the record cannot be replayed. |
| **This legacy failure does not prove that its original pre-pipeline record was preserved.** | The record failed before raw records were preserved. | It cannot be replayed. |
| `PIPELINE_REPLAY_EVIDENCE_UNAVAILABLE` | The original record was not preserved, or its digest is missing. | It cannot be replayed. |
| `PIPELINE_REPLAY_RETAINING_INDEXER_UNAVAILABLE` | The Indexer that retains the record does not answer. | Retry when it is online. |
| `PIPELINE_REPLAY_BATCH_INVALID` | No record, a duplicate, or more than 25 records are in the batch. | Select 1 to 25 records. |
| `PIPELINE_REPLAY_QUARANTINE_INDEX_REQUIRED` | Quarantine replay has no Quarantine Index. | Choose a Quarantine Index. |
| `PIPELINE_REPLAY_DESTINATION_IS_DEAD_LETTER` | The destination is the failed events Index. | Choose another Index. |
| `PIPELINE_REPLAY_PREVIEW_STALE`, `PIPELINE_REPLAY_SCOPE_STALE` | The record or its plan changed after the review. | Review the replay again. |
| `PIPELINE_ROLLOUT_NOT_CANCELLABLE` | The rollout already finished. | Roll the pack back to an earlier revision instead. |
| `PIPELINE_ROLLOUT_SUPERSEDED` | A newer rollout replaced this one. | Open the newer rollout. |

## Next steps

- [Configure sources](sources.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Search events in Discover](../analytics/discover.md)
