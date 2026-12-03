---
description: "What Atlas does, who uses it, and the order in which to set it up: Indexer, collector Node, packs, search, Detection Rules and cases."
tags: [Atlas, SIEM, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Atlas overview

Atlas is the security data platform and SIEM of PolarStrike. It collects Telemetry from your hosts, network sensors and cloud services, stores it in Indexes on Atlas Indexers, and lets you search it with StrikeQL, chart it on dashboards and run Detection Rules against it. Alerts from those rules feed the triage queue, cases and hunts. Security analysts, detection engineers and SOC leads work in Atlas every day; platform operators use it to manage ingest, Indexes and storage.

Opening Atlas takes you to your default dashboard when your role can read dashboards: your personal default, or the realm's default. Otherwise it opens the first workspace your role can use, starting with Alerts, Cases and Discover.

## Start here

1. [Before you begin](get-started/before-you-begin.md): the license, roles, Indexer and Node that Atlas needs.
2. [Quickstart](get-started/quickstart.md): install the Windows pack on a collector Node, search the events in Discover and switch on Detection Rules.
3. [How Atlas works](concepts/how-atlas-works.md): how Telemetry travels from a source to an alert, and the terms the rest of this space uses.
4. [Search events in Discover](analytics/discover.md): the daily search workspace.
5. [Work the triage queue](security/alerts.md#work-the-triage-queue): pick up and close the alerts your Detection Rules raise.

## Prerequisites at a glance

| You need | Documented in |
| --- | --- |
| An Atlas license applied to the installation | [Import a license](/docs/platform/administration/import-a-license.md) |
| A role that grants Atlas permissions, for example `security_admin` or `security_analyst` | [Permissions](reference/permissions.md), [Assign a role](/docs/platform/identity/assign-a-role.md) |
| At least one enrolled Indexer | [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md), [Manage Indexers](data-management/indexers.md) |
| A Node Policy that runs the `collector` role, and a Node enrolled into it | [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md), [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md) |
| A pack for each data source, for example **Windows** | [Install a pack](data-ingest/packs.md) |

The full list, with the permission each task needs, is in [Before you begin](get-started/before-you-begin.md).

## How the parts fit together

<figure><picture><source srcset=".gitbook/assets/atlas-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/atlas-overview.svg" alt="Sources send Telemetry to a collector Node, which delivers it to an Indexer that parses it into an Index such as windows. A Data View over the Index feeds Discover, dashboards and Detection Rules. Detection Rules raise alerts, which Atlas proposes to group into cases; hunts run beside them."></picture><figcaption><p>Atlas from collection to response.</p></figcaption></figure>

The Atlas navigation follows the same path. Each group has its own section in this space:

| Navigation group | What you do there | Section |
| --- | --- | --- |
| **Analytics** | Search with StrikeQL, build dashboards, save searches, schedule reports | [Search events in Discover](analytics/discover.md) |
| **Security Operations** | Triage alerts, work cases, run hunts and monitor detection health | [Work the triage queue](security/alerts.md#work-the-triage-queue), [Manage cases](security/cases.md), [Monitor Detection Rules](security/monitor-detection-rules.md) |
| **Intelligence & Response** | Assets and identities, SOAR playbooks, intelligence received from Forecast | [Run SOAR playbooks](response/soar.md) |
| **Data Ingest** | Sources, HTTP push endpoints, failed events, packs and the pack builder | [Configure sources](data-ingest/sources.md) |
| **Data Management** | Indexes, Data Views, cost and capacity, Atlas Settings. Indexers and their ingest limits are under **Infrastructure** | [Manage Indexes](data-management/indexes.md) |

## Next steps

- [Before you begin](get-started/before-you-begin.md)
- [Quickstart](get-started/quickstart.md)
- [How Atlas works](concepts/how-atlas-works.md)
- [Working with other products](working-with-other-products.md)
- [StrikeQL](/docs/strikeql/README.md)
