---
description: "Understand how Atlas scores entity risk from alerts and baseline findings, triage the risk notables raised when an entity crosses the threshold, review contributions and add a notable to a case."
tags: [Risk, Notables, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Triage entity risk

Atlas adds up the risk of each entity (a user, IP address, host, process, URL or session) across the alerts and baseline findings that name it. Each contribution decays after a set number of days. When an entity's score reaches the realm's threshold, Atlas raises a risk notable: a single item to triage instead of many separate alerts.

Open **Risk** under **Security Operations** (`/atlas/risk`).

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk.png" alt="The Risk page with the Notables tab open and entity scores shown against the threshold"></picture><figcaption><p>Risk notables with each entity's score against the threshold.</p></figcaption></figure>

## Before you begin

- `risk:read` to view entities and notables, `risk:triage` to acknowledge and close notables and to accept contributions. See [Permissions](../reference/permissions.md).
- Optionally, `risk:contribute` to add manual contributions. See [Add a manual risk contribution](add-risk-contribution.md).
- Optionally, `cases:read` with `cases:create` or `cases:update` to add a notable to a case. See [Manage cases](cases.md).
- Detection Rules whose alerts name an entity: Threshold, New terms, Sequence, Correlation or Anomaly rules. See [Create a Detection Rule](detection-rules.md).
- Optionally, baseline profiles, which add risk for statistical deviations. See [Create a behavioural baseline](baselines.md).
- Optionally, an asset and identity inventory with business criticality, which weights risk. See [Manage assets and identities](../response/assets-and-identities.md).

## How risk accrues

A background pass reads new alerts in batches of up to 500 per realm. For each alert that names an entity, it adds a contribution:

| Alert severity | Default points |
| --- | --- |
| `info` | 5 |
| `low` | 20 |
| `medium` | 40 |
| `high` | 70 |
| `critical` | 100 |

An alert with another severity contributes its own risk score. A plain Query rule alert names no entity and adds no risk.

The points are multiplied by the entity's business criticality from the inventory: `low` × 0.5, `medium` × 1, `high` × 1.5, `critical` × 2. Entities that are not in the inventory are not weighted. Baseline findings add their profile's **Risk points** with the same weighting.

| Setting | Default | Meaning |
| --- | --- | --- |
| **Notable threshold** (`notable_threshold`) | 100 | The score at which a notable is raised. |
| **Decay window** (`decay_days`) | 14 days | How long a new detection or baseline contribution counts. `0` keeps it until it is removed. |
| **Decay mode** (`decay_mode`) | **Full points until expiry** | Whether a contribution counts in full until it expires, or loses its points evenly (**Decrease evenly until expiry**). |
| Points per alert severity (`points_info` to `points_critical`) | 5, 20, 40, 70, 100 | Points per alert severity. |

An entity's score is the sum of its contributions that have not decayed, been withdrawn or been suppressed. Scores are recomputed on every pass, so they fall as contributions age out. An entity gets one notable at a time: while a notable is unresolved, no new one is raised for it.

Change these values in the **Risk scoring** section of **Atlas Settings**. See [Tune risk scoring](risk-scoring.md). An analyst can also add points to one entity with a manual contribution, which never decays. See [Add a manual risk contribution](add-risk-contribution.md).

## Read the page

The counters show **Tracked entities**, **Open notables**, **High-risk entities** (entities at or above the threshold) and **Top score**, with **Notable at** and the threshold under it. **Unattributed alerts** appears when alerts could not be attributed to an entity after all retry attempts.

The **Notables** tab opens first:

| Column | Shows |
| --- | --- |
| **Entity** | The entity type badge and value. |
| **Risk** | The score when the notable was raised, against its threshold, for example **140 / 100**. |
| **Status** | `open`, `acknowledged` or `closed`. |
| **Summary** | For example: ip '203.0.113.45' reached risk score 140 (threshold 100) across 2 detections. |
| **Raised** | When the notable was raised. |

The **Entities** tab lists every entity with risk, highest score first:

| Column | Shows |
| --- | --- |
| **Type** | `user`, `ip`, `host`, `process`, `url`, `session` or `other`. |
| **Entity** | The display name or value, such as an account name or `203.0.113.45`. |
| **Risk** | The current score against the threshold. Red at or above the threshold, highlighted at half of it. |
| **Contributions** | The number of contributions. |
| **Last seen** | The newest contribution. |

Filter notables by **Status** and entities by **Entity type**, use the search box, and select a column header to sort. Each tab loads up to 200 rows.

## Triage a notable

Each notable row has icon actions: **Add to case**, **Open entity risk**, **Acknowledge** and **Close**.

1. Select **Open entity risk** to see why the entity scored. The sheet shows the **Risk** section (**Type**, **Risk score**, **Contributions**, and the canonical entity and observed values when known), the **ATT&CK context** of its alerts, its **Notables**, and every contribution. Its primary action is **Add contribution**. See [Add a manual risk contribution](add-risk-contribution.md).
2. Select **Acknowledge** to show the team you are working on it.
3. Investigate the alerts behind the contributions in [Alerts](alerts.md).
4. To keep the investigation, select **Add to case**. See [Add a notable to a case](#add-a-notable-to-a-case).
5. Select **Close** when you finish, and confirm with **Close notable**. The entity keeps its risk score and its contributions.

On the **Entities** tab, select a row to open the same entity sheet. When the entity already belongs to an open case, the row offers **Open case**, also listed in the sheet's **More actions** menu.

## Review a contribution

Each contribution in the entity sheet shows its effective points, reason, source (`detection`, `baseline` or `manual`), severity, time and expiry, its base, recorded and effective points, and the scoring version.

- **Accept contribution** records that you reviewed it and it stands. Enter a **Decision reason**.
- **Suppress contribution** stops its points from counting until an expiry. Enter a **Decision reason** and **Suppress until (local time)**, within the next 30 days. When the suppression expires, the points count again and a notable can be raised.
- **Withdraw contribution**, on a manual contribution, stops its points at once. The ledger keeps the contribution and your reason. See [Add a manual risk contribution](add-risk-contribution.md).

The review state and reason stay with the contribution.

## Add a notable to a case

1. On **Notables**, select **Add to case** on an open or acknowledged notable.
2. Choose **New case** or **Existing case**.
   - **New case**: the **Case title** defaults to `Investigate risk: <entity>`, and the **Description** holds the notable as evidence: the entity, the recorded score against the threshold, the summary, the ATT&CK tactics, the scoring version and the notable ID. Set the **Severity** and **Priority**, then select **Open case**. The case is tagged `risk`.
   - **Existing case**: choose an open case in **Existing case**, add an optional **Analyst note**, then select **Add to case**. The evidence is added to the case as a note.
3. A message names the case, for example **Risk notable added to CASE-42**, with **View case**.

See [Manage cases](cases.md).

## Permissions

| Action | Permission |
| --- | --- |
| View entities, notables and statistics | `risk:read` |
| **Acknowledge**, **Close** a notable | `risk:triage` |
| **Accept contribution** | `risk:read` and `risk:triage` |
| **Suppress contribution** | `risk:read` and `detection_rules:approve` |
| **Add contribution**, **Withdraw contribution** | `risk:contribute` |
| **Add to case** with a new case | `cases:read` and `cases:create` |
| **Add to case** with an existing case | `cases:read` and `cases:update` |
| **Save** in the **Risk scoring** section of Atlas Settings | `risk:manage` |
| **Open case** | `cases:read` |

Without `risk:triage`, **Acknowledge**, **Close** and **Accept contribution** are disabled with **Requires risk:triage.** Without `detection_rules:approve`, **Suppress contribution** shows **Requires detection_rules:approve.** Without case permissions, **Add to case** shows **Requires cases:read and cases:create or cases:update.** Without `risk:contribute`, **Add contribution** shows **Requires the risk:contribute permission.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **No entity risk yet** | No alert or finding has named an entity. | Enable Threshold or other entity-grouped rules, or create a baseline profile. |
| **No risk notables** | No entity has reached the threshold. | No action needed. |
| An entity never scores although its alerts fire | The alerts come from Query rules, which name no entity. | Use a Threshold rule grouped by the entity field, such as `src_endpoint.ip`. |
| **Unattributed alerts** above zero | Alerts could not be attributed to an entity after all retry attempts. | Check that the rules group by an entity field the events carry. |
| **Risk statistics are unavailable right now.** | The statistics request failed. | Retry, then check `risk:read`. |
| **Record the reason for this decision.** | A review needs a reason. | Enter the **Decision reason**. |
| **Choose an expiry within the next 30 days.** | A suppression needs an expiry in the next 30 days. | Pick an earlier **Suppress until** time. |
| `CONFLICT`: refresh the contribution before recording another review | The contribution changed, was withdrawn, is suppressed, or already has this decision. | Reopen the entity and review again. |
| `RISK_SETTINGS_OUT_OF_RANGE` | A settings update sent a value outside its range. | See [Tune risk scoring](risk-scoring.md). |
| `FORBIDDEN` | Your role lacks the permission. | Ask for the permission listed above. |

## Next steps

- [Tune risk scoring](risk-scoring.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Manage cases](cases.md)
- [Manage assets and identities](../response/assets-and-identities.md)
