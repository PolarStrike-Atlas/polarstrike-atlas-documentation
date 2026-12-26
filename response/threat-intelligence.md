---
description: "Choose the threat intelligence your logs are matched against: Forecast, TAXII servers, MISP, vendor lists, feeds, signed deliveries and files, then set how the matching works."
tags: [Threat intelligence, Indicators, TAXII, MISP, STIX, Forecast, Atlas]
publishedAt: "2026-12-12"
updatedAt: "2026-12-24"
---

# Match logs against threat intelligence

**Threat Intelligence** lists the sources of indicators your logs are matched against. An indicator is a value seen in an attack, such as an address, a domain, a link or a file hash. When a log holds a live indicator of any source that is on, Atlas raises an alert that names the indicator, the source and the events.

| You want to | Read |
| --- | --- |
| Add a list, a server or Forecast | [Add a source](#add-a-source) |
| Use Forecast | [Add Forecast](#add-forecast) |
| Know which source types Atlas reads | [Source types](#source-types) |
| Receive documents from another system | [Receive signed deliveries](#receive-signed-deliveries) |
| See whether a source works | [Follow a source](#follow-a-source) |
| Look for one indicator | [Find an indicator](#find-an-indicator) |
| Choose the fields, the look-back and what never matches | [Set how matching works](#set-how-matching-works) |

Open **Intelligence & Response**, then **Threat Intelligence**.

<figure><picture><source srcset="../.gitbook/assets/atlas-intelligence-sources-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-intelligence-sources.webp" alt="The Threat Intelligence page with six sources, their type, status, number of indicators and how each one is read"></picture><figcaption><p>Your sources of indicators</p></figcaption></figure>

## How matching works

1. **Sources give Atlas indicators.** Atlas reads each source on its schedule, when a document arrives, or where the indicators already are for Forecast in the same deployment.
2. **An Indicator match rule compares your logs with them.** Every minute the rule reads the values its fields held in the new logs, and the Control Plane checks each value against every live indicator. The list is never copied into the Indexers and is never cut short.
3. **A new indicator is also searched in past logs.** Atlas searches the past days you choose for it once, so you learn of an attack that happened before the indicator was known.
4. **Each indicator found raises one alert.** When several sources hold the same indicator, one alert names them all.

The pack **Atlas Essentials** installs the rule **Telemetry matched a threat intelligence indicator**, switched off. Switch it on under **Detection Rules**, and matching starts with your first source. See [Match threat intelligence indicators](../security/detection-rules.md#match-threat-intelligence-indicators).

## Add a source

1. Select **Add source**.
2. **Start from** fills in the sheet for a public list, such as **abuse.ch Feodo Tracker**. Choose **Your own source** to fill it in yourself.
3. **Type** says what the source is. See [Source types](#source-types). A source keeps its type.
4. **Name** and **Description** say where the indicators come from. Alerts show the name.
5. **Connection** holds the address, how Atlas signs in, and **Read every**, from 1 minute to 30 days. Turn on **It is on an internal network** for an address inside your network.
6. **Documents** says how to read a record:
   - **Format** is what the document is written in.
   - **Name the fields** tells Atlas which field or column holds the value, the type and the rest. Off, Atlas finds the indicators in the usual fields.
   - **Each document is the whole list** removes an indicator once it leaves the list.
   - **Confidence** and **Marking** apply to records that state none.
7. **Matching** chooses which of its indicators count: their **Types**, the **Lowest confidence**, and how many days an indicator with no end date stays live.
8. **Check source** reads the source now and shows what it holds. Nothing is saved.
9. Select **Add source**. The first reading starts at once.

<figure><picture><source srcset="../.gitbook/assets/atlas-intelligence-add-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-intelligence-add-source.webp" alt="The Add source sheet filled in for a public list, with its type, name, description and the Connection section"></picture><figcaption><p>Add a source</p></figcaption></figure>

Passwords, tokens and keys are kept as secrets and are never shown again. See [Manage secrets](/docs/platform/administration/manage-secrets.md).

## Add Forecast

Choose the type **Forecast**. The sheet says what Atlas found:

| The sheet says | What it means |
| --- | --- |
| **Forecast runs in this deployment** | Atlas reads its published indicators where they are. A new or withdrawn indicator counts at once, and each match is recorded in Forecast as a sighting. |
| **Forecast is in this deployment without a license** | Add its license in **Licenses**, or connect to Forecast in another deployment. |
| **This deployment has no Forecast** | Connect to Forecast in another deployment with its address and an API key that may read Forecast. |

Forecast in this deployment is one source. Forecast in other deployments can be added beside it. Forecast keeps its own indicators, so they are not listed under **Indicators** in Atlas.

## Source types

| Type | What Atlas reads | How it arrives |
| --- | --- | --- |
| **Forecast** | The published indicators of PolarStrike Forecast | In place, or downloaded from another deployment |
| **TAXII server** | STIX 2.1 collections of a TAXII 2.1 server, all of them or one | Downloaded, only what is new each time |
| **MISP** | The attributes of a MISP instance that are marked for detection | Downloaded, only what is new each time |
| **STIX bundle** | A STIX 2.1 bundle at an address | Downloaded |
| **Vendor feed** | A list at an address: JSON, CSV, a plain list with one value per line, STIX, MISP, or text with indicators in it | Downloaded |
| **RSS or Atom** | The indicators written in the articles of a feed | Downloaded |
| **Signed deliveries** | Documents another system posts to Atlas | Delivered |
| **Mailbox** | Messages a mail relay posts to Atlas | Delivered |
| **Uploaded file** | Files you upload, up to 128 MB each | Uploaded |
| **Custom connector** | Any other system, in any of these formats | Downloaded or delivered |

Atlas matches IP addresses, network ranges, domains, URLs, email addresses, file hashes and Windows account SIDs. It understands defanged values such as `hxxp://evil[.]example`.

## Receive signed deliveries

For **Signed deliveries**, **Mailbox** and a delivered **Custom connector**, choose the **Signing key**: a secret of at least 32 characters that the sender also holds. Once the source is added, open it: **For the sender** shows the address to post to and the four headers every delivery carries.

| Header | Value |
| --- | --- |
| `X-PolarStrike-Feed-Timestamp` | The time now in Unix seconds, within 5 minutes |
| `X-PolarStrike-Feed-Delivery` | A new UUID for each document, the same one when it is sent again |
| `X-PolarStrike-Feed-Version` | The number the source shows. It changes when the source is changed. |
| `X-PolarStrike-Feed-Signature` | `v1=` and the hex HMAC-SHA256, with the signing key, of the text the source shows |

A document is at most 4 MB. A document sent twice is read once.

## Follow a source

<figure><picture><source srcset="../.gitbook/assets/atlas-intelligence-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-intelligence-source.webp" alt="The source blocklist.de opened, with its status, indicators, last and next reading, and the buttons More actions and Read now"></picture><figcaption><p>An open source</p></figcaption></figure>

Select a source to open it. Its status is one of these:

| Status | What it means |
| --- | --- |
| **Working** | The last reading succeeded. |
| **Reading** | Atlas reads it now. |
| **Nothing read yet** | The first reading, delivery or upload has not happened. |
| **Failing** | The last reading failed, and the sheet says why. The indicators read before are still matched, and Atlas tries again on schedule. |
| **Off** | It is neither read nor matched. |

**Readings** lists every reading with the number of records and what was new, changed or removed. **Read now** reads it at once. Under **More actions**, **Read again from the start** forgets where Atlas stopped and reads the whole source again, **Turn off** stops matching its indicators, and **Delete** removes the source with its indicators. Alerts already raised stay.

## Find an indicator

**Indicators** lists every indicator of your downloaded, delivered and uploaded sources. Search for an address, a domain, a URL or a hash, or filter by **Source**, **Type** and **Status**:

- **Live**: your logs are compared with it now.
- **Live, ignored**: it is on the list of values that never match in the matching settings.
- **Not live**: it expired, its source is off, it is below the lowest confidence, its type is not chosen, or it is marked TLP:RED.

<figure><picture><source srcset="../.gitbook/assets/atlas-intelligence-indicators-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-intelligence-indicators.webp" alt="The Indicators tab listing addresses, domains, links and file hashes with their source, confidence, severity, marking and status"></picture><figcaption><p>The indicators of your sources</p></figcaption></figure>

Values are shown defanged, so they cannot be followed by mistake. Copy gives the original.

## Set how matching works

Select **Matching settings**, or open **Settings** and then **Threat intelligence matching**. These settings apply to every source in the tenant:

| Setting | What it decides |
| --- | --- |
| **Match logs against threat intelligence** | Whether matching runs at all. |
| **Lowest confidence that matches** | Indicators scored below it never raise an alert, whatever their source. |
| **Wait for late events** | How long after a minute ends Atlas checks it, so events still on their way are counted. |
| **Past logs to search when an indicator is new** | How many past days are searched once. `0` searches none. |
| **Fields to compare** | The event fields that are checked, and what each one holds. |
| **Never match** | Your own addresses, ranges, domains, URLs, email addresses and hashes, one on each line. A domain covers everything under it. Private addresses and reserved names never match. |
| **How long an indicator with no end date stays live** | By type, because an address changes hands sooner than a file hash. A source can set its own number of days. |

A change is a draft that you simulate, approve and publish, like every Atlas setting. See [Change Atlas Settings](../data-management/settings.md). An **Indicator match** rule can choose its own fields and limits instead. See [Match threat intelligence indicators](../security/detection-rules.md#match-threat-intelligence-indicators).

## Who can do what

| Action | Permission |
| --- | --- |
| See sources, readings and indicators | `threat_intel:read` |
| Add, change, read, upload to, turn off and delete sources | `threat_intel:manage` |
| Change the matching settings | `settings:edit`, and `settings:publish` to publish |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Matching is off** | The matching settings turn it off. | Select **Open matching settings** and publish a version that turns it on. |
| **No rule uses these sources** | No **Indicator match** rule is on. | Select **Open Detection Rules** and turn one on, or install **Atlas Essentials**. |
| **The source could not be read** | The address, the sign-in or the format is wrong, or the source is down. | Read the reason, correct it and select **Check source** again. |
| The check reads records but finds no indicators | The values are in fields Atlas does not know. | Turn on **Name the fields** and name the field that holds the value. |
| An internal server is refused | Atlas only reads public addresses unless you say otherwise. | Turn on **It is on an internal network**. |
| A sender is refused | The signature, the time or the version does not match the source. | Compare the headers with **For the sender**. The version changes when the source is changed. |
| A value you know is fine raises alerts | An indicator names it. | Add it to **Never match** in the matching settings. |

## Next steps

- [Investigate and close an alert](../security/alerts.md)
- [Create a Detection Rule](../security/detection-rules.md#match-threat-intelligence-indicators)
- [Working with other technologies](../working-with-other-products.md)
