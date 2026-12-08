---
description: "Find the permission every Atlas page and action needs, which built-in roles hold it, and the API-key preset Polaris uses to reach Atlas."
tags: [Atlas, Reference, Permissions, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Permissions

Every Atlas page and action needs a named permission, for example `detection_rules:deploy`. You get permissions through the roles assigned to you in a realm. This page lists the permission for each navigation item and action, and the built-in roles that hold them.

| You want to | Read |
| --- | --- |
| Know why a page or a button is missing or greyed out | [How Atlas applies permissions](#how-atlas-applies-permissions) |
| Find the permission for a navigation item | [Navigation](#navigation) |
| Find the permission for an action | [Analytics](#analytics), [Security Operations](#security-operations), [Intelligence and Response](#intelligence-and-response), [Data Ingest](#data-ingest), [Data Management](#data-management) |
| Choose a built-in role | [Built-in roles](#built-in-roles) |
| Give Polaris access to Atlas alerts | [API-key preset for Polaris](#api-key-preset-for-polaris) |

## How Atlas applies permissions

- A navigation item needs the permission in the [Navigation](#navigation) table. Without it the item is hidden.
- On a page, a control you may not use stays visible and is greyed out. Its tooltip says what you are missing, for example **Requires alerts:manage.** or **You have read-only access to packs.**
- The Control Plane checks every action again when it arrives. If your access changed after the page loaded, the action is refused with **You do not have permission to do this**. Refresh the page to see what your current access allows.
- Each area has a read permission for viewing and a manage permission for changes. Some actions, such as approving a Detection Rule version, need their own permission on top.

Permission names on this page are spelled as on **Identity & Access**, **Permissions**. To grant them, see [Assign a role](/docs/platform/identity/assign-a-role.md) and [Create a custom role](/docs/platform/identity/create-a-role.md).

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
| **Indexes** | Data Management | `indexes:read` |
| **Data Views** | Data Management | `data_views:read` |
| **Settings** | Settings | `settings:read` |

The triage queue is the **Triage queue** view of **Alerts**, and Vela proposals are decided in the shared **Approvals** inbox. Indexers and their policies are under **Infrastructure**, **Indexers**, which needs `indexers:read`.

## Analytics

| Action | Permission |
| --- | --- |
| Search in Discover, inspect and explain a search, **Ask AI**, export results, read query history | `discover:read` |
| Stream in Real Time, open the **Lineage** view of a record | `events:read` |
| A search that ends in `collect` or `outputlookup` | `indexes:manage` |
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
| Change who a rule runs as (**Runs as** in the rule editor) | `detection_rules:manage`, `service_accounts:delegate` on the current and the chosen account, and `service_accounts:read` to list the accounts |
| Translate Sigma rules and preview them; import the previewed rules (see [Import Sigma rules](../security/import-sigma-rules.md)) | `sigma:translate`; `sigma:import` |
| Read cases | `cases:read` |
| Create a case | `cases:create` |
| Change a case: status, alerts, tasks, hold, merge, split, reverse grouping, evidence review, attachments | `cases:update` |
| Attach a record to a case | `cases:update`, `discover:read` and read access to the record's Index |
| Assign cases | `cases:assign` |
| Comment on cases and add notes | `cases:comment` |
| Archive and restore cases | `cases:delete` |
| Export cases; run a bulk action | `cases:read`, plus the action's own permission for each case: `cases:assign` to assign, `cases:update` to change status, `cases:delete` to archive |
| Run SOAR responses from a case | `cases:update`, `alerts:read`, `soar:read` and `soar:run` |
| Read hunts | `hunts:read` |
| Plan and run hunts: scope, steps, saved queries, pivots, notes and findings | `hunts:manage` |
| Assign hunt owners and collaborators | `hunts:share` |
| Conclude a hunt; send findings to a case or a Detection Rule | `hunts:conclude`, plus the permission the case or rule needs |
| Read, manage and run baselines | `baselines:read`, `baselines:manage`, `baselines:run` |
| Read entity risk | `risk:read` |
| Acknowledge or close a risk notable; review a contribution | `risk:triage` |
| Add a risk notable to a case | `cases:read`, and `cases:create` or `cases:update` |
| **Risk scoring** in Atlas Settings (see [Tune risk scoring](../security/risk-scoring.md)) | `risk:manage` |
| **Add contribution** in the Risk entity sheet (see [Add a manual risk contribution](../security/add-risk-contribution.md)) | `risk:contribute` |
| Read Vela proposals in the **Approvals** inbox | `cases:read` |
| Approve a Vela proposal, reject another person's proposal | `cases:update` |
| Use Vela in Atlas, including staging a case proposal | `vela:use`; the case summary also needs `cases:read` |

## Intelligence and Response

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
| Read sources and inputs on **Collection** | `collector_sources:read` (API pull sources also need `pullers:read`) |
| Create, test, activate and change sources | `collector_sources:manage` |
| Manage and test API pull sources | `pullers:manage`, `pullers:test` |
| Read and manage HTTP collectors | `collectors:read`, `collectors:manage` |
| Store a credential a source or pack needs | `secrets:manage` |
| Open **Failed events** and **Parser rollouts** | `pipelines:read` |
| Replay failed events | `pipelines:replay` |
| Cancel a parser rollout | `pipelines:deploy` |
| Test parsing (pack builder, **Test parsing**) | `pipelines:simulate` |
| Read packs | `packs:read` |
| Install, configure, upgrade, roll back, uninstall and import packs; build a custom pack; download an installed pack | `packs:manage` |

See [Sources](../data-ingest/sources.md#who-can-do-what), [Fix failed events](../data-ingest/fix-failed-events.md#who-can-do-what) and [Packs](../data-ingest/packs.md#who-can-do-what) for the same actions in context.

## Data Management

| Action | Permission |
| --- | --- |
| Read Indexes | `indexes:read` |
| Create and change Indexes and their retention | `indexes:manage` |
| Legal hold, redaction, placement | `indexes:hold`, `indexes:redact`, `indexes:placement` |
| Request and approve deletion | `indexes:delete`, `indexes:delete:approve` |
| Request and approve crypto-erase | `indexes:crypto_erase`, `indexes:crypto_erase:approve` |
| Read and manage Data Views | `data_views:read`, `data_views:manage` |
| Read Indexers | `indexers:read` |
| Add, configure, drain, restore and verify Indexers | `indexers:enroll`, `indexers:configure`, `indexers:drain`, `indexers:restore`, `indexers:verify` |
| Indexer identity, storage key and maintenance | `indexers:identity:manage`, `indexers:storage_key:rotate`, `indexers:maintenance:reconcile` |
| Indexer Policies, including ingest limits, and Indexer groups | `indexer_policies:read`, `indexer_policies:manage`, `indexer_policies:activate`, `indexer_groups:read`, `indexer_groups:manage` |
| Read capacity, usage and cost | `usage:read` |
| Set the storage price and budgets | `usage:manage` |
| Read Atlas Settings | `settings:read` |
| Edit a draft, simulate it, publish or approve it, restore an earlier version | `settings:edit`, `settings:preview`, `settings:publish`, `settings:restore` |

## Built-in roles

Role names are spelled as on **Identity & Access**, **Roles**.

| Role | Atlas permissions it holds |
| --- | --- |
| **Super Admin**, **Realm Owner** | Every Atlas permission |
| **Security Administrator** | Every permission of alerts, Detection Rules, detection alerts, assets, SOAR, packs, Sigma, Data Views, dashboards, visualizations, Discover, events, saved searches (`logs`), reports, baselines, cases (except `cases:delete`), sources (`collector_sources`), risk and hunts; plus `indexes:read`, `indexes:manage`, `indexes:placement`, `indexes:hold`, `indexes:redact`, `indexers:read`, `indexer_groups:read`, `indexer_policies:read`, `pullers:read`, `pullers:test`, `usage:read`, `pipelines:simulate`, `pipelines:replay` and `vela:use` |
| **Security Analyst** | Every read permission of dashboards, Discover, events, saved searches, Data Views, Indexes, alerts, assets, SOAR, Detection Rules, visualizations, reports, baselines, cases, sources, Indexers, Indexer groups, Indexer Policies, API pull sources, risk, usage and hunts; and `alerts:ack`, `alerts:close`, `cases:create`, `cases:update`, `cases:assign`, `cases:comment`, `risk:contribute`, `risk:triage`, `logs:saved_searches:manage`, `logs:saved_searches:share`, `logs:saved_searches:schedule`, `hunts:manage`, `hunts:share`, `hunts:conclude` and `vela:use` |
| **Node Operator** | Every permission of HTTP collectors, sources, API pull sources, Indexers, Indexer groups, Indexer Policies and parsers (`pipelines`); plus `indexes:read`, `indexes:manage`, `indexes:placement` and `usage:read` |
| **System Administrator** | Every Atlas Settings permission (`settings:read`, `settings:edit`, `settings:preview`, `settings:publish`, `settings:restore`) |
| **Auditor** | Every Atlas permission that ends in `:read` |

No built-in role other than **Super Admin** and **Realm Owner** holds `indexes:delete`, `indexes:delete:approve`, `indexes:crypto_erase`, `indexes:crypto_erase:approve` or `usage:manage`. Built-in roles cannot be edited; clone one to change it. See [Permissions](/docs/platform/reference/permissions.md) in the platform space.

## API-key preset for Polaris

Polaris reads Atlas alerts and writes its triage status back onto them through its **PolarStrike Atlas** connector. The connector signs in with an API key made from the preset **Polaris Atlas connector key**, which grants two scopes:

| Scope | Allows |
| --- | --- |
| `internal:alerts:read` | Read Atlas alerts |
| `internal:alerts:write` | Write the Polaris triage status back onto Atlas alerts |

See [Working with other products](../working-with-other-products.md) and [Create an API key](/docs/platform/identity/create-an-api-key.md).

## Retired incidents permissions

Incidents are now part of Cases, and the five `incidents:*` permissions are retired. When the Control Plane upgrades, every role that held an incidents permission, custom roles included, is given the permission that now guards the same work, in the same realm and with the same condition. Deny grants are not carried over.

| Retired permission | Given instead |
| --- | --- |
| `incidents:read` | `cases:read` |
| `incidents:triage` | `cases:update` and `cases:create` |
| `incidents:assign` | `cases:assign` |
| `incidents:update` | `cases:update` and `risk:triage` |
| `incidents:manage` | `alerts:manage` |

## Next steps

- [Before you begin](../get-started/before-you-begin.md)
- [Error codes](error-codes.md)
- [Assign a role](/docs/platform/identity/assign-a-role.md)
- [Create a custom role](/docs/platform/identity/create-a-role.md)
