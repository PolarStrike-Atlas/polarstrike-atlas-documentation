---
description: "Log types in a pack: every log format Atlas parses and its options, mapping source values to OCSF attributes, steps, the event map that gives every event its OCSF class and activity, and the samples that test it all."
tags: [Packs, Pack format, Parsing, Normalization, OCSF, Reference, Atlas]
publishedAt: "2026-12-16"
updatedAt: "2027-01-01"
---

# Pack log types

A log type is one kind of log a technology writes, such as a firewall's traffic log or a Windows Event Log channel. Each log type says what format its events are in, how to read their values, which OCSF attributes those values belong in, and which event each record is. Atlas does all of it when the event arrives, so the stored document is already normalized.

Every log type has two files:

- `log_types/<key>.json`: the formats, the mapping to OCSF and any further steps.
- `event_maps/<key>.json`: the event map, which gives every event its OCSF class and activity.

The pack's samples in `tests/acceptance.json` test both. See [Samples and tests](#samples-and-tests).

## A log type file

```json
{
  "key": "fortigate",
  "name": "FortiGate log",
  "description": "Traffic, event and security logs a FortiGate sends by syslog.",
  "reference": {
    "title": "FortiOS Log Message Reference",
    "version": "7.4",
    "url": "https://docs.fortinet.com/document/fortigate/7.4.0/fortios-log-message-reference"
  },
  "format": [
    { "format": "syslog", "variant": "auto" },
    { "format": "key_value", "pair_separator": " ", "value_separator": "=", "quote": "\"" }
  ],
  "mapping": {
    "time": { "from": ["date", "time"], "join": " ", "format": "%Y-%m-%d %H:%M:%S", "timezone_from": "tz" },
    "device.hostname": "devname",
    "device.uid": "devid",
    "metadata.event_code": "logid",
    "src_endpoint.ip": "srcip",
    "src_endpoint.port": "srcport",
    "dst_endpoint.ip": "dstip",
    "dst_endpoint.port": "dstport",
    "connection_info.protocol_num": "proto",
    "traffic.bytes_out": "sentbyte",
    "traffic.bytes_in": "rcvdbyte",
    "action_id": { "from": "action", "values": { "accept": 1, "close": 1, "timeout": 1, "deny": 2 } },
    "message": "msg"
  },
  "steps": [
    { "type": "geoip", "field": "dst_endpoint.ip", "target": "dst_endpoint.location" }
  ],
  "event_map": "event_maps/fortigate.json",
  "ocsf": { "product": { "name": "FortiGate", "vendor_name": "Fortinet" }, "profiles": ["host", "security_control"], "observables": true },
  "on_parse_failure": "keep"
}
```

| Field | Required | What it holds |
|---|---|---|
| `key` | Yes | The log type's identifier. Inputs name it in `log_types`. It never changes. |
| `name` | Yes | The name installers see. |
| `description` | Yes | What this log holds. |
| `reference` | For `technology` packs | The vendor's log reference this log type follows: `title`, `version` and `url`. The event map covers every event it documents. |
| `when` | When several log types write the same Index | A [condition](#conditions) on the event as it arrived and the values its input added. Log types that write the same Index are tried in the order the pack's inputs name them: the first whose `when` is true takes the event, and the one log type with no `when` takes what the others leave. Atlas refuses a pack with two log types without `when` on the same Index. |
| `format` | Yes | The format layers, outermost first. See [Formats](#formats). |
| `mapping` | Yes | Source values to OCSF attributes. See [Mapping to OCSF](#mapping-to-ocsf). |
| `steps` | No | Further steps, in order. See [Steps](#steps). |
| `event_map` | Yes | The path of the log type's event map. |
| `ocsf` | Yes | `product`, written to `metadata.product`, left out only for a log that holds the records of more than one product, whose `steps` then set `metadata.product.name` and `metadata.product.vendor_name` for each event; `profiles`, the OCSF profiles the documents follow, which Atlas writes to `metadata.profiles`; `observables`, `true` to fill the OCSF `observables` list (off when left out). An attribute that exists only through a profile needs that profile here: `device` and `actor` need `host`; `action_id`, `disposition_id` and `firewall_rule` need `security_control`. |
| `routing` | No | Rules applied before parsing, each with a `when` [condition](#conditions); the first that holds decides, and the rest are not tried. `{ "when": "...", "action": "drop" }` discards the event; `{ "when": "...", "action": "route", "index": "..." }` stores it in another Index. A log type has up to 64 rules. |
| `on_parse_failure` | No | What happens to an event a step cannot fully parse (a format layer, a step or the schema check): `keep` (the default) stores it in its Index, partly parsed, with the failed step in `parse.failed_step`, the reason in `parse.error` and the event as it arrived in `raw_data`; `drop` discards it, for a log that also carries lines that are not its own. See [Find and fix partly parsed records](../data-ingest/fix-partly-parsed-records.md). |

## How a log type runs

Atlas runs these on every event, in order:

1. Copy the event as it arrived into `raw_data`, unless the input's `keep_raw_data` is `false`.
2. Apply `routing`.
3. Read the format layers, outermost first. Each layer reads its values and hands the rest of the event to the next.
4. Apply the format's standard mapping, then `mapping`.
5. Run `steps`, in order.
6. Look the event up in the event map, and set its class, its activity and the attributes its row gives.
7. Derive what OCSF derives from ids: `type_uid`, `category_uid`, and the captions `class_name`, `category_name`, `activity_name`, `type_name`, `severity` and `status`.
8. Put every source value no mapping took under `unmapped`, by its source name.
9. Store the document.

You name source values as this page gives them for each format, such as `cef.device_event_class_id` or `EventData.TargetUserName`, in `mapping`, in `steps` and their `when` conditions, and in the event map's `id_fields`. A log type's own `when` and its routing rules run before the format layers, so they read only the event as it arrived and the values its input added, such as `input` and `message`. A key of `mapping` is always an OCSF attribute. Everywhere else, a name the event has as a source value is that source value, and any other name is the OCSF attribute, so a step after the mapping reads `src_endpoint.ip`. A source value no mapping takes is stored under `unmapped` with the same name, so `cef.cs1` becomes `unmapped.cef.cs1`.

A collector input adds source values of its own to every event: `host`, the host name of the Node that collected it; `input`, the `key` of the input it arrived on; `source`, where it was read: the file's path, `journald:<unit>`, `winevent:<channel>` or `syslog:<listen address>`; for a `file` input, the values its `path_fields` capture; and for a `syslog_udp` or `syslog_tcp` input, `device.ip`, the address that sent it, which is the event's `device.ip` when nothing in the event gives one. `mapping` takes them like any other source value, such as `"device.hostname": "host"` for a log with no host name of its own, and those it does not take are stored under `unmapped`. A syslog message above 1 MiB and a long event of replayed history come in several records, which `message_part` numbers from 1. When the input read no time from the event, or one later than the moment it was collected, it adds `ts_source`: `collector`, which is stored under `unmapped` only when the log type maps no `time` either, so the event's time is when it was collected.

## Formats

`format` lists the layers of an event, outermost first. A layer reads its part of the event, produces named values, and hands a payload to the next layer. For a CEF event sent by syslog and carried in the `message` of a JSON envelope:

```json
"format": [
  { "format": "json", "payload": "message" },
  { "format": "syslog" },
  { "format": "cef" }
]
```

One item an input hands on is one event, and no layer splits it into several. An input that receives events in a list, such as the `Records` of a CloudTrail file or the items of an API response, splits the list with its `records_pointer` before the log type reads anything, so every event keeps its own `raw_data`. The lines of one event, such as a stack trace or the records of one Linux audit event, are gathered by the input's `multiline`, and the header lines that name a file's columns are handed on by the input's `header`. See [Inputs](pack-format.md#inputs).

Every layer takes `from`, the source value it reads. By default it reads the payload of the layer before it, and the first layer reads the event as it arrived. A value read with `from` leaves the values, and the values the layer gives take its place: `{ "format": "key_value", "from": "cef.cs1" }` replaces `cef.cs1` with the keys inside it. The payload of the layer before stays for the layers after, unless this layer hands on its own.

A layer that reads a value with `from` may be `"optional": true`: an event without that value skips the layer, and the next layer reads on. Without it, an event without the value fails. A layer without `from` reads every event and is never optional, nor is the record format of `multi_record`. A sudo log that holds JSON records in some lines reads them with an optional layer:

```json
"format": [
  { "format": "syslog" },
  { "format": "grok", "patterns": ["^@cee:%{GREEDYDATA:cee}$", "^%{GREEDYDATA:text}$"] },
  { "format": "json", "from": "cee", "optional": true }
]
```

A layer that cannot read its input stops parsing there and names the layer, such as `format layer 2 (cef): no CEF header`. The log type's `on_parse_failure` decides what happens next: by default the event is stored partly parsed, with what the earlier layers read. A pattern that does not match stops parsing the same way.

### Text formats

| `format` | What it reads | Options | Values it produces |
|---|---|---|---|
| `syslog` | RFC 3164 and RFC 5424 syslog | `variant`: `auto` (default), `rfc3164`, `rfc5424` | `syslog.pri`, `syslog.facility`, `syslog.severity`, `syslog.version`, `syslog.timestamp`, `syslog.hostname`, `syslog.app_name`, `syslog.procid`, `syslog.msgid`, `syslog.structured_data.<SD-ID>.<PARAM-NAME>`; for RFC 3164, `syslog.tag`. The message is the payload. |
| `cef` | ArcSight Common Event Format | none | The header as `cef.version`, `cef.device_vendor`, `cef.device_product`, `cef.device_version`, `cef.device_event_class_id`, `cef.name`, `cef.severity`, and every extension key exactly as written, such as `cef.src` and `cef.requestMethod`. |
| `leef` | IBM Log Event Extended Format 1.0 and 2.0 | `delimiter`: replaces the delimiter a 2.0 header declares | The header as `leef.version`, `leef.vendor`, `leef.product`, `leef.product_version`, `leef.event_id` and, for 2.0, `leef.delimiter_character`, and every attribute exactly as written, such as `leef.devTime` and `leef.usrName`. |
| `json` | One JSON object | `payload`: the path of a value to hand to the next layer | Every key, as a dotted path. A list stays one value; a null or an empty object gives nothing. A JSON value that is text is handed to the next layer. |
| `key_value` | `key=value` pairs, including logfmt | `pair_separator` (default a space), `value_separator` (default `=`), `quote` (default `"`), `trim`: characters to strip from keys and values, `duplicate_keys`: `first`, `last` (default) or `list` | Every key, exactly as written. |
| `delimited` | Delimiter-separated values: CSV, TSV and others, with RFC 4180 quoting | `delimiter` (default `,`), `quote` (default `"`), `escape`: `doubled_quote` (default) or `backslash`, and either `columns` (the column names in order) or `header_row`: `true` when each file's first line names them, which the input hands on with every event (its `header` is `first_line`) | Every column, by name. A later line equal to the header is no event. |
| `w3c_extended` | W3C Extended Log File Format, as IIS and many proxies write it | none: the `#Fields` directive names the columns, and `#Version`, `#Software`, `#Start-Date`, `#End-Date`, `#Date` and `#Remark` are read too. The input hands the directives on with every event (its `header` is `comment_lines`), and a directive line is no event | Every column, by the identifier `#Fields` gives, such as `c-ip` and `cs-uri-stem`. |
| `zeek_tsv` | Zeek tab-separated logs | none: the `#separator`, `#set_separator`, `#empty_field`, `#unset_field`, `#fields` and `#types` headers, which the input hands on with every event (its `header` is `comment_lines`) | Every column, by its Zeek name. A `count`, `int` or `port` is a number, a `bool` is true or false, and a `set` or `vector` is a list. |
| `fixed_width` | Columns at fixed positions | `columns`: `{ "name": "...", "start": 1, "length": 8 }` for each, counting characters, not bytes, and the first as 1 | Every column, trimmed. A column past the end of the line gives nothing. |
| `xml` | Any XML document. A DOCTYPE is refused, so no entity is defined, and so is nesting deeper than 256 elements | `xpaths`: a name for each XPath to read; `flatten`: `true` also produces every element and attribute below the root as a dotted path; `namespaces`: prefix to URI | The `xpaths` names, and the flattened paths. An attribute is written like a child element, text is trimmed, an empty element gives nothing, and a name read twice gives a list. |
| `windows_event` | Windows events: rendered event XML, forwarded events and EVTX records | `templates`: names for the unnamed `Data` items of an event, by `"<provider>/<event ID>"` | The event XML's own paths: `System.Provider.Name`, `System.EventID`, `System.Version`, `System.Level`, `System.Task`, `System.Opcode`, `System.Keywords`, `System.TimeCreated.SystemTime`, `System.EventRecordID`, `System.Correlation.ActivityID`, `System.Execution.ProcessID`, `System.Execution.ThreadID`, `System.Channel`, `System.Computer`, `System.Security.UserID`, `EventData.<Name>`, `UserData.<path>`, and `RenderingInfo.Message` when a forwarded event carries it. A `Data` item with no name takes its name from `templates`, otherwise `param1`, `param2` and on by its position. An event read on the host carries no rendered message: its message comes from the event map. EVTX records, as JSON, give the same names as the event XML. |
| `grok` | Free text, by grok patterns | `patterns`: 1 to 64, tried in order, the first match wins; `pattern_definitions`: your own pattern names, which replace built-in ones of the same name | Every named capture, typed as its pattern says. |
| `regex` | Free text, by a regular expression | `pattern`, with named groups `(?<name>...)` | Every named group. |
| `dissect` | Free text split at fixed separators | `pattern`, such as `%{client} - %{user} [%{time}]`; `%{}` skips a part. The modifiers `+`, `?`, `*`, `&` and `->` are not read | Every named key. |
| `multi_record` | One event written as several records, one to a line, such as Linux audit | `record_type`: the value that names each record's type; `record_format`: the layer that reads each record, such as `{ "format": "key_value" }`. The input gathers the records of one event first: for Linux audit, a `file` input whose `multiline` has the `key` `msg=audit\((?<key>[^)]+)\)`. `record_format` reads one record as text, so it is not `multi_record`, `w3c_extended`, `zeek_tsv` or a `delimited` layer with `header_row`, and it takes no `from` | `<record type>.<key>` for every record, with the record type in lowercase, such as `syscall.syscall`, `execve.a0` and `path.name`. A record type that repeats gives lists. |

### Formats an input decodes

These inputs decode their own protocol. Their log type has one layer naming the format, and the values keep the protocol's own names. No collector reads `gelf`, `otlp`, `flow`, `snmp_trap` or `database` inputs yet, so Atlas refuses a pack that declares one; the formats are ready for them.

| `format` | Input | Values it produces |
|---|---|---|
| `journald` | `journald` | Every journal field by its name, exactly as the journal writes it, such as `MESSAGE`, `PRIORITY`, `SYSLOG_IDENTIFIER`, `_HOSTNAME`, `_PID`, `_COMM` and `_SYSTEMD_UNIT`. |
| `gelf` | `gelf` | `version`, `host`, `short_message`, `full_message`, `timestamp`, `level`, and every additional field by its name, underscore included, such as `_user_id`. |
| `otlp` | `otlp` | One log record, which the input hands on alone, with its fields by their OTLP names: `time_unix_nano`, `observed_time_unix_nano`, `severity_number`, `severity_text`, `body`, `attributes.<key>`, `trace_id`, `span_id`, `flags`, `event_name`, `resource.attributes.<key>`, `scope.name`, `scope.version` and `scope.attributes.<key>`. Trace and span IDs are lowercase hex. |
| `flow` | `flow` | Information Element names from the IANA IPFIX registry for every protocol, such as `sourceIPv4Address`, `destinationTransportPort`, `protocolIdentifier`, `octetDeltaCount`, `packetDeltaCount`, `flowStartMilliseconds` and `flowEndMilliseconds`. NetFlow and sFlow records are given the same names. Each flow record is one event. |
| `snmp_trap` | `snmp_trap` | `snmp.version` and `snmp.sender`, the address the trap came from; for v1, the Trap-PDU fields of RFC 1157 as `snmp.enterprise`, `snmp.agent_addr`, `snmp.generic_trap`, `snmp.specific_trap` and `snmp.time_stamp`; and every variable binding by its MIB object name and instance, such as `ifOperStatus.3`, otherwise by its OID. A v2c or v3 notification starts with `sysUpTime.0` and `snmpTrapOID.0` (RFC 3416). Option `mibs`: the MIB files in `schemas/` that name other objects; the SNMPv2 objects are known without them. The community string is never read or stored. |
| `row` | `database`, `object_store` objects in Parquet, and the records a collector Node writes itself, such as a [collection gap](../data-ingest/collector-inputs.md#records-lost-from-a-windows-channel) on a `windows_event_log` input | Every column, by name. A column that holds an object gives each of its values as a dotted path, such as `collection_gap.reason`. |
| `avro` | `kafka` and `object_store` | Every field, as a dotted path. One datum is one event, so an Object Container File holding more than one record is refused. A container is read with the schema it carries, in the codecs `null`, `deflate`, `snappy` and `zstandard`; a single datum, bare or in the Confluent wire format, is read with option `schema`: the Avro schema file in `schemas/`. `bytes` and `fixed` give Base64, an enum its symbol, a decimal its exact value as text, a uuid its text, and the date and time types their number. A datum that is a string is handed to the next layer. |
| `protobuf` | `kafka` | Every field present, by its name in the `.proto` file, as a dotted path; a map gives `<field>.<key>`, a repeated field a list, an enum its value's name, `bytes` Base64. Fields the descriptor does not know are skipped. The Confluent wire format is read too. Options `descriptor`: the `FileDescriptorSet` that `protoc --include_imports --descriptor_set_out` writes, in `schemas/`; `message`: the full message name, such as `acme.audit.v1.Event`. |
| `smf` | `file` and `object_store` | z/OS SMF records. Option `record_types`: the SMF record type numbers to read. Fields by the names IBM's record layouts give them, under `smf.<record type>`. Not read yet: a log type that names it is refused at import. |
| `ibm_i_audit_journal` | `file` and `database` | IBM i security audit journal entries. Option `entry_types`: the two-letter entry types to read. Fields by the names IBM's layouts give them, under `ibm_i.<entry type>`. Not read yet: a log type that names it is refused at import. |

### Encodings

A `decode` layer turns the bytes before it into text or bytes for the next layer.

| `method` | What it decodes |
|---|---|
| `base64` | Base64, standard or URL-safe, with or without padding; line breaks are ignored |
| `gzip`, `zlib` | Compressed data: one or more gzip members, or a zlib stream |
| `url` | Percent-encoding as RFC 3986 writes it; `+` stays `+` |
| `charset` | Text in another character set, named in `charset`: `utf-16le`, `utf-16be`, `iso-8859-1`, `windows-1252`, `shift_jis`, `gb18030`, `ibm037` (EBCDIC), or any other label of the WHATWG Encoding Standard. `iso-8859-1` is ISO 8859-1 itself, not the Windows code page web browsers read under that name. Text that is not valid in its character set fails the event; it is never repaired |

No layer expands its input past 64 MiB.

### Standard mappings

Formats that define their own fields come with a standard mapping to OCSF, which Atlas applies before `mapping`. An entry in `mapping` for the same attribute replaces the standard one.

Byte counts follow each specification's direction, not its words. OCSF's `bytes_out` is sent from the source to the destination. CEF's `in` (bytesIn) counts data flowing from source to destination, so it maps to `bytes_out`, and CEF's `out` (bytesOut) maps to `bytes_in`. LEEF's `dstBytes` has no standard mapping, because IBM does not say which way it counts; map it in `mapping` when the vendor's documentation does.

| Format | Standard mapping |
|---|---|
| `syslog` | `time` from `syslog.timestamp`; `device.hostname` from `syslog.hostname`; `severity_id` from `syslog.severity`; `metadata.log_facility_id` from `syslog.facility`, whose numbers 0 to 23 are the same in RFC 5424 and OCSF; `metadata.log_version` from `syslog.version` |
| `cef` | `metadata.event_code` from `cef.device_event_class_id`; `severity_id` from `cef.severity`; `time` from `cef.rt`; `start_time` and `end_time` from `cef.start` and `cef.end`; `message` from `cef.msg`; `src_endpoint.ip`, `.port`, `.hostname` and `.mac` from `cef.src`, `cef.spt`, `cef.shost` and `cef.smac`; `dst_endpoint.ip`, `.port`, `.hostname` and `.mac` from `cef.dst`, `cef.dpt`, `cef.dhost` and `cef.dmac`; `actor.user.name` from `cef.suser`; `device.ip` and `device.hostname` from `cef.dvc` and `cef.dvchost`; `http_request.url.url_string` from `cef.request`; `http_request.http_method` from `cef.requestMethod`; `http_request.user_agent` from `cef.requestClientApplication`; `traffic.bytes_out` from `cef.in` and `traffic.bytes_in` from `cef.out`; `file.name` and `file.path` from `cef.fname` and `cef.filePath`; `process.name` and `process.pid` from `cef.sproc` and `cef.spid` |
| `leef` | `metadata.event_code` from `leef.event_id`; `time` from `leef.devTime`, read with `leef.devTimeFormat`; `severity_id` from `leef.sev`; `src_endpoint.ip` and `.port` from `leef.src` and `leef.srcPort`; `dst_endpoint.ip` and `.port` from `leef.dst` and `leef.dstPort`; `actor.user.name` from `leef.usrName`; `traffic.bytes_out` from `leef.srcBytes` |
| `windows_event` | `metadata.event_code` from `System.EventID`; `metadata.log_source` from `System.Channel`; `metadata.log_provider` from `System.Provider.Name`; `metadata.original_event_uid` from `System.EventRecordID`; `device.hostname` from `System.Computer`; `time` from `System.TimeCreated.SystemTime`; `severity_id` from `System.Level`; `status_id` 1 from the Audit Success keyword (`0x20000000000000`) and 2 from the Audit Failure keyword (`0x10000000000000`) in `System.Keywords`; `message` from `RenderingInfo.Message` |
| `journald` | `message` from `MESSAGE`; `device.hostname` from `_HOSTNAME`; `severity_id` from `PRIORITY`; `process.pid` from `_PID`; `process.name` from `_COMM` |
| `gelf` | `device.hostname` from `host`; `message` from `short_message`; `time` from `timestamp`; `severity_id` from `level` |
| `otlp` | `message` from `body`; `time` from `time_unix_nano`; `severity_id` from `severity_number` |
| `flow` | `src_endpoint.ip`, `dst_endpoint.ip`, `src_endpoint.port`, `dst_endpoint.port`, `connection_info.protocol_num`, `traffic.bytes`, `traffic.packets`, `start_time` and `end_time` from their Information Elements; the class is Network Activity, activity Traffic |
| `snmp_trap` | `device.ip` from `snmp.agent_addr` for v1, and from the sender's address for v2c and v3; `metadata.event_code` from `snmpTrapOID.0` |

### Severity scales

`severity_id` comes from the source's own severity whenever it has one, read on that source's scale:

| OCSF `severity_id` | Syslog severity (RFC 5424), journald `PRIORITY`, GELF `level` | CEF `Severity` | LEEF `sev` | Windows `Level` | OpenTelemetry `severity_number` |
|---|---|---|---|---|---|
| 0 Unknown | none | Unknown | none | none | 0 (unspecified) |
| 1 Informational | 6 Informational, 7 Debug | none | none | 0 LogAlways, 4 Informational, 5 Verbose | 1 to 12 (TRACE, DEBUG, INFO) |
| 2 Low | 5 Notice | Low, or 0 to 3 | 1 to 3 | none | none |
| 3 Medium | 4 Warning | Medium, or 4 to 6 | 4 to 6 | 3 Warning | 13 to 16 (WARN) |
| 4 High | 3 Error | High, or 7 to 8 | 7 to 8 | 2 Error | 17 to 20 (ERROR) |
| 5 Critical | 1 Alert, 2 Critical | Very-High, or 9 to 10 | 9 to 10 | 1 Critical | none |
| 6 Fatal | 0 Emergency | none | none | none | 21 to 24 (FATAL) |

CEF groups its own numbers into Low, Medium, High and Very-High, and OpenTelemetry names its own ranges. OCSF defines no reading of any source's scale, so the rest of the table is how Atlas reads each one. LEEF's `sev` runs from 1, the lowest, to 10, the highest, and is grouped as CEF groups its numbers.

A source with no severity of its own takes the `severity_id` of its event map row, and 1 Informational when the row gives none.

## Mapping to OCSF

`mapping` maps source values to OCSF attributes. Each key is an OCSF attribute, written as its dotted path. Each value is the source value's name, or an object:

| Key | What it does |
|---|---|
| `from` | The source value's name, or a list of names whose values are joined. |
| `join` | The text between joined values. Default a space. With one source value that holds a list, such as an argument vector, its items are joined. |
| `format` | For a time attribute: a `strftime` pattern, or `epoch_seconds`, `epoch_milliseconds`, `epoch_microseconds`, `epoch_nanoseconds` or `rfc3339`. |
| `timezone`, `timezone_from` | For a time attribute: a fixed IANA time zone, or the source value that holds the offset. Without either, a time with no offset is read as UTC. |
| `values` | The OCSF value for each source value, for attributes with fixed values, such as every `_id` attribute. A source value not listed sets the attribute to 99 (Other) where OCSF defines it, and the source's text goes to the attribute's caption, such as `status`. |
| `case` | `lower` or `upper`, applied before `values`. |
| `split` | For a list attribute, or a path into a list of objects: the separator between items. |
| `value` | A fixed value, instead of `from`. |

Atlas converts every value to the type the OCSF schema gives its attribute: a port to an integer from 0 to 65535, an IP address only when it reads as one, a time to milliseconds since the epoch, and a single value to a list of one where the attribute is a list. A value that does not convert goes under `unmapped` by its source name, as the source wrote it.

An attribute that exists only through an OCSF profile, such as `device` through `host` or `action_id` through `security_control`, is typed only when the log type names that profile in `ocsf.profiles`. Without the profile its value goes under `unmapped`.

A path into a list of objects, such as `answers.rdata` of DNS Activity or `resources.uid` of API Activity, fills the list's items. One value fills the first item. A list of values, or text read with `split`, fills one item each. Every mapping into the same list fills the same items in order, so `answers.rdata` and `answers.ttl` pair up item by item. The path names an attribute the items have, and steps into no second list.

A mapped source value leaves `unmapped`. When two attributes need the same source value, map it to both.

Use OCSF attributes exactly as the schema names them, such as `src_endpoint.ip`, `dst_endpoint.port`, `actor.user.name`, `user.name` (the account the event is about), `device.hostname`, `process.cmd_line`, `file.path`, `http_request.url.path` and `http_response.code`. A value OCSF has no attribute for stays under `unmapped`. A pack never makes up an attribute name.

### Required attributes

Every document of a `technology` or `format` pack carries these. The import does not check it, so look at the parsed samples in the [pack builder](../data-ingest/build-a-custom-pack.md#try-it-on-sample-events) before you install the pack.

| Attribute | Where it comes from |
|---|---|
| `class_uid`, `category_uid`, `activity_id`, `type_uid` | The event map. Atlas derives `category_uid`, and `type_uid` as `class_uid` times 100 plus `activity_id`. |
| `severity_id` | The source's severity, or the event map row. |
| `time` | The time the event happened, from the source. |
| `metadata.version` | Written by Atlas: the OCSF version. |
| `metadata.product.name`, `metadata.product.vendor_name` | The log type's `ocsf.product`, or the steps that set them where one log holds the records of more than one product, such as the authentication log that sudo, su and pkexec write to. |
| `metadata.event_code` | The source's own event identifier, where it has one. |
| `metadata.log_name` | Written by Atlas: the Index the document is stored in. OCSF defines it as the log's name for the consumer of the event, such as a SIEM index. |
| `metadata.log_source`, `metadata.log_provider` | Where the source has them: the log the event came from, such as the Windows channel or the file path, and the provider that logged it, such as `Microsoft-Windows-Security-Auditing`. |
| `metadata.original_event_uid` | The source's own identifier for this one event, where it has one, such as the Windows event record ID. |
| `status_id`, `status_code`, `status_detail` | Where the source reports an outcome: the outcome, the source's own code for it, and its reason. |
| `message` | The source's own text for the event. When the event carries none, the description its event map row gives. |

Atlas writes the captions OCSF derives from ids: `class_name`, `category_name`, `activity_name`, `type_name`, `severity` and `status`. A log type never sets them, except `activity_name` for activity 99, which comes from the event map.

## Steps

`steps` run after the mapping, in order. Each step is an object with a `type`, its options, and an optional `when` [condition](#conditions).

| `type` | What it does | Options |
|---|---|---|
| `rename` | Moves a value | `from`, `to` |
| `copy` | Copies a value | `from`, `to` |
| `set` | Sets a fixed value | `field`, `value` |
| `remove` | Removes values | `fields` |
| `convert` | Changes a source value's type | `field`, `to`: `string`, `integer`, `long`, `float` or `boolean` |
| `date` | Reads a time | `field`, `formats`, `target` |
| `lowercase`, `uppercase` | Changes case | `field` |
| `replace` | Replaces text that matches a regular expression | `field`, `pattern`, `replacement` |
| `split` | Splits text into a list | `field`, `separator`, `target` |
| `grok`, `dissect` | Reads more values out of one value | as the format layers of the same name (`patterns` and `pattern_definitions`, or `pattern`), plus `field` |
| `json`, `key_value` | Reads a value that holds JSON or key-value pairs | `field`, and `target`: where the values go, by their names when left out; `key_value` also takes the options of the format layer of the same name |
| `geoip` | Adds the country of a public address to a `location`, as its `country`: the ISO 3166-1 alpha-2 code, such as `US`. It reads the [table of countries](/docs/platform/infrastructure/publish-an-indexer-policy.md#give-indexers-a-table-of-countries) of the Indexer Policy, and adds nothing without one | `field` (an IP address attribute), `target` (the matching `location`, such as `src_endpoint.location`) |
| `fingerprint` | A SHA-256 of several values, as a stable identifier | `fields`, `target`, `separator` |
| `redact` | Removes a value the platform never stores. The only step that changes `raw_data` | `field`, and `method`: `drop`, `mask` (keeping `keep_last` characters) or `hash`. Or `pattern`: a regular expression whose every match in `raw_data`, the message and every other text attribute becomes `replacement` (nothing when it is left out) |

A `replacement` names a group of its `pattern` by number, `${1}` for the first. `${name}` in a log type is always an install setting, so a named group is written `$name`.

Steps read only the event. No step reads a lookup table: a search reads one with its own `lookup` command.

Steps never write prose. No step explains an event, and no value in a document is something a person wrote about the event rather than the source.

### Conditions

A condition is written in `when`: on a step, on a log type and on a routing rule.

```text
System.Channel == 'Security' and System.EventID in ('4624', '4625')
exists(cef.src) and not cef.src startswith '10.'
```

| Form | True when |
|---|---|
| `name == value`, `name != value` | The value is, or is not, equal. `!=` is also true when the value is absent. |
| `name startswith value`, `endswith`, `contains` | The text starts with, ends with or contains it. |
| `name in (a, b)`, `name not in (a, b)` | The value is, or is not, one of them. |
| `exists(name)` | The value is present and not null. |
| `and`, `or`, `not`, parentheses | Combine conditions. |

Text is quoted with single or double quotes. Two numbers compare as numbers, anything else as text. A name with spaces, or a name that is a keyword, is written in backticks. Until the first format layer runs, `message` is the event as it arrived.

## The event map

The event map lists every event the log type's technology writes, each with its OCSF class and activity. Atlas applies it to every event as it arrives, so every stored document says what happened in OCSF terms.

```json
{
  "id_fields": ["System.Provider.Name", "System.EventID"],
  "rows": [
    { "id": ["Microsoft-Windows-Security-Auditing", "4624"], "class": "authentication", "activity_id": 1, "attributes": { "status_id": 1 } },
    { "id": ["Microsoft-Windows-Security-Auditing", "4625"], "class": "authentication", "activity_id": 1, "attributes": { "status_id": 2 } },
    { "id": ["Microsoft-Windows-Security-Auditing", "4634"], "class": "authentication", "activity_id": 2 },
    { "id": ["Microsoft-Windows-Security-Auditing", "4688"], "class": "process_activity", "activity_id": 1 },
    { "id": ["Microsoft-Windows-Security-Auditing", "4720"], "class": "user_management", "activity_id": 1 },
    { "id": ["Microsoft-Windows-Eventlog", "1102"], "class": "event_log_actvity", "activity_id": 1 },
    { "id": ["Microsoft-Windows-Security-Auditing", "4907"], "class": "base_event", "activity_id": 99, "activity_name": "Auditing settings on object were changed" }
  ]
}
```

| Field | What it holds |
|---|---|
| `id_fields` | The source values that identify an event. Their values, in this order, find the event's row. |
| `rows` | One row for every event identifier in the vendor's log reference. |

The file lives in the pack's `event_maps/` folder, and the log type's `event_map` names it by its path, such as `event_maps/fortigate.json`. Atlas keeps each map once, by its content, and every Indexer that runs the log type fetches it from Atlas; the `schemas/` files a log type's formats read are kept and fetched the same way. A map can hold up to 262,144 rows and 64 MiB.

`id_fields` names 1 to 8 different source values, never `message`, `severity` or `@timestamp`. Identifiers compare as text, exactly as the source writes them: a number compares as its decimal text, `true` and `false` as those words. An event with no value, or an empty one, in any of the `id_fields` has no identifier.

An `id_fields` value names a kind of event, never a person, an account, an address, a host, a path or what the event carries. The identifiers no row matches are listed on the pack's Health page, so a field such as `EventData.TargetUserName` would show its values there. Atlas refuses an event map with such a word in the name of one of its `id_fields`, such as `user`, `account`, `email`, `ip`, `address`, `host`, `computer`, `path`, `file`, `url`, `command` or `query`.

Each row:

| Field | Required | What it holds |
|---|---|---|
| `id` | Yes | The values of `id_fields`, in the same order, each 1 to 256 bytes without control characters. A value ending in `*` matches every identifier that starts with the rest. `*` is allowed only at the end of a value. No two rows have the same `id`. |
| `class` | Yes | The OCSF class, by the names in [OCSF classes](#ocsf-classes), spelled exactly as OCSF spells them. OCSF's Event Log Activity class is `event_log_actvity`, with OCSF's own spelling. A class OCSF deprecates is refused: use the class OCSF names in its place. |
| `activity_id` | Yes | The activity within that class. 0 Unknown is refused, since it says nothing about the event. |
| `attributes` | No | Up to 32 OCSF attributes the event itself implies, each with its id: `status_id`, `action_id`, `disposition_id`, `logon_type_id`, `auth_protocol_id`, and any other attribute with fixed values in that class. The id must be one OCSF defines for that attribute. `activity_id` and `severity_id` have fields of their own. |
| `severity_id` | No | The severity, from 1 Informational to 6 Fatal, for a source that reports none. |
| `activity_name` | For activity 99 | The vendor's name for the event, as the vendor's log reference gives it, up to 256 bytes. Only activity 99 takes one: OCSF names every other activity. |
| `message` | No | The vendor's description of the event, as the vendor's log reference gives it, up to 8 KB. Stored only when an event arrives with no text of its own. |

When several rows match, the most specific one wins, value by value in `id_fields` order: an exact value before a value ending in `*`, and a longer value ending in `*` before a shorter one.

A row always sets the event's class and activity. Its `attributes`, `severity_id`, `activity_name` and `message` fill only values the event does not already have. A log type with an event map takes every event's class and activity from it, so its `ocsf` gives no `class` or `activity_id`, and no step sets `class_uid` or `activity_id`.

An event whose identifier has no row is stored as Base Event, activity 99, with its `metadata.event_code`, and is never dropped. So is an event with no identifier.

### Coverage

Each Indexer counts how its event maps classified the events they read, and the pack's Health page adds the counts up for every log type:

| Count | What it counts |
|---|---|
| Classified | Events a row matched. |
| Not in the map | Events with an identifier no row matches. |
| Without an identifier | Events with no value in one of the `id_fields`. |
| Past the list | Events not in the map whose identifier is not listed below. |

Below the counts, the Health page lists up to 256 identifiers the map has no row for, with how many events had each. An identifier with a value longer than 256 bytes, or with control characters, cannot be a row's `id`, so it is counted but not listed. The counts cover the version of the log type that is live, from when it started on each Indexer, so a new version starts from zero. Simulations and replays are never counted.

The event map never holds explanations, causes, advice or risk ratings. Everything in a row is an OCSF attribute or the vendor's own words.

## OCSF classes

`class` in an event map row takes one of these names. They are the classes of OCSF 1.10.0, taken from its schema files, with the classes of OCSF's Windows extension, which OCSF names with the `win/` prefix. Every class also has activity 0 Unknown and 99 Other.

| Category | `class` | Class | Activities |
|---|---|---|---|
| System Activity | `file_activity` | File System Activity (1001) | 1 Create, 2 Read, 3 Update, 4 Delete, 5 Rename, 6 Set Attributes, 7 Set Security, 8 Get Attributes, 9 Get Security, 10 Encrypt, 11 Decrypt, 12 Mount, 13 Unmount, 14 Open |
| System Activity | `kernel_extension_activity` | Kernel Extension Activity (1002) | 1 Load, 2 Unload |
| System Activity | `kernel_activity` | Kernel Activity (1003) | 1 Create, 2 Read, 3 Delete, 4 Invoke |
| System Activity | `memory_activity` | Memory Activity (1004) | 1 Allocate Page, 2 Modify Page, 3 Delete Page, 4 Buffer Overflow, 5 Disable DEP, 6 Enable DEP, 7 Read, 8 Write, 9 Map View |
| System Activity | `module_activity` | Module Activity (1005) | 1 Load, 2 Unload, 3 Invoke |
| System Activity | `scheduled_job_activity` | Scheduled Job Activity (1006) | 1 Create, 2 Update, 3 Delete, 4 Enable, 5 Disable, 6 Start |
| System Activity | `process_activity` | Process Activity (1007) | 1 Launch, 2 Terminate, 3 Open, 4 Inject, 5 Set User ID |
| System Activity | `event_log_actvity` | Event Log Activity (1008) | 1 Clear, 2 Delete, 3 Export, 4 Archive, 5 Rotate, 6 Start, 7 Stop, 8 Restart, 9 Enable, 10 Disable |
| System Activity | `script_activity` | Script Activity (1009) | 1 Execute |
| System Activity | `peripheral_activity` | Peripheral Activity (1010) | 1 Connect, 2 Disconnect, 3 Enable, 4 Disable, 5 Eject |
| System Activity | `device_power_state_activity` | Device Power State Activity (1011) | 1 Power On, 2 Power Off, 3 Sleep, 4 Hibernate, 5 Reboot, 6 Wake |
| System Activity | `clipboard_activity` | Clipboard Activity (1012) | 1 Read, 2 Write, 3 Clear |
| Findings | `vulnerability_finding` | Vulnerability Finding (2002) | 1 Create, 2 Update, 3 Close |
| Findings | `compliance_finding` | Compliance Finding (2003) | 1 Create, 2 Update, 3 Close |
| Findings | `detection_finding` | Detection Finding (2004) | 1 Create, 2 Update, 3 Close |
| Findings | `incident_finding` | Incident Finding (2005) | 1 Create, 2 Update, 3 Close |
| Findings | `data_security_finding` | Data Security Finding (2006) | 1 Create, 2 Update, 3 Close, 4 Suppressed |
| Findings | `application_security_posture_finding` | Application Security Posture Finding (2007) | 1 Create, 2 Update, 3 Close |
| Findings | `iam_analysis_finding` | IAM Analysis Finding (2008) | 1 Create, 2 Update, 3 Close |
| Identity & Access Management | `authentication` | Authentication (3002) | 1 Logon, 2 Logoff, 3 Authentication Ticket, 4 Service Ticket Request, 5 Service Ticket Renew, 6 Preauth, 7 Account Switch |
| Identity & Access Management | `authorize_session` | Authorize Session (3003) | 1 Assign Privileges, 2 Assign Groups, 3 Assign Roles |
| Identity & Access Management | `entity_management` | Entity Management (3004) | 1 Create, 2 Read, 3 Update, 4 Delete, 5 Move, 6 Enroll, 7 Unenroll, 8 Enable, 9 Disable, 10 Activate, 11 Deactivate, 12 Suspend, 13 Resume |
| Identity & Access Management | `group_management` | Group Management (3006) | 1 Assign Privileges, 2 Revoke Privileges, 3 Add User, 4 Remove User, 5 Delete, 6 Create, 7 Add Subgroup, 8 Remove Subgroup, 9 Update, 10 Attach Policies, 11 Detach Policies, 12 Assign Roles, 13 Remove Roles |
| Identity & Access Management | `user_management` | User Management (3007) | 1 Create, 2 Update, 3 Delete, 4 Enable, 5 Disable, 6 Lock, 7 Unlock, 8 Password Change, 9 Password Reset, 10 Attach Policies, 11 Detach Policies, 12 Enable MFA Factors, 13 Disable MFA Factors, 14 Assign Privileges, 15 Remove Privileges, 16 Assign Roles, 17 Remove Roles, 18 Add Programmatic Credentials, 19 Remove Programmatic Credentials |
| Identity & Access Management | `role_management` | Role Management (3008) | 1 Create, 2 Update, 3 Delete, 4 Assign Privileges, 5 Remove Privileges, 6 Assign Resources, 7 Remove Resources, 8 Attach Policies, 9 Detach Policies, 10 Add Programmatic Credentials, 11 Remove Programmatic Credentials |
| Network Activity | `network_activity` | Network Activity (4001) | 1 Open, 2 Close, 3 Reset, 4 Fail, 5 Refuse, 6 Traffic, 7 Listen |
| Network Activity | `http_activity` | HTTP Activity (4002) | 1 Connect, 2 Delete, 3 Get, 4 Head, 5 Options, 6 Post, 7 Put, 8 Trace, 9 Patch, 10 ACL, 11 Baseline Control, 12 Bind, 13 Check In, 14 Check Out, 15 Copy, 16 Label, 17 Link, 18 Lock, 19 Merge, 20 Make Activity, 21 Make Calendar, 22 Make Collection, 23 Make Redirect Reference, 24 Make Workspace, 25 Move, 26 Order Patch, 27 PRI, 28 Property Find, 29 Property Patch, 30 Query, 31 Rebind, 32 Report, 33 Search, 34 Unbind, 35 Un-Check Out, 36 Unlink, 37 Unlock, 38 Update, 39 Update Redirect Reference, 40 Version Control |
| Network Activity | `dns_activity` | DNS Activity (4003) | 1 Query, 2 Response, 6 Traffic |
| Network Activity | `dhcp_activity` | DHCP Activity (4004) | 1 Discover, 2 Offer, 3 Request, 4 Decline, 5 Ack, 6 Nak, 7 Release, 8 Inform, 9 Expire |
| Network Activity | `rdp_activity` | RDP Activity (4005) | 1 Initial Request, 2 Initial Response, 3 Connect Request, 4 Connect Response, 5 TLS Handshake, 6 Traffic, 7 Disconnect, 8 Reconnect |
| Network Activity | `smb_activity` | SMB Activity (4006) | 1 File Supersede, 2 File Open, 3 File Create, 4 File Open If, 5 File Overwrite, 6 File Overwrite If |
| Network Activity | `ssh_activity` | SSH Activity (4007) | 1 Open, 2 Close, 3 Reset, 4 Fail, 5 Refuse, 6 Traffic, 7 Listen |
| Network Activity | `ftp_activity` | FTP Activity (4008) | 1 Put, 2 Get, 3 Poll, 4 Delete, 5 Rename, 6 List |
| Network Activity | `email_activity` | Email Activity (4009) | 1 Send, 2 Receive, 3 Scan, 4 Trace, 5 MTA Relay |
| Network Activity | `ntp_activity` | NTP Activity (4013) | 1 Symmetric Active Exchange, 2 Symmetric Passive Response, 3 Client Synchronization, 4 Server Response, 5 Broadcast, 6 Control, 7 Private Use Case |
| Network Activity | `tunnel_activity` | Tunnel Activity (4014) | 1 Open, 2 Close, 3 Renew |
| Network Activity | `dns_zone_transfer_activity` | DNS Zone Transfer Activity (4015) | 1 Transfer Request, 2 Transfer Response, 3 Notify, 4 Transfer |
| Discovery | `inventory_info` | Device Inventory Info (5001) | 1 Log, 2 Collect |
| Discovery | `user_inventory` | User Inventory Info (5003) | 1 Log, 2 Collect |
| Discovery | `patch_state` | Operating System Patch State (5004) | 1 Log, 2 Collect |
| Discovery | `device_config_state_change` | Device Config State Change (5019) | 1 Log, 2 Collect |
| Discovery | `software_info` | Software Inventory Info (5020) | 1 Log, 2 Collect |
| Discovery | `osint_inventory_info` | OSINT Inventory Info (5021) | 1 Log, 2 Collect |
| Discovery | `cloud_resources_inventory_info` | Cloud Resources Inventory Info (5023) | 1 Log, 2 Collect |
| Discovery | `evidence_info` | Live Evidence Info (5040) | 1 Query |
| Application Activity | `web_resources_activity` | Web Resources Activity (6001) | 1 Create, 2 Read, 3 Update, 4 Delete, 5 Search, 6 Import, 7 Export, 8 Share |
| Application Activity | `application_lifecycle` | Application Lifecycle (6002) | 1 Install, 2 Remove, 3 Start, 4 Stop, 5 Restart, 6 Enable, 7 Disable, 8 Update |
| Application Activity | `api_activity` | API Activity (6003) | 1 Create, 2 Read, 3 Update, 4 Delete, 5 List |
| Application Activity | `datastore_activity` | Datastore Activity (6005) | 1 Read, 2 Update, 3 Connect, 4 Query, 5 Write, 6 Create, 7 Delete, 8 List, 9 Encrypt, 10 Decrypt |
| Application Activity | `file_hosting` | File Hosting Activity (6006) | 1 Upload, 2 Download, 3 Update, 4 Delete, 5 Rename, 6 Copy, 7 Move, 8 Restore, 9 Preview, 10 Lock, 11 Unlock, 12 Share, 13 Unshare, 14 Open, 15 Sync, 16 Unsync, 17 Access Check |
| Application Activity | `scan_activity` | Scan Activity (6007) | 1 Started, 2 Completed, 3 Cancelled, 4 Duration Violation, 5 Pause Violation, 6 Error, 7 Paused, 8 Resumed, 9 Restarted, 10 Delayed |
| Application Activity | `application_error` | Application Error (6008) | 1 General Error, 2 Translation Error |
| Remediation | `remediation_activity` | Remediation Activity (7001) | 1 Isolate, 2 Evict, 3 Restore, 4 Harden, 5 Detect, 6 Deceive |
| Remediation | `file_remediation_activity` | File Remediation Activity (7002) | 1 Isolate, 2 Evict, 3 Restore, 4 Harden, 5 Detect, 6 Deceive |
| Remediation | `process_remediation_activity` | Process Remediation Activity (7003) | 1 Isolate, 2 Evict, 3 Restore, 4 Harden, 5 Detect, 6 Deceive |
| Remediation | `network_remediation_activity` | Network Remediation Activity (7004) | 1 Isolate, 2 Evict, 3 Restore, 4 Harden, 5 Detect, 6 Deceive |
| Unmanned Systems | `drone_flights_activity` | Drone Flights Activity (8001) | 1 Capture, 2 Record |
| Unmanned Systems | `airborne_broadcast_activity` | Airborne Broadcast Activity (8002) | 1 Capture, 2 Record |
| System Activity | `win/registry_key_activity` | Registry Key Activity (201001) | 1 Create, 2 Read, 3 Modify, 4 Delete, 5 Rename, 6 Set Security, 7 Restore, 8 Import, 9 Export |
| System Activity | `win/registry_value_activity` | Registry Value Activity (201002) | 1 Get, 2 Set, 3 Modify, 4 Delete |
| System Activity | `win/windows_resource_activity` | Windows Resource Activity (201003) | 1 Access |
| System Activity | `win/windows_service_activity` | Windows Service Activity (201004) | 1 Create, 2 Reconfigure, 3 Start, 4 Stop, 5 Pause, 6 Continue, 7 Delete |
| Discovery | `win/registry_key_query` | Registry Key Query (205004) | 1 Query |
| Discovery | `win/registry_value_query` | Registry Value Query (205005) | 1 Query |
| Discovery | `win/prefetch_query` | Prefetch Query (205019) | 1 Query |
| Uncategorized | `base_event` | Base Event (0) | 99 Other |

`status_id` is 0 Unknown, 1 Success, 2 Failure or 99 Other in every class.

OCSF 1.10.0 deprecates these classes. A pack never uses them, and uses the class OCSF names instead:

| Deprecated | Use instead |
|---|---|
| `account_change`, `user_access` | `user_management` |
| `security_finding` | `vulnerability_finding`, `compliance_finding`, `detection_finding`, `incident_finding` or `data_security_finding`, by use case |
| `config_state` | `compliance_finding` |
| `email_file_activity`, `email_url_activity` | `email_activity`, with the files in `email.files` and the URLs in `email.urls` |
| `network_file_activity` | `file_hosting` |
| `web_resource_access_activity` | `web_resources_activity`, with the `security_control` or `network_proxy` profile |
| The query classes: `admin_group_query`, `file_query`, `folder_query`, `job_query`, `kernel_object_query`, `module_query`, `network_connection_query`, `networks_query`, `peripheral_device_query`, `process_query`, `service_query`, `session_query`, `startup_item_query`, `user_query` | `evidence_info` |

## Samples and tests

`tests/acceptance.json` holds real samples of every event the pack's log types document, and what Atlas must store for each. Take samples from the vendor's documentation or from your own systems, with names, addresses and other personal values replaced. PolarStrike runs them before it releases one of its own packs. The import does not run them.

```json
{
  "format": "polarstrike.pack-acceptance.v2",
  "pack": "fortinet-fortigate",
  "cases": [
    {
      "id": "traffic-denied",
      "description": "The firewall denies an outbound connection by policy 12.",
      "input": "syslog",
      "events": [
        { "text": "<189>date=2026-12-16 time=10:01:02 devname=\"FW01\" devid=\"FG100F0000000001\" logid=\"0000000013\" type=\"traffic\" subtype=\"forward\" level=\"notice\" srcip=10.0.0.5 srcport=51514 dstip=203.0.113.10 dstport=443 proto=6 action=\"deny\" policyid=12 sentbyte=0 rcvdbyte=0 msg=\"Denied by forward policy check\"" }
      ],
      "expected": {
        "class_uid": 4001, "activity_id": 6, "metadata.event_code": "0000000013",
        "src_endpoint.ip": "10.0.0.5", "dst_endpoint.port": 443, "action_id": 2,
        "message": "Denied by forward policy check"
      },
      "must_trigger": [],
      "must_not_trigger": []
    }
  ]
}
```

| Field | What it holds |
|---|---|
| `format` | `polarstrike.pack-acceptance.v2` |
| `pack` | The pack's `id`. |
| `cases` | The cases. Each one runs alone, into an empty Index. |

Each case:

| Field | Required | What it holds |
|---|---|---|
| `id` | Yes | Lowercase letters, digits and hyphens. |
| `description` | Yes | What happened, and why the expected result is right. |
| `input` | No | The `key` of the input the events arrive on. |
| `events` | Yes | Each event: `text`, exactly as the technology sends it, and `input_values`, the values its input adds. An event that arrives on another input than the case's names it in its own `input`. |
| `expected` | One of `expected` and `expected_document` | Attributes each stored document must have, with their values. `null` means the attribute must be absent. |
| `expected_document` | One of `expected` and `expected_document` | The whole stored document. An attribute missing from it, or present in it but not stored, fails the case. |
| `expected_count` | No | How many documents the events store, when it is not one for each event: an event a routing rule drops, or a line of a file's header, stores none. |
| `must_trigger`, `must_not_trigger` | No | Keys of the pack's Detection Rules that must, or must not, find these events, with every install setting at its default. |
| `lookup_rows` | No | Rows added to the pack's lookup tables for this case only. |

Every row of every event map needs a case with an event the row matches. A pack with a row that no case reaches is not final.

## Next steps

- [Pack format](pack-format.md)
- [Pack content](pack-content.md)
