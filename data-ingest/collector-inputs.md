---
description: "Add telemetry inputs with a pack, the pack builder or a Node Policy, review and change them on the Inputs tab of Collection, test an Index's parsing, and check the Nodes that collect."
tags: [Sources, Collector, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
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
4. Enter the **Destination index** and, if you want, the **Source type**.
5. Publish the policy. The Nodes that use it pick the input up when they apply the new revision.

The same part sets how the role reads and delivers:

| Setting | What it does |
| --- | --- |
| **Read interval (seconds)** | How often collectors read their inputs, from 1 to 3,600 seconds. |
| **Delete the oldest waiting logs when their room is full** | Off at first: nothing that waits is deleted, and inputs that can wait stop reading until there is room again. On: collecting never stops, and the oldest logs that are not delivered yet are deleted for good. See [When logs wait on the Node](#when-logs-wait-on-the-node). |
| **Node read cap (KiB/s)** | The total read rate across every input on the Node. 0 means no cap. |
| **Pack input templates** | Inputs a pack contributes, with the values you changed. |

One Node Policy can hold roles of several technologies, so the same Node can collect for Atlas and work for the others. See [Working with other technologies](../working-with-other-products.md).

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
| **Keep original events**, **Start at end of file** | Keep the original record; for a file, begin at its current end instead of the start. |
| **Extract event time** | Read each event's own time with a **Timestamp format**, **Timestamp regex** and **Timestamp timezone**, instead of the time it arrived. |
| **Multiline events** | Join lines into one event with a **Multiline pattern**, **Negate**, **Multiline max lines** and **Multiline timeout (ms)**. |
| **File encoding** | The character encoding of a file input. See below. |
| **Exclude files (globs)**, **Drop events matching (regex)** | Skip matching files, or drop matching events. |
| **Ignore files older than**, **Rotation drain window** | Skip old files; keep reading a rotated file for a while. |
| **Read throttle** | A read rate for this input alone. |
| **Max priority** | The highest journal priority collected. |

An HTTP or Kafka input that a Node reads has one more limit, beside its connection settings:

| Setting | What it does |
| --- | --- |
| **Longest wait for an answer (seconds)** | For an HTTP input: how long the source may take for one answer, from 30 to 3,600. Empty means 300. |
| **Largest message (MiB)** | For a Kafka input: the largest message that is read, from 1 to 100 MiB. Empty means 16. A larger message is left out, and the input goes on behind it. |

For an input the platform pulls, a change to where it reads, how it extracts, where it starts or where it writes needs **Start collecting anew and reset the saved position**. Events already stored stay. Leave it off when you only rotate a credential, rename the input or change its schedule. **Test fetch**, under **More actions**, checks a polled API before you save.

This is how the platform reaches the address of an input that it pulls:

- A redirect is not followed. When the source answers with one, enter the final address.
- A [proxy](/docs/platform/infrastructure/use-a-proxy.md) is used only for an address that starts with `https`. If the Control Plane cannot reach another source directly, collect it with a collector Node that can.
- An address inside your network is allowed. The metadata address of a cloud, such as `169.254.169.254`, is always refused.
- An object store input without a credential reads only a public bucket.

### File encoding

| Value | Choose it for |
| --- | --- |
| **utf-8** (the default) | UTF-8 files, including files that start with a UTF-8 byte-order mark. |
| **utf-16** | Files that start with a UTF-16 byte-order mark. Each file can carry its own byte order, also after rotation. |
| **utf-16le** or **utf-16be** | Files whose byte order you know. A matching byte-order mark is optional. |
| **windows-1252** | A program set to write Windows code page 1252. |

Every file a pattern matches must use the chosen encoding. Characters that cannot be read in it are replaced, the event is stored, and the input says so. When the byte-order mark of a UTF-16 file does not fit the setting, or **utf-16** finds none, the input reports a read issue and waits at its place in that file. Check what the program really writes and correct the input. When a program changes its encoding, let it start a new file so the old one finishes under the old setting.

### Rotated and large files

A file input keeps its place in every file it reads. You type its path in the Console. The files are on the host of the Node, not on your computer, so there is no dialog to choose them.

- A rotated file is read to its end, also when it was rotated while the Node was off. A file that was compressed to `.gz` before all of it was read is unpacked into the data folder of the Node and deleted there once it is read, so that disk needs room for its text.
- A compressed file is never read as a log of its own. Let the path name the log files as they are before they are compressed.
- A file that was emptied and written anew is read from its start.
- `**` covers every folder below it. One path can cover up to a million files and folders. Above that, the input asks you to name the folder of the logs in the path.
- An event of more than 8 MiB is stored with its start only, and **Needs a look** on the Node counts it. When you replay history, a line or an event of more than 512 KiB is stored in several records instead.

A syslog message of more than 1 MiB is also stored in several records. `message_part` numbers the records of one message or event, beginning with 1.

### Syslog without a gap

Whoever sends syslog over UDP never learns that nobody listened, and sends nothing twice. An update loses nothing: the update service of the computer keeps the ports open while the version changes, and the new version takes everything that arrived. The same holds when a new version of the Node Policy is applied.

While the Node is stopped, or its computer restarts, such messages are lost unless another Node takes them. The input then says from when to when nobody received anything. To close this gap too:

1. Give the same Node Policy to at least two Nodes.
2. Put one address in front of them, such as a load balancer, and let the senders use it.
3. Open the Node Policy. Under **Collector**, **Syslog without a gap**, enter that address in **Address in front of these Nodes** and publish the policy.

An update or a planned restart then never takes all of these Nodes away at once. Without the address, each Node counts as the only one that its senders know, and the page says which inputs lose messages. Syslog over TCP is the other way: before it stops, the Node tells each sender that the connection ends and takes what is still on its way. Most senders keep their next messages and connect again.

On Linux, a Node asks for 8 MiB of room for each UDP address, for messages that arrive at the same moment. The system gives no more than `net.core.rmem_max` allows. Raise this value when an input says that syslog messages were lost although its Indexer takes logs:

```bash
sudo sysctl -w net.core.rmem_max=8388608
```

To keep the value after a restart of the computer, write it into a file below `/etc/sysctl.d`.

### What a restart means for each input

| Input | While the Node does not run |
| --- | --- |
| File | The Node goes on where it stopped. Files that were rotated meanwhile are read too, as long as they are still there. |
| Windows event log, systemd journal, macOS unified log | The Node goes on where it stopped, as long as the log still holds the next record. A gap is told. |
| HTTP pull, Object store, Kafka | The Node goes on where it stopped, as long as the source keeps its records. |
| Syslog (TCP) | The senders keep their messages when they are set up to do so, and connect again. |
| Syslog (UDP) | During an update nothing is lost. Otherwise the messages of this time are lost, and the input says from when to when. |
| HTTP push | Atlas receives it without a Node. |

### Events with a time ahead of the clock

An event never gets a time later than the moment it was collected. When a source gives one, for example because its clock or its time zone is wrong, the event gets the time of its collection and `ts_source` is `collector`. The original record keeps what the source said.

## Test parsing

<figure><picture><source srcset="../.gitbook/assets/atlas-data-test-parsing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-test-parsing.webp" alt="The Test parsing sheet: the windows Index chosen, two sample Windows events pasted one per line, and the Run test button"></picture><figcaption><p>Test parsing shows how an Index parses sample lines, without storing them.</p></figcaption></figure>

Select **Test parsing** on the **Inputs** tab, or under **More actions** on an input.

1. **Index**: the Index whose parsing you want to test. Its active pipeline reads the sample.
2. **Sample events (one per line)**: paste one event per line, as the source writes it, or select **Choose a file** below the field to read the events from a text file on your computer. Nothing is stored.
3. **Run test**: shows, for each line, whether it would be **Stored**, **Partly parsed** or **Dropped**, the Index it would go to (and any Index it is copied to), the step that could not read it and why, and the fields the parser produced. A partly parsed line is still stored. See [Find and fix partly parsed records](fix-partly-parsed-records.md).

If the Index has no pipeline, the result says so: the records would be stored unparsed. Install the source's pack, or point the input at the pack's Index.

**Test parsing** appears when you can read Indexes. Running it also needs `pipelines:simulate`; without it the button explains **Parser simulation is unavailable in this scope.**

## Check the collector Nodes

<figure><picture><source srcset="../.gitbook/assets/atlas-data-collectors-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-collectors.webp" alt="The Nodes list of the Collectors tab: three collector Nodes with their roles, host, version, Node Policy, health, reported configuration state, status and last heartbeat, and a Health filter"></picture><figcaption><p>The Collectors tab lists the Nodes that collect for Atlas and whether each is healthy.</p></figcaption></figure>

The **Collectors** tab shows the Nodes that collect for Atlas. At the top, **Nodes healthy**, **Need attention** (degraded, enrolling or disabled) and **Offline** (no heartbeat, or revoked) count them. **Topology** draws the inputs on the left, the Nodes that run them in the middle and where they report on the right (the Control Plane and the Indexers); select an item to open it. Below it, **Nodes** lists each collector Node:

1. **Health**: narrows the list to Nodes in one health state.
2. **Reported config state**: whether the Node runs the configuration it should. **Synced** means it applied the current version; **Pending**, **Drifted**, **Restart-required** or **Error** need a look.

Select a Node's name to open **Collection** on that Node, with its inputs and what each has read and shipped. **Needs a look** says what an input cannot read and what it left out since the Node started: files that cannot be reached, records that were cut, items that could not be read, lost syslog messages and the newest gap. The other columns show each Node's **Roles**, **Host**, **Version**, **Node policy**, **Health**, **Status** and **Last heartbeat**.

Nodes are enrolled and managed under **Infrastructure**. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md) and [Manage a Node](/docs/platform/infrastructure/manage-a-node.md).

## When logs wait on the Node

A Node keeps logs on its own disk while its Indexer cannot be reached or takes no new logs, and sends them later. How much room they get is in [Manage a Node](/docs/platform/infrastructure/manage-a-node.md#when-logs-wait-on-a-node). No log that waits is deleted, and only the inputs of an Indexer that does not answer have to wait:

| Input | What it does |
| --- | --- |
| Its logs go to an Indexer that takes them | It is read as always, whatever waits for other Indexers. |
| It can wait, and its Indexer takes no logs: files, Windows event logs, the systemd journal, the macOS log, HTTP sources, object stores and Kafka | It stops reading when three times as much waits for this Indexer as there is room left. For one Indexer that is at three quarters of the room, for two at three sevenths each. The page of the Node reads **Inputs wait** and names the Indexer. The input goes on at the same place when enough is delivered: with one Indexer, when less than 60 percent of the room is used. |
| Syslog | It is still taken, because its senders do not wait. When there is no room for it either, senders over TCP have to wait. Messages over UDP cannot wait, so they are lost. The Node counts them and names the input. |

An Index whose logs go to several Indexers counts as one: its inputs wait when one of these Indexers takes no logs for long. What the Node reports about itself has a small room of its own and makes no input wait.

The source has to keep its logs while an input waits:

| Source | What can be lost | What to do |
| --- | --- | --- |
| Files | A program removes a rotated file before the Node read all of it. The Node names the file, and how much is missing when it knows. It cannot name a file that was made and removed while the input waited, because it never saw it. | Keep rotated files longer than the longest outage you expect. |
| Windows event logs and the systemd journal | A full log overwrites its oldest records. The Node reports the gap. | Give the log more room on the host. |
| Kafka and HTTP sources | The source keeps its records for a limited time. | Let it keep them longer. |

**Delete the oldest waiting logs when their room is full** in the Node Policy turns this around. Every input goes on reading, and the Node deletes the oldest waiting logs, counts them and names their datasets in its log. Choose it only when new logs matter more to you than complete ones.

## Records lost from a Windows channel

A Windows event log channel can lose records before the collector reads them: the log is cleared, the log wraps and overwrites its oldest records, or record numbers are missing while older records remain. The input's setting **When a channel no longer holds the saved record** decides what the collector does next.

| Setting | What the collector does |
| --- | --- |
| **Record the gap and resume from the oldest record** (the default) | Sends one collection gap record that describes the lost range, reports the input as degraded, and continues from the oldest record the channel still holds. |
| **Hold the channel until an operator accepts the gap** | Keeps its position, collects nothing from the channel, and reports why until an operator accepts the gap. |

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
| `policy` | What the input's setting was: `resume_and_record_gap` or `hold`. |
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
| Saving is refused with **Input**, a name and a field, for example **Input firewall: Listen address must be an IP address and a port** | The value of that field is not allowed. The sentence says what is. | Open the input of that name and correct the field. |
| A file input says that lines are not in its character set | The program writes in another encoding. The lines were collected with replaced characters. | Check the program's real encoding and correct **File encoding**. |
| An input says that the store lists an object but does not send it | The credential may not read the object or use its encryption key, or the object is archived. The input goes on with the next objects and asks for this one again. | Give the credential the missing right, or restore the object from the archive. |
| An HTTP input says that the source did not answer in time | The answer takes longer than **Longest wait for an answer (seconds)**. An input that reads by time asks for shorter times by itself. | Raise the setting, or let the query ask for fewer records at a time. |
| An Office 365, Duo or Google Workspace input says that the records of some days were not collected | The source keeps its records for a limited time, 7 days for Office 365 and 180 days for the other two, and the input was not read for longer. | Nothing. The input goes on with the oldest records that the source still holds. |
| **Inputs wait** on the page of the Node | Too many logs already wait for the Indexer that it names. | Check that the Node reaches this Indexer, and that the Indexer has room. See [When logs wait on the Node](#when-logs-wait-on-the-node). |
| An input says that syslog messages were lost | More messages came than the Node could take, because no Indexer took them or because they came too fast. | Check the Indexer, give waiting logs more room, raise `net.core.rmem_max` on Linux, or let the senders use TCP. |
| An input says that nobody received messages from one time to another | The Node was stopped or ended by itself, and the input receives over UDP. | Nothing brings them back. See [Syslog without a gap](#syslog-without-a-gap). |
| **The saved position of this input is damaged** | The Node cannot tell how far the input was read, so it reads nothing instead of leaving records out. | Restore the file of the input in `atlas-collector-checkpoints.inputs`, in the data folder of the Node, or move it away to let the input start anew. |
| A Windows channel reports access denied | The collector's account may not read that channel. | Run the collector as Local System, or add its account to the local Event Log Readers group. |

## Next steps

- [Configure sources](sources.md)
- [Install a pack](packs.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Search events in Discover](../analytics/discover.md)
