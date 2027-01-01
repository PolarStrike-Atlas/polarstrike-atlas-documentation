---
description: "Pack content, file by file: Data Views, dashboards and panels, Detection Rules of every type, saved searches, reports, lookup tables, macros, models and the setup guide, and the use cases a final pack covers."
tags: [Packs, Pack format, Dashboards, Detection Rules, Reference, Atlas]
publishedAt: "2026-12-16"
updatedAt: "2027-01-01"
---

# Pack content

Pack content is what people use once the logs are in: Data Views, dashboards, Detection Rules, saved searches and reports. Content reads the OCSF attributes the pack's log types store, so the same dashboard or Detection Rule works for every technology whose logs carry those attributes.

Every content file is JSON holding one object, in the folder [Pack format](pack-format.md) gives for it. A value an installer may want to change is an install setting, written `${name}`. A value given when the content runs is written `$name$`.

## What a final pack covers

A `technology` pack covers its technology's logs in four groups. A pack is final when each group has its content, every log type has its event map and samples, and every query reads OCSF attributes.

| Group | What it answers | Content |
|---|---|---|
| Security | Attacks and misuse the technology's logs show: logons, privilege changes, blocked and allowed traffic, policy changes, threats it detected. Each Detection Rule names its MITRE ATT&CK tactics and techniques. | Detection Rules, a dashboard, saved searches for investigation |
| Issues | Faults the technology reports about itself: errors, failures, restarts, licence and certificate expiry, configuration errors. | Detection Rules, a dashboard |
| Performance | How well it is working: throughput, latency, resource use, sessions and queue depth, as its logs report them. | A dashboard, threshold Detection Rules |
| Collection | Whether its logs arrive: volume per input, gaps, late events, events no event map row covers, events no format layer could read. | A dashboard, Detection Rules for silence and unread events |

A `use_case` pack holds the content for one category, defined once for every technology in it, such as the firewall use cases or a compliance framework. It reads only OCSF attributes, so it works with every technology pack of that category.

## Shared shapes

These shapes are the same in every content file.

| Key | Shape |
|---|---|
| `indexes` | The Indexes to read, as a list, usually `["${index}"]`. |
| `time_range` | `{ "from": "now-24h", "to": "now" }`. |
| `schedule` | `{ "interval_seconds": 300 }`. A Detection Rule may instead run on `{ "cron": "0 6 * * *" }`, a five-field cron expression. |
| `query` | A StrikeQL search, or a StrikeQL filter where the file says so. |

A number of seconds or a Detection Rule's count may be an install setting instead, such as `"interval_seconds": "${check_every}"`, and a query may name install settings, such as `count >= ${minimum}`.

A key the reference does not give refuses the file when the pack is imported, with the file and the key named, so a misspelling never goes unnoticed.

## Data Views

`data_views/<key>.json`

```json
{
  "key": "fortigate",
  "name": "Firewall | FortiGate",
  "description": "FortiGate traffic, event and security logs.",
  "indexes": ["${index}"]
}
```

| Field | Required | What it holds |
|---|---|---|
| `key` | Yes | The Data View's identifier in the pack. |
| `name` | Yes | The name people see. |
| `description` | No | What the Data View shows. |
| `indexes` | Yes | The Indexes it reads. |
| `time_field` | No | Nothing reads it, because every record has one time. A pack that still has it installs as before. |

## Dashboards

`dashboards/<key>.json`

```json
{
  "key": "security",
  "name": "FortiGate | Security",
  "description": "Denied traffic, threats and policy changes.",
  "default_time_range": { "from": "now-24h", "to": "now" },
  "default_query": "*",
  "controls": [
    { "id": "device", "type": "options", "field": "device.hostname", "label": "Firewall", "indexes": ["${index}"] }
  ],
  "panels": [
    {
      "id": "denied-over-time",
      "title": "Denied connections",
      "x": 0, "y": 0, "w": 8, "h": 4,
      "indexes": ["${index}"],
      "query": "class_uid = 4001 AND action_id = 2",
      "aggregation": { "buckets": [{ "type": "date_histogram", "interval_seconds": 300 }], "metrics": [{ "type": "count" }] },
      "visualization": "line"
    },
    {
      "id": "top-denied-sources",
      "title": "Sources denied most",
      "x": 8, "y": 0, "w": 4, "h": 4,
      "indexes": ["${index}"],
      "query": "class_uid = 4001 AND action_id = 2",
      "aggregation": { "buckets": [{ "type": "terms", "field": "src_endpoint.ip", "size": 10 }], "metrics": [{ "type": "count" }] },
      "visualization": "table",
      "drilldowns": [{ "type": "discover", "query": "src_endpoint.ip = \"$value$\"" }]
    }
  ]
}
```

| Field | Required | What it holds |
|---|---|---|
| `key`, `name` | Yes | The identifier and the name. |
| `description` | No | What the dashboard shows. |
| `default_time_range` | No | The time range it opens with. Default the last 24 hours. |
| `default_query` | No | The query it opens with. Default `*`. |
| `default_filters` | No | The filters it opens with. |
| `controls` | No | Drop-down filters at the top: `id`, `type` (`options`), `field`, `label`, and `indexes` naming the one Index whose values it lists (without it, every Index the person can read). |
| `settings` | No | `store_time`, `use_margins`, `show_panel_titles`, `sync_colors`, `sync_cursor`, `sync_tooltips`, each `true` or `false`, and `refresh_seconds`, how often it refreshes. |
| `panels` | Yes | The panels. |

### Panels

| Field | Required | What it holds |
|---|---|---|
| `id` | Yes | The panel's identifier in the dashboard. |
| `title` | Yes | Its title. |
| `description` | No | What it shows. |
| `x`, `y`, `w`, `h` | Yes | Its place on a grid 12 columns wide: `x` from 0 to 11, `w` from 1 to 12, `h` in rows. |
| `show_title` | No | Whether the title shows. Default `true`. |
| `indexes` | No | The Indexes it reads. Without it, every Index the person can read, or those its `query` names. |
| `query` | For a chart or table | With `aggregation`, a StrikeQL filter. Without it, a whole StrikeQL search whose result the panel draws. |
| `aggregation` | No | `buckets` and `metrics`, below. |
| `visualization` | For a chart or table | `metric`, `line`, `area`, `bar`, `donut`, `heatmap`, `treemap`, `gauge`, `scatter`, `table` or `map`: how the aggregation, or the whole search's result, is drawn. |
| `display` | No | How it is drawn, below. |
| `markdown` | For a text panel | Text in Markdown, instead of a chart. A text panel has no `indexes`, `query`, `aggregation`, `visualization` or `display`. |
| `drilldowns` | No | What a click on a value opens, below. |

`aggregation`:

| Key | What it holds |
|---|---|
| `buckets` | Up to two: `{ "type": "terms", "field": "...", "size": 10 }`, or `{ "type": "date_histogram", "interval_seconds": 300 }`. |
| `metrics` | `{ "type": "count" }`; `cardinality`, `sum`, `avg`, `min` or `max` with a `field`; `percentile` with a `field` and a `percentile`, a whole number from 0 to 100. |

`display`: `stacked`, `horizontal`, `legend`, `value_labels`, `donut_hole`, `gauge_max`, `gauge_thresholds`, `metric_labels`, `series_colors`, `secondary_series`, `log_scale`, `sparkline` and `compare_previous`.

`drilldowns`, each one of:

| `type` | Opens | Its fields |
|---|---|---|
| `discover` | Discover, with a search | `query`, the search, and `label`, the words on the menu (default "Open in Discover"). `keep_time`: whether the dashboard's time range goes with it (default `true`). Without a `query`, Discover searches for the clicked values. |
| `url` | A page of the vendor or of a knowledge base | `label` and `url`, an `https://` address on a fixed host. |

In a drilldown's `query` or `url`, `$value$` is the clicked value, `$field$` the clicked attribute, `$clause$` every clicked attribute equal to its value, `$value:<attribute>$` the clicked value of one attribute, and `$from$` and `$to$` the dashboard's time range.

## Detection Rules

`detection_rules/<key>.json`, one rule per file.

```json
{
  "key": "failed-logons-then-success",
  "name": "Many failed logons, then a success",
  "description": "An account fails to log on many times and then succeeds, from the same source.",
  "enabled": false,
  "severity": "high",
  "risk_score": 73,
  "type": "sequence",
  "sequence": {
    "stages": [
      { "label": "Failures", "query": "class_uid = 3002 AND activity_id = 1 AND status_id = 2" },
      { "label": "Success", "query": "class_uid = 3002 AND activity_id = 1 AND status_id = 1" }
    ],
    "within_seconds": 900
  },
  "indexes": ["${index}"],
  "group_by": ["user.name", "src_endpoint.ip"],
  "schedule": { "interval_seconds": 300 },
  "lookback_seconds": 900,
  "mitre_tactics": ["TA0006"],
  "mitre_techniques": ["T1110"],
  "tags": ["Authentication"],
  "references": ["https://attack.mitre.org/techniques/T1110/"],
  "investigation_guide": "Check the source's other logons in the same hour."
}
```

| Field | Required | What it holds |
|---|---|---|
| `key` | Yes | The rule's identifier in the pack. It never changes, so an upgrade updates the installed rule. |
| `name`, `description` | Yes | What the rule finds. |
| `enabled` | No | Whether the pack recommends the rule. A recommended rule comes switched off too. Whoever updates the pack can switch on all recommended rules that the new version adds. Default `false`. |
| `on_from_start` | No | Whether the rule is on without anybody switching it on. It counts only in the packs of PolarStrike: those that come with the Control Plane, and those with its signature. In your own pack the rule comes switched off. Default `false`. |
| `severity` | Yes | `low`, `medium`, `high` or `critical`. |
| `risk_score` | No | 0 to 100. |
| `type` | Yes | See the table below. Its settings sit under a key of the same name. |
| `query` | For `query`, `threshold`, `new_terms`, `building_block`, `anomaly` and `indicator_match` | A StrikeQL filter on OCSF attributes. A `query` rule may run a whole search instead, whose result rows each raise an alert. |
| `alternative_query` | No | The query the rule runs instead when an install setting has a value: `when_setting` (`{ "setting": "<key>", "equals": "<value>" }`, an `enum` setting), `query`, and `indexes` when it reads other Indexes. |
| `indexes` | No | The Indexes it reads. A rule names `indexes` or a `data_view`, or neither to read every Index of the tenant, as a `use_case` rule does. |
| `data_view` | No | The `key` of one of the pack's Data Views, instead of `indexes`. |
| `group_by` | No | The attributes one alert is about, such as `user.name`. A `threshold`, `new_terms`, `building_block` or `anomaly` rule names exactly one. A `sequence` or `correlation` follows the same entity across its stages or conditions. |
| `schedule` | No | How often it runs: `interval_seconds` or `cron`. Without it, as the tenant's Detection Rule settings say. |
| `lookback_seconds` | No | How far back each run reads. Without it, as the tenant's Detection Rule settings say. |
| `suppression` | No | `fields` and `window_seconds`: repeated alerts about the same values within the window become one. |
| `max_alerts_per_run` | No | The most alerts one run raises. |
| `notify_on_alert` | No | Whether an alert notifies the tenant's alert recipients. |
| `mitre_tactics`, `mitre_techniques` | For the Security group | MITRE ATT&CK identifiers, such as `TA0006` and `T1110.001`. |
| `tags` | No | Labels. |
| `references` | No | Links to the technique and the vendor's documentation. |
| `investigation_guide`, `recommended_actions` | No | What to check and what to do, for the person who handles the alert. |

| `type` | Finds | Its settings |
|---|---|---|
| `query` | Every event that matches `query` | none |
| `threshold` | A count at or over a number for each entity | `threshold`: `value` |
| `new_terms` | Values of the `group_by` attribute seen for the first time | optional `new_terms`: `baseline_window_seconds`, how far back counts as seen before |
| `sequence` | Events in order for the same entity | `sequence`: `stages` (2 to 8, each a `query` and an optional `label`), `within_seconds`, and `until`, a query that ends a chain |
| `correlation` | Several conditions met by the same entity | `correlation`: `conditions` (1 to 6, each with `id`, `label`, `type` `query`, its `query`, and `min_count`), `min_matched`, `ordered`, and `distinct` (a `field` and `min_count`) |
| `building_block` | Signals that correlation rules use, never an alert of its own | optional `building_block`: `min_events`, how many matching events an entity needs |
| `anomaly` | Values far above what each entity usually has | `anomaly`: `z_score_threshold`, `min_events`, `flag_new_entities`, `baseline_window_seconds` |
| `indicator_match` | Values that match live threat indicators | `indicator_match`: `fields` (each a `field` and the `value_types` it holds: `ip`, `domain`, `url`, `email`, `account_sid`, `md5`, `sha1`, `sha256`, `file_hash`), `min_confidence`, `settle_seconds`, `lookback_days` |

`sequence` and `correlation` follow the attributes in `group_by`. A correlation condition on another rule's alerts names that rule by its identity in the tenant, so it is added in the tenant after the pack is installed: a `building_block` rule a pack ships is there for it.

## Saved searches

`saved_searches/<key>.json`

```json
{
  "key": "logons-from-source",
  "name": "Logons from one source",
  "description": "Every logon attempt from an address, with its outcome.",
  "query": "class_uid = 3002 AND src_endpoint.ip = $source$ | table time, user.name, status_id, status_detail",
  "indexes": ["${index}"],
  "time_range": { "from": "now-7d", "to": "now" },
  "columns": ["time", "user.name", "status_id", "status_detail"],
  "parameters": [{ "name": "source", "type": "ip", "description": "The source address", "required": true }]
}
```

| Field | Required | What it holds |
|---|---|---|
| `key`, `name` | Yes | The identifier and the name. |
| `description` | No | What the search finds. |
| `query` | Yes | The StrikeQL search. |
| `indexes` | Yes | The Indexes it reads. |
| `time_range` | No | The time it opens with. |
| `columns` | No | The columns it shows. |
| `parameters` | No | Values the person running the search gives, written `$name$` in the query: `name`, `type` (`string`, `integer`, `float`, `boolean`, `ip` or `pattern`), `description`, `required`. |

## Reports

`reports/<key>.json`

```json
{
  "key": "security-daily",
  "name": "FortiGate security, daily",
  "dashboard": "security",
  "format": "pdf",
  "schedule": { "interval_seconds": 86400 },
  "time_range": { "from": "now-24h", "to": "now" }
}
```

| Field | Required | What it holds |
|---|---|---|
| `key`, `name` | Yes | The identifier and the name. |
| `dashboard` | Yes | The `key` of one of the pack's dashboards. |
| `format` | No | `pdf` (default) or `csv`. |
| `schedule` | No | How often it runs, as `interval_seconds`. Default once a day. |
| `time_range` | No | The time it covers, ending `now`. |

A pack never names recipients or the time of day. The tenant's operators choose who receives each report, and when, after the pack is installed.

## Lookup tables

`lookups/<key>.json`

```json
{
  "key": "fortigate_subtypes",
  "name": "FortiGate log subtypes",
  "columns": ["subtype", "group"],
  "rows": [
    { "subtype": "forward", "group": "Traffic" },
    { "subtype": "local", "group": "Traffic" }
  ]
}
```

| Field | Required | What it holds |
|---|---|---|
| `key` | Yes | The table's name in StrikeQL, unique in the tenant: `lookup <key> <attribute>`. |
| `name` | Yes | The name people see. |
| `columns` | Yes | The column names. A `lookup` matches on the first one. Every row holds only these columns. |
| `rows` | No | The rows the pack ships: facts from the vendor's documentation. |
| `exceptions_setting` | No | For a rule exception table, the key of a `string` install setting in which the installer lists exceptions, as a JSON list. A table whose first column is `tuning_key` takes `<rule key>:<value>` pairs and marks each `excluded`; one whose first column is `corroborated_ip` takes addresses and marks each `allowlisted`. Such a table ships no rows of its own. |

A lookup table is read only by a `lookup` command that a StrikeQL search names. No step of a log type reads one, and a pack never adds values to documents when they are searched.

## Macros

`macros/<key>.json`

```json
{ "key": "denied_traffic", "name": "Denied traffic", "arguments": [], "definition": "class_uid = 4001 AND action_id = 2" }
```

`key`, `name`, `arguments` (the argument names) and `definition`, in which `$name$` is an argument's value. A search uses a macro by its key in backticks, such as `` `denied_traffic` ``, or `` `by_user(name)` `` with its arguments.

## Models

`models/<key>.json` names a detection model the pack ships: `key`, `type`, `channel` (`stable`), `version`, `notes`, and `file`, the path of the model file in the archive.

## The setup guide

`docs/setup.md` tells the installer what to do on the technology itself: where to turn its logging on, which log levels and categories to send, the address and port, and how to check that the first events arrive. It is shown with the pack before and after installation.

## Next steps

- [Pack format](pack-format.md)
- [Pack log types](pack-log-types.md)
