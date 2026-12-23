---
description: "Find the records a parser could only partly parse, see which step failed and why, try a fix on those records in the pack builder, and follow the new parser version to the Indexers."
tags: [Parsing, Data Ingest, Packs, Atlas]
publishedAt: "2026-12-19"
updatedAt: "2026-12-19"
---

# Find and fix partly parsed records

A parser reads each record in steps: the format the event is written in, then each processor, then the event schema. When a step cannot do its part of a record, for example a format it does not expect, a field it cannot convert or a required field that is missing, Atlas still stores the record in its Index. The record keeps everything the steps before it parsed, and it names the step that failed and why.

Nothing is set aside. A partly parsed record is searched, charted and read by Detection Rules like every other record of its Index, and it keeps the Index's retention and access.

| You want to | Read |
| --- | --- |
| Know what a partly parsed record holds | [What a partly parsed record holds](#what-a-partly-parsed-record-holds) |
| See which records were partly parsed and why | [Find partly parsed records](#find-partly-parsed-records) |
| Try a fix on those records before you install it | [Try a fix on the records that need it](#try-a-fix-on-the-records-that-need-it) |
| Install the fix | [Install the fixed parser](#install-the-fixed-parser) |
| See whether the Indexers run the new parser | [Follow a parser rollout](#follow-a-parser-rollout) |

## What a partly parsed record holds

| Field | Holds |
| --- | --- |
| `_pipeline.failed_step` | The step that could not do its part: a format layer, a processor or the schema check. `mapping` means a value did not have the type the Index declares for its field: the value is kept under `unmapped`, at the same name. |
| `_pipeline.error` | Why the step failed, for example the value it could not convert. |
| `raw_data` | The event as its source sent it. A record a format layer, a processor or the schema check stopped on always keeps it, even when its input keeps no original events. A `mapping` record keeps it only when its input keeps original events, since the value is kept under `unmapped`. |
| The other fields | What the steps before the failed one parsed. |

A record that every step read has no `_pipeline` field.

## Find partly parsed records

In Discover, choose the Index and search for:

```
_exists_:_pipeline.error
```

To see which steps fail most, add `| stats count by _pipeline.failed_step`. To read one step's failures, search for `_exists_:_pipeline.error AND _pipeline.failed_step = "kv"`, with the name of the step in place of `kv`. See [Search events in Discover](../analytics/discover.md).

From an installed pack, open the pack and its **Health** tab. Under **Event maps**, **Partly parsed** has a **Find in Discover** link for each parser Index. It opens Discover on that Index with the search above, over the last 30 days.

## Try a fix on the records that need it

For a custom pack, try the fix on the real records before you install it. Nothing is written while you try it.

1. On the installed pack, select **Edit in pack builder**.
2. Correct the log type: its format layers, its steps or its event map.
3. Open **Sample events**, choose the **Log type** and the **Index**, and select **Load partly parsed records**. The events of the newest partly parsed records of that Index, at most 100 from the last 30 days, fill **Events**, each one as its source sent it.
4. Select **Preview**. Each event shows **Stored**, **Dropped** or **Partly parsed**. **Why** names the step that still fails, and **Differs from installed** shows whether the fix changes the event.

When every event you care about shows **Stored**, install the new version. See [Build a custom pack](build-a-custom-pack.md).

## Install the fixed parser

| The parser belongs to | Fix it with |
| --- | --- |
| A catalog or imported pack | **Upgrade** to a version that reads the records, or change its settings with **Configure**. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| A custom pack | Install the version you tried. See [Try a fix on the records that need it](#try-a-fix-on-the-records-that-need-it). |

The new parser version reads every record that arrives after the Indexers run it. Records already stored stay as they were stored: their parsed fields, `raw_data` and `_pipeline` do not change.

Installing or upgrading the pack rolls the new parser version out to the Indexers. Follow it on the **Parser rollouts** tab.

## Follow a parser rollout

<figure><picture><source srcset="../.gitbook/assets/atlas-data-parser-rollouts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-parser-rollouts.webp" alt="The Parser rollouts tab: three parser rollouts with their pipeline, Index, state, target version, observed Indexers, failures and when they last changed"></picture><figcaption><p>Parser rollouts show how each new parser version reached the Indexers.</p></figcaption></figure>

Open **Collection** under **Data Ingest** and select the **Parser rollouts** tab. It lists every rollout of a new parser version, the most recently changed first. A rollout is the usual reason records of a source start or stop being partly parsed.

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
| Find partly parsed records in Discover | `discover:read`, and read access to the Index |
| Load partly parsed records into the pack builder | `discover:read`, and read access to the Index |
| Preview a fix | `pipelines:simulate` |
| Fix a pack's parser and install it | `packs:manage` |
| See parser rollouts | `pipelines:read` |
| Cancel a parser rollout | `pipelines:deploy` |

Without `pipelines:read`, the **Parser rollouts** tab is not shown.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **has no partly parsed record in the last 30 days** after **Load partly parsed records** | Every record of the Index in the last 30 days was fully parsed. | Nothing needs a fix. To try the log type anyway, paste sample events. |
| **Load partly parsed records** is unavailable and says **Name the Index first.** | No Index is chosen. | Choose the **Index** the events go to. |
| An event still shows **Partly parsed** in the preview | The fix does not cover what that step fails on. | Read **Why**, correct that step, and preview again. |
| Old records still show `_pipeline.error` after the upgrade | A new parser version reads only the records that arrive after it. | Search with a time range that starts after the rollout completed. |
| **Only a rollout that is still awaiting or observing its Indexers can be cancelled. Use a rollback for a finished rollout.** | The rollout already finished. | Roll the pack back to an earlier revision. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |

## Next steps

- [Configure sources](sources.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Search events in Discover](../analytics/discover.md)
