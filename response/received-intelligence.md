---
description: "Read the signed intelligence packages Forecast delivers to Atlas, check their signature and markings, and ask Forecast about an indicator or entity from an alert, a case or a Discover record."
tags: [Received Intelligence, Forecast, Threat intelligence, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Read received intelligence

**Received Intelligence** lists the intelligence packages that Forecast, the PolarStrike threat intelligence product, delivered to Atlas. Each package arrives sealed and signed, and Atlas keeps it exactly as delivered. You can also ask Forecast a question about a value you found in an alert, a case or a Discover record.

| You want to | Read |
| --- | --- |
| See what Forecast delivered | [Browse packages](#browse-packages) |
| Read one package and check its signature | [Read a package](#read-a-package) |
| Ask Forecast about a value | [Ask Forecast about an indicator](#ask-forecast-about-an-indicator) |
| Follow a question to its answer | [Follow a request](#follow-a-request) |

Open **Intelligence & Response**, then **Received Intelligence**.

## Browse packages

<figure><picture><source srcset="../.gitbook/assets/atlas-security-intel-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-intel-list.webp" alt="The Received intelligence table listing packages from Forecast with their type, markings, status, signature and time received, one of them withdrawn"></picture><figcaption><p>Packages Forecast delivered</p></figcaption></figure>

1. **Search package titles** finds a package by its title.
2. **From** shows only packages from one product. Today Forecast is the only product that sends them.
3. **Marking** shows only packages with one Traffic Light Protocol marking: **TLP:CLEAR**, **TLP:GREEN**, **TLP:AMBER**, **TLP:AMBER+STRICT** or **TLP:RED**.
4. **Package** shows only **Current** packages, or only **Withdrawn** ones. By default the list shows both.
5. **Markings.** How the content may be shared, as Forecast marked it. Respect the markings when you pass the content on.
6. **Status.** **Current**, or **Withdrawn** when Forecast recalled the package. A withdrawn package no longer feeds any decision in Atlas.
7. Select a package to read it. See [Read a package](#read-a-package).

**Signature** reads **Verified** when Forecast's signature over the package checked out, **Not verified** otherwise. The **Type** column says what the package is about, for example a campaign, a malware family or a threat actor. The newest package comes first. Before anything is delivered, the page shows **No intelligence received yet**.

## Read a package

<figure><picture><source srcset="../.gitbook/assets/atlas-security-intel-package-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-intel-package.webp" alt="A received package open in its sheet with who sent it, when, its markings, its status, signature and type, and the content Forecast published"></picture><figcaption><p>A received package</p></figcaption></figure>

1. **Markings.** How the package may be shared. **From** and **Received** beside it say who sent it and when it arrived.
2. **Status.** **Current** or **Withdrawn**. For a withdrawn package, **Withdrawn** and **Reason** say when and why Forecast recalled it.
3. **Signature.** Whether Forecast's signature over the package was verified.
4. **Type.** What the package is about, or **Not stated**.
5. **Content.** What Forecast published: the subject with its summary, names and indicators, the purpose and audience it was released for, its evidence and its handling rules.

Packages are read-only in Atlas. To change or withdraw one, the producer does it in Forecast. See the [Forecast documentation](/docs/forecast/README.md).

{% hint style="danger" %}
Treat a package marked **Not verified** as unauthenticated. Do not act on its content until the signature is confirmed in Forecast.
{% endhint %}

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
| See **Received Intelligence** and read packages | `alerts:read` |
| Ask Forecast and read your requests | `discover:read`, read access to the alert or case, and a clearance assigned to you in Forecast |

**Received Intelligence** is listed only when the realm has received intelligence switched on in **Feature switches**. It is on by default. See [Change Atlas Settings](../data-management/settings.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No intelligence received yet** | No Forecast destination targets Atlas, or nothing was published to it. | In Forecast, set up a PolarStrike product destination for Atlas and publish to it. |
| **No packages match these filters** | The search or filters exclude every package. | Select **Clear filters**. |
| **Ask Forecast** is unavailable and says **No product that answers intelligence requests is part of this deployment.** | Forecast is not installed, licensed or running. | Ask an administrator to check Forecast. |
| A request shows **Refused** | Forecast refused it, for example because you have no clearance in Forecast. | Ask a Forecast administrator to assign you a clearance, then ask again. |
| A request shows **Not delivered** | Forecast was not reachable when you asked. | Ask again unchanged once Forecast is available. |
| **Reload to ask for intelligence** | Your account, realm or permissions changed since the page opened. | Select **Reload**. |

## Next steps

- [Working with other products](../working-with-other-products.md)
- [Investigate and close an alert](../security/alerts.md)
- [Manage cases](../security/cases.md)
- [Run SOAR playbooks](soar.md)
