---
description: "Use Atlas with Forecast, Polaris, Frontier and Keystone: what flows between the products, where it appears in Atlas, and the licenses and permissions each feature needs."
tags: [Atlas, Cross-product, Forecast, Polaris, Frontier]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Working with other products

Atlas exchanges data with the other PolarStrike products installed on the same Control Plane. Forecast sends it threat intelligence and gets verdicts and questions back, Polaris triages its alerts, Frontier writes Telemetry into it, and one Node can collect for Atlas next to roles of other products. Each feature below works only when every product it names is licensed.

| You want to | Read |
| --- | --- |
| Read intelligence Forecast delivered | [Intelligence packages from Forecast](#intelligence-packages-from-forecast) |
| Work a hunt Forecast proposed | [Hunt packages from Forecast](#hunt-packages-from-forecast) |
| Review Detection Rules Forecast wrote | [Detection Rules from Forecast](#detection-rules-from-forecast) |
| Search for Forecast indicators in your data | [Forecast indicators in searches](#forecast-indicators-in-searches) |
| Check an alert against Forecast, or send values to Forecast | [Alerts and Forecast](#alerts-and-forecast) |
| Let Polaris triage Atlas alerts | [Atlas alerts in Polaris](#atlas-alerts-in-polaris) |
| Search Frontier decisions | [Frontier Telemetry and content](#frontier-telemetry-and-content) |
| Run Atlas collection on a Node that serves other products | [One Node for several products](#one-node-for-several-products) |

## Before you begin

- Atlas and each product you connect are licensed. See [Import a license](/docs/platform/administration/import-a-license.md).
- Your role holds the permissions named in each section. See [Permissions](reference/permissions.md).
- For the platform view of every cross-product feature, see [Cross-product features](/docs/platform/cross-product-features.md).

## At a glance

| Feature | Direction | Where you see it in Atlas |
| --- | --- | --- |
| Intelligence packages | Forecast to Atlas | **Received Intelligence** |
| Hunt packages | Forecast to Atlas | **Hunts**, **Received packages** tab |
| Detection proposals and **Watch in SIEM** | Forecast to Atlas | **Detection Rules**, the **From Forecast** section of a rule |
| Indicator enrichment | Forecast to Atlas | `intel_*` fields in Discover and Detection Rule results |
| Alert matches and promotion | Both ways | Alert page, **Work with Forecast** |
| Verdicts and sightings | Atlas to Forecast | Closing an alert or a case |
| Intelligence requests | Atlas to Forecast | Alerts, cases, Discover records |
| SOAR **Add indicator** | Atlas to Forecast | **SOAR** playbooks |
| Threat matches from the gateway | Frontier to Atlas | **SOAR** trigger **On threat match** |
| Atlas alerts in Polaris | Atlas to Polaris, status back | Alert **History** shows **Service identity** |
| Frontier Telemetry and content | Frontier to Atlas | Index `security`, Data View **Security**, pack **AI/LLM Security App** |
| One Node for several products | Shared | **Collection**, Node Policy editor |

## Intelligence packages from Forecast

Forecast delivers sealed, signed intelligence packages. Atlas stores each one exactly as delivered, checks its signature and shows its markings. Packages are read-only in Atlas.

1. In Forecast, create a delivery destination of type **PolarStrike product** that targets Atlas, and deliver a publication to it. See [Forecast and Atlas](/docs/forecast/other-products/atlas.md).
2. In Atlas, open **Received Intelligence** under **Intelligence & Response** and open the package. See [Read received intelligence](response/received-intelligence.md).

**Needs**: `alerts:read`.

## Hunt packages from Forecast

A hunt package carries proposed StrikeQL queries. Atlas creates a planned hunt with no owner. When Forecast recalls the package, the hunt is archived and becomes read-only.

Open **Hunts** under **Security Operations** and select the **Received packages** tab. It lists each package with its outcome. Select an accepted package to open its hunt, take ownership and start it. See [Run a hunt](security/hunts.md).

**Needs**: `hunts:read` to see the hunt, `hunts:manage` to work it.

## Detection Rules from Forecast

Forecast creates Atlas Detection Rules in two ways. Both arrive switched off, so a detection engineer reviews them before they run.

| In Forecast | What Atlas creates | Tag on the rule |
| --- | --- | --- |
| A package of kind **Detection proposal** | A new draft Detection Rule, or a draft version of an existing rule. The rule page shows a **From Forecast** section with the **Package SHA-256**, **Draft version** and **Producer test cases**. | `forecast-package` |
| **Watch in SIEM** on published indicators | A Detection Rule whose StrikeQL matches those indicators | `forecast-intel` |

Forecast revises a `forecast-intel` rule as its indicators change, and retires it (tag `forecast-retired`) when they are withdrawn. If someone edits the rule's query in Atlas, Forecast stops revising that rule.

Open **Detection Rules** under **Security Operations**, review the rule, choose who it runs as and enable it. See [Monitor and manage Detection Rules](security/monitor-detection-rules.md) and [Create a Detection Rule](security/detection-rules.md).

**Needs**: `detection_rules:read`; `detection_rules:approve` and `detection_rules:deploy` to approve, deploy and enable.

## Forecast indicators in searches

Forecast's published indicators reach every Atlas Indexer as the lookup `forecast_indicators`, at most 20,000 indicators. TLP:RED indicators never leave Forecast. The Indexer applies the lookup on the destination address of every record and adds `intel_type`, `intel_severity`, `intel_confidence`, `intel_verdict` and `intel_tlp` to the records that match.

In **Discover**, choose a Data View whose records carry a destination address, for example **Suricata EVE JSON**, and filter on the `intel_*` fields after the first `|`:

{% code title="Suricata EVE JSON Data View | connections to Forecast indicator addresses" %}
```strikeql
event_type = "flow"
| where isnotnull(intel_verdict)
| stats count AS connections, values(dst_endpoint.port) AS ports by src_endpoint.ip, dst_endpoint.ip, intel_severity, intel_verdict
| sort -connections
```
{% endcode %}

To match another field, add `| lookup forecast_indicators <field> OUTPUT intel_severity, intel_verdict` to the search. See [Hunt for Forecast indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md) and [lookup](/docs/strikeql/reference/commands/lookup.md).

**Needs**: `discover:read`.

## Alerts and Forecast

| Feature | What happens | Needs |
| --- | --- | --- |
| Matches | On an alert page, Forecast picks out the values in the evidence and matches them against its published indicators. See [Check the alert against Forecast intelligence](security/alerts.md#check-the-alert-against-forecast-intelligence). | `forecast:read` |
| Promotion | **Promote to indicators** creates Forecast indicators from those values, staged for review or published. See [Promote values to Forecast indicators](security/alerts.md#promote-values-to-forecast-indicators). | `forecast:manage`, and `forecast:publish` to promote as **Published (matchable)** |
| Verdicts and sightings | Closing an alert raised by a `forecast-intel` rule with a disposition sends the disposition to Forecast as a verdict. Closing a case does the same for every `forecast-intel` rule behind its alerts, up to 50 rules; a case closed as a duplicate sends nothing. Alerts from those rules also report sightings. | `alerts:close` or `cases:update` |
| Questions | From an alert, a case or a Discover record, ask Forecast about a value. Forecast answers within your own access, and only you see the answer. See [Ask Forecast about a value](security/alerts.md#ask-forecast-about-a-value) and [Ask Forecast about an indicator](response/received-intelligence.md#ask-forecast-about-an-indicator). | `discover:read`, read access to the record, and a clearance assigned to you in Forecast |
| SOAR **Add indicator** | A playbook step adds an IP address, domain, URL, file hash or email address to Forecast, tagged `soar`. When the Forecast License's indicator limit is reached, the step records **indicator left out** and the run goes on. See [Run SOAR playbooks](response/soar.md). | `soar:manage` to add the step |
| SOAR trigger **On threat match** | A Node with the Frontier `gateway` role matches traffic against Forecast indicators and reports each match to Atlas, which starts every enabled **On threat match** playbook. | Frontier and Forecast licensed, and a `gateway` Node |

## Atlas alerts in Polaris

Polaris reads Atlas alerts through its **PolarStrike Atlas** connector and writes its triage status back. When Polaris triages or escalates an alert, Atlas shows it as acknowledged; when Polaris closes or suppresses it, Atlas shows it as closed. In the alert's **History**, these changes show **Service identity** as the actor.

1. Create an API key from the preset **Polaris Atlas connector key**. It grants only `internal:alerts:read` and `internal:alerts:write`. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
2. Store the key as a secret. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).
3. In Polaris, connect **PolarStrike Atlas** with that secret. See [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md).

{% hint style="danger" %}
The connector key can read every Atlas alert in the realm and change its status. Keep it only as a stored secret, and revoke it when you remove the connector.
{% endhint %}

**Needs**: Polaris and Atlas licensed, and permission to create API keys and secrets.

## Frontier Telemetry and content

A Node with Frontier roles writes gateway and engine decisions to the Atlas Index `security`, which you search through the Data View **Security**. Its requests and Node audit records go to `main` and `audit`. Frontier pages open Atlas **Discover** with a search over the decisions. The Atlas pack **AI/LLM Security App** reads Frontier gateway Telemetry.

Install the pack from **Packs** and open its dashboards, or search the **Security** Data View in Discover. See [Install a pack](data-ingest/packs.md) and [Frontier and other products](/docs/frontier/working-with-other-products.md).

**Needs**: Frontier and Atlas licensed, `discover:read`, and `packs:manage` to install the pack.

## One Node for several products

One Node Policy can give one host roles of several products. The Atlas `collector` role runs next to the Keystone `scanner` and the Frontier `gateway` and `engine` roles. Every Node also writes its own logs and metrics to the Atlas Indexes `internal` and `metrics`.

In the Node Policy editor, add the `collector` role and set the Atlas inputs in its Atlas part. See [Add an input in a Node Policy](data-ingest/collector-inputs.md#add-an-input-in-a-node-policy). The **Collectors** tab of **Collection** then shows the Node and the inputs it runs. See [Add and manage telemetry inputs](data-ingest/collector-inputs.md#check-the-collector-nodes), [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md) and [Node roles](/docs/platform/reference/node-roles.md).

**Needs**: a License for each product whose role the Node runs.

## Next steps

- [Read received intelligence](response/received-intelligence.md)
- [Investigate and close an alert](security/alerts.md)
- [Forecast and Atlas](/docs/forecast/other-products/atlas.md)
- [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md)
- [Cross-product features](/docs/platform/cross-product-features.md)
