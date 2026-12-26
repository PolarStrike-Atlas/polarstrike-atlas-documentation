---
description: "Save a Discover search, give it parameters, run it again, share it with people and groups, and go back to an earlier version."
tags: [Saved searches, Discover, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Save and run searches

A saved search keeps a Discover search so you and others can run it again: what it reads, its StrikeQL query, an optional time range, the columns and any parameters. It keeps the query, never the results, so everyone who runs it searches with their own permissions. Every save adds a version, and older versions stay readable.

| You want to | Read |
| --- | --- |
| Find a saved search | [Find a saved search](#find-a-saved-search) |
| Save a search | [Create a saved search](#create-a-saved-search) |
| Let one search serve many values | [Add parameters](#add-parameters) |
| Run it | [Run a saved search](#run-a-saved-search) |
| Let others use it | [Share a saved search](#share-a-saved-search) |
| Go back to an earlier version | [Restore an earlier version](#restore-an-earlier-version) |
| Run it on a schedule | [Schedule a saved search](schedule-a-saved-search.md) |

Open **Analytics**, then **Saved Searches**.

## Find a saved search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-searches-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-searches.webp" alt="The Saved Searches page with the search box, Create saved search, a saved search row and Table options"></picture><figcaption><p>Saved Searches</p></figcaption></figure>

1. **Search saved searches** finds a search by its name, type or query.
2. **Create saved search** starts a new one. See [Create a saved search](#create-a-saved-search).
3. Select a row to open the saved search. Everything you can do with it is there.
4. **Table options** chooses the columns and saves the layout as a view.

**Type** says where a search opens: **Discover**, **Alerts** or **Cases**. Only Discover searches run from here.

## Read a saved search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-search-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-search.webp" alt="A saved search open in its sheet with Visible to and Your access, the Query, What it reads, Parameters, Run in Discover and More actions"></picture><figcaption><p>A saved search</p></figcaption></figure>

Select a row to open the saved search.

1. **Visible to** and **Your access.** Who can see the search, and what you may do with it.
2. **Query.** The StrikeQL query it runs, and its **Scope filter** if it has one.
3. **What it reads.** The **Source**, the **Time range** and the **Time basis** it searches.
4. **Parameters.** The values a person gives when they run it. See [Add parameters](#add-parameters).
5. **Run in Discover** runs it. See [Run a saved search](#run-a-saved-search).
6. **More actions**: **Sharing**, **Schedules and runs**, **Version history**, **Edit definition** and **Delete**.

**About**, further down, names the owner and says when the search was created and last changed. A search a pack installed names the pack as its owner.

| Your access | You can |
| --- | --- |
| **Owner** | Everything: edit, share, delete, and manage every schedule of the search. |
| **Can edit** | Save new versions and manage your own schedules. |
| **Can view** | Read and run the search. |

A search a pack installed changes only with its pack. Run it or schedule it as it is.

## Create a saved search

{% tabs %}
{% tab title="From Discover" %}
1. Run the search in Discover.
2. Open **Search actions** and choose **Save as new saved search**.
3. Keep or change the **Name**, add a **Description** if useful, and select **Save search**.

The saved search keeps the source, query, time range and columns of the search. When you run a saved search and change it in Discover, the same menu offers **Update saved search** to save your change as its next version. See [Act on search results](discover-actions.md#save-the-search).
{% endtab %}
{% tab title="From Saved Searches" %}
<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-create.webp" alt="The Create saved search sheet with the name, the sources, the StrikeQL query, Create saved search and More actions"></picture><figcaption><p>Create saved search</p></figcaption></figure>

Select **Create saved search**.

1. **Name** and **Description.** How people find it.
2. **Sources.** **All authorized data**, a **Data view**, **One index**, or **Index patterns**: up to 64 names or patterns, such as `security-*`.
3. **StrikeQL query.** Leave it empty to match every record. **Scope filter**, below it, adds an optional second filter.
4. **Create saved search** saves it.
5. **More actions**, then **Check definition**, checks the query and its parameters without saving or running it.

Further down, **Save a time range** keeps a **From** and **To** with the search; without it, Discover uses its usual recent window. **Columns** sets the fields Discover shows, in order, and **Parameters** declares the values the query asks for. See [Add parameters](#add-parameters).
{% endtab %}
{% endtabs %}

A new saved search is private to you. Share it when it is ready.

## Add parameters

A parameter lets one saved search serve many values, such as one host at a time. Write `$name` in the query, outside quotes, then declare it under **Parameters**. A value is always inserted as a value, never as query text, so it cannot change the search.

{% code title="Windows Data View | failed sign-ins on the host the $host parameter names" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code IN ("4625", "4771") AND device.hostname:$host
```
{% endcode %}

| Field | What to enter |
| --- | --- |
| **Name** | Lowercase letters, digits and underscores, starting with a letter. |
| **Type** | **Text**, **Wildcard pattern**, **Whole number**, **Decimal number**, **True or false** or **IP address**. Choose **Wildcard pattern** only when `*` and `?` should match. |
| **Description** | What the value means, for the person who runs the search. |
| **Required at run time** | Off makes it optional. An optional parameter needs a default value. |
| **Use a default value**, **Default value** | The value used when the field is left empty. |

Every `$name` in the query must be declared, and every declared parameter must be used.

## Run a saved search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-run.webp" alt="The Run sheet of a saved search with its version, the host parameter and Run in Discover"></picture><figcaption><p>Run a saved search</p></figcaption></figure>

Open the saved search and select **Run in Discover**. A sheet named after the search opens.

1. **Version.** The version that runs.
2. **A parameter**, such as **host**. Enter a value for each one; an empty one uses its default.
3. **Run in Discover** checks the version and your values, then opens Discover with the search.

To run an earlier version, open it from **Version history**. See [Restore an earlier version](#restore-an-earlier-version).

## Edit a saved search

Open the saved search, then select **More actions** and **Edit definition**. The same form as **Create saved search** opens, with **Reviewed version**: the version you started from. Add a **Change note** and select **Save new version**. If someone saved a newer version in the meantime, reopen the search and make your change again.

## Share a saved search

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-sharing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-sharing.webp" alt="The Saved-search sharing sheet with Visibility, the recipient type, two group grants with their access and Save sharing"></picture><figcaption><p>Saved-search sharing</p></figcaption></figure>

Open the saved search, then select **More actions** and **Sharing**.

1. **Visibility.** **Private** for you alone, **Selected users and groups**, or **Tenant** for everyone in the tenant.
2. **Recipient type** and **Add recipient.** Choose **User** or **Group**, then pick one. Only active users and groups of this tenant are offered. A new grant starts with **View**.
3. **Access.** Each recipient gets **View** or **Edit definition**. Select a recipient's row and **Remove grant** to take it away.
4. **Save sharing** applies the change.

Sharing shares the query only. Everyone still searches with their own permissions, and your scheduled results and query history stay yours. Only the owner can change sharing.

## Restore an earlier version

<figure><picture><source srcset="../.gitbook/assets/atlas-analytics-saved-versions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-analytics-saved-versions.webp" alt="Version 2 of a saved search open over its version history, with the Saved definition, Run version and More actions"></picture><figcaption><p>An earlier version</p></figcaption></figure>

Open the saved search, then select **More actions** and **Version history**. Every save is listed with its **Version**, **Name**, when it was **Saved** and its **Change** note. Select a version to open it.

1. **Saved definition.** Its name, description, change note, query and what it reads, as saved.
2. **Run version** runs that version. See [Run a saved search](#run-a-saved-search).
3. **More actions**: **Link version to hunt** adds the version to a hunt, and **Restore as new version** brings it back.

**Restore as new version** shows the **Restored name**. Enter a **Reason**, then select **Restore as new version**. The restore adds a new version after the current one. Older versions stay as they are, and hunts keep the version they link to.

## Delete saved searches

Open the saved search, then select **More actions** and **Delete**. To delete several at once, tick their rows and select **Delete selected**. Only the owner can delete a saved search, and a search a pack installed cannot be deleted. A saved search whose schedules have run must stay: pause its schedules instead.

## Who can do what

| To | You need |
| --- | --- |
| Open **Saved Searches** and read saved searches | `logs:read` |
| Run a saved search in Discover | `logs:read` and `discover:read` |
| Create, edit, restore and delete | `logs:saved_searches:manage` |
| Change **Sharing** | `logs:saved_searches:share` |
| Add or change schedules | `logs:saved_searches:schedule` |
| **Link version to hunt** | `hunts:read` and `hunts:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Create saved search** is unavailable: **You have read-only access to saved searches.** | Your role cannot create saved searches. | Ask for `logs:saved_searches:manage`. |
| **Edit definition** is unavailable and reads **Managed by** a pack | A pack installed the search. | Run it as it is, or save your own copy from Discover. |
| **Requires saved-search edit access.** | The owner shared it with you for viewing. | Ask the owner for edit access. |
| **Only the owner can delete this saved search.** | You are not the owner. | Ask the owner. |
| **Saved search changed** | Someone saved a newer version while you edited. | Reopen the search and make your change again. |
| Delete is refused | Schedules of the search have run. | Pause its schedules instead. |
| **Reopen saved searches** | Your account, tenant or permissions changed while the page was open. | Reopen the page. |

## Next steps

- [Schedule a saved search](schedule-a-saved-search.md)
- [Search events in Discover](discover.md)
- [Review your query history](query-history.md)
- [Run a hunt](../security/hunts.md)
