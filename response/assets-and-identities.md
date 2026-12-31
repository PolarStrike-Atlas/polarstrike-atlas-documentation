---
description: "Register hosts and accounts with an owner and a business criticality, so every search is enriched and entity risk is weighted, and follow which entity held an address, name or account over time."
tags: [Assets, Identities, Enrichment, Risk, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Manage assets and identities

**Assets & Identities** is the inventory of your environment: hosts known by their IP address and accounts known by their username, each with an owner, a business criticality and other context. Every search can use this context by naming its fields, and Atlas uses the criticality to weight entity risk.

| You want to | Read |
| --- | --- |
| See the hosts you registered | [Find an asset](#find-an-asset) |
| Register or update a host | [Add an asset](#add-an-asset) |
| Register or update an account | [Add an identity](#add-an-identity) |
| Load many hosts or accounts at once | [Import from a CSV file](#import-from-a-csv-file) |
| Use the inventory in a search | [How enrichment appears in search](#how-enrichment-appears-in-search) |
| See who held an address, name or account | [Track entities over time](#track-entities-over-time) |

Open **Intelligence & Response**, then **Assets & Identities**.

## Find an asset

<figure><picture><source srcset="../.gitbook/assets/atlas-security-assets-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-assets-list.webp" alt="The Assets tab of Assets & Identities with the Criticality and Environment filters, Import CSV, Add asset, and hosts listed with their IP address, hostname, owner, criticality and environment"></picture><figcaption><p>The asset inventory</p></figcaption></figure>

1. **Assets** lists the hosts, **Identities** the accounts and **Entities over time** the hosts and users whose addresses and names change.
2. **Criticality** shows only hosts of one business criticality.
3. **Environment** shows only hosts of one environment, such as **Production**.
4. **Import CSV** loads many hosts from a file. See [Import from a CSV file](#import-from-a-csv-file).
5. **Add asset** registers a host. See [Add an asset](#add-an-asset).
6. **Criticality.** How much the host matters to the business: **Low**, **Medium**, **High** or **Critical**.

**Search assets** finds a host by its address, hostname, owner, environment or tags. Select a row to open the host: its sheet shows the **Host** and its **Context**, with **Edit** and, under **More actions**, **Delete**. To delete several hosts, select their check boxes and choose **Delete selected**.

## Add an asset

<figure><picture><source srcset="../.gitbook/assets/atlas-security-assets-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-assets-add.webp" alt="The Add asset sheet with the IP address, hostname, owner, criticality and environment of a host"></picture><figcaption><p>Add an asset</p></figcaption></figure>

Select **Add asset**, then:

1. **IP address.** The address the host uses, for example 198.51.100.10. An IPv4 or IPv6 address. A host is known by its address, so an address that is already listed is refused: open that host to change it.
2. **Hostname.** The host's name, up to 253 characters.
3. **Owner.** The team that answers for the host, for example **Payments team**.
4. **Criticality.** **Low**, **Medium**, **High** or **Critical**. It starts at **Medium**.
5. **Environment.** Where the host runs, for example **Production**.
6. **Tags** and **Notes.** Words to find the host by, separated by commas, and whatever the next analyst has to know about it.
7. **Add asset** saves the host.

**Edit** changes only the fields that you change. What a file import or somebody else wrote into the others in the meantime stays.

Saving a host also records its address and hostname on its entity. See [Track entities over time](#track-entities-over-time).

## Add an identity

<figure><picture><source srcset="../.gitbook/assets/atlas-security-identities-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-identities.webp" alt="The Identities tab of Assets & Identities with the Criticality and Access filters, Add identity, and accounts listed with their email, department, criticality and whether they are privileged"></picture><figcaption><p>The identity inventory</p></figcaption></figure>

1. **Criticality** shows only accounts of one business criticality.
2. **Access** shows only **Privileged** or only **Standard** accounts.
3. **Add identity** registers an account.
4. **Privileged.** **privileged** for an administrator account, **No** for any other.

To add an account, select **Add identity**, then:

1. Under **Account identity**, enter the **Username**, up to 256 characters, and the **Email**. An account is known by its username, so a username that is already listed is refused: open that account to change it.
2. Under **Operational context**, enter the **Department** and the **Job title**, choose the **Criticality**, and select **Privileged account** for an administrator account. **Tags** and **Notes** work as they do for a host.
3. Select **Add identity**.

**Privileged account** is context for the analyst. It does not change risk scores: only the criticality does. Accounts can also come from the directory that people sign in with. Atlas reads it every hour and keeps the email address, the department, the job title and the privilege as the directory has them. An account is privileged there when one of its groups has the word **Admin**, **Admins**, **Administrator** or **Administrators** in its name. The criticality, the tags and the notes are yours: the directory never changes them.

## Import from a CSV file

Select **Import CSV** on **Assets** or **Identities**, and choose a CSV file. The first row names the columns, in any order. Unknown columns are ignored, and a file may have any length. A row whose address or username is already listed updates it: a column that the file does not have leaves its field as it is, and an empty cell clears the field. The criticality and the privilege stay when their cell is empty.

The sheet says how many rows are in the inventory. A row that cannot be stored does not stop the others: it is listed with its line in the file and the reason. Correct those rows and import the file again. Rows that say what is stored already change nothing.

| Tab | Required column | Optional columns |
| --- | --- | --- |
| **Assets** | `ip` | `hostname`, `owner`, `criticality`, `environment`, `tags` (separated by `;`), `notes` |
| **Identities** | `username` | `email`, `department`, `title`, `privileged` (`true`, `yes` or `1`), `criticality`, `tags`, `notes` |

{% code title="assets.csv" %}
```csv
ip,hostname,owner,criticality,environment,tags
198.51.100.10,pay-db-01,Payments team,critical,Production,pci;database
198.51.100.21,hr-app-02,People team,high,Production,hr
```
{% endcode %}

## How enrichment appears in search

Name one of these fields in a command, and Atlas adds it to the matching events of every Index. You need no `lookup` command for it.

| Matched on | Fields added |
| --- | --- |
| `src_endpoint.ip` equals the asset's IP address | `asset_host`, `asset_owner`, `asset_criticality`, `asset_environment` |
| `actor.user.name` equals the identity's username | `identity_email`, `identity_department`, `identity_privileged`, `identity_criticality` |

{% code title="Windows Data View | failed logons by host owner and criticality" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4625"
| stats count by src_endpoint.ip, asset_owner, asset_criticality
```
{% endcode %}

The fields are there from the first command on. To search by one of them, write the condition as a command. A condition before the first pipe asks for the event itself, which has no such field.

{% code title="Windows Data View | failed logons on critical hosts" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4625"
| where asset_criticality = "critical"
```
{% endcode %}

The destination side is not enriched on its own. Add it with the `lookup` command:

{% code title="Windows Data View | successful sign-ins with the destination address enriched" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4624"
| lookup assets dst_endpoint.ip
```
{% endcode %}

A change to the inventory counts from the next search on. See [Search events in Discover](../analytics/discover.md).

## How criticality weights risk

When an alert names a host or an account that is in the inventory, its criticality weights the risk points the alert adds:

| Criticality | Risk points |
| --- | --- |
| **Low** | Halved |
| **Medium** | Unchanged |
| **High** | One and a half times |
| **Critical** | Doubled |

The host is matched by its IP address or hostname, the account by its username. Weighting starts as soon as an entry has a criticality other than **Medium**, with nothing to switch on. See [Triage entity risk](../security/risk.md).

## Track entities over time

An entity is a host or a user whose addresses, names and accounts change over time. Atlas records each one as an alias with the time it was held, so you can tell who held an address on the day of an incident.

<figure><picture><source srcset="../.gitbook/assets/atlas-security-entities-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-entities.webp" alt="The Entities over time tab with the Kind and State filters, Find a past holder, and host and user entities with their state, current aliases and number of merge and split decisions"></picture><figcaption><p>Entities over time</p></figcaption></figure>

1. **Kind** shows only **Hosts** or only **Users**.
2. **State** shows only **Active** entities, or only those **Merged** into another entity.
3. **Find a past holder** tells you which entity held an address, name or account at a given time. Choose the **Alias type**, enter the **Value** and, optionally, the time in **At (empty = now)**, then select **Look up**. **Holders of this value over time** lists every holder.
4. **Current aliases.** The addresses, names and accounts the entity holds now.
5. **Decisions.** How many merges and splits name the entity.

**Search entities and aliases** finds an entity by its name or by any address, name or account it holds or held. Select an entity to open its history.

<figure><picture><source srcset="../.gitbook/assets/atlas-security-entity-history-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-entity-history.webp" alt="The history of a host entity with its summary, every address and name it held and when, the merge that moved an address to it, and the Add alias button"></picture><figcaption><p>An entity's history</p></figcaption></figure>

1. **Summary.** The entity's kind, state and current aliases.
2. **Aliases over time.** Every address, name and account the entity held, from **Valid from** to **Valid to**.
3. **Source.** Where Atlas learned the alias, for example **Manual**, **CSV import**, **Directory sync**, **Observed**, **Inventory link** or **Merge**.
4. **Merge and split decisions.** Each merge, split or revert that named the entity, with its reason and effective time.
5. **More actions** offers **Merge another entity in** and **Split aliases off**.
6. **Add alias** records an address, name or account the entity held.

To record an alias, select **Add alias**, choose the **Alias type**, enter the **Value**, and optionally **Valid from (empty = now)** and **Valid to (empty = still held)**. Choose the **Source**, **Analyst knowledge** or **Observed in telemetry or evidence**, enter the **Reason** and select **Record alias**. A past start may not overlap another holder of the value.

When two entities are the same host or user, open the one to keep and select **More actions**, **Merge another entity in**. Choose the entity, check **I reviewed the aliases that move and the effective time**, enter the reason and confirm. To move some current aliases to a new entity, select **Split aliases off**, select the aliases, name the **New entity** and confirm. Each decision is listed under **Merge and split decisions**, where **Revert decision** undoes it as a new decision.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See **Assets & Identities**, the inventory and entities | `assets:read` |
| Add, edit, import or delete hosts and accounts | `assets:manage` |
| Add aliases, merge, split or revert entities | `assets:manage` |

A button you may not use stays visible and says **Requires assets:manage.** when you point at it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No assets in inventory**, **No identities in inventory** | Nothing was registered or imported yet. | Select **Add asset**, **Add identity** or **Import CSV**. |
| The import refuses the file | It has no `ip` column (**Assets**) or no `username` column (**Identities**), a criticality that is not `low`, `medium`, `high` or `critical`, or more than 10,000 rows. | Fix the file and import it again, splitting it if needed. |
| **No other active entity of this kind** | There is no entity to merge in. | Check the **Kind** and **State** of the entity you expected. |
| **A split needs at least two current aliases: one moves, one stays.** | The entity holds only one current alias. | Add the alias to the right entity instead. |
| **This decision was already reverted.** | Someone reverted it before you. | Record a new merge or split if it is still needed. |
| A search shows no `asset_owner` or `identity_email` | No command of the search names the field, or the event's address or username is not in the inventory. | Name the field in a command, such as `\| table src_endpoint.ip, asset_owner`, and check the inventory. |

## Next steps

- [Search events in Discover](../analytics/discover.md)
- [Triage entity risk](../security/risk.md)
- [Investigate and close an alert](../security/alerts.md)
- [Run SOAR playbooks](soar.md)
