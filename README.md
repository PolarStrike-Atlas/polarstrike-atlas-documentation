---
description: "What Atlas does, how its areas are laid out, and where to start: what you need, the quickstart, Discover, dashboards and the triage queue."
tags: [Atlas, SIEM, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Atlas overview

Atlas is the security data platform and SIEM of PolarStrike. It collects Telemetry from your hosts, network sensors and cloud services, stores it in Indexes on Indexers, and lets you search it with StrikeQL, chart it on dashboards and watch it with Detection Rules. The alerts those rules open are worked in the triage queue, cases and hunts.

| You want to | Read |
| --- | --- |
| Check what Atlas needs first | [Before you begin](get-started/before-you-begin.md) |
| Get from no data to your first alerts | [Quickstart](get-started/quickstart.md) |
| Learn the parts and the terms | [How Atlas works](concepts/how-atlas-works.md) |
| Search your data | [Search events in Discover](analytics/discover.md) |
| Read and build dashboards | [Use dashboards](analytics/dashboards.md) |
| Work the alerts your rules open | [Work the triage queue](security/alerts.md#work-the-triage-queue) |

## Find your way around

<figure><picture><source srcset=".gitbook/assets/atlas-analytics-areas-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/atlas-analytics-areas.webp" alt="The Atlas area menu open over the Analytics pages, with the pages of the Analytics area beside it"></picture><figcaption><p>The Atlas areas</p></figcaption></figure>

Atlas groups its pages in areas. Select the area name at the left of the bar under the top bar, such as **Analytics**, to switch.

1. **The pages of the area you are in.**
2. **The area menu** lists every area. The one you are in has a tick.

| Area | Its pages | Read |
| --- | --- | --- |
| **Analytics** | **Dashboards**, **Discover**, **Saved Searches**, **Query History** and **Reports** | [Search events in Discover](analytics/discover.md) |
| **Security Operations** | **Alerts**, **Cases**, **Hunts**, **Detection Rules**, **Baselines** and **Risk** | [Work the triage queue](security/alerts.md#work-the-triage-queue), [Manage cases](security/cases.md) |
| **Intelligence & Response** | **Assets & Identities**, **Threat Intelligence** and **SOAR** | [Match logs against threat intelligence](response/threat-intelligence.md), [Run SOAR playbooks](response/soar.md) |
| **Data Ingest** | **Collection** and **Packs**: where Telemetry comes from | [Configure sources](data-ingest/sources.md), [Install a pack](data-ingest/packs.md) |
| **Data Management** | **Indexes**, **Data Views** and **Cost & Capacity** | [Manage Indexes](data-management/indexes.md) |
| **Settings** | Settings that apply to Atlas across the tenant | [Change Atlas Settings](data-management/settings.md) |

You see only the pages your role may open. Selecting the Atlas logo opens your default dashboard: the one you chose with **Set as my default**, or the tenant's default. See [Set your default dashboard](analytics/dashboards.md#set-your-default-dashboard).

Indexers, Nodes and Node Policies are managed in the platform's **Infrastructure** pages, outside Atlas. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md) and [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).

## Who uses Atlas

| Role | Works mostly in |
| --- | --- |
| Security analyst | Alerts, Cases, Discover, Hunts and dashboards |
| Security engineer | Detection Rules, Collection, Packs, Indexes, Data Views, Baselines, Risk and Atlas Settings |
| Tenant administrator | Everything in Atlas, plus Cost & Capacity budgets and Index deletion |

## Next steps

- [Before you begin](get-started/before-you-begin.md)
- [Quickstart](get-started/quickstart.md)
- [How Atlas works](concepts/how-atlas-works.md)
- [Working with other technologies](working-with-other-products.md)
- [StrikeQL](/docs/strikeql/README.md)
