---
description: "Author a custom pack in the Atlas pack builder: its log types and event maps, its inputs, a preview on real events, test cases, Indexes, Data Views, dashboards, Detection Rules and install settings. Keep it as a draft, record its versions, then review and install it."
tags: [Packs, Pack builder, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-28"
updatedAt: "2026-12-27"
---

# Build a custom pack

The pack builder makes a pack in the Console for a source no catalog pack covers. You say how each log is read and becomes an OCSF document, try that on real events, say how the events arrive, add content and install settings, then install the pack like any other. Until you install it, the pack is a draft that anyone in the tenant who may manage packs can continue.

A builder pack never claims to be first-party. Atlas shows it as **Authored in this tenant**: never signed, and recorded with the person who installed each version.

You can also write a pack by hand in any text editor and zip it. [Pack format](../reference/pack-format.md) describes every file and field.

| You want to | Read |
| --- | --- |
| Start a pack or continue a draft | [Open the pack builder](#open-the-pack-builder) |
| Find your way around a draft | [Work in a draft](#work-in-a-draft) |
| Say how each log is read and becomes OCSF | [Add the log types](#add-the-log-types) |
| Say how the events arrive | [Choose where the events come from](#choose-where-the-events-come-from) |
| Try the parsing on real events | [Try it on sample events](#try-it-on-sample-events) |
| Add Indexes, Data Views, dashboards and Detection Rules | [Add the content](#add-the-content) |
| Install the pack | [Review and install](#review-and-install) |
| Ship a new version | [Ship a new version of a custom pack](#ship-a-new-version-of-a-custom-pack) |

## Before you begin

- Your role holds `packs:manage` to start, continue and install packs in the builder. With `packs:read` alone, the page shows the built packs. See [Who can do what](#who-can-do-what).
- `pipelines:simulate` to preview events.
- The tenant allows packs authored here: **Allow packs authored in this tenant** on the **Trust** tab of **Packs** is on, which is the default. See [Choose which archives your tenant trusts](packs.md#choose-which-archives-your-tenant-trusts).
- For Node inputs: a Node Policy that runs the `collector` role, chosen when you install. See [Add and manage telemetry inputs](collector-inputs.md).
- Real events from the source, and the vendor's document that lists every event of its log.

## Open the pack builder

Open **Packs** in the **Data Ingest** navigation group and select **Build a pack**. **Build a pack** also appears on the **Inputs** tab of **Collection**, and on the **HTTP collectors** tab, where it opens a new pack with an **HTTP endpoint** input ready to set up.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-home-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-home.webp" alt="The Pack builder page: the Drafts and Built packs views, the New pack button and three drafts with their version, what they continue, problems to fix, versions kept and when they were saved"></picture><figcaption><p>The pack builder keeps every pack you are building as a draft.</p></figcaption></figure>

1. **Built packs**: the packs installed from the builder, with their **Identifier**, **Installed version** and when they were **Installed**. Select one to work on its next version. **Drafts** lists the packs in progress.
2. **New pack**: start a pack. It is a draft from its first moment.
3. **Branch firewall**: a draft. Select it to continue. **Continues** says whether it is **A new pack** or the next version of an installed one.
4. **Problems**: how many problems the draft has left to fix, or **None**. **Versions kept**, **Last saved by** and **Saved** follow.

To remove a draft, open it, select **Discard draft** in its menu, and confirm. The draft and the versions kept with it are removed. An installed pack is not changed.

## Work in a draft

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-draft-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-draft.webp" alt="A pack draft in the pack builder: the list of its sections, the Problems count, More draft actions, and Review and install"></picture><figcaption><p>A draft holds everything the pack will install. It saves by itself as you work.</p></figcaption></figure>

1. **Pack details** to **Versions**: the sections, in four groups. **Pack** holds **Pack details** and **Install settings**. **Logs** holds **Log types**, **Event maps**, **Inputs**, **Preview** and **Tests**. **Content** holds **Indexes**, **Data Views**, **Dashboards**, **Detection Rules** and **More content**. **Release** holds **Review** and **Versions**. A use case or platform pack collects no logs, so it has no **Logs** group.
2. **Problems**: how many problems are left to fix, for example **1 to fix**. **Ships** beside it counts what the pack installs, and **Draft** says when and by whom it was last saved.
3. **More draft actions**: **Download archive** keeps a copy of the pack archive once nothing is left to fix, and **Discard draft** removes the draft.
4. **Review and install**: check the pack and install it. See [Review and install](#review-and-install).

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
| **Pack type** | **Technology**: one technology with every log it writes. **Log format**: a format such as syslog or CEF, for sources no technology pack covers. **Use case**: content for one category across technologies. **Platform**: content about the platform itself. An installed pack keeps its type. |
| **Version** | A version such as `1.0.0`. |
| **Maintained by** | Required: who maintains the pack. |
| **Description** | Required: the logs the pack collects and the content it ships. |
| **Domain** | **Security**, **Observability**, **Application**, **Infrastructure** or **Compliance**. |
| **Category** | Required. Choose one the catalog already uses or type one. |
| **Vendor**, **Product**, **Product versions** | Required for a technology pack: who makes the product whose logs the pack covers, its name, and the versions whose logs the pack reads. |

**Compatibility** sets the platform versions the pack supports and the packs it needs, each with its own version range. Under **Setup guide**, write in **Guide** how to point the source at PolarStrike, in Markdown. It shows on the pack before and after it is installed.

Text in a builder pack uses " | " or a comma, never a long dash. The builder flags text that contains one.

## Add the log types

A log type is one log the technology writes. It says how the events are read and which OCSF attributes they fill. A pack that collects logs needs at least one, and holds at most 256.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-builder-parsing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-builder-parsing.webp" alt="The Log types section of a pack draft: Add log type, the list of log types with their format and status, and the files they read"></picture><figcaption><p>Each log type says how one log is read and becomes OCSF.</p></figcaption></figure>

1. **Add log type**: add a log and say how it is read.
2. **Log types**: each log with its **Format**, how many attributes and events it maps, and its **Status**, **Ready** or **To fix**. Select one to change it.
3. **Files they read**: an Avro schema, a Protocol Buffers descriptor set or a MIB file that a format needs. Most log types need none.

| Part of a log type | What you set |
| --- | --- |
| **Details** | Its **Name** and its **Key**, which never changes once installed. When several log types share an Index, **Takes the events where** holds the condition that picks the events of this one. **Event map** names the map that gives each event its class. |
| **Product** | The product and vendor written to every document of this log. |
| **Format** | **Format layers**, outermost first, such as syslog and then CEF inside it. At most 16. **An event no layer can read** is stored as it arrived, with why it could not be read, or dropped. See [Find and fix partly parsed records](fix-partly-parsed-records.md). |
| **Mapping to OCSF** | Each OCSF attribute, with the source values it is read from or a value that is always the same. At most 2,048. A value no mapping takes is kept under `unmapped`. |
| **Steps** | What runs after the mapping, in order, such as **Grok**, **Convert the type**, **Location of an address** or **Redact**. At most 256. Most log types need none. |
| **Routing** | Rules tried before parsing: drop the event, or store it in another Index. At most 64. |

[Pack log types](../reference/pack-log-types.md) describes every format, mapping option, step and condition.

### Map the events

On **Event maps**, each log type has a map that gives every event the vendor documents its OCSF class and activity. Adding a log type adds its map.

1. Under **Identity**, choose in **Identified by** the 1 to 8 source values that together name the kind of event, such as `System.Provider.Name` and `System.EventID`.
2. Select **Add event** for one event: its identifier, its **OCSF class** and its **Activity**. An identifier that ends in `*` matches every identifier that starts with the rest.
3. Select **Add many** to paste rows from a spreadsheet into **Rows**, or select **Choose a file** below it to read them from a CSV, TSV or text file. A row whose identifier is already in the map replaces that row.

A map holds at most 262,144 rows. An event can also set a severity, the vendor's description and up to 32 attributes that it implies.

## Choose where the events come from

On **Inputs**, select **Add input** and choose the kind. A pack holds at most 64 inputs.

| Kind | What it collects | Main settings |
| --- | --- | --- |
| **Log files** | Lines of log files a Node reads, by path or pattern. | **Where the files are**, **Files not read**, **Encoding**, **Events of several lines**. |
| **Syslog over UDP**, **Syslog over TCP** | A syslog listener on a Node or an Indexer. | **Listen on**. Over TCP also **Message boundaries** and **TLS**. |
| **Windows Event Log** | One Event Log channel read by Windows Nodes. | **Channel**, **When a saved position is gone**. |
| **systemd journal** | Journal entries read by Linux Nodes. | **Units** and **Syslog identifiers**. With neither, the whole journal is read. |
| **macOS unified log** | Unified log entries read by macOS Nodes. | **Predicate**, which picks the entries. |
| **HTTP endpoint** | Events an outside system sends over HTTP. | None. Installing the pack creates the endpoint and shows its address and token once. It then appears on the **HTTP collectors** tab of **Collection**. |
| **HTTP API** | Events a Node reads from a vendor's API on a schedule. | **URL**, **Method**, **Request headers**, **Query parameters**, **Authentication**. For reading page by page, **Next page, in the response** and **Sent back as**. |
| **Object storage** | Event objects from Amazon S3, Google Cloud Storage or Azure Blob Storage. | **Service**, **Bucket or container**, **Object layout**, **New objects found by**, **Authentication**. |
| **Kafka** | Records from a Kafka topic, Azure Event Hubs included. | **Bootstrap brokers**, **Topic**, **Authentication**. |

Every input also has these settings:

| Setting | What it does |
| --- | --- |
| **Name**, **Identifier** | What installers see, and the name the input keeps across versions, so an upgrade changes this input instead of adding another. |
| **Runs on** | A Node, an Indexer or both where the kind allows it. Both lets the installer choose. |
| **Operating system** | For log files: the Nodes that run it. Paths differ between systems, so add one input for each. |
| **Index** | Usually `${index}`, the Index the installer chooses. |
| **Log types** | Every log type whose events arrive on this input. |
| **Keep the original event** | Stores the event as it arrived with each document, so it can be read and parsed again. |
| **Read limit (KiB per second)** | Empty reads as fast as the source writes. |
| **Once installed** | It collects, it is off until turned on, or the installer chooses. |
| **Only when** | Installs the input only when a **One of a list** setting has one value. |

A credential, certificate or key is never part of a pack. The input names an install setting, and the installer chooses a stored secret for it.

## Try it on sample events

On **Preview**, run real events through a log type and see the OCSF documents they become. Nothing is stored and no Detection Rule runs. The events are never saved in the pack.

1. Under **Sample events**, choose the **Log type** and the **Index**. When the Index already has parsing, it runs beside the draft to compare.
2. Say in **Events are separated by** whether a new line or a blank line ends an event, and paste the events in **Events**, at most 100 at once. **Load partly parsed records** fills in events of that Index that were not read completely.
3. Select **Preview** and read **Previewed events**:

   | Column | Meaning |
   | --- | --- |
   | **Event** | The event you pasted. |
   | **Result** | **Stored**, **Partly parsed** or **Dropped**. |
   | **OCSF class**, **Activity** | What the event became. |
   | **Attributes** | How many attributes the document has. |
   | **Why** | What could not be read, another Index the event was routed to, or **Nothing to fix**. |
   | **Differs from installed** | When the Index already has parsing: whether the draft reads the event differently. |

4. Select an event to see its whole document. **Add as test case** keeps the event with the attributes it became.

### Keep test cases

On **Tests**, each case holds real events and the documents they must become, and says **What it proves**. It can also name Detection Rules of the pack that the events must, or must not, set off. A case holds at most 1,000 events and checks at most 512 attributes, or the whole document.

The cases go with the pack. Installing the pack does not run them, so preview the events again after a change.

## Add the content

| Section | What you set |
| --- | --- |
| **Indexes** | Each Index the pack creates, with its description and how long events are kept. Without one, the events go to an Index the installer already has. |
| **Data Views** | What people choose in Discover: its name, what it reads and its time field. |
| **Dashboards** | Dashboards built the way you build any dashboard. See [Build a dashboard](../analytics/build-a-dashboard.md). Titles read **Pack name \| Dashboard name**. |
| **Detection Rules** | Select **Add rule** for each rule, at most 256. |
| **More content** | Saved searches, reports, lookup tables, search macros and models, at most 512. Who receives a report is chosen on the installed report. |

Each Detection Rule has a **Name**, an **Identifier**, a **Severity**, a **Risk score** from 0 to 100, a **Description**, the query, **ATT&CK techniques** and **Tags**. The editor supports the same rule types and settings as the Detection Rule editor. Rules read OCSF attributes and install switched off. Turn on **Recommend enabling it at install** so installers can switch a rule on when they install.

The panels of a dashboard are drawn from the events you previewed, or from example events when there are none. A StrikeQL panel is drawn once the pack is installed.

A lookup table is written in cells, or pasted from a spreadsheet. A search macro has a name, its arguments and its query. A model has its kind, channel, version, notes and a bundle file of up to 2 MiB. A larger model bundle goes through [Import a pack archive](packs.md#import-a-pack-archive).

When the pack is built, each query is limited to the Index the installer chooses, the way first-party packs limit theirs.

## Declare install settings

**Install settings** lists what installers fill in, with its **Key**, **Type**, **Default**, whether it is required **At install** and which parts of the pack read it under **Read by**.

A new pack that collects logs starts with the setting for the Index. Adding a syslog input adds the setting for its port. Select **Add setting** for each extra value, or **New setting** where an input asks for one. A pack holds at most 128.

| Field | Rule |
| --- | --- |
| **Label** | Required: the label installers see. |
| **Key** | Lowercase letters, digits and underscores, different from every other setting. The pack reads the setting as `${key}`. |
| **Type** | **Text**, **Whole number**, **Decimal number**, **On or off**, **One of a list**, **Index**, **Stored secret**, **Stored secret file**, **Path** or **Duration**. |
| **Options** | For **One of a list**: the choices. |
| **Default** | Optional. A stored secret has no default. |
| **Minimum**, **Maximum** | For numbers. |
| **Description** | One or two sentences under the field on the install form. |
| **Required at install** | Installers must give a value. |
| **Asked** | **Always**, or only for one option of a **One of a list** setting. |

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
| **Manifest** | The pack's identity, its inputs, settings and contents, and the tenant that authored it. |
| **Log type**, **Event map**, **Schema file** | One per item under **Logs**. |
| **Data View**, **Dashboard**, **Detection Rule** | One per item. |
| **Saved search**, **Report schedule**, **Lookup**, **Search macro** | One per item. |
| **Model release**, **Model bundle** | Each model and its bundle file. |
| **Test cases** | The cases on **Tests**. |
| **Setup guide** | The guide from **Pack details**. |
| **Builder source** | What the builder reopens the pack from. It holds no secret and no previewed event. |

To install:

1. Select **Review and install**. The install sheet opens with **Authored in this tenant**.
2. Set the settings and, for Node inputs, the Node Policy that runs the collector, then select **Install**.

The **Pack installed** sheet shows the result and, for an **HTTP endpoint** input, its token once. See [Install a pack from the catalog](packs.md#install-a-pack-from-the-catalog). After the install, the draft's version moves to the next patch version, ready for your next change.

## Ship a new version of a custom pack

1. On the **Installed** tab of **Packs**, open the pack and select **Edit in pack builder** under its more actions. **Continue developing** on **Built packs** does the same.
2. The builder opens the draft that continues the pack, or starts one from the installed pack. It proposes the next patch version. The identifier is fixed and the new version must be higher.
3. Change the draft and preview the events again. **Differs from installed** shows where the new version reads them differently.
4. Select **Review upgrade**. The upgrade sheet opens. Inputs keep their identity, settings keep their installed values, and local tuning is kept or offered as a decision.
5. Preview the plan and apply the upgrade. See [Upgrade a pack](pack-lifecycle.md#upgrade-a-pack).

A pack has one draft that continues it. A catalog or imported pack changes through its own upgrades. When one is opened in the builder, **Open a copy** makes a new pack of your own from it, with all of its log types, inputs and content.

## Limits

| Item | Limit |
| --- | --- |
| Inputs | 64 |
| Log types | 256 |
| Format layers, steps, routing rules per log type | 16, 256, 64 |
| Attributes mapped per log type | 2,048 |
| Rows per event map | 262,144 |
| Events previewed at once | 100 |
| Events per test case | 1,000 |
| Detection Rules | 256 |
| Install settings | 128 |
| Saved searches, reports, lookup tables, macros and models | 512 |
| Packs a pack requires | 64 |
| Versions kept with a draft | 500 |
| Size of a draft | 4 MiB |
| Model bundle | 2 MiB, within the 4 MiB draft |

A larger pack can be written by hand and imported. See [Pack format](../reference/pack-format.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open the builder and see the built packs | `packs:read` |
| Start, continue, discard and restore drafts; save versions | `packs:manage` |
| Preview events | `pipelines:simulate` |
| Load partly parsed records | `discover:read`, and read access to the Index |
| The Control Plane's check, **Review and install**, **Review upgrade**, **Edit in pack builder** | `packs:manage` |

A button you cannot use is greyed out, and its tooltip says why. See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Installing packs needs the Packs Manage permission. Ask an administrator for it.** | Your role cannot install packs. | Ask an administrator for `packs:manage`. |
| **Previewing needs the Pipelines Simulate permission. Ask an administrator for it.** | Your role cannot preview events. | Ask an administrator for `pipelines:simulate`. |
| **Name the Index the events go to.** | The preview compares with the parsing of that Index. | Choose or type the **Index** on **Preview**. |
| A message that starts with **Fix the log type first** | The log type has a problem, so it cannot read events yet. | Open it on **Log types** and fix what the message names. |
| **Paste at least one sample event.** | **Events** is empty. | Paste real events. |
| **No input brings this log type. Add it to an input under Inputs.** | A log type has no input. | Open an input on **Inputs** and choose the log type under **Log types**. |
| A problem that says the pack holds nothing yet | A use case or platform pack has no content. | Add a Data View, a dashboard, a Detection Rule or other content. |
| **Fix the problems first.** on **Download archive** | **Problems** is not zero. | Open **Review** and fix each row. |
| **This draft was saved elsewhere** | Someone saved the draft since you opened it. | Select **Open the saved draft**. |
| **The draft could not be saved** | The Control Plane did not take the save. | Select **Try again**. The banner gives the reason. |
| A problem **Found by** the **Control Plane** | A part breaks a rule an installation applies. | Fix it in the section **Where** names. |
| An install refused because the tenant does not allow packs authored here | **Allow packs authored in this tenant** is off. | Turn it on. See [Choose which archives your tenant trusts](packs.md#choose-which-archives-your-tenant-trusts). |
| An install refused because the version is not higher | The version is the same as, or older than, the installed one. | Raise the **Version** on **Pack details**. |
| Starting a draft refused because another draft continues the pack | A pack has one draft that continues it. | Continue that draft from **Drafts**. |
| Saving a version refused because the draft is full | The draft keeps 500 versions. | Install the pack, discard the draft and continue the pack from **Built packs**. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md#packs).

## Next steps

- [Pack log types](../reference/pack-log-types.md)
- [Pack format](../reference/pack-format.md)
- [Install a pack](packs.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Find and fix partly parsed records](fix-partly-parsed-records.md)
- [Configure sources](sources.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
