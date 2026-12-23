---
description: "Add telemetry inputs with a pack, the pack builder or a Node Policy, review and change them on the Inputs tab of Collection, test an Index's parsing, and check the Nodes that collect."
tags: [Sources, Collector, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-19"
---

# Add and manage telemetry inputs

A telemetry input is one thing a collector reads: a log file, a Windows event log channel, a syslog listener, the systemd journal, the macOS unified log, an API, an object store or a Kafka topic. Inputs run on collector Nodes, or on the Control Plane for some pulled sources. The **Inputs** tab of **Collection** lists every input so you can review and change it; the **Collectors** tab shows the Nodes that run them.

| You want to | Read |
| --- | --- |
| Add a new input | [Add an input](#add-an-input) |
| See every input and where its events go | [Review the inputs](#review-the-inputs) |
| Change, switch off or remove an input | [Change an input](#change-an-input) |
| Check how an Index parses sample lines | [Test parsing](#test-parsing) |
| See the Nodes that collect and whether they are healthy | [Check the collector Nodes](#check-the-collector-nodes) |

For a source you want to prove step by step (connection, sample, activation, first event), see [Configure sources](sources.md).

## Add an input

| Way | Use it for |
| --- | --- |
| **Install source pack** on the **Inputs** tab | A data source a catalog pack covers. The list shows the catalog packs that bring inputs, with **Installed** next to those you already have. Choosing one opens its install sheet. See [Install a pack](packs.md). |
| **Build a pack** on the **Inputs** tab | A data source no catalog pack covers. The pack builder creates the inputs together with their parser, fields, Index and content. See [Build a custom pack](build-a-custom-pack.md). |
| The Node Policy editor | An input added straight to a Node Policy, without a pack. See below. |

### Add an input in a Node Policy

The Atlas part of the Node Policy editor (**Infrastructure**, **Nodes**, then **Policies**) holds the collector role's settings.

1. Open the Node Policy that runs the collector role and open its Atlas part.
2. Under **Inputs**, select **Add input**.
3. Enter the **Input name**, choose the **Kind** and fill in where it reads from, for example **Path or glob**, **Listen address** or **Event Log channel**.
4. Enter the **Target Index** and, if you want, the **Source type**.
5. Publish the policy. The Nodes that use it pick the input up when they apply the new revision.

The same part sets how the role reads and delivers:

| Setting | What it does |
| --- | --- |
| **Read interval (seconds)** | How often collectors read their inputs, from 1 to 3,600 seconds. |
| **When the spool is full** | **Drop oldest (keep newest telemetry)** removes the oldest buffered events; **Pause inputs (lose nothing buffered)** stops reading until the buffer drains. |
| **Node read cap (KiB/s)** | The total read rate across every input on the Node. 0 means no cap. |
| **Pack input templates** | Inputs a pack contributes, with the values you changed. |

One Node Policy can hold several product roles, so the same Node can collect for Atlas and run work for other products. See [Working with other products](../working-with-other-products.md).

## Review the inputs

<figure><picture><source srcset="../.gitbook/assets/atlas-data-inputs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-inputs.webp" alt="The Inputs tab of Collection: a search box, Type, Policy, Runs on, Added by and Status filters, the Test parsing, Install source pack and Build a pack buttons and the inputs a pack added"></picture><figcaption><p>The Inputs tab lists every input your Nodes run and where its events go.</p></figcaption></figure>

Open the **Inputs** tab of **Collection**. **Search collection inputs** finds an input by its name, type, Index or where it reads from.

1. **Type**: narrows the list. **Policy** (when there is more than one collector policy), **Runs on**, **Added by** (**A pack** or **A person**) and **Status** work the same way.
2. **Test parsing**: runs sample lines through an Index's parsing. See [Test parsing](#test-parsing).
3. **Install source pack**: picks a catalog pack that brings inputs and opens its install sheet.
4. **Build a pack**: opens the pack builder for a data source no catalog pack covers.
5. **MANAGED**: a pack added this input. Point at the tag to see which pack. Change the input through the pack, or change the values the pack lets you set.

| Column | What it shows |
| --- | --- |
| **Source** | The input's name. A pack input reads as the pack's name and the input's own name. Select it to open the input. |
| **Type** | The kind of input. |
| **Runs on** | **Collector Node** or **Platform** (the Control Plane pulls it). |
| **Policy** | The Node Policy that runs a collector input. |
| **Origin** | Where it reads from: a path, a listening address, a channel or an address it polls. |
| **Index** | The Index its events go to. |
| **Status** | **Enabled** or **Disabled**. |
| **Last run**, **Health** | For inputs the platform pulls: the last run and whether it was **Healthy** or **Failing**. Collector inputs show **Not tracked**; open the **Collectors** tab to see what each Node read. |

If a Node Policy has changes nobody published yet, the tab shows **Unpublished edits in** and the policy names. Publish or discard them in Node Policies before you change those inputs.

## Change an input

<figure><picture><source srcset="../.gitbook/assets/atlas-data-input-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-input-sheet.webp" alt="The sheet of one input: where it runs, its status, input kind, origin and destination Index, what it has collected, its collection policy, More actions and the Edit input button"></picture><figcaption><p>Open an input to see where it runs and what it has collected.</p></figcaption></figure>

Select an input's name to open it.

1. **Source coordinate**: where the input runs (**Collector policy** or the platform), its status, input kind, origin, destination Index and the state it should be in.
2. **Operational evidence**: what the collector last observed and whether an Indexer confirmed a stored event. An input the platform pulls also shows its last run and runner result.
3. **Adapter policy**: how the input collects. For a Node input: **Source type**, **Raw event retention**, **Event-time extraction** and **Read throttle**. For a polled input: **Polling cadence**, **Records path**, **Cursor field** and **Authentication header**.
4. **More actions**: **Test parsing**, **Disable** or **Enable**, and **Remove**. Removing an input keeps the events it already stored; the Nodes stop it when they apply the new policy.
5. **Edit input**: changes the input. The name, type and where it runs are fixed; change the connection, the **Collection policy** and the **Destination index**, then select **Save changes**.

**Workflow boundary**, at the bottom of the sheet, says what the input still needs (configuration, a connection test, a parser test) before it counts as proven. The same actions open from each row of the tab.

An input the platform pulls also offers **Migrate to a collector**, which moves its collection from the Control Plane to a collector Node as a governed source. Once moved, the row reads **View migration**.

### Collection policy settings

Open **Advanced (sourcetype, event-time, multiline, filters, enrichment)** in the **Collection policy** part of a Node input:

| Setting | What it does |
| --- | --- |
| **Source type** | The label stored with each event. Blank uses a name built from the input's name. |
| **Preserve raw event**, **Start at end of file** | Keep the original record; for a file, begin at its current end instead of the start. |
| **Extract event time** | Read each event's own time with a **Timestamp format**, **Timestamp regex** and **Timestamp timezone**, instead of the time it arrived. |
| **Multiline events** | Join lines into one event with a **Multiline pattern**, **Multiline negate**, **Multiline max lines** and **Multiline timeout ms**. |
| **File encoding** | The character encoding of a file input. See below. |
| **Excluded file pattern**, **Excluded event pattern** | Skip matching files, or drop matching events. |
| **Ignore older than**, **Rotation drain** | Skip old files; keep reading a rotated file for a while. |
| **Read throttle** | A read rate for this input alone. |
| **Journald max priority** | The highest journal priority collected. |

For an input the platform pulls, a change to where it reads, how it extracts, where it starts or where it writes needs **Begin a new collection generation and reset its checkpoint**. Events already stored stay. Leave it off when you only rotate a credential, rename the input or change its schedule. **Test fetch**, under **More actions**, checks a polled API before you save.

### File encoding

| Value | Choose it for |
| --- | --- |
| **utf-8** (the default) | UTF-8 files, including files that start with a UTF-8 byte-order mark. |
| **utf-16** | Files that start with a UTF-16 byte-order mark. Each file can carry its own byte order, also after rotation. |
| **utf-16le** or **utf-16be** | Files whose byte order you know. A matching byte-order mark is optional. |
| **windows-1252** | A program set to write Windows code page 1252. |

Every file a pattern matches must use the chosen encoding. If a record cannot be decoded, or a UTF-16 file's byte-order mark conflicts, the input reports a read issue and holds that file's position: check what the program really writes and correct the input. When a program changes its encoding, let it start a new file so the old one finishes under the old setting.

## Test parsing

<figure><picture><source srcset="../.gitbook/assets/atlas-data-test-parsing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-test-parsing.webp" alt="The Test parsing sheet: the windows Index chosen, two sample Windows events pasted one per line, and the Run test button"></picture><figcaption><p>Test parsing shows how an Index parses sample lines, without storing them.</p></figcaption></figure>

Select **Test parsing** on the **Inputs** tab, or under **More actions** on an input.

1. **Index**: the Index whose parsing you want to test. Its active pipeline reads the sample.
2. **Sample events (one per line)**: paste one event per line, as the source writes it. Nothing is stored.
3. **Run test**: shows, for each line, whether it would be **Stored**, **Partly parsed** or **Dropped**, the Index it would go to (and any Index it is copied to), the step that could not read it and why, and the fields the parser produced. A partly parsed line is still stored. See [Find and fix partly parsed records](fix-partly-parsed-records.md).

If the Index has no pipeline, the result says so: the records would be stored unparsed. Install the source's pack, or point the input at the pack's Index.

**Test parsing** appears when you can read Indexes. Running it also needs `pipelines:simulate`; without it the button explains **Parser simulation is unavailable in this scope.**

## Check the collector Nodes

<figure><picture><source srcset="../.gitbook/assets/atlas-data-collectors-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-collectors.webp" alt="The Nodes list of the Collectors tab: three collector Nodes with their roles, host, version, Node Policy, health, reported configuration state, status and last heartbeat, and a Health filter"></picture><figcaption><p>The Collectors tab lists the Nodes that collect for Atlas and whether each is healthy.</p></figcaption></figure>

The **Collectors** tab shows the Nodes that collect for Atlas. At the top, **Nodes healthy**, **Need attention** (degraded, enrolling or disabled) and **Offline** (no heartbeat, or revoked) count them. **Topology** draws the inputs on the left, the Nodes that run them in the middle and where they report on the right (the Control Plane and the Indexers); select an item to open it. Below it, **Nodes** lists each collector Node:

1. **Health**: narrows the list to Nodes in one health state.
2. **Reported config state**: whether the Node runs the configuration it should. **Synced** means it applied the current version; **Pending**, **Drifted**, **Restart-required** or **Error** need a look.

Select a Node's name to open **Collection** on that Node, with its inputs and what each has read and shipped. The other columns show each Node's **Roles**, **Host**, **Version**, **Node policy**, **Health**, **Status** and **Last heartbeat**.

Nodes are enrolled and managed under **Infrastructure**. See the [Nodes documentation](/docs/platform/README.md).

## Records lost from a Windows channel

A Windows event log channel can lose records before the collector reads them: the log is cleared, the log wraps and overwrites its oldest records, or record numbers are missing while older records remain. The input's `on_continuity_loss` setting decides what the collector does next.

| Setting | What the collector does |
| --- | --- |
| `resume_and_record_gap` (default) | Sends one collection gap record that describes the lost range, reports the input as degraded, and continues from the oldest record the channel still holds. |
| `hold` | Keeps its position, collects nothing from the channel, and reports why until an operator accepts the gap. |

The collection gap record goes to the input's Index, ahead of the records collected after the loss, once for each loss. The Windows pack reads it as an OCSF Event Log Activity: **Clear** when the log was cleared, **Other** when records rolled out or are missing. `log_name` is the channel, and every value of the record stays under `unmapped.collection_gap`:

| Value | What it holds |
| --- | --- |
| `contract` | `atlas.collection-gap.v1`. |
| `reason` | `log_cleared`, `rolled_out` or `records_missing`. |
| `channel` | The channel, such as `Security`. |
| `last_durable_record_id`, `last_durable_record_sha256` | The last record collected before the loss, and a SHA-256 of it. Empty when the channel was empty at the last saved position. |
| `first_available_record_id`, `first_available_record_sha256`, `first_available_record_time` | The first record collected after the loss, a SHA-256 of it, and its time when it has a valid one. |
| `missing_record_id_from`, `missing_record_id_to`, `approximate_missing_records` | The missing record numbers and how many there are. Empty for a cleared log, whose numbering restarted. |
| `last_checkpoint_at` | When the input last saved its position. |
| `policy` | The input's `on_continuity_loss` setting. |
| `detected_at` | When the collector found the loss. |

A repeated detection of the same loss gives the same record, so the Index keeps it once.

## Who can do what

| Action | Permission |
| --- | --- |
| See inputs | `collector_sources:read` or `pullers:read` |
| Change, switch off, switch on or remove a Node input | `collector_sources:manage` |
| Change, switch off, switch on or remove an input the platform pulls | `pullers:manage` |
| Move a pulled input to a collector | `collector_sources:manage` and `pullers:manage` |
| See the **Collectors** tab | `nodes:read` |
| Run **Test parsing** | `indexes:read` and `pipelines:simulate` |
| Install a source pack, or install from the pack builder | `packs:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No collection inputs** | No pack with inputs is installed and no Node Policy holds an input. | Select **Install source pack** or **Build a pack**. |
| **Unpublished edits in** a policy | Someone changed that Node Policy and has not published it. | Publish or discard the draft in Node Policies, then change the input. |
| An action shows **Requires collector_sources:manage.** | Your roles do not allow the change. | Ask an administrator for the permission. |
| **Parser simulation is unavailable in this scope.** | You lack `pipelines:simulate`. | Ask an administrator for the permission. |
| A file input holds its position with a read issue | A record could not be decoded in the chosen encoding. | Check the program's real encoding and correct **File encoding**. |
| A Windows channel reports access denied | The collector's account may not read that channel. | Run the collector as Local System, or add its account to the local Event Log Readers group. |

## Next steps

- [Configure sources](sources.md)
- [Install a pack](packs.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Search events in Discover](../analytics/discover.md)
