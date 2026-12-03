---
description: "Use Atlas with Forecast, Polaris, Frontier and Keystone: what flows between the products, where it appears in the Console, and the licenses and permissions each feature needs."
tags: [Atlas, Cross-product, Forecast, Polaris, Frontier]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Working with other products

Atlas exchanges data with the other PolarStrike products installed on the same Control Plane. Forecast sends it threat intelligence and receives verdicts and questions back, Polaris reads its alerts, Frontier writes Telemetry and threat matches into it, and one Node can run the Atlas `collector` role next to roles of other products. Each feature below is active only when every product it names is licensed in the installation.

<figure><picture><source srcset=".gitbook/assets/atlas-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/atlas-cross-product.svg" alt="Forecast sends intelligence to Atlas and receives verdicts, sightings and requests. Atlas sends alerts to Polaris and receives triage status back. Frontier sends Telemetry and threat matches to Atlas. A composed Node runs the Atlas collector, Keystone scanner and Frontier gateway and engine roles and sends Telemetry to Atlas Indexes."></picture><figcaption><p>What flows between Atlas and the other products.</p></figcaption></figure>

## Before you begin

- Atlas and each other product you connect are licensed. See [Import a license](/docs/platform/administration/import-a-license.md).
- Your role holds the Atlas permissions named in each section, and the other product's permissions where stated. See [Permissions](reference/permissions.md).
- For the platform view of every cross-product feature, see [Cross-product features](/docs/platform/cross-product-features.md).

## At a glance

| Feature | Direction | Where you see it in Atlas |
| --- | --- | --- |
| [Intelligence packages](#intelligence-packages-from-forecast) | Forecast to Atlas | **Received Intelligence** |
| [Hunt packages](#hunt-packages-from-forecast) | Forecast to Atlas | **Hunts**, **Received packages** tab |
| [Detection packages and Watch in SIEM](#detection-rules-authored-by-forecast) | Forecast to Atlas | **Detection Rules**, the rule page's **From Forecast** section |
| [Indicator enrichment](#forecast-indicators-in-searches) | Forecast to Atlas | `intel_*` fields in Discover and Detection Rule results |
| [Alert matches and promotion](#alert-matches-and-promotion) | Both ways | Alert page, **Threat intelligence** and **Promote to indicators** |
| [Verdicts and sightings](#verdicts-and-sightings-to-forecast) | Atlas to Forecast | Closing an alert or a case |
| [Intelligence requests](#ask-forecast-a-question) | Atlas to Forecast | Alerts, cases, Discover records |
| [SOAR **Add indicator**](#soar-steps-that-reach-other-products) | Atlas to Forecast | **SOAR** playbooks |
| [Threat matches from the gateway](#soar-steps-that-reach-other-products) | Frontier to Atlas | **SOAR** trigger **On threat match** |
| [Atlas alerts in Polaris](#atlas-alerts-in-polaris) | Atlas to Polaris, status back | Alert **History** shows **Service identity** |
| [Frontier Telemetry and content](#frontier-telemetry-and-detection-content) | Frontier to Atlas | Index `security`, Data View **Security**, pack `ai-llm-security-app` |
| [One Node for several products](#one-node-for-several-products) | Shared | **Collection**, Node Policy editor |

## Intelligence packages from Forecast

**What flows**: sealed, signed intelligence packages. Atlas stores each one exactly as delivered, verifies its signature and shows its markings. Packages are read-only in Atlas.

**Steps**:

1. In Forecast, create a delivery destination of type **PolarStrike product** that targets Atlas, and deliver a publication to it. See [Forecast and Atlas](/docs/forecast/other-products/atlas.md).
2. In Atlas, open **Intelligence & Response**, then **Received Intelligence**, and open the package.

**Needs**: `alerts:read` in Atlas. See [Read received intelligence](response/received-intelligence.md).

## Hunt packages from Forecast

**What flows**: a hunt package with its proposed StrikeQL queries. Atlas creates a planned hunt with no owner. When Forecast recalls the package, the hunt is archived and becomes read-only.

**Steps**: open **Security Operations**, then **Hunts**, and select the **Received packages** tab. It lists each package with its outcome. Select an accepted package to open its hunt, take ownership and start it. See [Run a hunt](security/hunts.md).

**Needs**: `hunts:read` to see the hunt, `hunts:manage` to work it.

## Detection Rules authored by Forecast

Forecast creates Atlas Detection Rules in two ways. Both arrive disabled, so a detection engineer reviews them before they run.

| Origin in Forecast | What Atlas creates | Tag |
| --- | --- | --- |
| A package of kind **Detection proposal** | A new disabled draft Detection Rule, or a draft version on an existing rule. The rule page shows a **From Forecast** section with the **Package SHA-256**, **Draft version** and **Producer test cases** | `forecast-package` |
| **Watch in SIEM** on published indicators | A disabled Detection Rule whose StrikeQL matches those indicators | `forecast-intel` |

Forecast revises a `forecast-intel` rule as its indicators change and retires it (tag `forecast-retired`) when they are withdrawn. If someone edits the rule's query in Atlas, Forecast stops revising it and its next revision is refused with `DETECTION_RULE_DIVERGED`.

**Steps**: open **Security Operations**, then **Detection Rules**. Review the rule, assign an execution identity and enable it. See [Monitor and manage Detection Rules](security/monitor-detection-rules.md) and [Create a Detection Rule](security/detection-rules.md).

**Needs**: `detection_rules:read`; `detection_rules:approve` and `detection_rules:deploy` to approve, deploy and enable.

## Forecast indicators in searches

**What flows**: Forecast's published indicators reach every Atlas Indexer as the lookup table `forecast_indicators`. The table holds at most 20,000 indicators; TLP:RED indicators never leave Forecast. The Indexer applies it automatically on `dst_endpoint.ip` in every Index and adds `intel_type`, `intel_severity`, `intel_confidence`, `intel_verdict` and `intel_tlp` to matching pipeline rows.

**Steps**: in **Discover**, choose a Data View whose records carry `dst_endpoint.ip`, for example **Suricata EVE JSON** from the Suricata EVE JSON pack (`suricata-eve`), and filter on the `intel_*` fields after the first `|`:

{% code title="Suricata connections to Forecast indicator addresses" %}
```strikeql
event_type = "flow"
| where isnotnull(intel_verdict)
| stats count AS connections, values(dst_endpoint.port) AS ports by src_endpoint.ip, dst_endpoint.ip, intel_severity, intel_verdict
| sort -connections
```
{% endcode %}

To match another field, use `lookup forecast_indicators <field> OUTPUT intel_severity, intel_verdict`. See [Hunt for Forecast indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md) and [lookup](/docs/strikeql/reference/commands/lookup.md).

**Needs**: `discover:read`.

## Alert matches and promotion

**What flows**: on an alert page, Forecast extracts the observables in the evidence and matches them against its published indicators (section **Threat intelligence**). **Promote to indicators** creates Forecast indicators from those observables, staged for review or published.

**Steps**: see [Check the alert against Forecast intelligence](security/alerts.md#check-the-alert-against-forecast-intelligence).

**Needs**: `forecast:read` for matches; `forecast:manage` to promote, and `forecast:publish` to promote as **Published (matchable)**.

## Verdicts and sightings to Forecast

**What flows**: when you close an alert raised by a `forecast-intel` rule with a disposition, Atlas sends the disposition to Forecast as a verdict on that intelligence. Closing a case does the same for every `forecast-intel` rule behind its linked alerts, up to 50 rules; a case closed as a duplicate sends nothing. Alerts from those rules also report sightings.

**Steps**: close the alert or case as usual. See [Investigate and close an alert](security/alerts.md) and [Manage cases](security/cases.md).

**Needs**: `alerts:close` or `cases:update`.

## Ask Forecast a question

**What flows**: an intelligence request about an indicator or entity, from an alert, a case or a Discover record. Forecast answers within the asker's own access; only the person who asked sees the answer. Forecast analysts answer under **Sharing** > **Product requests**.

**Steps**: in the **Intelligence requests** section of an alert or case, select a suggested value or **Ask about another value**, then **Ask**. In a Discover record, open the **Ask Forecast** view of the **Document details** sheet and pick one of the **Values in this document**, or type a value. See [Read received intelligence](response/received-intelligence.md#ask-forecast-about-an-indicator).

**Needs**: `discover:read`, read access to the record, and a clearance assigned to you in Forecast. Without one, Forecast refuses with `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED`.

## SOAR steps that reach other products

| Feature | What flows | Needs |
| --- | --- | --- |
| Step **Add indicator** | Adds an IP address, domain, URL, file hash or email address to Forecast, tagged `soar`, with the playbook run as its provenance. When the Forecast license's indicator limit is reached, the step records `indicator left out` and the run continues. | `soar:manage` to add the step; Forecast licensed |
| Trigger **On threat match** | Forecast publishes indicators on the Node Policy bundle. A Node with the Frontier `gateway` role matches traffic against them inline and posts each match to Atlas, which starts every enabled **On threat match** playbook. | Frontier and Forecast licensed; a `gateway` Node |

See [Run SOAR playbooks](response/soar.md).

## Atlas alerts in Polaris

**What flows**: Polaris pulls Atlas Detection Rule alerts through its SIEM connector **PolarStrike Atlas** and writes triage status back: `triaging` and `escalated` become `acknowledged`, `closed` and `suppressed` become `closed`. In the alert's **History**, these changes show the actor **Service identity**.

**Steps**:

1. Create an API key with the preset **Polaris Atlas connector key**. It grants only `internal:alerts:read` and `internal:alerts:write`. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
2. Store the key as a secret. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).
3. In Polaris, connect **PolarStrike Atlas** with that secret. See [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md).

{% hint style="danger" %}
The connector key can read and change the status of every Atlas alert in the realm. Keep it only as a secret reference and revoke it when you remove the connector.
{% endhint %}

**Needs**: Polaris and Atlas licensed; permission to create API keys and secrets.

## Frontier Telemetry and detection content

**What flows**: a Node with Frontier roles writes gateway and engine decisions to the Atlas Index `security`, readable through the Data View **Security**, and its requests and Node audit records to `main` and `audit`. Frontier pages open Atlas **Discover** with a query over the decision datasets. The Atlas pack **AI/LLM Security App** (`ai-llm-security-app`) reads Frontier gateway Telemetry.

**Steps**: install the pack from **Packs** and open its dashboards, or search the **Security** Data View in Discover. See [Install a pack](data-ingest/packs.md) and [Frontier and other products](/docs/frontier/working-with-other-products.md).

**Needs**: Frontier and Atlas licensed; `discover:read`, and `packs:manage` to install the pack.

## One Node for several products

**What flows**: one Node Policy assigns roles of several products to one host. The Atlas `collector` role can run next to the Keystone `scanner` and the Frontier `gateway` and `engine` roles. Every Node writes its own logs and metrics to the Atlas Indexes `internal` and `metrics`.

**Steps**: in the Node Policy editor, add the `collector` role and configure the Atlas inputs on the Atlas tab. See [Add and manage telemetry inputs](data-ingest/collector-inputs.md), [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md) and [Node roles](/docs/platform/reference/node-roles.md).

**Needs**: a license for each product whose role the Node runs.

## Next steps

- [Read received intelligence](response/received-intelligence.md)
- [Investigate and close an alert](security/alerts.md)
- [Forecast and Atlas](/docs/forecast/other-products/atlas.md)
- [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md)
- [Cross-product features](/docs/platform/cross-product-features.md)
