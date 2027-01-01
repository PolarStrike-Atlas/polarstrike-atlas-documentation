---
description: "See what sends data to Atlas on the Collection page, take a governed source from draft to its first stored event, receive events over HTTP, and pause, move, quarantine or retire a source."
tags: [Sources, Data Ingest, Collector, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Configure sources

A source is one stream of Telemetry that Atlas collects: a log file, a syslog listener, a Windows event log, an API that Atlas polls, an object store, a Kafka topic, or an outside system that pushes events over HTTP. A governed source records what it is and why it matters first, then proves each step (connection, sample, activation, first stored event) before it counts as collecting.

| You want to | Read |
| --- | --- |
| See every source and how far it is from collecting | [Find a source](#find-a-source) |
| Start a new source | [Create a source draft](#create-a-source-draft) |
| Follow a source from draft to its first event | [Follow a source on its page](#follow-a-source-on-its-page) |
| See what arrived and whether the parser reads it | [See what arrived](#see-what-arrived) |
| Choose where a source writes and which parser reads it | [Configure a source](#configure-a-source) |
| Prove the connection and the parsing | [Test the connection and a sample](#test-the-connection-and-a-sample) |
| Start collecting | [Activate a source](#activate-a-source) |
| Collect what the source held before | [Collect older events](#collect-older-events) |
| Pause, move, quarantine or retire a source | [Pause, move, quarantine or retire a source](#pause-move-quarantine-or-retire-a-source) |
| Let an outside system push events to Atlas | [Receive events over HTTP](#receive-events-over-http) |

**Collection** sits under **Data Ingest**. Its tabs are **Sources** (this page), **Inputs** and **Collectors** (see [Add and manage telemetry inputs](collector-inputs.md)), **HTTP collectors** (below), and **Parser rollouts** (see [Find and fix partly parsed records](fix-partly-parsed-records.md#follow-a-parser-rollout)). You see only the tabs your permissions allow.

{% hint style="info" %}
The quickest way to collect a known data source is to install its pack: the pack brings the inputs, the parser, the Index, Data Views, dashboards and Detection Rules in one step. A governed source is for a stream you want to prove and track step by step. See [Install a pack](packs.md).
{% endhint %}

## Find a source

<figure><picture><source srcset="../.gitbook/assets/atlas-data-sources-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-sources.webp" alt="The Sources tab of Collection: a search box, Lifecycle, Readiness and Type filters, the New source draft button and five sources with their lifecycle, readiness and health"></picture><figcaption><p>The Sources tab lists every governed source and how far it is from collecting.</p></figcaption></figure>

1. **Sources**: the first tab of **Collection**, with every governed source in the tenant. **Search sources** above the list finds a source by its name or its destination Index.
2. **Lifecycle**: narrows the list. **Readiness** and **Type** work the same way. Each filter is a checklist; choose one or more values.
3. **New source draft**: starts a new source. See [Create a source draft](#create-a-source-draft).
4. **Proxy access logs**: a source, with its **Type**, where it **Receives at**, its **Lifecycle**, **Readiness** and **Health**. Select a source's name to open its page, where you configure, test and activate it.

| Column | What it shows |
| --- | --- |
| **Readiness** | How far the source is from proven collection. The states are listed below. |
| **Type** | The kind of input: **HTTP push**, **File**, **Syslog (UDP)**, **Syslog (TCP)**, **Windows event log**, **journald**, **macOS unified log**, **HTTP pull**, **Object store** or **Kafka**. |
| **Receives at** | For an HTTP push source, the address senders post to, marked **(no credential issued)**, **(credential revoked)** or **(switched off)** when it cannot receive. For other sources, the collector that runs it, or **Not placed on a runtime yet**. |
| **Lifecycle** | **Draft**, **Testing**, **Ready**, **Active**, **Paused**, **Quarantined** or **Retired**. |
| **Health** | **Healthy**, **Degraded**, **Inactive** (paused or retired) or **Unknown**. |
| **Instances** | How many collectors run the source. |
| **Destination** | The Index the source writes to, or **Not bound**. |
| **Observed** | When the source's health was last observed. |

The **Readiness** column shows each state with every word capitalized; the **Readiness** filter lists the same states in sentence case.

| Readiness | What it means |
| --- | --- |
| **Draft** | The source is described, but nothing is configured yet. |
| **Testing** | The connection, sample, parser and destination are still being proven. |
| **Ready For Activation** | Every check passed. The source waits for someone to activate it. |
| **Activating**, **Activation Failed** | The collector is applying the source, or it refused the configuration. |
| **Awaiting First Event** | The source runs, but no Indexer has stored an event of it yet. |
| **Ready** | An Indexer stored events of this source, and the parser reads them. |
| **Degraded** | The collector is offline, its credential is revoked, or the parser cannot read many of its lines. |
| **Reassigning**, **Reassignment Failed** | A move to another collector is in progress, or a collector refused it. |
| **Pausing**, **Paused**, **Pause Failed** | A pause is being applied, is in force, or the collector refused it. |
| **Quarantining**, **Quarantined**, **Quarantine Failed** | A quarantine is being applied, is in force, or the collector refused it. |
| **Retiring**, **Retired**, **Retirement Failed** | Collection is ending, has ended, or the collector refused it. |

## Create a source draft

<figure><picture><source srcset="../.gitbook/assets/atlas-data-source-draft-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-source-draft.webp" alt="The New source draft sheet with the Integration list, Source name, Input kind, Environment, Operational purpose, Criticality and Sensitivity fields"></picture><figcaption><p>A draft records what the source is and why it matters, before anything collects.</p></figcaption></figure>

On the **Sources** tab, select **New source draft**.

1. **Integration**: choose a catalog pack that collects this kind of data, or keep **Custom source**. Choosing a pack opens that pack's install sheet instead, because installing it does the whole job.
2. **Source name**: a name people recognize, 2 to 120 characters.
3. **Input kind**: how the data arrives, for example **File** or **HTTP push**.
4. **Environment**: **Production**, **Staging**, **Development**, **Test** or **Lab**.
5. **Operational purpose**: which security decisions depend on this data and who is affected if it stops, 8 to 500 characters.
6. **Criticality**: **Low**, **Standard**, **High** or **Critical**. It says how much a gap in this data matters.
7. **Sensitivity**: **Public**, **Internal**, **Confidential** or **Restricted**. It sets how the data must be handled.

Under **Operating expectations**, below the fields shown, you can set **Expected cadence** (seconds between deliveries) and **Expected volume per cadence** (events each time). Atlas uses them to notice a source that goes quiet or floods.

Select **Create draft** to save the draft and open the source's page.

A draft creates no collection, exposes no secret and sends nothing to an Indexer.

## Follow a source on its page

<figure><picture><source srcset="../.gitbook/assets/atlas-data-source-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-source-page.webp" alt="A source page: Configure, Activate and More source actions in the header, the Lifecycle, Readiness, Runs on and Records arrive from facts, the section menu, the Next step guide and the Readiness checks"></picture><figcaption><p>The source page guides a source from draft to its first stored event.</p></figcaption></figure>

1. **Configure**: chooses the destination Index, the parser and the collector. See [Configure a source](#configure-a-source).
2. **Activate**: starts collection once every check passed. A paused source shows **Reactivate** instead.
3. **More source actions**: pause, move, quarantine or retire the source, or let it go on from a saved place. See [Pause, move, quarantine or retire a source](#pause-move-quarantine-or-retire-a-source).
4. **Lifecycle**, **Readiness**, **Runs on** and **Records arrive from**: where the source stands, which collector runs it, and from how many of its collectors an Indexer has stored records.
5. **Source sections**: jumps to a part of the page. The page holds **Overview**, **Configuration**, **Dependencies** and **History**; **Health issues**, **Where it runs**, **Connection tests**, **Activations**, **Moves** and **Pauses and retirement**; and **Sample evaluations**, **Received** and **Backfill**.
6. **Next step**: the five steps **Configure source**, **Test connection**, **Evaluate sample**, **Activate** and **Review first event**. Finished steps carry a check mark; the next one is a button.
7. **Readiness**: every check the source must pass, each with a sentence that says what is proven or what is missing. **Checked** says when Atlas last evaluated them.

| Readiness check | What it proves |
| --- | --- |
| **Source intent** | The owner, environment, purpose, sensitivity and expectations are recorded. |
| **Destination index** | An active Index is chosen for the version under test. |
| **Pipeline version** | A fixed parser version is chosen. |
| **Schema version** | The parser carries an event schema. A pack parser carries its pack's schema. |
| **Deployment target** | An enrolled collector Node runs the source, or the Control Plane receives it (HTTP push). |
| **Connection evidence** | A connection test on the collector passed. For HTTP push this check is **Receiver contract**: the first stored event proves the sender can reach Atlas. |
| **Representative sample** | The parser read the sample records. |
| **Runtime activation** | The collector applied the activated configuration. |
| **Lines the parser reads** | The parser reads the lines that arrive. See [See what arrived](#see-what-arrived). |
| **First accepted event** | An Indexer stored an event of this source. |

**Health issues** lists problems Atlas detected, such as a silent or delayed collector. Select **Raise issue** to record one it did not catch. Open an issue to acknowledge it, waive it for a set time, or verify that it recovered.

## See what arrived

**Received** on the source's page shows what the Indexers stored, for each collector that runs the source. The counts are at most a minute old, and they start again when you configure the source anew.

| Column | What it shows |
| --- | --- |
| **Lines** | How many lines arrived. |
| **Partly parsed** | Lines of which a step of the parser could not read its part. They are stored with everything else that was read. |
| **Not parsed** | Lines that are stored as they came, because the parser could read nothing of them. |
| **Dropped** | Lines that a rule of the parser left out. |
| **Failed last in** | The step that failed last, and when. |
| **Last stored** | When an Indexer last stored a line of this source. |

Atlas judges the parser each time at least 20 lines arrived within at least five minutes, or once a day for a source that sends less. When one line in ten or more was not read, or only partly, the source becomes **Degraded** and a health issue of the kind **Parsing** says how many lines it was and which step failed. Select **Show lines that were not read** to open them in Discover: each of them says why, under `parse.error`. The issue can be closed once new lines are read again. See [Find and fix partly parsed records](fix-partly-parsed-records.md).

## Configure a source

<figure><picture><source srcset="../.gitbook/assets/atlas-data-source-configure-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-source-configure.webp" alt="The Configure sheet of a source: the destination Index and pipeline version, and the Create testing version button"></picture><figcaption><p>Configuring a source creates a testing version; nothing collects yet.</p></figcaption></figure>

On the source's page, select **Configure**.

1. **Destination index**: the Index the source writes to.
2. **Pipeline version**: the parser version that reads the events. The list offers the parsers that write to the chosen Index now. Parsers come from packs: install the source's pack, or build one. See [Build a custom pack](build-a-custom-pack.md).
3. **Create testing version**: saves the configuration as a new testing version. Nothing collects for production yet.

Further down the sheet:

- **Collection runtime**: choose the **Collector node** that runs the source. For an HTTP push source the sheet shows **Control-plane receiver** instead: the Control Plane hosts the address, and no Node or Indexer is needed.
- **Input policy**: the settings of the input kind (for example the file path, the listening port, the event log channels or the polled address) and the **Initial collection position**: only new records, or everything still kept at the source.
- **Health thresholds**: the longest gap between deliveries and the volume range Atlas treats as normal.
- **Reason**: a **Change reason** kept with the version and in the audit trail.

## Test the connection and a sample

From **Next step**, or from **Connection tests** and **Sample evaluations** on the page:

- **Test connection** runs a short test on the assigned collector. Choose the **Network policy** (public addresses only, or also the tenant's own networks) and the **Probe timeout**, give a **Reason** and select **Run connection test**. The result appears under **Connection tests**.
- **Evaluate sample** runs 1 to 100 sample records, pasted as JSON objects, through the chosen parser. Enter a **Reason** and select **Evaluate sample**. The result shows how many records Atlas **Would store**, **Would drop** or **Would store partly parsed**, and lets you open each record to see what the parser made of it. A sample passes when every record is read whole. Nothing is stored, and the sample values are not kept.

An HTTP push source needs no connection test: its first stored event proves the connection.

## Activate a source

<figure><picture><source srcset="../.gitbook/assets/atlas-data-source-activate-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-source-activate.webp" alt="The Activate sheet of a source: the deployment preview, the activation gates all passed, the estimated usage and More actions"></picture><figcaption><p>Activation shows what will run where, and what it will cost, before it starts.</p></figcaption></figure>

On the source's page, select **Activate**.

1. **Deployment preview**: the collector that will run the source, its Node configuration version, how many inputs it adds, and when the preview expires.
2. **All pre-deployment gates passed**: under **Activation gates**, every condition is checked again. This line means you can go on; otherwise each blocker is listed.
3. **Estimated usage**: expected events and input per day, the stored volume after 30 days and its monthly cost at the storage price. The estimate uses your declared cadence and volume and the evaluated sample.
4. **More actions**: **Preview again** builds a fresh preview, for example after the old one expired.

Further down the sheet, **Runtime contribution** lists the inputs the collector will run, with their type and destination Index. The footer reads **Ready to activate** when every gate passed, or **Activation is blocked**. Enter the **Activation reason** further down the sheet, then select **Activate source**.

The source then shows **Activating** until the collector applies it, and **Awaiting first event** until an Indexer has stored an event. Only then does it become **Ready**.

For an HTTP push source, the sheet shows **Store this sender credential now** with the **Endpoint** and the **Bearer token**. Copy both before you close the sheet: the token is shown once and cannot be shown again.

## Collect older events

A source collects what comes from its start on. A backfill collects what a file or a Windows event log held before, and ends exactly where live collection began. The events are read with the parser, the rules and the retention of today, so they can raise alerts.

Open the source, then **Backfill**:

1. Under **New backfill**, enter a **Reason** and how many files or logs to look at, up to 512. Select **Look for older events**. The Node tells what it found. Nothing is collected yet.
2. Check the list, the Index and what is **Not collected**, for example compressed files.
3. Tick the box under the list, then select **Start the backfill**.

**Backfills** then shows how much is read, how many events were collected, and how far each file or log is. A backfill goes on when you leave the page, and waits while the Node has no room for more records. **Pause** stops it for a while and **Resume** goes on at the same place. A backfill that you **Cancel** cannot go on: a new one reads everything again, so those events are there twice.

One backfill of a source runs at a time, and the source has to be active or paused. Other kinds of sources have none: Kafka keeps its older events itself, and a sender over syslog or HTTP has to send them again.

## Pause, move, quarantine or retire a source

<figure><picture><source srcset="../.gitbook/assets/atlas-data-source-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-source-actions.webp" alt="The More source actions menu of an active source: Take over a saved place, Move to another collector, Pause collection, Quarantine source and Retire source"></picture><figcaption><p>Pause, move, quarantine or retire a source from its page.</p></figcaption></figure>

On the source's page, select **More source actions** (the button with three dots next to **Activate**).

1. **More source actions**: the menu of what you can do with the source in its current state.

| Action | What it does |
| --- | --- |
| **Take over a saved place** | For a source that was set up anew. The Node still knows how far the earlier one was read, and this source goes on from there, so nothing is read twice and nothing is left out. Enter a **Reason**, then select **Look for the saved place** under **More actions**. Compare what the Node has with this source, confirm it, and select **Take over the place**. |
| **Move to another collector** | Moves an active source to another collector Node in one step. Choose the destination collector, review the impact, give a reason and select **Move source**. |
| **Pause collection** | Stops collecting but keeps the configuration, position and evidence. Resume with **Reactivate**. |
| **Quarantine source** | Withdraws a suspect source from collection and switches off its HTTP receiver. Nothing already collected is deleted. Review the rules, findings and reports that used the source before you release it. A quarantined source shows **Release from quarantine** here; release returns it to **Paused**. |
| **Retire source** | Ends collection for good. Its history stays as long as the [audit trail](../data-management/indexes.md#change-retention) is kept. |

An HTTP push source also has **Rotate sender credential**: it stops the old token at once and shows a new one a single time.

Each of these opens a sheet with a preview of the change and an expiry, and asks for a reason. A greyed-out action shows why when you point at it.

## Receive events over HTTP

<figure><picture><source srcset="../.gitbook/assets/atlas-data-http-collectors-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-http-collectors.webp" alt="The HTTP collectors tab: three HTTP collectors with the URL senders post to, their destination Index, status and last event, a Status filter and the Build a pack button"></picture><figcaption><p>HTTP collectors receive events that outside systems push to Atlas.</p></figcaption></figure>

An HTTP collector is an address an outside system sends events to. Atlas pulls nothing; the sender pushes batches with a token. A pack with an HTTP push input creates the collector and shows its token once, when it installs.

Open the **HTTP collectors** tab of **Collection**.

1. **Status**: narrows the list to collectors that are **Receiving** or **Switched off**. **Index** narrows it to collectors that write to one Index.
2. **Build a pack**: opens the pack builder with an HTTP push input ready to configure. This is how you create a collector. See [Build a custom pack](build-a-custom-pack.md).
3. **URL**: the address every HTTP collector receives at. The token is never part of it.
4. **Switched off**: this collector refuses events until someone switches it on again.

Select a row to open its actions. **Switch off** stops accepting events without removing the collector; a switched-off collector offers **Switch on** instead. **Replace token** gives the collector a new token and shows it once; the present one stops working at once, so give the new one to every sender. **Delete** removes it: its token stops working at once, and a pack that created it does not bring it back on later upgrades. Tick several rows and select **Delete selected** to remove them together.

The sender posts each batch to the **URL** with the token as a bearer token in the request's authorization header, and may compress the batch with gzip. A batch is a JSON array (one record per element), one JSON object, or text with one record per line. One batch holds at most 25 MiB. Atlas accepts a batch once it is stored durably, which can be before it is searchable: while no Indexer answers, it waits on the disk of the Control Plane that took it. A sender that gets no answer sends the same batch again; it is stored once.

{% hint style="danger" %}
The token lets anyone write to the collector's Index. Keep it secret. If it leaks or gets lost, use **Replace token** (for a governed HTTP push source, **Rotate sender credential**).
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See sources, their pages and history | `collector_sources:read` |
| Create, configure, test, activate, pause, quarantine, release, move, backfill or retire a source | `collector_sources:manage` |
| See the HTTP collectors tab | `collectors:read` |
| Switch an HTTP collector off or on, replace its token, or delete it | `collectors:manage` |
| Choose a destination Index | `indexes:read` |
| Store a credential a source needs | `secrets:manage` |

Without the permission, an action stays visible with a tooltip that names it, for example **Requires collector_sources:manage.**

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Sources are not available to you** | Your roles do not include `collector_sources:read`. | Ask an administrator for the permission. |
| A Readiness check stays red | That step is not proven yet. Its sentence says what is missing. | Follow **Next step**, or do what the check's sentence says. |
| **Resolve every activation blocker before continuing.** | A gate failed when the activation preview was built. | Read the blockers under **Activation gates**, fix them, then use **Preview again**. |
| The source stays **Awaiting first event** | The collector applied the source, but nothing reached an Indexer yet. | Check that the data source is producing events and that the collector Node is online on the **Collectors** tab. |
| Readiness shows **Degraded** after it was **Ready** | The collector is offline, or the parser cannot read many of the lines. | Read **Lines the parser reads** and **Health issues**. |
| A sender's batches are refused | The token is wrong or the collector was deleted or switched off, or the batch is too large. | Check the collector's **Status**, use the token from the install result, and split batches above 25 MiB. |

To look up a code from **Copy error details**, see [Error codes](../reference/error-codes.md).

## Next steps

- [Add and manage telemetry inputs](collector-inputs.md)
- [Find and fix partly parsed records](fix-partly-parsed-records.md)
- [Install a pack](packs.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Manage Indexes](../data-management/indexes.md)
