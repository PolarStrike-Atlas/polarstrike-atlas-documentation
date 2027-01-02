---
description: "Add an Atlas Indexer with a one-time join command, read its health and the Indexes it holds, choose its Indexer Policy, let it take no new records, and remove it."
tags: [Indexers, Infrastructure, Data Management, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Manage Indexers

An Indexer stores Atlas Indexes, applies ingest pipelines and answers searches. Each Indexer keeps the records of one technology and one tenant for good, so an Atlas Indexer holds the Atlas Indexes of its tenant. The [System Indexes](indexes.md#system-indexes) belong to the platform and lie on Atlas Indexers, or on Forecast Indexers in a tenant without Atlas. The leading Control Plane looks after all Indexers, so this page works without Atlas too. Indexers prove who they are to the Control Plane with a certificate issued when they join, and run the configuration of an Indexer Policy.

| You want to | Read |
| --- | --- |
| See every Indexer and whether it is online | [Find an Indexer](#find-an-indexer) |
| Add an Indexer | [Add an Indexer](#add-an-indexer) |
| See what one Indexer holds and how it runs | [Open an Indexer](#open-an-indexer) |
| Set what an Indexer follows | [Manage Indexer Policies](#manage-indexer-policies) |
| Keep new records away from it | [Take no new records](#take-no-new-records) |
| Take an Indexer out of service | [Remove an Indexer](#remove-an-indexer) |

## Before you begin

- Your role holds `indexers:read` to look. Each action needs its own permission; see [Who can do what](#who-can-do-what).
- To add an Indexer: a host that can reach the Control Plane on port 8443, and a package of the Atlas Indexer published under **System**, **Software**. What the host needs is in [Before you begin](/docs/platform/before-you-begin.md).
- Port 8444 of that host open for your Nodes, every Control Plane and your other Atlas Indexers. Setup opens it in the firewall of Windows. On Linux, open it yourself.
- To decide where Indexers run and how many you need, see [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md).

## Find an Indexer

Open **Indexers** under **Infrastructure**. The page has five tabs: **Indexers**, **Indexer Policies**, **Indexer Groups**, **Enrollment Tokens** and **Uninstall Tokens**. Type part of a name, address, status or version in **Search Indexers**.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexers.webp" alt="The Indexers tab under Infrastructure: the Type and Status filters, the buttons Object storage and Add Indexer, and the Indexers with their name, address, status, what they do with new records, version, storage, Indexes and rates"></picture><figcaption><p>The Indexers tab lists every Indexer, its type and whether it is online.</p></figcaption></figure>

1. **Type**: show only **Atlas Indexer** or **Forecast Indexer**.
2. **Status**: show only Indexers in some states.
3. **Object storage**: where old records go. See [Move old records to an object storage](/docs/platform/infrastructure/object-storage-for-old-records.md).
4. **Add Indexer**: add one. When there is more than one kind, it asks **Which Indexer?**; with only Atlas it reads **Add Atlas Indexer**. See [Add an Indexer](#add-an-indexer).
5. **Name**: select an Indexer to open its page.
6. **Status**: what the Control Plane last saw.

| Status | Meaning |
| --- | --- |
| **Online** | It answers, and nothing stands still. |
| **Degraded** | It answers, and something on it needs a person now, or an Index takes no new logs there. Its page says what. |
| **Offline** | It does not answer. |
| **Unknown** | The Console could not read the list again, so what you see may be old. |

**Records** says what each Indexer does with records: **Takes records**, **Keeps copy 1**, or **Takes no new records** when somebody chose that. **Joining the other Indexers** stands there for a few seconds after an Indexer was added. It gets records as soon as all others know it.

Select an Indexer to open its page. Tick several to remove them at once. An Indexer that you removed is not in the list any more; its page still opens from a link.

## Add an Indexer

The Indexer appears in the list only when its host connects with the one-time token.

1. On the **Indexers** tab, select **Add Atlas Indexer**, or **Add Indexer** and then **Atlas Indexer**. The sheet opens and creates a one-time enrollment token.
2. Under **What it does**, choose what the Indexer is for, as in the table below. A new choice makes a new token.
3. Choose the package as below and run the command on the host.

| What it does | Choose it when |
| --- | --- |
| **Take new records** | The tenant needs its first Indexer, or more room and more speed. The Indexers that take new records share them, and each record is on one of them. |
| **Keep a copy** | Records have to stay when an Indexer is lost. The Indexer keeps a copy of everything that the others hold. **Number of the copy**, from 1 to 9, says which copy: Indexers with the same number keep one copy together, and another number makes one more copy. |

The choice never changes. For the other one, remove the Indexer, erase its data and add it again. A copy needs something to copy, so the first Indexer takes new records. Without one that does, the sheet says that there is none whose records another one could copy.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-add.webp" alt="The Add Atlas Indexer sheet: the operating system, package and version of the Indexer package and the join command with its one-time token"></picture><figcaption><p>The sheet creates a one-time token and builds the join command for the package you choose.</p></figcaption></figure>

1. **Operating system**: **Linux** or **Windows**. A system with no published package reads **(not published)**.
2. **Package**: the format to install, for example **DEB package** or **MSI installer**.
3. **Version**: the published version and architecture.
4. **Run in a root shell**: the join command, with the token in it. For the MSI installer, open it on the host and enter the values that the sheet shows on its page **Connect to the Control Plane**. The file of a private certificate authority is chosen there with a button and not typed. See [Install an MSI](/docs/platform/infrastructure/install-by-hand.md#install-an-msi).

Keep the sheet open while the command runs on the host.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-waiting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-waiting.webp" alt="The Add Atlas Indexer sheet scrolled to the join command: Copy command, the sheet waiting for the Indexer to connect and the Cancel button"></picture><figcaption><p>Run the join command on the host. The Indexer is added only when it connects with this token.</p></figcaption></figure>

1. **Copy command**: copies the join command. Run it on the host as root, or in PowerShell as Administrator on Windows. It downloads the package from the Control Plane, checks it, installs it and joins the host.
2. **Waiting for the Atlas Indexer to connect…**: the sheet asks the Control Plane every few seconds. When the Indexer connects it shows **Atlas Indexer connected** and the Indexer appears on the **Indexers** tab.
3. **Cancel**: closes the sheet. A token no Indexer has used stops working.

Under **Settings of the host**, you can give the Indexer a name, a public address and a data folder, for example on another drive. Fill them in before you copy the command, because they are a part of it. Setup never moves data later. What each one means, and what happens when it is empty, is in [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md#run-the-join-command-and-wait).

The token is shown once and cleared when the sheet closes; closing the sheet before the Indexer connects invalidates an unused token. To add another Indexer, open the sheet again for a new token. **Enrollment Tokens** lists the ones that are still open.

To set another port, or for a host that cannot download from the Control Plane, install the package yourself. See [Install a component by hand](/docs/platform/infrastructure/install-by-hand.md#choose-more-values).

## Open an Indexer

Select an Indexer on the **Indexers** tab.

<figure><picture><source srcset="../.gitbook/assets/atlas-data-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-data-indexer-page.webp" alt="The page of the Atlas Indexer polarstrike-indexer-01: Actions, its health, rates and storage, the section list and the Indexes it holds"></picture><figcaption><p>An Indexer's page shows its health, the Indexes it holds, its policy and its identity.</p></figcaption></figure>

1. **Actions**: **Rename**, **Commands on the host**, **Take no new records**, **Open its log in Discover** and **Remove**.
2. **Health**: **Healthy**, **Needs attention** or **Does not answer**. **Records** says what it does with new records, and whether some of them are not at the other Indexers yet. **Ingest**, **Searches**, **Storage** with the used part of its disk and the room left, **Indexes** and **Last heard** follow.
3. **Indexes**: what each Index holds on this Indexer, with its **Records**, **Size**, **Oldest record** and **Newest record**. The records are those that this Indexer took. The size is what the Index takes on its disk, copies for other Indexers included. Every Atlas Indexer has all Atlas Indexes, so nobody places an Index.
4. **Policy**: the Indexer Policy it runs, and whether it has applied it.

| Section | What it shows |
| --- | --- |
| **Indexes** | What each Index holds here now. |
| **Inputs** | The ports at which the Indexer takes lines itself, without a Node. For each one: whether it is open and why not, and how many lines it received, stored and lost since its start. |
| **Policy** | The one Indexer Policy it runs, and whether it has applied it. |
| **Software** | Its version, and where it stands in the update of the platform. |
| **Security events** | What happened with its identity. |
| **Identity** | Its ID, the SHA-256 of its key, its certificate and when it ends. The key stays the same for its whole life, and the Indexer renews its certificate by itself. |
| **Notes** | What the Indexer says about how it works, and nobody has to do anything about. The section is there only when it says something. |

An Atlas Indexer and a Forecast Indexer can run on one host. Each of them plans with the whole computer, so give each a part of it, for example 60 and 40 percent. See [How much of the computer it may use](/docs/platform/infrastructure/change-an-installation.md#change-a-name-or-a-port).

**What needs attention** stands at the top of its page when the Indexer has something to tell, for example about a damaged file or a certificate that ends. Each entry says what is so and what you can do, and goes away by itself when the cause is gone.

**One Index takes no new logs on this Indexer.** stands there when the Indexer cannot run the parser of an Index, for example because the parser needs a newer Indexer. The page names each Index with the reason, and the page of the Index says it too. New logs of that Index wait where they are sent from, and nothing is stored half read.

To change the policy, select **Change policy** in **Policy**, choose a published Indexer Policy or **That of its Indexer Group, or the default one**, and select **Save**. The Control Plane sends it to the Indexer at once, or when the Indexer is back.

## Manage Indexer Policies

An Indexer Policy says how Indexers read the values of a record, what each role sees of the records, and what an Indexer tells about itself. Saving creates a draft; publishing the saved revision changes what the Indexers follow.

1. On **Indexer Policies**, select a policy to open it, or **Create indexer policy** to add one.
2. Use the section list: **Information**, **Records**, **Access**, **Log and measurements**, **Protection**, **Usage** and **Change history**.
3. Change values and select **Save draft**. **Discard changes** drops unsaved edits.
4. Select **Publish to indexers**. **Staged rollouts** publishes to Indexers in stages, and **Revision history** shows earlier revisions.

[Publish an Indexer Policy](/docs/platform/infrastructure/publish-an-indexer-policy.md) describes every setting, also the rules for what a role sees.

There are no limits for ingest or searches to set. An Indexer takes what it can store and lets senders wait when it cannot, and no search is cut off. How long records stay is set on each [Index](indexes.md).

A policy that an earlier version of the platform saved can hold a setting that this version no longer has. The Indexers still get their settings, and a save of the policy takes the setting out. Publishing a saved draft that still holds it asks you to open the policy and save it again. A setting that you add and that this version does not know is refused by its name. See [A policy from an earlier version](/docs/platform/infrastructure/publish-an-indexer-policy.md#a-policy-from-an-earlier-version).

## Group Indexers

Every Indexer joins the default group when it is added, whatever its technology. A group decides which policy applies to its members.

1. On **Indexer Groups**, select **Create group**.
2. Enter a **Name**, a **Description**, a **Priority** (higher wins when an Indexer is in several groups) the **Technology** and the **Default Indexer Policy**. A group for **All technologies** takes every Indexer and only policies for **All technologies**; one for Atlas takes Atlas Indexers. The technology cannot change later.
3. Open the group and use **Members** to **Add an indexer**.

## Take no new records

Use this before you change the computer of an Indexer, or before you remove the Indexer. Searches still read what it holds.

1. Open the Indexer and select **Take no new records** under **Actions**, then confirm it.
2. New records go to the other Atlas Indexers that take records. While there is none, one that keeps copies takes them. Without such an Indexer they wait where they are sent from.
3. **Take new records again** brings it back.

Two things are done on the host, with the service stopped: copying the stored data to a safe place, and bringing it back. See [Copy and restore the data](/docs/platform/reference/commands.md#copy-and-restore-the-data).

## Remove an Indexer

{% hint style="warning" %}
Records that no other Indexer keeps a copy of can be searched by nobody after the removal. To keep them searchable, let the Indexer take no new records and remove it when its records are old enough to go.
{% endhint %}

1. Select **Remove** under **Actions**, and type the Indexer name.
2. When it still holds records or copies of records, or does not answer, nothing is removed yet. The dialog says what it holds, and whether another Indexer has those records too. Tick **Remove it all the same.** and select **Remove** again, or cancel.
3. Remove the software on its computer, and erase the data when nobody needs it any more. See [Remove software from a host](/docs/platform/infrastructure/remove-software.md).

The name of the Indexer is free again at once. It can join again only with a token that you make after the removal, with the same choice under **What it does** as before. What it is then depends on the others:

- **It was the only one**: it is the same Indexer with the same records.
- **Others stand**: they went on without it. Erase its data first, and it joins as a new and empty Indexer.

When the Indexer Policy requires an uninstall token, make one under **Indexers**, **Uninstall Tokens**. While an Indexer keeps data under a legal hold, its software and its data stay on the host, also after you removed it from the list. Release the hold first. See [Place a legal hold](indexes.md#place-a-legal-hold).

## Who can do what

| Action | Permission |
| --- | --- |
| See Indexers, tokens, groups and policies | `indexers:read`, `indexer_groups:read`, `indexer_policies:read` |
| Add an Indexer; issue an uninstall token | `indexers:enroll` |
| Choose the policy of an Indexer | `indexers:configure` |
| Let an Indexer take no new records, or take them again | `indexers:drain` |
| Rename, remove | `indexers:manage` |
| Update | `updates:manage` |
| Create, edit or delete a policy | `indexer_policies:manage` |
| Publish or roll out a policy | `indexer_policies:activate` |
| Create, edit or delete a group | `indexer_groups:manage` |

See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Atlas Indexer package is published** in the sheet | This Control Plane has no package of the Atlas Indexer. | Publish it under **System**, **Software**, then open the sheet again. See [Publish installer artifacts](/docs/platform/infrastructure/publish-installers.md). |
| **Only this machine reaches this address** | You opened the Console at a loopback address, so the command points at it. | Open the Console at the Control Plane's own address and add the Indexer from there. |
| **Nothing stores the Telemetry of your Nodes.** | No Indexer keeps the System Indexes yet. | Do what the sentence says: add the Indexer it names, or a license for a technology that has Indexers. The Nodes send what is still in their buffers. |
| **Waiting for the Atlas Indexer to connect…** does not finish | The host cannot reach the Control Plane, or the command was not run. | Read the last sentence of the command on the host, and run it again before the token expires. See [Troubleshoot enrollment](/docs/platform/troubleshooting/troubleshoot-enrollment.md). |
| An Indexer has a number behind its name, such as `logs-01-2` | Another Indexer has this name already. | Nothing, or select **Rename** under **Actions**. When it takes the place of the other one, [remove](#remove-an-indexer) that one first. |
| The command says that the Indexer has joined, and the sheet still waits | The Control Plane does not reach port 8444 of the host. | Open it for every Control Plane. The sheet goes on by itself. |
| The command says that the address can be reached only from its own computer | The host has no name that others know. | Enter its name or address as the public address under **Settings of the host** and run the new command. The token still works. |
| The Indexer is online, but Nodes cannot send to it | Port 8444 is closed on its host or on the way. | Open it for your Nodes. |
| An Indexer reads **Offline** | Its service stopped, or the Control Plane cannot reach port 8444 of its host. | Select **Commands on the host** under **Actions** for its status, a restart and its log. |
| **One Index takes no new logs on this Indexer.** | The Indexer cannot run the parser of that Index. | [Update the Indexer](/docs/platform/infrastructure/update-software.md), or correct the parser. The logs that wait are stored as soon as the parser runs. |
| **This list may be out of date. Refresh it before you make changes.** | The list could not be refreshed. | Select **Retry**. |
| Nodes keep their records, and **Inputs wait** on their pages | **Disk used** of the Indexers is at 100%. | Make the disk larger, add an Indexer or keep fewer days. See [When the disk of an Indexer fills up](/docs/platform/infrastructure/manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up). |

For a code you copied from an error, see [Error codes](../reference/error-codes.md).

## Next steps

- [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md)
- [Manage Indexes](indexes.md)
- [Track cost and capacity](cost-and-capacity.md)
- [Change Atlas Settings](settings.md)
