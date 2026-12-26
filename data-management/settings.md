---
description: "Change an Atlas policy through a draft, simulation, approval and publication, restore an earlier version, follow a rollout to the Indexers, and find risk scoring, rule review and pack trust."
tags: [Settings, Governance, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Change Atlas Settings

**Atlas Settings** holds the tenant's Atlas policies: detection defaults, case targets, source silence, Indexer limits, cost forecasts, feature switches and more. Every policy is versioned. A change starts as a draft, which is simulated against your data, approved and published. Earlier versions stay in history and can be restored.

| You want to | Read |
| --- | --- |
| Find the policy that controls something | [Find a policy](#find-a-policy) |
| Change a policy | [Change a policy](#change-a-policy) |
| Go back to earlier values | [Restore an earlier version](#restore-an-earlier-version) |
| Follow a change to the Indexers | [Policies that roll out to Indexers](#policies-that-roll-out-to-indexers) |
| Change risk scoring, rule review or pack trust | [Sections that are not versioned](#sections-that-are-not-versioned) |

## Before you begin

- Your role holds `settings:read` to look, and the permissions in [Who can do what](#who-can-do-what) to change a policy.
- For a policy that needs approval by someone other than the drafter, a second person with `settings:publish`.

## Find a policy

Open **Settings** in the **Settings** navigation group. The page is **Atlas Settings**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-settings.webp" alt="Atlas Settings on the Detection section: the section list, the Configuration controls bar with Review changes and Start a draft, the Policy, Versions and Activity tabs and the values in force"></picture><figcaption><p>Every Atlas policy is a section. Its values change through a draft that is approved and published.</p></figcaption></figure>

1. **Ingest limits and schema**: one of the sections, grouped by the work they govern. Select a section to open it.
2. **Review changes**: see the values you changed in a draft and save them. **Discard changes** drops them.
3. **Start a draft**: begin a change. See [Change a policy](#change-a-policy).
4. **Policy**, **Versions** and **Activity**: the values, every version of the policy, and everything done to its versions.
5. **New rule interval**: a value in force. Without an open draft, values are read-only. A number shows its unit beside the box and its bounds below it, for example **30 to 2,592,000 seconds**.

**Status** above the values shows the version **In force**, or **The default values**, any version **Rolling out**, and the **Open version** with its state and when it was **Drafted**. Below **Status**, it says what publishing needs, for example **Publishing needs an approval, a simulation of the exact values.**

| Group | Section | What it controls | Publishing needs |
| --- | --- | --- | --- |
| Detection | **Detection** | Defaults for new Detection Rules, gap and retry timing, alert and coverage notifications, and after how many days closed alerts are deleted. | Approval, simulation |
| Detection | **Threat intelligence matching** | Which log fields are compared with your threat intelligence sources, the look-back, and what never matches. See [Set how matching works](../response/threat-intelligence.md#set-how-matching-works). | Approval, simulation |
| Detection | **Detection lifecycle** | Readiness and validation proof before a Detection Rule deploys, staged rollout limits and Sigma import review. | Approval, simulation |
| Response | **Cases** | How alerts become cases, the response target of a case per priority, and what closing a case requires. | Approval, simulation |
| Response | **Vocabularies** | Alert dispositions and case closure reasons analysts may record. | Approval, simulation |
| Response | **Integrations and handoffs** | SOAR steps, webhooks, how long finished playbook runs stay, and dead-letter replay. | Approval, simulation |
| Data | **Sources and collectors** | When collectors and pull sources count as silent, pull interval bounds and cursors. | Approval, simulation |
| Data | **Ingest limits and schema** | Fields per Index, bulk and request size limits, in-flight ingest and the free-disk guard every Atlas Indexer applies. | Approval, simulation, staged rollout |
| Data | **Indexes and query workload** | Retention and query limits on every Atlas Indexer. | Approval by someone other than the drafter, simulation, staged rollout |
| Data | **Cost and capacity** | When capacity forecasts publish, how monthly cost is projected and whether budgets notify. | Approval, simulation |
| Content and reports | **Content rollout** | Pack rings, soak and promotion. | Approval, simulation |
| Content and reports | **Reports and delivery** | Recipients, size and delivery. | Approval, simulation |
| Content and reports | **Search exports** | How much space the files of one person's exports may take, 512 MiB at first. The files are kept in the database of the Control Plane, so its disk needs that space. See [Export search results](../analytics/export-search-results.md#limits). | Approval, simulation |
| Tenant | **AI assistance** | What Vela may read and propose. | Approval by someone other than the drafter, simulation |
| Tenant | **Feature switches** | Which Atlas features are on. | Approval, simulation |

{% hint style="info" %}
Switching a feature off in **Feature switches** hides its pages. Its stored objects are kept, so switching it back on restores them. Switching Risk off also removes **Risk scoring** from the section list.
{% endhint %}

## Change a policy

1. Open the section and select **Start a draft**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-settings-draft-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-settings-draft.webp" alt="The Start a draft of Detection sheet with a reason for the change and the Start draft button"></picture><figcaption><p>A draft starts from the values in force, with the reason reviewers will read.</p></figcaption></figure>

1. **Reason for this change**: why you change the policy. Reviewers read it with the change.
2. **Start draft**: create the draft. It copies the values in force; nothing changes until a version is approved and published.

Then:

1. Change the values. The bar at the top counts them, for example **2 unsaved changes**.
2. Select **Review changes**. The sheet lists each **Setting** with its **Saved draft** and **New value**. Select **Save draft**.
3. Read **Validation** and **Changes from the values in force** below the values. An error must be fixed before the version can be submitted.
4. Select **Simulate**. **Simulation** shows what these exact values would do against your data.
5. Select **Submit for approval**. The version moves to **In review**.
6. An approver selects **Approve**, or **Reject** with a reason.
7. Select **Publish** and confirm. The version becomes the values in force, or, for a policy with a staged rollout, starts rolling out to its Indexers.

If you change the values after a simulation, **Simulation** says **The values changed after this simulation; run it again.** Select **Withdraw** to take back a version you submitted.

| State | Meaning |
| --- | --- |
| **Draft** | Being edited. Not in force. |
| **In review** | Submitted and waiting for approval. |
| **Approved, not yet active** | Approved and waiting for publication. |
| **Rolling out** | Publishing to Indexers ring by ring. |
| **Rollout cancelled** | The staged rollout was cancelled. |
| **Active** | The values in force. |
| **Superseded** | A later version replaced it. |
| **Rejected** | An approver closed it. The drafter can start a new draft. |
| **Withdrawn** | The submitter took it back. |

## Restore an earlier version

1. Open the **Versions** tab. It lists each **Version** with its **State**, **Reason**, **Fields changed**, when it was **Drafted** and **Published**.
2. Select **Restore** on the version you want.
3. Enter a **Reason** and select **Draft the restore**.

Restore drafts a new version with those values. It goes through the same validation, simulation, approval and publication. History is never edited. The **Activity** tab records every draft, simulation, decision and publication with its **Time**, **Change**, **Version** and who did it.

## Policies that roll out to Indexers

**Ingest limits and schema** and **Indexes and query workload** write their values into every active Atlas Indexer Policy. A published version reaches the Indexers in rings, so these two sections also have **Rollout** and **Drift** tabs.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-settings-ingest-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-settings-ingest.webp" alt="The Ingest limits and schema section of Atlas Settings: the Policy, Versions, Activity, Rollout and Drift tabs, its status and the limits every Atlas Indexer applies"></picture><figcaption><p>Ingest limits and schema sets the limits every Atlas Indexer applies.</p></figcaption></figure>

1. **Rollout** and **Drift**: follow a published version to the Indexers, and check which version each Indexer runs.
2. **Fields per Index**: how many fields one Index lists in its field catalog. `0` lists every field. Fields past the limit stay stored and searchable.
3. **Records per bulk request**: the most records one ingest request may carry. **Largest ingest request**, **Ingest requests in flight per Indexer** and **Free disk that keeps ingest open** follow.

On **Rollout**, **Rollout of version N** shows its **State**, the current **Ring**, the **Batch** and the **Stabilization** time between rings. **Rings** and **Targets** list what has **Applied**, is **Awaiting**, **Failed** or was **Not delivered**. Use **Advance**, **Halt**, **Resume** or **Cancel rollout**, each with a reason.

On **Drift**, select **Check targets** to ask each Indexer which version it runs. When one runs another version, **Drift needs review** appears. Select **Accept** to record the difference as intended, or **Repair** to bring the Indexer back to the version in force, each with a reason.

The same limits appear in each Indexer Policy. See [Set ingest limits](indexers.md#set-ingest-limits).

## Sections that are not versioned

- **Risk scoring** holds the notables, decay and points per severity of the Risk engine. A save applies at once, with no draft, approval or history. See [Tune risk scoring](../security/risk-scoring.md).
- **Rule review** sets whether another person must review a Detection Rule before it runs.
- **Pack trust** decides whether a pack must be signed by PolarStrike, and whether the tenant installs packs it built itself. See [Choose which archives your tenant trusts](../data-ingest/packs.md#choose-which-archives-your-tenant-trusts).

## Who can do what

| Action | Permission |
| --- | --- |
| Open Atlas Settings, read versions and activity | `settings:read` |
| Start, save, submit or withdraw a draft | `settings:edit` |
| Simulate; check drift targets | `settings:preview` |
| Approve, reject, publish; control a rollout | `settings:publish` |
| Draft a restore | `settings:restore` |
| View and save **Risk scoring** | `risk:read`, `risk:manage` |

A button you cannot use is greyed out, and its tooltip names the permission, for example **Requires settings:edit.** See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Give a reason for the change.** | The draft has no reason. | Enter the **Reason for this change**. |
| **Save the draft first.** | The draft has changes that are not saved. | Select **Review changes**, then **Save draft**. |
| **Fix the validation errors first.** | **Validation** lists an error. | Correct the value it names. |
| **Simulate these exact values first.** | The values changed since the last simulation, or none ran. | Select **Simulate**. |
| **Indexers keep accepting ingest until the disk is full** under **Validation** | **Free disk that keeps ingest open** is `0`, which turns the guard off. | Set a free disk floor, unless you mean to turn the guard off. |
| **Approve** is refused | The policy needs approval by someone other than the drafter, and you drafted it. | Ask another person with `settings:publish`. |
| **Drift needs review** | An Indexer runs a version other than the one in force. | Open **Drift** and select **Accept** or **Repair**. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Manage Indexers](indexers.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Configure sources](../data-ingest/sources.md)
