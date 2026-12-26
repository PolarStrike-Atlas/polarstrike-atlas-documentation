---
description: "The pack format, file by file and field by field: the archive, the manifest, inputs, install settings, Indexes and the original event. Write a pack by hand in any editor, zip it, and import it."
tags: [Packs, Pack format, Parsing, Normalization, Reference, Atlas]
publishedAt: "2026-12-16"
updatedAt: "2026-12-24"
---

# Pack format

A pack brings one technology's logs into Atlas. It collects them, parses them, normalizes them to OCSF when they arrive, and stores the normalized document in an Index, keeping the original event if you choose. It also carries the dashboards, Detection Rules, saved searches and reports that use those documents.

A pack is a zip archive of plain files. You can write it in the pack builder, or by hand in any text editor, and zip the folder. Both give the same files, and Atlas checks every file the same way when you import the archive.

This reference has three pages:

| Page | What it covers |
|---|---|
| Pack format (this page) | The archive, the manifest, inputs, install settings, Indexes, the original event, and the checks on import |
| [Pack log types](pack-log-types.md) | Log types, every log format, mapping source values to OCSF, steps, the event map, samples and tests |
| [Pack content](pack-content.md) | Data Views, dashboards, Detection Rules, saved searches, reports, lookup tables, macros, models and the setup guide |

## Types of pack

Every pack is one of four types. The manifest says which in `type`.

| `type` | What it holds |
|---|---|
| `technology` | One technology, or one product line that shares a log reference: every log type it writes, the collection of each, the parsing and the event map, and its content. |
| `format` | One log format with no technology behind it, such as syslog or CEF, for sources no technology pack covers. |
| `use_case` | Content for one category across technologies, such as firewalls or a compliance framework. It has no log types and reads OCSF attributes only. |
| `platform` | Content about the PolarStrike platform itself, from its own logs, metrics and audit records in the built-in Indexes `internal`, `metrics` and `audit`. |

A pack never collects or reads what a PolarStrike application decides or finds, such as findings, verdicts, intelligence or alerts. Each application shows those itself.

## Names in pack files

Every key and value the pack format defines is written in lowercase `snake_case`, and the same thing has the same name in every file.

| Where | How it is named |
|---|---|
| Keys and values of the pack format | Lowercase `snake_case` English words, as this reference spells them. |
| OCSF attributes | Exactly as the OCSF schema names them, such as `src_endpoint.ip`. |
| Values read from a source | By the source's own name. A key the source writes stays exactly as written, such as the CEF extension key `requestMethod`. A header field with no key of its own takes its specification's name in `snake_case`, such as `device_event_class_id` for CEF's *Device Event Class ID*. [Pack log types](pack-log-types.md) lists the names for each format. |
| An install setting | `${name}`, replaced when the pack is installed. |
| A value given when content runs | `$name$`: a saved search parameter, a macro argument, or the value someone clicked. |

## The archive

Zip the pack's folder so that `manifest.json` is at the top of the archive, not inside a folder. File and folder names are lowercase, with letters, digits, hyphens and underscores.

```text
manifest.json                 what the pack is, how it is collected and what it holds
log_types/<key>.json          one file per log type: formats, mapping to OCSF, steps
event_maps/<key>.json         one file per log type: event identifier to OCSF class and activity
schemas/<file>                Avro schemas, Protobuf descriptors and SNMP MIB files the log types name
data_views/<key>.json         Data Views
dashboards/<key>.json         dashboards
detection_rules/<key>.json    Detection Rules, one per file
saved_searches/<key>.json     saved searches
reports/<key>.json            scheduled reports of the pack's dashboards
lookups/<key>.json            lookup tables
macros/<key>.json             StrikeQL macros
models/<key>.json             detection models, with the model file each one names
docs/setup.md                 the setup guide, in Markdown
tests/acceptance.json         samples and expected documents for every log type
```

A `technology` or `format` pack has `log_types/` and `event_maps/`. A `use_case` or `platform` pack has neither. Every other folder is there when the pack has that kind of content.

Every file is UTF-8 JSON, except the setup guide (Markdown), the files in `schemas/` and model files. A JSON file holds one object. A key Atlas does not know is an error, so a misspelling is caught on import.

| File | Largest size |
|---|---|
| `manifest.json` | 1 MiB |
| A model file | 256 MiB |
| Any other file | 64 MiB |

There is no limit on how many log types, event map rows, dashboards, Detection Rules or other files a pack holds.

## The manifest

`manifest.json` says what the pack is, which technology it covers, how its logs are collected, what an installer chooses, and which files it holds.

```json
{
  "schema_version": 3,
  "id": "fortinet-fortigate",
  "name": "Fortinet FortiGate",
  "version": "2.0.0",
  "type": "technology",
  "publisher": "custom",
  "author": "Network team",
  "description": "Traffic, event and security logs from FortiGate firewalls, sent by syslog.",
  "domain": "security",
  "category": "Firewalls",
  "vendor": { "name": "Fortinet", "homepage": "https://www.fortinet.com", "logo": "fortinet", "logo_license": "simple-icons" },
  "technology": { "product": "FortiGate", "versions": ["7.2", "7.4", "7.6"] },
  "inputs": [
    { "type": "syslog_udp", "key": "syslog", "runs_on": ["collector"], "bind": "0.0.0.0:${syslog_port}",
      "index": "${index}", "log_types": ["fortigate"], "keep_raw_data": true }
  ],
  "install_settings": [
    { "key": "index", "label": "Index", "type": "index", "default": "firewall", "required": true },
    { "key": "syslog_port", "label": "Syslog port", "type": "integer", "default": 5514, "min": 1, "max": 65535, "required": true }
  ],
  "contents": {
    "log_types": ["log_types/*.json"],
    "event_maps": ["event_maps/*.json"],
    "data_views": ["data_views/*.json"],
    "dashboards": ["dashboards/*.json"],
    "detection_rules": ["detection_rules/*.json"],
    "reports": ["reports/*.json"]
  }
}
```

### Manifest fields

| Field | Required | What it holds |
|---|---|---|
| `schema_version` | Yes | `3`. |
| `id` | Yes | The pack's identifier: lowercase letters, digits and hyphens. It never changes after the first release. |
| `name` | Yes | The name installers see. |
| `version` | Yes | `major.minor.patch`. A released version never changes; a change is a new version. |
| `type` | Yes | `technology`, `format`, `use_case` or `platform`. |
| `publisher` | Yes | `custom` for a pack you write. `polarstrike` is reserved for PolarStrike's signed packs. |
| `author` | Yes | Who wrote the pack. |
| `description` | Yes | What the pack collects and what it shows, in a few sentences. |
| `domain` | Yes | `security`, `observability`, `application`, `infrastructure` or `compliance`. |
| `category` | Yes | The technology's category, such as `Firewalls`, `Web servers` or `Identity`. |
| `vendor` | Yes | The vendor: `name`, and optionally `homepage`, `logo` and `logo_license`. |
| `technology` | For `technology` packs | `product`, and `versions`: the product versions whose logs the pack covers. |
| `inputs` | For `technology` and `format` packs | How the logs arrive. See [Inputs](#inputs). |
| `install_settings` | No | What an installer chooses. See [Install settings](#install-settings). |
| `indexes` | No | Indexes the pack creates. See [Indexes](#indexes). |
| `contents` | Yes | The files the pack installs, by kind, as paths or `*.json` patterns: `log_types`, `event_maps`, `data_views`, `dashboards`, `detection_rules`, `saved_searches`, `reports`, `lookups`, `macros`, `models`. |
| `requires` | No | What the pack needs: `control_plane` and `indexer` version ranges, and `packs`, each pack `id` it needs installed first with its version range. After an update, a pack that needs the new version of the Control Plane can be installed 14 days after every Control Plane and Indexer has it, because until then the update can be taken back. |
| `superseded_by` | No | The `id` of the pack that replaces this one for new installations. |
| `signature`, `sha256` | No | Written by PolarStrike's release process on signed packs. Leave them out of a pack you write. |

## Inputs

An input says how one stream of logs reaches Atlas and which log types arrive on it. A pack has one input for each way its technology can send logs.

Every input has these fields:

| Field | Required | What it holds |
|---|---|---|
| `type` | Yes | How the logs arrive. See the table below. |
| `key` | Yes | The input's identifier in the pack. It never changes, so an upgrade updates the input instead of replacing it. |
| `name` | No | The name installers see. |
| `runs_on` | Yes | `["collector"]`: a collector Node receives or reads the logs and sends them on. `["indexer"]`: the Indexer receives them itself. Both: the installer chooses. |
| `log_types` | Yes | The keys of the log types that arrive on this input. Log types that write the same Index share it: each but one has a `when` condition that picks its events. See [Pack log types](pack-log-types.md). |
| `index` | Yes | The Index the documents go to. Write `${index}` and declare an install setting of type `index`. |
| `keep_raw_data` | No | Keep the original event, unchanged, in the document's `raw_data`. On unless set to `false`. See [The original event](#the-original-event). |
| `enabled` | No | `true`, `false`, or `${name}` naming a `boolean` install setting. Whether the input starts collecting when the pack is installed. |
| `when_setting` | No | `{ "setting": "<key>", "equals": "<value>" }`: create this input only when an `enum` install setting has that value. |
| `os` | No | For collector inputs: `linux`, `windows` or `macos`. |
| `max_kib_per_second` | No | The most this input reads per second. |

Each type adds its own fields:

| `type` | Logs it brings | Its own fields |
|---|---|---|
| `file` | Lines of log files | `paths` (patterns), `exclude_paths`, `charset` (an IANA name: `utf-8`, `utf-16`, `utf-16le`, `utf-16be`, `windows-1252`), `start_at_end`, `ignore_older_than_seconds`, `rotated_drain_seconds`, `multiline`, `header`, `timestamp`, `path_fields`, `exclude_lines` |
| `syslog_udp` | Syslog over UDP (RFC 5426) | `bind` (address and port) |
| `syslog_tcp` | Syslog over TCP (RFC 6587), with TLS (RFC 5425) when `tls` is set | `bind`, `framing` (`octet_counting` or `non_transparent_framing`), `tls`: `{ "credential": "${setting}" }`, naming a `secret_file` install setting that holds the listener's certificate and private key |
| `windows_event_log` | Windows Event Log channels | `channel`, `on_continuity_loss` (`resume_and_record_gap` or `hold`), `copy_indexes`, `start_at_end` |
| `journald` | The systemd journal | `units`, `identifiers`, `max_priority`, `on_cursor_loss` (`resume_oldest` or `hold`), `start_at_end` |
| `macos_unified_log` | The macOS unified log | `predicate`, `start_at_end` |
| `http_endpoint` | Events pushed to Atlas over HTTP | (the endpoint and its token are created at install) |
| `http_api` | Events read from a vendor's HTTP API | `provider` (`office365_activity` or `crowdstrike_event_streams`, for APIs with a protocol of their own), `url`, `method`, `headers`, `query`, `body`, `interval_seconds`, `records_pointer` (a JSON Pointer to the list of records in each response), `records_path_optional`, `cursor_pointer`, `cursor_header`, `cursor_param`, `cursor_mode`, `cursor_request_location`, `initial_cursor`, `window_delay_seconds`, `window_overlap_seconds`, `start_at_end`, `auth` |
| `object_store` | Objects in a bucket or container | `provider` (`s3`, `gcs` or `azure_blob`), `endpoint` (the service address, required for `azure_blob`), `bucket`, `prefix`, `interval_seconds`, `object_cursor_contract`, `notification_queue_url`, `object_format`, `object_overwrite`, `object_manifest_lookback_days`, `records_pointer` (a JSON Pointer to the list of records in each object, such as `/Records` for CloudTrail), `initial_cursor` (the object key to start after), `auth` |
| `kafka` | A Kafka topic | `provider` (`azure_event_hubs` for Azure Event Hubs), `brokers`, `topic`, `from_beginning`, `interval_seconds`, `records_pointer` (a JSON Pointer to the list of records in each message), `initial_cursor` (a JSON object of partition to next offset), `auth` |
| `flow` | Flow records: NetFlow v5 and v9, IPFIX and sFlow | `bind`, `protocols` (`netflow_v5`, `netflow_v9`, `ipfix`, `sflow`) |
| `snmp_trap` | SNMP traps and notifications, v1, v2c and v3 | `bind`, `mib_files`, `auth` |
| `otlp` | OpenTelemetry log records | `bind`, `protocol` (`grpc` or `http`) |
| `database` | Rows of a table or query | `connection`, `query`, `cursor_column`, `interval_seconds`, `auth` |
| `gelf` | Graylog Extended Log Format messages | `bind`, `transport` (`udp`, `tcp` or `http`) |

No collector reads `flow`, `snmp_trap`, `otlp`, `database` or `gelf` inputs yet. Atlas refuses a pack that declares one, with that reason.

`multiline` joins lines that belong to one event, with `max_lines` and `timeout_milliseconds`, in one of two ways. `pattern` is the regular expression of a line that starts an event (`negate` turns it around), for a stack trace. `key` is a regular expression whose `key` group ties lines together: lines in a row with the same key are one event, as the records of one Linux audit event share `msg=audit(...)`, and a line it does not match continues the open event.

`header` hands a file's header lines on with every event, for the log types whose columns the header names. `first_line` is the file's first line, such as the header row of a CSV file. `comment_lines` is the block of lines starting with `#` read last, such as the directives of a W3C extended log or the header of a Zeek log; a new block replaces the one before. Header lines are never events, and they are never stored.

`timestamp` says where each line's time is: `pattern`, `format` and `timezone`.

`units` and `identifiers` pick the journal entries a `journald` input reads: an entry is read when it is in one of the `units`, its `_SYSTEMD_UNIT`, or has one of the `identifiers`, its `SYSLOG_IDENTIFIER`. A program that logs through syslog(3) and runs in no unit of its own, such as `sudo` or `su`, is picked by its identifier. With neither, the whole journal is read. Each list holds up to 64 values, and an identifier has no `=`. `max_priority` then keeps the entries whose `PRIORITY` is that number or lower.

`start_at_end` says where an input's first read starts: `true` (the default) with new events, `false` with the oldest events the source still holds. It applies to `file`, `windows_event_log`, `journald`, `macos_unified_log` and `http_api` inputs. A later read always continues where the last one stopped, and a file that appears later is read from its start. An `http_api` input that starts with new events starts behind the first answer of the source, so its request must ask for recent events.

`interval_seconds` is the time between two requests to an HTTP API. An answer that holds as many records as `query` asks for, in `limit`, `maxResults`, `per_page`, `page_size`, `pageSize` or `$top`, is followed by the next request at once, so a busy source does not fall behind.

`records_pointer` splits a list of records into events before any log type reads them, so every event has its own `raw_data`. Without it, an API response that is a JSON array gives one event for each item, a response of lines one for each line, an object one for each line, and a Kafka message one event.

A credential is never written in a pack. `auth.credential` names an install setting of type `secret` or `secret_file`, and the installer chooses the stored secret when they install.

## Install settings

`install_settings` lists what an installer chooses. Atlas shows them as a form when the pack is installed, and writes each chosen value wherever the pack says `${key}`: in inputs, log types, Data Views, dashboards, Detection Rules, saved searches and reports.

| Field | Required | What it holds |
|---|---|---|
| `key` | Yes | Lowercase letters, digits and underscores. Used as `${key}`. |
| `label` | Yes | The label on the install form. |
| `type` | Yes | `string`, `integer`, `float`, `boolean`, `enum`, `index` (an Index), `secret` (a stored secret), `secret_file` (a stored file, such as a key file), `path`, `duration`. |
| `description` | No | One or two sentences under the field. |
| `default` | No | The value the form starts with. |
| `required` | No | Whether the installer must give a value. |
| `min`, `max` | No | Bounds for `integer`, `float` and `duration`. |
| `options` | For `enum` | The values to choose from. |
| `when_setting` | No | Show this setting only when another `enum` setting has a given value. |

Every value an installer may want to change is an install setting: the Index, ports, paths, thresholds, time windows, lists of trusted values, and which log types are collected. Content never fixes such a value.

## Indexes

A `technology` or `format` pack writes to the Index the installer chooses, through an install setting of type `index`. Its Data Views and content name that Index as `${index}`.

A pack may create Indexes in `indexes`: each has a `name` (it may be `${index}`), a `description` and `retention_days`.

The built-in Indexes `internal`, `metrics` and `audit` hold the platform's own logs, metrics and audit records. No pack creates them or writes to them, and only `platform` packs read them.

## The original event

Every input keeps the event as it arrived, unchanged, in the OCSF attribute `raw_data` of the stored document, unless the input's `keep_raw_data` is `false`. The original is copied before the first format layer reads it, and nothing changes it afterwards.

One change is always made. Values the platform never stores (secrets and credentials, payment card numbers, health records) are removed from `raw_data` and from every other attribute before anything is stored. A log type says where such values appear with `redact` steps. See [Pack log types](pack-log-types.md).

## What Atlas checks when you import an archive

Atlas reads the whole archive before it installs anything, and lists every problem with its file and field.

| Check | What is checked |
|---|---|
| Shape | Every file has the keys this reference gives, with the right types and values. |
| OCSF names | Every class, activity and attribute a log type or event map writes is in the OCSF schema Atlas follows. An Indexer checks this during the installation. |
| References | Every path in `contents` exists, every `${key}` names an install setting, every log type an input names exists, every event map a log type names exists, every report names a dashboard of the pack. |
| Content | Every Detection Rule, dashboard, report, Data View, lookup and macro follows the rules it would follow if you saved it in the Console, and every query is valid StrikeQL. |
| Indexes | No input writes to a built-in Index. |

A pack with an error is not installed. Coverage results, such as events no event map row covers, are shown with the pack and do not stop the installation.

Three things are yours to check, because the import does not:

- That the samples in `tests/acceptance.json` give the documents they expect. The import does not run them. Paste events in the [pack builder](../data-ingest/build-a-custom-pack.md#try-it-on-sample-events) to see how they are parsed.
- That every document carries the [required attributes](pack-log-types.md#required-attributes).
- That the queries read attributes the log types write. A query that reads another name is valid and finds nothing.

## Next steps

- [Pack log types](pack-log-types.md)
- [Pack content](pack-content.md)
- [Build a custom pack](../data-ingest/build-a-custom-pack.md) in the pack builder
- [Install a pack](../data-ingest/packs.md)
