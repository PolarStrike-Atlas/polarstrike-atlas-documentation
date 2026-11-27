---
description: "Look up the error codes Atlas returns, what each one means, and the page that explains how to fix it."
tags: [Atlas, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Error codes

When Atlas refuses a request, the Console shows the error panel with the Control Plane's message and a line of identifiers such as `PACK_MANAGED_ASSET | HTTP 409`. The code is stable; quote it when you ask for help. This page lists the Atlas-specific codes by navigation group. Each row links to the page that explains the cause and the fix.

## Generic codes

Most Atlas refusals use the platform's generic codes. The message is what tells you the cause, so read it in full.

| Code | HTTP | What it means in Atlas |
| --- | --- | --- |
| `VALIDATION_001` | 400 | An input is outside its bounds, for example **at most 500 alerts per bulk operation** or **select between 1 and 100 records to add as evidence**. The message names the field and the limit. |
| `CONFLICT` | 409 | The record changed after you loaded it, or its state does not allow the action, for example **Only an open alert can be acknowledged. Refresh the queue.** Reload, then repeat the action. |
| `NOT_FOUND` | 404 | The record does not exist in this realm, or you may not learn that it does. |
| `FORBIDDEN` | 403 | Your role lacks the permission. The [Permissions](permissions.md) page names it. |

The panel layout, the authentication codes and the remaining generic codes are described in [Error messages and codes](/docs/platform/reference/error-codes.md). StrikeQL parse and execution codes (`SQL1023`, `SQL5003` and the others) are listed in [StrikeQL error codes](/docs/strikeql/reference/error-codes.md).

## Analytics

| Code | Meaning | Page |
| --- | --- | --- |
| `PACK_MANAGED_ASSET` | A pack manages the dashboard, for example **This dashboard is managed by the Windows pack 1.7.2. Only installing, upgrading, rolling back or removing that pack changes it. Duplicate it to customize a copy you own.** | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_VIEW_ONLY` | The dashboard is shared with you for viewing only. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_OWNER_REQUIRED` | Only the owner can share or delete the dashboard. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_REFERENCED_BY_REPORTS` | Report schedules render this dashboard. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_NOT_REALM_VISIBLE` | A realm default must be visible to the whole realm. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_DEFAULT_RESTRICTED` | Only the owner or a realm administrator can set the realm default. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_ALREADY_DEFAULT` | It is already the realm default. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_NO_EARLIER_VERSION` | The dashboard has one version. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_BUILTIN_READ_ONLY` | An older built-in dashboard waits for Atlas Essentials to manage it. | [Use dashboards](../analytics/dashboards.md) |
| `DISCOVER_READ_NOT_GRANTED` | Your roles do not grant `discover:read`. | [Search events in Discover](../analytics/discover.md) |
| `DISCOVER_READ_DENIED` | A role explicitly denies `discover:read`. | [Search events in Discover](../analytics/discover.md) |
| `DISCOVER_ACCOUNT_INACTIVE` | Your account is disabled or must change its password. | [Search events in Discover](../analytics/discover.md) |
| `SQL1023` | The query exceeds 4,096 bytes. | [Search events in Discover](../analytics/discover.md) |
| `SQL2006`, `SQL4006` | An `index=` source is unknown or outside your authorized Indexes. | [Search events in Discover](../analytics/discover.md) |
| `SQL5003`, `SQL5004` | The search would scan more than 10,000,000 candidate rows, or it exceeded the query deadline. | [Search events in Discover](../analytics/discover.md) |
| `INDEXER_QUERY_001` | An Indexer refused the query. The message names the diagnostic. | [Search events in Discover](../analytics/discover.md) |
| `EXPORT_WAITING_USER_LIMIT` | You already have an export running. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_WAITING_REALM_LIMIT`, `EXPORT_WAITING_CAPACITY` | Two exports already run in the realm, or interactive searches use the capacity. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_WAITING_INDEXER_CAPACITY`, `EXPORT_WAITING_INDEXER_UNAVAILABLE` | An Indexer that holds the data is busy or unavailable. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_NOT_READY` | The export is still running. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_EXPIRED` | The file passed its 24 hours and was deleted. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_NOT_PRODUCED` | The export failed or was cancelled before it wrote a file. | [Export search results](../analytics/export-search-results.md) |
| `SAVED_SEARCH_EDIT_DENIED` | You can read the search but hold no owner or edit grant. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_OWNER_REQUIRED` | Only the owner may change sharing or delete the search. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_PARAMETERS_INVALID` | A stored parameter value no longer matches the declared type. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_SCHEDULE_OWNER_UNAUTHORIZED` | The schedule owner lost the account, realm access, permission or share. The schedule paused. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `SAVED_SEARCH_SCHEDULE_CHANGED` | The schedule was disabled, changed or removed after the run was queued. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `SAVED_SEARCH_SCHEDULE_UNSUPPORTED` | No product in this deployment runs schedules for the search type. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `REPORT_EXECUTION_IDENTITY_REQUIRED` | Nobody has approved the report. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_INACTIVE` | The owner's account is disabled, deleted or must change its password. The report paused. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_ACCESS_REVOKED` | The owner no longer has Discover access in this realm. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_SERVICE_ACCOUNT_UNAVAILABLE` | The service account is disabled, expired or lost Discover access. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_REQUIRED` | Another person owns the report. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_PAUSE_REQUIRED` | The identity changes only while the report is paused. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_RUN_IN_PROGRESS` | The report is rendering or delivering. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_RETIRED` | The report is retired. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_NOTHING_TO_RETRY` | Every recipient accepted the artifact, or the run had no recipients. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_PREVIEW_NOT_DELIVERED` | Previews are never delivered. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_RUN_PREDATES_RECEIPTS` | The run predates artifact digests and delivery receipts. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |
| `REPORT_ARTIFACT_WITHDRAWN` | The artifact was withdrawn and its bytes removed. | [Schedule a dashboard report](../analytics/scheduled-reports.md) |

## Security Operations

| Code | Meaning | Page |
| --- | --- | --- |
| `CASE_ATTACHMENT_TOO_LARGE` | The file exceeds 64 MiB. | [Collect and review case evidence](../security/case-evidence.md) |
| `DETECTION_RULE_REVIEW_SEPARATION` | The realm requires an independent reviewer and you authored or submitted the version. | [Review and deploy a Detection Rule version](../security/detection-rule-details.md) |
| `INDEXER_QUERY_001` | The Indexer refused or failed the query during a run or test. | [Create a Detection Rule](../security/detection-rules.md) |
| `INCIDENT_SETTINGS_MOVED` | A client called the retired settings endpoint. Change the **Incidents** policy in Atlas Settings. | [Review incident proposals](../security/incident-candidates.md) |
| `EXCHANGE_RECEIVER_UNAVAILABLE` (503) | Forecast did not answer. Select **Send again** later. | [Manage incidents](../security/incidents.md) |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID`, `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The value or question is empty, malformed or too long. Correct it and ask again. | [Manage incidents](../security/incidents.md) |
| `VELA_PROPOSAL_NOT_PENDING` | The proposal was decided or has expired. Reload the list. | [Review Vela proposals](../security/vela-proposals.md) |
| `VELA_PROPOSALS_DISABLED` | The **AI assistance** policy does not allow proposals. | [Review Vela proposals](../security/vela-proposals.md) |
| `VELA_TOOL_DISABLED` | The **AI assistance** policy disables that tool. | [Review Vela proposals](../security/vela-proposals.md) |
| `INCIDENT_CHANGED` | Vela staged a proposal against an old incident revision. It must restate the proposal. | [Review Vela proposals](../security/vela-proposals.md) |

## Intelligence & Response

| Code | Meaning | Page |
| --- | --- | --- |
| `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` | You have no clearance in Forecast. | [Read received intelligence](../response/received-intelligence.md) |
| `EXCHANGE_RECEIVER_UNAVAILABLE` | Forecast is not installed, licensed or running. | [Read received intelligence](../response/received-intelligence.md) |
| `EXCHANGE_REFUSED` | Forecast refused the request without a more specific code. | [Read received intelligence](../response/received-intelligence.md) |
| `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The question exceeds 2,000 characters. | [Read received intelligence](../response/received-intelligence.md) |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID` | The value is empty or exceeds 512 characters. | [Read received intelligence](../response/received-intelligence.md) |
| `INTELLIGENCE_PAYLOAD_TOO_LARGE` | A delivered package exceeds the bounds set in **Integrations and handoffs**. | [Read received intelligence](../response/received-intelligence.md) |
| `ATLAS_FEATURE_DISABLED` | SOAR is switched off. | [Run SOAR playbooks](../response/soar.md) |

## Data Ingest

| Code | Meaning | Page |
| --- | --- | --- |
| `COLLECTOR_NAME_TAKEN` (409) | Another collector has this name. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_FIELDS_REQUIRED` (400) | Name or destination Index is missing. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_TOKEN_INVALID` (401) | The token is wrong, or the collector was deleted. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_NO_RECORDS` (400) | The body contained no records. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_BODY_INVALID` (400) | The body is neither JSON nor UTF-8 text. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_RECORD_INVALID` (400) | A record has an ambiguous shape that would overwrite a value. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `COLLECTOR_BODY_TOO_LARGE` (413) | More than 10,000 records or more than 25 MiB. Nothing was accepted. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `ATLAS_SOURCE_HTTP_PUSH_RECEIVER_UNAVAILABLE` (409) | The receiver's destination is no longer assigned. | [Create an HTTP collector](../data-ingest/http-collectors.md) |
| `PACK_REQUIRED_BY_DEPENDENTS` | Another installed pack depends on this one. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_CONFLICT_UNRESOLVED` | The plan contains a **Conflict**. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_PLAN_CHANGED` | The installation changed after the preview. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLBACK_REASON_REQUIRED` | A rollback has no reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_ACTIVE` | A rollout is already active. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_GATE_NOT_MET` | The promotion gate is not met. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_REASON_REQUIRED` | A forced promotion or halt has no reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_CURRENT` | The chosen revision is already current. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_NOT_RETAINED` | The revision's archive is no longer retained. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_RULE_EXECUTION_ACCOUNT_REQUIRED` | Enabling the pack's Detection Rules needs an execution account. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ALREADY_INSTALLED` | The same version is already installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DOWNGRADE` | The archive is older than the installed version. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DEPENDENCY_MISSING` | A required pack is not installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_REQUIRED` | The realm requires signatures and the archive is unsigned. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PUBLISHER_UNTRUSTED` | The archive is signed by a key that is not a trusted publisher. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_INVALID` | The signature does not verify against the archive. | [Install a pack](../data-ingest/packs.md) |
| `PACK_UPLOAD_TOO_LARGE` | The archive exceeds 256 MiB. | [Install a pack](../data-ingest/packs.md) |
| `PACK_ZIP_INVALID`, `PACK_MANIFEST_MISSING`, `PACK_MANIFEST_INVALID` | The archive is not a valid pack. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INPUT_KIND_UNSUPPORTED` | The archive declares an `hec` input, which no Node or Indexer receives. | [Install a pack](../data-ingest/packs.md) |
| `INDEXER_INPUT_BIND_FAILED` | An Indexer cannot bind a pack listener's port; the pack's **Health** tab shows the listener as **Failing**. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_URL_HTTPS_REQUIRED` | The pack URL does not use HTTPS. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PARAMETERS_REQUIRED` | A parameter without a default has no value. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INSTALL_RECOVERY_REQUIRED` | A previous install was interrupted. | [Install a pack](../data-ingest/packs.md) |
| `PACK_MANAGED_ASSET` | You edited content a pack manages. | [Install a pack](../data-ingest/packs.md) |
| `PIPELINE_DEFINITION_INVALID` | A processor or routing rule is invalid. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_DEFINITION_TOO_LARGE` | The definition exceeds 256 KiB. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_EVALUATION_REQUIRED` | The candidate has not been simulated. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_EVALUATION_NEW_FAILURES` | The simulation found records that newly fail. A rollout is blocked until the newest simulation reports zero new failures. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_EVALUATION_STALE` | The active version changed after the simulation. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_ROLLOUT_PREVIEW_STALE`, `PIPELINE_ROLLOUT_TARGET_CHANGED` | Indexer targets changed after the preview. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_VERSION_ALREADY_ACTIVE` | The version is already active. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_SCHEMA_VERSION_NOT_ACTIVE` | The bound schema version is not active. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_PACK_OWNED` | The pipeline belongs to an installed pack. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_ACTIVATED` | A draft that was rolled out cannot be deleted. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_REPLAY_BATCH_INVALID` | No record, a duplicate, or more than 25 dead letters are selected. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_REPLAY_QUARANTINE_INDEX_REQUIRED` | Quarantine replay has no Quarantine Index. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `PIPELINE_REPLAY_DESTINATION_IS_DEAD_LETTER` | The replay destination is the dead-letter Index. | [Build ingest pipelines](../data-ingest/pipelines.md) |
| `ATLAS_SOURCE_NAME_CONFLICT` | A source with this name exists. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_STATE_CONFLICT` | Only a tested or paused source can be activated. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_DESTINATION_REQUIRED` | No active destination Index is bound. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_RUNTIME_UNAVAILABLE` | No eligible collector Node is assigned. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_CONNECTION_EVIDENCE_REQUIRED` | No passing connection test for this version. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_SAMPLE_EVIDENCE_REQUIRED` | No passing sample for this version. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_INPUT_COLLISION` | An input with this identity already runs on the Node. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_PREVIEW_STALE`, `ATLAS_SOURCE_LIFECYCLE_PREVIEW_STALE` | The source changed after the preview. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_PIPELINE_DESTINATION_MISMATCH` | The pipeline version writes to a different Index. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_SAMPLE_TOO_LARGE` | The sample exceeds the evaluation bound. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_REASSIGNMENT_IN_PROGRESS` | A move is already pending. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_VERSION_CONFLICT` | Someone changed the source meanwhile. | [Configure sources](../data-ingest/sources.md) |

## Data Management

| Code | Meaning | Page |
| --- | --- | --- |
| `COST_BUDGET_NAME_TAKEN` | A budget with this name exists. | [Track cost and capacity](../data-management/cost-and-capacity.md) |
| `COST_BUDGET_CHANGED` | Someone changed the budget after you opened it. | [Track cost and capacity](../data-management/cost-and-capacity.md) |
| `PACK_MANAGED_ASSET` | A pack manages the Data View. | [Manage Data Views](../data-management/data-views.md) |
| `INDEXER_ENROLLMENT_IN_PROGRESS` | Another enrollment with this token is running. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_ENROLLMENT_FAILED` | The runtime could not complete enrollment. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_REVOKED` | The Indexer's identity is revoked. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_IDENTITY_RECOVERY_REQUIRED` | The identity expired or must be recovered. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_RENEWAL_IN_PROGRESS` | A certificate renewal is already running. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_PLACEMENT_POLICY_CHANGED` | Placement changed during the operation. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_STORAGE_KEY_CUSTODY_UNAVAILABLE` | The key custody service did not answer. | [Manage Indexers](../data-management/indexers.md) |
| `INDEX_LEGAL_HOLD_ACTIVE` | The Index has an active legal hold. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_READ_ONLY` | A write targeted a read-only Index. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_READ_ONLY_REFUSED` | You tried to make `main` or a system Index read-only. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_RETENTION_PREVIEW_REQUIRED`, `INDEX_RETENTION_PREVIEW_STALE` | Retention changed without a current preview. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_MUTATION_PENDING` | A redaction, deletion or hold change is still running. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_MUTATION_SCOPE_CHANGED` | The Indexers holding the Index changed. | [Manage Indexes](../data-management/indexes.md) |
| `WRONG_SHAPE` | The values do not match the domain's schema. | [Change Atlas Settings](../data-management/settings.md) |
| `INTERVAL_BOUNDS` | In **Sources and collectors**, the shortest pull interval exceeds the longest, or the default lies outside them. | [Change Atlas Settings](../data-management/settings.md) |
| `ATLAS_FEATURE_DISABLED` | A page or API call belongs to a feature switched off in **Feature switches**. | [Change Atlas Settings](../data-management/settings.md) |

## Next steps

- [Permissions](permissions.md)
- [Error messages and codes](/docs/platform/reference/error-codes.md)
- [StrikeQL error codes](/docs/strikeql/reference/error-codes.md)
- [Before you begin](../get-started/before-you-begin.md)
