---
description: "Register hosts and accounts with owner and criticality so every search is enriched and risk scoring is weighted, and track entities over time."
tags: [Assets, Identities, Enrichment, Risk, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage assets and identities

**Assets & Identities** is the inventory of your environment: hosts keyed by IP address and accounts keyed by username, each with an owner, a criticality and other context. Atlas uses the inventory in two places:

- **Search enrichment.** Indexers receive the inventory as lookup tables and add its columns to every matching event at search time.
- **Risk weighting.** A detection against a high or critical entity scores higher in risk scoring (the **Risk** page under **Security Operations**). See [Alerts](../security/alerts.md).

Open **Assets & Identities** under **Intelligence & Response** (`/atlas/assets`). The page has three tabs: **Assets**, **Identities** and **Entities over time**.

## Before you begin

- `assets:read` to view the inventory; `assets:manage` to add, edit, import, delete, and to change entity aliases. See [Permissions](../reference/permissions.md).
- Events that carry `src_endpoint.ip` or `actor.user.name`, such as those from the Windows pack. See [Install a pack](../data-ingest/packs.md).

## Add an asset

1. On the **Assets** tab, select **Add asset**.
2. Under **Host identity**, enter the **IP address** (for example `192.0.2.10`) and **Hostname** (up to 253 characters).
3. Under **Operational context**, enter the **Owner** (for example `Payments team`), choose the **Criticality** (`low`, `medium`, `high`, `critical`; default `medium`) and enter the **Environment** (for example `Production`).
4. Select **Add asset**.

Hosts are keyed by IP address, so saving an existing IP updates that asset.

## Add an identity

1. On the **Identities** tab, select **Add identity**.
2. Under **Account identity**, enter the **Username** (up to 128 characters) and **Email**.
3. Enter the **Department**, choose the **Criticality** and set **Privileged account** for administrators.
4. Select **Add identity**.

Accounts are keyed by username, so saving an existing username updates that identity.

## Import from CSV

Select **Import CSV** on the **Assets** or **Identities** tab and choose a `.csv` file. The first row is a header; column order does not matter and unknown columns are ignored. An import holds at most 10,000 rows.

| Tab | Required column | Optional columns |
| --- | --- | --- |
| **Assets** | `ip` | `hostname`, `owner`, `criticality`, `environment`, `tags` (separated by `;`), `notes` |
| **Identities** | `username` | `email`, `department`, `title`, `privileged` (`true`, `yes` or `1`), `criticality`, `tags`, `notes` |

{% code title="assets.csv" %}
```csv
ip,hostname,owner,criticality,environment,tags
192.0.2.10,pay-db-01,Payments team,critical,Production,pci;database
```
{% endcode %}

Identities can also come from directory sync over the LDAP provider configured for sign-in. Those rows show the source **Directory sync**.

## How enrichment appears in search

Indexers attach these columns automatically, on every Index:

| Matched on | Columns added |
| --- | --- |
| `src_endpoint.ip` = asset IP | `asset_host`, `asset_owner`, `asset_criticality`, `asset_environment` |
| `actor.user.name` = identity username | `identity_email`, `identity_department`, `identity_privileged`, `identity_criticality` |

{% code title="Failed logons against critical hosts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count by src_endpoint.ip, asset_owner, asset_criticality
```
{% endcode %}

The destination side is not enriched automatically. Add it with the `lookup` command:

{% code title="Enrich the destination address" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| lookup assets dst_endpoint.ip
```
{% endcode %}

An inventory change reaches Indexers on their next configuration sync. An emptied inventory clears the tables on the next sync.

## How criticality weights risk

| Criticality | Risk multiplier |
| --- | --- |
| `low` | × 0.5 |
| `medium` | × 1.0 (neutral) |
| `high` | × 1.5 |
| `critical` | × 2.0 |

Weighting uses the criticality of the asset (matched by IP address or hostname) or identity (matched by username). It starts as soon as the inventory holds a non-default criticality; there is no separate switch. **Privileged account** is enrichment context and does not change the multiplier.

## Track entities over time

An entity is a host or user whose addresses, names and accounts change over time. Saving an asset or identity creates its entity and records each IP address, hostname, username and email address as an alias with a validity interval.

On **Entities over time**:

- Use **Point-in-time lookup**: choose the **Alias type**, enter the **Value** (for example `192.0.2.10` or `pay-db-01`) and an optional time, then select **Look up** to see which entity held it then.
- Open an entity to see **Aliases over time**. Select **Add alias** to record an alias with **Valid from**, **Valid to**, a **Source** (**Analyst knowledge** or **Observed in telemetry or evidence**) and a reason.
- Select **Merge another entity in** when two entities are the same host or user. Confirm **I reviewed the aliases that move and the effective time**.
- Select **Split aliases off** to move selected current aliases to a new entity.
- Each merge and split is listed under **Merge and split decisions** and can be reverted with **Revert** as a new decision.

## Permissions

| Action | Permission |
| --- | --- |
| View assets, identities and entities | `assets:read` |
| Add, edit, import, delete; add aliases; merge, split, revert | `assets:manage` |

## Troubleshooting

| Message | Cause | What to do |
| --- | --- | --- |
| `criticality must be one of low/medium/high/critical` | The CSV or form has another value. | Use one of the four values. |
| `the CSV needs an ip column` | The assets CSV has no `ip` header. | Add the `ip` column. |
| `the CSV needs a username column` | The identities CSV has no `username` header. | Add the `username` column. |
| `too many rows (max 10000)` | The CSV has more than 10,000 rows. | Split the file. |
| `valid_from may not be in the future` | An alias starts in the future. | Use a past or current time. |
| A merge is refused because of the merge chain | The absorbed entity already resolves a long chain of merges. | Merge the other entity into it instead. |
| An event shows no `asset_*` columns | Its `src_endpoint.ip` matches no asset, or the Indexer has not synced yet. | Check the IP in the inventory and wait for the next sync. |

## Next steps

- [Search in Discover](../analytics/discover.md)
- [Alerts](../security/alerts.md)
- [Run SOAR playbooks](soar.md)
