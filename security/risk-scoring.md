---
description: "Change the realm's risk scoring in Atlas Settings: the notable threshold, how long contributions count, and the points each alert severity adds."
tags: [Risk, Settings, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-21"
---

# Tune risk scoring

Risk scoring decides how many points each alert adds to the entity it names, how long those points count, and the score at which Atlas raises a risk notable. Each realm has one risk scoring configuration. For how scores and notables work, see [Triage entity risk](risk.md).

Open **Settings** under **Data Management** (`/atlas/settings`) and select the **Risk scoring** tab (`/atlas/settings?tab=risk`).

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-scoring-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk-scoring.png" alt="The Risk scoring tab of Atlas Settings with the notable threshold, the decay and the points per alert severity"></picture><figcaption><p>The default risk scoring of a realm.</p></figcaption></figure>

## Before you begin

- `settings:read` to open Atlas Settings. See [Change Atlas Settings](../data-management/settings.md).
- `risk:read` to view the values and `risk:manage` to save them. See [Permissions](../reference/permissions.md).
- The **Risk** feature switched on in **Feature switches**. When it is off, the **Risk scoring** tab is not shown. See [Change Atlas Settings](../data-management/settings.md).

## The values

| Setting | Field | Default | Range | Meaning |
| --- | --- | --- | --- | --- |
| **Notable threshold** | `notable_threshold` | 100 | 1 to 1,000,000 | The score at which Atlas raises a notable for an entity. |
| **Decay (days)** | `decay_days` | 14 | 0 to 36,500 | How long a new detection or baseline contribution counts. `0` means it never decays. |
| **Info**, **Low**, **Medium**, **High**, **Critical** | `points_info`, `points_low`, `points_medium`, `points_high`, `points_critical` | 5, 20, 40, 70, 100 | 0 to 1,000,000 | The points one new alert of that severity adds, before asset criticality weighting. |

The Control Plane refuses a threshold below 1 and a negative decay. The Console also keeps every value within the range in the table, so that scores and decay dates stay within what Atlas can store.

Manual contributions set their own points and never decay. See [Add a manual risk contribution](add-risk-contribution.md).

## Change the values

1. Edit the values. A value outside its range shows its limit under the field, for example **Enter 0 or more.**
2. Check **Changes from the values in force**. It lists each changed setting with its **In force** and **New value**.
3. Select **Save changes**, then **Save changes** in the confirmation.

A message confirms **Risk scoring saved**. **Discard changes** returns every field to the values in force.

{% hint style="warning" %}
A save applies at once. Unlike the domains on the **Policy** tab, risk scoring has no draft, approval or version history, and the previous values are not kept. Record the values in force before you change them.
{% endhint %}

## When a change takes effect

| Change | Takes effect for |
| --- | --- |
| Points per severity | Alerts Atlas attributes after the save. Existing contributions keep their points. |
| **Decay (days)** | Contributions added after the save. Existing contributions keep their decay date. |
| **Notable threshold** | Each entity, the next time it receives a contribution. The Risk page compares scores with the new threshold at once. |

## Permissions

| Action | Permission |
| --- | --- |
| View **Risk scoring** | `risk:read` |
| **Save changes**, **Discard changes** | `risk:manage` |

Without `risk:manage`, the values are read only and **Save changes** shows **Requires the risk:manage permission.** Without `risk:read`, the tab shows **Requires the risk:read permission.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Fix the highlighted values first.** | A value is not a whole number or is outside its range. | Correct the value named under the field. |
| **Nothing changed.** | Every value equals the value in force. | Change a value before you save. |
| `VALIDATION_001`: notable_threshold must be >= 1 | A request sent a threshold below 1. | Send a threshold of 1 or more. |
| `VALIDATION_001`: decay_days must be >= 0 | A request sent a negative decay. | Send `0` or more. |
| `ATLAS_FEATURE_DISABLED` | The realm has Risk switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks `risk:manage`. | Ask an administrator for the permission. |

## Next steps

- [Triage entity risk](risk.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Change Atlas Settings](../data-management/settings.md)

## Review a contribution or escalate a notable

Open an entity in **Risk** to inspect a contribution’s origin, recorded points and effective points. Choose **Accept contribution** with incidents:update to record your assessment. **Suppress contribution** requires detection_rules:approve, a reason and an expiry within 30 days. The scoring worker resumes eligible points after expiry. Original observations and review history remain available.

In **Notables**, select **Escalate to incident** to review the recorded score, source record and grouping. Open the existing incident or review an outstanding proposal when one is shown. To open an incident from an ungrouped notable, choose severity and priority and record your reason. This requires risk:read, risk:triage, incidents:read and incidents:triage in the same realm.
