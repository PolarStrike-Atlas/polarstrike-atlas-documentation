---
description: "Change an installed pack's configuration, upgrade it, roll it back, stage its Detection Rules in rings, read its health, and uninstall it."
tags: [Packs, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Upgrade, roll back or remove a pack

An installed pack manages its content: inputs, pipeline, Index, Data Views, Detection Rules, dashboards, saved searches, reports, lookups and macros. You change that content by changing the pack. Every change is a revision that you preview before it applies and can return to later.

| You want to | Read |
| --- | --- |
| See what an installed pack manages | [Open an installed pack](#open-an-installed-pack) |
| Change a pack's settings or switch an input | [Change a pack's configuration](#change-a-packs-configuration) |
| Move to a newer version | [Upgrade a pack](#upgrade-a-pack) |
| Undo a change | [Roll back to an earlier revision](#roll-back-to-an-earlier-revision) |
| Enable a pack's Detection Rules gradually | [Stage Detection Rules in rings](#stage-detection-rules-in-rings) |
| Check that a pack's content works | [Read pack health](#read-pack-health) |
| Remove a pack | [Uninstall a pack](#uninstall-a-pack) |

## Before you begin

- The pack is installed. See [Install a pack](packs.md).
- Your role holds `packs:manage` to change a pack. `packs:read` is enough to look. See [Who can do what](#who-can-do-what).
- To upgrade from an archive: its HTTPS URL and its SHA-256 digest. If your tenant requires signatures, PolarStrike signed it. See [Choose which archives your tenant trusts](packs.md#choose-which-archives-your-tenant-trusts).

## Open an installed pack

Open **Packs** under **Data Ingest**, select the **Installed** tab and select a pack.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-installed-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-installed-sheet.webp" alt="The sheet of the installed Windows pack: its tabs, its version, trust and source, the Assets and readiness and Inputs sections, More actions and the Upgrade button"></picture><figcaption><p>Open an installed pack to see what it manages and change it.</p></figcaption></figure>

1. **Overview**, **Revisions**, **Health** and **Rollout**: the tabs of the pack.
2. **Trust**: **Signed by PolarStrike**, **Authored in this tenant** or **Unsigned**. **Overview** also shows the **Version**, an available **Update**, the **Type**, where it was **Installed from** and any pending **Operation**.
3. **Assets and readiness** and **Inputs**: what the pack installed, each with its state and the evidence for it. A **Switch** turns a Detection Rule or an input on or off, and **Retire** stops a collector template.
4. **More actions**: **Configure**, **Edit in pack builder** (a custom pack only) and **Uninstall**.
5. **Upgrade**: start an upgrade. It reads **Upgrade to v** and the version when the catalog holds a newer release.

A pack with setup notes shows them under **Setup guide**. Switching a Detection Rule or an input records a configuration revision, like **Configure** does.

## Change a pack's configuration

1. Open the pack and select **Configure** under **More actions**.
2. Change what you need, as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-configure-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-configure.webp" alt="The Configure sheet of the Windows pack: its parameters with the Primary channel first, and the Preview changes button"></picture><figcaption><p>Configure changes a pack's parameters, input switches and placement. Nothing changes until you apply the previewed plan.</p></figcaption></figure>

1. **Parameters**: the settings the pack declares, in groups such as **Data source**.
2. **Primary channel**: a parameter. While it holds the value installed, its help ends with **Installed value**.
3. **Preview changes**: plan the change. Nothing changes yet.

Below the parameters, **Input switches** turns each input the pack installed on or off. **Input placement** appears above it for a pack whose inputs can run on a collector Node or on the Indexers.

Then review the plan and select **Apply configuration**.

The plan lists the **Content changes**, **Input changes** and **Setting changes**. Each piece of content has one of these changes.

| Change | Meaning |
| --- | --- |
| **Added** | The new revision adds it. |
| **Unchanged** | It stays as it is. |
| **Updated** | The new revision changes it. |
| **Conflict** | It was tuned here and the publisher changed it too. Choose **Keep local**, **Take new** or **Edit** before you apply. |
| **Removed by publisher** | The new revision no longer ships it. Select **Accept the removal of this asset** to apply. |
| **Removed locally** | Someone deleted it here. |

Apply binds to exactly the plan you reviewed. If the pack changed in the meantime, **The installation changed after this preview** appears: select **Preview again**.

## Upgrade a pack

When the catalog holds a newer release, its card shows **Update available** and the pack's button reads **Upgrade to v** and the version.

1. Open the pack and select **Upgrade**.
2. Choose the **Version source**: the newer version from the built-in catalog, or **Reviewed archive at an HTTPS URL** with its **Archive URL** and **Archive SHA-256**. Installed parameter values carry over.
3. Select **Preview upgrade**. If the new version needs values, **This version needs values before it can be planned** appears. Fill in **Parameters to supply** and select **Preview with these values**.
4. Optional: under **Apply options**, select **Enable the Detection Rules this version adds and recommends**, and enter a **Change note (optional)**.
5. Review the plan, then select **Apply upgrade to v** and the version.

Content you tuned is kept, or offered as a decision in the plan. An upgrade never moves the installed placement or collector Node Policy unless you choose new ones. A new version of a custom pack comes from the pack builder, and its upgrade sheet names **Pack builder archive, uploaded with this change** as the source. See [Build a custom pack](build-a-custom-pack.md).

After an upgrade, review the pack's report schedules. See [Approve a pack report](../analytics/scheduled-reports.md#approve-a-pack-report).

## Roll back to an earlier revision

Open the pack and select the **Revisions** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-revisions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-revisions.webp" alt="The Revisions tab of the Windows pack: the Change filter and each revision with its version, change, status, whether its archive is retained and its applied, skipped and failed counts"></picture><figcaption><p>Every install, upgrade, configuration and rollback is a revision you can return to.</p></figcaption></figure>

1. **Change**: show only **Install**, **Upgrade**, **Configuration** or **Rollback** revisions.
2. **Revision**: its number. **Current** marks the revision the pack reflects now. Select a revision to see its details and what each step did.
3. **Retained**: the revision's **Archive** is kept, so the revision can be restored.
4. **Applied / skipped / failed**: how many steps of the revision applied, were skipped or failed.

To roll back:

1. Select **Roll back** on the revision you want.
2. Enter the **Reason (recorded with the revision)**.
3. Select **Preview rollback**, review the plan, then select **Roll back to revision** and the number, and confirm.

**Roll back** is unavailable for the current revision, for a revision that did not apply, and for a revision whose archive is not retained. Hover it to see which.

## Stage Detection Rules in rings

A staged rollout enables a pack's Detection Rules ring by ring instead of all at once. Each ring starts only when the rules already enabled meet the promotion gate.

1. Open the pack, select the **Rollout** tab, then **Stage rules**.
2. Set up the rings and the gate as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-rollout-stage-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-rollout-stage.webp" alt="The Stage rules sheet of the Windows pack: Add ring, the first ring's name, and the rule assignment with Assign all to the last ring and the ring of each Detection Rule"></picture><figcaption><p>Stage a pack's Detection Rules to enable them ring by ring, each ring only when the earlier ones pass the gate.</p></figcaption></figure>

1. **Add ring**: add a ring. Rings enable in order, up to 16.
2. **Ring 1 name**: name each ring, for example **Canary**. The first ring is enabled when the rollout starts.
3. **Assign all to the last ring**: put every rule in the last ring. Or choose a ring for each rule under **Rule assignment**.

Below the rules, set the **Promotion gate**: **Minimum soak (minutes)**, **Tolerated failed executions per rule**, **Alerts per rule limit (optional)**, **Require an execution** and **Require live data**. Then select **Start rollout** to enable the first ring.

The **Rollout** tab then shows the **Rings**, the **Gate**, the **Gate evaluation** for every rule and the **History** of starts, promotions and halts.

- **Re-evaluate** checks the gate again.
- **Promote to** and the next ring's name starts the next ring. **Complete rollout** finishes once every ring is enabled.
- When the gate is not met, select **Force the promotion although the gate is not met** and enter a reason. It is recorded with the evidence you overrode.
- **Halt** stops the rollout, with a reason. Select **Also disable the Detection Rules this rollout enabled** to switch them off too. A halted rollout cannot resume: stage the rules again.

| Rollout state | Meaning |
| --- | --- |
| **No rollout in progress** | The pack has no staged rollout. |
| **Active** | A ring is enabled and the next one waits for the gate. |
| **Completed** | Every ring is enabled. |
| **Halted** | Someone stopped the rollout. No further ring starts. |

## Read pack health

Open the pack and select the **Health** tab. Health is evaluated again by itself while the tab is open.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-health-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-health.webp" alt="The Health tab of the Windows pack: the Content and Inputs sections, the Health filter and each asset with its health, the evidence for it and when it was last observed"></picture><figcaption><p>Health shows, asset by asset and input by input, whether the pack's content works.</p></figcaption></figure>

1. **Content** and **Inputs**: the health of each asset, and the coverage of each input.
2. **Health**: show only assets in some states.
3. **Asset**: a piece of content the pack installed, with its **Health**, the **Evidence** for it and when it was **Last observed**. The line above the sections counts the assets in each state.

| Health | For an asset | For an input |
| --- | --- | --- |
| **Healthy** | A dashboard, Data View, lookup, macro or Index exists, or a Detection Rule ran in the last 24 hours without an error. | The Nodes that run the input collected a record for it in the last 24 hours. |
| **Degraded** | Some Detection Rule runs in the last 24 hours failed, or a recorded asset is missing. | Some of its Nodes report a failure for it. Or the port of an Indexer is open and lost lines, or a sender sent something that is no line. |
| **Failing** | Every Detection Rule run in the last 24 hours failed, the asset failed to install, or an Indexer cannot listen at a port of the pack. | Every Node that runs it reports a failure, or an Indexer cannot listen at its port. |
| **Silent** | A Detection Rule is enabled but did not run in the last 24 hours. | The input runs, but collected no record in the last 24 hours. |
| **Disabled** | The asset is switched off or retired. | The input is switched off in the pack, or in its collector Node Policy on every Node that reports it. |
| **Not evaluated** | Atlas has no evidence yet. | No Node reports the input yet, or its Nodes sent no Telemetry in the last 3 minutes. Or no Indexer answers, or nothing came in yet. |

Each input is judged by its own evidence, not by its Index. The Windows pack writes every channel to the `windows` Index, so a **Sysmon** input on hosts without Sysmon shows **Silent** while the **Security** input shows **Healthy**.

An input that runs on the Indexers, such as syslog, is open at every Atlas Indexer that takes new records, not at one that keeps copies. It shows **Failing** when an Indexer cannot listen at its port, for example because another program holds it. The evidence names the Indexer and says why. The page of the Indexer shows the same under **Inputs**. A record the pipeline can only partly parse is stored in its Index with the step that failed and why. **Event maps** links to those records in Discover. See [Find and fix partly parsed records](fix-partly-parsed-records.md).

## Uninstall a pack

1. Open the pack and select **Uninstall** under **More actions**.
2. Read what the removal does: **Dependents** (content outside the pack that uses it), **Removed** (what is deleted with the pack), **Kept** (what stays) and the Indexes the pack writes to. If it may have changed, select **Assess the impact again** under **More actions**.
3. Select **Uninstall** and confirm.

To remove several packs, select their rows and **Uninstall selected**. They are removed one at a time, and removal stops at the first error. Security Platform Essentials always stays installed.

Data already stored stays in its Index and follows the Index's retention.

{% hint style="warning" %}
Uninstalling removes the pack's inputs, so collection from those sources stops, and the pack's Detection Rules stop raising alerts.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See installed packs, revisions, health and rollouts | `packs:read` |
| Configure, switch, upgrade, roll back, uninstall | `packs:manage` |
| Open a custom pack in the pack builder | `packs:manage` |
| Stage, promote or halt a rollout | `packs:manage` |

Someone with only `packs:read` sees every control greyed out, with **You have read-only access to packs.** See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The installation changed after this preview** | Someone changed the pack after you previewed. | Select **Preview again** and review the new plan. |
| **This change cannot be applied as planned** | The plan has blocking reasons, listed under the message. | Fix what it names, then preview again. |
| **This version needs values before it can be planned** | The new version has settings without a default. | Fill in **Parameters to supply** and select **Preview with these values**. |
| **This revision cannot be restored as recorded** | The revision's settings no longer fit the pack. | Use **Configure** to change the current revision instead. |
| **This revision's archive is not retained, so it cannot be restored.** | Atlas no longer keeps that revision's archive. | Configure or upgrade from the current revision. |
| **Finish or recover the pending pack operation first.** | An earlier change has not finished. | Wait, or recover the pending operation on **Packs**. |
| **Removal is blocked** | Another pack, a report schedule or a Detection Rule outside the pack uses its content. | Remove what the sheet names first. |
| **Security Platform Essentials is the default pack and can't be uninstalled.** | Every tenant keeps Security Platform Essentials. | Configure or upgrade it instead. |
| **Finish or halt the active rollout before starting another.** | A rollout is already active. | Complete or halt it first. |
| **The gate is not met** | The rules enabled so far have not met the gate yet. | Wait for the soak time and evidence, or force the promotion with a reason. |
| **This cannot be done in the current state** after **Edit in pack builder** | The pack was installed before Atlas kept installed archives. | Rebuild the pack in the pack builder with the same identifier and install it as a new version. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md#packs).

| Limit | Value |
| --- | --- |
| Rings in a staged rollout | 16 |
| Change note or reason | 4,096 bytes |

## Next steps

- [Install a pack](packs.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Find and fix partly parsed records](fix-partly-parsed-records.md)
- [Configure sources](sources.md)
