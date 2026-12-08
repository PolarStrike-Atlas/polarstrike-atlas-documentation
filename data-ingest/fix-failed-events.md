---
description: "Find the records a parser could not read, group them by source, pipeline or error, fix the parser, replay the records through the fixed version, and follow or cancel a parser rollout."
tags: [Failed events, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-28"
updatedAt: "2026-12-05"
---

# Fix failed events

A failed event is a record a parser could not read: a format it did not expect, a field it could not convert, or a required field that is missing. Atlas keeps the record in a failed events Index under its retention and access policy and lists safe evidence about it. Once you fix the parser, you replay the records through the fixed version.

| You want to | Read |
| --- | --- |
| See which records failed and why | [Find the failed events](#find-the-failed-events) |
| See the evidence of one record | [Open a failed event](#open-a-failed-event) |
| Correct the parser | [Fix the parser](#fix-the-parser) |
| Run one record through the fixed parser | [Replay one failed event](#replay-one-failed-event) |
| Run up to 25 records at once | [Replay many failed events](#replay-many-failed-events) |
| See whether the Indexers run the new parser | [Follow a parser rollout](#follow-a-parser-rollout) |

## Find the failed events

<figure><picture><source srcset="../.gitbook/assets/atlas-data-failed-events-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-failed-events.webp" alt="The Failed events tab: five unresolved failed events with their pipeline, source, Index, processor, failure, occurrences, state and last seen, and the search, State, Group by and Pipeline filters"></picture><figcaption><p>Failed events are records a parser could not read, kept until someone replays or resolves them.</p></figcaption></figure>

Open **Collection** under **Data Ingest** and select the **Failed events** tab. The list opens on **Unresolved** records, the most recent failure first.

1. **Search failed events**: finds records by pipeline, Index, failure text or evidence.
2. **State**: **Unresolved**, **Resolved** or **Ignored**. Choose one or more.
3. **Every failed event**: lists one row per record. Choose **Grouped by source**, **Grouped by pipeline** or **Grouped by error** to count the records instead. See [Group the failed events](#group-the-failed-events).
4. **Pipeline**: narrows the list to one pipeline. Each choice shows how many failures it has.
5. **Failure**: what went wrong, in the parser's words. Select a row to open the record.

The check box at the start of each row selects records to replay together. See [Replay many failed events](#replay-many-failed-events).

| Column | What it shows |
| --- | --- |
| **Pipeline** | The parser the record failed under. A pack's parser reads as the pack's name and version. **Uninstalled pack** names a parser whose pack is gone; **Unattributed** a record with no parser. |
| **Source** | The source that delivered the record, **Removed source**, or **Not recorded**. |
| **Index** | The Index the record was going to. |
| **Processor** | The step of the parser that failed, for example **dissect**, **date**, **json** or **schema**, or **Pipeline** when no single step failed. |
| **Occurrences** | How many times the same record failed. |
| **State** | **Unresolved**, **Resolved** or **Ignored**. |
| **Last seen** | When it last failed. |

Select **Pipeline**, **Occurrences** or **Last seen** in the header to sort.

### Group the failed events

Choose **Grouped by source**, **Grouped by pipeline** or **Grouped by error**. Atlas counts every matching record, so each group's numbers are exact.

| Column | What it shows |
| --- | --- |
| **Source**, **Pipeline** or **Error** | The group. Errors are grouped by their failure text. |
| **Index**, or **Where** for errors | Where the group's records were going. |
| **Failed events** | How many failures the group has. |
| **Records** | How many different records failed. |
| **Unresolved** | How many records are still unresolved. |
| **Last failure** | The most recent failure. |

Select a group to see its records. **Replay all** replays the whole group in one batch when all its records failed under one parser and there are at most 25 of them. For a source group, **Open source** under **More actions** opens the source's page. Only the 500 largest groups are listed; search or filter to reach the rest.

## Open a failed event

<figure><picture><source srcset="../.gitbook/assets/atlas-data-failed-event-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-failed-event-sheet.webp" alt="A failed event: its state, pipeline, Index, failure reason, failed processor, occurrences and first and last seen, the Index that keeps it, a safe preview of its field names and the Replay after a fix button"></picture><figcaption><p>A failed event shows why it failed without exposing the raw record.</p></figcaption></figure>

Select a row to open the **Failed event** sheet.

1. **Failure evidence**: **State**, **Pipeline**, **Index**, **Reason**, **Failed processor**, **Occurrences**, **Last seen** and **First seen**.
2. **Evidence identity**: the **Failed events Index** that keeps the raw record.
3. **Safe preview**: the record's time, severity and field names, never its values.
4. **Replay after a fix**: prepares a replay of this record. See [Replay one failed event](#replay-one-failed-event).

**Replay boundary**, at the bottom of the sheet, explains that the raw record stays on the Indexers under their retention and access policy: a replay uses only the evidence, and the record's content never reaches the Control Plane.

## Fix the parser

A replay runs records through a parser version you choose, so publish the fix first.

| The parser belongs to | Fix it with |
| --- | --- |
| A catalog or imported pack | **Upgrade** to a version that reads the records, or change its settings with **Configure**. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| A custom pack | **Edit in pack builder** on the installed pack, correct the steps under **Parsing**, check the samples in **Live preview** and install the new version. See [Build a custom pack](build-a-custom-pack.md). |

Installing or upgrading the pack rolls the new parser version out to the Indexers. Follow it on the **Parser rollouts** tab. See [Follow a parser rollout](#follow-a-parser-rollout).

## Replay one failed event

<figure><picture><source srcset="../.gitbook/assets/atlas-data-replay-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-replay-sheet.webp" alt="The Prepare bounded replay sheet: the version the event failed under, the target parser version, the destination policy, detection and notifications suppressed, the reason and the Prepare review button"></picture><figcaption><p>A replay runs one failed event through a fixed parser version, with detections and notifications off.</p></figcaption></figure>

Open the record and select **Replay after a fix**. **Prepare bounded replay** opens.

1. **Failed under**: the parser version the record failed under. **Replay scope** beside it reads **1 retained evidence item**.
2. **Target parser version**: the fixed version of the same parser. The newest active version is chosen for you.
3. **Destination policy**: **Quarantine for review (recommended)** writes the result to a **Quarantine Index** you choose, so you can check it before it mixes with live data. **Original destination index** writes it to the Index the record was going to.
4. **Detection evaluation** and **Notifications**: always **Suppressed** for a replay, so a replayed record never raises an alert or sends a message.
5. **Reason**: why you replay the record, at least 3 characters. It is stored with the replay and your name.
6. **Prepare review**: the Indexer that keeps the record runs it through the target version without storing anything. The sheet then shows the target parser, the destination, its retention and access policy, the Indexer and what the output looks like.

Review the result and select **Run bounded replay**. When it finishes, the footer reads **Durable receipt recorded** and the sheet shows the write result. Changing any choice after the review clears it, so you review again before you run.

## Replay many failed events

1. Tick up to 25 records of one parser, in the list or in a group, and select **Replay selected**. For a group, **Replay all** does the same for every record in it.
2. In **Replay** followed by the number of records, choose the **Target parser version** and the **Destination policy**, and enter a **Reason** of 3 to 500 characters.
3. Select **Preview** followed by the number of items. Each record is previewed on the Indexer that keeps it, and the **Review** column shows what would happen to it.
4. Select **Replay** followed by the number of reviewed events. Only the reviewed records run. The **Outcome** column shows each result, and the footer counts the completed and refused records.

**Replay selected** and **Replay all** stay unavailable, and say why, when the records span several parsers or include a record with no parser, or when there are more than 25.

## Follow a parser rollout

<figure><picture><source srcset="../.gitbook/assets/atlas-data-parser-rollouts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-parser-rollouts.webp" alt="The Parser rollouts tab: three parser rollouts with their pipeline, Index, state, target version, observed Indexers, failures and when they last changed"></picture><figcaption><p>Parser rollouts show how each new parser version reached the Indexers.</p></figcaption></figure>

The **Parser rollouts** tab lists every rollout of a new parser version, the most recently changed first. A rollout is the usual reason the failures of a source start or stop.

1. **Search parser rollouts**: finds a rollout by pipeline, Index or reason.
2. **State**: **Pending observation**, **Awaiting targets**, **Completed**, **Failed** or **Cancelled**.
3. **State** of a rollout: **Pending Observation** means some Indexers do not report the new version yet; **Completed** means all of them do.
4. **Observed**: the Indexers that report the new version, out of those assigned.

The other columns show the **Pipeline**, the **Index** it reads, the **Target** version, the Indexers that **Failed** to apply it and when it was **Updated**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-rollout-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-rollout-sheet.webp" alt="A parser rollout: its state, destination Index and target version, each Indexer's observation of the new version, and More actions with Cancel rollout"></picture><figcaption><p>A rollout lists each Indexer and whether it already runs the new parser version.</p></figcaption></figure>

Select a rollout to open it.

1. **Rollout coordinate**: its **State**, **Destination index** and **Target version**.
2. **Indexer observations**: each Indexer with its runtime state, whether it observed the new version, its last error and when it last changed.
3. **More actions**: **Cancel rollout**.

Further down, **Target observation** counts the Indexers **Assigned**, **Observed** and **Failed**, and **Audit evidence** shows the reason, who requested it and when it started and completed.

### Cancel a parser rollout

1. Open the rollout and select **Cancel rollout** under **More actions**. Only a rollout that is still awaiting or observing its Indexers can be cancelled; for a finished one, roll the pack back instead.
2. Enter the **Reason (recorded with the cancellation and its revert)**, 3 to 500 characters.
3. Select **Cancel rollout**, or **Keep rollout** to leave it running.

If an earlier version was active, a revert rollout restores it on every Indexer. If this was the parser's first version, the Index stops using it; records keep arriving and are stored without parsing.

## Who can do what

| Action | Permission |
| --- | --- |
| See failed events, groups and parser rollouts | `pipelines:read` |
| Replay one or many failed events | `pipelines:replay` |
| Cancel a parser rollout | `pipelines:deploy` |
| Choose a quarantine Index | `indexes:read` |
| Fix a pack's parser | `packs:manage` |

Without `pipelines:read`, the **Failed events** and **Parser rollouts** tabs are not shown.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No unresolved failed events** | Every failed event was replayed, resolved or ignored. | Select **Show every failed event** to see the history. |
| **Replay requires evidence attributed to a pipeline.** | The record names no parser (**Unattributed**). | Such a record cannot be replayed. |
| **No Indexer currently reports retaining this record.** | No online Indexer holds the record. | Bring the Indexer back online, or accept that the record cannot be replayed. |
| **Select failed events of one pipeline.** | The selection spans several parsers, or includes a record with no parser. | Select records of one parser only. |
| **Select at most 25 failed events per batch.** | Too many records are selected. | Replay them in batches of 25 or fewer. |
| **Record a reason of at least 3 characters.** | The **Reason** is empty or too short. | Say why you replay the record. |
| **Only a rollout that is still awaiting or observing its Indexers can be cancelled. Use a rollback for a finished rollout.** | The rollout already finished. | Roll the pack back to an earlier revision. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |

To look up a code from **Copy error details**, see [Error codes](../reference/error-codes.md).

## Next steps

- [Configure sources](sources.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Search events in Discover](../analytics/discover.md)
