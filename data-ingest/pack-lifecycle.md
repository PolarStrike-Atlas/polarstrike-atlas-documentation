---
description: "Change an installed pack's configuration, upgrade it, roll it back, stage its Detection Rules in rings, read its health, and uninstall it."
tags: [Packs, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Upgrade, roll back or remove a pack

After a pack is installed, it manages its content: inputs, pipeline, Data View, Detection Rules, dashboards, reports, lookups and macros. You change that content by changing the pack. Every change is a revision you can preview first and roll back later.

Open **Packs** under **Data Ingest** (`/atlas/packs`) and select the **Installed** tab.

## Before you begin

- The pack is installed. See [Install a pack](packs.md).
- `packs:read` to view installed packs, health, revisions and rollouts; `packs:manage` to configure, upgrade, roll back, stage or halt a rollout and uninstall. See [Permissions](../reference/permissions.md).
- For an archive upgrade: the archive URL and its SHA-256 digest, and a trusted publisher if your realm requires signatures. See [Install a pack](packs.md).

## Configure, upgrade or roll back

Open the **Installed** tab and select a pack. The detail sheet has the tabs **Overview**, **Revisions**, **Health** and **Rollout**.

Every change follows the same three steps: choose the change, preview the plan, apply it. The preview lists each asset as **Added**, **Unchanged**, **Updated**, **Conflict**, **Removed by publisher** or **Removed locally**. Resolve every **Conflict** before you apply.

### Change parameters or input switches

1. Select **Configure**.
2. Change parameters or switch inputs on or off under **Input switches**.
3. Select **Preview changes**, review the plan, then select **Apply configuration**.

### Upgrade to a newer version

When the catalog holds a newer release, the card shows **Update available** with the installed version.

1. Open the pack and select **Upgrade to** followed by the new version.
2. Choose the **Version source**. For a catalog release, Atlas uses the built-in package. For an archive, choose **Reviewed archive at an HTTPS URL** and enter the **Archive URL** and **Archive SHA-256**.
3. If the new version needs values, fill in **Parameters to supply** and select **Preview with these values**.
4. Optional: select **Enable the Detection Rules this version adds and recommends**.
5. Select **Preview upgrade**, review the plan, then select **Apply upgrade to v** followed by the version.

Local tuning is kept or offered as a decision in the plan. Upgrading never moves the installed placement or collector Node policy unless you choose new ones.

For retained report schedules, review **Analytics** → **Reports** after the upgrade. Check the original schedule's recipients and approval state, and preview its updated output before the next delivery. See [After installing or upgrading a pack](../analytics/scheduled-reports.md#after-installing-or-upgrading-a-pack).

### Roll back to an earlier revision

1. Open the **Revisions** tab. Each install, upgrade, configuration and rollback is a revision with its receipts.
2. Select **Roll back** on the revision you want.
3. Enter the **Reason (recorded with the revision)**. A rollback without a reason is refused.
4. Select **Preview rollback**, then **Roll back to revision** followed by the number.

## Stage Detection Rules in rings

A pack's Detection Rules can be enabled gradually instead of all at once.

1. Open the installed pack and select the **Rollout** tab, then **Stage rules**.
2. Under **Rings**, select **Add ring** for each stage and name it. Rings enable in order.
3. Under **Rule assignment**, place each rule in a ring, or select **Assign all to the last ring**.
4. Set the **Promotion gate**: **Minimum soak (minutes)**, **Tolerated failed executions per rule**, **Alerts per rule limit (optional)**, **Require an execution** and **Require live data**.
5. Select **Start rollout**.

The panel shows the current ring, the **Gate evaluation** for every Detection Rule and the **History** of starts, promotions and halts. Select **Halt** to stop a rollout. A halted rollout cannot be resumed; stage the rules again to continue.

| Rollout state | Meaning |
| --- | --- |
| None | No staged rollout exists for this pack. |
| Active | A ring is enabled and the next promotion waits for the gate. |
| Completed | Every ring is enabled. |
| Halted | An operator stopped the rollout. No further ring starts. |

## Read pack health

The **Health** tab evaluates each installed asset and each input.

| Health | Asset meaning | Input meaning |
| --- | --- | --- |
| Healthy | A dashboard, Data View, lookup, macro or Index exists, or a Detection Rule completed its executions in the last 24 hours without an error. | The Nodes that run the input collected a record for it in the last 24 hours. |
| Degraded | Some Detection Rule executions in the last 24 hours failed, a recorded asset is missing, or a running Indexer listener drops malformed frames. | Some of the Nodes that run the input report a failure for it, or its Indexer listener drops malformed frames. |
| Failing | Every Detection Rule execution in the last 24 hours failed, the asset failed to materialize, or an Indexer cannot start the listener. | Every Node that runs the input reports a failure for it, or an Indexer cannot start its listener. |
| Silent | A Detection Rule is enabled but recorded no execution in the last 24 hours. | The input runs, but no record was collected for it in the last 24 hours. |
| Disabled | The asset is disabled or retired. | The input is switched off in the pack, or in its collector Node Policy on every Node that reports it. |
| Not evaluated | Atlas has no runtime evidence yet. | No Node reports the input yet, its Nodes sent no telemetry in the last 3 minutes, or Node telemetry is unavailable. |

Each input is judged by its own evidence, not by its Index. A collector input reads what its Nodes report for that input: records collected since the input started, the time of the last record, and any read, checkpoint or delivery failure. The Windows pack writes every channel to the `windows` Index, so a **Sysmon** input on hosts without Sysmon shows **Silent** while the **Security** input shows **Healthy**. The input summary names the number of Nodes and the failure code a Node reports.

An input that runs on the Indexers (a syslog listener) shows **Failing** when an Indexer cannot start its listener, with the Indexer's code, the number of attempts and the reason, for example `INDEXER_INPUT_BIND_FAILED` when another process holds the port. The **Indexer listener** asset shows the same failure. A listener that starts reports no record count of its own, so its input falls back to record arrival in its Index, and the summary says that the Index can also receive other sources. Select **Refresh pack health** to evaluate again.

## Uninstall a pack

1. Select the pack on the **Installed** tab and select **Uninstall**.
2. Read the removal impact: **Dependents** (content outside the pack that refers to it), **Removed** (assets deleted with the pack), **Kept** (assets that stay) and **Data** (Indexes the pack routes data into).
3. Select **Uninstall** to confirm.

If **Removal is blocked** appears, another pack depends on this one, or a report schedule or Detection Rule outside the pack uses its content. Remove the dependency first. Data already indexed stays in its Index; the Index follows its own retention.

{% hint style="warning" %}
Uninstalling removes the pack's inputs, so collection from those sources stops. Detection Rules from the pack stop producing alerts.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| View installed packs, revisions, health and rollouts | `packs:read` |
| Configure, upgrade, roll back, uninstall | `packs:manage` |
| Stage, promote or halt a rule rollout | `packs:manage` |

A user with only `packs:read` sees every control, with a tooltip **You have read-only access to packs.**

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `PACK_REQUIRED_BY_DEPENDENTS` | Another installed pack depends on this one. | Uninstall the dependent pack first. |
| `PACK_CONFLICT_UNRESOLVED` | The plan contains a **Conflict**. | Choose a resolution for every conflict, then apply. |
| `PACK_PLAN_CHANGED` | The installation changed after the preview. | Select **Preview again**. |
| `PACK_ROLLBACK_REASON_REQUIRED` | A rollback has no reason. | Enter the reason. |
| `PACK_ROLLOUT_ACTIVE` | A rollout is already active. | Halt it or let it complete. |
| `PACK_ROLLOUT_GATE_NOT_MET` | The promotion gate is not met. | Wait for the soak, or force the promotion with a reason. |
| `PACK_ROLLOUT_REASON_REQUIRED` | A forced promotion or halt has no reason. | Enter the reason. |
| `PACK_REVISION_CURRENT` | The chosen revision is already current. | Choose an earlier revision. |
| `PACK_REVISION_NOT_RETAINED` | The revision's archive is no longer retained. | Upgrade or configure from the current revision instead. |
| `PACK_RULE_EXECUTION_ACCOUNT_REQUIRED` | Enabling the pack's Detection Rules needs an execution account. | Choose the execution account in the change sheet. |
| `INDEXER_INPUT_BIND_FAILED` (on the **Health** tab) | An Indexer cannot bind the listener's port, usually because another process on the Indexer host holds it. The Indexer retries on every configuration refresh. | Free the port on the Indexer host, or set another **Listen port** with **Configure**. See [Indexers](../data-management/indexers.md). |

| Limit | Value |
| --- | --- |
| Rings in a staged rollout | 16 |
| Change note | 4,096 bytes |

## Next steps

- [Install a pack](packs.md)
- [Detection Rules](../security/detection-rules.md)
- [Dashboards](../analytics/dashboards.md)
- [Configure sources](sources.md)
