---
description: "Install an Atlas pack from the built-in catalog or a reviewed archive, read what it installs before you install it, and control which pack archives your realm trusts."
tags: [Packs, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Install a pack

A pack is a versioned bundle of Atlas content. One pack can declare data-source inputs, a parsing pipeline, the Index the data lands in, a Data View, Detection Rules, dashboards, saved searches, scheduled reports, lookups and macros. Installing the pack creates all of it in your realm in one operation, and the pack then manages that content: upgrades, rollbacks and removal change it, people do not.

Open **Packs** under **Data Ingest** in the Atlas navigation (`/atlas/packs`). The page has four tabs:

| Tab | What it holds |
| --- | --- |
| **Catalog** | The packs Atlas ships, read from the built-in registry. |
| **Installed** | The packs installed in your realm, with import, configuration, upgrades, rollbacks, health and removal. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| **Pack builder** | A custom pack authored in the Console. See [Build a custom pack](build-a-custom-pack.md). |
| **Trust** | The signature requirement, whether packs authored in this realm may install, and the trusted publishers. |

## Before you begin

- Atlas is licensed and enabled in your installation. See [Before you begin](../get-started/before-you-begin.md).
- To read the catalog and installed packs you need `packs:read`. To install, configure, upgrade, roll back, uninstall or import you need `packs:manage`. See [Permissions](../reference/permissions.md).
- A pack with collector inputs needs a Node Policy that runs the `collector` role, with at least one Node assigned. See [Add and manage telemetry inputs](collector-inputs.md) and the [platform Node documentation](/docs/platform/README.md).
- A pack that writes to an Index needs an Indexer that hosts that Index. See [Manage Indexers](../data-management/indexers.md).
- A pack that declares stored credentials (for example an API pull source) needs a stored secret, and `secrets:manage` to create one.

## What the built-in catalog contains

The **Catalog** tab lists the packs Atlas ships. Each card shows the vendor logo and name, the pack name and summary, its domain, category and version, **Verified publisher** when a trusted signature verifies, what it ships and how many ATT&CK techniques its Detection Rules cover. The footer shows **Available**, **Installed** or **Update available** with the installed version, and the next step: **Configure install**, **Review configuration** or **Review update**.

Type in **Search packs** to match a name, slug, vendor, category or capability, and narrow the list with the **Domain**, **Category** and **Status** (**Installed**, **Update available**, **Not installed**) filters. Each filter value shows its count. Move between pages with **First page**, **Previous page**, **Next page** and **Last page**, and choose 10, 25, 50 or 100 packs in **Rows per page**.

<figure><picture><source srcset="../.gitbook/assets/atlas-packs-catalog-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-packs-catalog.png" alt="The Packs catalog with Domain, Category and Status filters and pack cards such as Windows and Syslog"></picture><figcaption><p>The Packs catalog. Installed packs show their installed state on the card.</p></figcaption></figure>

A sample of the built-in catalog:

| Pack | Slug | Category | Default Index |
| --- | --- | --- | --- |
| Atlas Essentials | `atlas-essentials` | Platform Essentials | none (Data Views over the built-in Indexes) |
| Windows | `windows-security-ingest` | Endpoint & Host | `windows` |
| Syslog (RFC 5424 / 3164) | `syslog-ingest` | Generic Ingest | `syslog` |
| Linux SSH authentication | `linux-ssh` | Authentication & Identity | `linux_auth` |
| Suricata EVE JSON | `suricata-eve` | Network Analysis | `suricata` |
| Okta System Log | `okta-system` | Authentication & Identity | `okta` |
| SOC Starter App | `soc-starter-app` | Security Applications | none (content over existing Indexes) |

The catalog ranges from cloud audit sources such as AWS CloudTrail and Microsoft Entra ID sign-in logs to compliance applications such as PCI DSS Compliance and SOX ITGC Compliance.

{% hint style="info" %}
**Atlas Essentials** is the default pack. Atlas installs it in every realm automatically, without waiting for an Indexer or a Node. It ships eight dashboards (Security Overview, Detections & Alerts, Infrastructure & Nodes, Telemetry & Ingest, Indexer & Storage, Platform Activity, System Health and Real-Time Operations), seven Data Views (Main, Internal Telemetry, Metrics, Audit, Alerts, Security and Everything), and a few Detection Rules, reports and a lookup of its own. You can configure and upgrade it, but not uninstall it.
{% endhint %}

### What a pack ships

The Windows pack (`windows-security-ingest`) is a complete example:

| Content | What the pack installs |
| --- | --- |
| Inputs | One `windows_event_log` input per channel, each with its own checkpoint. Security, System, Application, PowerShell, Microsoft Defender, Task Scheduler, Remote Desktop, WMI-Activity, BITS, Code Integrity and Windows Firewall collect by default; Sysmon, AppLocker, DNS Client, WinRM, NTLM, SMB, Print Service, OpenSSH, LSA and other channels have their own **Collect** switch. |
| Pipeline | `pipelines/windows.json`, which parses each event into `winlog.*` fields and normalized fields such as `actor.user.name`, `src_endpoint.ip`, `process.cmd_line`, `logon_type_id` and `auth.outcome` |
| Data View | **Windows**, over the `windows` Index, time field `@timestamp` |
| Dashboards | Overview, Authentication, Microsoft Defender, Persistence and other Windows dashboards |
| Detection Rules | Rules mapped to MITRE ATT&CK, for example **Password spray from one source** (`T1110.003`) |
| Reports | Daily and weekly reviews, such as **Daily Windows Security Review** and **Weekly Windows Accounts & Privilege Review** |
| Lookups | `windows-event-codes`, `windows-logon-types`, `windows-logon-failure-codes`, `windows-kerberos-encryption-types` and others |
| Saved search | **Account creation and deletion** |

### The sign-in outcome field

Every source pack that parses sign-ins records the result in `auth.outcome`: `success` or `failure`, taken from that source's own signal. Events that are not a plain sign-in result leave the field unset, so a query never guesses an outcome.

| Source pack | `success` | `failure` |
| --- | --- | --- |
| `windows-security-ingest` | Security event 4624 | Security events 4625 and 4771 |
| `okta-system` | `outcome.result` `SUCCESS` or `ALLOW` on sign-in and authentication events | `FAILURE` or `DENY` |
| `azure-signin` | sign-in error code `0` | any other error code, except interrupted sign-ins, which stay unset |
| `o365` | `UserLoggedIn` | `UserLoginFailed`, or a `UserLoggedIn` whose `ResultStatus` failed |
| `duo` | authentication `result` `success`, administrator `admin_login` | `denied`, `failure`, `error`, `fraud`, `admin_login_error`, `admin_2fa_error` |
| `gsuite` | Login and SAML `login_success` | `login_failure` |
| `linux-ssh` | `Accepted ...` | `Failed ...` and logins refused by policy |
| `openvpn` | `auth_success`, `session_start` | `auth_failure`, `cert_error`, `client_rejected` |
| `linux-auditd` | `USER_AUTH` or `USER_LOGIN` with `res=success` | the same records with `res=failed` |
| `linux-sudo` | not set | failed password authentication |

Identity Security, SOC Starter, ML Detector and SSH Security count sign-ins with this field, so one query compares every source:

{% code title="Sign-in failures per source and account" %}
```strikeql
auth.outcome = "failure"
| stats count AS failures by ingested_via, actor.user.name
```
{% endcode %}

{% hint style="warning" %}
The field is set at ingest. Records stored before a source pack's upgrade do not carry it, and Atlas never rewrites stored records (failed-event replay covers only failed events). A Detection Rule run, backfill or hunt over an older window does not count those sign-ins, and a window that spans the upgrade counts only the sign-ins ingested after it. Each source pack's setup note names the version that added the field.
{% endhint %}

## Install a pack from the catalog

1. Open **Packs** and select the **Catalog** tab.
2. Select the pack card, for example **Windows**. The pack sheet opens. Its header line names the vendor, the publisher and the install state.
3. Read the tabs:

   | Tab | What it shows |
   | --- | --- |
   | **Overview** | **What it installs** (a count per kind; select one to list them on **Contents**), the ATT&CK coverage, **What it collects** (each input with its kind, Index and where it runs) and **Requirements** (**Platforms**, **Runs on**, **Requires packs**, **Capabilities**). |
   | **Contents** | Every asset the pack ships. Search by name, severity or ATT&CK technique, and filter by kind. |
   | **ATT&CK** | The techniques its Detection Rules cover, by tactic. Shown when the pack has coverage. |
   | **Configuration** | The pack parameters, grouped as **Data source**, **Destination**, **Collection switches**, **Credentials** and **Advanced**. |
   | **Versions** | The versions of the pack. |

4. On **Configuration**, set the parameters. For the Windows pack:
   - **Primary channel** (`channel`): leave it on `Security`.
   - **Destination index** (`index`): defaults to `windows`.
   - **Collect Sysmon**, **Collect AppLocker**, **Collect DNS Client queries**: switch on only where the host produces that channel.
5. If the pack can run on more than one placement, choose **Run inputs on**: **Collector Node (relays to an Indexer)** or **Indexer (listens directly)**. The Syslog pack offers both; the Windows pack runs on a collector Node only.
6. For a pack with collector inputs, choose the **Collector Node policy (required)**. The picker lists each Node Policy that runs the `collector` role with its Node count. A policy with an unpublished draft shows **publish or discard its draft first**.
7. Select **Install**. For a pack already installed, the button reads **Configure**, or **Upgrade to** followed by the version when the catalog holds a newer one.

The **Pack installed** sheet opens. **Install result** shows the installed **Version**, the **Command**, **CP publication** (**Committed**), **Collection readiness** (**Not verified by installation**) and how many assets were **Materialized** or **Intentionally omitted**. **Data-source inputs** lists the inputs the pack created; for an HTTP push input it shows the **Collector token**, **shown once, copy it now**, with its setup snippet. **Setup guide** shows the pack's own setup notes. Select **Test parsing on the Sources page** to run a sample line through the pack's pipeline. See [Configure sources](sources.md).

{% hint style="success" %}
To confirm the install worked, open **Discover**, choose the pack's Data View (for the Windows pack, **Windows**) and run a search over the last 15 minutes once a Node reports in.

{% code title="Recent Windows logon failures" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count by actor.user.name, src_endpoint.ip
```
{% endcode %}
{% endhint %}

## Import a pack archive

Use import for a pack that is not in the built-in catalog.

1. Open **Packs**, select the **Installed** tab and select **Import pack**.
2. Under **Package source**, choose the **Source**:
   - **Local .zip archive**: select **Choose pack archive** and pick the ZIP.
   - **HTTPS URL**: enter the **Pack URL** and the **Archive SHA-256** the publisher supplied. Atlas refuses an archive whose bytes differ.
3. Select **Review package**. Atlas inspects the archive without installing it and opens the pack sheet.
4. Configure the parameters and select **Install**.

The pack sheet warns before you install:

| Notice | Meaning |
| --- | --- |
| **Unsigned package** | No publisher signature verifies the archive. It installs only while your realm does not require signatures. |
| **Authored in this realm** | The pack was built in this realm's pack builder. It is not signed and not first-party; installing it records you as the author of this version. |
| **Required packs are not installed** | Install the named packs first. |
| **This archive is older than the installed version** | Use a rollback instead. |

| Limit | Value |
| --- | --- |
| Archive size | 256 MiB |
| Uncompressed content | 256 MiB |
| Entries in the archive | 4,096 |
| Entry name length | 512 bytes |
| Directory depth | 16 |

## Control which archives your realm trusts

Open the **Trust** tab.

| Setting | Effect |
| --- | --- |
| **Require verified signatures** | When **Required**, Atlas rejects imported archives unless a trusted publisher signature verifies. When **Optional**, unsigned archives can install. |
| **Allow packs authored in this realm** | When **Allowed** (the default), packs built in this realm's pack builder can install. They are their own trust class: never signed, never first-party, and recorded with their author. |
| **Trusted publishers** | The Ed25519 public keys Atlas accepts, with **Publisher**, **Algorithm**, **Public key**, **Status** and **Added**. |

To trust a publisher, select **Add publisher**, enter the **Publisher name** and the **Ed25519 public key** (Base64), then select **Add publisher**. Select **Remove** on a publisher to stop trusting its key; new packs it signed no longer verify.

The **Installed** tab shows each pack's **Trust**: the verified publisher, **Authored in this realm**, or **Unsigned**. Filter the table by **Trust** to list one class.

## Pack-managed content

A pack controls the definitions of its dashboards, Data Views, Detection Rules, saved searches, report schedules, lookups and macros. A change to a pack-controlled field returns `PACK_MANAGED_ASSET` and identifies the pack. To customize a dashboard or Data View, duplicate it or change the pack parameters with **Configure**. For report delivery, select the original schedule in **Reports** to approve it, edit recipients or pause it. See [Generate and schedule reports](../analytics/scheduled-reports.md#after-installing-or-upgrading-a-pack).

## Permissions

| Action | Permission |
| --- | --- |
| View the catalog, installed packs and trust settings | `packs:read` |
| Install or import a pack | `packs:manage` |
| Review an archive (local, URL or built-in) before install | `packs:manage` |
| Change the signature requirement, the realm-authored policy and trusted publishers | `packs:manage` |
| Create a stored credential a pack declares | `secrets:manage` |

A user with only `packs:read` sees every control, with a tooltip **You have read-only access to packs.**

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `PACK_ALREADY_INSTALLED` | The same version is already installed. | Use **Configure** to change it. |
| `PACK_DOWNGRADE` | The archive is older than the installed version. | Roll back to an earlier revision. See [Upgrade, roll back or remove a pack](pack-lifecycle.md). |
| `PACK_DEPENDENCY_MISSING` | A required pack is not installed. | Install the packs listed under **Requires packs** first. |
| `PACK_SIGNATURE_REQUIRED` | The realm requires signatures and the archive is unsigned. | Import a signed archive or change the **Trust** setting. |
| `PACK_PUBLISHER_UNTRUSTED` | The archive is signed by a key that is not a trusted publisher. | Add the publisher's key on the **Trust** tab. |
| `PACK_SIGNATURE_INVALID` | The signature does not verify against the archive. | Obtain the archive again from the publisher. |
| `PACK_REALM_AUTHORED_DISALLOWED` | The pack was built in the pack builder and the realm does not allow packs authored here. | Turn on **Allow packs authored in this realm**. |
| `PACK_AUTHORING_REALM_MISMATCH` | The pack was built in another realm's pack builder. | Build it in this realm's pack builder. |
| `PACK_REALM_AUTHORED_SIGNED` | A pack that names the `custom` publisher carries a signature. | Remove the signature; a realm-authored pack is never signed. |
| `PACK_UPLOAD_TOO_LARGE` | The archive exceeds 256 MiB. | Reduce the archive size. |
| `PACK_ZIP_INVALID`, `PACK_MANIFEST_MISSING`, `PACK_MANIFEST_INVALID` | The archive is not a valid pack. | Check the archive with its publisher. |
| `PACK_INPUT_KIND_UNSUPPORTED` | The archive declares an `hec` input. No Node or Indexer receives an HTTP event collector input, so its data would never arrive. The message names each such input. | Ask the publisher for a version that collects through a `syslog_tcp` listener, an `object_store` export or a `puller`. |
| `PACK_URL_HTTPS_REQUIRED` | The pack URL does not use HTTPS. | Use an HTTPS URL. |
| `PACK_PARAMETERS_REQUIRED` | A parameter without a default has no value. | Fill in the parameter on **Configuration**. |
| `PACK_INSTALL_RECOVERY_REQUIRED` | A previous install was interrupted. | Open the retained operation on the **Installed** tab and select **Close recovery** or **Close and reinstall**. |
| `PACK_MANAGED_ASSET` | You edited content a pack manages. | Duplicate it, or change the pack's configuration. |

## Next steps

- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Build a custom pack](build-a-custom-pack.md)
- [Configure sources](sources.md)
- [Manage Indexes](../data-management/indexes.md)
- [Manage Data Views](../data-management/data-views.md)
