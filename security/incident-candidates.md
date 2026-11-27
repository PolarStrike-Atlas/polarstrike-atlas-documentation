---
description: "Review the incident proposals the incident compiler and Hunts create, then accept, merge or reject each one with a recorded reason."
tags: [Incidents, Security Operations, Triage]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review incident proposals

An incident proposal is a suggested incident that waits for an analyst decision. Atlas creates proposals from two places:

- The **incident compiler** groups related alerts. Its version, `atlas-incident-compiler/1.0.0`, is recorded on every proposal it creates.
- A **Hunt** with a confirmed finding can propose an incident from its retained evidence. See [Run a hunt](hunts.md).

A proposal becomes an incident only when an analyst accepts it, or when the realm's compiler policy accepts it automatically. Every decision is final and keeps its evidence and reason.

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `incidents:read` to view proposals and `incidents:triage` to decide them. See [Permissions reference](../reference/permissions.md) and the roles section of the [platform documentation](/docs/platform/README.md).
- Running Detection Rules produce alerts. See [Detection Rules](detection-rules.md) and [Alerts](alerts.md).

## How the compiler builds a proposal

The compiler evaluates alerts from the last 72 hours. Two alerts are related when they share evidence inside the realm's correlation window (1,440 minutes by default). Each relation is an edge with a strength between 0 and 1. Edges weaker than 0.10 are not recorded.

| Signal | Weight on the edge |
| --- | --- |
| Shared entity | Both alerts name the same entity. Weight by type: hash 0.40, host and user 0.30, IP and URL 0.20, process 0.15. |
| Same Detection Rule on different hosts | 0.25 |
| ATT&CK kill-chain progression | 0.15 when a later alert is at a later tactic stage, for example Credential Access to Lateral Movement. |
| Time proximity | Modulates an edge inside the window. Time alone never creates an edge. |
| Entity risk | Risk accumulated on a shared entity by the risk engine is recorded as a reason when it reaches its threshold. See [Risk](risk.md). |

The weights of one edge combine so that its strength never exceeds 1.

A single alert opens a proposal on its own when its severity reaches the policy's single-alert level (`critical` by default).

The proposal title follows the pattern `<first tactic> to <last tactic> on <entity type> <value> (<n> alerts, <m> rules)`. For example, alerts from the Windows pack rules **Brute force against a single account** and **Successful logon after repeated failures** that name the same `actor.user.name` produce a title that starts with `Credential Access` and names that user.

## Find proposals to review

1. In the navigation, open **Security Operations**, then **Incidents**.
2. Select the **Proposals** tab. The queue opens with **Proposal status** set to `Proposed` and sorted by **Compiler confidence**.
3. Narrow the queue:
   - **Proposal status**: `Proposed`, `Accepted`, `Rejected` or `Merged`. Clear the filter to list all.
   - Queue order: **Compiler confidence**, **Newest first** or **Severity**.
   - **Search titles and entities**: up to 200 characters.
4. Select a row to open the proposal.

<figure><picture><source srcset="../.gitbook/assets/atlas-incident-proposals-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-incident-proposals.png" alt="The Proposals tab of the Incidents page listing proposed incidents with source, status, severity and compiler confidence"></picture><figcaption><p>The Proposals tab, sorted by compiler confidence.</p></figcaption></figure>

## Read a proposal

The proposal page shows the evidence the decision rests on.

| Section | What it shows |
| --- | --- |
| **Proposed extension** | Present when the evidence would extend an incident analysts already accepted. Shows the incident, its status and the revision reviewed. |
| Provenance | **Compiler**, **Confidence**, **Proposal reason**, **Evaluated** and **Confidence components**. For a Hunt proposal: **Observed interval**, **Reviewed Hunt revision** and **Retained evidence references**. |
| **Evaluated under compiler policy** | **Policy revision**, **Correlation window**, **Single-alert proposals** and **Automatic acceptance** in force when the proposal was built. |
| **Alternatives considered** | Competing groupings the compiler evaluated, or **No competing groupings**. |
| **Entities** | Each entity with its alert count, risk score and observed interval. |
| **Alert evidence** | Each member alert. **Original alert unavailable** means the alert record is gone and only its reference is retained. |
| **Correlation evidence** | Each edge, with **Why alerts are related** (for example `Both alerts name user ...`) and **Strength**. |
| **Review history** | Every event on the proposal. **Compiler policy** as the actor means an automatic step. |

## Decide one proposal

The **Accept**, **Merge** and **Reject** buttons appear while the proposal status is `Proposed`.

{% tabs %}
{% tab title="Accept" %}
1. Select **Accept**.
2. In **Incident title**, keep or edit the title (up to 400 characters).
3. Optional: choose an **Owner**. The list contains only accounts that hold `incidents:read` in the realm.
4. Optional: choose a **Priority**. **Use severity default** maps severity to priority (`critical` to `critical`, `high` to `high`, `medium` to `medium`, anything lower to `low`).
5. Select **Accept proposal**. Atlas opens the new incident.
{% endtab %}
{% tab title="Merge" %}
1. Select **Merge**.
2. In **Find an active incident**, search by title. **Destination incident** lists the first 50 matches with status `open`, `investigating` or `contained`.
3. Select the destination and check **Destination reviewed**.
4. Enter the **Decision rationale** (up to 4,000 characters).
5. Select **Merge proposal**. The evidence joins the destination incident.
{% endtab %}
{% tab title="Reject" %}
1. Select **Reject**.
2. Choose a **Reason** from the realm's vocabulary.
3. Enter the **Decision rationale** (up to 4,000 characters).
4. Select **Reject proposal**.
{% endtab %}
{% endtabs %}

The built-in rejection reasons are below. A realm can add its own codes in Atlas Settings under the `atlas.vocabularies` policy.

| Reason | Meaning |
| --- | --- |
| Unrelated alerts | The grouped alerts do not describe one incident. |
| Benign activity | The grouped activity was authorized or expected. |
| False positive detection | The underlying detections fired in error. |
| Duplicate | An existing incident already covers this activity. |
| Insufficient evidence | The evidence does not support opening an incident. |
| Other | Another reason, given in the decision note. |

To review recent decision counts and recorded rejection reasons, expand **Incident compiler** on the **Proposals** tab. Use the individual proposal's evidence and decision rationale when reviewing a recurring reason.

## Decide several proposals

1. On the **Proposals** tab, select up to 100 rows. The selection survives paging and clears when you change the tab, filters, order or page size.
2. Select **Accept selected** or **Reject selected**.
3. For a rejection, choose the **Reason** and enter the **Decision rationale**.
4. Select **Accept selected** or **Reject selected** in the sheet.

Each proposal is decided against the revision you selected. A proposal that changed since then is listed under **Items not applied** with its reason. Select **Retry the same decision** to apply the decision again to those items.

## Proposal states

| Status | Meaning |
| --- | --- |
| `proposed` | Awaiting a decision. The only state that accepts a decision. |
| `accepted` | An incident was opened from it. **Open resulting incident** links to it. |
| `merged` | Its evidence joined an existing incident. |
| `rejected` | Closed with a reason. Its evidence and rationale are retained. |

## Review compiler gaps

On **Incidents → Proposals**, expand **Incident compiler** to inspect alerts waiting for compilation, alerts that aged past the compile window, and the status of the latest catch-up. When a gap is available, select **Catch up**. In **Catch up the incident compiler**, review the affected alerts, enter the UTC window and a reason, then select **Request catch-up**. Requesting a catch-up requires `incidents:manage`.

## Change the compiler policy

The compiler policy is the **Incidents** policy (`atlas.incidents`) in Atlas Settings. A change is drafted, simulated, approved and published there. See [Atlas Settings](../data-management/settings.md).

| Setting | Range | Default |
| --- | --- | --- |
| **Correlation window (minutes)** | 5 to 10,080 | 1,440 |
| **Propose an incident for a single alert at** | `none`, `high`, `critical` | `critical` |
| **Accept proposals automatically** | on or off | off |
| **Automatic acceptance confidence (0.5 to 1)** | 0.5 to 1 | 0.85 |
| Response targets for critical, high, medium and low (minutes) | 5 to 43,200 each | 60, 240, 1,440, 4,320 |

To inspect the policy in force, open **Incidents → Proposals → Incident compiler** and select **Review compiler policy**. Select **Change in Atlas Settings** to open the policy workspace. Opening Settings requires `settings:read`.

## Permissions

| Action | Permission |
| --- | --- |
| View proposals and their evidence | `incidents:read` |
| Accept, merge or reject, one or in bulk | `incidents:triage` |
| Be chosen as owner on acceptance | `incidents:read` (held by the owner) |
| Open a member alert | `alerts:read` |
| Review or change the compiler policy | `settings:read` to open Atlas Settings; publishing follows the settings workflow |

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **Requires incidents:triage.** | Your role cannot decide proposals. Ask a realm administrator for `incidents:triage`. |
| **This proposal already has a final decision.** | Another analyst decided it. Reload the proposal. |
| `CONFLICT`: `this candidate was already accepted; decisions are final` | The proposal was decided while you reviewed it. Reload and review the result. |
| `CONFLICT`: `the incident changed (revision N); reload it and review the latest revision before submitting` | The destination incident changed. Reload it and select it again. |
| `VALIDATION_001`: `select between 1 and 100 items per bulk command` | Select at most 100 proposals. |
| `VALIDATION_001`: `owner must hold incidents:read in this realm` | Choose another owner, or grant that account `incidents:read`. |
| **Reload the realm's rejection reasons before rejecting.** | The vocabulary did not load. Reload the page. |
| **This queue link has invalid filters** | The link has an unknown filter value. Select **Reset filters**. |
| `CONFLICT`: `INCIDENT_SETTINGS_MOVED` | A client called the retired settings endpoint. Change the **Incidents** policy in Atlas Settings. |

## Next steps

- [Manage incidents](incidents.md)
- [Run a hunt](hunts.md)
- [Atlas Settings](../data-management/settings.md)
