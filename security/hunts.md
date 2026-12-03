---
description: "Plan a hypothesis-driven hunt, work it through steps with saved StrikeQL searches, pin evidence and pivot on it, record findings, conclude it as Confirmed, Refuted or Inconclusive, and hand findings to a case or a Detection Rule."
tags: [Hunts, Threat hunting, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Run a hunt

A hunt is a hypothesis-driven investigation. It records the hypothesis, the ATT&CK techniques it tests and its data scope, then the steps you plan and run, the evidence you pin, the findings you record and the conclusion. A hunt moves from **Planned** to **Active** to **Concluded**, and a concluded hunt carries one outcome: **Confirmed**, **Refuted** or **Inconclusive**.

Open **Hunts** under **Security Operations** (`/atlas/hunts`).

```mermaid
stateDiagram-v2
    [*] --> Planned: Plan a hunt
    Planned --> Active: Start hunt
    Active --> Concluded: Conclude hunt
    Concluded --> [*]
    note right of Concluded
        Outcome is Confirmed, Refuted or Inconclusive
    end note
```

A concluded hunt is frozen: only handoffs of its findings and comments continue. Later work goes into a follow-up hunt. A hunt can also arrive as a package from Forecast. See [Receive hunt packages from Forecast](#receive-hunt-packages-from-forecast).

## Before you begin

- Atlas is licensed and enabled in your realm. See [Before you begin](../get-started/before-you-begin.md).
- Your role grants `hunts:read` to view hunts and `hunts:manage` to plan and work them. Assigning people needs `hunts:share`; concluding a hunt and handing findings off needs `hunts:conclude`. See [Permissions reference](../reference/permissions.md).
- The data you hunt in is searchable in an Index, for example the Index `windows` of the Windows pack. See [Install a pack](../data-ingest/packs.md) and [Manage Indexes](../data-management/indexes.md).
- You can run StrikeQL searches (`discover:read`). See [Search events in Discover](../analytics/discover.md) and the [StrikeQL documentation](/docs/strikeql/README.md).

<figure><picture><source srcset="../.gitbook/assets/atlas-hunts-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-hunts.png" alt="The Hunts page with the Hunts and Received packages tabs and a table of hunts with status, outcome, hypothesis and ATT&CK techniques"></picture><figcaption><p>The Hunts list.</p></figcaption></figure>

## Find a hunt

The **Hunts** tab lists hunts with **Hunt**, **Status**, **Outcome**, **Hypothesis**, **ATT&CK techniques** and **Updated**. Select a row to open the hunt.

- Type in **Search titles and hypotheses** (up to 200 characters). The Control Plane searches the whole list.
- Choose one **Status**: **Planned**, **Active** or **Concluded**.
- Choose **Assigned to me** in **Assignment** to see the hunts you own or collaborate on.
- The table shows 10 hunts per page by default (10, 25, 50 or 100), with **First page**, **Previous page**, **Page X of Y**, **Next page** and **Last page**.

The **Received packages** tab lists hunt packages from Forecast. See [Receive hunt packages from Forecast](#receive-hunt-packages-from-forecast).

## Plan a hunt

1. Select **Plan a hunt** in the page header.
2. Enter the **Title** (up to 200 characters) and the **Hypothesis** (up to 16,384 characters): what you expect to find if the activity happened, stated so the data can prove or refute it.
3. In **ATT&CK techniques**, enter up to 64 technique IDs separated by commas, in the form `T1558.003` or `T1110`.
4. Set the scope. All of it is optional:
   - **Data Views**: the Data Views the hunt searches. New steps start from the first one. Needs `data_views:read`.
   - **Indexes** and **Assets**: one Index name or pattern, or one host, account or other asset, per line, up to 64 each.
   - **Time range start** and **Time range end**: set both or neither.
   - **Scope notes**: boundaries and assumptions.
5. With `hunts:share`, choose the owner and add collaborators (up to 64). Without it, you are the owner.
6. Select **Plan hunt**. The hunt opens in **Planned**.

{% hint style="info" %}
Assigning an owner or collaborators notifies them and grants no access. Each person reads searches and evidence with their own permissions.
{% endhint %}

## Work in the hunt

The hunt page header shows the state line, for example **Active | updated 5 minutes ago**, and the next action for the state: **Start hunt**, **Conclude hunt** or **Plan follow-up hunt**. **More hunt actions** holds **Add step**, **Add note**, **Record finding**, **Edit hypothesis and scope** and **Assign owner and collaborators**. A disabled action names the reason, for example **Start the hunt to collect results, evidence and findings.**

The views below the header are:

| View | Contents |
| --- | --- |
| **Overview** | **Status**, **Owner**, **Collaborators**, **ATT&CK techniques**, **Time range**, **Data Views**, **Indexes**, **Assets**, start and end times; the **Hypothesis**; **Progress** with the counts of steps, findings, pinned evidence, linked searches and comments and what to do next; the **Conclusion** once concluded; and the package the hunt came from, if any. |
| **Steps** | The planned searches, and every search linked to the hunt. |
| **Timeline** | Pinned evidence, findings and notes by when the activity happened. |
| **Findings** | What the hunt established, and its handoffs. |
| **Comments** | Discuss the hunt with its team. |
| **History** | Changes, notes and handoffs. |

The page reads the hunt again every 30 seconds. Every change names the hunt revision it was made against: if someone else changed the hunt meanwhile, the command is refused and your input stays in the sheet.

## Plan and run steps

A step is a saved, read-only StrikeQL search with its time range and source. Plan the searches that would prove or refute the hypothesis, then run each in Discover. A hunt holds at most 200 steps.

1. Select **Add step** (on **Steps**, or in **More hunt actions**).
2. Enter the **Title** and the **StrikeQL** query.
3. Choose the **Time range**. Relative ranges move with the clock; absolute ranges rerun the same window. A new step starts from the hunt's time range, or the last 24 hours.
4. Choose the **Source**: **All data**, **A Data View** or **Index patterns**.
5. Optional: add a **Note** on why this search, and what a hit or a miss would mean.
6. Select **Add step**, or **Add and run in Discover** in the footer's **More actions** menu. The Control Plane checks that the query compiles against the source before saving.

{% code title="Kerberoasting step on the Windows pack Index" %}
```strikeql
_index = "windows" AND winlog.channel = "Security" AND winlog.event_id = 4769
  AND winlog.event_data.TicketEncryptionType = "0x17" AND winlog.event_data.Status = "0x0"
  AND NOT service.name = "*$" AND NOT service.name = "krbtgt"
| stats dc(service.name) AS service_accounts, values(service.name) AS services by actor.user.name, src_endpoint.ip
| where service_accounts >= 3
```
{% endcode %}

The **Steps** table shows each step's number, **Title**, **StrikeQL**, **Time range**, **Source**, **Status** (**Open** or **Done**) and **Result**. Select a step to open it:

- **Run in Discover** opens Discover with the step's query, range and source, already pointed at this hunt and step.
- **More actions** holds **Record result**, **Record finding from this step**, **Edit step**, **Comment on this step** and **Remove step**.

You can run a step while the hunt is **Planned**, but its results come back only once the hunt is **Active**.

### Bring results back

In Discover, open the tools menu (**Search actions**) and select **Add to hunt**. Choose the **Hunt** (only active hunts can be chosen) and **What to add**:

| What to add | Keeps |
| --- | --- |
| **This search** | The exact search execution, optionally as one **Step**'s results, with a **Search title** and an **Investigation note**. |
| **One event** | One record as pinned evidence. |
| **Selected query results** | Up to 100 records as pinned evidence. |
| **One field value** | One value of one record, with the **Field name**. |

Pinned evidence needs an **Evidence title** and **Why this matters**. A snapshot is limited to 8 MiB. You can also link a completed execution from **Query History** or a saved search version with **Link to hunt**. See [Act on search results](../analytics/discover-actions.md) and [Review your query history](../analytics/query-history.md).

To summarize what a step showed, open it, select **Record result**, write **What the step showed** and set **Status** to **Done**. A step marked done needs a summary.

**Linked searches**, under the steps, lists every linked execution or saved search with its **StrikeQL**, **Source**, **Matching records** and **Access**. Select one to read the captured search. **Remove link** in **More actions** removes it with a reason; the hunt keeps the removal.

### Evidence access

Pinned evidence and linked searches are read with your current permissions. The **Access** column shows:

| Access | Meaning |
| --- | --- |
| **Available** | Available with your current permissions. |
| **Check access on open** | Open it to read the captured records with your current permissions. |
| **Visible evidence** | Only the captured values your data permissions allow are shown. The original capture is preserved. |
| **Restricted** | Not shared with you, or your data permissions do not allow it. |
| **Unavailable** | The source, retained execution or a readable record could not be established. The link is preserved. |
| **Access changed** | The original execution no longer has its recorded access. Run the search again to capture new evidence. |
| **Removed** | Removed from the hunt. Its place in the history is retained. |
| **Version changed** | The saved version uses different query semantics. Review and save a new version before running it. |

## Pivot on evidence

Open a pinned item from the **Timeline** to read **Captured records visible to you**, with an **Evidence receipt** of the original and visible SHA-256 digests. Every value that names a host, user, IP address, process, hash or other scalar has a **Pivot** button.

1. Select **Pivot** beside the value.
2. Read the generated **StrikeQL**, for example `src_endpoint.ip = "203.0.113.45"`.
3. Adjust the **Time range**, a day either side of the record by default.
4. In **Search**, choose **All data** or only the record's Index.
5. Select **Pivot and open Discover**. The pivot is kept as a step of the hunt, and Discover opens with it.

A value containing `*` or `?` shows **The value contains * or ?**: StrikeQL reads them as wildcards inside a quoted value, so the pivot can match more than that exact value. Pivoting needs an active hunt.

## Read the timeline

**Timeline** orders pinned evidence, findings and dated notes by when the activity happened. Drag across the chart to focus the list on a range, and select **Clear range** to show everything. Select a row to open the evidence, the finding or the note.

- Select **Add note** to write an investigation note. **When it happened** places it at the time of the activity; without it, the note sits at the time you wrote it.
- Pinned items captured from another analyst's searches are counted in a banner instead; select **Open all pinned evidence** to open them with your access.
- The timeline shows the newest 2,000 notes. Every note stays in **History**.

## Record findings

A finding states what the evidence establishes. A hunt holds at most 500 findings, recorded while the hunt is active.

1. Select **Record finding**, or **Mark as finding** on a pinned item, or **Record finding from this step** on a step. A finding started from evidence or a step **Rests on** it.
2. Enter the **Title**, the **Severity**, **When it happened**, the **Notes** and the **StrikeQL** that shows the activity. That query becomes the Detection Rule's query if you hand the finding off.
3. Select **Record finding**.

The **Findings** table shows **Finding**, **Severity**, **Event time**, **Rests on**, **Case**, **Detection Rule** and **Recorded by**.

## Hand findings off

Handoffs work while the hunt is active and after it concludes.

- **To a case**: select up to 50 findings and choose **Open a case from these findings** or **Add to case** in the bulk bar, or open one finding and select **Add to case**. A new case takes a **Case title**, **Severity** and **Priority**, defaulting to the worst severity among the findings. The case gets a link to the hunt; evidence stays with the hunt under its own permissions. All selected findings are linked in one command, or none is. See [Manage cases](cases.md).
- **To a Detection Rule**: open a finding and select **Create Detection Rule** in **More actions**. Review the **Name**, **Severity**, **StrikeQL** and **Index patterns** (empty uses the hunt's Data View when it has exactly one, otherwise the realm's default Indexes), then select **Create Detection Rule**. Atlas creates a disabled rule tagged `hunt` with the hunt's ATT&CK techniques and links it to the finding. Review, approval and deployment happen in Detection Rules. See [Review and deploy a Detection Rule version](detection-rule-details.md).

A finding handed off to a case or a Detection Rule stays on the record and cannot be removed.

## Conclude a hunt

1. Select **Conclude hunt**.
2. Choose the **Outcome**:
   - **Confirmed**: the hypothesis held. Record at least one finding first.
   - **Refuted**: the activity was looked for in scope and not found.
   - **Inconclusive**: the data in scope could neither prove nor rule out the hypothesis.
3. Enter **Conclusion and the evidence it rests on**.
4. Optional: choose the **Case handoff**:
   - **Create a case**: enter the **Case title**, **Case severity** and **Case priority**. The case holds the hypothesis, the conclusion and a link to the hunt.
   - **Link an existing case**: search and select the case.
5. Optional: set **Detection reference** to **Link an existing Detection Rule** and select it.
6. Select **Conclude hunt**.

After a **Confirmed** conclusion, a linked search execution can also become a Detection Rule: open it under **Linked searches** and select **Create Detection Rule**. Enter the **Detection name**, **Severity** and **Why this finding needs a detection**, include 1 to 100 pinned items as supporting evidence, declare 1 to 64 telemetry requirements (**Index**, **Field** or **Event type**, with an optional maximum age of 60 to 2,592,000 seconds and, for an Index, a minimum retention of 1 to 3,650 days), then select **Create Detection Rule**.

To continue the work, select **Plan follow-up hunt**. The new hunt starts from the concluded hunt's hypothesis, techniques and scope, titled `Follow-up | <title>`.

## Discuss and review activity

**Comments** and **History** are separate sections in the hunt menu:

- **Comments**: write in **New comment** and select **Post comment**. The owner, collaborators and anyone with `hunts:manage` can comment, also on a concluded hunt. Comments never change the investigation record. You can remove your own comment; the hunt keeps its place, author and time.
- **History**: every change, note and handoff, newest first, with **Time**, **Change**, **By**, **Status after** and **Details**, matching Alert and Case history. The status comes from the recorded lifecycle change; other entries show **Not recorded**. Filter by **Type** (**Changes**, **Notes**, **Journal findings**). The list holds still while you page; go back to its first page to see newer activity. Select a row to read the recorded change and its **Hunt revision**.

## Receive hunt packages from Forecast

When Forecast runs in the same deployment, it can deliver hunt packages built from its intelligence. The **Received packages** tab lists each package with **From**, **Outcome**, **Recall**, **Proposed queries** and **Received**. Select an accepted package to open its hunt.

- An accepted package creates a **Planned** hunt with no owner. The hunt shows **No owner**; assign one with **Assign owner and collaborators** before you can start it.
- StrikeQL queries in the package are compiled against the scope's Indexes when it arrives. On the hunt's **Overview**, each proposed query offers **Add as step** and **Open in Discover**. Queries in other languages are kept as reference only.
- When Forecast recalls the package and nobody has worked the hunt, the hunt is archived and read-only, with the recall reason in the **Archived** banner. An archived hunt leaves the **Hunts** list but still opens from its package row or link. When the hunt is already in use, Atlas keeps it, shows **Intelligence withdrawn** and records **Recall requested | kept, HUNT_PACKAGE_IN_USE**.

A refused package shows **Refused |** and its code:

| Refusal code | Meaning |
| --- | --- |
| `HUNT_PACKAGE_QUERY_LANGUAGE_UNSUPPORTED` | The package contains no StrikeQL query. |
| `HUNT_PACKAGE_QUERIES_INVALID` | A query's title, text or rationale is empty or too long. |
| `HUNT_PACKAGE_QUERY_INVALID` | A StrikeQL query did not compile against the scope. |
| `HUNT_PACKAGE_SCOPE_INVALID` | The scope cannot be resolved, for example an unknown Index. |
| `HUNT_PACKAGE_DEFINITION_INVALID` | The hypothesis, title or techniques fail validation. |
| `PACKAGE_DIGEST_MISMATCH` | The package content does not match its SHA-256. |

See [Working with other products](../working-with-other-products.md).

## What each state allows

| Work | Planned | Active | Concluded |
| --- | --- | --- | --- |
| Edit hypothesis and scope, add steps and notes, assign people | Yes | Yes | No |
| Link searches, pin evidence, pivot, record step results and findings | No | Yes | No |
| Hand findings off to a case or a Detection Rule | No | Yes | Yes |
| Comment | Yes | Yes | Yes |

An archived hunt allows nothing.

## Permissions

| Action | Permission |
| --- | --- |
| View hunts, received packages and activity | `hunts:read` |
| **Plan a hunt**, **Start hunt**, steps, notes, findings, **Add to hunt**, **Link to hunt**, **Pivot**, **Plan follow-up hunt** | `hunts:manage` |
| **Assign owner and collaborators** | `hunts:share` |
| **Conclude hunt**, hand findings off | `hunts:conclude` |
| Create a case on conclusion or from findings | `hunts:conclude`, `cases:read` and `cases:create` |
| Link an existing case | `hunts:conclude`, `cases:read` and `cases:update` |
| **Create Detection Rule** from a finding or a linked search | `hunts:conclude`, `detection_rules:read` and `detection_rules:manage` |
| **Post comment** | `hunts:read`, and being the owner or a collaborator, or holding `hunts:manage` |

## Troubleshooting

| Message | Cause and fix |
| --- | --- |
| **Requires hunts:manage.** | Your role cannot plan or work hunts. |
| `CONFLICT`: `assign an owner before starting this hunt` | A package created the hunt. Assign an owner first. |
| `CONFLICT`: `this hunt is already active` | The hunt was started already. |
| `CONFLICT`: `start the hunt before concluding it` | Select **Start hunt** first. |
| `CONFLICT`: `start the hunt before collecting results, evidence or findings` | The hunt is still planned. |
| `CONFLICT`: `record at least one finding before concluding the hypothesis as confirmed` | Record a finding, or choose another outcome. |
| `CONFLICT`: `a concluded hunt is immutable; start a follow-up hunt` | Select **Plan follow-up hunt**. |
| `CONFLICT`: `the hunt changed; reload before applying this command` | Someone else changed the hunt. Reload it and repeat the action. |
| `CONFLICT`: `this hunt was archived when the package it came from was recalled; it is read-only` | The package was recalled in Forecast. |
| `VALIDATION_001`: `select at most 64 distinct ATT&CK techniques` | Remove duplicate or extra technique IDs. |
| `VALIDATION_001`: `techniques must use T1234 or T1234.001 identifiers` | Use technique IDs, not names. |
| `CONFLICT`: `that execution is already linked` | The execution is already under **Linked searches**. |
| `VALIDATION_001`: `evidence snapshot exceeds 8 MiB` | Pin fewer records. |
| **Only the owner, a collaborator or someone with hunts:manage can comment.** | Ask the owner to add you as a collaborator. |

## Next steps

- [Manage cases](cases.md)
- [Create a Detection Rule](detection-rules.md)
- [Act on search results](../analytics/discover-actions.md)
- [Working with other products](../working-with-other-products.md)
