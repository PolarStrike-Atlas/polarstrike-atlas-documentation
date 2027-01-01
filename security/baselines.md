---
description: "Create a behavioural baseline profile that learns each entity's normal event rate, flags statistical deviations as findings and adds risk to the entity."
tags: [Baselines, UEBA, Risk, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Create a behavioural baseline

A baseline profile learns how many matching events each entity normally produces, such as failed logons per account, and flags an entity whose count in the current window is far above its own history. Each such deviation is a finding, and adds risk points to the entity on [Risk](risk.md), next to the risk that Detection Rule alerts add.

| You want to | Read |
| --- | --- |
| See your profiles and how they last ran | [Read the profiles](#read-the-profiles) |
| Learn how a profile decides | [How a profile evaluates](#how-a-profile-evaluates) |
| Create a profile | [Create a profile](#create-a-profile) |
| Set how a profile learns and what a finding adds | [Set the cadence and the finding policy](#set-the-cadence-and-the-finding-policy) |
| Let a profile run | [Enable a profile](#enable-a-profile) |
| See which entities deviated | [Read findings](#read-findings) |
| Move a profile to a Detection Rule | [Migrate a profile to an anomaly Detection Rule](#migrate-a-profile-to-an-anomaly-detection-rule) |

Open **Security Operations**, then **Baselines**. The page is called **Behavioural Baselines**.

## Read the profiles

<figure><picture><source srcset="../.gitbook/assets/atlas-security-baselines-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-baselines-list.webp" alt="The Profiles tab of Behavioural Baselines with Create profile, the Severity and Last run filters, and profiles with their entity, filter, threshold, severity, state and last run"></picture><figcaption><p>Baseline profiles</p></figcaption></figure>

1. **Profiles** lists the profiles. **Findings** lists what they found. See [Read findings](#read-findings).
2. **Create profile** opens the profile sheet. See [Create a profile](#create-a-profile).
3. **Severity** shows only the profiles of the severities you choose.
4. **Last run** shows only the profiles whose last evaluation ended the way you choose.
5. **Threshold.** How far above its mean an entity's count must be to make a finding, in standard deviations.
6. **Last run.** How the last evaluation ended: **Pending** before the first one, then for example **Ok: 38 Entities, 2 Findings**. A failed evaluation reads **Error**: point at it to read the cause.

In **State**, **Enabled** profiles are evaluated on their schedule. **Disabled** profiles are not, and only they can be edited or deleted. **Search profiles** finds a profile by its name, entity field or filter. To delete several disabled profiles, select them and choose **Delete selected**.

## How a profile evaluates

On every evaluation, Atlas:

1. Counts the matching events of each entity in each window of the training period, which ends where the current window starts.
2. Works out each entity's mean and standard deviation per window.
3. Counts the entity's events in the current window.
4. Skips an entity with fewer events than **Minimum events**.
5. Works out how many standard deviations the current count lies above the entity's mean.
6. Records a finding when that reaches the **Z-score threshold**, and adds the profile's **Risk points** to the entity.

An entity with no training history is skipped, unless **Evaluate entities with no training history** is on. The entity type on Risk follows from the **Entity field**: a field with `user` or `account` in its name gives a user, `ip` an address, and `host` or `device` a host.

## Create a profile

<figure><picture><source srcset="../.gitbook/assets/atlas-security-baselines-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-baselines-create.webp" alt="The Create baseline profile sheet with the name, entity field, Index pattern and StrikeQL filter of a new profile"></picture><figcaption><p>Create a baseline profile</p></figcaption></figure>

Select **Create profile**, then:

1. **Name.** What the profile learns, up to 160 characters. Add a **Description** of why a deviation matters.
2. **Entity field.** The field whose values are the entities, for example `actor.user.name`.
3. **Index pattern.** The Indexes the profile reads, for example `windows`.
4. **StrikeQL filter.** The events to count. It starts as `*`, every event. The editor checks the filter as you type and marks what it cannot read.

## Set the cadence and the finding policy

<figure><picture><source srcset="../.gitbook/assets/atlas-security-baselines-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-baselines-policy.webp" alt="The Learning cadence and Finding policy of a new baseline profile with the training days, the z-score threshold, the risk points, the option for entities with no history and Create profile"></picture><figcaption><p>Learning cadence and finding policy</p></figcaption></figure>

Lower in the same sheet:

1. **Training days.** How much history sets the normal rate, from 1 to 90 days. It starts at 14. Beside it, **Window minutes** is the current window, from 5 minutes to 7 days (1,440 by default), and **Evaluate every** is how often the profile runs, from 5 minutes to 24 hours (60 by default). The current window must fit inside the training period.
2. **Z-score threshold.** How many standard deviations above the mean make a finding, up to 100. It starts at 3. **Minimum events** skips quieter entities, 5 by default.
3. **Risk points.** What each finding adds to the entity's risk, from 1 to 100. It starts at 40. Choose the **Severity** beside it.
4. **Evaluate entities with no training history.** Off by default, so an entity with no events in the training period is skipped. Turn it on to evaluate those entities too.
5. **Create profile** saves the profile, disabled.

{% code title="Windows Data View | failed logons per account" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4625"
```
{% endcode %}

With **Entity field** `actor.user.name`, **Index pattern** `windows` and the defaults, this profile flags an account whose failed logons in the last 24 hours are three or more standard deviations above its daily average of the last 14 days.

## Enable a profile

<figure><picture><source srcset="../.gitbook/assets/atlas-security-baselines-profile-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-baselines-profile.webp" alt="A baseline profile open in its sheet with its learning cadence, finding policy and definition with who approved its access, and the Run and More actions buttons"></picture><figcaption><p>A baseline profile</p></figcaption></figure>

Select a profile to open it. Its **Definition** at the top holds the status, entity field, Index pattern, severity, last run, revision and **Reads with**, which shows whose Discover access the profile reads with. Its **Filter** is below. Further down:

1. **Learning cadence.** The training window, the observation window and the evaluation interval.
2. **Finding policy.** The threshold, the minimum events, the risk added and how entities with no history are treated.
3. **Run** evaluates the profile now, reading with your own Discover access.
4. **More actions** offers **Enable** or **Disable**, **Edit** and **Delete**.

To let the profile run on its schedule, open **More actions** and select **Enable**. Enabling approves this revision of the profile to read with your Discover access, the way Detection Rules and reports do. It needs no service account. The approval carries your name, but it is not your sign-in: the profile keeps running if your account is disabled later.

The approval covers this revision. Editing the profile needs it disabled, and enabling it again approves the new revision. Scheduled evaluations also stop when an administrator deletes a role the approval uses, or changes that role so it could allow more than before. Then disable the profile and enable it again to approve it with your access. Atlas checks the access again before it records any finding.

## Read findings

<figure><picture><source srcset="../.gitbook/assets/atlas-security-baselines-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-baselines-findings.webp" alt="The Findings tab of Behavioural Baselines with the Profile and Severity filters and findings with the entity, the events observed, its baseline, the deviation and the risk added"></picture><figcaption><p>Baseline findings</p></figcaption></figure>

The newest findings come first. **Search findings** finds an entity, or a profile by its name, among all of them.

1. **Profile** shows only the findings of one profile. **Severity** filters by the profile's severity.
2. **Entity.** The entity type and value, for example `ip:203.0.113.45` for a profile on `src_endpoint.ip`.
3. **Observed.** The entity's events in the current window.
4. **Baseline.** The entity's mean and standard deviation per window. Point at it to read both.
5. **Deviation.** How many standard deviations above the mean the count was, for example **4.2σ**.
6. **Risk.** The risk points the finding added, for example **+40**.

The added risk shows on the entity in [Risk](risk.md), weighted by the business criticality of the host or account when it is in the inventory. See [Manage assets and identities](../response/assets-and-identities.md).

## Migrate a profile to an anomaly Detection Rule

An **Anomaly** Detection Rule does what a profile does, with versions, review and the rest of the Detection Rule tools.

1. Open the profile and select **Preview migration** under **Anomaly detection rule**.
2. Read what the rule would use: **Draft rule**, **Indexes**, **Group by**, **Schedule**, **Sensitivity** and the query. The preview names anything the anomaly rule cannot represent.
3. Select **Create draft rule**. When the preview asks for it, first tick **I looked at this rule and at the earlier rule that the profile names. A new draft is made beside it.**
4. Open the new Detection Rule, submit its version for review and deploy the approved version. See [Review and deploy a Detection Rule version](detection-rule-details.md).

The profile keeps running until the deployed anomaly version completes a scheduled evaluation, then disables itself. Its findings and the risk they added stay with the profile.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See profiles and findings | `baselines:read` |
| **Create profile**, **Edit**, **Delete**, **Disable** | `baselines:manage` |
| **Run** | `baselines:run`, and Discover access in this tenant |
| **Enable** | `baselines:manage`, and Discover access in this tenant, which the profile then reads with |
| **Create draft rule** | `baselines:manage`, `detection_rules:read` and `detection_rules:manage` |

A button you may not use stays visible and says why when you point at it, for example **Requires baselines:manage.**

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enabling a baseline profile approves it to read with your Discover access, which you do not have in this tenant.** | You may manage profiles but not read events in Discover. | Ask an administrator for Discover access, or have someone who has it enable the profile. |
| **This baseline profile's approved data access is missing or has changed.** | An administrator deleted or widened a role its approval uses. | Open **More actions**, select **Disable**, then **Enable**. |
| **Disable the profile before editing it.** | An enabled profile cannot be edited or deleted. | Select **Disable** in **More actions**, then edit. |
| **Fix the StrikeQL errors before saving the profile.** | The filter has errors. | Correct the marked errors. |
| **The observation window must fit inside the training window** | **Window minutes** is longer than the training period. | Shorten the window, or add training days. |
| **Last run** reads **Error** | The last evaluation failed. | Point at it to read the cause, fix it, then select **Run**. |
| The profile changed while you edited it | Someone else saved it first. | Reload the page and edit again. |

## Next steps

- [Triage entity risk](risk.md)
- [Create a Detection Rule](detection-rules.md)
- [Manage assets and identities](../response/assets-and-identities.md)
- [Search events in Discover](../analytics/discover.md)
