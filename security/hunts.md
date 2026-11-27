---
description: "Plan a hypothesis-driven hunt, retain its queries and evidence, conclude it with a finding and hand it to a case, an incident proposal or a detection draft."
tags: [Hunts, Threat hunting, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run a hunt

A hunt is a hypothesis-driven investigation. It records the hypothesis, the ATT&CK techniques it tests, its scope, the queries you ran, the records you pinned as evidence, notes and findings. A hunt moves from `planned` to `active` to `concluded`. A concluded hunt is frozen; later work continues in a follow-up hunt.

A hunt can also arrive as a hunt package from Forecast. See [Receive hunt packages from Forecast](#receive-hunt-packages-from-forecast).

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `hunts:read` to view hunts and `hunts:manage` to plan and work them. Assigning people needs `hunts:share`; concluding and proposing needs `hunts:conclude`. See [Permissions reference](../reference/permissions.md).
- The data you hunt in is searchable in an Index, for example the Windows pack (version 1.7.2) writing to the Index `windows`. See [Packs](../data-ingest/packs.md) and [Indexes](../data-management/indexes.md).
- You can run StrikeQL searches. See [Discover](../analytics/discover.md) and the [StrikeQL documentation](/docs/strikeql/README.md).

## Plan a hunt

1. Open **Security Operations**, then **Hunts**.
2. Select **Plan a hunt**.
3. Enter the **Title** (up to 200 characters) and the **Hypothesis** (up to 16,384 characters).
4. In **ATT&CK techniques**, enter up to 64 technique IDs separated by commas, in the form `T1558.003` or `T1110`.
5. Optional: describe the **Scope**, list **Indexes in scope** and **Assets in scope** one per line (up to 64 each), and set **Scope start** and **Scope end** as absolute timestamps with a timezone. Set both bounds or neither.
6. With `hunts:share`, choose the **Owner** and add collaborators (up to 64). Without it, you are the owner.
7. Select **Plan a hunt**.

The hunt opens in `planned`. Select **Start hunt** to make it `active`.

<figure><picture><source srcset="../.gitbook/assets/atlas-hunts-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-hunts.png" alt="The Hunts page listing hunts by status with the Received hunt packages section below"></picture><figcaption><p>Hunts and the hunt packages received from Forecast.</p></figcaption></figure>

{% hint style="info" %}
Assigning an owner or collaborators notifies them and does not grant access. Each person reads queries and evidence with their own permissions.
{% endhint %}

## Retain queries

A hunt keeps the exact query version or execution you link, with its time range and result count.

1. Run the hunt query in [Discover](../analytics/discover.md). The example below tests Kerberoasting (`T1558.003`) with fields the Windows pack defines.

{% code title="Kerberoasting hunt query on the Windows pack Index" %}
```strikeql
_index = "windows" AND winlog.channel = "Security" AND winlog.event_id = 4769
  AND winlog.event_data.TicketEncryptionType = "0x17" AND winlog.event_data.Status = "0x0"
  AND NOT service.name = "*$" AND NOT service.name = "krbtgt"
| stats dc(service.name) AS service_accounts, values(service.name) AS services by actor.user.name, src_endpoint.ip
| where service_accounts >= 3
```
{% endcode %}

2. Open [Query History](../analytics/query-history.md), find the completed execution and use the **Link to hunt** row action. A version from [Saved Searches](../analytics/saved-searches.md) can be linked the same way.
3. In **Link query to hunt**, choose the **Hunt**, enter the **Query title** (up to 200 characters) and an optional **Investigation note**.
4. Select **Link query**.

The **Queries** tab lists linked queries. See [`stats`](/docs/strikeql/reference/commands/stats.md) and [Detections and hunting](/docs/strikeql/guides/detections-and-hunting.md) in the StrikeQL documentation.

## Pin evidence

1. In Discover, select the returned records and choose **Pin to hunt**.
2. Choose the **Evidence type**: **One event**, **Selected query results** or **One field value** (then the **Field name**).
3. Enter the **Evidence title** and **Why this matters**.
4. Select **Pin to hunt**.

A pinned snapshot is limited to 8 MiB. The **Evidence** tab lists pins with their event time and state.

| Material state | Meaning |
| --- | --- |
| **Available** | Available with your current permissions. |
| **Check access on open** | Open it to read the captured records with your current permissions. |
| **Visible evidence** | Only the captured values your data permissions allow are shown. The original capture is preserved. |
| **Restricted** | Not shared with you, or your data permissions do not allow it. |
| **Unavailable** | The source, retained execution or a readable record could not be established. The link is preserved. |
| **Access changed** | The original execution no longer has its recorded access. Run the query again to capture new evidence. |
| **Removed** | Removed from the hunt. Its place in the history is retained. |
| **Version changed** | The saved version uses different query semantics. Review and save a new version before running it. |

## Record notes and findings

On an active hunt, select **Add note** for an investigation note, or **Record finding** for a finding with a **Title** and **Severity**. Both appear on the **Timeline** tab.

## Conclude a hunt

1. Select **Conclude hunt**.
2. Choose the **Finding**: **Hypothesis confirmed**, **Not found** or **Inconclusive**.
3. Enter **Conclusion and supporting evidence**.
4. Optional: choose the **Case handoff**:
   - **Create a case**: enter the **Case title**, **Case severity** and **Case priority**. The case contains the hypothesis, conclusion and hunt reference. Evidence is not copied.
   - **Link an existing case**: search and select the case.
5. Optional: set **Detection reference** to **Link an existing rule** and select the Detection Rule.
6. Select **Conclude hunt**.

{% hint style="warning" %}
A conclusion freezes the hunt and its evidence. Continue later work in a follow-up hunt.
{% endhint %}

## Propose an incident or a detection

After a hunt concludes with **Hypothesis confirmed**, it can feed incident review and detection engineering.

- **Propose incident**: on the **Evidence** tab, select **Propose incident**. Enter the **Incident title** (up to 400 characters), **Severity** and **Why this finding needs incident review**, then review up to 100 evidence pins under **Review supporting evidence** and select **Create incident proposal**. The proposal enters the incident review queue with the source `Hunt`. See [Review incident proposals](incident-candidates.md).
- **Propose detection**: open a linked execution on the **Queries** tab and select **Propose detection**. Enter the **Detection name**, **Severity** and **Why this finding needs a detection**, declare 1 to 64 telemetry requirements (**Index**, **Field** or **Event type**, with an optional **Maximum age in seconds (optional)** from 60 to 2,592,000 and **Minimum retention in days (optional)** from 1 to 3,650), then select **Create detection draft**. The draft is disabled until it is reviewed, approved and deployed. See [Detection Rules](detection-rules.md).

## Receive hunt packages from Forecast

When Forecast runs in the same deployment, it can deliver hunt packages built from its intelligence. **Received hunt packages** on the **Hunts** page lists each package with its outcome, proposed queries and receive time.

- An accepted package creates a `planned` hunt with no owner. Its owner reads **Unassigned: assign an owner to start this hunt**. A person with `hunts:share` selects **Assign collaborators** to set the owner.
- A package holds 1 to 20 queries. StrikeQL queries are compiled against the scope's Indexes when the package arrives. Select **Open in Discover** to run one, then link the execution to keep its results.
- Queries in other languages are kept as reference material only.
- When Forecast recalls the package, the hunt is archived and becomes read-only. The page shows **Archived** with the recall reason.

| Refusal code | Meaning |
| --- | --- |
| `HUNT_PACKAGE_QUERY_LANGUAGE_UNSUPPORTED` | The package contains no StrikeQL query. |
| `HUNT_PACKAGE_QUERIES_INVALID` | The package's query list is malformed. |
| `HUNT_PACKAGE_QUERY_INVALID` | A StrikeQL query did not compile against the scope. |
| `HUNT_PACKAGE_SCOPE_INVALID` | The scope cannot be resolved, for example an unknown Index. |
| `HUNT_PACKAGE_DEFINITION_INVALID` | The hypothesis, title or techniques fail validation. |
| `PACKAGE_DIGEST_MISMATCH` | The package content does not match its SHA-256. |

See [Working with other products](../working-with-other-products.md).

## Hunt states

| Status | Meaning |
| --- | --- |
| `planned` | Defined, not started. |
| `active` | In progress. Queries, pins, notes and findings can change. |
| `concluded` | Frozen with a finding: confirmed, not found or inconclusive. |
| **Archived** | Read-only because its package was recalled. |

## Permissions

| Action | Permission |
| --- | --- |
| View hunts and received packages | `hunts:read` |
| **Plan a hunt**, **Edit**, **Start hunt**, **Add note**, **Record finding**, **Link query**, **Pin to hunt** | `hunts:manage` |
| **Assign collaborators**, choose an owner | `hunts:share` |
| **Conclude hunt** | `hunts:conclude` |
| **Create a case** on conclusion | `cases:read` and `cases:create` |
| **Link an existing case** on conclusion | `cases:read` and `cases:update` |
| **Propose incident** | `hunts:conclude`, `incidents:read` and `incidents:triage` |
| **Propose detection** | `hunts:conclude`, `detection_rules:read` and `detection_rules:manage` |

## Troubleshooting

| Message | Cause and fix |
| --- | --- |
| **Requires hunts:manage.** | Your role cannot plan or edit hunts. |
| `CONFLICT`: `only a planned hunt can be started` | The hunt is already active or concluded. |
| `CONFLICT`: `start the hunt before concluding it` | Select **Start hunt** first. |
| `CONFLICT`: `a concluded hunt is immutable; start a follow-up hunt` | Plan a new hunt for further work. |
| `CONFLICT`: `the hunt changed; reload before applying this command` | Reload the hunt and repeat the action. |
| `CONFLICT`: `this hunt was archived when the package it came from was recalled; it is read-only` | The package was recalled in Forecast. |
| `VALIDATION_001`: `select at most 64 distinct ATT&CK techniques` | Remove duplicate or extra technique IDs. |
| `VALIDATION_001`: `techniques must use T1234 or T1234.001 identifiers` | Use technique IDs, not names. |
| `CONFLICT`: `that execution is already linked` | The execution is already on the **Queries** tab. |
| `VALIDATION_001`: `evidence snapshot exceeds 8 MiB` | Pin fewer records. |

## Next steps

- [Review incident proposals](incident-candidates.md)
- [Manage cases](cases.md)
- [Detection Rules](detection-rules.md)
- [Working with other products](../working-with-other-products.md)
