---
description: "Find the permission every Atlas page and action needs, which built-in roles hold it, and the API-key scopes of the Atlas machine surface."
tags: [Atlas, Reference, Permissions, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Permissions

Every Atlas page and action is authorized by the Control Plane against a named permission, for example `detection_rules:deploy`. A role is a set of permissions; you get them through the roles assigned to you in a realm. This page lists the permissions per navigation group, the built-in roles that hold them, and the API-key scopes Atlas defines.

## How Atlas applies permissions

- A navigation item needs the permission in the table below. Without it the item is hidden.
- On a page, a control you may not use stays visible and is disabled. Its tooltip names the missing permission, for example **You have read-only access to packs.**
- The Control Plane checks every request again. A refused request returns `FORBIDDEN` (HTTP 403).
- Each API area has a read permission for `GET` requests and a write permission for changes. Specific actions, such as approving a Detection Rule version, need their own permission on top.

To grant permissions, see [Assign a role](/docs/platform/identity/assign-a-role.md) and [Create a custom role](/docs/platform/identity/create-a-role.md).

## Navigation

| Navigation item | Group | Permission |
| --- | --- | --- |
| **Dashboards** | Analytics | `dashboards:read` |
| **Discover** | Analytics | `discover:read` |
| **Saved Searches** | Analytics | `discover:read` |
| **Query History** | Analytics | `discover:read` |
| **Reports** | Analytics | `reports:read` |
| **Hunts** | Security Operations | `hunts:read` |
| **Incidents** | Security Operations | `incidents:read` |
| **Triage Queue** | Security Operations | `alerts:read` |
| **Alerts** | Security Operations | `alerts:read` |
| **Cases** | Security Operations | `alerts:read` |
| **Detection Rules** | Security Operations | `detection_rules:read` |
| **Baselines** | Security Operations | `alerts:read` |
| **Risk** | Security Operations | `alerts:read` |
| **Vela Proposals** | Security Operations | `incidents:read` |
| **Assets & Identities** | Intelligence & Response | `assets:read` |
| **SOAR** | Intelligence & Response | `soar:read` |
| **Received Intelligence** | Intelligence & Response | `alerts:read` |
| **Sources** | Data Ingest | `nodes:read` |
| **HTTP Collectors** | Data Ingest | `collectors:read` |
| **Packs** | Data Ingest | `packs:read` |
| **Indexes** | Data Management | `indexes:read` |
| **Data Views** | Data Management | `data_views:read` |
| **Storage policy** | Data Management | `indexers:read` |
| **Cost & Capacity** | Data Management | `usage:read` |
| **Settings** | Data Management | `settings:read` |

## Analytics

| Action | Permission |
| --- | --- |
| Search in Discover, Inspect, Explain, **Ask AI**, export results, read query history | `discover:read` |
| Stream in Real Time, open event lineage | `events:read` |
| A pipeline that ends in `collect` or `outputlookup` | `indexes:manage` |
| Read saved searches | `logs:read` |
| Create, edit and delete saved searches | `logs:saved_searches:manage` |
| Share a saved search | `logs:saved_searches:share` |
| Schedule a saved search | `logs:saved_searches:schedule` |
| Open dashboards | `dashboards:read` |
| Create, edit, share, duplicate and delete dashboards | `dashboards:manage` |
| Add a saved visualization to a dashboard | `visualizations:read` |
| Save a visualization to the library | `visualizations:manage` |
| Read report schedules and runs | `reports:read` |
| Create and change report schedules | `reports:manage` |
| Run a report now | `reports:run` |
| Run a report as a service account | `service_accounts:read` and `service_accounts:delegate` |

## Security Operations

| Action | Permission |
| --- | --- |
| Read alerts and the triage queue | `alerts:read` |
| Acknowledge and assign alerts | `alerts:ack` |
| Close alerts | `alerts:close` |
| Reopen alerts (and every alert action) | `alerts:manage` |
| AI triage summary on an alert | `detection_alerts:read` |
| Read Detection Rules | `detection_rules:read` |
| Create, edit, clone and delete rules (**Create rule**, **Edit draft**, **Clone**, **Delete**); add exceptions and data requirements | `detection_rules:manage` |
| Approve or reject a rule version | `detection_rules:approve` |
| Deploy, roll back, retire, enable and disable a rule, including **Enable** and **Disable** in the Detection Rules bulk bar | `detection_rules:deploy` |
| **Run now** (rule page and bulk bar), backfills and **Check coverage now** | `detection_rules:run` |
| Change a rule's execution identity (**Runs as** in the rule editor) | `detection_rules:manage`, `service_accounts:delegate` on the current and the chosen account, and `service_accounts:read` to list the accounts |
| **Import Sigma rules** and **Preview translation**; import the previewed rules (see [Import Sigma rules](../security/import-sigma-rules.md)) | `sigma:translate`; `sigma:import` |
| Read incidents and proposals | `incidents:read` |
| Accept or reject incident proposals | `incidents:triage` |
| Assign incidents | `incidents:assign` |
| Edit, change status, merge, unmerge, split and detach incidents | `incidents:update` |
| Read cases | `cases:read` |
| Create, update, assign and comment on cases | `cases:create`, `cases:update`, `cases:assign`, `cases:comment` |
| Archive and restore cases | `cases:delete` |
| Run SOAR responses from a case | `cases:update`, `alerts:read`, `soar:read` and `soar:run` |
| Read, manage, share and conclude hunts | `hunts:read`, `hunts:manage`, `hunts:share`, `hunts:conclude` |
| Read, manage and run baselines | `baselines:read`, `baselines:manage`, `baselines:run` |
| Read entity risk and triage it | `risk:read`, `risk:triage` |
| **Save changes** on **Risk scoring** in Atlas Settings (see [Tune risk scoring](../security/risk-scoring.md)); **Add contribution** in the Risk entity sheet (see [Add a manual risk contribution](../security/add-risk-contribution.md)) | `risk:manage`; `risk:contribute` |
| Read Vela proposals | `incidents:read` |
| Approve a Vela proposal, reject another person's proposal | `incidents:update` |
| Vela health panel and staging | `vela:use` |

## Intelligence & Response

| Action | Permission |
| --- | --- |
| Read assets and identities | `assets:read` |
| Create, import and change assets and identities | `assets:manage` |
| Read playbooks and runs | `soar:read` |
| Create and change playbooks | `soar:manage` |
| Run a playbook | `soar:run` |
| Reconcile a step whose outcome is unknown | `soar:reconcile_steps` |
| Read received intelligence | `alerts:read` |
| Ask Forecast a question from an alert, incident, case or Discover record | `discover:read`, plus read access to that record |

## Data Ingest

| Action | Permission |
| --- | --- |
| Read sources and inputs | `collector_sources:read` |
| Create, test, activate and change sources | `collector_sources:manage` |
| Manage and test API pull sources | `pullers:manage`, `pullers:test` |
| Store a credential a source or pack needs | `secrets:manage` |
| Read pipelines and event schemas | `pipelines:read` |
| Author, simulate, deploy and replay pipelines | `pipelines:author`, `pipelines:simulate`, `pipelines:deploy`, `pipelines:replay` |
| Read and manage HTTP Collectors | `collectors:read`, `collectors:manage` |
| Read packs | `packs:read` |
| Install, configure, upgrade, roll back, remove and import packs | `packs:manage` |

## Data Management

| Action | Permission |
| --- | --- |
| Read Indexes | `indexes:read` |
| Create and change Indexes, retention | `indexes:manage` |
| Legal hold, redaction, placement | `indexes:hold`, `indexes:redact`, `indexes:placement` |
| Request and approve deletion | `indexes:delete`, `indexes:delete:approve` |
| Request and approve crypto-erase | `indexes:crypto_erase`, `indexes:crypto_erase:approve` |
| Read and manage Data Views | `data_views:read`, `data_views:manage` |
| Read and save the storage policy | `storage:read`, `retention:manage` |
| Read Indexers | `indexers:read` |
| Enroll, configure, drain, restore and verify Indexers | `indexers:enroll`, `indexers:configure`, `indexers:drain`, `indexers:restore`, `indexers:verify` |
| Indexer identity, storage key and maintenance | `indexers:identity:manage`, `indexers:storage_key:rotate`, `indexers:maintenance:reconcile` |
| Indexer Policies and groups | `indexer_policies:read`, `indexer_policies:manage`, `indexer_policies:activate`, `indexer_policies:assign`, `indexer_groups:read`, `indexer_groups:manage` |
| Read usage and cost; manage prices and budgets | `usage:read`, `usage:manage` |
| Read, edit, preview, publish and restore Atlas Settings | `settings:read`, `settings:edit`, `settings:preview`, `settings:publish`, `settings:restore` |

## Built-in roles

| Role | Atlas permissions it holds |
| --- | --- |
| `super_admin`, `realm_owner` | Every Atlas permission |
| `security_admin` | All permissions of the families `alerts`, `detection_rules`, `detection_alerts`, `assets`, `soar`, `packs`, `sigma`, `data_views`, `dashboards`, `visualizations`, `discover`, `events`, `logs`, `reports`, `baselines`, `cases` (except `cases:delete`), `collector_sources`, `knowledge_bases`, `risk`, `hunts`, `incidents`, `retention`, `storage`; plus `indexes:read`, `indexes:manage`, `indexes:placement`, `indexes:hold`, `indexes:redact`, `indexers:read`, `indexer_groups:read`, `indexer_policies:read`, `pullers:read`, `pullers:test`, `usage:read`, `pipelines:simulate`, `pipelines:replay`, `vela:use` |
| `security_analyst` | Every `:read` permission of those families plus `indexers`, `indexer_groups`, `indexer_policies`, `pullers` and `usage`; and `alerts:ack`, `alerts:close`, `cases:create`, `cases:update`, `cases:assign`, `cases:comment`, `risk:contribute`, `risk:triage`, `incidents:triage`, `incidents:assign`, `incidents:update`, `logs:saved_searches:manage`, `logs:saved_searches:share`, `logs:saved_searches:schedule`, `hunts:manage`, `hunts:share`, `hunts:conclude`, `vela:use` |
| `node_operator` | All permissions of `collectors`, `collector_sources`, `pullers`, `indexers`, `indexer_groups`, `indexer_policies`, `pipelines`, `retention`, `storage`; plus `indexes:read`, `indexes:manage`, `indexes:placement`, `usage:read` |
| `auditor` | Every Atlas permission that ends in `:read` |

No built-in role below `realm_owner` holds `indexes:delete`, `indexes:delete:approve`, `indexes:crypto_erase` or `indexes:crypto_erase:approve`. Built-in roles cannot be edited; clone one to change it. See [Permissions](/docs/platform/reference/permissions.md) in the platform space.

## API-key scopes of the Atlas machine surface

| Scope | Allows | Risk |
| --- | --- | --- |
| `internal:alerts:read` | Pull Atlas Detection Rule alerts | medium |
| `internal:alerts:write` | Push triage status back onto Atlas alerts | high |
| `internal:indexers:read`, `internal:indexers:write`, `internal:indexers:heartbeat` | Indexer policy, identity and heartbeat traffic. These endpoints also require the Indexer's mutual TLS identity. | medium, high, medium |

The API-key preset **Polaris Atlas connector key** (`atlas-connector`) grants `internal:alerts:read` and `internal:alerts:write`. Polaris uses it for its **PolarStrike Atlas** SIEM connector. See [Working with other products](../working-with-other-products.md) and [Create an API key](/docs/platform/identity/create-an-api-key.md).

## Next steps

- [Before you begin](../get-started/before-you-begin.md)
- [Error codes](error-codes.md)
- [Assign a role](/docs/platform/identity/assign-a-role.md)
- [Create a custom role](/docs/platform/identity/create-a-role.md)
