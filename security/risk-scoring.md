---
description: "Change the tenant's risk scoring in Atlas Settings: the notable threshold, how long and how contributions count, and the points each alert severity adds."
tags: [Risk, Settings, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-12-24"
---

# Tune risk scoring

Risk scoring decides how many points an alert adds to the entity it names, how long those points count, and the score at which Atlas raises a risk notable. Each tenant has one risk scoring configuration. To see how scores and notables are used, read [Triage entity risk](risk.md).

Open **Settings** (the **Settings** group of the Atlas navigation), then **Risk scoring** under **Detection** in the section list.

## Change the values

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-scoring-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-scoring.webp" alt="The Risk scoring section of Atlas Settings with the Notable threshold, Decay window and Decay mode, the points for each alert severity, and Save changes"></picture><figcaption><p>Risk scoring</p></figcaption></figure>

1. **Risk scoring.** This section of Atlas Settings, listed under **Detection** in the section list.
2. **Notable threshold.** The score at which Atlas raises a notable for an entity.
3. **Decay window.** How many days a new contribution counts. **0** keeps it until someone removes it.
4. **Decay mode.** **Full points until expiry** counts a contribution in full until it expires. **Decrease evenly until expiry** loses its points evenly until it expires.
5. **Points per alert severity.** How many points one new alert of each severity adds to the entity it names, before the entity's business criticality is applied.
6. **Save changes** applies your changes. **Discard changes** puts every field back to the values in force.

A value outside its range shows its limit under the field, and **Save changes** stays unavailable until you fix it.

| Setting | Default | Range |
| --- | --- | --- |
| **Notable threshold** | 100 points | 1 to 1,000,000 |
| **Decay window** | 14 days | 0 to 36,500 |
| **Decay mode** | **Full points until expiry** | **Full points until expiry** or **Decrease evenly until expiry** |
| **Info**, **Low**, **Medium**, **High**, **Critical** | 5, 20, 40, 70 and 100 points | 0 to 1,000,000 each |

Manual contributions set their own points and expiry, so these values do not apply to them. See [Add a manual risk contribution](add-risk-contribution.md).

{% hint style="warning" %}
A save applies at once. Risk scoring has no draft, approval or version history, unlike the policy sections of Atlas Settings. Write down the values in force before you change them.
{% endhint %}

## Check your changes before you save

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-scoring-change-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-scoring-change.webp" alt="Risk scoring with two changed values: Configuration controls counting the unsaved changes, the value in force under a changed field, Discard changes and Save changes"></picture><figcaption><p>Check your changes</p></figcaption></figure>

1. **Configuration controls** counts your unsaved changes, for example **2 unsaved changes**.
2. **In force** under a changed field shows the value that counts until you save, for example **In force: 100 points.**
3. **Discard changes** puts every field back to the values in force.
4. **Save changes** applies every change at once. When you changed the **Decay mode**, Atlas first asks you to confirm in **Change the decay mode**, because the new mode recalculates the scores of existing contributions.

Leaving the page with unsaved changes asks whether to discard them.

## When a change takes effect

| Change | Takes effect for |
| --- | --- |
| Points per severity | Alerts Atlas reads after the save. Existing contributions keep their points. |
| **Decay window** | Contributions added after the save. Existing contributions keep their expiry. |
| **Decay mode** | Every entity at once: Atlas recalculates all scores in the same save. |
| **Notable threshold** | Each entity the next time its score changes. The Risk page compares scores with the new threshold at once. |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open Atlas Settings | `settings:read` |
| See the risk scoring values | `risk:read` |
| Save or discard changes | `risk:manage` |

Without `risk:manage`, the section shows a **Read only** banner and the fields cannot be changed. When the tenant has risk switched off in **Feature switches**, the **Risk scoring** section is not listed. See [Change Atlas Settings](../data-management/settings.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Fix the highlighted values first.** | A value is not a whole number or is outside its range. | Correct the value named under the field. |
| **Nothing changed.** | Every value equals the value in force. | Change a value before you save. |
| **Someone saved risk scoring after you started. Discard and reapply your changes.** | A colleague saved while you were editing. | Select **Discard changes**, then make your changes again. |
| **Risk scoring is not available to you** | You may not see risk scoring. | Ask an administrator for `risk:read`. |

## Next steps

- [Triage entity risk](risk.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Change Atlas Settings](../data-management/settings.md)
