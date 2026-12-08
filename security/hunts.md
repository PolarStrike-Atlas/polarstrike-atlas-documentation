---
description: "Plan a hypothesis-driven hunt, work it through steps with saved StrikeQL searches, pin evidence and pivot on it, record findings, conclude it as Confirmed, Refuted or Inconclusive, and hand findings to a case or a Detection Rule."
tags: [Hunts, Threat hunting, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Run a hunt

A hunt tests a hypothesis against your data. It keeps the hypothesis, the ATT&CK techniques it tests and its scope, then the searches you run, the evidence you pin, the findings you record and the conclusion. A concluded hunt carries one outcome: **Confirmed**, **Refuted** or **Inconclusive**.

| You want to | Read |
| --- | --- |
| Find a hunt | [Find a hunt](#find-a-hunt) |
| Start a new hunt | [Plan a hunt](#plan-a-hunt) |
| Find your way around a hunt | [Work in the hunt](#work-in-the-hunt) |
| Plan and run the searches | [Plan and run steps](#plan-and-run-steps) |
| Search from a value in the evidence | [Pivot on evidence](#pivot-on-evidence) |
| Record what the evidence shows | [Record findings](#record-findings) |
| Pass findings to a case or a rule | [Hand findings off](#hand-findings-off) |
| Finish the hunt | [Conclude a hunt](#conclude-a-hunt) |

Open **Security Operations**, then **Hunts**. A concluded hunt is frozen: only handoffs of its findings and comments continue, and later work goes into a follow-up hunt.

## Find a hunt

<figure><picture><source srcset="../.gitbook/assets/atlas-security-hunts-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-hunts-list.webp" alt="The Hunts tab with Plan a hunt, the Status and Assignment filters, and hunts with their status, outcome, hypothesis and ATT&CK techniques"></picture><figcaption><p>Hunts</p></figcaption></figure>

1. **Hunts** lists the hunts. **Received packages** lists the hunt packages Forecast delivered. See [Receive hunt packages from Forecast](#receive-hunt-packages-from-forecast).
2. **Plan a hunt** starts a new hunt. See [Plan a hunt](#plan-a-hunt).
3. **Status** shows only **Planned**, **Active** or **Concluded** hunts.
4. **Assignment** with **Assigned to me** shows the hunts you own or work on.
5. **Outcome.** **Confirmed**, **Refuted** or **Inconclusive** once the hunt is concluded, otherwise **Not concluded**.
6. **ATT&CK techniques.** The techniques the hunt tests.

**Search titles and hypotheses** searches every hunt, not only the page shown. Select a row to open the hunt.

## Plan a hunt

<figure><picture><source srcset="../.gitbook/assets/atlas-security-hunts-plan-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-hunts-plan.webp" alt="The Plan a hunt sheet with the title, the hypothesis, an ATT&CK technique and the Index the hunt searches"></picture><figcaption><p>Plan a hunt</p></figcaption></figure>

Select **Plan a hunt**, then:

1. **Title.** What the hunt is about, up to 200 characters.
2. **Hypothesis.** What you expect to find if the activity happened, stated so the data can prove or refute it.
3. **ATT&CK techniques.** Up to 64 technique IDs separated by commas, such as T1558.003 or T1110.
4. **Data Views.** The Data Views the hunt searches. New steps start from them.
5. **Indexes.** One Index name or pattern per line, up to 64. Below it, **Assets** takes one host, account or other asset per line, **Time range start** and **Time range end** bound the hunt (set both or neither), and **Scope notes** record boundaries and assumptions.
6. **Plan hunt** saves the hunt as **Planned**.

If you may assign people, choose the owner and add up to 64 collaborators at the end of the sheet. Otherwise you are the owner.

{% hint style="info" %}
Assigning an owner or collaborators notifies them and grants no access. Each person reads searches and evidence with their own permissions.
{% endhint %}

## Work in the hunt

<figure><picture><source srcset="../.gitbook/assets/atlas-security-hunt-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-hunt-overview.webp" alt="An active hunt with Conclude hunt, More hunt actions, the menu of its sections, its scope, its hypothesis and its progress"></picture><figcaption><p>A hunt</p></figcaption></figure>

1. **Conclude hunt.** The next step for the hunt's state: **Start hunt** for a planned hunt, **Conclude hunt** for an active one, **Plan follow-up hunt** for a concluded one.
2. **More hunt actions** offers **Add step**, **Add note**, **Record finding**, **Edit hypothesis and scope** and **Assign owner and collaborators**. An action you cannot use yet says why, for example **Start the hunt to collect results, evidence and findings.**
3. **Hunt sections.** **Overview** and **Steps**; **Linked searches** and **Timeline**; **Findings**; **Comments** and **History**.
4. **Hypothesis.** What the hunt tests, with its scope notes. Above it, the hunt's status, owner, collaborators, techniques, time range, Data Views, Indexes and assets.
5. **Progress.** How many steps, findings, pinned items, linked searches and comments the hunt holds, and what to do next.

A concluded hunt also shows its **Conclusion**, and a hunt from Forecast shows the package it came from. The page reads the hunt again every 30 seconds. If someone else changed the hunt while you worked, your change is refused and your input stays in the sheet: reload and apply it again.

## Plan and run steps

A step is a saved, read-only StrikeQL search with its time range and source. Plan the searches that would prove or refute the hypothesis, then run each in Discover. A hunt holds at most 200 steps.

1. Select **Add step**, on **Steps** or in **More hunt actions**.
2. Enter the **Title** and the **StrikeQL** query.
3. Choose the **Time range**. A relative range moves with the clock; an absolute range reruns the same window. A new step starts from the hunt's time range, or the last 24 hours.
4. Choose the **Source**: **All data**, **A Data View** or **Index patterns**.
5. Optionally, add a **Note** on why this search, and what a hit or a miss would mean.
6. Select **Add step**, or **Add and run in Discover** in **More actions**. Atlas checks that the query is valid for the source before it saves the step.

{% code title="Windows Index | a Kerberoasting step: RC4 tickets for three or more services" %}
```strikeql
_index = "windows" AND winlog.channel = "Security" AND winlog.event_id = 4769
  AND winlog.event_data.TicketEncryptionType = "0x17" AND winlog.event_data.Status = "0x0"
  AND NOT service.name = "*$" AND NOT service.name = "krbtgt"
| stats dc(service.name) AS service_accounts, values(service.name) AS services by actor.user.name, src_endpoint.ip
| where service_accounts >= 3
```
{% endcode %}

The **Steps** table shows each step with its **Title**, **StrikeQL**, **Time range**, **Source**, **Status** (**Open** or **Done**) and **Result**. Select a step: **Run in Discover** opens Discover with the step's query, range and source, already linked to this hunt and step. **More actions** offers **Record result**, **Record finding from this step**, **Edit step**, **Comment on this step** and **Remove step**.

You can run a step while the hunt is planned, but results come back to the hunt only once it is active.

### Bring results back

In Discover, open **Search actions** and select **Add to hunt**. Choose the **Hunt** (only active hunts are offered) and **What to add**:

| What to add | Keeps |
| --- | --- |
| **This search** | The exact search, optionally as one **Step**'s results, with a **Search title** and an **Investigation note**. |
| **One event** | One record as pinned evidence. |
| **Selected query results** | Up to 100 records as pinned evidence. |
| **One field value** | One value of one record, with the **Field name**. |

Pinned evidence needs an **Evidence title** and **Why this matters**, and one snapshot holds at most 8 MiB. You can also link a finished search from **Query History**, or a saved search version, with **Link to hunt**. See [Act on search results](../analytics/discover-actions.md) and [Review your query history](../analytics/query-history.md).

To summarize what a step showed, open it, select **Record result**, write **What the step showed** and set **Status** to **Done**.

**Linked searches** lists every linked search with its **StrikeQL**, **Source**, **Matching records** and **Access**. Select one to read the captured search. **Remove link** in **More actions** removes it with a reason, and the hunt keeps the removal.

### Evidence access

Pinned evidence and linked searches are read with your current permissions. The **Access** column shows:

| Access | Meaning |
| --- | --- |
| **Available** | You can read it with your current permissions. |
| **Check access on open** | Open it to read the captured records with your current permissions. |
| **Visible evidence** | Only the captured values your data permissions allow are shown. The original capture is kept. |
| **Restricted** | It is not shared with you, or your data permissions do not allow it. |
| **Unavailable** | The source, the kept search or a readable record could not be found. The link is kept. |
| **Access changed** | The original search no longer has the access it was recorded with. Run the search again to capture new evidence. |
| **Removed** | It was removed from the hunt. Its place in the history is kept. |
| **Version changed** | The saved search version reads differently now. Review and save a new version before you run it. |

## Pivot on evidence

Open a pinned item from **Timeline** to read **Captured records visible to you**, with an **Evidence receipt** of its digests. Every value that names a host, user, address, process, hash or other single value has a **Pivot** button.

1. Select **Pivot** beside the value.
2. Read the **StrikeQL** it writes, for example `src_endpoint.ip = "203.0.113.45"`.
3. Adjust the **Time range**, a day either side of the record by default.
4. In **Search**, choose **All data** or only the record's Index.
5. Select **Pivot and open Discover**. The pivot is kept as a step of the hunt, and Discover opens with it.

A value with `*` or `?` in it shows **The value contains * or ?**: StrikeQL reads them as wildcards even inside quotes, so the pivot can match more than that exact value. Pivoting needs an active hunt.

## Read the timeline

**Timeline** orders pinned evidence, findings and dated notes by when the activity happened. Drag across the chart to focus the list on a range, and select **Clear range** to show everything again. Select a row to open it.

- Select **Add note** to write an investigation note. **When it happened** places it at the time of the activity; without it, the note sits at the time you wrote it.
- Pinned items captured from another analyst's searches are counted in a banner instead. Select **Open all pinned evidence** to open them with your access.
- The timeline shows the newest 2,000 notes. Every note stays in **History**.

## Record findings

A finding states what the evidence establishes. A hunt holds at most 500 findings, recorded while it is active.

1. Select **Record finding**, **Mark as finding** on a pinned item, or **Record finding from this step** on a step. A finding started from evidence or a step **Rests on** it.
2. Enter the **Title**, the **Severity**, **When it happened**, the **Notes** and the **StrikeQL** that shows the activity. That query becomes the Detection Rule's query if you hand the finding off.
3. Select **Record finding**.

The **Findings** table shows each **Finding** with its **Severity**, **Event time**, what it **Rests on**, its **Case**, its **Detection Rule** and who **Recorded by**.

## Hand findings off

Handoffs work while the hunt is active and after it is concluded.

- **To a case.** Select up to 50 findings and choose **Open a case from these findings** or **Add to case** in the bar above the table, or open one finding and select **Add to case**. A new case takes a **Case title**, **Severity** and **Priority**, which start at the worst severity among the findings. The case links back to the hunt, and the evidence stays with the hunt under its own permissions. Either all selected findings are linked, or none. See [Manage cases](cases.md).
- **To a Detection Rule.** Open a finding and select **Create Detection Rule** in **More actions**. Review the **Name**, **Severity**, **StrikeQL** and **Index patterns**, then select **Create Detection Rule**. Left empty, the Index patterns follow the hunt's Data View when it has exactly one. Atlas creates a disabled rule tagged `hunt`, with the hunt's ATT&CK techniques, and links it to the finding. See [Review and deploy a Detection Rule version](detection-rule-details.md).

A finding handed off to a case or a Detection Rule stays on the record and cannot be removed.

## Conclude a hunt

1. Select **Conclude hunt**.
2. Choose the **Outcome**:
   - **Confirmed**: the hypothesis held. Record at least one finding first.
   - **Refuted**: the activity was looked for in scope and not found.
   - **Inconclusive**: the data in scope could neither prove nor rule out the hypothesis.
3. Enter **Conclusion and the evidence it rests on**.
4. Optionally, choose a **Case handoff**: **Create a case** with its **Case title**, **Case severity** and **Case priority**, or **Link an existing case**. A new case holds the hypothesis, the conclusion and a link to the hunt.
5. Optionally, set **Detection reference** to link an existing Detection Rule.
6. Select **Conclude hunt**.

After a **Confirmed** conclusion, a linked search can also become a Detection Rule: open it under **Linked searches** and select **Create Detection Rule**. Enter the **Detection name**, **Severity** and **Why this finding needs a detection**, include 1 to 100 pinned items as supporting evidence and declare 1 to 64 data requirements (an **Index**, **Field** or **Event type**), then select **Create Detection Rule**.

To continue the work, select **Plan follow-up hunt**. The new hunt starts from the concluded hunt's hypothesis, techniques and scope, with the title `Follow-up | ` and the old title.

## Discuss and review activity

- **Comments.** Write in **New comment** and select **Post comment**. The owner, the collaborators and anyone who manages hunts can comment, also on a concluded hunt. Comments never change the investigation record. You can remove your own comment; the hunt keeps its place, author and time.
- **History.** Every change, note and handoff, newest first, with **Time**, **Change**, **By**, **Status after** and **Details**. Filter by **Type**: **Changes**, **Notes** or **Journal findings**. Select a row to read the recorded change.

## Receive hunt packages from Forecast

When Forecast runs in the same deployment, it can deliver hunt packages built from its intelligence. **Received packages** lists each package with **From**, **Outcome**, **Recall**, **Proposed queries** and **Received**. Select an accepted package to open its hunt.

- An accepted package creates a planned hunt with **No owner**. Assign one with **Assign owner and collaborators** before you start it.
- The package's StrikeQL queries are checked against the scope's Indexes when it arrives. On the hunt's **Overview**, each proposed query offers **Add as step** and **Open in Discover**. Queries in other languages are kept as reference only.
- When Forecast recalls the package and nobody has worked the hunt yet, the hunt is archived and read-only, with the reason in the **Archived** banner. An archived hunt leaves the **Hunts** list, but still opens from its package. When the hunt is already in use, Atlas keeps it and shows **Intelligence withdrawn**.

A package Atlas refuses shows **Refused** and the reason: it has no StrikeQL query, a query is empty, too long or not valid for its scope, the scope names an unknown Index, the hypothesis, title or techniques are not valid, or the content does not match its digest. See [Working with other products](../working-with-other-products.md).

## What each state allows

| Work | Planned | Active | Concluded |
| --- | --- | --- | --- |
| Edit the hypothesis and scope, add steps and notes, assign people | Yes | Yes | No |
| Link searches, pin evidence, pivot, record step results and findings | No | Yes | No |
| Hand findings off to a case or a Detection Rule | No | Yes | Yes |
| Comment | Yes | Yes | Yes |

An archived hunt allows nothing.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See hunts, received packages and activity | `hunts:read` |
| **Plan a hunt**, **Start hunt**, steps, notes, findings, **Add to hunt**, **Link to hunt**, **Pivot**, **Plan follow-up hunt** | `hunts:manage` |
| **Assign owner and collaborators** | `hunts:share` |
| **Conclude hunt**, hand findings off | `hunts:conclude` |
| Create a case when concluding or from findings | `hunts:conclude`, `cases:read` and `cases:create` |
| Link an existing case | `hunts:conclude`, `cases:read` and `cases:update` |
| **Create Detection Rule** from a finding or a linked search | `hunts:conclude`, `detection_rules:read` and `detection_rules:manage` |
| Choose Data Views in the scope | `data_views:read` |
| **Post comment** | `hunts:read`, and being the owner or a collaborator, or holding `hunts:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Requires hunts:manage.** | Your role cannot plan or work hunts. | Ask an administrator for the permission. |
| **No owner** | A received package created the hunt. | Select **Assign owner and collaborators**, then start the hunt. |
| **Start the hunt to collect results, evidence and findings.** | The hunt is still planned. | Select **Start hunt**. |
| **Confirmed** is refused | A confirmed hunt needs at least one finding. | Record a finding, or choose another outcome. |
| Your change is refused because the hunt changed | Someone else changed the hunt first. | Reload the hunt and apply the change again. |
| A concluded hunt cannot be changed | Concluded hunts are frozen. | Select **Plan follow-up hunt**. |
| **Archived** | Forecast recalled the package before anyone worked the hunt. | Nothing: the hunt is read-only. |
| The techniques are refused | A technique is not an ID such as T1110 or T1558.003, is listed twice, or there are more than 64. | Use technique IDs, each once. |
| The evidence is refused as too large | The snapshot is over 8 MiB. | Pin fewer records. |
| **Only the owner, a collaborator or someone with hunts:manage can comment.** | You are not on the hunt's team. | Ask the owner to add you as a collaborator. |

## Next steps

- [Manage cases](cases.md)
- [Create a Detection Rule](detection-rules.md)
- [Act on search results](../analytics/discover-actions.md)
- [Working with other products](../working-with-other-products.md)
