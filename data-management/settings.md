---
description: "Change an Atlas settings domain through a versioned draft, simulation, approval and publication, restore an earlier version, and edit risk scoring."
tags: [Settings, Governance, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Change Atlas Settings

Atlas Settings holds Atlas's typed policies: feature switches, detection defaults, case grouping and response targets, source silence thresholds, Indexer limits and more. Every policy domain is versioned. A change is a draft that you simulate against your data, submit for approval, and publish. Earlier versions stay in history and can be restored. Risk scoring is the exception: it changes in place.

Open **Settings** in the **Settings** navigation group (`/atlas/settings`). The page title is **Atlas Settings**.

## Before you begin

- `settings:read` to open the page and read domains, versions and events. See [Permissions](../reference/permissions.md).
- `settings:edit` to start and save drafts and submit them; `settings:preview` to run a simulation; `settings:publish` to approve, reject and publish; `settings:restore` to draft a restore.
- For a domain that needs a separate approver, a second person with `settings:publish`.
- For **Risk scoring**, `risk:read` to view it and `risk:manage` to save it. See [Tune risk scoring](../security/risk-scoring.md).

## Find a section

The page has one list of sections on the left. **Risk scoring** comes first, then every Atlas policy domain. Under each name the list shows **Version N in force** or **Defaults in force**, and the state of an open version, for example **In review**. The address names the section on screen (`?domain=<key>`), so a link opens the same section.

| Domain | Key | What it controls | Rules |
| --- | --- | --- | --- |
| Feature switches | `atlas.features` | Which licensed Atlas features the realm uses: Hunts, SOAR, Risk, Baselines, Sigma, Reports, Cost and capacity, Received intelligence. All are on by default. | Approval, simulation |
| Detection | `atlas.detection` | Defaults for new Detection Rules, scheduler budget, gap and retry timing, alert and coverage notifications. | Approval, simulation |
| Cases | `atlas.incidents` | The response target of a case per priority, and what closing a case requires. | Approval, simulation |
| Vocabularies | `atlas.vocabularies` | Alert dispositions and case closure reasons analysts may record, including the realm's own codes. | Approval, simulation |
| Sources and collectors | `atlas.sources` | When collectors and pull sources count as silent, pull interval bounds, and what new journald and object-store sources do on cursor loss and overwrites. | Approval, simulation |
| Ingest limits and schema | `atlas.pipelines` | Fields per Index, bulk and request size limits, in-flight ingest and the free-disk guard on every Atlas Indexer. | Approval, simulation, staged rollout |
| Indexes and query workload | `atlas.indexes` | Index retention, query lanes, timeout, per-realm concurrency, job, result and search macro bounds on every Atlas Indexer. | Approval, separate approver, simulation, staged rollout |
| Content rollout | `atlas.content` | Default rings and promotion gate for pack rollouts, minimum soak, connector content upgrades. | Approval, simulation |
| Integrations and handoffs | `atlas.handoffs` | SOAR step deadline, webhook timeout and parallelism, dead-letter replay timeout, bounds of intelligence handed to Atlas. | Approval, simulation |
| Reports and delivery | `atlas.reports` | Recipients per report, render size, delivery retries, artifact retention. | Approval, simulation |
| Cost and capacity | `atlas.cost_governance` | When capacity forecasts are published, how monthly cost is projected, whether budgets notify. | Approval, simulation |
| AI assistance | `atlas.ai_assistance` | Which Atlas tools Vela may call, whether it may stage case proposals, and their bounds. | Approval, separate approver, simulation |

{% hint style="info" %}
Switching a feature off in **Feature switches** hides its pages and makes its API answer `403` with `ATLAS_FEATURE_DISABLED`. Its stored objects are kept, so switching it back on restores them. Switching Risk off also removes **Risk scoring** from the section list.
{% endhint %}

**Ingest limits and schema** and **Indexes and query workload** save their values into every active Atlas Indexer Policy. Indexers receive them when that policy publishes. See [Manage Indexers](indexers.md#set-ingest-limits).

## Read a domain

A domain has the tabs **Policy** and **History**, and **Rollout** and **Drift** when it rolls out to Indexers.

On **Policy**:

- **Status** shows **In force** (a version, or **The default values**), any version **Rolling out**, and the **Open version** with its state, when it was **Drafted** and from which version.
- The values follow in cards. Each card groups related fields, for example **Limits** or **Retries**. A number field shows its unit beside the box and its bounds below it, for example **1 to 1,440 minutes**. A field changed since the last save is marked.
- Without an open version, the values are read-only: **These are the values in force. Start a draft to change them.**

## Change a domain

1. Select the domain in the section list.
2. Select **Start a draft**, enter the **Reason for this change**, then select **Start draft**. The draft copies the values in force; nothing changes until a version is published.
3. Edit the values. As soon as anything differs, a bar sticks to the bottom of the page: **N unsaved changes**, with **Discard** and **Save draft**. **Save draft** stays disabled with **Give a reason for the change.** until the reason is filled in.
4. Select **Save draft**. **Validation** lists any errors and warnings, and **Changes from the values in force** lists each changed field with **In force** and **This version** values.
5. Select **Simulate**. The **Simulation** shows what the change would do against your data.
6. Select **Submit for approval**. The version moves to **In review**.
7. An approver selects **Approve**, or **Reject** with a reason. For a domain that needs a separate approver, the approver must be someone other than the drafter.
8. Select **Publish**. For a domain with a staged rollout, the **Rollout** tab advances the version to Indexers in stages.

If you change the values after a simulation, the simulation shows **Stale simulation**. Run it again before you submit. Select **Withdraw** to take back a submitted version.

### Example values

The **Sources and collectors** defaults: an HTTP collector is silent after 15 minutes without an accepted batch; a pull source is stalled after 3 missed intervals, never sooner than 5 minutes; pull intervals range from 30 seconds to 86,400 seconds, with 300 seconds for a new pull source.

## Version states

| State | Meaning |
| --- | --- |
| Draft | Being edited. Not in force. |
| In review | Submitted and waiting for approval. |
| Approved, not yet active | Approved and waiting for publication. |
| Rolling out | Publishing to Indexers in stages. |
| Rollout cancelled | The staged rollout was cancelled. |
| Active | The values in force. |
| Superseded | A later version replaced it. |
| Rejected | An approver closed it. The drafter can start a new draft. |
| Withdrawn | The submitter took it back. |

With no published version, the domain's defaults are in force.

## Restore an earlier version

1. Open the **History** tab. **Versions** lists every version with **Version**, **State**, **Reason**, **Fields changed**, **Drafted** and **Published**; **Events** records drafts, simulations, decisions and publications.
2. Select **Restore** on the version you want, enter a **Reason**, then select **Draft the restore**.

Restore drafts a new version with those values. It goes through the same validation, simulation, approval and publication. History is never edited.

## Check drift and rollouts

The **Drift** tab asks each target which version it runs, for domains that roll out to Indexers (**Ingest limits and schema**, **Indexes and query workload**). Select **Check targets** to ask again. When a target runs a different version, **Drift needs review** appears: select **Accept** to record the difference with a reason, or **Repair** to bring the target back to the version in force.

On the **Rollout** tab, use **Advance**, **Halt**, **Resume** or **Cancel rollout**, each with a reason.

## Edit risk scoring

**Risk scoring** is not a versioned domain. It holds **Notables and decay** and **Points per alert severity**, and a save applies at once, with no draft, simulation, approval or history. Change a value and save with the bar at the bottom of the page. See [Tune risk scoring](../security/risk-scoring.md).

## Permissions

| Action | Permission |
| --- | --- |
| Open Atlas Settings, read versions and events | `settings:read` |
| Start, save and submit a draft; withdraw | `settings:edit` |
| Simulate | `settings:preview` |
| Approve, reject, publish, control a rollout | `settings:publish` |
| Draft a restore | `settings:restore` |
| View and save **Risk scoring** | `risk:read`, `risk:manage` |

## Troubleshooting

| Message or code | Cause | What to do |
| --- | --- | --- |
| **Stale simulation** | Values changed after the simulation. | Select **Simulate** again. |
| **Give a reason for the change.** | The draft has no reason. | Enter the **Reason for this change**. |
| `WRONG_SHAPE` | The values do not match the domain's schema. | Correct the highlighted fields. |
| `INTERVAL_BOUNDS` | In **Sources and collectors**, the shortest pull interval exceeds the longest. | Make the shortest at most the longest. |
| `DEFAULT_OUTSIDE_BOUNDS` | In **Sources and collectors**, the default pull interval lies outside the shortest and longest. | Make shortest ≤ default ≤ longest. |
| `ATLAS_FEATURE_DISABLED` | A page or API call belongs to a feature switched off in **Feature switches**. | Switch the feature on, or ask an administrator. |
| Approve is refused | The domain needs a separate approver and you drafted the version. | Ask another person with `settings:publish`. |

## Next steps

- [Track cost and capacity](cost-and-capacity.md)
- [Manage Indexers](indexers.md)
- [Configure sources](../data-ingest/sources.md)
- [Manage cases](../security/cases.md)
