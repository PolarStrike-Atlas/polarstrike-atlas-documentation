---
description: "Create a behavioural baseline profile that learns each entity's normal event rate, flags statistical deviations and adds risk to the entity."
tags: [Baselines, UEBA, Risk, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a behavioural baseline

A baseline profile learns how many matching events each entity normally produces, such as failed logons per user, and flags an entity whose count in the current window deviates far from its own history. A deviation is a finding. Each finding adds risk points to the entity on the [Risk](risk.md) page, next to the risk that Detection Rule alerts add.

Open **Baselines** under **Security Operations** (`/atlas/baselines`). The page title is **Behavioural Baselines**.

<figure><picture><source srcset="../.gitbook/assets/atlas-baselines-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-baselines.png" alt="The Behavioural Baselines page with the Profiles and Findings tabs and the Create profile button"></picture><figcaption><p>Baseline profiles and their last run.</p></figcaption></figure>

## Before you begin

- `baselines:read` to view profiles and findings, `baselines:manage` to create, edit, enable, disable and delete them, `baselines:run` to run one now. See [Permissions](../reference/permissions.md).
- Telemetry in an Index, for example the `windows` Index of the Windows pack. See [Install a pack](../data-ingest/packs.md).
- An active service account with `discover:read`, and `service_accounts:read` and `service_accounts:delegate` to assign it. See the [Platform documentation](/docs/platform/README.md).
- Working knowledge of StrikeQL filters. See [Search](/docs/strikeql/reference/syntax/search.md).

## How a profile evaluates

On every evaluation, Atlas:

1. Counts matching events per entity value in each window of the training period (**Training days**), which ends where the current window starts.
2. Computes each entity's mean and standard deviation per window.
3. Counts the entity's events in the current window (**Window minutes**).
4. Skips entities with fewer events than **Minimum events**.
5. Computes the z-score: how many standard deviations the current count lies above the entity's mean.
6. Records a finding when the z-score reaches the **Z-score threshold**, and adds the profile's **Risk points** to the entity.

An entity with no training history is skipped unless **Evaluate entities with no training history** is on. The entity type on the Risk page is derived from the **Entity field**: a field containing `user` or `account` becomes `user`, `ip` becomes `ip`, `host` or `device` becomes `host`.

## Create a profile

1. Select **Create profile**. The **Create baseline profile** sheet opens.
2. Under **Profile identity**, enter the **Name** (up to 160 characters) and the **Entity field** in StrikeQL field syntax, for example `actor.user.name`. Add an optional **Description**.
3. Enter the **Index pattern**, for example `windows`.
4. Write the **StrikeQL filter** that selects the events to count. The editor validates it against the Index.
5. Under **Learning cadence**, set **Training days** (1 to 90, default 14), **Window minutes** (5 to 10,080, default 1440) and **Evaluate every** in minutes (5 to 1,440, default 60). The current window must fit inside the training period.
6. Under **Finding policy**, set the **Z-score threshold** (above 0, up to 100, default 3), **Minimum events** (default 5), **Risk points** (1 to 100, default 40) and the **Severity** (default **Medium**). Turn on **Evaluate entities with no training history** if a first appearance should count.
7. Select **Create profile**.

{% code title="Example | failed Windows logons per account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
```
{% endcode %}

With **Entity field** `actor.user.name`, **Index pattern** `windows` and the defaults, this profile flags an account whose failed logons in the last 24 hours are three or more standard deviations above its 14-day daily average.

## Assign the execution account and enable

A profile is created disabled. It needs an execution service account before it can run.

1. Select the profile to open it.
2. In **Execution service account**, select **Choose service account**.
3. Pick the account in **Service account**. Disabled or expired accounts cannot be selected.
4. Select **Save execution account**.
5. Select **Enable** (the power icon) on the row or in the sheet footer.

Scheduled and manual evaluations use the account's current Discover permissions. Atlas checks the account's state, expiry, realm membership and data access again before it publishes results. To change the account, disable the profile first. **Clear execution account** removes it.

## Run, edit and delete

| Action | Effect |
| --- | --- |
| **Run** | Evaluates the profile now. Disabled until an execution account is assigned. |
| **Enable** or **Disable** | Starts or stops scheduled evaluation. |
| **Edit** | Opens **Edit baseline profile**. Disable the profile first. |
| **Delete** | Deletes the profile and its findings history after confirmation. Disable the profile first. |

Select several disabled profiles and **Delete selected** to delete them together.

## Read findings

The **Findings** tab lists recent findings, newest first.

| Column | Shows |
| --- | --- |
| **When** | When the finding was recorded. |
| **Profile** | The profile that found it. |
| **Entity** | The entity type and value, for example `ip:203.0.113.45` for a profile on `src_endpoint.ip`. |
| **Observed** | Events in the current window. |
| **Baseline** | The entity's mean ± standard deviation per window. |
| **z-score** | The deviation in standard deviations, for example **4.2σ**. |
| **Risk** | The risk points added, for example **+40**. |

Filter by **Profile** and **Severity**. Select a finding to see **Expected mean**, **Standard deviation**, **Deviation** and **Risk contribution**. The added risk appears on the entity in [Risk](risk.md), weighted by the asset's business criticality when the entity is in the inventory. See [Assets and identities](../response/assets-and-identities.md).

## States

| Column | Value | Meaning |
| --- | --- | --- |
| **State** | `enabled` | Evaluated on its schedule. |
| **State** | `disabled` | Not evaluated. Edit and delete are allowed. |
| **Last run** | `ok: N entities, M findings` | The last evaluation completed. |
| **Last run** | `error` | The last evaluation failed. Hover the badge for the error. |

## Permissions

| Action | Permission |
| --- | --- |
| View profiles and findings | `baselines:read` |
| **Create profile**, **Edit**, **Delete**, **Enable**, **Disable** | `baselines:manage` |
| **Run** | `baselines:run` |
| Assign or clear the execution account | `baselines:manage`, `service_accounts:read` to list accounts, `service_accounts:delegate` on the account |

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| **Assign an execution service account first.** | The profile has no execution account. | Assign one in the profile sheet. |
| **Disable the profile before editing it.** | Enabled profiles cannot be edited or deleted. | Select **Disable**, then edit. |
| **Fix the StrikeQL errors before saving the profile.** | The filter has errors. | Correct the marked errors. |
| `VALIDATION_001`: the current window must fit inside the training window | **Window minutes** exceeds the training period. | Shorten the window or add training days. |
| `VALIDATION_001`: entity_field must use canonical StrikeQL catalog syntax | The entity field is not a valid field path. | Use a field such as `actor.user.name`. |
| `CONFLICT`: baseline profile changed; reload before editing | Someone changed the profile. | Reload the page. |
| `CONFLICT`: reload and disable the baseline profile before changing its execution identity | The profile is enabled or changed. | Disable it and reload. |
| **Reading service accounts requires service_accounts:read.** | You cannot list accounts. | Ask for `service_accounts:read`. |
| **No findings yet** | No entity has deviated past a threshold. | No action needed, or lower the threshold. |

## Migrate a profile to an anomaly Detection Rule

Open the profile and select **Preview migration**. Review the index selection, query, grouping field, training window and sensitivity. The preview identifies training windows or fields that the anomaly engine cannot represent.

An older profile may lack a compiler fingerprint or point to a rule with unverified provenance. Review the current interpretation and earlier rule reference, select the acknowledgement, then select **Create draft rule**. The resulting draft records the profile revision, the compiler binding and the earlier reference. Historical findings and risk contributions stay with the profile.

Open the new Detection Rule, submit its version for review and deploy the approved version through the normal Detection Rules workflow. A separate reviewer must approve it. A running profile retires after the equivalent approved anomaly version completes a scheduled evaluation in live mode under its execution identity. Staged signals and manual or backfill executions do not establish cutover. The profile's recorded status identifies the replacement rule and version.

## Next steps

- [Triage entity risk](risk.md)
- [Create a Detection Rule](detection-rules.md)
- [Assets and identities](../response/assets-and-identities.md)
- [Search events in Discover](../analytics/discover.md)
