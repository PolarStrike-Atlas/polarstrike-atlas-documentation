---
description: "Look up the error codes Atlas returns, what each one means, and the page that explains how to fix it."
tags: [Atlas, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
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
| `LIST_SORT_INVALID`, `LIST_ORDER_INVALID` | 400 | A paged list was asked for a sort it does not offer, or an order other than `asc` or `desc`. Lists that answer them include Detection Rules, failed events, background jobs and readiness. |
| `LIST_CURSOR_INVALID` | 400 | The page cursor is malformed, or was issued for another sort or order. Start again from the first page. The shared **Approvals** inbox, where Vela proposals are decided, answers this code for a malformed cursor. |
| `LIST_DIRECTION_INVALID` | 400 | The paging direction is neither `forward` nor `backward`. |
| `LIST_LIMIT_INVALID` | 400 | The rows per page are outside what the list allows, for example 1 to 500 on an Indexer's maintenance, ingest admission and identity rotation history, and on the steps of a SOAR run and their history. |

Several codes on this page arrive inside a generic answer: the code is `CONFLICT` (HTTP 409) or `VALIDATION_001` (HTTP 400), and the specific code starts the message, for example **COST_BUDGET_CHANGED: the budget was changed by someone else; reload it and apply your change again**.

The panel layout, the authentication codes and the remaining generic codes are described in [Error messages and codes](/docs/platform/reference/error-codes.md). StrikeQL parse and execution codes (`SQL1023`, `SQL5004` and the others) are listed in [StrikeQL error codes](/docs/strikeql/reference/error-codes.md).

## Analytics

| Code | Meaning | Page |
| --- | --- | --- |
| `PACK_MANAGED_ASSET` | A pack manages the dashboard, for example **This dashboard is managed by the Windows pack 1.9.1. Only installing, upgrading, rolling back or removing that pack changes it. Duplicate it to customize a copy you own.** | [Use dashboards](../analytics/dashboards.md) |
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
| `SQL5002` | The search needs more memory that cannot move to disk than the Indexer's whole query memory budget, or it passed a fixed working-set bound such as the column count. A busy Indexer queues a search instead of refusing it. | [Search events in Discover](../analytics/discover.md) |
| `SQL5004` | The search exceeded the query deadline. Searches have no row-scan ceiling; the deadline bounds them. | [Search events in Discover](../analytics/discover.md) |
| `INDEXER_QUERY_001` | An Indexer refused the query. The message names the diagnostic. | [Search events in Discover](../analytics/discover.md) |
| `QUERY_HISTORY_LIMIT_INVALID` (400) | The history page size is outside 1 to 500. | [Review your query history](../analytics/query-history.md) |
| `QUERY_HISTORY_SEARCH_INVALID` (400) | The history search text is longer than 200 characters or contains control characters. | [Review your query history](../analytics/query-history.md) |
| `QUERY_HISTORY_PURPOSE_INVALID` (400) | A purpose filter is not one of `discover`, `dashboard`, `detection_rule`, `saved_search` or `investigation`. | [Review your query history](../analytics/query-history.md) |
| `LIST_DIRECTION_INVALID` (400) | The history page direction is neither `forward` nor `backward`. Query history also answers `LIST_ORDER_INVALID` and `LIST_CURSOR_INVALID`. | [Review your query history](../analytics/query-history.md) |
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
| `REPORT_EXECUTION_IDENTITY_REQUIRED` | Nobody has approved the report. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_INACTIVE` | The owner's account is disabled, deleted or must change its password. The report paused. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_ACCESS_REVOKED` | The owner no longer has Discover access in this realm. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_SERVICE_ACCOUNT_UNAVAILABLE` | The service account is disabled, expired or lost Discover access. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_REQUIRED` | Another person owns the report. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_PAUSE_REQUIRED` | The identity changes only while the report is paused. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RUN_IN_PROGRESS` | The report is rendering or delivering. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RETIRED` | The report is retired. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_NOTHING_TO_RETRY` | Every recipient accepted the artifact, or the run had no recipients. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_PREVIEW_NOT_DELIVERED` | Previews are never delivered. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RUN_PREDATES_RECEIPTS` | The run predates artifact digests and delivery receipts. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_ARTIFACT_WITHDRAWN` | The artifact was withdrawn and its bytes removed. | [Generate and schedule reports](../analytics/scheduled-reports.md) |

## Security Operations

| Code | Meaning | Page |
| --- | --- | --- |
| `CASE_ATTACHMENT_TOO_LARGE` (413) | The file exceeds 64 MiB. | [Collect and review case evidence](../security/case-evidence.md) |
| `INCIDENT_SETTINGS_MOVED` | A client called the retired settings endpoint. Change the **Incidents** policy in Atlas Settings. | [Change Atlas Settings](../data-management/settings.md) |
| `DETECTION_RULE_REVIEW_SEPARATION` | The realm requires an independent reviewer and you authored or submitted the version. | [Review and deploy a Detection Rule version](../security/detection-rule-details.md) |
| `INDEXER_QUERY_001` | The Indexer refused or failed the query during a run or test. | [Create a Detection Rule](../security/detection-rules.md) |
| `EXCHANGE_RECEIVER_UNAVAILABLE` (503) | Forecast did not answer a question asked from a case. Select **Send again** later. | [Manage cases](../security/cases.md) |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID`, `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The value or question is empty, malformed or too long. Correct it and ask again. | [Manage cases](../security/cases.md) |
| `VELA_PROPOSAL_NOT_PENDING` (409) | The proposal was decided or has expired. Reload the list. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSAL_INVALID` (409) | The stored proposal does not match its contract, or it was staged against an incident before incidents were folded into cases. Reject it and ask Vela to propose the change on the case. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `CASE_CHANGED` (409) | Vela staged a proposal against an older case revision. It must restate the proposal from the current case. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `CASE_NOT_EDITABLE` (409) | An archived or merged case keeps its history and cannot change. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSAL_ID_IN_USE` (409) | The proposal id was already used. Vela must choose a new one. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSALS_DISABLED` | The **AI assistance** policy does not allow proposals. | [Change Atlas Settings](../data-management/settings.md) |
| `VELA_TOOL_DISABLED` | The **AI assistance** policy disables that tool. | [Change Atlas Settings](../data-management/settings.md) |
| `RISK_SETTINGS_OUT_OF_RANGE` (400) | A risk scoring value is outside its bounds. The message names the first one, for example the notable threshold or the decay days. | [Tune risk scoring](../security/risk-scoring.md) |
| `RISK_SETTINGS_CHANGED` (409) | Risk scoring changed after you loaded it. Reload it and apply your changes again. | [Tune risk scoring](../security/risk-scoring.md) |
| `RISK_CONTRIBUTION_INVALID` (400) | A manual contribution has an empty or too long value or reason, zero points or points out of range, an unknown severity, an expiry that is not in the future or too far away, or an entity of another type. | [Add a manual risk contribution](../security/add-risk-contribution.md) |
| `RISK_CANONICAL_ENTITY_NOT_FOUND` (404) | No entity in this realm has that identity. | [Add a manual risk contribution](../security/add-risk-contribution.md) |
| `RISK_CONTRIBUTION_NOT_MANUAL` (409) | Only a manual contribution can be withdrawn. Close the alert or tune its Detection Rule instead. | [Triage entity risk](../security/risk.md) |
| `RISK_NOTABLE_CLOSED` (409) | A closed notable cannot be acknowledged. | [Triage entity risk](../security/risk.md) |
| `RISK_QUERY_INVALID` (400) | A risk list filter is invalid: an unknown entity type or notable status, or search text that is too long. | [Triage entity risk](../security/risk.md) |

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

### Sources and HTTP push endpoints

| Code | Meaning | Page |
| --- | --- | --- |
| `COLLECTOR_NAME_TAKEN` (409) | Another HTTP push endpoint has this name. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_FIELDS_REQUIRED` (400) | Name or destination Index is missing. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_NOT_FOUND` (404) | The HTTP push endpoint does not exist in this realm. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_TOKEN_INVALID` (401) | The token is wrong, or the endpoint was deleted. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_NO_RECORDS` (400) | The body contained no records. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_BODY_INVALID` (400) | The body is neither JSON nor UTF-8 text. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_GZIP_INVALID` (400) | A compressed batch is not valid gzip. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_ENCODING_UNSUPPORTED` (415) | The `Content-Encoding` is neither `identity` nor `gzip`, or it names more than one encoding. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_RECORD_INVALID` (400) | A record has an ambiguous shape that would overwrite a value. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_BODY_TOO_LARGE` (413) | More than 10,000 records or more than 25 MiB, before or after decompression. Nothing was accepted. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_DECODER_BUSY` (503) | Four compressed batches are already being decoded. Send the batch again. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_HTTP_PUSH_RECEIVER_UNAVAILABLE` (409) | The receiver's destination is no longer assigned. | [Configure sources](../data-ingest/sources.md) |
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

### Failed events and parsing

| Code | Meaning | Page |
| --- | --- | --- |
| `PIPELINE_REPLAY_BATCH_INVALID` (400) | No record, a duplicate, or more than 25 failed events are selected. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_QUARANTINE_INDEX_REQUIRED` | Quarantine replay has no Quarantine Index. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_DESTINATION_IS_DEAD_LETTER` (422) | The replay destination is the dead-letter Index. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_PREVIEW_STALE` (409) | The failed events or the pipeline changed after the replay preview. Preview again. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_SCOPE_STALE` (409) | The record or its replay plan changed after the review. Review the replay again. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_EVIDENCE_UNAVAILABLE` (422) | The original record was not preserved, or its digest is missing, so it cannot be replayed. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_RETAINING_INDEXER_UNAVAILABLE` (503) | No Indexer that retains the record and holds the destination answers. Retry when it is online. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_NOT_CANCELLABLE` (409) | The parser rollout can no longer be cancelled. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_SUPERSEDED` (409) | A newer rollout replaced this one. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_PREVIEW_STALE`, `PIPELINE_ROLLOUT_TARGET_CHANGED` | Indexer targets changed after the rollout preview. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_REQUIRED` | The candidate has not been simulated. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_NEW_FAILURES` | The simulation found records that newly fail. A rollout is blocked until the newest simulation reports zero new failures. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_STALE` | The active version changed after the simulation. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_DEFINITION_INVALID` | A processor or routing rule in a parsing draft is invalid. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PIPELINE_DEFINITION_TOO_LARGE` | The parsing definition exceeds 256 KiB. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PIPELINE_VERSION_ALREADY_ACTIVE` | The version is already active. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_SCHEMA_VERSION_NOT_ACTIVE` | The bound event schema version is not active. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_PACK_OWNED` (409) | The pipeline belongs to an installed pack. Change it through the pack. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PIPELINE_ACTIVATED` (409) | A pipeline version that was rolled out cannot be deleted. | [Fix failed events](../data-ingest/fix-failed-events.md) |

### Packs

| Code | Meaning | Page |
| --- | --- | --- |
| `PACK_ALREADY_INSTALLED` | The same version is already installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DOWNGRADE` | The archive is older than the installed version. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DEPENDENCY_MISSING` | A required pack is not installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_REQUIRED` | The realm requires signatures and the archive is unsigned. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PUBLISHER_UNTRUSTED` | The archive is signed by a key that is not a trusted publisher. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_INVALID` | The signature does not verify against the archive. | [Install a pack](../data-ingest/packs.md) |
| `PACK_UPLOAD_TOO_LARGE` | The archive exceeds 256 MiB. | [Install a pack](../data-ingest/packs.md) |
| `PACK_ZIP_INVALID`, `PACK_MANIFEST_MISSING`, `PACK_MANIFEST_INVALID` | The archive is not a valid pack. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INPUT_KIND_UNSUPPORTED` | The archive declares an `hec` input, which no Node or Indexer receives. | [Install a pack](../data-ingest/packs.md) |
| `PACK_URL_HTTPS_REQUIRED` | The pack URL does not use HTTPS. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PARAMETERS_REQUIRED` | A parameter without a default has no value. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INSTALL_RECOVERY_REQUIRED` | A previous install was interrupted. | [Install a pack](../data-ingest/packs.md) |
| `PACK_MANAGED_ASSET` | You edited content a pack manages. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DRAFT_CHANGED` (409) | The pack draft was saved elsewhere since it was opened. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_DRAFT_OPEN` (409) | Another draft already continues this installed pack. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_DRAFT_VERSIONS_FULL` (409) | The draft's version ledger holds 500 versions. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REALM_AUTHORED_SIGNED` (400) | A pack authored in the pack builder (publisher `custom`) carries a signature. Such packs are never signed. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_AUTHORING_REALM_MISMATCH` (409) | **This pack was authored in another realm. Build it in this realm's pack builder to install it here.** | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REALM_AUTHORED_DISALLOWED` (403) | **This realm's pack policy does not allow packs authored in the pack builder.** | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_BUILDER_SOURCE_UNEXPECTED` (400) | Only a realm-authored pack (publisher `custom`) carries `builder/source.json`. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_BUILDER_SOURCE_INVALID` (400) | The archive's `builder/source.json` is unreadable, larger than 4 MiB, not strict JSON, or does not match the builder source schema. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_ARCHIVE_NOT_RETAINED` (409) | The installed pack was installed before Atlas retained pack archives, so its archive cannot be downloaded or reopened in the pack builder. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REQUIRED_BY_DEPENDENTS` | Another installed pack depends on this one. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_DEFAULT_REQUIRED` (409) | Atlas Essentials is the default pack and cannot be uninstalled. Configure or upgrade it instead. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_CONFLICT_UNRESOLVED` | The plan contains a **Conflict**. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_PLAN_CHANGED` | The installation changed after the preview. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLBACK_REASON_REQUIRED` | A rollback has no reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_ACTIVE` | A rollout is already active. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_GATE_NOT_MET` | The promotion gate is not met. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_REASON_REQUIRED` | A forced promotion or halt has no reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_CURRENT` | The chosen revision is already current. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_NOT_RETAINED` | The revision's archive is no longer retained. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_RULE_EXECUTION_ACCOUNT_REQUIRED` | Enabling the pack's Detection Rules needs an execution account. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `INDEXER_INPUT_BIND_FAILED` | An Indexer cannot bind a pack listener's port; the pack's **Health** tab shows the listener as **Failing**. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |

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
| `INTERVAL_BOUNDS` | In **Sources and collectors**, the shortest pull interval exceeds the longest. | [Change Atlas Settings](../data-management/settings.md) |
| `DEFAULT_OUTSIDE_BOUNDS` | In **Sources and collectors**, the default pull interval lies outside the shortest and longest. | [Change Atlas Settings](../data-management/settings.md) |
| `ATLAS_FEATURE_DISABLED` | A page or API call belongs to a feature switched off in **Feature switches**. | [Change Atlas Settings](../data-management/settings.md) |

## Next steps

- [Permissions](permissions.md)
- [Error messages and codes](/docs/platform/reference/error-codes.md)
- [StrikeQL error codes](/docs/strikeql/reference/error-codes.md)
- [Before you begin](../get-started/before-you-begin.md)
