---
description: "Look up an Atlas error code you copied with Copy error details: what it means in plain words and the page that explains the fix."
tags: [Atlas, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Error codes

When Atlas refuses an action, the Console explains what failed, why it probably happened and what to do. It never shows a code on screen. **Copy error details** puts the explanation and a short reference on your clipboard, for example `PACK_MANAGED_ASSET` followed by the response status and a request id. Look the code up on this page, and quote the whole reference when you ask for help.

| You want to | Read |
| --- | --- |
| Understand a code every page can return | [Codes any page can return](#codes-any-page-can-return) |
| Look up a code from dashboards, Discover, saved searches or reports | [Analytics](#analytics) |
| Look up a code from alerts, Detection Rules, cases or risk | [Security Operations](#security-operations) |
| Look up a code from threat intelligence, intelligence requests or SOAR | [Intelligence and Response](#intelligence-and-response) |
| Look up a code from sources, failed events or packs | [Data Ingest](#data-ingest) |
| Look up a code from Indexes, Data Views, Indexers, cost or Atlas Settings | [Data Management](#data-management) |

## Codes any page can return

Most refusals use a few shared codes. The sentence the Console shows tells you the cause, so read it in full.

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` | A value is outside what Atlas accepts, for example more than 500 alerts in one bulk action, or fewer than 1 or more than 100 records added as evidence. The message names the value and the limit. | Correct the value and try again. |
| `CONFLICT` | The record changed after you opened it, or its state does not allow the action, for example acknowledging an alert that is no longer open. | Reload the page, check the record, then repeat the action. |
| `NOT_FOUND` | The record does not exist in this realm, or you may not know that it exists. | Check the realm you are working in. |
| `FORBIDDEN` | Your roles do not hold the permission. | Ask an administrator for the permission named on the [Permissions](permissions.md) page. |
| `LIST_SORT_INVALID`, `LIST_ORDER_INVALID` | A list was asked for a sort it does not offer. | Reload the list; pick a column the list can sort by. |
| `LIST_CURSOR_INVALID` | The link to a later page of a list is no longer valid, for example after the sort changed. | Go back to the first page. |
| `LIST_DIRECTION_INVALID` | A list was asked to page in a direction it does not know. | Reload the list. |
| `LIST_LIMIT_INVALID` | The rows per page are more than the list allows, for example more than 500 on an Indexer's history tables or a SOAR run's steps. | Pick a smaller page size. |

Several codes on this page arrive inside one of these shared codes: the reference starts with `CONFLICT` or `VALIDATION_001`, and the specific code starts the message, for example **COST_BUDGET_CHANGED: the budget was changed by someone else; reload it and apply your change again**.

Sign-in codes and the remaining shared codes are in [Error messages and codes](/docs/platform/reference/error-codes.md). StrikeQL codes such as `SQL1023` are in [StrikeQL error codes](/docs/strikeql/reference/error-codes.md).

## Analytics

| Code | What it means | Read |
| --- | --- | --- |
| `PACK_MANAGED_ASSET` | A pack manages the dashboard. Only installing, upgrading, rolling back or removing that pack changes it. Duplicate it to change a copy you own. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_VIEW_ONLY` | The dashboard is shared with you for viewing only. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_OWNER_REQUIRED` | Only the owner can share or delete the dashboard. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_REFERENCED_BY_REPORTS` | A report schedule renders this dashboard, so it cannot be deleted. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_NOT_REALM_VISIBLE` | A realm default must be visible to the whole realm. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_DEFAULT_RESTRICTED` | Only the owner or a realm administrator can set the realm default. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_ALREADY_DEFAULT` | The dashboard already is the realm default. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_NO_EARLIER_VERSION` | The dashboard has only one version, so there is nothing to go back to. | [Use dashboards](../analytics/dashboards.md) |
| `DASHBOARD_BUILTIN_READ_ONLY` | An older built-in dashboard stays read-only until the Atlas Essentials pack manages it. | [Use dashboards](../analytics/dashboards.md) |
| `DISCOVER_READ_NOT_GRANTED` | Your roles do not grant `discover:read`. | [Search events in Discover](../analytics/discover.md) |
| `DISCOVER_READ_DENIED` | One of your roles explicitly denies `discover:read`. | [Search events in Discover](../analytics/discover.md) |
| `DISCOVER_ACCOUNT_INACTIVE` | Your account is disabled or must change its password first. | [Search events in Discover](../analytics/discover.md) |
| `SQL1023` | The query is longer than 4,096 bytes. | [Search events in Discover](../analytics/discover.md) |
| `SQL2006`, `SQL4006` | The search names an Index that does not exist or that you may not read. | [Search events in Discover](../analytics/discover.md) |
| `SQL5002` | The search needs more memory than the Indexer can give one search, or more columns than a search may hold. A busy Indexer queues a search instead of refusing it. | [Search events in Discover](../analytics/discover.md) |
| `SQL5004` | A background job ran past the job time its Indexer Policy allows. A search on a page has no time limit. | [Search events in Discover](../analytics/discover.md) |
| `INDEXER_QUERY_001` | An Indexer refused the search. The message names the reason. | [Search events in Discover](../analytics/discover.md) |
| `QUERY_HISTORY_LIMIT_INVALID` | The history page size is outside 1 to 500. | [Review your query history](../analytics/query-history.md) |
| `QUERY_HISTORY_SEARCH_INVALID` | The history search text is longer than 200 characters or contains control characters. | [Review your query history](../analytics/query-history.md) |
| `QUERY_HISTORY_PURPOSE_INVALID` | The purpose filter names a purpose the history does not know. | [Review your query history](../analytics/query-history.md) |
| `EXPORT_WAITING_USER_LIMIT` | You already have an export running. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_WAITING_REALM_LIMIT`, `EXPORT_WAITING_CAPACITY` | Two exports already run in the realm, or interactive searches are using the capacity. The export waits. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_WAITING_INDEXER_CAPACITY`, `EXPORT_WAITING_INDEXER_UNAVAILABLE` | An Indexer that holds the data is busy or unavailable. The export waits. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_NOT_READY` | The export is still running. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_EXPIRED` | The file passed its 24 hours and was deleted. | [Export search results](../analytics/export-search-results.md) |
| `EXPORT_NOT_PRODUCED` | The export failed or was cancelled before it wrote a file. | [Export search results](../analytics/export-search-results.md) |
| `SAVED_SEARCH_EDIT_DENIED` | You can read the search but may not change it. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_OWNER_REQUIRED` | Only the owner may change sharing or delete the search. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_PARAMETERS_INVALID` | A stored parameter value no longer matches the parameter's type. | [Save and run searches](../analytics/saved-searches.md) |
| `SAVED_SEARCH_SCHEDULE_OWNER_UNAUTHORIZED` | The schedule owner lost their account, realm access, permission or share. The schedule paused. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `SAVED_SEARCH_SCHEDULE_CHANGED` | The schedule was switched off, changed or removed after the run was queued. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `SAVED_SEARCH_SCHEDULE_UNSUPPORTED` | No product in this deployment runs schedules for this kind of search. | [Schedule a saved search](../analytics/schedule-a-saved-search.md) |
| `REPORT_EXECUTION_IDENTITY_REQUIRED` | Nobody has approved the report yet. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_INACTIVE` | The owner's account is disabled, deleted or must change its password. The report paused. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_OWNER_ACCESS_REVOKED` | The owner can no longer search in this realm. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_SERVICE_ACCOUNT_UNAVAILABLE` | The service account is disabled, expired or can no longer search. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_PAUSE_REQUIRED` | Who the report runs as changes only while the report is paused. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RUN_IN_PROGRESS` | The report is rendering or delivering right now. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RETIRED` | The report is retired. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_NOTHING_TO_RETRY` | Every recipient received the report, or the run had no recipients. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_PREVIEW_NOT_DELIVERED` | A preview is never delivered. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_RUN_PREDATES_RECEIPTS` | The run is older than delivery receipts, so there is nothing to show or resend. | [Generate and schedule reports](../analytics/scheduled-reports.md) |
| `REPORT_ARTIFACT_WITHDRAWN` | The rendered report was withdrawn and its file removed. | [Generate and schedule reports](../analytics/scheduled-reports.md) |

## Security Operations

| Code | What it means | Read |
| --- | --- | --- |
| `CASE_ATTACHMENT_TOO_LARGE` | The file is larger than 64 MiB. | [Collect and review case evidence](../security/case-evidence.md) |
| `DETECTION_RULE_REVIEW_SEPARATION` | The realm requires an independent reviewer, and you wrote or submitted this version. | [Review and deploy a Detection Rule version](../security/detection-rule-details.md) |
| `INDEXER_QUERY_001` | An Indexer refused or failed the query while a rule ran or was tested. | [Create a Detection Rule](../security/detection-rules.md) |
| `EXCHANGE_RECEIVER_UNAVAILABLE` | Forecast did not answer a question asked from a case. Select **Send again** later. | [Manage cases](../security/cases.md) |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID`, `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The value or the question is empty, malformed or too long. Correct it and ask again. | [Manage cases](../security/cases.md) |
| `VELA_PROPOSAL_NOT_PENDING` | The proposal was already decided or has expired. Reload the list. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSAL_INVALID` | The stored proposal no longer matches what Atlas accepts. Reject it and ask Vela to propose the change again on the case. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `CASE_CHANGED` | Vela proposed against an older state of the case. Ask it to propose again from the current case. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `CASE_NOT_EDITABLE` | An archived or merged case keeps its history and cannot change. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSAL_ID_IN_USE` | The proposal reuses a reference that was already used. Ask Vela to propose again. | [Approve or reject a Vela proposal](/docs/vela/atlas/decide-a-proposal.md) |
| `VELA_PROPOSALS_DISABLED` | The **AI assistance** policy does not allow proposals. | [Change Atlas Settings](../data-management/settings.md) |
| `VELA_TOOL_DISABLED` | The **AI assistance** policy switches that tool off. | [Change Atlas Settings](../data-management/settings.md) |
| `RISK_SETTINGS_OUT_OF_RANGE` | A risk scoring value is outside its bounds. The message names the first one, for example the notable threshold or the decay days. | [Tune risk scoring](../security/risk-scoring.md) |
| `RISK_SETTINGS_CHANGED` | Risk scoring changed after you opened it. Reload it and apply your changes again. | [Tune risk scoring](../security/risk-scoring.md) |
| `RISK_CONTRIBUTION_INVALID` | A manual contribution has an empty or too long value or reason, points out of range, an unknown severity, an expiry that is not in the future or too far away, or an entity of another type. | [Add a manual risk contribution](../security/add-risk-contribution.md) |
| `RISK_CANONICAL_ENTITY_NOT_FOUND` | No entity in this realm has that identity. | [Add a manual risk contribution](../security/add-risk-contribution.md) |
| `RISK_CONTRIBUTION_NOT_MANUAL` | Only a manual contribution can be withdrawn. Close the alert or tune its Detection Rule instead. | [Triage entity risk](../security/risk.md) |
| `RISK_NOTABLE_CLOSED` | A closed notable cannot be acknowledged. | [Triage entity risk](../security/risk.md) |
| `RISK_QUERY_INVALID` | A risk list filter is invalid: an unknown entity type or notable status, or search text that is too long. | [Triage entity risk](../security/risk.md) |

## Intelligence and Response

| Code | What it means | Read |
| --- | --- | --- |
| `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` | You have no clearance in Forecast. | [Ask Forecast about a value](../response/intelligence-requests.md) |
| `EXCHANGE_RECEIVER_UNAVAILABLE` | Forecast is not installed, licensed or running. | [Ask Forecast about a value](../response/intelligence-requests.md) |
| `EXCHANGE_REFUSED` | Forecast refused the request without a more specific reason. | [Ask Forecast about a value](../response/intelligence-requests.md) |
| `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The question is longer than 2,000 characters. | [Ask Forecast about a value](../response/intelligence-requests.md) |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID` | The value is empty or longer than 512 characters. | [Ask Forecast about a value](../response/intelligence-requests.md) |
| `THREAT_INTELLIGENCE_BUSY` | The source is being read, or too many documents arrived at once. Try again when the reading ends. | [Match logs against threat intelligence](../response/threat-intelligence.md) |
| `THREAT_INTELLIGENCE_SIGNATURE_INVALID` | A delivery's signature, time or version does not match the source. | [Receive signed deliveries](../response/threat-intelligence.md#receive-signed-deliveries) |
| `ATLAS_FEATURE_DISABLED` | SOAR or **Intelligence requests** is switched off in **Feature switches**. | [Change Atlas Settings](../data-management/settings.md) |

## Data Ingest

### Sources and HTTP collectors

| Code | What it means | Read |
| --- | --- | --- |
| `COLLECTOR_NAME_TAKEN` | Another HTTP collector already has this name. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_FIELDS_REQUIRED` | The name or the destination Index is missing. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_NOT_FOUND` | The HTTP collector does not exist in this realm. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_TOKEN_INVALID` | The sender's token is wrong, or the HTTP collector was deleted. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_NO_RECORDS` | The batch the sender posted contained no records. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_BODY_INVALID` | The batch is neither JSON nor UTF-8 text. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_GZIP_INVALID` | A compressed batch is not valid gzip. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_ENCODING_UNSUPPORTED` | The batch uses a compression other than gzip, or names more than one. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_RECORD_INVALID` | A record has a shape where one value would overwrite another. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_BODY_TOO_LARGE` | The batch has more than 10,000 records or is larger than 25 MiB, before or after decompression. Nothing was accepted. | [Configure sources](../data-ingest/sources.md) |
| `COLLECTOR_DECODER_BUSY` | Four compressed batches are already being decoded. The sender should send the batch again. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_HTTP_PUSH_RECEIVER_UNAVAILABLE` | The source's HTTP push destination is no longer assigned. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_NAME_CONFLICT` | A source with this name already exists. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_STATE_CONFLICT` | Only a tested or paused source can be activated. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_DESTINATION_REQUIRED` | No active destination Index is set. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_RUNTIME_UNAVAILABLE` | No collector Node that can run the source is assigned. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_CONNECTION_EVIDENCE_REQUIRED` | This version has no passing connection test. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_SAMPLE_EVIDENCE_REQUIRED` | This version has no passing sample evaluation. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_INPUT_COLLISION` | An input with the same identity already runs on that Node. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_ACTIVATION_PREVIEW_STALE`, `ATLAS_SOURCE_LIFECYCLE_PREVIEW_STALE` | The source changed after you reviewed the change. Review it again. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_PIPELINE_DESTINATION_MISMATCH` | The parser version writes to a different Index than the source. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_SAMPLE_TOO_LARGE` | The sample is larger than a sample evaluation accepts. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_REASSIGNMENT_IN_PROGRESS` | A move to another collector is already in progress. | [Configure sources](../data-ingest/sources.md) |
| `ATLAS_SOURCE_VERSION_CONFLICT` | Someone changed the source while you worked on it. Reload it. | [Configure sources](../data-ingest/sources.md) |

### Failed events and parsing

| Code | What it means | Read |
| --- | --- | --- |
| `PIPELINE_REPLAY_BATCH_INVALID` | No failed event, the same failed event twice, or more than 25 failed events are selected. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_QUARANTINE_INDEX_REQUIRED` | A replay to quarantine has no quarantine Index set. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_DESTINATION_IS_DEAD_LETTER` | The replay would write back into the Index that holds failed events. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_PREVIEW_STALE` | The failed events or the parser changed after the preview. Preview again. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_SCOPE_STALE` | The failed event or its replay plan changed after your review. Review the replay again. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_EVIDENCE_UNAVAILABLE` | The original record was not kept, so it cannot be replayed. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_REPLAY_RETAINING_INDEXER_UNAVAILABLE` | No Indexer that keeps the record and holds the destination answers. Try again when it is online. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_NOT_CANCELLABLE` | The parser rollout can no longer be cancelled. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_SUPERSEDED` | A newer parser rollout replaced this one. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_ROLLOUT_PREVIEW_STALE`, `PIPELINE_ROLLOUT_TARGET_CHANGED` | The Indexers the rollout reaches changed after the preview. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_REQUIRED` | The new parser version has not been tested against sample events yet. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_NEW_FAILURES` | The test found events that the new version fails to read. A rollout waits until the newest test finds none. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_EVALUATION_STALE` | The active parser version changed after the test. Test again. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_DEFINITION_INVALID` | A processor or routing rule in a parser draft is invalid. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PIPELINE_DEFINITION_TOO_LARGE` | The parser definition is larger than 256 KiB. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PIPELINE_VERSION_ALREADY_ACTIVE` | That parser version is already active. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_SCHEMA_VERSION_NOT_ACTIVE` | The event schema version the parser uses is not active. | [Fix failed events](../data-ingest/fix-failed-events.md) |
| `PIPELINE_PACK_OWNED` | The parser belongs to an installed pack. Change it through the pack. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PIPELINE_ACTIVATED` | A parser version that was rolled out cannot be deleted. | [Fix failed events](../data-ingest/fix-failed-events.md) |

### Packs

| Code | What it means | Read |
| --- | --- | --- |
| `PACK_ALREADY_INSTALLED` | The same version is already installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DOWNGRADE` | The archive is older than the installed version. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DEPENDENCY_MISSING` | A pack this one needs is not installed. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_REQUIRED` | The realm accepts only signed packs, and the archive is unsigned. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PUBLISHER_UNTRUSTED` | The archive is signed by a publisher the realm does not trust. | [Install a pack](../data-ingest/packs.md) |
| `PACK_SIGNATURE_INVALID` | The signature does not match the archive. | [Install a pack](../data-ingest/packs.md) |
| `PACK_UPLOAD_TOO_LARGE` | The archive is larger than 256 MiB. | [Install a pack](../data-ingest/packs.md) |
| `PACK_ZIP_INVALID`, `PACK_MANIFEST_MISSING`, `PACK_MANIFEST_INVALID` | The file is not a valid pack archive. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INPUT_KIND_UNSUPPORTED` | The archive declares an input type that no Node or Indexer can receive. | [Install a pack](../data-ingest/packs.md) |
| `PACK_URL_HTTPS_REQUIRED` | The pack URL does not use HTTPS. | [Install a pack](../data-ingest/packs.md) |
| `PACK_PARAMETERS_REQUIRED` | A setting without a default value has no value. | [Install a pack](../data-ingest/packs.md) |
| `PACK_INSTALL_RECOVERY_REQUIRED` | An earlier install was interrupted and must be recovered first. | [Install a pack](../data-ingest/packs.md) |
| `PACK_MANAGED_ASSET` | You tried to change content a pack manages. | [Install a pack](../data-ingest/packs.md) |
| `PACK_DRAFT_CHANGED` | The pack draft was saved elsewhere after you opened it. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_DRAFT_OPEN` | Another draft already continues this installed pack. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_DRAFT_VERSIONS_FULL` | The draft already keeps 500 versions. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REALM_AUTHORED_SIGNED` | A pack built in the pack builder carries a signature. Such packs are never signed. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_AUTHORING_REALM_MISMATCH` | The pack was built in another realm. Build it in this realm's pack builder to install it here. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REALM_AUTHORED_DISALLOWED` | The realm's **Pack trust** setting does not allow packs built in the pack builder. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_BUILDER_SOURCE_UNEXPECTED` | The archive carries pack builder source, but it was not built in a pack builder. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_BUILDER_SOURCE_INVALID` | The pack builder source inside the archive is unreadable, too large or damaged. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_ARCHIVE_NOT_RETAINED` | The pack was installed before Atlas kept pack archives, so it cannot be downloaded or opened in the pack builder. | [Build a custom pack](../data-ingest/build-a-custom-pack.md) |
| `PACK_REQUIRED_BY_DEPENDENTS` | Another installed pack depends on this one. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_DEFAULT_REQUIRED` | Atlas Essentials is the default pack and cannot be uninstalled. Configure or upgrade it instead. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_CONFLICT_UNRESOLVED` | The plan still contains a **Conflict**. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_PLAN_CHANGED` | The installed pack changed after the preview. Preview again. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLBACK_REASON_REQUIRED` | A rollback needs a reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_ACTIVE` | A rollout of this pack is already running. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_GATE_NOT_MET` | The rollout has not met the condition for the next ring yet. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_ROLLOUT_REASON_REQUIRED` | Forcing or halting a rollout needs a reason. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_CURRENT` | The chosen revision is already the current one. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_REVISION_NOT_RETAINED` | The revision's archive is no longer kept. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `PACK_RULE_EXECUTION_ACCOUNT_REQUIRED` | Turning on the pack's Detection Rules needs an account to run them as. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |
| `INDEXER_INPUT_BIND_FAILED` | An Indexer cannot listen on a pack input's port. The pack's **Health** tab shows the input as failing. | [Upgrade, roll back or remove a pack](../data-ingest/pack-lifecycle.md) |

## Data Management

| Code | What it means | Read |
| --- | --- | --- |
| `COST_BUDGET_NAME_TAKEN` | A budget with this name already exists. | [Track cost and capacity](../data-management/cost-and-capacity.md) |
| `COST_BUDGET_CHANGED` | Someone changed the budget after you opened it. Reload it and apply your change again. | [Track cost and capacity](../data-management/cost-and-capacity.md) |
| `PACK_MANAGED_ASSET` | A pack manages the Data View. Duplicate it to change a copy you own. | [Manage Data Views](../data-management/data-views.md) |
| `INDEXER_ENROLLMENT_IN_PROGRESS` | Another enrollment with this token is running. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_ENROLLMENT_FAILED` | The Indexer could not finish enrolling. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_REVOKED` | The Indexer's identity is revoked. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_IDENTITY_RECOVERY_REQUIRED` | The Indexer's identity expired and must be recovered. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_RENEWAL_IN_PROGRESS` | A certificate renewal is already running. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_PLACEMENT_POLICY_CHANGED` | Where data is placed changed during the action. Try again. | [Manage Indexers](../data-management/indexers.md) |
| `INDEXER_STORAGE_KEY_CUSTODY_UNAVAILABLE` | The service that keeps storage keys did not answer. | [Manage Indexers](../data-management/indexers.md) |
| `INDEX_LEGAL_HOLD_ACTIVE` | The Index has an active legal hold. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_READ_ONLY` | Something tried to write to a read-only Index. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_READ_ONLY_REFUSED` | A system Index cannot be made read-only, and a retired Index (`main`, `security`, `alerts`) cannot be made writable. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_RETENTION_PREVIEW_REQUIRED`, `INDEX_RETENTION_PREVIEW_STALE` | Retention was changed without a current preview. Preview the change again. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_MUTATION_PENDING` | A redaction, deletion or hold change on the Index is still running. | [Manage Indexes](../data-management/indexes.md) |
| `INDEX_MUTATION_SCOPE_CHANGED` | The Indexers that hold the Index changed during the action. | [Manage Indexes](../data-management/indexes.md) |
| `WRONG_SHAPE` | A setting value does not match what the policy accepts. | [Change Atlas Settings](../data-management/settings.md) |
| `INTERVAL_BOUNDS` | In **Sources and collectors**, the shortest pull interval is longer than the longest. | [Change Atlas Settings](../data-management/settings.md) |
| `DEFAULT_OUTSIDE_BOUNDS` | In **Sources and collectors**, the default pull interval is outside the shortest and the longest. | [Change Atlas Settings](../data-management/settings.md) |
| `ATLAS_FEATURE_DISABLED` | The page or action belongs to a feature switched off in **Feature switches**. | [Change Atlas Settings](../data-management/settings.md) |

## Next steps

- [Permissions](permissions.md)
- [Error messages and codes](/docs/platform/reference/error-codes.md)
- [StrikeQL error codes](/docs/strikeql/reference/error-codes.md)
- [Before you begin](../get-started/before-you-begin.md)
