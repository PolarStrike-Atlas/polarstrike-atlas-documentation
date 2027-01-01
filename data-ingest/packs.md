---
description: "Install an Atlas pack from the catalog or a reviewed archive, read what it installs before you install it, and choose which pack archives your tenant trusts."
tags: [Packs, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Install a pack

A pack is a versioned bundle of Atlas content: the inputs that collect a source, the parser that reads it, the Index it lands in, a Data View, Detection Rules, dashboards, saved searches, reports, lookups and macros. Installing a pack creates all of it in one step, and from then on the pack manages that content. Later you can change its settings, upgrade it, roll it out to Nodes in stages, roll it back or uninstall it.

| You want to | Read |
| --- | --- |
| Find a pack | [Browse the catalog](#browse-the-catalog) |
| Know what a pack installs before you install it | [Read what a pack installs](#read-what-a-pack-installs) |
| Install a pack | [Install a pack from the catalog](#install-a-pack-from-the-catalog) |
| Install a pack that is not in the catalog | [Import a pack archive](#import-a-pack-archive) |
| See which packs are installed | [See the installed packs](#see-the-installed-packs) |
| Decide which archives your tenant accepts | [Choose which archives your tenant trusts](#choose-which-archives-your-tenant-trusts) |
| Change, upgrade or remove an installed pack | [Upgrade, roll back or remove a pack](pack-lifecycle.md) |
| Build your own pack | [Build a custom pack](build-a-custom-pack.md) |

## Before you begin

- A pack with Node inputs needs a Node Policy that runs the `collector` role, with at least one Node assigned. See [Add and manage telemetry inputs](collector-inputs.md).
- A pack that writes to an Index needs an Indexer to hold it. See [Manage Indexers](../data-management/indexers.md).
- A pack that reads an API with a credential needs that credential stored as a secret first.

## Browse the catalog

Open **Packs** under **Data Ingest**. It has three tabs: **Catalog**, which opens first, **Installed** (see [See the installed packs](#see-the-installed-packs)) and **Trust** (see [Choose which archives your tenant trusts](#choose-which-archives-your-tenant-trusts)).

<figure><picture><source srcset="../.gitbook/assets/atlas-data-packs-catalog-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-packs-catalog.webp" alt="The Catalog tab of Packs: the list of shelves and categories, a search box, the sort order and pack cards with their state and a Review link"></picture><figcaption><p>The catalog lists every pack Atlas ships. Installed packs show their state on the card.</p></figcaption></figure>

1. **Search packs**: match a name, vendor, category, capability or ATT&CK technique.
2. **Recommended first**: the sort order. Order the cards instead by, for example, **Most detection rules**, **Most ATT&CK techniques** or **Installed first**.
3. **Review**: open the pack to read what it installs. Each card shows the vendor, what the pack ships and its state, such as **Installed**.

The **Browse** list on the left picks what the cards show. **Overview** shows the shelves, **All packs** lists every pack, and **Updates available**, **Installed** and **Not installed** narrow the list by state. Below them come each category with its count, and the **Domain**, **Includes**, **Trust** and **Vendor** filters.

The catalog runs from operating systems and network devices to cloud audit sources and compliance applications. A few examples:

| Pack | What it adds |
| --- | --- |
| **Security Platform Essentials** | The Data Views over the built-in Indexes, the health and administration dashboards of the platform, Detection Rules for its components, and the meaning of every event and error code. Every tenant has it. |
| **Atlas Essentials** | Dashboards and Detection Rules for data ingestion and detection: silent sources, records that cannot be read, failing rules and playbooks. It comes with Atlas. |
| **Windows** | Windows Event Log collection into the `windows` Index, with its parser, dashboards and Detection Rules |
| **Syslog (RFC 5424 / 3164)** | A syslog listener into the `syslog` Index |
| **OpenSSH** | OpenSSH server sign-ins and sessions into the `linux_auth` Index |
| **Suricata EVE JSON** | Suricata network events into the `suricata` Index |
| **SOC Starter App** | Dashboards and Detection Rules over Indexes you already have |

{% hint style="info" %}
**Security Platform Essentials** is the default pack. Atlas installs it in every tenant without waiting for an Indexer or a Node. It ships two dashboards, four Data Views (see [Manage Data Views](../data-management/data-views.md)), Detection Rules, two reports, lookups and macros. You can configure and upgrade it, but not uninstall it. Each technology of the platform brings its own pack the same way: **Atlas Essentials**, **Frontier Essentials**, **Keystone Essentials**, **Polaris Essentials** and **Forecast Essentials**. You can remove one of these, and it then stays removed. Their Detection Rules come switched off, except the four of **Security Platform Essentials** that warn when the disk of an Indexer fills up. These are on as soon as an Indexer is connected. A rule that you switch off stays off, also after an update of its pack.
{% endhint %}

## Read what a pack installs

Select a pack card. Its sheet opens on **Overview**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-sheet.webp" alt="The sheet of the Windows pack: its Overview, Contents, ATT&CK, Configuration and Versions tabs, its trust, what it installs and the Configure button"></picture><figcaption><p>Open a pack to read what it installs and collects before you install it.</p></figcaption></figure>

1. **Overview**, **Contents**, **ATT&CK**, **Configuration** and **Versions**: the tabs of the sheet.
2. **Unsigned, allowed by policy**: how far the archive can be trusted. A signed pack reads **Signed by PolarStrike**. A notice below the description explains what it means for your tenant.
3. **What it installs**: how many of each kind of content the pack ships. Select **View** on a kind to list it on **Contents**. **ATT&CK coverage** follows, then, further down, **What it collects** (each input with its Index and where it runs) and **Requirements**.
4. **Configure**: for an installed pack, change its settings. A pack that is not installed shows **Install** here.

| Tab | What it shows |
| --- | --- |
| **Overview** | What it installs, its ATT&CK coverage, what it collects and its requirements. |
| **Contents** | Every item the pack ships. Search by name, severity or ATT&CK technique, and filter by kind. |
| **ATT&CK** | The techniques its Detection Rules cover, by tactic. Shown when the pack has Detection Rules. |
| **Configuration** | The settings you choose when you install it. |
| **Versions** | The versions of the pack. |

### What a pack ships

The **Windows** pack is a complete example:

| Content | What the pack installs |
| --- | --- |
| Inputs | One Event Log input per channel, each reading from where it stopped. Security, System, Application, PowerShell, Microsoft Defender, Task Scheduler, Remote Desktop, WMI-Activity, BITS, Code Integrity and Windows Firewall collect by default; Sysmon, AppLocker, DNS Client, WinRM, NTLM, SMB, Print Service, OpenSSH, LSA and others each have their own switch. |
| Parser | Reads each event into OCSF 1.10: its class, where it came from under `metadata`, and attributes such as `user.name`, `src_endpoint.ip` and `process.cmd_line`. A value OCSF has no attribute for is kept under `unmapped.EventData`. |
| Data View | **Windows**, over the `windows` Index |
| Dashboards | Overview, Authentication, Microsoft Defender, Persistence and other Windows dashboards |
| Detection Rules | Rules mapped to MITRE ATT&CK, for example **Password spray from one source** (T1110.003) |
| Reports | Daily and weekly reviews such as **Daily Windows Security Review** |
| Lookups | The LAPS password attributes, and the exceptions an operator adds to its Detection Rules |
| Saved search | **Account creation and deletion** |

### The sign-in outcome field

Every source pack that reads sign-ins records the result in `auth.outcome`: `success` or `failure`, taken from that source's own result. Events that are not a plain sign-in result leave the field empty, so a search never guesses.

| Pack | `success` | `failure` |
| --- | --- | --- |
| **Windows** | Security event 4624 | Security events 4625 and 4771 |
| **Okta System Log** | A sign-in or authentication result of SUCCESS or ALLOW | FAILURE or DENY |
| **Microsoft Entra ID (Azure AD) sign-in and audit** | Sign-in error code 0 | Any other error code, except interrupted sign-ins, which stay empty |
| **Microsoft 365 audit** | UserLoggedIn | UserLoginFailed, or a UserLoggedIn whose result failed |
| **Duo authentication** | An authentication result of success, or an administrator sign-in | denied, failure, error, fraud, and failed administrator sign-ins or second factors |
| **Google Workspace audit** | A successful login or SAML login | A failed login |
| **OpenSSH** | Accepted | Failed, and logins refused by policy |
| **OpenVPN authentication** | A successful authentication or session start | A failed authentication, a certificate error or a rejected client |
| **Linux auditd** | USER_AUTH or USER_LOGIN records that succeeded | The same records that failed |
| **Sudo, su and pkexec** | Not set | A failed password authentication |

The identity, SSH, machine learning and SOC starter applications count sign-ins with this field, so one search compares every source:

{% code title="All data | sign-in failures per source and account" %}
```strikeql
auth.outcome = "failure"
| stats count AS failures by ingested_via, actor.user.name
```
{% endcode %}

{% hint style="warning" %}
The field is set when an event is stored. Records stored before a pack's upgrade do not carry it, and Atlas never rewrites stored records. A Detection Rule run, backfill or hunt over an older window does not count those sign-ins. Each pack's setup guide names the version that added the field.
{% endhint %}

## Install a pack from the catalog

1. On **Catalog**, select **Review** on the pack and read its sheet.
2. Select the **Configuration** tab and set the pack's settings.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-configuration-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-configuration.webp" alt="The Configuration tab of the Windows pack: the Data source settings with the Primary channel and the Configure button"></picture><figcaption><p>Configuration holds the settings you choose when you install a pack.</p></figcaption></figure>

1. **Configuration**: the settings of the pack. For an installed pack, each shows **Installed value** under it.
2. **Data source**: the required settings for what the pack reads, marked with `*`. Other groups follow, such as the thresholds of its Detection Rules.
3. **Primary channel**: for **Windows**, leave it on **Security**. Switch on extra channels only where the hosts write them.
4. **Configure**: for a pack that is not installed, this button reads **Install**. Select it to install the pack with these settings.

When the pack can run on more than one kind of host, choose where its inputs run: on a collector Node that relays to an Indexer, or on the Indexer itself. For a pack with Node inputs, choose the collector Node Policy. The list shows each Node Policy that runs the `collector` role, with its Node count. A policy with an unpublished draft asks you to publish or discard the draft first.

The **Install result** sheet opens. It shows the installed **Version**, **Control Plane publication**, **Collection readiness** and how many items were **Materialized** or **Intentionally omitted**. **Data-source inputs** lists the inputs the pack created; for an HTTP push input it shows the address and its token once, so copy them then. **Setup guide** shows the pack's own setup notes.

{% hint style="success" %}
To check the install, open **Discover**, choose the pack's Data View (for the Windows pack, **Windows**) and search the last 15 minutes once a Node reports in.

{% code title="Windows Data View | recent logon failures per account and address" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code IN ("4625", "4771")
| stats count by user.name, src_endpoint.ip
```
{% endcode %}
{% endhint %}

## Import a pack archive

Use import for a pack that is not in the catalog, for example a newer version that PolarStrike gave you, or a pack built in this tenant.

1. On **Installed**, select **Import pack**.
2. Fill in the sheet as below.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-import-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-import.webp" alt="The Import pack sheet with the Source list set to a local .zip archive, the Choose pack archive control and the Review package button"></picture><figcaption><p>Import a pack archive that is not in the catalog. Atlas reviews it before anything installs.</p></figcaption></figure>

1. **Source**: **Local .zip archive**, or **HTTPS URL** with the **Pack URL** and the **Archive SHA-256** you got with it. Atlas refuses an archive whose contents differ from that digest.
2. **Pack archive**: select **Choose a file** and pick the ZIP file, or drop it there. It holds the pack's manifest and content. The field then shows the name and the size of the file.
3. **Review package**: Atlas checks the archive without installing it and opens the pack sheet. Set its **Configuration**, then select **Install**.

The pack sheet warns you before you install:

| Notice | What it means |
| --- | --- |
| **Unsigned package** | PolarStrike did not sign the archive. It installs only while your tenant does not require signatures. |
| **Authored in this tenant** | The pack says that it was built in this tenant's pack builder. It is not signed, so install it only when you know who built it. Installing it records you as the author of this version. |
| **Required packs are not installed** | Install the packs it names first. |
| **This archive is older than the installed version** | Roll back instead. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| **A pack operation is pending** | Another pack change is still running. Wait for it, or recover it on **Installed**. |

An archive can be at most 256 MiB, unpacked as well, with at most 4,096 files, file names of up to 512 bytes and folders up to 16 deep.

## See the installed packs

Select the **Installed** tab. **Search installed packs** matches a name, description, type, publisher or source.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-packs-installed-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-packs-installed.webp" alt="The Installed tab of Packs: a search box, the Type and Trust filters, the Build a pack and Import pack buttons and the installed packs with their type, version, trust, source and install time"></picture><figcaption><p>The Installed tab lists the packs in your tenant and how far each can be trusted.</p></figcaption></figure>

1. **Type**: show one type of pack.
2. **Trust**: show **Verified**, **Authored in this tenant** or **Unsigned** packs.
3. **Import pack**: install an archive. See [Import a pack archive](#import-a-pack-archive). **Build a pack** beside it opens the [pack builder](build-a-custom-pack.md).
4. **Windows**: an installed pack, with its **Type**, **Version**, **Trust**, **Source** and when it was **Installed**. **Trust** reads **Signed by PolarStrike**, **This tenant** or **Unsigned**.

Select a pack to open it. See [Upgrade, roll back or remove a pack](pack-lifecycle.md).

## Choose which archives your tenant trusts

Select the **Trust** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-pack-trust-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-pack-trust.webp" alt="The Trust tab of Packs with the Require verified signatures and Allow packs authored in this tenant switches"></picture><figcaption><p>The Trust tab decides which pack archives your tenant installs.</p></figcaption></figure>

1. **Require verified signatures**: when on, a pack is refused unless PolarStrike signed it. It is on from the start. When off, unsigned archives can install.
2. **Allow packs authored in this tenant**: when on, packs built in this tenant's pack builder can install. They are never signed, and Atlas records who installed each version. Turn it off when nobody in your tenant builds packs: then nobody can be sent a pack that only claims to be yours.

The keys that a signature is checked against are part of the Control Plane. An archive that carries any other signature is refused, whatever the first switch says.

{% hint style="warning" %}
The two switches apply as soon as you change them. There is no save step.
{% endhint %}

## Content a pack manages

A pack controls its dashboards, Data Views, Detection Rules, saved searches, report schedules, lookups and macros. A change to one of them is refused and names the pack. To change a dashboard or a Data View, duplicate it, or change the pack's settings. For a report, open the original schedule in **Reports** to approve it, change its recipients or pause it. See [Approve a pack report](../analytics/scheduled-reports.md#approve-a-pack-report).

## Who can do what

| Action | Permission |
| --- | --- |
| See the catalog, the installed packs and the trust settings | `packs:read` |
| Install, import or review an archive; change the trust settings | `packs:manage` |
| Store a credential a pack needs | `secrets:manage` |

Someone with only `packs:read` sees every control greyed out, with **You have read-only access to packs.**

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Required packs are not installed** | The pack needs other packs. | Install the packs the notice names first. |
| **Unsigned package**, and the install is refused | Your tenant requires signatures and the archive has none. | Import the signed archive, or turn off **Require verified signatures** on the **Trust** tab. |
| **This archive is older than the installed version** | A newer version is installed. | Roll back to the older revision. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| "This is version … of the pack, and this Control Plane already has version …" | The archive is older than the pack in the catalog. | Install the pack from the catalog. |
| **A pack operation is pending** | An earlier install or removal has not finished. | Open **Installed** and recover the pending operation. |
| **A required step is missing** when you install | A setting without a default has no value. | Fill in the setting on **Configuration**. |
| **Some of what you entered was not accepted** when you import | The archive is not a valid pack, the URL is not HTTPS, or the signature does not match. | Get the archive again from where it came. If PolarStrike signed it, update your Control Plane first when a newer version is out. |
| The file is too large when you import | The archive is larger than 256 MiB. | Ask whoever made the archive for a smaller one. |

For a code you copied from an error, see [Error codes](../reference/error-codes.md#packs).

## Next steps

- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Configure sources](sources.md)
- [Manage Data Views](../data-management/data-views.md)
