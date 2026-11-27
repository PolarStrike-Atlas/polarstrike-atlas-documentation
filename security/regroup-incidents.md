---
description: "Merge incidents, reverse a merge, split alerts into a new incident or detach an alert, with every decision recorded and reversible where the evidence allows."
tags: [Incidents, Security Operations, Grouping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Regroup incident alerts

Regrouping changes which alerts an incident holds. Four decisions exist: merge, unmerge, split and detach. Each one is checked against the incident revisions you reviewed and recorded on the incident's **Grouping decisions** tab with the alerts it moved and your reason. An incident is defined on [Manage incidents](incidents.md).

## Before you begin

- Your role grants `incidents:update`. See [Permissions reference](../reference/permissions.md).
- The incident is in `open`, `investigating` or `contained`. Resolved, closed and merged incidents cannot be merged, split or have alerts detached. See [Manage incidents](incidents.md).
- No proposed extension is pending on the incident. A pending extension blocks **Merge**. See [Review incident proposals](incident-candidates.md).

## Merge two incidents

1. Open the incident whose alerts should move.
2. Select **Merge**.
3. Search **Find an active incident** and choose the **Target incident**. Check **Reviewed target**.
4. Enter the **Reason** (up to 4,000 characters).
5. Select **Merge incidents**.

Every alert moves to the target. This incident becomes `merged`, keeps its full history and links to the target under **Merged**. Its response target now belongs to the target incident.

## Reverse a merge

1. Open the merged incident. The **Merged** section links to the target incident with `Open INC-<n>`.
2. Select **Unmerge**. **Reviewed merge** shows the target and the number of **Alerts returning**.
3. Enter the **Reason** and select **Unmerge incident**.

The alerts the merge moved return, and the incident returns to the status it had before the merge. The merge stays in both histories and the reversal is recorded as its own decision.

An unmerge is refused when it would undo later work:

| Situation | Code | Fix |
| --- | --- | --- |
| The target was later merged into another incident | `INCIDENT_UNMERGE_UNSAFE` | Unmerge the target first. |
| The target is closed | `INCIDENT_UNMERGE_UNSAFE` | Its alerts belong to a final record and cannot be taken back. |
| The target is resolved | `INCIDENT_UNMERGE_UNSAFE` | Reopen the target first. |
| Alerts the merge moved were later split or detached | `INCIDENT_UNMERGE_UNSAFE` | Reversing now would take evidence from another decision. |
| The incident is not `merged` | `INCIDENT_NOT_MERGED` | Only a merged incident can be unmerged. |
| The merge record cannot be read | `INCIDENT_MERGE_RECORD_MISSING` | The merge cannot be reversed. |

## Split alerts into a new incident

1. On the incident, select **Split**.
2. Select 1 to 500 alerts to move. At least one alert must stay.
3. Enter the **New incident title** (up to 400 characters), choose the **Priority** and enter the **Reason**.
4. Select **Split incident**.

The selected alerts move to a new incident. The original incident keeps its other alerts and its full history.

## Detach an alert

1. On the **Evidence** tab, find the alert under **Alerts**.
2. Use the **Detach alert** row action.
3. Enter the **Reason** and select **Detach alert**.

The alert leaves the incident and keeps its evidence. The compiler does not add it to an incident again on its own. An incident must keep at least one alert.

## Read grouping decisions

The **Grouping decisions** tab lists each decision, in the form `Merged INC-<n> into INC-<m>`, with the number of **Alerts** moved, the **Reviewed revisions** of source and target, the **Reason** and when it was **Decided**.

## Permissions

| Action | Permission |
| --- | --- |
| **Merge**, **Unmerge**, **Split**, **Detach alert** | `incidents:update` |
| Choose a priority when splitting | `incidents:update` |

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| `CONFLICT`: `INC-<n> is <status>; only open, investigating or contained incidents can be merged, split or have alerts detached` | Reopen the incident or choose an active one. |
| `CONFLICT`: `a split must leave at least one alert on INC-<n>; merge or close the incident instead` | Leave at least one alert, or merge the incident. |
| `CONFLICT`: `the incident's alerts changed during the split; reload it and select again` | Another decision moved alerts. Reload and select again. |
| `CONFLICT`: `the incident's alerts changed; reload it before detaching` | Reload the incident and repeat the detach. |
| `VALIDATION_001`: `select between 1 and 500 alerts to split` | Select 1 to 500 alerts. |
| `VALIDATION_001`: `choose another incident to merge into` | The target is the same incident. |

## Next steps

- [Manage incidents](incidents.md)
- [Review incident proposals](incident-candidates.md)
- [Manage cases](cases.md)
