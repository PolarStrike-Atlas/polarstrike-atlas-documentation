---
description: "Read the signed intelligence packages Forecast delivers to Atlas, check their signature and markings, and ask Forecast about an indicator from an alert, a case or a Discover record."
tags: [Received Intelligence, Forecast, Threat intelligence, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Read received intelligence

**Received Intelligence** lists the sealed, signed intelligence packages that Forecast, the PolarStrike threat intelligence product, delivered to Atlas. Atlas stores each package exactly as delivered, verifies its signature and shows its markings. Packages are read-only in Atlas.

Atlas can also ask Forecast a question: from an alert, a case or a value in a Discover record, an analyst sends an intelligence request about an indicator or entity and follows it to an answer.

Open **Received Intelligence** under **Intelligence & Response** (`/atlas/received-intelligence`).

<figure><picture><source srcset="../.gitbook/assets/atlas-received-intelligence-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-received-intelligence.svg" alt="Forecast delivers a sealed, signed package through the product exchange to Atlas Received Intelligence; an Atlas analyst sends an intelligence request back to Forecast from an alert, a case or Discover"></picture><figcaption><p>Intelligence flows from Forecast to Atlas as packages; questions flow from Atlas to Forecast as requests.</p></figcaption></figure>

## Before you begin

- Forecast licensed and enabled in the same installation. See the [Forecast documentation](/docs/forecast/README.md).
- In Forecast, a delivery destination of type **PolarStrike product** that targets Atlas, and a governed publication delivered to it. See the [Forecast documentation](/docs/forecast/README.md).
- `alerts:read` to see **Received Intelligence** and read packages. See [Permissions](../reference/permissions.md).
- To send intelligence requests: `discover:read`, read access to the alert or case you ask from, and a clearance assigned to you in Forecast.
- The **Received intelligence** feature switched on in [Atlas Settings](../data-management/settings.md). It is on by default.

## Browse packages

The **Received intelligence** table lists each package with its title, **Producer**, **Entity type**, **Markings** and **Received** time.

- Use **Search packages** to match package titles.
- Filter by **Producer** (the product that sent it) and **Marking**.
- Turn on **Show withdrawn** to include packages their producer withdrew.

Before anything is delivered, the page shows **No intelligence received yet**.

<figure><picture><source srcset="../.gitbook/assets/atlas-received-intelligence-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-received-intelligence-list.png" alt="The Received intelligence table with producer, entity type and markings columns"></picture><figcaption><p>Packages Forecast delivered to Atlas.</p></figcaption></figure>

## Read a package

Select a package to open it.

| Field | Meaning |
| --- | --- |
| **Signature verified** or **Signature not verified** | Whether Atlas verified the producer's signature over the sealed manifest. |
| **Markings** | The handling markings the producer applied. Respect them when you share the content. |
| **Withdrawn by its producer** | The producer withdrew the package. **Withdrawn** and **Withdrawal reason** say when and why. |
| **Contract** | The package contract version. |
| **Content digest (SHA-256)** | The digest of the package content. |
| **Package version** | The producer's version of the package. |
| **Delivery**, **Receipt** | The delivery that carried it and Atlas's receipt. |
| **Signed delivery envelope** | The sealed manifest and signature exactly as the producer delivered them. |

{% hint style="danger" %}
Treat a package marked **Signature not verified** as unauthenticated. Do not act on its content until the producer's signature is confirmed.
{% endhint %}

## Ask Forecast about an indicator

The **Intelligence requests** panel appears on alert and case details. In Discover, the same request is the **Ask Forecast** view of a record's **Document details** sheet. See [Open a record and trace its lineage](../analytics/event-details.md).

1. Open the alert or case and find **Intelligence requests**, or open the record's **Ask Forecast** view.
2. Select **Ask** followed by the receiving product.
3. Under **Ask about**, choose **An indicator** (with its **Indicator type**) or **An entity (actor, malware, campaign)**.
4. Enter the **Value**, for example a source address from `src_endpoint.ip`, up to 512 characters.
5. Optional: enter a **Question (optional)** of up to 2,000 characters.
6. Send the request.

The request stays on the record with its code. To resend it, ask again unchanged.

| Request state | Meaning |
| --- | --- |
| Sending | Atlas recorded the request and is delivering it. |
| Waiting for an answer | Forecast accepted the request. |
| Answered | Forecast answered. The answer shows **Found**, **Marking** and **Assessed**. |
| Refused | Forecast refused it. The code says why. |
| Not delivered | No receiving product was available. |

Forecast answers within the access of the person who asked. Another analyst who opens the record sees **Answered for the person who asked** and must ask themselves to see what they may read.

## Permissions

| Action | Permission |
| --- | --- |
| See **Received Intelligence**, list and read packages | `alerts:read` |
| Send and read intelligence requests | `discover:read`, plus read access to the source alert or case |

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` | You have no clearance in Forecast. | Ask a Forecast administrator to assign one. |
| `EXCHANGE_RECEIVER_UNAVAILABLE` | Forecast is not installed, licensed or running. | Check Forecast in the installation; the request shows **Not delivered**. |
| `EXCHANGE_REFUSED` | Forecast refused the request without a more specific code. | Open the request in Forecast through **Open the request**. |
| `INTELLIGENCE_REQUEST_QUESTION_TOO_LONG` | The question exceeds 2,000 characters. | Shorten it. |
| `INTELLIGENCE_REQUEST_SUBJECT_INVALID` | The value is empty or exceeds 512 characters. | Correct the value. |
| `INTELLIGENCE_PAYLOAD_TOO_LARGE` | A delivered package exceeds the bounds set in **Integrations and handoffs**. | Raise the bound in [Atlas Settings](../data-management/settings.md) or publish a smaller package. |
| **No intelligence received yet** | No Forecast destination targets Atlas, or nothing was delivered. | Configure the destination and delivery in Forecast. |

## Next steps

- [Working with other products](../working-with-other-products.md)
- [Investigate and close an alert](../security/alerts.md)
- [Manage cases](../security/cases.md)
- [Run SOAR playbooks](soar.md)
