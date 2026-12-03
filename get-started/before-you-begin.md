---
description: "Check the license, roles, Indexer, collector Node and packs that Atlas needs before you search, detect or respond."
tags: [Atlas, Prerequisites, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Before you begin

Atlas runs on the shared PolarStrike platform. Before you use it, the platform must be installed and signed in, Atlas must be licensed, and the data path from a source to an Index must exist. This page lists each prerequisite and the page that documents it.

## Before you begin

- The Control Plane is installed and you can sign in to the Console. See [Getting started](/docs/platform/getting-started.md) and [Sign in to the Console](/docs/platform/account/sign-in.md).
- You know which realm you work in. Atlas data, Detection Rules and cases belong to one realm. See [Realms and scopes](/docs/platform/concepts/realms-and-scopes.md).

## License

Atlas is licensed under the product key `atlas`. Without an active Atlas entitlement the Atlas pages show the platform's license lock screen instead of data.

- Apply the license: [Import a license](/docs/platform/administration/import-a-license.md).
- What each license state means: [Licensing states](/docs/platform/concepts/licensing-states.md).

## Roles and permissions

Every Atlas page and action checks a permission, for example `discover:read` for Discover or `detection_rules:deploy` to switch a Detection Rule on. A navigation item you have no permission for is hidden, and a control you cannot use stays visible with a tooltip that names the missing permission.

Three built-in roles cover most Atlas work:

| Built-in role | What it grants in Atlas |
| --- | --- |
| `security_admin` | Full control of alerts, Detection Rules, dashboards, Discover, Data Views, packs, Sigma, SOAR, baselines, risk, hunts, sources and cases (except `cases:delete`); Index management without deletion or crypto-erase; read access to Indexers, Indexer Policies, pullers and usage |
| `security_analyst` | Read access across Atlas, plus triage: `alerts:ack`, `alerts:close`, case create, update, assign and comment, hunt management, saved-search management, `risk:contribute` and `risk:triage` |
| `node_operator` | Sources and HTTP push endpoints, pullers, pipelines and failed events, Indexers, Indexer groups and Indexer Policies, Index placement, `usage:read` |

`super_admin` and `realm_owner` hold every Atlas permission. To grant a narrower set, clone a built-in role and edit the copy.

- The full permission list per page: [Permissions](../reference/permissions.md).
- Grant a role: [Assign a role](/docs/platform/identity/assign-a-role.md), [Create a custom role](/docs/platform/identity/create-a-role.md).

## An Indexer

Atlas stores every Index on Atlas Indexers. Search, dashboards and Detection Rules return nothing until at least one Indexer is enrolled and online.

- Enroll it: [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md).
- Check its state and storage in Atlas: [Manage Indexers](../data-management/indexers.md).

## A collector Node

Host and network sources are read by a Node that runs the Atlas `collector` role. The role is assigned through a Node Policy. One Node can run the `collector` role next to roles of other products, for example the Keystone `scanner` or the Frontier `gateway`.

- Create the policy with the `collector` role: [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).
- Enroll the Node into that policy: [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
- Which roles can share a host: [Node roles](/docs/platform/reference/node-roles.md).

HTTP push and API pull sources do not need a collector Node. See [Configure sources](../data-ingest/sources.md).

## Packs

A pack installs the inputs, pipeline, Index, Data View, Detection Rules and dashboards for one data source. **Atlas Essentials** (`atlas-essentials`) is installed in every realm automatically and ships the Data Views over the built-in Indexes `main`, `internal`, `metrics`, `audit` and `alerts`. It cannot be uninstalled. To collect a source no pack covers, author your own pack in the pack builder. Install one pack per additional source, for example **Windows** (`windows-security-ingest`).

- [Install a pack](../data-ingest/packs.md)
- [Build a custom pack](../data-ingest/build-a-custom-pack.md)

## Optional prerequisites

| Feature | Needs | Documented in |
| --- | --- | --- |
| **Ask AI** in Discover, AI triage, Vela proposals decided in **Approvals** | An AI model serving the realm | [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md) |
| Detection Rules, baselines and scheduled reports that run unattended | A service account to run as | [Create a service account](/docs/platform/identity/create-a-service-account.md) |
| Packs and sources that read a cloud API | A stored secret | [Store and rotate secrets](/docs/platform/administration/manage-secrets.md) |
| Email delivery of reports and notifications | SMTP | [Configure email delivery](/docs/platform/administration/configure-smtp.md) |
| Intelligence from Forecast | A Forecast license in the same installation | [Working with other products](../working-with-other-products.md) |

## Next steps

- [Quickstart](quickstart.md)
- [How Atlas works](../concepts/how-atlas-works.md)
- [Permissions](../reference/permissions.md)
