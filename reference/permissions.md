---
description: "Find the permission every Atlas page and action needs, which built-in roles hold it, and the API-key scopes of the Atlas machine surface."
tags: [Atlas, Reference, Permissions, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Permissions

Every Atlas page and action is authorized by the Control Plane against a named permission, for example `detection_rules:deploy`. A role is a set of permissions; you get them through the roles assigned to you in a realm. This page lists the permissions per navigation group, the built-in roles that hold them, and the API-key scopes Atlas defines.

## How Atlas applies permissions

- A navigation item needs the permission in the table below. Without it the item is hidden.
- On a page, a control you may not use stays visible and is disabled. Its tooltip names the missing permission, for example **Requires alerts:manage.** or **You have read-only access to packs.**
- The Control Plane checks every request again. A refused request returns `FORBIDDEN` (HTTP 403).
- Each API area has a read permission for `GET` requests and a write permission for changes. Specific actions, such as approving a Detection Rule version, need their own permission on top.

To grant permissions, see [Assign a role](/docs/platform/identity/assign-a-role.md) and [Create a custom role](/docs/platform/identity/create-a-role.md).

## Retired incidents permissions

Incidents are now part of Cases, and the five `incidents:*` permissions are retired. When the Control Plane upgrades, every role that was allowed an incidents permission, custom roles included, is granted the permission that now guards the same work, with the same realm and condition. Deny grants are not carried over.

| Retired permission | Granted instead |
| --- | --- |
| `incidents:read` | `cases:read` |
| `incidents:triage` | `cases:update` and `cases:create` |
| `incidents:assign` | `cases:assign` |
| `incidents:update` | `cases:update` and `risk:triage` |
| `incidents:manage` | `alerts:manage` |

## Navigation

| Navigation item | Group | Permission |
| --- | --- | --- |
| **Dashboards** | Analytics | `dashboards:read` |
| **Discover** | Analytics | `discover:read` |
| **Saved Searches** | Analytics | `logs:read` |
| **Query History** | Analytics | `discover:read` |
| **Reports** | Analytics | `reports:read` |
| **Alerts** | Security Operations | `alerts:read` |
| **Cases** | Security Operations | `cases:read` |
| **Hunts** | Security Operations | `hunts:read` |
| **Detection Rules** | Security Operations | `detection_rules:read` |
| **Baselines** | Security Operations | `alerts:read` |
| **Risk** | Security Operations | `alerts:read` |
| **Assets & Identities** | Intelligence & Response | `assets:read` |
| **SOAR** | Intelligence & Response | `soar:read` |
| **Received Intelligence** | Intelligence & Response | `alerts:read` |
| **Collection** | Data Ingest | `collector_sources:read` |
| **Packs** | Data Ingest | `packs:read` |
| **Cost & Capacity** | Data Management | `usage:read` |
| **Settings** | Data Management | `settings:read` |
| **Indexes** | Data Management | `indexes:read` |
| **Data Views** | Data Management | `data_views:read` |

The triage queue is the **Triage queue** view of **Alerts**, and Vela proposals are decided in the shared **Approvals** inbox. Indexers and their policies are under **Infrastructure**, **Indexers**, which needs `indexers:read`.

## Analytics

| Action | Permission |
| --- | --- |
| Search in Discover, inspect and explain a search, **Ask AI**, export results, read query history | `discover:read` |
| Stream in Real Time, open the **Lineage** view of a record | `events:read` |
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
| Read alerts and the **Triage queue** view | `alerts:read` |
| Acknowledge and assign alerts | `alerts:ack` (or `alerts:manage`) |
| Close alerts | `alerts:close` (or `alerts:manage`) |
| Reopen alerts and every other alert change | `alerts:manage` |
| AI triage summary on an alert | `detection_alerts:read` |
| Read Detection Rules | `detection_rules:read` |
| Create, edit, clone and delete rules; add exceptions and data requirements | `detection_rules:manage` |
| Preview or test a rule query | `detection_rules:test` |
| Approve or reject a rule version | `detection_rules:approve` |
| Deploy, roll back, retire, enable and disable a rule, including **Enable** and **Disable** in the Detection Rules bulk bar | `detection_rules:deploy` |
| **Run now** (rule page and bulk bar), backfills and **Check coverage now** | `detection_rules:run` |
| Change a rule's execution identity (**Runs as** in the rule editor) | `detection_rules:manage`, `service_accounts:delegate` on the current and the chosen account, and `service_accounts:read` to list the accounts |
| Translate Sigma rules and preview them; import the previewed rules (see [Import Sigma rules](../security/import-sigma-rules.md)) | `sigma:translate`; `sigma:import` |
| Read cases | `cases:read` |
| Create a case | `cases:create` |
| Change a case: status, alerts, tasks, hold, merge, split, reverse grouping, evidence review, attachments | `cases:update` |
| Attach a record to a case by id | `cases:update`, `discover:read` and read access to the record's Index |
| Assign cases | `cases:assign` |
| Comment on cases and add notes | `cases:comment` |
| Archive and restore cases | `cases:delete` |
| Export cases; run a bulk action | `cases:read`, plus the action's own permission for each case: `cases:assign` to assign, `cases:update` to change status, `cases:delete` to archive |
| Run SOAR responses from a case | `cases:update`, `alerts:read`, `soar:read` and `soar:run` |
| Read hunts | `hunts:read` |
| Plan and run hunts: scope, steps, saved queries, pivots, notes and findings | `hunts:manage` |
| Assign hunt owners and collaborators | `hunts:share` |
| Conclude a hunt; send findings to a case or a Detection Rule | `hunts:conclude`, plus the target's own permission |
| Read, manage and run baselines | `baselines:read`, `baselines:manage`, `baselines:run` |
| Read entity risk | `risk:read` |
| Acknowledge or close a risk notable; review a contribution | `risk:triage` |
| Add a risk notable to a case | `cases:read`, and `cases:create` or `cases:update` |
| **Risk scoring** in Atlas Settings (see [Tune risk scoring](../security/risk-scoring.md)) | `risk:manage` |
| **Add contribution** in the Risk entity sheet (see [Add a manual risk contribution](../security/add-risk-contribution.md)) | `risk:contribute` |
| Read Vela proposals in the **Approvals** inbox | `cases:read` |
| Approve a Vela proposal, reject another person's proposal | `cases:update` |
| Use Vela's Atlas tools, including staging a case proposal | `vela:use`; the case summary also needs `cases:read` |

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
| Ask Forecast a question from an alert, a case or a Discover record | `discover:read`, plus read access to that record |

## Data Ingest

| Action | Permission |
| --- | --- |
| Read sources and inputs on **Collection** | `collector_sources:read` (pull sources also with `pullers:read`) |
| Create, test, activate and change sources | `collector_sources:manage` |
| Manage and test API pull sources | `pullers:manage`, `pullers:test` |
| Read and manage HTTP push endpoints | `collectors:read`, `collectors:manage` |
| Store a credential a source or pack needs | `secrets:manage` |
| Open the **Failed events** tab and **Parser rollouts** | `pipelines:read` |
| Replay failed events | `pipelines:replay` |
| Cancel a parser rollout | `pipelines:deploy` |
| Preview parsing (pack builder, **Test parsing**) | `pipelines:simulate` |
| Create pipelines and append versions through the API | `pipelines:author` |
| Read packs | `packs:read` |
| Install, configure, upgrade, roll back, remove and import packs; build a custom pack; download an installed pack's archive | `packs:manage` |

## Data Management

| Action | Permission |
| --- | --- |
| Read Indexes | `indexes:read` |
| Create and change Indexes, retention | `indexes:manage` |
| Legal hold, redaction, placement | `indexes:hold`, `indexes:redact`, `indexes:placement` |
| Request and approve deletion | `indexes:delete`, `indexes:delete:approve` |
| Request and approve crypto-erase | `indexes:crypto_erase`, `indexes:crypto_erase:approve` |
| Read and manage Data Views | `data_views:read`, `data_views:manage` |
| Read Indexers | `indexers:read` |
| Enroll, configure, drain, restore and verify Indexers | `indexers:enroll`, `indexers:configure`, `indexers:drain`, `indexers:restore`, `indexers:verify` |
| Indexer identity, storage key and maintenance | `indexers:identity:manage`, `indexers:storage_key:rotate`, `indexers:maintenance:reconcile` |
| Indexer Policies, including ingest limits, and groups | `indexer_policies:read`, `indexer_policies:manage`, `indexer_policies:activate`, `indexer_policies:assign`, `indexer_groups:read`, `indexer_groups:manage` |
| Read capacity, usage and cost; manage the price and budgets | `usage:read`, `usage:manage` |
| Read, edit, preview, publish and restore Atlas Settings | `settings:read`, `settings:edit`, `settings:preview`, `settings:publish`, `settings:restore` |

## Built-in roles

| Role | Atlas permissions it holds |
| --- | --- |
| `super_admin`, `realm_owner` | Every Atlas permission |
| `security_admin` | All permissions of the families `alerts`, `detection_rules`, `detection_alerts`, `assets`, `soar`, `packs`, `sigma`, `data_views`, `dashboards`, `visualizations`, `discover`, `events`, `logs`, `reports`, `baselines`, `cases` (except `cases:delete`), `collector_sources`, `knowledge_bases`, `risk`, `hunts`, `retention`, `storage`; plus `indexes:read`, `indexes:manage`, `indexes:placement`, `indexes:hold`, `indexes:redact`, `indexers:read`, `indexer_groups:read`, `indexer_policies:read`, `pullers:read`, `pullers:test`, `usage:read`, `pipelines:simulate`, `pipelines:replay`, `vela:use` |
| `security_analyst` | Every `:read` permission of `dashboards`, `discover`, `events`, `logs`, `data_views`, `indexes`, `alerts`, `assets`, `soar`, `detection_alerts`, `detection_rules`, `visualizations`, `reports`, `baselines`, `cases`, `collector_sources`, `indexers`, `indexer_groups`, `indexer_policies`, `knowledge_bases`, `pullers`, `risk`, `usage` and `hunts`; and `alerts:ack`, `alerts:close`, `cases:create`, `cases:update`, `cases:assign`, `cases:comment`, `risk:contribute`, `risk:triage`, `logs:saved_searches:manage`, `logs:saved_searches:share`, `logs:saved_searches:schedule`, `hunts:manage`, `hunts:share`, `hunts:conclude`, `vela:use` |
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
