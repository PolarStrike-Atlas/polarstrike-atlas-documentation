---
description: "Understand how Atlas scores entity risk from alerts and baseline findings, and triage the risk notables raised when an entity crosses the threshold."
tags: [Risk, Notables, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Triage entity risk

Atlas adds up the risk of each entity (a user, IP address, host, process, URL or session) across the alerts and baseline findings that name it. Each contribution decays after a set number of days. When an entity's score reaches the realm's threshold, Atlas raises a risk notable: a single item to triage instead of many separate alerts.

Open **Risk** under **Security Operations** (`/atlas/risk`).

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk.png" alt="The Risk page with the Notables tab open and entity scores shown against the threshold"></picture><figcaption><p>Risk notables with each entity's score against the threshold.</p></figcaption></figure>

## Before you begin

- `risk:read` to view entities and notables, `risk:triage` to acknowledge and close notables. See [Permissions](../reference/permissions.md).
- Optionally, `risk:contribute` to add manual contributions. See [Add a manual risk contribution](add-risk-contribution.md).
- Detection Rules whose alerts name an entity: Threshold, New terms, Sequence, Correlation or Anomaly rules. See [Create a Detection Rule](detection-rules.md).
- Optionally, baseline profiles, which add risk for statistical deviations. See [Create a behavioural baseline](baselines.md).
- Optionally, an asset and identity inventory with business criticality, which weights risk. See [Assets and identities](../response/assets-and-identities.md).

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
| **Decay (days)** (`decay_days`) | 14 | Days after which a contribution stops counting. `0` disables decay. |
| Points per alert severity (`points_info` to `points_critical`) | 5, 20, 40, 70, 100 | Points per alert severity. |

An entity's score is the sum of its contributions that have not decayed. Scores are recomputed on every pass, so they fall as contributions age out. An entity gets one notable at a time: while a notable is unresolved, no new one is raised for it.

Change these values on the **Risk scoring** tab of **Atlas Settings**. See [Tune risk scoring](risk-scoring.md). An analyst can also add points to one entity with a manual contribution, which never decays. See [Add a manual risk contribution](add-risk-contribution.md).

## Read the page

The counters show **Tracked entities**, **Open notables**, **High-risk entities** (entities at or above the threshold) and **Top score**.

The **Notables** tab opens first:

| Column | Shows |
| --- | --- |
| **Entity** | The entity type badge and value. |
| **Risk** | The score when the notable was raised, against its threshold, for example **140 / 100**. |
| **Status** | `open`, `acknowledged` or `closed`. |
| **Summary** | For example: ip '203.0.113.45' reached risk score 140 (threshold 100) across 2 detections. |
| **Raised** | When the notable was raised. |

The **Entities** tab lists every entity with risk:

| Column | Shows |
| --- | --- |
| **Type** | `user`, `ip`, `host`, `process`, `url`, `session` or `other`. |
| **Entity** | The value, such as an account name or `203.0.113.45`. |
| **Risk** | The current score against the threshold. Red at or above the threshold, highlighted at half of it. |
| **Detections** | The number of contributions. |
| **Last seen** | The newest contribution. |

Filter notables by **Status** and entities by **Entity type**, or use the search box.

## Triage a notable

1. On **Notables**, select **Open entity risk** to see why the entity scored. The sheet shows the **Risk score**, **Detections**, the **ATT&CK context** of its alerts, its **Notables**, and every contribution with its points, reason, source (`detection`, `baseline` or `manual`), severity, time and decay date. Its footer offers **Add contribution**. See [Add a manual risk contribution](add-risk-contribution.md).
2. Select **Acknowledge** to show the team you are working on it.
3. Investigate the alerts behind the contributions in [Alerts](alerts.md).
4. Select **Close** when you finish.

When an entity has an open incident case, the **Entities** tab offers **Open incident**, which opens that case. Risk notables also feed incident candidates. See [Incidents](incidents.md).

## Permissions

| Action | Permission |
| --- | --- |
| View entities, notables and statistics | `risk:read` |
| **Acknowledge**, **Close** a notable | `risk:triage` |
| **Save changes** on **Risk scoring** in Atlas Settings | `risk:manage` |
| **Add contribution** in the entity sheet | `risk:contribute` |
| **Open incident** | Read access to cases. See [Cases](cases.md). |

Without `risk:triage`, **Acknowledge** and **Close** are disabled with **Requires risk:triage.** Without `risk:contribute`, **Add contribution** is disabled with **Requires the risk:contribute permission.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **No entity risk yet** | No alert or finding has named an entity. | Enable Threshold or other entity-grouped rules, or create a baseline profile. |
| **No risk notables** | No entity has reached the threshold. | No action needed. |
| An entity never scores although its alerts fire | The alerts come from Query rules, which name no entity. | Use a Threshold rule grouped by the entity field, such as `src_endpoint.ip`. |
| **Risk statistics are unavailable right now.** | The statistics request failed. | Retry, then check `risk:read`. |
| `VALIDATION_001`: notable_threshold must be >= 1, or decay_days must be >= 0 | A settings update sent a value below its bound. | See [Tune risk scoring](risk-scoring.md). |
| `VALIDATION_001`: entity_type and entity_value are required | A manual contribution lacked the entity. | See [Add a manual risk contribution](add-risk-contribution.md). |
| `FORBIDDEN` | Your role lacks the permission. | Ask for `risk:triage`. |

## Next steps

- [Tune risk scoring](risk-scoring.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Incidents](incidents.md)
- [Assets and identities](../response/assets-and-identities.md)
