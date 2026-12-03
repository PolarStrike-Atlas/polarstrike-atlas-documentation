---
description: "Understand how Telemetry travels from a source to an Index, how a search and a Detection Rule run, and how alerts become cases."
tags: [Atlas, Concepts, Architecture]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# How Atlas works

Atlas has three stages: it collects Telemetry into Indexes, it searches and detects over those Indexes, and it organizes what it finds into alerts and cases. This page explains each stage and defines the terms the other pages use.

<figure><picture><source srcset="../.gitbook/assets/atlas-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-overview.svg" alt="Sources send Telemetry to a collector Node, which delivers it to an Indexer that parses it into an Index. A Data View over the Index feeds Discover, dashboards and Detection Rules. Detection Rules raise alerts, which Atlas proposes to group into cases; hunts run beside them."></picture><figcaption><p>The three stages of Atlas.</p></figcaption></figure>

## Terms

| Term | Meaning in Atlas |
| --- | --- |
| Telemetry | Records collected from hosts, network devices and services, for example Windows event log entries or Suricata EVE records. |
| Security Event | A Telemetry record or alert with security meaning, such as a failed logon or a Detection Rule match. |
| Node | A host that runs the PolarStrike Node software. A Node with the `collector` role reads local and network sources for Atlas. |
| Node Policy | The configuration that assigns roles and inputs to a group of Nodes. Atlas adds its inputs to the `collector` role of a Node Policy. |
| Indexer | The storage and search server that holds Indexes. Atlas owns its Indexers. |
| Index | A named store of records, for example `windows`. Each Index has a retention period and a placement on one or more Indexers. |
| Backing Index | The internal storage unit of an Index on one Indexer. You see Backing Indexes when you inspect placement and storage. |
| Data View | A named set of Index patterns with a time field, for example **Windows** over `windows`. Discover, dashboards and Detection Rules read through Data Views. |
| Pipeline | The ordered routing conditions and processors that parse a raw record into fields before it is stored. |
| Pack | A versioned bundle of inputs, pipeline, Index, Data View, Detection Rules, dashboards and reports for one data source. |
| Detection Rule | A scheduled StrikeQL query whose matches become alerts. |
| Control Plane | The PolarStrike server that runs the Console, the API, scheduling and the Atlas services. |

## Stage 1: Collect

A source reaches an Index in one of three ways:

| Path | Where it runs | Example |
| --- | --- | --- |
| Collector input | On a Node with the `collector` role. The Node keeps a checkpoint per input and spools records it cannot deliver yet. | `windows_event_log` inputs of the Windows pack, syslog listeners |
| HTTP push | On the Control Plane. A sender posts records with the endpoint's token. | An application posting JSON to an HTTP push endpoint |
| API pull | On the Control Plane. Atlas polls a provider API with a stored secret. | Okta System Log, AWS CloudTrail |

The Indexer applies the source's pipeline to each record: routing, processors such as `json`, `grok`, `kv` and `winevent`, then mapping to normalized fields such as `actor.user.name`, `src_endpoint.ip` and `auth.outcome`, the `success` or `failure` result of a sign-in (see [Packs](../data-ingest/packs.md#the-sign-in-outcome-field)). A record that fails processing follows the pipeline's failure policy: it is kept as a failed event, to replay after you fix the pipeline, or it is dropped.

- [Configure sources](../data-ingest/sources.md), [Fix failed events](../data-ingest/fix-failed-events.md)
- [Install a pack](../data-ingest/packs.md), [Build a custom pack](../data-ingest/build-a-custom-pack.md)

## Stage 2: Search and detect

A search names a Data View, a time range and a StrikeQL query. The Control Plane validates the query, resolves the Data View to Indexes, sends the query to every Indexer that holds a Backing Index of those Indexes, and merges the answers. A query that is only a filter returns records; a query with pipeline stages after `|` returns a table.

{% code title="Failed Windows logons per account, from the Windows Data View" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures, dc(src_endpoint.ip) AS sources by actor.user.name
| sort -failures
```
{% endcode %}

A Detection Rule runs the same kind of query on a schedule over a lookback window. Each run executes as the rule's execution identity, a service account, so a rule reads exactly what that account may read. A rule changes through immutable versions: a draft is submitted for review, approved, and deployed. The deployed version keeps running until another version is deployed.

- [Search events in Discover](../analytics/discover.md), [Use dashboards](../analytics/dashboards.md)
- [Create a Detection Rule](../security/detection-rules.md), [Review and deploy a Detection Rule version](../security/detection-rule-details.md)
- [StrikeQL](/docs/strikeql/README.md)

## Stage 3: Respond

A run that matches creates alerts. Alerts appear on **Alerts**, where the **Triage queue** view lists those that still need work. They add risk to the entities they name, and can be closed with a disposition.

| Object | What it groups | Where to work it |
| --- | --- | --- |
| Alert | One Detection Rule match | [Work the triage queue](../security/alerts.md#work-the-triage-queue), [Investigate and close an alert](../security/alerts.md) |
| Case | The investigation record: linked alerts, evidence, tasks, response requests, a response target and the closing disposition | [Manage cases](../security/cases.md) |
| Hunt | A hypothesis-driven investigation whose findings can be handed to a case or a Detection Rule | [Run a hunt](../security/hunts.md) |

SOAR playbooks automate responses on alerts and cases, and baselines and risk scoring add behavioural context. See [Run SOAR playbooks](../response/soar.md), [Create a behavioural baseline](../security/baselines.md) and [Triage entity risk](../security/risk.md).

## Who owns what

| Area | Owned by | Changed through |
| --- | --- | --- |
| Inputs, Index, Data View, rules and dashboards a pack installed | The pack | Pack **Configure**, upgrade, roll back or remove. A direct edit is refused with `PACK_MANAGED_ASSET`. |
| Detection Rules, dashboards and Data Views you create | Your realm | Their own pages |
| Atlas behaviour such as case grouping, response targets and AI assistance | Atlas Settings | [Change Atlas Settings](../data-management/settings.md) |
| Indexers, Node Policies, users and roles | The platform | [Platform documentation](/docs/platform/README.md) |

## Next steps

- [Quickstart](../get-started/quickstart.md)
- [Configure sources](../data-ingest/sources.md)
- [Search events in Discover](../analytics/discover.md)
- [Working with other products](../working-with-other-products.md)
