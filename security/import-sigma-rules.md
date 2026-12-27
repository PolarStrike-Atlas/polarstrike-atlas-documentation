---
description: "Check many Sigma files and rules at once, preview each rule's StrikeQL translation, map unknown fields, test a rule against its Indexes, and import the ones you choose as disabled Detection Rules."
tags: [Detection Rules, Sigma, Security Operations, Atlas]
publishedAt: "2026-11-21"
updatedAt: "2026-12-27"
---

# Import Sigma rules

Sigma is a vendor-neutral YAML format for detection rules. Atlas translates each Sigma rule into a StrikeQL filter over the fields its pipelines write, and imports it as a disabled Detection Rule. You check every rule first, fix what the check reports, and import only the rules you choose.

| You want to | Read |
| --- | --- |
| Add Sigma files or paste rules | [Add Sigma rules](#add-sigma-rules) |
| See which rules can be imported | [Check the rules](#check-the-rules) |
| Read a rule's translation and import plan | [Review one rule](#review-one-rule) |
| Map a field Atlas does not know | [Map fields the schema does not know](#map-fields-the-schema-does-not-know) |
| Import the rules you chose | [Choose and import](#choose-and-import) |
| Know what the translator accepts | [What the translator supports](#what-the-translator-supports) |

Open **Security Operations**, then **Detection Rules**, and select **Import Sigma rules**.

## Add Sigma rules

<figure><picture><source srcset="../.gitbook/assets/atlas-security-sigma-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-sigma-add.webp" alt="The Import Sigma rules sheet with Choose files and three Sigma rules pasted as YAML, and the Check 3 rules button"></picture><figcaption><p>Add Sigma rules</p></figcaption></figure>

1. **Choose files.** Adds `.yml` and `.yaml` files, at most 2 MB each. You can also drop the files on the dashed area. A file may hold one rule or several rules separated by lines of `---`. Each added file is listed with its number of rules and a button that removes it.
2. **Pasted YAML.** Paste one rule, or several rules separated by lines of `---`. Files and pasted YAML are checked together.
3. **Check 3 rules.** The button names how many rules you added. It checks them all.

A file that is too large, cannot be read or holds no Sigma rule is not added, and a message under the files names it. One check holds at most 500 rules, and the rules together must stay under 2 MB. Above either limit, check them in smaller batches.

For example, this rule finds `whoami.exe` started by a service account, in the Sysmon events of Windows hosts:

{% code title="Sigma rule" %}
```yaml
title: Whoami run by a service account
logsource:
  product: windows
  service: sysmon
detection:
  selection:
    EventID: 1
    Image|endswith: '\whoami.exe'
    User|startswith: 'svc-'
  condition: selection
level: medium
tags:
  - attack.discovery
  - attack.t1033
```
{% endcode %}

## Check the rules

<figure><picture><source srcset="../.gitbook/assets/atlas-security-sigma-check-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-sigma-check.webp" alt="The Rules list of the Import Sigma rules sheet after the check: one rule ready, one ready with warnings and one that cannot be imported"></picture><figcaption><p>Check the rules</p></figcaption></figure>

The check translates every rule, validates its StrikeQL, checks the Detection Rule it would create and looks for duplicates. Nothing is saved. A line above the table counts the results, for example **3 rules from 1 source | 1 ready | 1 with warnings | 0 already imported | 0 duplicates | 1 cannot be imported | 2 included**.

1. **Status** shows only the rules of the statuses you choose. **Search rule titles and files** finds a rule by its title or its file.
2. **Include.** Whether the import writes the rule. Every rule that can be imported starts included, except duplicates.
3. **Status.** What the check found. See the table below.
4. **Issues.** Short labels for what does not translate exactly, such as **Unmapped field: TargetFilename**, **Unsupported modifier: fieldref**, **Keyword search** or **Log source not collected**.
5. **Import 2 rules** imports the included rules. The button names how many. See [Choose and import](#choose-and-import).

| Status | Meaning |
| --- | --- |
| **Ready** | The rule translates exactly and can be imported. |
| **Ready with warnings** | The rule translates, but not exactly. Read its issues before you import it. |
| **Already imported** | A rule with the same Sigma id, or the same title when it has no id, is already imported. The import skips it. |
| **Duplicate in this batch** | Another rule in this check has the same Sigma id or title. Only one of them can be imported. |
| **Cannot be imported** | The rule was refused. The reason is under **Issues**. |
| **Changed since the check** | The rule or its field mapping changed after the check. Check the rules again. |
| **Not checked** | The rule has not been checked yet. |

## Review one rule

<figure><picture><source srcset="../.gitbook/assets/atlas-security-sigma-rule-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-sigma-rule.webp" alt="One Sigma rule open below the list with its status, its issues, what it reads and its StrikeQL translation"></picture><figcaption><p>Review one rule</p></figcaption></figure>

Select a row to open the rule below the table.

1. **Ready with warnings.** The rule's status and what it means: here the rule translates, but not exactly. **Ready** means it translates exactly, and **Cannot be imported** says why it cannot.
2. **Issues.** Every issue the check reported for the rule.
3. **Log source**, **Windows channel** (**Windows channels** when it reads several) and **Fields read.** What the rule reads, with its **Level** and **Sigma status**.
4. **StrikeQL translation.** The query Atlas would run, compiled and validated. A refused query shows the reason instead.

Further down, **Import plan** says what importing would write: under **Creates**, a disabled draft that needs review and deployment, or a disabled rule deployed as written; the **Indexes** it would read; its **Data requirements**; and whether the **Rule definition** passes the rule checks. **Test run** offers **Test against the last 24 hours**, which runs the translated query on the rule's Indexes. It reads **Matches found** with the number of events, or **No matches**: the query runs, but the activity it looks for did not happen in that time.

The example rule translates to the query below. Its `service: sysmon` binds it to the Sysmon channel and its `EventID: 1` to process creation. Atlas reads each field where the Windows pack writes it for that event: `Image` as `process.file.path`, and `User`, which Sysmon writes as `DOMAIN\user`, as the user name and the domain apart.

{% code title="Windows Data View | the StrikeQL translation of the example Sigma rule" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Sysmon/Operational" AND (((metadata.event_code = "1" AND process.file.path ENDSWITH "\\whoami.exe" AND ((NOT process.user.domain:* AND process.user.name STARTSWITH "svc-") OR (process.user.domain STARTSWITH "svc-" AND process.user.name:*)))))
```
{% endcode %}

A rule that names a category reads every event Sigma binds the category to, each where it holds the rule's fields: `process_creation` reads Sysmon event 1 and Security event 4688.

### Map fields the schema does not know

**Field mapping** lists each Sigma field the rule reads, with its **Modifiers** and its **Translation**:

- **Mapped to** a field: Atlas knows this Sigma field name, for example `Image` is read as `process.file.path`. A Windows rule names every field it reads, for example `ParentImage` as `actor.process.file.path`, and a value the Windows pack keeps as written as `unmapped.EventData.<name>`.
- **Schema path as written**: the field already looks like a schema field, for example `file.hashes.md5`.
- **Not mapped | matched as written**: Atlas knows no mapping, so events must carry a field of exactly that name.
- **Mapped by you to** a field: your mapping applies. Until you check again, it ends with **check again**.

To map a field, type the schema field in **Map to schema field**, such as `file.name`, or select one of the suggestions. Then select **Check rules again** in **More actions**. A field must be written as lower-case names joined by dots, such as `process.file.path`. A rule can carry at most 64 mappings, and the import uses the same mappings as the check.

## Choose and import

Use the **Include** box of each row, or **More actions**:

- **Include every rule that can be imported**
- **Exclude every rule**
- **Remove every file and the pasted YAML**

A duplicate can stand in for the rule it repeats only while that rule is left out. A rule that cannot be imported, or is already imported, cannot be included: point at its box to see why.

1. Select **Import 2 rules**. The batch is imported exactly as checked. If anything changed after the check, the button says **Rules changed or were added after the check. Check them again.**
2. Read the **Import result**. Its banner reads, for example, **Created 2 Detection Rules**. The table lists every rule you added with its **Outcome**:

   | Outcome | Detail |
   | --- | --- |
   | **Imported** | **Draft awaiting review**, or **Deployed as written, disabled**. Select the row to open the new rule. |
   | **Skipped** | **Already imported into this tenant**, or **Duplicate of** another rule of the import. |
   | **Not imported** | The reason, for example an invalid field mapping. |
   | **Not included** | Why the rule was left out, for example **Left out of this import**. |

3. Select **Import more rules** to start again, or **Return to these rules** in **More actions** to work on the same batch. A new check shows the created rules as **Already imported**.

{% hint style="info" %}
Imported rules are disabled. By default each one is a draft that needs review, approval and deployment before it can run. An administrator can set the tenant to deploy Sigma imports as written, still disabled. Either way, open each rule and enable it. See [Review and deploy a Detection Rule version](detection-rule-details.md).
{% endhint %}

### What an imported rule contains

| Rule field | Value |
| --- | --- |
| Name | The Sigma `title`, at most 160 bytes, or **Untitled Sigma rule**. |
| Description | The Sigma `description`. |
| Severity and risk score | From the Sigma `level`: `critical` gives **Critical** and 90, `high` gives **High** and 75, `medium` or no level gives **Medium** and 50, `low` gives **Low** and 25, `informational` gives **Low** and 15. |
| MITRE ATT&CK techniques | Each `attack.t` tag in capitals. For example, `attack.t1059.001` becomes T1059.001. |
| Tags | The other Sigma tags, such as `attack.execution`. |
| Indexes | The Indexes of the installed packs that collect the rule's log source, for example the Windows pack's Index for `product: windows`. With none, the check reports **Log source not collected**. |
| Rule type and status | **Query**, disabled. |

Importing the same rule again never changes the rule already imported. To change an imported rule, select **Edit draft** on its page.

## What the translator supports

| Sigma feature | Support |
| --- | --- |
| Named selections, value lists (any value matches) and the `all` modifier (every value matches) | Supported. |
| The modifiers `contains`, `startswith`, `endswith`, `re`, `cidr`, `lt`, `lte`, `gt` and `gte` | Supported. |
| The modifiers `base64` and `base64offset`, with `utf16le`, `utf16be` or `wide` before them, and `windash` | Supported. Base64 values match case-sensitively. |
| A `null` value | Matches when the field is absent. |
| The condition operators `and`, `or`, `not`, parentheses, `1 of` and `all of` with `them` or a `prefix*` | Supported. |
| Keyword selections (bare values) | Searched as free text over every field, and reported as **Keyword search**: it is slower and broader than a field match. |
| `logsource.category` and `logsource.service` for `product: windows` | Bound to the channels and events they name, as Sigma's own Windows mappings bind them: `security` to `Security`, `sysmon` to `Microsoft-Windows-Sysmon/Operational`, `process_creation` to Sysmon event 1 and Security event 4688. An unknown service is reported as **Unknown Windows service**, a category bound to no event as **Channel not bound**, and a channel the Windows pack does not collect as **Log source not collected**. |
| Windows fields | Read where the Windows pack writes them for each event the rule reads, and as `unmapped.EventData.<name>` where the pack keeps the value as written. An event with no counterpart for a field the rule reads, such as `ProcessId` in Security event 4689, is left out and reported as **Event left out**. |
| Windows accounts written `DOMAIN\user` | Matched against the stored user name and domain. With `re`, a range or `base64`, only the user name is matched, and the rule reports **Account matched by user name**. |
| Windows values the pack stores as ids | Matched by their ids, for example `LogonType: 10` as `logon_type_id = 10`, and by the text an event wrote when the pack has no id for it. |
| Conditions that compare a `count()` | Refused. |
| `timeframe` | Ignored, and reported as **Timeframe ignored**. |
| Any other modifier | Refused, and reported as **Unsupported modifier**. |

A Windows rule reads its fields where the Windows pack writes them, event by event, as the table above says. For everything else Atlas reads common Sigma field names as the fields its pipelines write. Where the table names two fields, sources store one or the other, and the rule reads both. Any other field name is used as written, so a rule already written for those fields works unchanged.

<details><summary>Sigma field names and the fields Atlas reads outside Windows</summary>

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
| `Protocol` | `network.protocol` or `connection_info.protocol_name` |
| `c-uri`, `cs-uri`, `cs-uri-stem`, `uri` | `http_request.url.path` |
| `c-useragent`, `cs-user-agent` | `http_request.user_agent` |
| `cs-method` | `http_request.http_method` |
| `sc-status` | `http_response.code` |
| `query`, `QueryName` | `dns.question.name` or `query.hostname` |
| `EventID` | `metadata.event_code` |
| `md5`, `MD5` | `file.hashes.md5` |
| `sha256`, `SHA256` | `file.hashes.sha256` |

</details>

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open **Import Sigma rules** and check rules | `sigma:translate` |
| Import rules | `sigma:import` |
| Import rules as drafts, which is the default | `sigma:import`, `detection_rules:read` and `detection_rules:manage` |
| **Test against the last 24 hours** | `discover:read` |

A button you may not use stays visible and says why when you point at it, for example **Requires the sigma:import permission.** or **Draft imports require detection_rules:read and detection_rules:manage.**

An import needs an online Indexer, because Atlas checks every translated query against it before it saves the rule. A check does not.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A file name, its size and **The largest file taken here is 2.0 MB.** | The file is larger than the sheet reads. | Split the rules into several files. |
| A file name followed by **is not a .yml or .yaml file.** | The file has another ending, so it is not taken. | Give the file the ending `.yml` or `.yaml`, or paste its rules. |
| A file name followed by **holds no Sigma rule.** | The file is empty or holds only `---` lines. | Add at least one rule. |
| **A check holds at most 500 rules.** | The batch has more than 500 rules. | Remove files or rules, then check again. |
| **These rules are larger than 2 MB together.** | The whole batch is over 2 MB. | Check and import in smaller batches. |
| **Cannot be imported** with a reason that starts **invalid Sigma YAML** | The rule is not valid YAML, or it has no `detection` block. | Correct the rule and check again. |
| **Unsupported modifier: fieldref** | The rule uses a modifier the translator refuses. | Rewrite the selection with a supported modifier. |
| **A field mapping is invalid. Fix it, then check the rule again.** | A mapping is not a schema field. | Use lower-case names joined by dots, such as `process.file.path`. |
| **Rules changed or were added after the check. Check them again.** | A file, the pasted YAML or a mapping changed. | Select **Check rules again** in **More actions**. |
| The import says no Indexer is available | No Indexer is online to check the queries. | Bring an Indexer online, then import. See [Manage Indexers](../data-management/indexers.md). |
| **Sigma is switched off for this tenant. An administrator can turn it back on in Atlas Settings, Feature switches.** | Sigma import is switched off. | Ask an administrator to switch it on. See [Change Atlas Settings](../data-management/settings.md). |

## Next steps

- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Create a Detection Rule](detection-rules.md)
