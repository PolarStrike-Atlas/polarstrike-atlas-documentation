---
description: "How Telemetry travels from a source to an Index, how a search and a Detection Rule read it, how alerts become cases, and the words the rest of this space uses."
tags: [Atlas, Concepts]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# How Atlas works

Atlas collects Telemetry into Indexes, lets people search it and Detection Rules watch it, and turns what the rules find into alerts that analysts work in cases and hunts. This page explains each stage once, so the other pages can use the words without explaining them again.

1. **Collect.** A pack or a source you add tells Atlas what to read. A Node with the `collector` role reads files, event logs and network listeners on its host. HTTP push and API pull sources need no Node.
2. **Store.** An Indexer receives each record, parses it into fields and stores it in an Index.
3. **Search.** A Data View names the Indexes to read. Discover, dashboards, saved searches and reports search through it with StrikeQL.
4. **Detect.** A Detection Rule runs its search on a schedule. Each match opens an alert.
5. **Respond.** Analysts take alerts from the triage queue, group them into cases and follow ideas in hunts.

## Words used in this space

| Word | Meaning |
| --- | --- |
| Telemetry | Records collected from hosts, network devices and services, for example Windows event log entries. |
| Security Event | A record or an alert that matters for security, such as a failed sign-in or a Detection Rule match. |
| Node | A host that runs the PolarStrike Node software. A Node with the `collector` role reads sources for Atlas. |
| Node Policy | The settings a group of Nodes runs: their roles and their inputs. Atlas adds its inputs to the `collector` role of a Node Policy. |
| Indexer | The server that stores Indexes and answers searches over them. |
| Index | A named store of records, for example `windows`. Each Index keeps records for its retention period on one or more Indexers. |
| Backing Index | The part of an Index that one Indexer holds. Another Indexer can keep a copy of it. You see it when you look at where an Index is stored. |
| Data View | A named set of Indexes, for example **Windows** over `windows`. Discover, dashboards and Detection Rules read through Data Views. |
| Pipeline | The steps that turn a raw record into fields before it is stored. |
| Pack | A versioned bundle for one data source: inputs, pipeline, Index, Data View, Detection Rules, dashboards, saved searches and reports. |
| Detection Rule | A StrikeQL search that runs on a schedule and opens an alert for what it matches. |
| Control Plane | The PolarStrike server behind the Console. It checks permissions, plans searches and runs schedules. |

## Collect

A source reaches an Index in one of three ways:

| Way | Where it runs | Example |
| --- | --- | --- |
| Collector input | On a Node with the `collector` role. The Node remembers how far it has read and keeps records it cannot deliver yet until the Indexer is reachable. | The event log inputs of the Windows pack, a syslog listener |
| HTTP push | On the Control Plane. A sender posts records to an endpoint with its token. | An application that posts JSON |
| API pull | On the Control Plane. Atlas reads a provider's API with a stored secret. | A cloud audit log |

The Indexer parses each record with the source's pipeline and maps it to common field names such as `actor.user.name`, `src_endpoint.ip` and `auth.outcome`, so one search can cover sources from different vendors. A record a step of the pipeline cannot read is still stored in its Index, with what was parsed, the event as it arrived and the step that failed and why, unless the pipeline says to drop it.

See [Configure sources](../data-ingest/sources.md), [Find and fix partly parsed records](../data-ingest/fix-partly-parsed-records.md) and [Install a pack](../data-ingest/packs.md).

## Search and detect

A search names a source (a Data View or an Index), a time range and a StrikeQL query. The Control Plane checks the query and your permissions and hands it to one of the Indexers. That Indexer reads what it holds, asks the others for the rest, and puts the answers together. Each search begins at another one, so none of them does the work of all. A query that is only a filter returns records. A query with stages after `|` returns a table.

{% code title="Windows Data View | failed sign-ins per account" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code IN ("4625", "4771")
| stats count AS failures, dc(src_endpoint.ip) AS sources by user.name
| sort -failures
```
{% endcode %}

A record counts once, however many Indexers keep it. While an Indexer does not answer, those with copies of its records answer for it, and the result is whole. When nobody has them, the result says that it is not whole. Missing data is never counted as zero matches.

Every search runs with the permissions of the person who runs it, so two people can see different results for the same query.

A Detection Rule runs the same kind of search on a schedule, over a window that looks back from each run. It belongs to no person: the platform runs it. Deploying or enabling a rule approves its data access with yours, so nobody can make a rule read data they cannot read themselves. A rule changes through versions: a draft is reviewed, approved and deployed, and the deployed version keeps running until another one replaces it.

See [Search events in Discover](../analytics/discover.md), [Use dashboards](../analytics/dashboards.md), [Create a Detection Rule](../security/detection-rules.md) and [StrikeQL](/docs/strikeql/README.md).

## Respond

| Thing | What it is | Where to work it |
| --- | --- | --- |
| Alert | One match of a Detection Rule, with what it matched and why. | [Investigate and close an alert](../security/alerts.md) |
| Case | An investigation: linked alerts, evidence, tasks, a response target and the closing decision. | [Manage cases](../security/cases.md) |
| Hunt | An investigation that starts from an idea instead of an alert. Its findings can become a case or a Detection Rule. | [Run a hunt](../security/hunts.md) |

Alerts also add risk to the users, hosts and addresses they name. SOAR playbooks act on alerts and cases automatically. See [Triage entity risk](../security/risk.md) and [Run SOAR playbooks](../response/soar.md).

## Who changes what

| Thing | Owned by | Changed through |
| --- | --- | --- |
| Inputs, Index, Data View, rules, dashboards, saved searches and reports a pack installed | The pack | The pack's **Configure**, upgrade, roll back or remove. Duplicate a pack dashboard or report to change your own copy. |
| Detection Rules, dashboards, saved searches and Data Views you create | Your tenant | Their own pages |
| Atlas behaviour such as case grouping and response targets | Atlas **Settings** | [Change Atlas Settings](../data-management/settings.md) |
| Indexers, Node Policies, users and roles | The platform | [Platform documentation](/docs/platform/README.md) |

## Next steps

- [Quickstart](../get-started/quickstart.md)
- [Search events in Discover](../analytics/discover.md)
- [Configure sources](../data-ingest/sources.md)
- [Working with other technologies](../working-with-other-products.md)
