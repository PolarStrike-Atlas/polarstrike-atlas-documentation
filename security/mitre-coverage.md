---
description: "Read the MITRE ATT&CK coverage of your Detection Rules: how rules are placed under tactics, what each colour means, which techniques have no live detection, and which packs would add coverage."
tags: [MITRE ATT&CK, Detection Rules, Coverage, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Read MITRE ATT&CK coverage

MITRE ATT&CK is a public catalog of adversary tactics (the goal, such as Credential Access, `TA0006`) and techniques (the method, such as Kerberoasting, `T1558.003`). **ATT&CK coverage** places every Detection Rule in your tenant under the tactics its techniques belong to, and colours each entry by whether the data those rules need is arriving.

| You want to | Read |
| --- | --- |
| Open the coverage and read its figures | [Open the coverage](#open-the-coverage) |
| See which techniques your rules cover | [Read the matrix](#read-the-matrix) |
| Find techniques with no live detection | [Find gaps](#find-gaps) |
| See the rules behind a technique or tactic | [Open a technique or a tactic](#open-a-technique-or-a-tactic) |
| Close a gap | [Close a gap](#close-a-gap) |
| Understand where a rule lands | [How a rule is placed](#how-a-rule-is-placed) |

## Open the coverage

<figure><picture><source srcset="../.gitbook/assets/atlas-security-coverage-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-coverage-overview.webp" alt="The ATT&CK coverage tab of Detection Rules with its views, the coverage figures, Navigator layer, the search, Colour by and Hide sub-techniques"></picture><figcaption><p>ATT&CK coverage</p></figcaption></figure>

Open **Detection Rules** under **Security Operations**:

1. **ATT&CK coverage.** The tab beside **Rules** and **Detection health**.
2. **Matrix** shows **Techniques by tactic**. **Techniques**, **Packs that add coverage** and **Rules without a technique** show the same coverage as tables, with their number of rows.
3. **Techniques covered**, **Tactics with live coverage**, **Rules with live data** (of the deployed rules) and **Degraded or blind** (rules whose data is missing or stale).
4. **Navigator layer** downloads the coverage as a layer for MITRE ATT&CK Navigator, coloured the same way. **How it is measured** opens this page.
5. **Search tactics or techniques** finds a tactic by name or ID, or a technique by ID or name, for example `T1558`. **Coverage** keeps only the states you choose.
6. **Colour by** switches the cells between **Colour by coverage** and **Colour by number of rules**.
7. **Hide sub-techniques** folds each sub-technique into its technique. **Show sub-techniques** brings them back.

## Read the matrix

<figure><picture><source srcset="../.gitbook/assets/atlas-security-coverage-matrix-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-coverage-matrix.webp" alt="The ATT&CK matrix with the coverage legend, tactic columns of techniques coloured by coverage, and the counts and rules of one technique"></picture><figcaption><p>Techniques by tactic</p></figcaption></figure>

1. The coverage legend counts the techniques in each state. Select a state to hide or show it, or **Only** to keep it alone. **Show all** brings every state back.
2. A tactic column shows how many of its techniques are covered, for example **15/22**, its ATT&CK ID and how many deployed rules are placed under it.
3. Point at a technique to read its counts and the first rules placed there, for example **2 mapped rules, 2 deployed, 1 with live data**.

Each cell shows the technique ID, its name and the number of rules placed there. The thin bar under a cell splits its rules by their own data coverage. Sub-techniques stand under their technique. Tactics no rule is placed under are listed once, under **No mapped techniques**.

Each tactic and technique carries one state:

| State | Meaning |
| --- | --- |
| **Covered** | At least one deployed rule placed here had live data at its last coverage check. |
| **At risk** | Deployed rules are placed here, but none has live data: their data is degraded, not confirmed or not checked yet, or the rule is disabled. |
| **Gap** | No rule is placed here, or every deployed rule placed here is blind: none of its Indexes received events. |
| **Disabled** | Rules are placed here, but none has a deployed version. |

The coverage comes from each rule's own **Data coverage** checks. See [Watch the rule's data requirements](detection-rule-tuning.md#watch-the-rules-data-requirements).

## Find gaps

1. In the coverage legend, select **Only** on **Gap**, then add **At risk** and **Disabled** to see every technique that needs attention.
2. Type a technique ID in **Search tactics or techniques** to check one technique, for example `T1110`.
3. Select a technique to see its rules and how their data stands.

**Rules without a technique** lists the rules that map no technique at all, so they never appear in the matrix. Give them techniques to count them. See [Close a gap](#close-a-gap).

## Open a technique or a tactic

<figure><picture><source srcset="../.gitbook/assets/atlas-security-coverage-technique-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-coverage-technique.webp" alt="A technique sheet with its coverage, its tactics and rule counts, the Detection Rules that map it and Find packs for it"></picture><figcaption><p>The rules behind a technique</p></figcaption></figure>

Select a technique cell, or a row under **Techniques**:

1. **Coverage.** The technique's state.
2. **Tactics**, **Rules mapped**, **Deployed**, **With live data**, **Degraded** and **Blind**.
3. **Detection Rules.** Each rule that maps the technique, with its **Data coverage**, whether it is **Deployed** and whether it is **Enabled**. Select a rule to open it.
4. **Find packs for it** opens **Packs** filtered on the technique.

Select a tactic column header, or a tactic under **No mapped techniques**, to open the tactic: its **ATT&CK ID**, **Techniques covered** and **Rules**, its techniques and its rules. **Find packs for it** searches the packs for the tactic, and **Write a rule** in its menu opens **Detection Rules**.

## Close a gap

<figure><picture><source srcset="../.gitbook/assets/atlas-security-coverage-packs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-coverage-packs.webp" alt="The Packs that add coverage view with each pack that is not installed, its vendor, the techniques it would add and its Detection Rules"></picture><figcaption><p>Packs that add coverage</p></figcaption></figure>

**Packs that add coverage** lists the packs in the catalog that are not installed and map techniques none of your rules map yet:

1. **Pack** and **Vendor.**
2. **New techniques.** How many techniques the pack would add.
3. **Which.** Those techniques.
4. **Detection Rules.** How many rules the pack holds.

Select a pack to open it in **Packs**. See [Install a pack](../data-ingest/packs.md).

To cover a technique with your own rule, or to map an existing rule:

1. Open the rule and select **Edit draft**, or select **Create rule** on **Detection Rules** for a new rule.
2. Under **MITRE ATT&CK**, select the **Tactics**, for example **Credential Access**.
3. Under **Techniques**, enter the technique IDs, for example `T1558.003`, pressing Enter or a comma after each.
4. Save the draft, then take it through review and deploy it. See [Review and deploy a Detection Rule version](detection-rule-details.md).

A mapped rule counts as **Disabled** until it is deployed, and as **Covered** once its data is live at a coverage check.

## How a rule is placed

The matrix covers every Detection Rule in the tenant. Atlas reads each rule's techniques and tactics from its MITRE ATT&CK fields and from its tags:

| Source | Examples |
| --- | --- |
| Techniques, and technique tags | `T1558.003`, `attack.t1558.003` |
| Tactics, by name or ID | **Credential Access**, `TA0006` |
| Tactic tags | `credential-access`, `attack.credential_access`, `attack.ta0006` |

Each technique goes under:

1. The tactics the rule states that ATT&CK also lists for the technique.
2. When none of them match, every tactic the rule states.
3. When the rule states no tactic, the tactics ATT&CK lists for the technique. A sub-technique such as `T1558.003` takes the tactics of its parent, `T1558`.
4. When none of these apply, the **Tactic not declared** column.

A tactic is never guessed. For example, the Windows pack rule **Kerberoasting: RC4 service tickets for several accounts** maps `T1558.003` and carries the tag `credential-access`, so it lands under **Credential Access**. A technique from MITRE ATLAS, the catalog for attacks on AI systems, has no Enterprise tactic, so a rule that maps only `AML.T0057` lands under **Tactic not declared** unless it states a tactic.

State tactics when a technique belongs to several tactics and the rule detects only one of them: `T1078` (Valid Accounts) belongs to four.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read **ATT&CK coverage** | `detection_rules:read` |
| Change a rule's tactics and techniques | `detection_rules:manage` |
| Approve the draft | `detection_rules:approve` |
| Deploy the draft | `detection_rules:deploy` |
| Install a pack | `packs:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **ATT&CK coverage is unavailable** | The coverage could not be read. The message gives the reason. | Select **Try again**. |
| **No matching ATT&CK coverage** | The search and the states shown hide every technique. | Select **Reset view**. |
| **No ATT&CK mapping available** | No rule in the tenant maps a technique or a tactic. | Install a pack whose rules carry techniques, or map your rules. |
| Many techniques show **At risk** | The rules have not had a coverage check since they were deployed, or their data is degraded. | Open a rule's **Data coverage** and select **Check coverage now**. |
| **Navigator layer** is unavailable | No technique is mapped yet. | Map a technique first. |

## Next steps

- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Install a pack](../data-ingest/packs.md)
