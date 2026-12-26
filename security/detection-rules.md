---
description: "Create a Detection Rule: write and test its StrikeQL query, choose its rule type, schedule and alerting, map it to MITRE ATT&CK, and enable it."
tags: [Detection Rules, StrikeQL, Security Operations, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Create a Detection Rule

A Detection Rule runs a StrikeQL query on a schedule and creates an alert when the query matches. Each run reads a time window that ends at the scheduled time: the lookback window. Atlas keeps every version of a rule, and only the deployed version runs.

| You want to | Read |
| --- | --- |
| Name the rule and set its severity | [Fill in the essentials](#fill-in-the-essentials) |
| Write the query and check that it matches | [Write and test the query](#write-and-test-the-query) |
| Choose how the rule alerts | [Rule types](#rule-types) |
| Choose when it runs and map it to ATT&CK | [Schedule and map the rule](#schedule-and-map-the-rule) |
| Start from a search or a record | [Start from Discover](#start-from-discover) |
| Make the rule run | [Enable the rule](#enable-the-rule) |

Open **Security Operations**, then **Detection Rules**. Packs install ready-made rules, such as those of the Windows pack. Create your own rule when no pack covers the activity, or clone a pack rule to adapt it. To read the list and the health of your rules, see [Monitor and manage Detection Rules](monitor-detection-rules.md).

## Fill in the essentials

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-create.webp" alt="The Create detection rule sheet with the rule name, description, severity, risk score and tags"></picture><figcaption><p>Create a Detection Rule</p></figcaption></figure>

Select **Create rule**. Under **Essentials**:

1. **Rule name.** What the rule detects, up to 160 characters. Add a **Description** beside it for the analysts who read its alerts.
2. **Severity.** **Critical**, **High**, **Medium**, **Low** or **Info**. It starts at **Medium**. Every alert of the rule carries it.
3. **Risk score.** From 0 to 100. It starts at 50 and is copied to every alert.
4. **Tags.** Press Enter or a comma after each tag. Tags help you find the rule in the list.
5. **Create rule** saves the rule when every section is filled in.

## Write and test the query

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-logic-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-logic.webp" alt="The Detection logic section of the rule editor with the rule type, a StrikeQL query, the Test query button and the scope"></picture><figcaption><p>Write and test the query</p></figcaption></figure>

Under **Detection logic**:

1. **Rule type.** How matches become alerts, for example **Query | alert on each matching event**. See [Rule types](#rule-types).
2. **StrikeQL query.** What the rule looks for. The editor checks the query as you type, suggests fields, and marks errors.
3. **Test query** runs the query over the lookback window ending now and says how many events match, for example **✓ 42 events match in the last 300s**.
4. **Scope.** **Index patterns** to name the Indexes the rule reads (blank reads every Index), or **Data view** to read the Indexes of a Data View.
5. **Create rule** saves the rule.

A rule query must be read-only: the editor refuses a command that writes, such as `collect` or `outputlookup`.

{% tabs %}
{% tab title="Filter query" %}
A filter query creates an alert for each matching event. This is the OpenSSH pack rule **Direct root login over SSH**:

{% code title="OpenSSH Data View | the Direct root login over SSH detection rule" %}
```strikeql
metadata.event_code = "Accepted" AND user.name = "root"
```
{% endcode %}
{% endtab %}
{% tab title="Pipeline query" %}
A pipeline creates one alert for each row it returns, up to **Max alerts per run**. This is the Windows pack rule **Password spray from one source**:

{% code title="Windows Data View | the Password spray from one source detection rule" %}
```strikeql
(metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code IN ("4625", "4771"))
  AND _exists_:src_endpoint.ip AND NOT src_endpoint.ip IN ("127.0.0.1", "::1")
| stats dc(user.name) AS accounts, count AS failures, values(user.name) AS targeted_accounts by src_endpoint.ip
| eval tuning_key = strcat("win-password-spray:", src_endpoint.ip)
| eval excluded = "false"
| lookup windows_security_ingest_rule_exceptions tuning_key
| where isnull(excluded) OR lower(excluded) != "true"
| where accounts >= 10
```
{% endcode %}

The `tuning_key` lines leave out a source the pack's exceptions lookup, `windows_security_ingest_rule_exceptions`, lists.
{% endtab %}
{% endtabs %}

See [Write Detection Rule and hunting queries](/docs/strikeql/guides/detections-and-hunting.md) and [stats](/docs/strikeql/reference/commands/stats.md).

### Rule types

Every type except **Query** takes a filter without pipeline stages, and adds its own fields under the query.

| Rule type | Alerts when | Its own fields |
| --- | --- | --- |
| **Query** | Each matching event, or each row a pipeline returns. | None. |
| **Threshold** | Matches reach a count. | **Threshold field** (blank counts events) and **Alert when count ≥**, at least 1. |
| **New terms** | A value appears for the first time. | **Group field** and **Baseline window (days)**, 1 to 365, 7 by default. |
| **Sequence** | Events happen in order for one entity. | 1 to 4 **Sequence key fields**, 2 to 8 **Stages**, **Complete within (seconds)** (at most the lookback), and an optional event that **Ends an open chain**. |
| **Correlation** | Several conditions match one entity. | 1 to 3 **Correlate on fields**, 1 to 6 **Conditions** (events, or the signals of another rule), **Conditions that must match**, **Events in the listed order** and **Require distinct values**. |
| **Building block** | Never. It records signals for Correlation rules. | **Entity field** and **Minimum events per entity**. |
| **Anomaly** | An entity's event count departs from its own baseline. | **Entity field**, **Anomalous above (standard deviations)** up to 100, **Minimum events**, **Training window (hours)** of at most 90 days, and **Alert on entities absent from training**. |
| **Indicator match** | An event field holds a value from your threat intelligence sources. | **Use the matching settings**, or its own **Fields to compare**, each with its **Indicator kinds** (such as **IP address**, **Domain**, **SHA-256 hash** or **Windows account SID**), **Minimum confidence**, **Settle delay (seconds)** and **Search past days**. |

An **Indicator match** rule follows the indicators of your sources as they come and go, with no edit. See [Match threat intelligence indicators](#match-threat-intelligence-indicators).

Alerts of Threshold, New terms, Sequence, Correlation and Anomaly rules name the entity they are about, so they add risk to it. See [Triage entity risk](risk.md).

### Match threat intelligence indicators

An **Indicator match** rule checks your Telemetry against every live indicator of the sources under **Threat Intelligence**: Forecast, TAXII servers, MISP instances, vendor lists and files. See [Match logs against threat intelligence](../response/threat-intelligence.md). An indicator is live until its source withdraws it or it expires. Indicators marked TLP:RED are never matched.

**Use the matching settings** takes the fields, the confidence and the times from the tenant's **Threat intelligence matching** settings. Turn it off to choose them for this rule only. A value you leave empty still comes from the settings.

Each run reads the distinct values that the rule's query and mapped fields held in its window, and the Control Plane checks each value against the live indicators. The indicator list is never copied into the Indexers, so every live indicator is checked however many there are. A value matches an indicator of a kind its field holds:

| The event value | Matches |
| --- | --- |
| A domain | The same domain, and every domain above it. `login.evil.example` matches the indicator `evil.example`. |
| A URL, in a field mapped with **URL** | The same URL. With **Domain** or **IP address** also chosen, its host as well. |
| An IP address | The same address, and every network range that holds it. `203.0.113.7` matches `203.0.113.0/24`. |
| A file hash | The same hash, as an indicator of its own hash type or as a **File hash** indicator. |
| An email address or a Windows account SID | The same value. |

| Setting | What it does |
| --- | --- |
| **Run every (seconds)** and **Lookback window (seconds)** | How often the rule runs and how much time each run reads. The Atlas Essentials rule runs every 60 seconds over 60 seconds. |
| **Settle delay (seconds)** | Each run reads the window that ended this long ago, so events still on their way are counted. At most 3,600. |
| **Search past days** | When an indicator becomes live, Atlas searches this many past days of Telemetry for it once. `0` matches new Telemetry only. At most 3,650. |
| **Minimum confidence** | Indicators scored below it never alert. |

Events are chosen by the time they happened. An event that reaches an Indexer later than the settle delay is not checked by the scheduled runs. To check it, run a **Recheck**:

1. Open the rule and go to **Indicator searches**.
2. Select **Recheck**, choose **From** and **To**, and select **Start Recheck**.

A Recheck checks the range against every live indicator, as one recorded execution. A rule has one Recheck waiting or running at a time, and a Recheck covers at most the last 3,650 days. **Indicator searches** also lists the **Past-data search** Atlas starts on its own for new indicators, with its state and the alerts it raised. Cancel a search that has not started from its row.

Each indicator found raises one alert, with the indicator, its confidence, severity and marking, and each field and value that held it. A rule with **Grace period (throttle)** on raises one alert per indicator in the grace period. A past-data search or a Recheck never raises a second alert for an indicator already alerted on since its range began. The alert names every source that holds the indicator. When Forecast is one of them, the alert also records a sighting on its indicator, which raises its confidence and extends its validity.

## Schedule and map the rule

<figure><picture><source srcset="../.gitbook/assets/atlas-security-rules-schedule-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-rules-schedule.webp" alt="The Schedule, Alerting and suppression and MITRE ATT&CK sections of the rule editor"></picture><figcaption><p>Schedule and map the rule</p></figcaption></figure>

1. **Schedule type.** **Interval** runs the rule every few seconds. **Cron** runs it on a 5-field **Cron expression**, such as `*/5 * * * *`.
2. **Run every (seconds).** How often the rule runs, from 30 seconds to 30 days. It starts at 300.
3. **Lookback window (seconds).** The time range each run reads, up to 90 days. It starts at 300.
4. **Max alerts per run.** The most alerts one run creates, from 1 to 10,000. It starts at 100. Leave **Notify on alert** on to raise a notification for each alert.
5. **Grace period (throttle).** After an alert, suppresses repeats for **Grace period (seconds)**, 3,600 by default, optionally per value of the throttle fields. When it is off, the lookback window acts as the grace period, so no event is counted twice.
6. **Tactics.** Select the MITRE ATT&CK tactics the rule serves, then enter its **Techniques**, such as T1110.003. The coverage matrix places the rule from its techniques. See [Read MITRE ATT&CK coverage](mitre-coverage.md).

Under **Investigation guidance**, add an **Investigation guide**, **Recommended actions** and **Reference URLs** for the analysts who triage the alerts. They show on every alert of the rule.

## Start from Discover

- In Discover, open **Search actions** and select **Create Detection Rule**. The **Create detection rule** sheet opens with the search's query, its Data View or Indexes as the scope, and the tag **discover**. See [Act on search results](../analytics/discover-actions.md).
- In a record's **Document details**, select **Create Detection Rule** to record a draft from that record. The sheet shows the record's Index as **Source Index**, and the draft goes through review like any other version. See [Open a record and trace its lineage](../analytics/event-details.md).

## Enable the rule

A new rule is created disabled. Its first version is deployed as written, so it needs no review, but it does not run until someone enables it.

1. Open the rule in **Detection Rules**.
2. Select **Enable**.

A rule runs with the Discover access of the person who enables or deploys it: it reads what that person could read, and never more. When you deploy a new version, your own access is recorded for it. Atlas checks the query again before each rule starts. If the meaning of the recorded access changes, the rule stops running until someone enables or deploys it again.

To enable several rules, select them in **Detection Rules** and choose **Enable** in the bar above the table. See [Monitor and manage Detection Rules](monitor-detection-rules.md#act-on-rules).

{% hint style="info" %}
A rule installed by a pack changes only with its pack. To adapt it, open **More rule actions** on the rule and select **Clone as draft**: the copy is a custom rule you can change.
{% endhint %}

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open **Detection Rules** | `detection_rules:read` |
| Create a rule, or start one from Discover | `detection_rules:manage` |
| **Test query** | `discover:read` |
| **Enable** or **Disable** | `detection_rules:deploy` |
| See **Indicator searches** | `detection_rules:read` |
| **Recheck**, or cancel an indicator search | `detection_rules:run` |

A button you may not use stays visible and says which permission it needs when you point at it, for example **Requires the detection_rules:manage permission.**

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Test query** is unavailable and says **Wait for an Indexer to bind the selected source's runtime semantics.** | No Indexer has reported the fields of the Indexes you chose. | Check that an Indexer serves the Index. See [Manage Indexers](../data-management/indexers.md). |
| **A confirmed StrikeQL validation is required before testing the query.** | The query has errors, or is still being checked. | Fix the marked errors and wait for the check. |
| **No events match in the last 300s: widen the query or lookback.** | The test found no events. | Check the Index and the time range in Discover, or widen the lookback. |
| **Threshold rules require a filter without pipeline stages.** | Only a Query rule takes a pipeline. | Remove the pipeline stages, or choose the **Query** type. |
| **Enable** is unavailable and says **Deploy an approved version of this rule first.** | The rule has no deployed version. | Deploy an approved version. See [Review and deploy a Detection Rule version](detection-rule-details.md). |
| **Use Clone as draft to make a custom rule you can change, or disable it.** | The rule belongs to a pack. | Select **Clone as draft** and change the copy. |
| **Intervals must be at least 30 seconds**, **Lookback cannot exceed 90 days** | A schedule value is out of range. | Correct the value named. |
| **Recheck** is unavailable and says **A Recheck of this rule is already waiting or running.** | A rule runs one Recheck at a time. | Wait for it to finish, or cancel it if it has not started. |
| **Recheck** is unavailable and says **Turn the rule on before rechecking it.** | A Recheck runs the deployed, enabled rule. | Enable the rule. |
| An Indicator match rule never raises an alert although live indicators exist | No source is on, matching is off in the settings, or no compared field holds the indicator's kind. | Open **Threat Intelligence**, which says what stops matching, and check the fields compared. |

## Next steps

- [Monitor and manage Detection Rules](monitor-detection-rules.md)
- [Review and deploy a Detection Rule version](detection-rule-details.md)
- [Tune a Detection Rule](detection-rule-tuning.md)
- [Read MITRE ATT&CK coverage](mitre-coverage.md)
- [Investigate and close an alert](alerts.md)
