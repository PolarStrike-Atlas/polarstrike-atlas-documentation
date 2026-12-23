---
description: "Check the license, roles, Indexer, collector Node and packs Atlas needs before you search, detect or respond."
tags: [Atlas, Prerequisites, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Before you begin

Atlas runs on the shared PolarStrike platform. Before it shows any data, the platform must be installed, Atlas must be licensed, and records must have a way from a source into an Index. This page lists each prerequisite and where it is set up.

| You need | Why | Set it up in |
| --- | --- | --- |
| A signed-in Console | Atlas lives in the Console. | [Getting started](/docs/platform/getting-started.md), [Sign in](/docs/platform/account/sign-in.md) |
| An Atlas License | Without it, Atlas pages show a License screen instead of data. | [Import a license](/docs/platform/administration/import-a-license.md) |
| A role with Atlas permissions | Every page and button checks a permission. | [Roles and permissions](#roles-and-permissions) |
| An Indexer | Indexes are stored on Indexers. With none, searches return nothing. | [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md) |
| A collector Node | It reads host and network sources. | [A collector Node](#a-collector-node) |
| A pack per data source | It installs everything one source needs. | [Packs](#packs) |

## The realm you work in

Atlas data, Detection Rules, dashboards and cases belong to one realm. The realm switch in the top bar says which realm you are in. See [Realms and scopes](/docs/platform/concepts/realms-and-scopes.md).

## License

Atlas needs an active Atlas License in the installation. While it is missing or expired, Atlas pages show the License screen instead of data. See [Import a license](/docs/platform/administration/import-a-license.md) and [Licensing states](/docs/platform/concepts/licensing-states.md).

The License limits only the data the Indexers take in per day. Indexers and Nodes are not limited, and a copy kept on a high-availability replica is not counted again. The built-in trial allows 2 GB a day. Data is never refused at the limit: days over it count toward **Read-only** instead.

## Roles and permissions

Every Atlas page and action checks a permission, for example `discover:read` to open Discover. A page your roles cannot open is not in the navigation. A button you cannot use stays visible and says why when you point at it.

| Built-in role | What it is for in Atlas |
| --- | --- |
| **Platform administrator** | Every Atlas permission, in every realm. |
| **Realm administrator** | Every Atlas permission in its realm, including Index deletion and the storage price and budgets. |
| **Security engineer** | Builds and runs Atlas: Detection Rules, alerts, dashboards, Discover, Data Views, packs, SOAR, baselines, risk, hunts, cases, collection, Indexers, Indexes, parsers and Atlas Settings. |
| **Security analyst** | Searches and investigates: reads across Atlas, acknowledges and closes alerts, works cases, hunts and risk, and keeps its own saved searches. Changes no configuration. |

For a narrower set, clone a built-in role and change the copy.

- Every permission Atlas uses: [Permissions](../reference/permissions.md).
- Give a role: [Assign a role](/docs/platform/identity/assign-a-role.md), [Create a custom role](/docs/platform/identity/create-a-role.md).

## An Indexer

Atlas stores every Index on Indexers. Discover, dashboards and Detection Rules return nothing until at least one Indexer is enrolled and online.

- Enroll it: [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md).
- Check it and its storage: [Manage Indexers](../data-management/indexers.md).

## A collector Node

Host and network sources are read by a Node that runs the Atlas `collector` role. The role comes from the Node's Node Policy. One Node can run the `collector` role next to roles of other products.

- Add the `collector` role to a Node Policy: [Create and publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).
- Enroll the Node into that policy: [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
- Which roles can share a host: [Node roles](/docs/platform/reference/node-roles.md).

HTTP push and API pull sources need no collector Node. See [Configure sources](../data-ingest/sources.md).

## Packs

A pack installs everything one data source needs: inputs, pipeline, Index, Data View, Detection Rules, dashboards, saved searches and reports. **Security Platform Essentials** is installed in every realm on its own. It brings the Data Views over the built-in Indexes and the dashboards **Platform Health** and **Platform Administration**. It cannot be removed. The pack **Atlas Essentials** adds the dashboards for data ingestion and Detection Rules.

Install one pack per other source, for example **Windows**. For a source no pack covers, build your own pack.

- [Install a pack](../data-ingest/packs.md)
- [Build a custom pack](../data-ingest/build-a-custom-pack.md)

## Optional

| Feature | Needs | Set it up in |
| --- | --- | --- |
| Vela, the assistant that answers questions about your data | An AI model that serves the realm | [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md) |
| Sources that read a cloud API | A stored secret | [Store and rotate secrets](/docs/platform/administration/manage-secrets.md) |
| Reports sent by email | Email delivery | [Configure email delivery](/docs/platform/administration/configure-smtp.md) |
| Saved search results sent to another system | An HTTPS integration | [Add an integration](/docs/platform/administration/add-an-integration.md) |
| Intelligence from Forecast | Forecast in the same installation | [Working with other products](../working-with-other-products.md) |

## Next steps

- [Quickstart](quickstart.md)
- [How Atlas works](../concepts/how-atlas-works.md)
- [Permissions](../reference/permissions.md)
