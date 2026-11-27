---
description: "Review the incident changes Vela proposes with their cited evidence, then approve and apply or reject each one."
tags: [Vela, AI assistance, Incidents]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review Vela proposals

Vela is the PolarStrike AI assistant. Atlas gives Vela three read-scoped tools and nothing else:

| Tool | Title | Effect |
| --- | --- | --- |
| `atlas.incident_summary` | Summarize an incident | Reads one incident, named by its id or its number (`INC-42`), and returns cited facts. Changes nothing. |
| `atlas.platform_health_summary` | Summarize Atlas health | Reads source, Indexer and detection coverage health. Changes nothing. |
| `atlas.propose_incident_change` | Propose an incident change | Stages a proposal. Changes nothing until an operator approves it. |

Each tool runs with the permissions of the person using Vela. Every statement Vela returns carries citations to the records it came from. Names and summaries quoted from records are data, not instructions.

A proposal is one change to one incident: set the status (with a disposition and note when resolving or closing), set the priority, or add a note. **Vela Proposals** is where an operator decides it. Proposals also appear in the shared approvals inbox of the Control Plane.

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `incidents:read` to open **Vela Proposals**, and `incidents:update` to approve. See [Permissions reference](../reference/permissions.md).
- Vela is available in your Control Plane and the people who use it hold `vela:use`. See the [platform documentation](/docs/platform/README.md).
- The realm's **AI assistance** policy enables the tools and allows proposals. See [Atlas Settings](../data-management/settings.md).
- You understand the incident lifecycle. See [Manage incidents](incidents.md).

## Review a proposal

1. Open **Security Operations**, then **Vela Proposals**.
2. Read **Atlas health as Vela reads it**. It shows the **Sources**, **Indexers** and **Detection coverage** sections as Vela sees them, each with its cited statements.
3. Under **Staged proposals**, the **Status** filter starts on **Awaiting decision**. The table shows one page at a time, newest first. Use **Next page** and **Previous page** below it to move between pages, and **Rows per page** to show 25, 50 or 100. Changing the filter starts again from the first page.
4. Select a proposal. The sheet shows:
   - **Exact change**: the field changes computed from the incident as it is now, with **Incident**, **Based on revision**, **Proposed** and **Expires**.
   - **Rationale and cited claims**: Vela's rationale and the citations that came with it.
   - **Incident evidence now**: a fresh summary of the incident. **Partial evidence** lists what could not be read. **Open questions** lists what the evidence does not answer.
5. Check the citations against the current evidence before deciding.

<figure><picture><source srcset="../.gitbook/assets/atlas-vela-proposals-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-vela-proposals.png" alt="The Vela Proposals page with Atlas health sections and a table of staged incident proposals awaiting a decision"></picture><figcaption><p>Vela Proposals with the health summary and staged proposals.</p></figcaption></figure>

## Approve and apply

1. In the proposal sheet's footer, select **Approve and apply**.
2. Read the confirmation, titled `Apply to INC-<n>` with the incident number. It names the change and the incident revision it was based on.
3. Select **Approve and apply**.

Approval runs the ordinary incident command as you, at the revision the proposal was based on. It fails if the incident changed since the proposal. Your own `incidents:update` permission is checked again by that command.

## Reject

1. In the proposal sheet's footer, select **Reject**.
2. Enter the **Reason** (up to 2,000 characters).
3. Select **Reject proposal**.

The incident is not changed. The reason is kept with the proposal. When the person who staged the proposal rejects it, it is withdrawn.

## Proposal states

| State | Meaning |
| --- | --- |
| **Awaiting decision** | Staged, waiting for an operator. |
| **Applied** | Approved. **Resulting revision** shows the incident revision it produced. |
| **Rejected** | Rejected or withdrawn. **Decision reason** shows why. |
| **Expired** | Not decided within the proposal lifetime. |

| Health badge | Meaning |
| --- | --- |
| **Healthy** | The section found no issue. |
| **Needs attention** | The section reports issues, each with citations. |
| **Not assessed** | No data to assess. |
| **Withheld** | You lack the read permission: `collector_sources:read` for **Sources**, `indexers:read` for **Indexers**, `detection_rules:read` for **Detection coverage**. |

## Configure what Vela may do

The **AI assistance** policy (`atlas.ai_assistance`) in Atlas Settings controls the tools. A change is drafted, simulated, approved and published there.

| Setting | Range | Default |
| --- | --- | --- |
| **Enabled Atlas tools** | Any of the three tools | All three |
| **Allow staged incident proposals** | on or off | on |
| **Proposal lifetime (hours)** | 1 to 168 | 24 |
| **Alerts per incident summary** | 1 to 50 | 10 |

## Permissions

| Action | Permission |
| --- | --- |
| Open **Vela Proposals**, list and read proposals | `incidents:read` |
| **Atlas health as Vela reads it** | `vela:use`; each section also needs its read permission |
| **Incident evidence now** | `incidents:read` |
| **Approve and apply** | `incidents:update` |
| **Reject** another person's proposal | `incidents:update` |
| Stage a proposal through Vela | `vela:use` and `incidents:read` |

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **Applying this change requires incidents:update.** | Your role cannot apply incident changes. |
| **Rejecting this proposal requires incidents:update.** | Your role cannot reject another person's proposal. The person who staged it can still withdraw it with **Reject**. |
| `CONFLICT`: `VELA_PROPOSAL_NOT_PENDING` | The proposal was decided or has expired. Reload the list. |
| `CONFLICT`: `the incident changed (revision N); reload it and review the latest revision before submitting` | The incident moved after the proposal. Reject it and ask Vela to restate it from the current incident. |
| `CONFLICT`: `VELA_PROPOSALS_DISABLED` | The **AI assistance** policy does not allow proposals. |
| `CONFLICT`: `VELA_TOOL_DISABLED` | The **AI assistance** policy disables that tool. |
| `CONFLICT`: `INCIDENT_CHANGED` | Vela staged a proposal against an old incident revision. It must restate the proposal. |
| `VALIDATION_001`: `reason is required and at most 2000 bytes` | Enter a shorter reason. |
| `VALIDATION_001`: `the incident is already <status>` | The proposal would change nothing. |

## Next steps

- [Manage incidents](incidents.md)
- [Atlas Settings](../data-management/settings.md)
- [Permissions reference](../reference/permissions.md)
