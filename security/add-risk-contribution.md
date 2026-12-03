---
description: "Raise or lower an entity's risk with analyst-assigned points from its Risk sheet, with a reason, an optional expiry and severity label, and withdraw the contribution later."
tags: [Risk, Contributions, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-28"
---

# Add a manual risk contribution

A manual contribution adds points an analyst assigns to an entity's risk score, for example after an investigation shows that an address belongs to a phishing campaign. Negative points lower the score, for example for a known scanner. The score changes at once and can raise a risk notable. For how risk accrues from alerts, see [Triage entity risk](risk.md).

Open **Risk** under **Security Operations** (`/atlas/risk`), select an entity, then select **Add contribution** in the entity sheet.

<figure><picture><source srcset="../.gitbook/assets/atlas-risk-contribution-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-risk-contribution.png" alt="The Add risk contribution sheet with the entity, the Points, Expiry, Severity and Reason fields"></picture><figcaption><p>A manual contribution for an IP address entity.</p></figcaption></figure>

## Before you begin

- `alerts:read` to see **Risk** in the navigation, `risk:read` to read entities, and `risk:contribute` to add or withdraw a contribution. See [Permissions](../reference/permissions.md).
- An entity on the **Entities** tab of the Risk page, or a notable on its **Notables** tab. See [Triage entity risk](risk.md).
- The **Risk** switch on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md).

## Add the contribution

1. On **Entities**, select the entity. On **Notables**, select **Open entity risk** on the notable instead.
2. Select **Add contribution**, the entity sheet's primary action.
3. Enter **Points**, a nonzero whole number between −1,000,000 and 1,000,000. Positive points raise risk; negative points lower it.
4. Optional: set an **Expiry** in local time, within 36,500 days. Leave it blank to keep the points until the contribution is withdrawn.
5. Optional: choose a **Severity**: **None**, **Info**, **Low**, **Medium**, **High** or **Critical**. It labels the contribution and does not change the points.
6. Enter the **Reason**, up to 2,000 characters.
7. Select **Add contribution**.

{% hint style="success" %}
A message confirms the new score, for example **Contribution added. 203.0.113.45 now scores 95.** The entity sheet lists the contribution with the source `manual`, its points, reason, severity and time.
{% endhint %}

## How a manual contribution counts

- The points are added in full. Asset criticality does not weight them, and the realm's **Decay window** does not apply; only the expiry you set ends them.
- Atlas recomputes the entity's score at once. If the score reaches the **Notable threshold** and the entity has no unresolved notable, Atlas raises one, for example ip '203.0.113.45' reached risk score 140 (threshold 100) across 3 detections.
- The entity's **Contributions** count includes manual contributions.

To change the threshold, see [Tune risk scoring](risk-scoring.md).

## Withdraw a contribution

1. Open the entity in **Risk**.
2. Under the manual contribution, select **Withdraw contribution**.
3. Enter the **Reason** and select **Withdraw contribution**.

The points stop counting immediately. The ledger keeps the contribution, the time it was withdrawn and your reason. Only manual contributions can be withdrawn; for an alert's contribution, close the alert, tune its rule, or suppress the contribution. See [Review a contribution](risk.md#review-a-contribution).

## Permissions

| Action | Permission |
| --- | --- |
| Open the entity sheet | `risk:read` |
| **Add contribution**, **Withdraw contribution** | `risk:contribute` |

Without `risk:contribute`, both are disabled with **Requires the risk:contribute permission.** The built-in role `security_analyst` holds `risk:contribute`.

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Enter a nonzero whole number between −1,000,000 and 1,000,000.** | **Points** is zero, a decimal or out of range. | Enter a whole number in range. |
| **Choose a future expiry within 36,500 days.** | **Expiry** is in the past or too far away. | Pick a later time within the range, or leave it blank. |
| **Give a reason for the contribution.** | **Reason** is empty. | Explain why the entity deserves the points. |
| `RISK_CONTRIBUTION_INVALID` | A request lacked the entity or reason, or sent points, a severity or an expiry outside the rules above. | Open the sheet from the entity and try again. |
| `RISK_CONTRIBUTION_NOT_MANUAL` | Only manual contributions can be withdrawn. | Close the alert or tune its rule instead. |
| `ATLAS_FEATURE_DISABLED` | The realm has Risk switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks `risk:contribute`. | Ask an administrator for the permission. |

## Next steps

- [Triage entity risk](risk.md)
- [Tune risk scoring](risk-scoring.md)
- [Manage cases](cases.md)
- [Manage assets and identities](../response/assets-and-identities.md)
