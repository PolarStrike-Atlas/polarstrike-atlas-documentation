---
description: "Ask Forecast about an indicator or entity you found in an alert, a case or a Discover record, and follow the request to its answer."
tags: [Intelligence requests, Forecast, Threat intelligence, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Ask Forecast about a value

When an alert, a case or a Discover record holds a value you want to know more about, ask Forecast, the threat intelligence technology of the platform. Forecast answers within your own access, and the request stays with the record you asked from.

| You want to | Read |
| --- | --- |
| Ask Forecast about a value | [Ask Forecast about an indicator](#ask-forecast-about-an-indicator) |
| Follow a question to its answer | [Follow a request](#follow-a-request) |

Threat intelligence itself reaches Atlas as live indicators that **Indicator match** Detection Rules check your Telemetry against. See [Match threat intelligence indicators](../security/detection-rules.md#match-threat-intelligence-indicators).

## Ask Forecast about an indicator

<figure><picture><source srcset="../.gitbook/assets/atlas-security-intel-ask-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-intel-ask.webp" alt="The Ask Forecast sheet on a case with the values found in the case to choose from, the Value and Type fields and an optional question"></picture><figcaption><p>Ask Forecast about a value</p></figcaption></figure>

On a case, open the **Intelligence requests** section. On an alert, open its **Intelligence requests** section. Select **Ask Forecast**, then:

1. **What to ask about.** The indicators and entities Atlas found in the case or alert, such as addresses, domains, hashes and account names. Select one to ask about it.
2. **Value.** The value you ask about. Search the record's values, or type any other value.
3. **Type.** The kind of value: **IP address**, **CIDR range**, **Domain**, **URL**, **Email address**, a hash type, **Account SID**, or **Entity (actor, malware, user, host, process)**. Leave **Let Forecast decide** to let Forecast work it out.
4. **Question.** Optional, up to 2,000 characters: what you want to know, for the analyst who reads the request in Forecast.
5. **Ask Forecast** sends the request.

In Discover, open a record's **Document details**, then its **Ask Forecast** view, and pick one of the **Values in this document** or type a value. Those requests stay with your searches under **Your requests**. See [Open a record and trace its lineage](../analytics/event-details.md).

Forecast answers within your own access. The request and its answer stay on the case or alert you asked from.

## Follow a request

The **Intelligence requests** section lists every request asked from the case or alert, with what was **Asked about**, its state and when it was **Asked**. Select a request to open it.

| State | Meaning |
| --- | --- |
| **Sending** | Atlas recorded the request and is delivering it. |
| **Waiting for an answer** | Forecast accepted the request. |
| **Answered** | Forecast answered. **Answer** lists what Forecast knows, with its marking and when it was assessed. |
| **Refused** | Forecast refused the request. |
| **Not delivered** | Forecast could not be reached. Send it again once it is available. |

Only the person who asked sees the answer. Another analyst who opens the request sees **Answered for the person who asked**, and asks again to see what they may read.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Ask Forecast and read your requests | `discover:read`, read access to the alert or case, and a clearance assigned to you in Forecast |

**Ask Forecast** shows only when the tenant has **Intelligence requests** switched on in **Feature switches**. It is on by default. See [Change Atlas Settings](../data-management/settings.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ask Forecast** is unavailable and says **No technology that answers intelligence requests is part of this deployment.** | Forecast is not installed, licensed or running. | Ask an administrator to check Forecast. |
| A request shows **Refused** | Forecast refused it, for example because you have no clearance in Forecast. | Ask a Forecast administrator to assign you a clearance, then ask again. |
| A request shows **Not delivered** | Forecast was not reachable when you asked. | Ask again unchanged once Forecast is available. |
| **Reload to ask for intelligence** | Your account, tenant or permissions changed since the page opened. | Select **Reload**. |

## Next steps

- [Working with other technologies](../working-with-other-products.md)
- [Investigate and close an alert](../security/alerts.md)
- [Manage cases](../security/cases.md)
- [Run SOAR playbooks](soar.md)
