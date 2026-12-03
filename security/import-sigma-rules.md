---
description: "Check many Sigma files and rules at once, preview each rule's StrikeQL translation, map unknown fields, handle duplicates, test a rule against its Indexes, and import the ones you choose as disabled Detection Rules."
tags: [Detection Rules, Sigma, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-28"
---

# Import Sigma rules

Sigma is a vendor-neutral YAML format for detection rules. Atlas translates each Sigma rule into a StrikeQL filter over the OCSF fields its pipelines write, and imports it as a disabled Detection Rule. You add Sigma files or paste YAML, check every rule against the Control Plane, fix what it reports, and then import exactly the rules you choose. The import result names, for every rule, what was created, skipped or refused, and why.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`) and select **Import Sigma rules** in the page header.

<figure><picture><source srcset="../.gitbook/assets/atlas-sigma-import-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-sigma-import.png" alt="The Import Sigma rules sheet with pasted Sigma YAML, the checked rule in the Rules table and its StrikeQL translation below"></picture><figcaption><p>A checked Sigma rule and the StrikeQL query it translates to.</p></figcaption></figure>

## Before you begin

- `sigma:translate` to open **Import Sigma rules** and check rules, and `sigma:import` to import them. By default an import creates draft versions, which also needs `detection_rules:read` and `detection_rules:manage`. See [Permissions](../reference/permissions.md).
- The **Sigma** switch on in **Feature switches** in Atlas Settings. It is on by default. See [Change Atlas Settings](../data-management/settings.md).
- At least one online Indexer to import. Import binds every translated query to the Indexer runtime before it saves the rule. A check does not need an Indexer. See [Manage Indexers](../data-management/indexers.md).
- For **Test against the last 24 hours**, `discover:read` and an installed pack that collects the rule's log source, so the rule has Indexes to search. See [Install a pack](../data-ingest/packs.md).
- To run an imported rule, `detection_rules:deploy` and an execution identity for the rule. See [Create a Detection Rule](detection-rules.md#enable-the-rule).

## Add Sigma rules

The sheet takes Sigma files and pasted YAML together.

1. Under **Sigma files**, select **Choose files**, or drop `.yml` and `.yaml` files on the dashed area. Each file is at most 2 MB and may hold one rule or several rules separated by lines that hold only `---`. The list shows each file with its rule count and a **Remove** button.
2. Optional: paste one or more rules into **Pasted YAML**. Pasted rules are listed as **Pasted YAML**.
3. The **Rules** table lists every rule, numbered within its file, for example `rules.yml | rule 2`. A file that is too large, unreadable or holds no Sigma rule is not added, and a message names it.

A check holds at most 500 rules, and the rules together must stay under 2 MB. Above either limit, check them in smaller batches.

For example, paste this rule:

{% code title="Sigma rule" %}
```yaml
title: Whoami execution
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith: '\whoami.exe'
    CommandLine|contains: '/priv'
  condition: selection
```
{% endcode %}

## Check the rules

1. Select **Check N rules** (the primary button names the count, for example **Check 1 rule**). The Control Plane translates every rule, validates the StrikeQL with its compiler, checks the Detection Rule it would create, and looks for duplicates. Nothing is saved.
2. Read the summary line above the table, for example **12 rules from 3 sources | 9 ready | 1 with warnings | 1 already imported | 0 duplicates | 1 cannot be imported | 10 included**.
3. Narrow the table with **Search rule titles and files** or the **Status** filter.

| Status | Meaning |
| --- | --- |
| **Ready** | The rule translates exactly and can be imported. |
| **Ready with warnings** | The rule translates, but not exactly. Read the issues before importing. |
| **Already imported** | A rule with the same Sigma `id` (or, without an `id`, the same title) is already in this realm. The import skips it. |
| **Duplicate in this batch** | Another rule in this check has the same Sigma `id` or title. Only one of them can be imported. |
| **Cannot be imported** | The Control Plane refused the rule. The reason is under **Issues**. |
| **Changed since the check** | The rule or its field mapping changed after the check. Check the rules again. |
| **Not checked** | The rule has not been checked yet. |

The **Issues** column lists short labels such as **Unmapped field: TargetFilename**, **Unsupported modifier: fieldref**, **Channel not bound**, **Keyword search**, **Log source not collected** or **Timeframe ignored**.

## Review one rule

Select a row to open the rule below the table. Its sections are:

| Section | Shows |
| --- | --- |
| Status banner | What the status means for this rule, for example **Ready** or **Duplicate in this batch**, naming the rule it repeats. |
| **Issues** | Every issue the Control Plane reported, with its code. |
| Rule metadata | **Sigma id**, **Level**, **Sigma status**, **Log source**, **Windows channel** and **Fields read**. |
| **StrikeQL translation** | The query, compiled and validated by the Control Plane's StrikeQL compiler, with a copy button. A refused query shows the compiler's reason. |
| **Import plan** | What importing would write: **Creates** (a disabled draft that needs review and deployment, or a disabled rule deployed as written), **Indexes**, **Data requirements** and whether the **Rule definition** passes the realm's rule checks. |
| **Field mapping** | Each Sigma field with its **Modifiers**, its **Translation** and a **Map to schema field** box. |
| **Test run** | **Test against the last 24 hours**, which runs the translated query against the rule's Indexes. |

The example rule above translates to:

{% code title="StrikeQL translation" %}
```strikeql
((process.file.path ENDSWITH "\\whoami.exe" AND process.cmd_line CONTAINS "/priv"))
```
{% endcode %}

### Map fields the schema does not know

A Sigma field with no mapping is matched as written, so events must carry a field of exactly that name. The **Translation** column says how each field is read:

- **Mapped to** *path*: Atlas maps this Sigma field name, for example `Image` to `process.file.path`.
- **Schema path as written**: the field already looks like a schema path, for example `file.hashes.md5`.
- **Not mapped | matched as written**: Atlas knows no mapping for this field.
- **Mapped by you to** *path*: your mapping applies. Until you check again, the text ends with **check again**.

1. In **Map to schema field**, type the schema path that carries the value, such as `file.name`, or select a suggestion (**Use** *path*). The box also suggests field names from the rule's Indexes when the rule has them.
2. Select **Check rules again** in the footer's **More actions** menu, or the primary button, to check with your mappings. A path must be lower-case dotted names such as `process.file.path`; an invalid mapping is shown under its box and the rule cannot be imported until you fix it.

A rule can carry at most 64 field mappings. The import applies the same mappings as the check.

### Test a rule

Select **Test against the last 24 hours**. The result reads **Matches found** with the number of events, or **No matches**, which means the query runs but the activity did not happen in that window. A rule whose import plan names no Index reads every Index its execution identity can read once it exists; test it from its rule page after import.

## Choose and import

Every rule that can be imported starts included, except duplicates. Use the **Include** check box of each row, or the footer's **More actions** menu:

- **Include every rule that can be imported**
- **Exclude every rule**
- **Remove every file and the pasted YAML**

A duplicate can stand in for the first rule it repeats only while that rule is left out. Rules that cannot be imported, or are already imported, cannot be included; the check box tooltip says why.

1. Select **Import N rules** (for example **Import 10 rules**). The whole batch is sent exactly as checked, with the list of rules to write. If anything changed after the check, the button stays disabled with **Rules changed or were added after the check. Check them again.**
2. Read the **Import result**. Its banner reads, for example, **Created 9 Detection Rules** with **9 imported | 1 skipped | 1 not imported | 1 not included.** The table lists every rule you added with its **Outcome**:

   | Outcome | Detail |
   | --- | --- |
   | **Imported** | **Draft awaiting review**, or **Deployed as written, disabled**, and the number of translation differences. Select the row to open the new rule. |
   | **Skipped** | **Already imported into this realm**, or **Duplicate of** another rule in this import. |
   | **Not imported** | The reason, for example an Indexer runtime refusal or an invalid field mapping. |
   | **Not included** | Why the rule was left out, for example **Not translated:** and the reason, or **Left out of this import**. |

3. Select **Import more rules** to start over, or **Return to these rules** in **More actions** to check the same batch again. A new check shows the created rules as **Already imported**.

{% hint style="info" %}
Imported rules are disabled. By default each one is a draft version that needs review, approval and deployment. A realm whose **Detection lifecycle** setting **Sigma import review** is `exempt` captures imports as deployed versions instead, still disabled. Either way, open each rule, assign an execution identity and enable it. See [Review and deploy a Detection Rule version](detection-rule-details.md).
{% endhint %}

## What an imported rule contains

| Rule field | Value |
| --- | --- |
| Name | The Sigma `title`, at most 160 bytes, or **Untitled Sigma rule**. |
| Description | The Sigma `description`. |
| Author | `Sigma Import`. |
| Severity and risk score | From the Sigma `level`: `critical` becomes `critical` with risk 90, `high` becomes `high` with 75, `medium` or no level becomes `medium` with 50, `low` becomes `low` with 25, `informational` becomes `low` with 15. |
| MITRE techniques | Each `attack.t<number>` tag, in capitals. For example, `attack.t1059.001` becomes `T1059.001`. |
| Tags | The other Sigma tags, such as `attack.execution`. |
| Index patterns | The Indexes of the installed packs that collect the rule's log source, for example the Windows pack's Index for `product: windows`. With none, the rule reads every Index its execution identity can read, and the check reports **Log source not collected**. |
| Data requirements | For a draft: the Windows channel the rule is bound to, then the fields it reads; the Indexes when it reads no field. A draft that can declare none is refused. |
| Rule type and status | **Query**, **Disabled**. |
| First version | Origin **Sigma import**: a draft, or deployed as written when the realm exempts Sigma imports from review. |

Importing the same rule again never changes the existing rule. To change an imported rule, use **Edit draft** on its page.

## What the translator supports

| Sigma feature | Support |
| --- | --- |
| Named selections (maps and lists of maps), value lists (OR), the `all` modifier (AND) | Supported. |
| The modifiers `contains`, `startswith`, `endswith`, `re`, `cidr`, `lt`, `lte`, `gt`, `gte` | Supported. |
| The modifiers `base64` and `base64offset` (with `utf16le`, `utf16be` or `wide` before them) and `windash` | Supported. Base64 values match case-sensitively. |
| A `null` value | Matches when the field is absent. |
| The condition operators `and`, `or`, `not`, parentheses, `1 of` and `all of` with `them` or a `prefix*` | Supported. |
| Keyword selections (bare values) | Supported as a free-text search over every field. Reported as **Keyword search**, because it is slower and broader than a field match. |
| `logsource.service` for `product: windows` | Bound to the Windows channel it names, for example `security` to `Security` and `sysmon` to `Microsoft-Windows-Sysmon/Operational`. An unknown service is reported as **Unknown Windows service**; a category without a service as **Channel not bound**. |
| Aggregation conditions, which compare a `count()` | Refused. |
| `timeframe` | Ignored and reported as **Timeframe ignored**. |
| Any other modifier | Refused, reported as **Unsupported modifier**. |

Atlas maps common Sigma field names to OCSF fields. Any other field name is used as written, so a rule already written for OCSF fields works without change.

<details><summary>Sigma field names and the fields Atlas uses</summary>

| Sigma field | Atlas field |
| --- | --- |
| `Image` | `process.file.path` |
| `OriginalFileName` | `process.file.name` |
| `CommandLine` | `process.cmd_line` |
| `ParentImage` | `process.parent_process.file.path` |
| `ParentCommandLine` | `process.parent_process.cmd_line` |
| `CurrentDirectory` | `process.working_directory` |
| `ProcessId`, `PID` | `process.pid` |
| `IntegrityLevel` | `process.integrity` |
| `User`, `TargetUserName`, `SubjectUserName` | `actor.user.name` |
| `LogonId`, `SubjectLogonId` | `actor.session.uid` |
| `SourceIp`, `src_ip`, `SourceAddress` | `src_endpoint.ip` |
| `SourcePort` | `src_endpoint.port` |
| `DestinationIp`, `dst_ip`, `DestinationAddress` | `dst_endpoint.ip` |
| `DestinationPort` | `dst_endpoint.port` |
| `Protocol` | `network.protocol` |
| `c-uri`, `cs-uri`, `cs-uri-stem`, `uri` | `http_request.url.path` |
| `c-useragent`, `cs-user-agent` | `http_request.user_agent` |
| `cs-method` | `http_request.http_method` |
| `sc-status` | `http_response.code` |
| `query`, `QueryName` | `dns.question.name` |
| `EventID` | `winlog.event_id` for `product: windows`, otherwise `metadata.event_code` |
| `md5`, `MD5` | `file.hashes.md5` |
| `sha256`, `SHA256` | `file.hashes.sha256` |

</details>

## Permissions

| Action | Permission |
| --- | --- |
| **Import Sigma rules**, **Check rules** | `sigma:translate` |
| **Import** | `sigma:import` |
| Import draft versions (the default) | `sigma:import`, `detection_rules:read` and `detection_rules:manage` |
| **Test against the last 24 hours** | `discover:read` |

A control you lack the permission for is disabled, and its tooltip names the permission: **Requires the sigma:translate permission.**, **Requires the sigma:import permission.** or **Draft imports require detection_rules:read and detection_rules:manage.** When the realm has Sigma switched off, **Import Sigma rules** shows **Sigma is switched off for this realm. An administrator can turn it back on in Atlas Settings, Feature switches.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| *file* **is larger than 2 MB.** | A file exceeds the size the sheet reads. | Split the rules into several files. |
| *file* **holds no Sigma rule.** | The file is empty or holds only `---` lines. | Add at least one rule. |
| **A check holds at most 500 rules.** | The batch has more than 500 rules. | Remove files or rules, then check again. |
| **These rules are larger than 2 MB together.** | The whole batch exceeds 2 MB. | Check or import them in smaller batches. |
| `VALIDATION_001`: the pack contains no YAML documents | The YAML is empty. | Add at least one Sigma rule. |
| `invalid Sigma YAML: ...` under **Issues** | The rule is not valid YAML, or it has no `detection` block. | Correct the rule and check again. |
| ``Sigma detection block has no `condition` `` | The `detection` block lacks `condition`. | Add a `condition`. |
| `condition references unknown selection '<name>'` | The condition names a selection the block does not define. | Define the selection or correct the name. |
| `translated query is invalid: ...` | The StrikeQL compiler refused the translated filter. | Change the Sigma rule so it uses supported features. |
| **A field mapping is invalid. Fix it, then check the rule again.** | A mapping names a path that is not a schema path. | Use lower-case dotted names such as `process.file.path`. |
| `the Detection Rule would be refused: ...` | The rule the import would create fails the realm's rule checks. | Read the reason, change the Sigma rule, and check again. |
| `the rule reads no field and no installed pack collects its log source, so no data requirement can be declared` | A draft import needs at least one data requirement. | Install the pack that collects the log source, or map the rule's fields. |
| **Rules changed or were added after the check. Check them again.** | A file, the pasted YAML or a mapping changed. | Select **Check rules again**. |
| `INDEXER_UNAVAILABLE` | No Indexer is online, so import cannot bind the queries. | Bring an Indexer online, then import. See [Manage Indexers](../data-management/indexers.md). |
| `ATLAS_FEATURE_DISABLED` | The realm has Sigma switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks a permission listed above. | Ask an administrator for the permission. |

## Next steps

- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Create a Detection Rule](detection-rules.md)
