---
description: "Find the records a parser could only partly parse, see which step failed and why, try a fix on those records in the pack builder, and follow the new parser version to the Indexers."
tags: [Parsing, Data Ingest, Packs, Atlas]
publishedAt: "2026-12-19"
updatedAt: "2027-01-01"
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
| `parse.failed_step` | The step that could not do its part, as in the table below. When several could not, the first one. |
| `parse.error` | Why the step failed, for example the value it could not convert. |
| `raw_data` | The event as its source sent it. It stays even when the input keeps no original events. Only for `mapping`, `routing` and `time` it depends on the input, because every step of the parser read the event. |
| The other fields | What the steps before the failed one parsed. |

A record that every step read has no `parse` field.

| `parse.failed_step` | What happened |
| --- | --- |
| `format` | No format layer could read the event. |
| The name of a step, such as `grok` | This step of the parser could not do its part. |
| `schema` | The event schema asks for something that the record does not have. |
| `mapping` | A value does not have the type that the Indexer Policy declares for its field. The value is kept under `unmapped`, at the same name. |
| `routing` | The parser sends the record into an Index that does not exist. The record stays in the Index it came for. |
| `time` | The event says a time that cannot be stored. The record has the time that the Node gave it. |
| `store` | The Index could not take the fields that the parser found. The event is stored as it came. |
| `parser` | The parser broke on this event. The event is stored as it came. Update the pack, or report it. |

## Find partly parsed records

In Discover, choose the Index and search for:

{% code title="Any parser Index | records with a step that failed" %}
```strikeql
parse.error:*
```
{% endcode %}

To see which steps fail most, add `| stats count by parse.failed_step`. To read one step's failures, search for `parse.failed_step = "format"`, with the name of the step in place of `format`. See [Search events in Discover](../analytics/discover.md).

From an installed pack, open the pack and its **Health** tab. Under **Event maps**, **Partly parsed** has a **Find in Discover** link for each parser Index. It opens Discover on that Index with the search above, over the last 30 days.

## Try a fix on the records that need it

For a custom pack, try the fix on the real records before you install it. Nothing is written while you try it.

1. On the installed pack, select **Edit in pack builder**.
2. Correct the log type: its format layers, its steps or its event map.
3. Open **Preview** and, under **Sample events**, choose the **Log type** and the **Index**, and select **Load partly parsed records**. The events of the newest partly parsed records of that Index, at most 100 from the last 30 days, fill **Events**, each one as its source sent it.
4. Select **Preview**. Each event shows **Stored**, **Dropped** or **Partly parsed**. **Why** names the step that still fails, and **Differs from installed** shows whether the fix changes the event.

When every event you care about shows **Stored**, install the new version. See [Build a custom pack](build-a-custom-pack.md).

## Install the fixed parser

| The parser belongs to | Fix it with |
| --- | --- |
| A catalog or imported pack | **Upgrade** to a version that reads the records, or change its settings with **Configure**. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| A custom pack | Install the version you tried. See [Try a fix on the records that need it](#try-a-fix-on-the-records-that-need-it). |

The new parser version reads every record that arrives after the Indexers run it. Records already stored stay as they were stored: their parsed fields, `raw_data` and `parse` do not change.

Installing or upgrading the pack rolls the new parser version out to the Indexers. Follow it on the **Parser rollouts** tab.

## Follow a parser rollout

<figure><picture><source srcset="../.gitbook/assets/atlas-data-parser-rollouts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-parser-rollouts.webp" alt="The Parser rollouts tab: three parsers with their Index, state, the Indexers that run them, failures and when they last changed"></picture><figcaption><p>Parser rollouts show how far the Indexers are with each parser.</p></figcaption></figure>

Open **Collection** under **Data Ingest** and select the **Parser rollouts** tab. It lists the parsers that the installed packs placed, the most recently changed first. A rollout is the usual reason records of a source start or stop being partly parsed.

1. **Search parser rollouts**: finds a rollout by pack or Index.
2. **State**: **In progress**, **No Indexer yet**, **Completed** or **Failed**.
3. **State** of a rollout: **In progress** means some Indexers have not said yet that they run the parser. **Completed** means all of them run it. **Failed** means at least one runs something else.
4. **Indexers**: how many run the parser, out of those that have to.

The other columns show the **Parser**, named by its pack and version, the **Index** it reads for, the Indexers that **Failed** and when the rollout was **Updated**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-rollout-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-rollout-sheet.webp" alt="A parser rollout: its state, Index, who installed the pack and when, and each Indexer with what it reported"></picture><figcaption><p>A rollout lists each Indexer and whether it already runs the parser.</p></figcaption></figure>

Select a rollout to open it.

1. **Rollout**: its **State**, its **Index**, who installed the pack, and when it started and last changed.
2. **Indexers**: each Indexer with its status, whether it runs the parser, the problem if it does not, and when it reported.

An Indexer that joins later gets the parser too, so a completed rollout is in progress again until that Indexer reports it. A failed rollout is sent out again when you install the pack again. To go back to the parser before, roll the pack back. See [Upgrade, roll back or remove a pack](pack-lifecycle.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Find partly parsed records in Discover | `discover:read`, and read access to the Index |
| Load partly parsed records into the pack builder | `discover:read`, and read access to the Index |
| Preview a fix | `pipelines:simulate` |
| Fix a pack's parser and install it | `packs:manage` |
| See parser rollouts | `pipelines:read` |

Without `pipelines:read`, the **Parser rollouts** tab is not shown.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **has no partly parsed record in the last 30 days** after **Load partly parsed records** | Every record of the Index in the last 30 days was fully parsed. | Nothing needs a fix. To try the log type anyway, paste sample events. |
| **Load partly parsed records** is unavailable and says **Name the Index first.** | No Index is chosen. | Choose the **Index** the events go to. |
| An event still shows **Partly parsed** in the preview | The fix does not cover what that step fails on. | Read **Why**, correct that step, and preview again. |
| Old records still show `parse.error` after the upgrade | A new parser version reads only the records that arrive after it. | Search with a time range that starts after the rollout completed. |

## Next steps

- [Configure sources](sources.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Search events in Discover](../analytics/discover.md)
