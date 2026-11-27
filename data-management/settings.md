---
description: "Change an Atlas settings domain through a versioned draft, simulation, approval and publication, and restore an earlier version."
tags: [Settings, Governance, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Change Atlas Settings

Atlas Settings holds Atlas's typed policies: feature switches, detection defaults, incident grouping, source silence thresholds, Indexer limits and more. Every domain is versioned. A change is a draft that you simulate against your data, submit for approval, and publish. Earlier versions stay in history and can be restored.

Open **Settings** under **Data Management** (`/atlas/settings`). The page title is **Atlas Settings**. It has two tabs: **Policy** holds the versioned domains this page describes, and **Risk scoring** holds the realm's risk configuration. See [Tune risk scoring](../security/risk-scoring.md).

## Before you begin

- `settings:read` to open the page and read domains, versions and events. See [Permissions](../reference/permissions.md).
- `settings:edit` to start and save drafts and submit them; `settings:preview` to run a simulation; `settings:publish` to approve, reject and publish; `settings:restore` to draft a restore.
- For a domain marked **Separate approver**, a second person with `settings:publish`.
- For the **Risk scoring** tab, `risk:read` to view it and `risk:manage` to save it. See [Tune risk scoring](../security/risk-scoring.md).

## Settings domains

On the **Policy** tab, the left list, **Settings domains**, shows every Atlas domain. Badges show the rules each domain follows.

| Domain | Key | What it controls | Rules |
| --- | --- | --- | --- |
| Feature switches | `atlas.features` | Which licensed Atlas features the realm uses: Hunts, SOAR, Risk, Baselines, Sigma, Reports, Cost and capacity, Received intelligence. All are on by default. | Approval required, Simulation required |
| Detection | `atlas.detection` | Defaults for new Detection Rules, scheduler budget, gap and retry timing, alert and coverage notifications. | Approval required, Simulation required |
| Incidents | `atlas.incidents` | How alerts group into incidents, when one alert becomes an incident, response targets per severity, what closing a case requires. | Approval required, Simulation required |
| Vocabularies | `atlas.vocabularies` | Alert and incident dispositions, proposal rejection reasons and case closure reasons analysts may record. | Approval required, Simulation required |
| Sources and collectors | `atlas.sources` | When collectors and pull sources count as silent, pull interval bounds, journald and object store defaults. | Approval required, Simulation required |
| Ingest limits and schema | `atlas.pipelines` | Fields per Index, bulk and request size limits, in-flight ingest, free-disk guard on every Atlas Indexer. | Approval required, Simulation required, Staged rollout |
| Indexes and query workload | `atlas.indexes` | Index retention, query lanes, timeout, per-realm concurrency, job, result and search macro bounds on every Atlas Indexer. | Approval required, Separate approver, Simulation required, Staged rollout |
| Content rollout | `atlas.content` | Default rings and promotion gate for pack rollouts, minimum soak, connector content upgrades. | Approval required, Simulation required |
| Integrations and handoffs | `atlas.handoffs` | SOAR step deadline, webhook timeout and parallelism, dead-letter replay timeout, bounds of intelligence handed to Atlas. | Approval required, Simulation required |
| Reports and delivery | `atlas.reports` | Recipients per report, render size, delivery retries, artifact retention. | Approval required, Simulation required |
| Cost and capacity | `atlas.cost_governance` | When capacity forecasts are published, how monthly cost is projected, whether budgets notify. | Approval required, Simulation required |
| AI assistance | `atlas.ai_assistance` | Which Atlas tools Vela may call, whether it may stage incident proposals, and their bounds. | Approval required, Separate approver, Simulation required |

{% hint style="info" %}
Switching a feature off in **Feature switches** hides its pages and makes its API answer `403` with `ATLAS_FEATURE_DISABLED`. Its stored objects are kept, so switching it back on restores them.
{% endhint %}

### Example values

The **Sources and collectors** defaults: an HTTP collector is silent after 15 minutes without an accepted batch; a pull source is stalled after 3 missed intervals, never sooner than 5 minutes; pull intervals range from 30 seconds to 86,400 seconds, with 300 seconds for a new pull source.

## Change a domain

1. On the **Policy** tab, select the domain in **Settings domains**. The domain's own **Policy** tab shows the values in force.
2. Select **Start a draft**, then **Start draft**. The draft copies the values in force; nothing changes until a version is published.
3. Edit the **Values** and enter the **Reason for this change**. Select **Save draft**.
4. Select **Simulate**. The **Simulation** shows what the change would do against your data. **Changes from the values in force** lists each changed field with **In force** and **This version** values.
5. Select **Submit for approval**. The version moves to **In review**.
6. An approver selects **Approve**, or **Reject** with a reason. For a **Separate approver** domain, the approver must be someone other than the drafter.
7. Select **Publish**. For a **Staged rollout** domain, the **Rollout** tab advances the version to Indexers in stages; you can halt, resume or cancel it there.

If you change the values after a simulation, the simulation shows **Stale simulation**. Run it again before you submit. Select **Withdraw** to take back a submitted version.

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

With no published version, the domain's defaults are in force (**No versions yet**).

## Restore an earlier version

1. Open the **History** tab. **Policy versions** lists every version; **Policy events** records drafts, simulations, decisions and publications.
2. Select **Restore** on the version you want, then **Draft the restore**.

Restore drafts a new version with those values. It goes through the same validation, simulation, approval and publication. History is never edited.

## Check drift

The **Drift** tab asks each target which version it runs, for domains that roll out to Indexers (**Ingest limits and schema**, **Indexes and query workload**). Select **Refresh** to ask again. When a target runs a different version, **Drift needs review** appears: select **Accept** to record the difference with a reason, or **Repair** to bring the target back to the version in force. Domains read where they are decided show **No targets**.

On the **Rollout** tab of a staged domain, use **Advance**, **Halt**, **Resume** or **Cancel rollout**, each with a reason.

## Risk scoring

The **Risk scoring** tab is not a versioned domain. It edits the notable threshold, the decay and the points per alert severity in place: a save applies at once, with no draft, simulation, approval or history. The tab is hidden while **Feature switches** has Risk switched off. See [Tune risk scoring](../security/risk-scoring.md).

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
| `WRONG_SHAPE` | The values do not match the domain's schema. | Correct the highlighted fields. |
| `INTERVAL_BOUNDS` | In **Sources and collectors**, the shortest pull interval exceeds the longest, or the default lies outside them. | Make shortest ≤ default ≤ longest. |
| `ATLAS_FEATURE_DISABLED` | A page or API call belongs to a feature switched off in **Feature switches**. | Switch the feature on, or ask an administrator. |
| Approve is refused | The domain needs a separate approver and you drafted the version. | Ask another person with `settings:publish`. |

## Next steps

- [Track cost and capacity](cost-and-capacity.md)
- [Configure sources](../data-ingest/sources.md)
- [Detection Rules](../security/detection-rules.md)
- [Incidents](../security/incidents.md)
