---
description: "Change the realm's risk scoring in Atlas Settings: the notable threshold, how long and how contributions decay, and the points each alert severity adds."
tags: [Risk, Settings, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-28"
---

# Tune risk scoring

Risk scoring decides how many points each alert adds to the entity it names, how long and how those points count, and the score at which Atlas raises a risk notable. Each realm has one risk scoring configuration. For how scores and notables work, see [Triage entity risk](risk.md).

Open **Settings** in the **Settings** navigation group (`/atlas/settings`) and select **Risk scoring** in the section list (`/atlas/settings?domain=risk`). It is the first section. An older link with `?tab=risk` opens the same section.

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-scoring-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk-scoring.png" alt="The Risk scoring section of Atlas Settings with the Notables and decay card and the Points per alert severity card"></picture><figcaption><p>The default risk scoring of a realm.</p></figcaption></figure>

## Before you begin

- `settings:read` to open Atlas Settings. See [Change Atlas Settings](../data-management/settings.md).
- `risk:read` to view the values and `risk:manage` to save them. See [Permissions](../reference/permissions.md).
- The **Risk** switch on in **Feature switches**. When it is off, the **Risk scoring** section is not listed. See [Change Atlas Settings](../data-management/settings.md).

## The values

The section has two cards. Each input shows its unit beside it.

| Card | Setting | Field | Default | Range | Meaning |
| --- | --- | --- | --- | --- | --- |
| **Notables and decay** | **Notable threshold** | `notable_threshold` | 100 points | 1 to 1,000,000 | The score at which Atlas raises a notable for an entity. |
| **Notables and decay** | **Decay window** | `decay_days` | 14 days | 0 to 36,500 | How long a new contribution counts. `0` keeps it until it is removed. |
| **Notables and decay** | **Decay mode** | `decay_mode` | **Full points until expiry** | **Full points until expiry** or **Decrease evenly until expiry** | Whether a contribution counts in full until its expiry, or loses its points evenly over its decay window. |
| **Points per alert severity** | **Info**, **Low**, **Medium**, **High**, **Critical** | `points_info` to `points_critical` | 5, 20, 40, 70, 100 points | 0 to 1,000,000 | The points one new alert of that severity adds, before asset criticality weighting. |

Manual contributions set their own points and never decay. See [Add a manual risk contribution](add-risk-contribution.md).

## Change the values

1. Edit the values. A changed field shows the value **In force** under it. A value outside its range shows its limit, for example **Enter 0 or more.**
2. The save bar at the bottom shows the number of unsaved changes. Select **Save**.
3. When you changed the **Decay mode**, confirm **Change the decay mode** with **Save changes**. The new mode recalculates the scores of existing contributions that have an expiry.

**Discard** returns every field to the values in force. Leaving the page with unsaved changes asks whether to discard them.

{% hint style="warning" %}
A save applies at once. Unlike the policy sections of Atlas Settings, risk scoring has no draft, approval or version history. Record the values in force before you change them.
{% endhint %}

## When a change takes effect

| Change | Takes effect for |
| --- | --- |
| Points per severity | Alerts Atlas attributes after the save. Existing contributions keep their points. |
| **Decay window** | Contributions added after the save. Existing contributions keep their expiry. |
| **Decay mode** | Every entity at once: Atlas recomputes all scores under the new mode in the same save. |
| **Notable threshold** | Each entity, the next time it receives a contribution. The Risk page compares scores with the new threshold at once. |

## Review a contribution

Reviewing a contribution happens on the Risk page, not here. Open an entity in **Risk** and use **Accept contribution** (needs `risk:triage`) or **Suppress contribution** (needs `detection_rules:approve`, a reason and an expiry within 30 days). Points resume after the suppression expires. See [Review a contribution](risk.md#review-a-contribution).

## Permissions

| Action | Permission |
| --- | --- |
| View **Risk scoring** | `risk:read` |
| **Save**, **Discard** | `risk:manage` |

Without `risk:manage`, the section shows a **Read only** banner with **Requires the risk:manage permission.** and no save bar. Without `risk:read`, it shows **Risk scoring is not available to you**.

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Fix the highlighted values first.** | A value is not a whole number or is outside its range. | Correct the value named under the field. |
| **Nothing changed.** | Every value equals the value in force. | Change a value before you save. |
| **Someone saved risk scoring after you started. Discard and reapply your changes.** | Another person saved while you edited. | Select **Discard**, then make your changes again. |
| `RISK_SETTINGS_CHANGED` | Risk scoring changed since it was loaded. The section reloads the values in force. | Apply your changes again. |
| `RISK_SETTINGS_OUT_OF_RANGE`: notable_threshold must be 1 to 1000000 | A request sent a value outside its range. The same applies to `decay_days`, `decay_mode` and the points. | Send a value within the range in the table. |
| `ATLAS_FEATURE_DISABLED` | The realm has Risk switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks `risk:manage`. | Ask an administrator for the permission. |

## Next steps

- [Triage entity risk](risk.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Change Atlas Settings](../data-management/settings.md)
