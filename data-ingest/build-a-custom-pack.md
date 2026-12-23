---
description: "Author a custom pack in the Atlas pack builder: its inputs, a parser tried on sample events, the field model, the Index, a Data View, a dashboard, Detection Rules and install settings. Keep it as a draft, record its versions, then review and install it."
tags: [Packs, Pack builder, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-28"
updatedAt: "2026-12-05"
---

# Build a custom pack

The pack builder makes a pack in the Console for a source no catalog pack covers. You describe where the events come from, try a parser on sample events, list the fields, add content and install settings, then install the pack like any other. Until you install it, the pack is a draft that anyone in the realm who may manage packs can continue.

A builder pack never claims to be first-party. Atlas shows it as **Authored in this realm**: never signed, and recorded with the person who installed each version.

You can also write a pack by hand in any text editor and zip it. [Pack format](../reference/pack-format.md) describes every file and field.

| You want to | Read |
| --- | --- |
| Start a pack or continue a draft | [Open the pack builder](#open-the-pack-builder) |
| Find your way around a draft | [Work in a draft](#work-in-a-draft) |
| Say where the events come from | [Choose where the events come from](#choose-where-the-events-come-from) |
| Parse the events and try it on samples | [Build the parser](#build-the-parser) |
| Add the fields, the Index and the content | [Model the fields](#model-the-fields) |
| Install the pack | [Review and install](#review-and-install) |
| Ship a new version | [Ship a new version of a custom pack](#ship-a-new-version-of-a-custom-pack) |

## Before you begin

- Your role holds `packs:manage` to start, continue and install packs in the builder. With `packs:read` alone, the page shows the built packs. See [Who can do what](#who-can-do-what).
- `pipelines:simulate` to try the parser on sample events.
- The realm allows packs authored here: **Allow packs authored in this realm** on the **Trust** tab of **Packs** is on, which is the default. See [Choose which archives your realm trusts](packs.md#choose-which-archives-your-realm-trusts).
- For Node inputs: a Node Policy that runs the `collector` role, chosen when you install. See [Add and manage telemetry inputs](collector-inputs.md).
- Sample events from the source, one per line.

## Open the pack builder

Open **Packs** in the **Data Ingest** navigation group and select **Build a pack**. **Build a pack** also appears on the **Inputs** tab of **Collection**, and on the **HTTP collectors** tab, where it opens a new pack with an HTTP push input ready to set up.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-home-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-home.webp" alt="The Pack builder page: the Drafts and Built packs views, the New pack button and three drafts with their version, what they continue, problems to fix, versions kept and when they were saved"></picture><figcaption><p>The pack builder keeps every pack you are building as a draft.</p></figcaption></figure>

1. **Built packs**: the packs installed from the builder, with their **Identifier**, **Installed version** and when they were **Installed**. Select **Continue developing** on a row to work on its next version. **Drafts** lists the packs in progress.
2. **New pack**: start a pack. It is a draft from its first moment.
3. **Branch firewall**: a draft. Select it to continue. **Continues** says whether it is **A new pack** or the next version of an installed one.
4. **Problems**: how many problems the draft has left to fix, or **None**. **Versions kept**, **Last saved by** and **Saved** follow.

To remove a draft, select **Discard** on its row and confirm with **Discard draft**. The draft and the versions kept with it are removed. An installed pack is not changed.

## Work in a draft

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-draft-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-draft.webp" alt="A pack draft in the pack builder: the section list, the Problems count, More draft actions, Review and install, the Index name and Add input in the Data source section"></picture><figcaption><p>A draft holds everything the pack will install. It saves by itself as you work.</p></figcaption></figure>

1. **Data source** to **Versions**: the sections, in four groups. **Data** holds **Data source**, **Sample events**, **Parsing**, **Fields** and **Indexes**. **Content** holds **Data Views**, **Dashboards**, **Detection Rules** and **More content**. **Pack** holds **Pack details** and **Install settings**. **Release** holds **Review** and **Versions**.
2. **Problems**: how many problems are left to fix, for example **1 to fix**. **Ships** beside it counts what the pack installs, and **Draft** says when and by whom it was last saved.
3. **More draft actions**: **Download archive** keeps a copy of the pack archive once nothing is left to fix, and **Discard draft** removes the draft.
4. **Review and install**: check the pack and install it. See [Review and install](#review-and-install).
5. **Index name**: the Index the pack writes to. It is created when the pack is installed, and the installer can write another name.
6. **Add input**: add a place the events come from. See [Choose where the events come from](#choose-where-the-events-come-from).

A draft is saved shortly after each change. Saving installs nothing. Leaving the page before the last change is saved asks first.

If someone else saves the same draft while you have it open, **This draft was saved elsewhere** appears and nothing of yours is saved over it. Select **Open the saved draft** to continue from what they saved. What is only on your page is discarded.

### Keep and restore versions

**Versions** lists every version saved or installed, newest first, with its **Version**, what it was **Recorded as**, its **Note**, **By** and **When**.

1. Select **Save version** to keep the draft as it is now. Write **What is in it** and select **Save version**. Nothing is installed.
2. Select a version to see **What changed since**: each **Section** with what it held **In this version** and **In the draft now**.
3. Select **Restore this version**, then **Restore**, to bring its content back into the draft. The draft keeps its own version number and identifier. Save a version first to keep what the draft holds now.

Installing the pack, or upgrading the pack it continues, records a version by itself with the **Archive SHA-256** of what was installed. A draft keeps at most 500 versions. Versions are never edited.

## Describe the pack

On **Pack details**, under **Identity**, enter what installers see in the catalog and on every installed copy.

| Field | Rule |
| --- | --- |
| **Name** | Required, up to 120 characters, for example `Acme Firewall`. |
| **Identifier** | Lowercase letters, digits and hyphens. An installed pack keeps its identifier. |
| **Version** | A version such as `1.0.0`. |
| **Maintained by** | Required: who maintains the pack. |
| **Description** | Required: what the pack collects, how it parses it and the content it ships. |
| **Domain** | **Security**, **Observability**, **Application**, **Infrastructure** or **Compliance**. |
| **Category** | Required. Choose one the catalog already uses or type one. |
| **Technology vendor** | The product the data comes from. Its logo shows as a monogram. |

**Compatibility** sets the platform versions the pack supports and the packs it needs, each with its own version range. Under **Setup guide**, write in **Guide** how to point the source at PolarStrike, in Markdown. It shows on the pack before and after it is installed.

Text in a builder pack uses " | " or a comma, never a long dash. The builder flags text that contains one.

## Choose where the events come from

On **Data source**, select **Add input** and choose the kind. A pack holds at most 64 inputs.

| Kind | What it collects | Settings |
| --- | --- | --- |
| **Windows Event Log** | Event Log channels read by the Nodes of a Node Policy. | **Event Log channels**. Each channel keeps its own position. Wildcards such as `Microsoft-Windows-*/Operational` match what each host has. |
| **Log files** | Files a Node tails, by path or pattern. | **Where the files are**, with **Add location** for more, and **Operating systems**: **Linux**, **Windows**, **macOS**. |
| **Syslog over UDP**, **Syslog over TCP** | A syslog listener on a Node or an Indexer. | **Port** and **Runs on**: **A Node or an Indexer, chosen at install**, **A Node** or **An Indexer**. |
| **systemd journal** | journald entries read by Linux Nodes. | **Units**. Empty reads every unit. |
| **HTTP push endpoint** | A URL and token an outside system sends events to. | **Collector name**. Installing the pack creates the collector and shows its URL and token once. It then appears on the **HTTP collectors** tab of **Collection**. |
| **SaaS API pull** | A JSON API a Node polls on a schedule, with a credential stored as a secret. | **API URL**, **Method**, **Read every (seconds)** and **Credential header**, whose value installers choose from a stored secret. Under **Response**: **Records**, and **Next page** with **Sent back as** for reading page by page. |
| **macOS unified log** | Unified log events collected by macOS Nodes. | Under **macOS unified logs**: what to read and from where. |
| **Object storage** | Event objects from S3, Azure Blob or Google Cloud Storage. | Under **Object storage**: where the objects are, with a stored credential. |
| **Kafka** | Records consumed from a Kafka topic. | Under **Kafka stream**: brokers, topic and starting position, with **Authentication**. |

Every input also has a **Name** and an **Identifier**. The identifier is kept across versions, so an upgrade updates the input instead of replacing it. **Collect as soon as the pack is installed** decides whether it starts collecting at install. **Parser** chooses which of the pack's parsers its events run through.

Under **What the installer is asked**, **The installer can turn it on or off, and change where it reads** is on for a new input. The list below it shows what the installer is then asked, with what it starts as. Turn it off when the input must read exactly what the pack says.

An input can also write to another Index, install only when a setting has a given value, attach **Static fields**, and use the settings its collector supports, such as **Multiline events**, **TCP framing**, **Request headers** and **Query parameters**. A credential refers to a **Stored secret** install setting. Credential values cannot be saved in a draft or its archive.

A pack without inputs ships content only, over an Index another source fills. A pack must ship at least one input, Data View, dashboard or Detection Rule.

## Build the parser

On **Parsing**, the parser holds the processors an input's events run through, in order. A new pack has one parser for all its inputs.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-parsing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-parsing.webp" alt="The Parsing section of the Branch firewall draft: Add parser, the sample events notice, what happens to an event that cannot be parsed, Add processor and the five processors of the parser"></picture><figcaption><p>The parser runs each event through its processors in order.</p></figcaption></figure>

1. **Add parser**: add a parser for an input whose events are written another way. It gets its own tab beside **The pack's parser**, and you choose it on the input. A pack holds up to 32 more.
2. **Open sample events**: see what the parser produced from each sample. See [Try it on sample events](#try-it-on-sample-events).
3. **When an event cannot be parsed**: kept, the default, stores it in its Index as it arrived, with the step that could not read it and why; or dropped. See [Find and fix partly parsed records](fix-partly-parsed-records.md).
4. **Add processor**: add a step. Choose the **Processor type** and fill in its settings. A parser holds at most 256 processors.
5. **Dissect**: a processor in the list, with the field it **Reads** and its **Status**, **Ready** or **Needs a value**. Select it to change it, move it up or down, or remove it.

| Processor | Use |
| --- | --- |
| **JSON**, **Key/value**, **CEF**, **LEEF**, **Syslog**, **Windows Event** | Parse a structured format. |
| **Dissect** | Split by a **Dissect pattern** such as `%{timestamp} %{level} %{message}`. |
| **Grok** | Match **Grok patterns** such as `%{IPV4:client_ip} %{WORD:method}`. |
| **Date** | Parse a timestamp with **Accepted formats** such as `%Y-%m-%dT%H:%M:%S%.fZ`. |
| **Rename field**, **Set value**, **Remove fields** | Shape fields. |
| **Lowercase**, **Uppercase**, **Search and replace**, **Split value**, **Convert type** | Normalize values. |
| **GeoIP** | Add location fields for an IP address field. |
| **Fingerprint** | Hash fields into a stable identifier. |
| **Redact** | Hash, mask or drop a sensitive value. |

### Try it on sample events

1. Write the **Index name** on **Data source** first.
2. On **Sample events**, paste real events in **Sample events, one per line**, at most 100.
3. Select **Parse samples**. The samples run through the parser on an Indexer, apart from your data: nothing is stored and no detection runs.
4. Read **Parsed samples**:

   | Column | Meaning |
   | --- | --- |
   | **Sample event** | The sample text. |
   | **Result** | **Parsed**, **Dropped** or **Failed**. |
   | **Fields** | How many fields the event produced. |
   | **Why** | Why it failed, the required fields it is missing, or **Nothing to fix**. |
   | **Differs from installed** | When the Index already has an installed parser: whether this draft parses the sample differently. |

5. Select a result to open **Parsed event**, with every field it produced and **Search fields**.

Sample events are never saved in the pack. Changing the processors or the samples clears the results, so the rows always match what ran.

## Model the fields

On **Fields**, list the fields the parser produces. Each row has a **Field**, for example `user.name`, a **Type** (**Keyword**, **Text**, **Whole number**, **Decimal number**, **True or false**, **IP address** or **Date**), whether **Every event** must carry it, and a **Description**.

- Select **Add** followed by the count of **parsed fields** to add every field the samples produced that is not listed yet.
- Select **Add field** to add one. Turn on **Every event must carry it** for a required field. The list holds at most 2,048 fields.

Parsing the samples flags an event that is missing a required field. The installed pack lists these fields as its field contract.

## Choose the Index and the content

The **Index name** on **Data source** is the Index the pack writes to. The rest has its own sections:

| Section | What you set |
| --- | --- |
| **Indexes** | Each Index the pack creates, with its name, description and how long events are kept. |
| **Data Views** | What people choose in Discover: its name, what it reads and its time field. |
| **Dashboards** | Dashboards built the way you build any dashboard. See [Build a dashboard](../analytics/build-a-dashboard.md). Titles read **Pack name \| Dashboard name**. |
| **Detection Rules** | Select **Add rule** for each rule, at most 256. |
| **More content** | Saved searches, reports, lookup tables, search macros and models. Who receives a report is chosen on the installed report. |

Each Detection Rule has a **Name**, an **Identifier**, a **Severity**, a **Risk score** from 0 to 100, the query, a **Description**, **ATT&CK techniques** and **Tags**. The editor supports the same rule types and settings as the Detection Rule editor. Rules install switched off. Turn on **Recommend enabling** so installers can switch a rule on when they install.

The panels of a dashboard are drawn from the samples you parsed, or from example events when there are none. Nothing is searched, so a search panel is drawn once the pack is installed.

A lookup table is written in cells, or pasted from a spreadsheet. A search macro has a name, its arguments and its query. A model has its kind, channel, version, notes and a bundle file of up to 2 MiB. A larger model bundle goes through [Import a pack archive](packs.md#import-a-pack-archive).

When the pack is built, each query is limited to the Index the installer chooses, the way first-party packs limit theirs.

## Declare install settings

**Install settings** lists what installers fill in, with its **Setting**, **Type**, whether it is required **At install**, who it was **Added by** and **What it does**.

Rows **Added by** **The builder** come from the draft itself: the destination Index, whether each input collects and where it reads, the listen port of each syslog input, and the credential of each SaaS API pull. Credentials are stored secrets; their values never enter the pack.

Select **Add setting** for each extra value installers fill in, at most 128.

| Field | Rule |
| --- | --- |
| **Label** | Required: the label installers see. |
| **Key** | Lowercase letters, digits and underscores, different from every other setting. Inputs read the setting by its key. |
| **Type** | **Text**, **Whole number**, **Decimal number**, **On or off**, **One of a list**, **Index**, **Stored secret**, **Stored secret file**, **Path** or **Duration**. |
| **Options** | For **One of a list**: the choices. |
| **Default** | Optional. A **Stored secret** has no default. |
| **Minimum**, **Maximum** | For numbers. |
| **Help text** | Optional guidance. |
| **Required at install** | Installers must give a value. |

## Review and install

Open **Review**, or select **Review and install** at any time.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-review-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-review.webp" alt="The Review section of the Branch firewall draft: the problem left to fix, the section it is in and who found it"></picture><figcaption><p>Review lists what is left to fix. Once nothing is, it lists what the pack ships.</p></figcaption></figure>

1. **What to fix**: a problem left in **Problems to fix**, such as **Enter who maintains this pack.** Select it to go to its section.
2. **Where**: the section the problem is in.
3. **Found by**: **Builder** for a problem the builder found, **Control Plane** for a part the Control Plane refuses.

Once the draft has no problems and stops changing, the Control Plane checks the pack with the rules an installation applies. **Checking the pack** shows while it runs. Then **Ready to install** appears, or **Needs other packs first** with the packs to install before it. Nothing is installed by this check.

**What the pack ships** then lists each part with what it **Ships**, its **File** and its **Size**, with **Search files**:

| Ships | Holds |
| --- | --- |
| **Manifest** | The pack's identity, its inputs, settings and contents, and the realm that authored it. |
| **Parser** | One per parser. |
| **Data View**, **Dashboard**, **Detection Rule** | One per item. |
| **Saved search**, **Report schedule**, **Lookup**, **Search macro** | One per item. |
| **Model release**, **Model bundle** | Each model and its bundle file. |
| **Field contract** | The field names on **Fields**. |
| **Setup guide** | The guide from **Pack details**. |
| **Builder source** | What the builder reopens the pack from. It holds no secret and no sample event. |

To install:

1. Select **Review and install**. The install sheet opens with **Authored in this realm**.
2. Set the settings and, for Node inputs, the Node Policy that runs the collector, then select **Install**.

The **Pack installed** sheet shows the result and, for an HTTP push input, the collector's token once. See [Install a pack from the catalog](packs.md#install-a-pack-from-the-catalog). After the install, the draft's version moves to the next patch version, ready for your next change.

## Ship a new version of a custom pack

1. On the **Installed** tab of **Packs**, open the pack and select **Edit in pack builder** under its more actions. **Continue developing** on **Built packs** does the same.
2. The builder opens the draft that continues the pack, or starts one from the installed pack. It proposes the next patch version. The identifier is fixed and the new version must be higher.
3. Change the draft and parse the samples again. **Differs from installed** shows where the new version parses differently.
4. Select **Review upgrade**. The upgrade sheet opens. Inputs keep their identity, settings keep their installed values, and local tuning is kept or offered as a decision.
5. Preview the plan and apply the upgrade. See [Upgrade a pack](pack-lifecycle.md#upgrade-a-pack).

A pack has one draft that continues it. If its parsing, fields and content cannot be recovered from the installed pack, a banner says so: author them again before installing, or the new version removes them. A catalog or imported pack opened in the builder says it was not made in the pack builder; it changes through its own upgrades.

## Limits

| Item | Limit |
| --- | --- |
| Inputs | 64 |
| Processors per parser | 256 |
| Parsers beside the pack's own | 32 |
| Fields | 2,048 |
| Detection Rules | 256 |
| Install settings you add | 128 |
| Sample events | 100 per run |
| Versions kept with a draft | 500 |
| Size of a draft | 4 MiB |
| Indexes | 64 |
| Data Views | 128 |
| Dashboards | 128 |
| Panels per dashboard | 128 |
| Saved searches, reports, lookup tables, macros and models | 512 |
| Model bundle | 2 MiB, within the 4 MiB draft |

## Who can do what

| Action | Permission |
| --- | --- |
| Open the builder and see the built packs | `packs:read` |
| Start, continue, discard and restore drafts; save versions | `packs:manage` |
| Parse sample events | `pipelines:simulate` |
| The Control Plane's check, **Review and install**, **Review upgrade**, **Edit in pack builder** | `packs:manage` |

A button you cannot use is greyed out, and its tooltip says why. See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Installing packs requires packs:manage.** | Your role cannot install packs. | Ask an administrator for `packs:manage`. |
| **Parsing sample events requires pipelines:simulate.** | Your role cannot try a parser. | Ask an administrator for `pipelines:simulate`. |
| **Write the Index name under Data source first.** | Samples are parsed for that Index. | Write the **Index name**. |
| **Paste at least one sample event.** | **Sample events** is empty. | Paste real events, one per line. |
| **The pack ships nothing yet** | The draft has no input, Data View, dashboard or Detection Rule. | Add at least one. |
| **Fix the problems first.** on **Download archive** | **Problems** is not zero. | Open **Review** and fix each row. |
| **This draft was saved elsewhere** | Someone saved the draft since you opened it. | Select **Open the saved draft**. |
| **The draft could not be saved** | The Control Plane did not take the save. | Select **Try again**. The banner gives the reason. |
| A problem **Found by** the **Control Plane** | A part breaks a rule an installation applies. | Fix it in the section **Where** names. |
| An install refused because the realm does not allow packs authored here | **Allow packs authored in this realm** is off. | Turn it on. See [Choose which archives your realm trusts](packs.md#choose-which-archives-your-realm-trusts). |
| An install refused because the version is not higher | The version is the same as, or older than, the installed one. | Raise the **Version** on **Pack details**. |
| Starting a draft refused because another draft continues the pack | A pack has one draft that continues it. | Continue that draft from **Drafts**. |
| Saving a version refused because the draft is full | The draft keeps 500 versions. | Install the pack, discard the draft and continue the pack from **Built packs**. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md#packs).

## Next steps

- [Pack format](../reference/pack-format.md)
- [Install a pack](packs.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Find and fix partly parsed records](fix-partly-parsed-records.md)
- [Configure sources](sources.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
