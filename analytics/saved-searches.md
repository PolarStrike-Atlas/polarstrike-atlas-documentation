---
description: "Create a saved search with typed parameters, run it in Discover, share it with users and groups, and restore an earlier version."
tags: [Saved searches, Discover, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Save and run searches

A saved search is a named, versioned Discover definition: its sources, StrikeQL query, an optional scope filter, an optional time range, the columns and typed parameters. Every save creates a new immutable version. A saved search stores the query, not results: each person who runs it searches with their own data permissions.

Saved searches are a platform object that Atlas lists under **Analytics** > **Saved Searches**. Hunts link to a specific version, and schedules run a saved search on a recurrence. See [Schedule a saved search](schedule-a-saved-search.md).

## Before you begin

- Your role grants `discover:read` to open the page and run searches, and `logs:read` to read saved searches. See [Permissions reference](../reference/permissions.md).
- To create or edit, your role grants `logs:saved_searches:manage`. To change sharing, `logs:saved_searches:share`. See [Assign a role](/docs/platform/identity/assign-a-role.md).
- The Data View or Index you search exists. See [Manage Data Views](../data-management/data-views.md).

## Create a saved search

{% tabs %}
{% tab title="From Discover" %}
1. Run the search in Discover.
2. In the search actions menu, choose **Save as new saved search**.
3. Enter the **Name** and an optional **Description**, then select **Save search**.

The saved search keeps the Data View, query, time range and columns of the search. When you run a saved search in Discover, the same menu offers **Update saved search** to save your changes as its next version. See [Act on search results](discover-actions.md).
{% endtab %}
{% tab title="From Saved Searches" %}
1. Open **Analytics**, then **Saved Searches**.
2. Select **Create saved search**.
3. Enter the **Name** (up to 160 characters) and an optional **Description**.
4. In **Sources**, choose **All authorized data**, **Data view**, **One index** or **Index patterns** (up to 64 names or patterns).
5. Enter the **StrikeQL query**. Leave it empty for no query filter. Add an optional **Scope filter**.
6. Optional: select **Save a time range** and set **From** and **To**. Without it, Discover uses its default recent window.
7. Choose the **Columns** in the order Discover shows them.
8. Declare **Parameters** if the query uses them (see below).
9. Select **Check definition** to validate without running a search, then **Create saved search**.
{% endtab %}
{% endtabs %}

A new saved search is private. Widen access with sharing after you save it.

### Add typed parameters

A parameter makes one saved search serve many values. Write `$name` outside quotes in the query, then declare it under **Parameters**. Each value is inserted as a typed literal, never as query text.

{% code title="Failed logons on one host, with the parameter host" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771) AND device.hostname:$host
```
{% endcode %}

For each parameter, set:

| Field | Rule |
| --- | --- |
| **Name** | Lowercase letters, digits and underscores, starting with a letter. |
| **Type** | **Text**, **Wildcard pattern**, **Whole number**, **Decimal number**, **True or false** or **IP address**. Use **Wildcard pattern** only when matching `*` or `?` is intended. |
| **Description** | What the value means. |
| **Required at run time** | An optional parameter needs a default value: omitting it must not remove part of the query. |
| **Use a default value**, **Default value** | The value used when the field is left blank at run time. |

Every `$name` must be declared and every declaration must be used.

## Run a saved search

1. In the list, select **Run in Discover** on the row, or open the saved search and select **Run in Discover**.
2. In **Run** with the search name, choose the **Version** and fill the parameters. Blank parameters use their saved defaults.
3. Select **Run in Discover**.

The Control Plane validates the selected version before Discover opens. Only searches of type `discover` run in Discover; another type shows **This query belongs to another search surface.**

<figure><picture><source srcset="../.gitbook/assets/atlas-saved-searches-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-saved-searches.png" alt="The Saved Searches list showing the Windows pack’s Account creation and deletion search and its row actions"></picture><figcaption><p>Saved searches with their row actions.</p></figcaption></figure>

## Read a saved search

Select a row to open its details. **Definition** shows the **Type**, **Version**, **Visibility**, **Your access**, **Description**, **Parameters** and **StrikeQL query**.

| Your access | What you can do |
| --- | --- |
| `owner` | Everything: edit, share, delete, and manage every schedule of the search. |
| `edit` | Save new versions and manage your own schedules. |
| `view` | Read and run the search. |

## Edit a saved search

1. Select **Edit definition** on a Discover saved search, or **Rename** on another type.
2. Change the definition. **Reviewed version** shows the version you started from.
3. Enter a **Change note** and select **Save new version**.

If someone saved after you opened the sheet, the save is refused and you reload. **Rename** changes the display name only, not the query.

## Share a saved search

1. Select **Sharing**.
2. Choose the **Visibility**: **Private**, **Selected users and groups** or **Realm**.
3. Under **Add recipient**, choose **User** or **Group** and pick one. Only active users with access to the realm, and groups in the realm, are listed. New grants start with **View** access.
4. Set each grant to **View** or **Edit definition**, or select **Remove grant**.
5. Select **Save sharing**.

Sharing shares the query definition only. Every user still searches with their own source permissions, and your scheduled results and query history stay private. Only the owner changes sharing.

## Restore an earlier version

1. Select **Version history**. Each save is immutable.
2. Open a version to see its **Saved definition**: **Name**, **Description**, **Changed** and **Change note**.
3. Select **Run version** to run it, **Link version to hunt** to attach it to a hunt, or **Restore as new version**.
4. To restore, enter the **Restored name** and a **Reason** in **Restore version** with the version number, then select **Restore as new version**.

A restore appends a new version after the current one. Existing versions stay unchanged, and hunt links keep their original version.

## Delete saved searches

Select **Delete** on a row, or select several rows and **Delete selected**. Only the owner can delete a saved search. A saved search with scheduled run history cannot be deleted: pause its schedules instead.

## Permissions

| Action | Permission |
| --- | --- |
| Open **Saved Searches** | `discover:read` |
| Read saved searches and their versions, run them | `logs:read`, and `discover:read` to run in Discover |
| Create, edit, rename, restore, delete | `logs:saved_searches:manage` |
| Change **Sharing** | `logs:saved_searches:share` |
| Add, change or pause schedules | `logs:saved_searches:schedule` |
| **Link version to hunt** | `hunts:read` and `hunts:manage` |

## Troubleshooting

| Message or code | Cause | Fix |
| --- | --- | --- |
| **You have read-only access to saved searches.** | Your role lacks `logs:saved_searches:manage`. | Ask an administrator for the permission. |
| `SAVED_SEARCH_EDIT_DENIED` | You can read the search but hold no owner or edit grant. | Ask the owner for **Edit definition**. |
| `SAVED_SEARCH_OWNER_REQUIRED` | Only the owner may change sharing or delete the search. | Ask the owner. |
| `SAVED_SEARCH_PARAMETERS_INVALID` | A stored parameter value no longer matches the declared type. | Edit the value or the declaration and save a new version. |
| `CONFLICT` with **this saved search is now at version** | Another save happened after you loaded the search. | Reload it and review the change before saving. |
| `CONFLICT` with **this saved search has execution history** | Schedules of the search have run. | Pause its schedules instead of deleting the search. |
| `VALIDATION_001` with **a saved search's type cannot change** | You tried to change the type. | Save a new search instead. |
| `VALIDATION_001` with **change note must be at most 2,000 bytes** | The change note is too long. | Shorten it. |
| **Reopen saved searches** | The Control Plane, account, realm or permissions changed while the page was open. | Reopen the page. |

## Next steps

- [Schedule a saved search](schedule-a-saved-search.md)
- [Search events in Discover](discover.md)
- [Review your query history](query-history.md)
- [Run a hunt](../security/hunts.md)
