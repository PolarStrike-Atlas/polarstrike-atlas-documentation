---
description: "Translate Sigma rules to StrikeQL in the Console, review each document's query or the reason it was not translated, and import the translated rules as disabled Detection Rules."
tags: [Detection Rules, Sigma, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-11-21"
---

# Import Sigma rules

Sigma is a vendor-neutral YAML format for detection rules. Atlas translates each Sigma rule into a StrikeQL filter over the OCSF fields its pipelines write, and imports it as a Detection Rule. You preview the translation first, so you see each rule's query, or the reason a rule cannot be translated, before anything is saved.

Open **Detection Rules** under **Security Operations** (`/atlas/security/detection-rules`) and select **Import Sigma rules** in the page header.

<figure><picture><source srcset="../.gitbook/assets/atlas-sigma-import-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-sigma-import.png" alt="The Import Sigma rules sheet with Sigma YAML above the translation, which shows the StrikeQL query of a translated document"></picture><figcaption><p>A previewed Sigma rule and the StrikeQL query it translates to.</p></figcaption></figure>

## Before you begin

- `sigma:translate` to open **Import Sigma rules** and preview a translation, and `sigma:import` to import. See [Permissions](../reference/permissions.md).
- The **Sigma** feature switched on in **Feature switches**. It is on by default. See [Change Atlas Settings](../data-management/settings.md).
- At least one online Indexer. Import checks every translated query against the Indexer runtime before it saves the rule. A preview does not need an Indexer. See [Manage Indexers](../data-management/indexers.md).
- To run an imported rule, `detection_rules:deploy` and an execution identity for the rule. See [Create a Detection Rule](detection-rules.md).

## Preview the translation

1. Paste Sigma YAML into **Sigma YAML**, or select **Choose file** to load a `.yml` or `.yaml` file of 2 MB or less. To import several rules at once, separate them with lines that hold only `---`.
2. Select **Preview translation**. Nothing is saved.
3. Read the **Translation**. A summary line such as **3 documents | 2 translated | 1 not translated** comes first, then one entry per document:
   - A translated document shows its title, the **Translated** badge, its Sigma `level` and `status`, the document number, the Sigma id, the log source, the tags, the description and the **StrikeQL query**. Select the copy button to copy the query.
   - A document marked **Not translated** shows the Control Plane's reason, for example `aggregation conditions (| count() …) are not supported`.

Document numbers count the non-empty documents in order, starting at 1.

For example, this Sigma rule:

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

translates to this query:

{% code title="StrikeQL query in the preview" %}
```strikeql
((process.file.path ENDSWITH "\\whoami.exe" AND process.cmd_line CONTAINS "/priv"))
```
{% endcode %}

If you edit the YAML after a preview, the sheet shows **The YAML changed after this preview**, and import stays disabled until you select **Preview translation** again.

## Import the rules

1. Select the import button. It names the number of translated documents, for example **Import 2 rules**.
2. Read the **Import result**:

   | Section | Lists |
   | --- | --- |
   | **Created** | Each new Detection Rule, linked to its page. |
   | **Skipped** | Rules imported before, with the reason `already imported`. A rule counts as imported when a rule with the same Sigma `id` exists, or the same title when the Sigma rule has no `id`. |
   | **Not imported** | Documents that did not translate, or whose query the Indexer runtime refused, with the reason. |

3. Select **Done**, or **Import more rules** to import another file.

{% hint style="info" %}
Imported rules are disabled. Open each rule, review its query, assign an execution identity and enable it. See [Review and deploy a Detection Rule version](detection-rule-details.md).
{% endhint %}

## What an imported rule contains

| Rule field | Value |
| --- | --- |
| Name | The Sigma `title`, or **Untitled Sigma rule**. |
| Description | The Sigma `description`. |
| Author | `Sigma Import`. |
| Severity and risk score | From the Sigma `level`: `critical` becomes `critical` with risk 90, `high` becomes `high` with 75, `medium` or no level becomes `medium` with 50, `low` becomes `low` with 25, `informational` becomes `low` with 15. |
| MITRE techniques | Each `attack.t<number>` tag, in capitals. For example, `attack.t1059.001` becomes `T1059.001`. |
| Tags | The other Sigma tags, such as `attack.execution`. |
| Rule type | **Query**. |
| Status | **Disabled**. |
| First version | Origin **Sigma import**, deployed as written. See [Review and deploy a Detection Rule version](detection-rule-details.md). |

Importing the same rule again never changes the existing rule. To change an imported rule, use **Edit draft** on its page.

## What the translator supports

| Sigma feature | Support |
| --- | --- |
| Named selections (maps and lists of maps), value lists (OR), the `all` modifier (AND) | Supported. |
| The modifiers `contains`, `startswith`, `endswith`, `re`, `cidr`, `lt`, `lte`, `gt`, `gte` | Supported, one per field. |
| The modifiers `base64` and `base64offset` (with `utf16le`, `utf16be` or `wide` before them) and `windash` | Supported, one per field. Base64 values are case-sensitive. |
| A `null` value | Matches when the field is absent: `NOT <field>:*`. |
| The condition operators `and`, `or`, `not`, parentheses, `1 of` and `all of` with `them` or a `prefix*` | Supported. |
| Aggregation conditions, which compare a `count()` | Refused. |
| `timeframe` | Ignored. The query has no time window. |
| Any other modifier | Refused with `unsupported Sigma modifier '<name>'`. |

Atlas maps common Sigma field names to OCSF fields. Any other field name is used as written, so a rule already written for OCSF fields works without change.

<details><summary>Sigma field names and the fields Atlas uses</summary>

| Sigma field | Atlas field |
| --- | --- |
| `Image` | `process.file.path` |
| `OriginalFileName` | `process.file.name` |
| `CommandLine` | `process.cmd_line` |
| `ParentImage` | `process.parent_process.file.path` |
| `ParentCommandLine` | `process.parent_process.cmd_line` |
| `CurrentDirectory` | `process.working_dir` |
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
| `EventID` | `metadata.event_code` |
| `md5`, `MD5` | `file.hashes.md5` |
| `sha256`, `SHA256` | `file.hashes.sha256` |

</details>

{% hint style="warning" %}
The preview does not flag a field name that is used as written. If your Index has no such field, the rule does not match the events you expect. Check every field of the **StrikeQL query** against your Data View before you enable the rule.
{% endhint %}

## Permissions

| Action | Permission |
| --- | --- |
| **Import Sigma rules**, **Preview translation** | `sigma:translate` |
| Import the previewed rules | `sigma:import` |

A control you lack the permission for is disabled, and its tooltip names the permission: **Requires the sigma:translate permission.** or **Requires the sigma:import permission.** When the realm has Sigma switched off, **Import Sigma rules** shows **Sigma is switched off for this realm. An administrator can turn it back on in Atlas Settings, Feature switches.**

## Troubleshooting

| Code or message | Cause | Fix |
| --- | --- | --- |
| `VALIDATION_001`: the pack contains no YAML documents | The YAML is empty or holds only `---` lines. | Paste at least one Sigma rule. |
| `invalid Sigma YAML: ...` on a document | The document is not valid YAML, or it has no `detection` block. | Correct the document and preview again. |
| ``Sigma detection block has no `condition` `` | The `detection` block lacks `condition`. | Add a `condition`. |
| `condition references unknown selection '<name>'` | The condition names a selection the block does not define. | Define the selection or correct the name. |
| `translated query is invalid: ...` | The StrikeQL compiler refused the translated filter. | Change the Sigma rule so it uses supported features. |
| `translated query is invalid for the current runtime: ...` under **Not imported** | The Indexer runtime refused the query. | Read the reason, change the rule, then import it again. |
| `INDEXER_UNAVAILABLE` | No Indexer is online, so import cannot check the queries. | Bring an Indexer online, then import. See [Manage Indexers](../data-management/indexers.md). |
| `INDEXER_CAPABILITY_001` | An Indexer answered with a StrikeQL release that differs from the Control Plane's. | Check the Indexer versions in [Manage Indexers](../data-management/indexers.md). |
| `ATLAS_FEATURE_DISABLED` | The realm has Sigma switched off. | Switch it on in **Feature switches**. See [Change Atlas Settings](../data-management/settings.md). |
| `FORBIDDEN` | Your role lacks `sigma:translate` or `sigma:import`. | Ask an administrator for the permission. |
| **Choose a file of 2 MB or less.** | The file is larger than the Console reads. | Split the rules into several files. |

## Next steps

- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Create a Detection Rule](detection-rules.md)
