---
description: "See how Atlas adds up risk per user, host and address, triage the notables raised when an entity crosses the threshold, review what added the points and hand a notable to a case."
tags: [Risk, Notables, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Triage entity risk

Atlas adds up risk for each entity, such as a user, a host or an IP address, from the alerts and baseline findings that name it. When an entity's score reaches the realm's threshold, Atlas raises a risk notable: one item to triage instead of many separate alerts.

| You want to | Read |
| --- | --- |
| Understand where the points come from | [How risk adds up](#how-risk-adds-up) |
| Work the notables that need someone | [Work the notables](#work-the-notables) |
| Find a user, host or address | [Find an entity](#find-an-entity) |
| See why an entity scored | [See why an entity scored](#see-why-an-entity-scored) |
| Accept or suppress what added points | [Review a contribution](#review-a-contribution) |
| Keep the investigation | [Add a notable to a case](#add-a-notable-to-a-case) |
| Raise or lower a score yourself | [Add a manual risk contribution](add-risk-contribution.md) |

Open **Security Operations**, then **Risk**.

## How risk adds up

Each time an alert or a baseline finding names an entity, Atlas adds a contribution to that entity. By default an alert adds these points:

| Alert severity | Points |
| --- | --- |
| **Info** | 5 |
| **Low** | 20 |
| **Medium** | 40 |
| **High** | 70 |
| **Critical** | 100 |

A baseline finding adds the risk points its profile sets. See [Create a behavioural baseline](baselines.md).

When the entity is in the asset and identity inventory, its business criticality weights the points: **low** halves them, **medium** keeps them, **high** adds half again and **critical** doubles them. See [Manage assets and identities](../response/assets-and-identities.md).

Only alerts that name an entity add risk. Threshold, New terms, Sequence, Correlation and Anomaly rules name the user, host or address they group by. A plain Query rule names none, so its alerts add no risk. See [Create a Detection Rule](detection-rules.md).

An entity is a user, a host, an IP address, a process, a URL or domain, a file hash or a session. Atlas reads this from the field's name, part by part: `user.name`, `TargetUserName` and `actor.user.email` name a user, `source.ip` and `IpAddress` an address. An alert grouped by a field that names none of these, such as `metadata.rule_id` or `file.path`, adds no risk. A rule ID or a file path is not something at risk.

An entity's score is the sum of its contributions that still count. A contribution stops counting when it expires (after 14 days by default), when an analyst suppresses it, or when the analyst who added it by hand withdraws it. So scores fall again as time passes. An entity has one notable at a time: while its notable is open or acknowledged, Atlas raises no new one for it. To change the points, the threshold or how long contributions count, see [Tune risk scoring](risk-scoring.md).

## Work the notables

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-notables-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-notables.webp" alt="The Notables tab of Risk with the Status filter and three notables, each with its score against the threshold, and the actions of the first notable"></picture><figcaption><p>Risk notables</p></figcaption></figure>

1. **Notables** lists the notables Atlas raised, newest first. **Entities** lists every entity that has risk. See [Find an entity](#find-an-entity).
2. **Status** shows only notables that are **Open**, **Acknowledged** or **Closed**.
3. **Risk.** The entity's score when the notable was raised, against the threshold at that time, for example **140 / 100**.
4. Select a notable to open its actions. **Add to case** puts the notable into a new or an existing case. See [Add a notable to a case](#add-a-notable-to-a-case).
5. **Open entity risk** shows why the entity scored. See [See why an entity scored](#see-why-an-entity-scored).
6. **Acknowledge** tells the team you are working on it. It is offered while the notable is open.
7. **Close** finishes the notable after you confirm. The entity keeps its score and its contributions.

**Search notables** finds a notable by the entity or its summary.

To work a notable:

1. Choose **Status**, **Open**.
2. Select the notable you take, then **Acknowledge**.
3. Select it again, then **Open entity risk**, and read what added the points. Investigate the alerts behind them in [Investigate and close an alert](alerts.md).
4. To keep the investigation, select **Add to case**.
5. Select **Close**, then **Close notable**.

The **Summary** column says, in one line, which entity reached which score across how many detections, and **Raised** says when. A closed notable offers only **Open entity risk**. The list shows up to 200 notables. When some alerts could not be tied to any entity, a **Some alerts add no risk** banner says how many and offers **Review alerts**.

## Find an entity

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-entities-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-entities.webp" alt="The Entities tab of Risk listing users, hosts and addresses with their score against the threshold, their contribution count and when they were last seen"></picture><figcaption><p>Entities with risk</p></figcaption></figure>

1. **Entity type** shows only users, hosts, IP addresses or another type.
2. **Risk.** The current score against the realm's threshold. It turns red at the threshold and stands out from half of it.
3. **Contributions.** How many contributions the entity has.
4. Select a row to see why the entity scored. See [See why an entity scored](#see-why-an-entity-scored).

The highest score comes first. Search by the entity's name, address or the values it was seen as with **Search entities**. **Entity type** lists only the types present in the list. When the entity already belongs to a case, its risk sheet offers **Open case for** the entity under **More actions**. The list shows up to 200 entities.

| Type | What it is |
| --- | --- |
| **user** | An account name. |
| **ip** | An IP address. |
| **host** | A host name. |
| **process**, **url**, **session** | A process, a web address or a sign-in session the rule grouped by. |
| **other** | Any other value a rule grouped by. |

## See why an entity scored

Select an entity on **Entities**, or **Open entity risk** on a notable. The entity's risk sheet opens.

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-entity-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-entity.webp" alt="The risk sheet of an IP address with its type, score and contribution count, its ATT&CK tactics, its open notable and the Add contribution button"></picture><figcaption><p>Why an entity scored</p></figcaption></figure>

1. **Risk.** The entity's type, its current score, how many contributions it has and **Seen as**: each field and value that named it in an alert, for example `source.ip = 203.0.113.45`.
2. **ATT&CK context.** The MITRE ATT&CK tactics of the alerts that add to its risk.
3. **Notables.** The entity's notables with their status, summary and the scoring version in force when each was raised.
4. **Add contribution** raises or lowers the score by hand. See [Add a manual risk contribution](add-risk-contribution.md).

Scroll down to see what added the points.

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-contributions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-contributions.webp" alt="The Contributions list of an entity's risk sheet with a manual, a detection and a baseline contribution, each with its points, reason, source and the Accept, Suppress and Withdraw buttons"></picture><figcaption><p>What added the points</p></figcaption></figure>

1. **Contributions.** Every contribution to the entity.
2. The points the contribution adds, its reason, the alert field it was read from with **Open the alert**, then where it came from (**detection**, **baseline** or **manual**), its severity, when it happened and when it expires.
3. **Withdraw contribution** removes a contribution an analyst added by hand. See [Add a manual risk contribution](add-risk-contribution.md#withdraw-a-contribution).
4. **Base**, **Recorded** and **Effective.** The points before weighting, after weighting by business criticality, and what still counts now. With **Decrease evenly until expiry**, **Effective** falls over time. The scoring version under it tells you which settings counted the points.
5. **Accept contribution** records that you reviewed it and that it stands. See [Review a contribution](#review-a-contribution).
6. **Suppress contribution** stops its points from counting until a date you choose.

A reviewed contribution shows its decision, the reason and, for a suppression, when it ends. A suppressed or withdrawn contribution offers no more buttons.

## Review a contribution

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-suppress-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-suppress.webp" alt="The Suppress contribution sheet naming the contribution, with the Decision reason and Suppress until fields"></picture><figcaption><p>Suppress a contribution</p></figcaption></figure>

1. The contribution you are reviewing. The line under it says where it came from, the entity and its points.
2. **Decision reason.** Why you decide this. It stays with the contribution.
3. **Suppress until (local time).** When the points count again. Choose a time within the next 30 days.
4. **Suppress contribution** records the decision. The entity's score drops at once.

**Accept contribution** opens the same sheet without the date: the points keep counting, and the contribution shows that someone reviewed it. When a suppression ends, the points count again and the entity can raise a new notable.

Suppress a contribution when the activity behind it is understood and should not push the entity towards a notable for now, for example during an approved test. To stop a rule from alerting on that activity at all, add an exception to the rule. See [Tune a Detection Rule](detection-rule-tuning.md).

## Add a notable to a case

<figure><picture><source srcset="../.gitbook/assets/atlas-security-risk-add-to-case-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-risk-add-to-case.webp" alt="The Add risk notable to a case sheet with the New case and Existing case tabs, the case title, the description that holds the notable as evidence, severity and priority, and Open case"></picture><figcaption><p>Add a notable to a case</p></figcaption></figure>

1. **New case** opens a case for this entity. **Existing case** adds the notable to a case you already have.
2. **Case title.** It starts as **Investigate risk:** followed by the entity.
3. **Description.** It starts with the notable as evidence: the entity, its score against the threshold, the summary, the ATT&CK tactics and the scoring version. Change it as you like.
4. **Severity** and **Priority** of the new case.
5. **Open case** opens the case, tagged **risk**. On **Existing case**, choose the case, add an optional **Analyst note**, then select **Add to case**: the evidence is added to the case as a note.

A message confirms the case with a **View case** link. See [Manage cases](cases.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See **Risk** in the navigation | `alerts:read` |
| See entities, notables and contributions | `risk:read` |
| Acknowledge or close a notable, accept a contribution | `risk:triage` |
| Suppress a contribution | `detection_rules:approve` |
| Add or withdraw a manual contribution | `risk:contribute` |
| Add a notable to a new case | `cases:read` and `cases:create` |
| Add a notable to an existing case | `cases:read` and `cases:update` |
| Change risk scoring | `risk:manage` |

A button you may not use stays visible and says which permission it needs when you point at it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No entity risk yet** | No alert or baseline finding has named an entity. | Enable Threshold or other entity-grouped rules, or create a baseline profile. |
| **No risk notables** | No entity has reached the threshold. | Nothing to do. The message says the threshold in force. |
| An entity never scores although its alerts fire | Its alerts come from Query rules, which name no entity. | Use a rule type that groups by the entity, such as a Threshold rule on the source address. |
| **Some alerts add no risk** | Atlas could not tie those alerts to an entity, even after retrying. | Select **Review alerts**, and check that the rules group by a field the events carry. |
| **Record the reason for this decision.** | A review needs a reason. | Fill in **Decision reason**. |
| **Choose an expiry within the next 30 days.** | A suppression must end within 30 days. | Pick an earlier **Suppress until** time. |
| Your review was refused because the contribution changed | Someone reviewed or withdrew it after your sheet opened. | Close the sheet, open the entity again and review the current contribution. |

## Next steps

- [Tune risk scoring](risk-scoring.md)
- [Add a manual risk contribution](add-risk-contribution.md)
- [Create a behavioural baseline](baselines.md)
- [Manage cases](cases.md)
- [Manage assets and identities](../response/assets-and-identities.md)
