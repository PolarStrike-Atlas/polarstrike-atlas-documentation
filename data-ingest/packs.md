---
description: "Install an Atlas pack from the built-in catalog or a reviewed archive, and control which pack archives your realm trusts."
tags: [Packs, Data Ingest, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Install a pack

A pack is a versioned bundle of Atlas content. One pack can declare data-source inputs, a parsing pipeline, the Index the data lands in, a Data View, Detection Rules, dashboards, scheduled reports, lookups and macros. Installing the pack creates all of it in your realm in one operation, and the pack then manages that content: upgrades, rollbacks and removal change it, people do not.

Open **Packs** under **Data Ingest** in the Atlas navigation (`/atlas/packs`). The page has three tabs: **Catalog**, **Installed** and **Trust**. To change a pack after install, see [Upgrade, roll back or remove a pack](pack-lifecycle.md).

## Before you begin

- Atlas is licensed and enabled in your installation. See [Before you begin](../get-started/before-you-begin.md).
- To read the catalog and installed packs you need `packs:read`. To install, configure, upgrade, roll back, uninstall or import you need `packs:manage`. See [Permissions](../reference/permissions.md).
- A pack with collector inputs needs a Node Policy that runs the `collector` role, with at least one Node assigned. See [Add a telemetry input](collector-inputs.md) and the [platform Node documentation](/docs/platform/README.md).
- A pack that writes to an Index needs an Indexer that hosts that Index. See [Indexers](../data-management/indexers.md).
- A pack that declares stored credentials (for example an API pull source) needs `secrets:manage` to create the secret during install.

## What the built-in catalog contains

The **Catalog** tab lists the packs Atlas ships, read from the built-in registry. Each card shows the vendor logo, the pack name, the installed state (**Installed**, **Update available**, or **Available**) and a short summary. Filter by **Domain**, **Category** and **Status**, or search by name, slug, vendor, category or capability.

<figure><picture><source srcset="../.gitbook/assets/atlas-packs-catalog-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-packs-catalog.png" alt="The Packs catalog with Domain, Category and Status filters and pack cards such as Windows and Syslog"></picture><figcaption><p>The Packs catalog. Installed packs show their installed state on the card.</p></figcaption></figure>

A sample of the built-in catalog:

| Pack | Slug | Version | Category | Default Index |
| --- | --- | --- | --- | --- |
| Atlas Essentials | `atlas-essentials` | 1.0.1 | Platform Essentials | `main`, `internal`, `metrics`, `audit`, `alerts` (built in) |
| Windows | `windows-security-ingest` | 1.7.2 | Endpoint & Host | `windows` |
| Syslog (RFC 5424 / 3164) | `syslog-ingest` | 1.4.2 | Generic Ingest | `syslog` |
| Linux SSH authentication | `linux-ssh` | 1.4.1 | Authentication & Identity | `linux_auth` |
| Suricata EVE JSON | `suricata-eve` | 1.5.3 | Network Analysis | `suricata` |
| Okta System Log | `okta-system` | 1.5.1 | Authentication & Identity | `okta` |
| SOC Starter App | `soc-starter-app` | 1.4.2 | Security Applications | none (content over existing Indexes) |

The catalog holds 68 packs in total, from AWS CloudTrail and Microsoft Entra ID sign-in logs to compliance applications such as PCI DSS Compliance and SOX ITGC Compliance.

{% hint style="info" %}
**Atlas Essentials** is installed in every realm automatically, once. It ships eight dashboards (Security Overview, Detections & Alerts, Infrastructure & Nodes, Telemetry & Ingest, Indexer & Storage, Platform Activity, System Health and Real-Time Operations) and six Data Views (Main, Internal Telemetry, Metrics, Audit, Alerts and Everything). If you remove it, Atlas does not reinstall it; install it again from the catalog.
{% endhint %}

### What a pack ships

The Windows pack (`windows-security-ingest` 1.7.2) is a complete example:

| Content | What the pack installs |
| --- | --- |
| Inputs | One `windows_event_log` input per channel (Security, System, Application, Windows PowerShell, PowerShell/Operational, Sysmon, Microsoft Defender, Task Scheduler, Remote Desktop, WMI-Activity, BITS, Code Integrity, AppLocker, Windows Firewall, DNS Client), each with its own checkpoint |
| Pipeline | `pipelines/windows.json`, which parses each event into `winlog.*` fields and normalized fields such as `actor.user.name`, `src_endpoint.ip`, `process.cmd_line` and `logon_type_id` |
| Data View | **Windows**, over the `windows` Index, time field `@timestamp` |
| Dashboards | Nine, including Windows Security, Windows Authentication and Windows Defender |
| Detection Rules | 80 rules mapped to MITRE ATT&CK, for example **Password spray from one source** (`T1110.003`) |
| Reports | Seven scheduled reports, such as the daily Windows security report and the weekly privilege report |
| Lookups | `windows-event-codes`, `windows-logon-types`, `windows-logon-failure-codes`, `windows-kerberos-encryption-types` |

## Install a pack from the catalog

1. Open **Packs** and select the **Catalog** tab.
2. Select the pack card, for example **Windows**. The pack sheet opens on its **Overview** tab, with **ATT&CK** and **Versions** tabs beside it.
3. Read **What it installs**, **What it collects** and **Requirements** (platforms, where the inputs run, required packs and capabilities). Select **Setup guide** to read the pack's own setup notes.
4. Under **Configure**, set the pack parameters. For the Windows pack:
   - **Primary channel** (`channel`): leave it on `Security`.
   - **Destination index** (`index`): defaults to `windows`.
   - **Collect Sysmon**, **Collect AppLocker**, **Collect DNS Client queries**: switch on only where the host produces that channel.
5. If the pack can run on more than one placement, choose **Run inputs on**: **Collector Node (relays to an Indexer)** or **Indexer (listens directly)**. The Syslog pack offers both; the Windows pack runs on a collector Node only.
6. For a pack with collector inputs, choose the **Collector Node policy (required)**. The picker lists each Node Policy that runs the `collector` role with its Node count. A policy with an unpublished draft shows **publish or discard its draft first**.
7. Select **Install**.

The **Install result** sheet shows the installed **Version**, the **CP publication** state, **Collection readiness**, each asset as **Materialized** or **Intentionally omitted**, and the **Data-source inputs** the pack created. Select **Review sources** or **Test parsing on the Sources page** to continue in [Sources](sources.md).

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
2. Under **Package source**, choose **Local .zip archive** and select the **Pack archive**, or choose **HTTPS URL** and enter the **Pack URL**.
3. Optional: enter the **Archive SHA-256**. Atlas refuses the archive if its digest differs.
4. Select **Review package**. Atlas inspects the archive without installing it and opens the pack sheet.
5. Configure the parameters and select **Install**.

An unsigned archive shows **Unsigned package** and can install only while your realm does not require signatures. A URL must use HTTPS.

| Limit | Value |
| --- | --- |
| Archive size | 256 MiB |
| Uncompressed content | 256 MiB |
| Entries in the archive | 4,096 |
| Entry name length | 512 bytes |
| Directory depth | 16 |

## Control which archives your realm trusts

Open the **Trust** tab.

- **Require verified pack signatures**: when on, Atlas rejects imported archives unless a trusted publisher signature verifies.
- **Trusted publishers**: the Ed25519 public keys Atlas accepts. Select **Add publisher**, enter the **Publisher name** and the **Ed25519 public key** (Base64), then select **Add trusted publisher**. Select **Remove** to stop trusting a key; packs it signed no longer verify on future imports.

## Pack-managed content

A pack controls the definitions of its dashboards, Data Views, Detection Rules, report schedules, lookups and macros. A change to a pack-controlled field returns `PACK_MANAGED_ASSET` and identifies the pack. To customize a dashboard or Data View, duplicate it or change the pack parameters with **Configure**. For report delivery, select the original schedule in **Reports** to approve it, edit recipients or pause it. See [Generate and schedule reports](../analytics/scheduled-reports.md#after-installing-or-upgrading-a-pack).

## Permissions

| Action | Permission |
| --- | --- |
| View the catalog and installed packs | `packs:read` |
| Install or import a pack | `packs:manage` |
| Review an archive (local, URL or built-in) before install | `packs:manage` |
| Manage the signature requirement and trusted publishers | `packs:manage` |
| Create a stored credential a pack declares | `secrets:manage` |

A user with only `packs:read` sees every control, with a tooltip **You have read-only access to packs.**

## Troubleshooting

| Code | Cause | What to do |
| --- | --- | --- |
| `PACK_ALREADY_INSTALLED` | The same version is already installed. | Use **Configure** to change it. |
| `PACK_DOWNGRADE` | The archive is older than the installed version. | Use **Roll back** on the **Revisions** tab. |
| `PACK_DEPENDENCY_MISSING` | A required pack is not installed. | Install the packs listed under **Requires packs** first. |
| `PACK_SIGNATURE_REQUIRED` | The realm requires signatures and the archive is unsigned. | Import a signed archive or change the **Trust** setting. |
| `PACK_PUBLISHER_UNTRUSTED` | The archive is signed by a key that is not a trusted publisher. | Add the publisher's key on the **Trust** tab. |
| `PACK_SIGNATURE_INVALID` | The signature does not verify against the archive. | Obtain the archive again from the publisher. |
| `PACK_UPLOAD_TOO_LARGE` | The archive exceeds 256 MiB. | Reduce the archive size. |
| `PACK_ZIP_INVALID`, `PACK_MANIFEST_MISSING`, `PACK_MANIFEST_INVALID` | The archive is not a valid pack. | Check the archive with its publisher. |
| `PACK_INPUT_KIND_UNSUPPORTED` | The archive declares an `hec` input. No Node or Indexer receives an HTTP event collector input, so its data would never arrive. The message names each such input. | Ask the publisher for a version that collects through a `syslog_tcp` listener, an `object_store` export or a `puller`. |
| `PACK_URL_HTTPS_REQUIRED` | The pack URL does not use HTTPS. | Use an HTTPS URL. |
| `PACK_PARAMETERS_REQUIRED` | A parameter without a default has no value. | Fill in **Parameters to supply**. |
| `PACK_INSTALL_RECOVERY_REQUIRED` | A previous install was interrupted. | Open the retained operation on the **Installed** tab and select **Close recovery** or **Close and reinstall**. |
| `PACK_MANAGED_ASSET` | You edited content a pack manages. | Duplicate it, or change the pack's configuration. |

## Next steps

- [Upgrade, roll back or remove a pack](pack-lifecycle.md)
- [Configure sources](sources.md)
- [Manage Indexes](../data-management/indexes.md)
- [Manage Data Views](../data-management/data-views.md)
- [Detection Rules](../security/detection-rules.md)
