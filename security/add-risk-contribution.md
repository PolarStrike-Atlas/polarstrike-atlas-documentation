---
description: "Raise or lower an entity's risk by hand from its risk sheet, with a reason, an optional expiry and a severity label, and withdraw the contribution later."
tags: [Risk, Contributions, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-12-24"
---

# Add a manual risk contribution

A manual contribution adds points you choose to an entity's risk score, for example after an investigation shows that an address belongs to a phishing campaign. Negative points lower the score, for example for a known internal scanner. The score changes at once and can raise a risk notable. For how risk adds up from alerts, see [Triage entity risk](risk.md).

Open **Security Operations**, then **Risk**. On **Entities**, select the entity. On **Notables**, select **Open entity risk** on its notable instead.

## Add the contribution

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-contribution-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-contribution.webp" alt="The Add risk contribution sheet for an IP address with the Points, Expiry, Severity and Reason fields and the Add contribution button"></picture><figcaption><p>Add a manual contribution</p></figcaption></figure>

Select **Add contribution** at the top of the entity's risk sheet, then:

1. **Entity.** The type and value of the entity the points go to.
2. **Points.** A whole number from -1,000,000 to 1,000,000, not zero. Positive points raise risk, negative points lower it.
3. **Expiry.** Optional, within 36,500 days, in the time zone of your account. Leave it blank to keep the points until someone withdraws the contribution.
4. **Severity.** Optional: **Info**, **Low**, **Medium**, **High** or **Critical**. It labels the contribution and does not change the points.
5. **Reason.** Why the entity deserves the points, up to 2,000 characters. Everyone who opens the entity sees it.
6. **Add contribution** adds the points.

A message confirms the new score, for example **Contribution added. 203.0.113.45 now scores 140.** The entity's sheet lists the contribution with the source **manual**.

## How a manual contribution counts

- The points count in full. The entity's business criticality does not weight them, and the tenant's **Decay window** and **Decay mode** do not apply: only the expiry you set ends them.
- Atlas works out the entity's score again at once. When the score reaches the **Notable threshold** and the entity has no open or acknowledged notable, Atlas raises one.
- The entity's **Contributions** count includes manual contributions.

To change the threshold, see [Tune risk scoring](risk-scoring.md).

## Withdraw a contribution

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-withdraw-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-withdraw.webp" alt="The Withdraw contribution sheet with its Reason field and the Withdraw contribution button"></picture><figcaption><p>Withdraw a manual contribution</p></figcaption></figure>

Open the entity, then select **Withdraw contribution** under the manual contribution.

1. **Reason.** Why the points no longer apply. It stays with the contribution, where anyone who reads its history sees it.
2. **Withdraw contribution** stops the points from counting at once.

The entity's sheet keeps the contribution and shows when it was withdrawn and why. Only manual contributions can be withdrawn. For points that came from an alert or a baseline finding, suppress the contribution instead. See [Review a contribution](risk.md#review-a-contribution).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See **Risk** in the navigation | `alerts:read` |
| Open an entity's risk sheet | `risk:read` |
| Add or withdraw a contribution | `risk:contribute` |

Without `risk:contribute`, **Add contribution** and **Withdraw contribution** stay unavailable and say **Requires the risk:contribute permission.** when you point at them.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enter a nonzero whole number between −1,000,000 and 1,000,000.** | **Points** is zero, has decimals or is out of range. | Enter a whole number in range. |
| **Choose a future expiry within 36,500 days.** | **Expiry** is in the past or too far away. | Pick a later time in range, or leave it blank. |
| **Give a reason for the contribution.** | **Reason** is empty. | Say why the entity deserves the points. |
| **Withdraw contribution** is not shown on a contribution | The contribution came from an alert or a baseline finding. | Suppress it instead. See [Review a contribution](risk.md#review-a-contribution). |
| **Risk** is missing from the navigation | The tenant has risk switched off in **Feature switches**, or you lack `alerts:read`. | Ask an administrator. See [Change Atlas Settings](../data-management/settings.md). |

## Next steps

- [Triage entity risk](risk.md)
- [Tune risk scoring](risk-scoring.md)
- [Manage cases](cases.md)
- [Manage assets and identities](../response/assets-and-identities.md)
