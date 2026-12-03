---
description: "Author a custom pack in the Atlas pack builder: its inputs, a parser tried on sample events, the field model, the Index, a Data View, a dashboard, Detection Rules and install settings. Keep it as a draft, record its versions, then review and install it."
tags: [Packs, Pack builder, Parsing, Data Ingest, Atlas]
publishedAt: "2026-11-28"
updatedAt: "2026-12-01"
---

# Build a custom pack

The pack builder authors a pack entirely in the Console, for a source no catalog pack covers. You start from the data: where the events come from, sample events, how they are parsed and the fields they carry. Then you add a Data View, a dashboard, Detection Rules and install settings, and name the pack. The builder packages the result as a pack archive that installs like any other pack, so the pack then manages its content and every change is a new version. Until you install it, the pack is a draft that everyone who may manage packs in the realm can continue.

A builder pack never claims to be first-party. Its manifest names the `custom` publisher and the realm that authored it, its identifier starts with `custom-`, and Atlas shows it as **Authored in this realm**: never signed, and recorded with the operator who installed each version.

Open **Packs** under **Data Ingest** and select **Build a pack** (`/atlas/packs/builder`). The page lists the **Drafts** in progress and the **Built packs** installed from the builder.

<figure><picture><source srcset="../.gitbook/assets/atlas-pack-builder-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-pack-builder.png" alt="The Data source section of the pack builder with a log file input, and its section menu on the left"></picture><figcaption><p>The pack builder with a log file input.</p></figcaption></figure>

## Before you begin

- `packs:manage` lists, starts, continues and installs packs in the builder. With `packs:read` alone the page shows the built packs. See [Permissions](../reference/permissions.md).
- `pipelines:simulate` to try the parsing on sample events.
- The realm allows packs authored here: **Allow packs authored in this realm** on the **Trust** tab is **Allowed**, which is the default. See [Install a pack](packs.md#control-which-archives-your-realm-trusts).
- For Node inputs: a Node Policy that runs the `collector` role, chosen when you install. See [Add and manage telemetry inputs](collector-inputs.md).
- Sample events from the source, one per line, to check the parsing.

## Open the builder

Start a pack in any of these ways:

- Select **Build a pack** on **Packs**, or on the **Inputs** tab of **Collection**, then **New pack**.
- Select **Build a pack** on the **HTTP collectors** tab. The builder opens with an HTTP push input ready to configure.

A new pack is a draft from its first moment. To continue one, select it under **Drafts**: the list shows its name, version, the installed version it continues, how many problems are left to fix, how many versions it keeps, and who saved it last.

The builder has a menu of sections: **Data source**, **Sample events**, **Parsing**, **Fields** and **Indexes** for the data; **Data Views**, **Dashboards**, **Detection Rules** and **More content** for the content; **Pack details** and **Install settings** for the pack; **Review** and **Versions** for the release. A required field carries a mark, and a section you wrote in shows how many problems it has to fix.

### Drafts are saved as you write

A draft is saved shortly after each change; **Draft** in the header says when and by whom. Saving installs nothing. Leaving the page before the last change is saved asks first.

If someone else saves the same draft while you have it open, **This draft was saved elsewhere** appears and nothing of yours is saved over it. Select **Open the saved draft** to continue from what they saved; what is only on your page is discarded.

To remove a draft, select **Discard** in its row, or **Discard draft** under the menu beside the actions. The draft and the versions kept with it are removed. An installed pack is not changed.

### Keep and restore versions

**Versions** is the draft's ledger: every version saved or installed, newest first, with its note, who recorded it and when.

- Select **Save version** to keep the draft as it is now, with a note of what is in it. Nothing is installed.
- Installing the pack, or upgrading the pack it continues, records a version by itself, with the SHA-256 of the archive that was admitted.
- Select a version to see what changed since, section by section. **Restore this version** brings its content back into the draft; the draft keeps its own version number and identifier. Save a version first to keep what the draft holds now.

A ledger holds at most 500 versions. Versions are never edited.

## Describe the pack

On **Pack details**, enter what installers see in the catalog and on every installed copy.

| Field | Rule |
| --- | --- |
| **Name** | Required, up to 120 characters, for example `Acme Firewall`. |
| **Identifier** | Lowercase letters, digits and hyphens. The helper shows the installed slug, for example **Installed as** `custom-acme-firewall`. An installed pack keeps its identifier. |
| **Version** | A semantic version such as `1.0.0`. |
| **Domain** | **Security**, **Observability**, **Application**, **Infrastructure** or **Compliance**. |
| **Category** | Required, `Custom` by default. |
| **Maintained by** | Required: who maintains the pack. |
| **Technology vendor** | The product the data comes from. Its logo shows as a monogram. |
| **Description** | Required: what the pack collects, how it parses it and the content it ships. |
| **Setup guide (Markdown)** | How to point the source at PolarStrike. It appears on the install result and the installed pack. |

Product text in a builder pack uses " | " or a comma, never an em dash. The builder flags text that contains one.

## Choose where the events come from

On **Data source**, select **Add input** and choose the kind. A pack holds at most 64 inputs.

| Kind | What it collects | Settings |
| --- | --- | --- |
| **Windows Event Log** | Event Log channels read by the Nodes of a Node Policy. | **Event Log channels**: each channel is its own input with its own checkpoint. Wildcards such as `Microsoft-Windows-*/Operational` match the channels each host has. |
| **Log files** | Files a Node tails, by path or pattern. | **Where the files are**, one location under another, and **Operating systems** (**Linux**, **Windows**, **macOS**). |
| **Syslog over UDP**, **Syslog over TCP** | A syslog listener on a Node or an Indexer. | **Port** (installers can change it) and **Runs on**: **A Node or an Indexer, chosen at install**, **A Node** or **An Indexer**. |
| **systemd journal** | journald entries read by Linux Nodes. | **Units**; leave empty to read every unit. |
| **HTTP push endpoint** | A URL and token an outside system sends events to. | **Endpoint name**. Installing the pack creates the endpoint and shows its URL and token once; it then appears on the **HTTP collectors** tab of **Collection**. |
| **SaaS API pull** | A JSON API a Node polls on a schedule, with a credential stored as a secret. | **API URL**, **Method** (`GET` or `POST`), **Poll every (seconds)**, **Credential header** (installers choose a stored secret for its value), **Records JSON pointer**, and optionally **Cursor JSON pointer** with **Cursor request parameter** for incremental reads. |
| **macOS unified log** | The macOS unified logging stream. | Predicate, process filters, log level, format and starting point. |
| **Object storage** | Event objects from supported cloud storage. | Provider, bucket or endpoint, object prefix, polling and manifest settings, with a stored credential reference. |
| **Kafka** | Records from a Kafka topic. | Brokers, topic, group, starting position and supported authentication settings. |

Every input also has a **Name** and an **Identifier**. The identifier is kept across versions, so an upgrade updates the input instead of replacing it. **Collect as soon as the pack is installed** decides whether it starts collecting at install.

### Let the installer decide

**The installer can turn it on or off, and change where it reads** is on for a new input. The sheet lists what the installer is then asked, with what it starts as: whether the input collects, where its files are, the address of an API, the bucket and folder of an object storage, the topic and brokers of a Kafka stream. Several Windows channels are switched one by one. Turn it off when the input must read exactly what the pack says.

Inputs can write to another Index, go through a parser of their own, attach static fields and use conditional install settings. Each input shows the settings its collector supports, such as multiline file handling, journal filters, syslog framing, HTTP headers and query parameters. Credentials refer to **Stored secret** or **Stored secret file** install settings; credential values and credential defaults cannot be saved in a draft or its archive.

A pack without inputs ships content only: a Data View, a dashboard or Detection Rules over an Index another source fills. A pack must ship at least one input, Data View, dashboard or Detection Rule.

## Build the parser

On **Parsing**, the parser holds the processors an input's events run through, in order. A new pack has one parser for all its inputs. When an input's events are written another way, select **Add parser**, build it under its own tab, and choose it on the input. A pack holds up to 32 more. Select **Add processor**, choose the **Processor type**, and fill in its settings. A parser holds at most 256 processors.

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

**When a record fails** decides what happens to a record a processor cannot handle: **Keep it as a failed event, to replay later** (the default) or **Drop it**. A kept record appears on the **Failed events** tab of **Collection**. See [Fix failed events](fix-failed-events.md).

### Try it on sample events

1. Write the Index name first, on **Data source**.
2. On **Sample events**, paste real events, one per line, at most 100.
3. Select **Parse samples**. The samples run through the open parser on an Indexer, isolated: nothing is stored and no detection runs.
4. Read the counts (parsed, failed, dropped, and missing a required field) and the **Preview results**:

   | Column | Meaning |
   | --- | --- |
   | **#** | The sample's line. |
   | **Sample** | The sample text. |
   | **Result** | **Parsed**, **Dropped** or **Failed**. |
   | **Why** | The failure, or the required fields a parsed record is missing. |
   | **Fields** | How many fields the record produced. |
   | **Differs from installed** | Shown when the Index already has an active pipeline: whether this draft parses the sample differently. |

5. Select a result to list every field it produced, with **Find a field** to search them.

Sample events are never saved in the pack. Changing the processors or the samples clears the preview, so the rows always match what ran.

## Model the fields

On **Fields**, list the fields the parser produces: the pack's event schema. Each row has a **Field** (for example `user.name`), a **Type** (`keyword`, `text`, `long`, `double`, `boolean`, `ip` or `date`), a **Description** and **Required**.

- Select **Add** followed by the count of **previewed fields** to add every field the samples produced that is not listed yet.
- Select **Add field** to add one. The model holds at most 2,048 fields.

Parsing the samples flags a parsed record that is missing a **Required** field. The installed pack lists these fields as its field contract.

## Choose the Index and the content

Write the **Index name** on **Data source**. It is created when the pack is installed, and the installer can write another: the pack's content follows. The rest has its own sections:

| Section | What you set |
| --- | --- |
| **Indexes** | Add each Index the pack creates, with its name, description and how long events are kept. |
| **Data Views** | Add what people choose in Discover: its name, what it reads and its time field. |
| **Dashboards** | Build dashboards the way you build any dashboard: add visualizations and text, drag and resize them, add controls, and change the settings. See [Build a dashboard](../analytics/build-a-dashboard.md). Titles read **Pack name \| Dashboard name**. |
| **Detection Rules** | Select **Add rule** for each rule, at most 256. |
| **More content** | Add saved searches, reports, lookup tables, search macros and models. Who receives a report is chosen on the installed report. |

Each Detection Rule has a **Name**, an **Identifier**, a **Severity** (`info`, `low`, `medium`, `high` or `critical`), a **Risk score** from 0 to 100, the **StrikeQL query**, a **Description**, **ATT&CK techniques** and **Tags**. Rules install switched off. Switch on **Recommend enabling** so installers can switch the rule on when they install.

**Detection behavior** supports query, threshold, new terms, sequence, correlation, building block, anomaly and indicator-match rules. Set the schedule, lookback, alert limits, suppression, investigation guide and recommended actions in the same editor. Type-specific controls are shared with the standalone Detection Rule editor.

The panels of a dashboard are drawn from the samples you parsed, or from example events when there are none. Nothing is searched, so a StrikeQL panel is drawn once the pack is installed. Samples are not kept in the draft or the archive.

Under **Pack details**, set platform version ranges and required packs in **Compatibility**. Required packs can have their own version ranges. **Branding** accepts existing vendor logo identifiers and provenance.

A lookup table is written in cells, or pasted from a spreadsheet, and can be added to events without a search asking for it. A search macro has a name, its arguments and its StrikeQL. A model has its kind, channel, version, notes and a bundle file. Bundles are retained inside the draft and its versions, and exported as their original binary bytes. The builder accepts bundles up to 2 MiB each within the complete draft's 4 MiB limit. Larger model bundles must use the existing pack archive import flow. A model kind and version already published cannot be replaced with different bytes or a different channel.

On export, each query is scoped to the pack's Index, the way first-party packs scope theirs:

{% code title="A rule query as the pack ships it" %}
```strikeql
_index = "${index}" AND (action = "login" AND outcome = "failure") | stats count by user.name
```
{% endcode %}

A query that already names `${index}` is kept as written.

## Declare install settings

On **Install settings**, **Settings the builder declares** lists the settings installers choose without you declaring them:

| Setting | Key | Type |
| --- | --- | --- |
| **Destination Index** | `index` | Index |
| Whether an input collects | `collect_<input identifier>` | On or off |
| Where the files of an input are | `<input identifier>_path` | Path |
| The address of an API, the bucket, folder, topic and brokers | `<input identifier>_url`, `_bucket`, `_prefix`, `_topic`, `_broker` | Text |
| The listen port of each syslog input | `<input identifier>_port` | Whole number from 1 to 65535 |
| The credential of each SaaS API pull | `<input identifier>_credential` | **Stored secret** |

Credentials are secret references; their values never enter the pack.

Under **Your settings**, select **Add setting** for each extra value installers fill in, at most 128. Use a setting in an input as `${key}`.

| Field | Rule |
| --- | --- |
| **Label** | Required: the label installers see. |
| **Key** | Lowercase letters, digits and underscores, distinct from every other setting and from the settings the builder declares. |
| **Type** | `string`, `int`, `float`, `bool`, `enum`, **Index**, **Stored secret**, **Stored secret file**, `path` or `duration`. |
| **Options** | For `enum`: distinct options. |
| **Default** | Optional. For `bool`, **No default**, **On** or **Off**. A **Stored secret** has no default. |
| **Minimum**, **Maximum** | For `int` and `float`. |
| **Help text** | Optional guidance. |
| **Required at install** | Installers must supply a value. |

## Review and install

1. Open **Review**, or select **Review and install** at any time.
2. Fix every row of **Issues to fix**. **Found by** says whether the builder or the Control Plane raised it. Select a row to jump to the field.
3. Wait for the Control Plane's check. Once the draft has no issues of its own and stops changing, the Control Plane reviews the archive it produces with the rules an installation applies: **Checking the archive on the Control Plane**, then **The Control Plane accepts this archive**, or the refused parts as issues. Nothing is installed by this check.
4. Read **Archive contents** and the **Manifest**, and optionally select **Download archive** to keep a copy.
5. Select **Review and install**. The Control Plane reviews the archive, and the install sheet opens with the notice **Authored in this realm**.
6. On **Configuration**, set the settings and, for Node inputs, the **Collector Node policy (required)**, then select **Install**.

The **Pack installed** sheet shows the result and, for an HTTP push input, the endpoint token once. See [Install a pack](packs.md#install-a-pack-from-the-catalog). After the install, the draft's version moves to the next patch version, ready for your next change.

### What the archive holds

| File | Holds |
| --- | --- |
| `manifest.json` | The manifest: identity, `custom` publisher, authoring realm, inputs, settings and contents. |
| `pipelines/` | One file per parser, when the pack has inputs or processors. |
| `data_views/<identifier>.json` | One file per Data View. |
| `dashboards/<identifier>.json` | One file per dashboard. |
| `detection_rules/<rule identifier>.json` | One file per Detection Rule. |
| `saved_searches/`, `reports/`, `lookups/` | Additional authored content, one file per definition. |
| `macros/` | Parameterized StrikeQL search macros. |
| `models/`, `bundles/` | Model release descriptors and their retained binary bundles. |
| `tests/produced_fields.json` | The field contract: the modelled field names. |
| `docs/setup.md` | The setup guide. |
| `builder/source.json` | The builder source the builder reopens the pack from. It carries no secret and no sample event. |

## Ship a new version of a custom pack

1. Open the pack on the **Installed** tab and select **Edit in pack builder** under **More actions**.
2. The builder opens the draft that continues the pack, or starts one from the installed archive. It proposes the next patch version; the identifier is fixed and a new version must be higher than the installed one. **Continue** under **Built packs** in the builder opens the same draft.
3. Change the draft and check the parsing again on the samples. When the Index already has the installed pipeline, **Differs from installed** shows where the new version parses differently.
4. Select **Review upgrade**. The upgrade sheet opens with the source **Pack builder archive, uploaded with this change**. Inputs keep their identity, settings keep their installed values, and local tuning is kept or offered as a decision.
5. Preview the plan and select **Apply upgrade to v** followed by the version. See [Upgrade, roll back or remove a pack](pack-lifecycle.md).

A pack has one draft that continues it. When it has none, the builder reads its content back from `builder/source.json` in the archive Atlas retained at install. If the pack carries no builder source, the banner warns that its parsing, fields and content could not be recovered: author them again before installing, or the new version removes them. A catalog or imported pack opened in the builder shows that it **was not made in the pack builder**; it changes through its own upgrades.

## Limits

| Item | Limit |
| --- | --- |
| Inputs | 64 |
| Processors | 256 |
| Fields | 2,048 |
| Detection Rules | 256 |
| Settings | 128 |
| Sample events | 100 per run |
| Versions kept with a draft | 500 |
| Size of a draft | 4 MiB |
| Indexes | 64 |
| Data Views | 128 |
| Dashboards | 128 |
| Panels per dashboard | 128 |
| Saved searches, reports, lookup tables, macros and models | 512 |
| Parsers beside the pack's own | 32 |
| Model bundle attachment | 2 MiB, within the total 4 MiB draft limit |

## Permissions

| Action | Permission |
| --- | --- |
| Open the builder and see the built packs | `packs:read` |
| Start, continue, discard and restore drafts; keep versions | `packs:manage` |
| Parse sample events | `pipelines:simulate` |
| The Control Plane's check of the draft, **Review and install**, **Review upgrade**, **Edit in pack builder** | `packs:manage` |

## Troubleshooting

| Symptom or code | Cause | What to do |
| --- | --- | --- |
| **Installing packs requires packs:manage.** | Your role cannot install packs. | Ask an administrator for `packs:manage`. |
| **Parsing sample events requires pipelines:simulate.** | Your role cannot run a parsing preview. | Ask an administrator for `pipelines:simulate`. |
| **Write the Index name under Data source first.** | The samples are parsed for that Index. | Write the Index name. |
| **Add an input, a Data View, a dashboard or a Detection Rule: the pack ships nothing yet.** | The draft has no content. | Add at least one. |
| A message that the Control Plane refuses parts of this pack | An asset breaks a rule an installation applies. | Fix each issue **Found by** the Control Plane in its section. |
| `PACK_DRAFT_CHANGED` | Someone saved the draft since you opened it. | Select **Open the saved draft**. |
| `PACK_DRAFT_OPEN` | Another draft already continues this pack. | Continue that draft from **Built packs**. |
| `PACK_DRAFT_VERSIONS_FULL` | The draft's ledger holds 500 versions. | Continue in a new draft: install the pack, discard the draft and continue the pack from **Built packs**. |
| `PACK_REALM_AUTHORED_DISALLOWED` | The realm does not allow packs authored in the pack builder. | Turn on **Allow packs authored in this realm** on the **Trust** tab. |
| `PACK_AUTHORING_REALM_MISMATCH` | The archive was built in another realm. | Build the pack in this realm's pack builder. |
| `PACK_BUILDER_SOURCE_INVALID` | The archive's `builder/source.json` is missing, malformed or carries unexpected keys. | Rebuild the archive in the pack builder instead of editing it by hand. |
| `PACK_ARCHIVE_NOT_RETAINED` | **Edit in pack builder** needs the installed archive, and the pack was installed before archives were retained. | Author the pack again with the same identifier and a higher version, then review and install it. |
| `PACK_DOWNGRADE`, `PACK_ALREADY_INSTALLED` | The version is older than, or the same as, the installed one. | Raise the **Version**. |

## Next steps

- [Install a pack](packs.md)
- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Fix failed events](fix-failed-events.md)
- [Configure sources](sources.md)
- [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md)
