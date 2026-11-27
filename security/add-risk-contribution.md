---
description: "Add analyst-assigned risk points to an entity from its Risk sheet, with a reason and an optional severity label."
tags: [Risk, Contributions, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-21"
---

# Add a manual risk contribution

A manual contribution adds points an analyst assigns to an entity's risk score, for example after an investigation shows that an address belongs to a phishing campaign. The score changes at once and can raise a risk notable. For how risk accrues from alerts, see [Triage entity risk](risk.md).

Open **Risk** under **Security Operations** (`/atlas/risk`), select an entity, then select **Add contribution** in the entity sheet.

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-contribution-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk-contribution.png" alt="The Add risk contribution sheet with the entity, the Points, Severity and Reason fields and the permanence warning"></picture><figcaption><p>A manual contribution for an IP address entity.</p></figcaption></figure>

## Before you begin

- `alerts:read` to see **Risk** in the navigation, `risk:read` to read entities, and `risk:contribute` to add a contribution. See [Permissions](../reference/permissions.md).
- An entity on the **Entities** tab of the Risk page, or a notable on its **Notables** tab. See [Triage entity risk](risk.md).
- The **Risk** feature switched on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md).

## Add the contribution

1. On **Entities**, select the entity. On **Notables**, select **Open entity risk** on the notable instead.
2. In the sheet footer, select **Add contribution**.
3. Enter **Points**, a whole number from 1 to 1,000,000.
4. Optionally choose a **Severity**: **None**, **Info**, **Low**, **Medium**, **High** or **Critical**. It labels the contribution and does not change the points.
5. Enter the **Reason**, up to 2,000 characters.
6. Select **Add contribution**.

{% hint style="success" %}
A message confirms the new score, for example **Contribution added. 203.0.113.45 now scores 95.** The entity sheet lists the contribution with the source `manual`, its points, reason, severity and time.
{% endhint %}

{% hint style="warning" %}
A manual contribution is permanent. It never decays, and Atlas has no way to remove it.
{% endhint %}

## How a manual contribution counts

- The points are added in full. Asset criticality does not weight them, and **Decay (days)** does not apply.
- Atlas recomputes the entity's score at once. If the score reaches the **Notable threshold** and the entity has no unresolved notable, Atlas raises one, for example ip '203.0.113.45' reached risk score 140 (threshold 100) across 3 detections.
- The entity's **Detections** count includes manual contributions.

To change the threshold, see [Tune risk scoring](risk-scoring.md).

## Permissions

| Action | Permission |
| --- | --- |
| Open the entity sheet | `risk:read` |
| **Add contribution** | `risk:contribute` |

Without `risk:contribute`, **Add contribution** is disabled with **Requires the risk:contribute permission.** The built-in role `security_analyst` holds `risk:contribute`.

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Enter a whole number from 1 to 1,000,000.** | **Points** is empty, zero, negative, a decimal or too large. | Enter a whole number in range. |
| **Give a reason for the contribution.** | **Reason** is empty. | Explain why the entity deserves the points. |
| `VALIDATION_001`: entity_type and entity_value are required | A request lacked the entity. | Open the sheet from the entity and try again. |
| `ATLAS_FEATURE_DISABLED` | The realm has Risk switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks `risk:contribute`. | Ask an administrator for the permission. |

## Next steps

- [Triage entity risk](risk.md)
- [Tune risk scoring](risk-scoring.md)
- [Manage incidents](incidents.md)
- [Assets and identities](../response/assets-and-identities.md)
