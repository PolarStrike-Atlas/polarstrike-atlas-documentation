---
description: "Read the MITRE ATT&CK coverage matrix on Detection Rules: how rules are placed under tactics, what each colour means, and how to find tactics with no live detection."
tags: [MITRE ATT&CK, Detection Rules, Coverage, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Read MITRE ATT&CK coverage

MITRE ATT&CK is a public catalog of adversary tactics (the goal, such as Credential Access, ID `TA0006`) and techniques (the method, such as Kerberoasting, ID `T1558.003`). Atlas places every Detection Rule in your realm under the tactics its techniques belong to and shows the result in the **MITRE ATT&CK coverage** section above the Detection Rules table. The colour of each entry is the data coverage of the rules behind it: whether the data those rules need is arriving.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`). The section starts collapsed to one summary line, for example **42 techniques mapped | 30 live | 8 degraded | 4 blind**. Select **Show matrix** to open the matrix, titled **Techniques by tactic**, and **Hide matrix** to close it again. The Console remembers your choice in this browser.

<figure><picture><source srcset="../.gitbook/assets/atlas-mitre-coverage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-mitre-coverage.png" alt="The MITRE ATT&CK coverage matrix with tactic columns and technique cells marked Covered, At risk, Gap or Disabled"></picture><figcaption><p>The coverage matrix above the Detection Rules table.</p></figcaption></figure>

## Before you begin

- `detection_rules:read`. See [Permissions](../reference/permissions.md).
- Detection Rules with ATT&CK techniques, from a pack or your own rules. See [Install a pack](../data-ingest/packs.md) and [Create a Detection Rule](detection-rules.md).
- Data coverage checked on the rules you rely on. See [Tune a Detection Rule](detection-rule-tuning.md#watch-the-rules-data-requirements).

## How a rule is placed

The matrix covers every Detection Rule in the realm, not only the rules on the current page of the table. The Control Plane places each rule from three things it carries:

| Source | Examples |
| --- | --- |
| **Techniques** (`mitre_techniques`) and technique tags | `T1558.003`, `attack.t1558.003` |
| **Tactics** (`mitre_tactics`) | **Credential Access**, `credential-access`, `TA0006` |
| Tactic tags | `credential-access`, `attack.credential_access`, `attack.ta0006` |

Each technique goes under:

1. The tactics the rule states (field or tag) that ATT&CK also lists for the technique.
2. When none of them match, every tactic the rule states.
3. When the rule states no tactic, the tactics ATT&CK lists for the technique. A sub-technique such as `T1558.003` takes the tactics of its parent, `T1558`.
4. When none of these apply, the **Tactic not declared** column.

For example, the Windows pack rule **Kerberoasting: RC4 service tickets for several accounts** has the technique `T1558.003` and the tag `credential-access`, so it is placed under **Credential Access**. The AI/LLM Security App pack rule **Model response blocked or redacted** maps the MITRE ATLAS technique `AML.T0057`, which has no Enterprise tactic, so it appears under **Tactic not declared**.

The tactic columns follow the kill chain:

| Tactic | ID | Tactic | ID |
| --- | --- | --- | --- |
| Reconnaissance | `TA0043` | Discovery | `TA0007` |
| Resource Development | `TA0042` | Lateral Movement | `TA0008` |
| Initial Access | `TA0001` | Collection | `TA0009` |
| Execution | `TA0002` | Command and Control | `TA0011` |
| Persistence | `TA0003` | Exfiltration | `TA0010` |
| Privilege Escalation | `TA0004` | Impact | `TA0040` |
| Defense Evasion | `TA0005` | | |
| Credential Access | `TA0006` | | |

## Read the matrix

The metrics row shows:

| Metric | Meaning |
| --- | --- |
| **Live tactic coverage** | Tactics in the **Covered** state, out of all tactics shown. |
| **Mapped techniques** | Distinct technique IDs placed under any tactic. |
| **At-risk tactics** | Tactics in the **At risk** state. |
| **Coverage gaps** | Tactics in the **Gap** or **Disabled** state. |
| **Supporting rules** | Rules in the realm with a deployed version. |

Tactics that have techniques get a column; the columns wrap onto more rows instead of scrolling sideways. Each technique cell shows the technique ID, its name, the number of rules placed there and its state. Hover a cell to read its counts after the technique name, for example **2 mapped rules, 2 deployed, 1 with live data**. A column shows eight techniques; select **Show N more techniques** to see the rest. Tactics with no technique are listed once, on one line under **No mapped techniques**.

Each tactic and technique carries one state, from the data coverage of the rules placed under it:

| State | Meaning |
| --- | --- |
| **Covered** | At least one deployed rule has live data at its last coverage check. |
| **At risk** | Deployed rules are placed here, but none has live data: their data is degraded, not confirmed or not checked yet, or the rule is disabled. |
| **Gap** | No rule is placed here, or every deployed rule placed here is blind (none of its Indexes received events). |
| **Disabled** | Rules are placed here, but none has a deployed version. |

Each rule's **Data coverage** view shows the state behind these colours. See [Tune a Detection Rule](detection-rule-tuning.md#watch-the-rules-data-requirements). **Learn more** in the matrix header opens this page.

## Find gaps

1. Select **Show matrix**, then **Attention** to show only entries that are **At risk**, **Gap** or **Disabled**. **All** shows everything and **Covered** shows only covered entries.
2. Type a tactic name, a tactic ID or a technique ID in **Search tactics or techniques**, for example `T1558`.
3. For an **At risk** or **Gap** entry, find the rules behind it in the table below: the **ATT&CK** column lists each rule's techniques, and **Search name, description or tags** finds the technique tag pack rules carry, for example `attack.t1558.003`. Open a rule and its **Data coverage** view.

## Map a rule to ATT&CK

1. Open the rule and select **Edit draft** (or **Create rule** in the page header for a new rule).
2. Under **MITRE ATT&CK**, select the **Tactics**, for example **Credential Access**.
3. Under **Techniques**, enter the technique IDs, for example `T1558.003`, pressing Enter or a comma after each.
4. Save the draft, then submit, approve and deploy it. See [Review and deploy a Detection Rule version](detection-rule-details.md).

A rule without stated tactics is still placed from its techniques. State tactics when a technique belongs to several tactics and the rule detects only one of them.

## Permissions

| Action | Permission |
| --- | --- |
| Read the matrix | `detection_rules:read` |
| Change a rule's tactics and techniques | `detection_rules:manage` |
| Approve the draft | `detection_rules:approve` |
| Deploy the draft | `detection_rules:deploy` |

## Troubleshooting

| Message | Cause | Fix |
| --- | --- | --- |
| **The coverage summary is unavailable. Open to retry.** | The summary line could not be loaded. | Select **Show matrix**. |
| **ATT&CK coverage is unavailable** | The coverage summary could not be loaded. The message shows the Control Plane's reason. | Select **Try again**. If it persists, check your `detection_rules:read` permission. |
| **No matching ATT&CK coverage** | The search or filter hides every entry. | Select **Reset view**. |
| Many entries show **At risk** | The rules have not had a coverage check since they were deployed, or their checks are older than the realm's recheck window. | Open a rule's **Data coverage** view and select **Check coverage now**. |

## Next steps

- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Install a pack](../data-ingest/packs.md)
