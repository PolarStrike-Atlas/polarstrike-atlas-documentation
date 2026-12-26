---
description: "Build a SOAR playbook of ordered response steps that runs by hand, on an alert or on a gateway threat match, enable automatic playbooks to run with your access, and follow every run step by step."
tags: [SOAR, Response, Automation, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Run SOAR playbooks

A SOAR playbook is an ordered list of response steps that Atlas carries out for you, such as telling the on-call analyst, calling a ticketing system or adding an indicator to Forecast. A playbook starts when someone runs it, when an alert arrives, or when a Frontier gateway blocks a known indicator. Every run is an execution that records what each step did.

| You want to | Read |
| --- | --- |
| See the playbooks of your tenant | [Find a playbook](#find-a-playbook) |
| Build a new playbook | [Create a playbook](#create-a-playbook) |
| Let a playbook start on its own | [Enable an automatic playbook](#enable-an-automatic-playbook) |
| Run a playbook now | [Run a playbook by hand](#run-a-playbook-by-hand) |
| See what a run did | [Follow an execution](#follow-an-execution) |
| See which alerts and threat matches started playbooks | [Review automatic runs](#review-automatic-runs) |

Open **Intelligence & Response**, then **SOAR**.

## Find a playbook

<figure><picture><source srcset="../.gitbook/assets/atlas-security-soar-playbooks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-soar-playbooks.webp" alt="The Playbooks tab of SOAR with the Status and Trigger filters, Create playbook, and four response playbooks with their purpose, trigger, number of steps and status"></picture><figcaption><p>Response playbooks</p></figcaption></figure>

1. **Playbooks** lists every playbook of the tenant. **Executions** lists every run, newest first, and finds the runs of a playbook by its name: see [Follow an execution](#follow-an-execution). **Automatic runs** lists the alerts and threat matches that started playbooks: see [Review automatic runs](#review-automatic-runs).
2. **Status** shows only **Enabled** or **Disabled** playbooks.
3. **Trigger** shows only playbooks that start by hand (**Manual**), on an alert (**Alert**) or on a gateway threat match (**Threat match**).
4. **Create playbook** builds a new playbook. See [Create a playbook](#create-a-playbook).
5. **Trigger.** How the playbook starts.

**Search playbooks** finds a playbook by its name, purpose or trigger. Select a playbook to open it. To delete several playbooks, select their check boxes and choose **Delete** in the bar above the table, then confirm. A playbook that still has runs in its history cannot be deleted: disable it so that it starts no more. Finished runs leave the history after the days in **Settings**, **Integrations and handoffs** (365 at first), and the playbook can be deleted then. A run that belongs to a case stays with the case.

## Create a playbook

<figure><picture><source srcset="../.gitbook/assets/atlas-security-soar-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-soar-create.webp" alt="The Create response playbook sheet with the name, purpose and trigger, and a response sequence of two steps with their actions and the buttons to reorder, duplicate and remove them"></picture><figcaption><p>Create a playbook</p></figcaption></figure>

Select **Create playbook**, then:

1. **Name.** What the playbook does, up to 160 characters.
2. **Purpose.** Optional, up to 600 characters: when to use it and what it contains.
3. **Trigger.** **Manual**, **On alert** or **On threat match**. An automatic playbook starts disabled, and enabling it approves it to run with your access. See [Enable an automatic playbook](#enable-an-automatic-playbook).
4. **Add step** adds a step at the end. A playbook has 1 to 20 steps, and they run in order.
5. **Action.** What the step does. Each action has its own fields, listed below.
6. The arrow buttons move a step up or down. The buttons beside them duplicate or remove the step.
7. **Create playbook** saves the playbook.

| Action | Fields | What it does |
| --- | --- | --- |
| **Notify** | **Notification title**, **Severity**, **Message** | Raises a notification in the tenant with the title, the message and the alert that started the run. |
| **Webhook** | **Endpoint URL**, **Method** (**POST**, **PUT** or **PATCH**) | Calls an outside receiver, such as a ticketing system. The address must start with `http` or `https` and be allowed by the Control Plane's outbound rules. |
| **Add indicator** | **Indicator type** (**IP address**, **Domain**, **URL**, **File hash** or **Email**), **Indicator value**, **Severity** | Adds the indicator to Forecast, tagged `soar`, with this run recorded as where it came from. |
| **Execution note** | **Execution note** | Writes the note into the run's record. |

{% hint style="info" %}
**Add indicator** writes to Forecast. When the Forecast License's indicator limit is reached, the step records that the indicator was left out and the run goes on. See [Working with other technologies](../working-with-other-products.md).
{% endhint %}

## Enable an automatic playbook

<figure><picture><source srcset="../.gitbook/assets/atlas-security-soar-playbook-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-soar-playbook.webp" alt="An automatic playbook open in its sheet with its trigger, status, revision and who approved its access, its response sequence and the Run button"></picture><figcaption><p>A playbook</p></figcaption></figure>

An automatic playbook runs with the access of the person who enabled it, the way Detection Rules and reports do. It needs no service account. Select the playbook to open it:

1. **Playbook.** Its name, trigger, status, revision and when it was created. For an automatic playbook, **Runs with** shows who approved its access and when.
2. **Response sequence.** The steps in order, with their settings.
3. **More actions** offers **Enable**, **Disable** and **Delete**.
4. **Run** runs the playbook now. See [Run a playbook by hand](#run-a-playbook-by-hand).

To let the playbook start on its own, open **More actions** and select **Enable**. Enabling approves this version of the playbook to run with your permission to run playbooks, so you need that permission without conditions. The approval carries your name, but it is not your sign-in: the playbook keeps running if your account is disabled later.

The approval covers this version. Editing the steps needs the playbook disabled, and enabling it again approves the new version. Runs also stop when an administrator deletes a role the approval uses, or changes that role so it could allow more than before. Then disable the playbook and enable it again to approve it with your access. A run started by an alert also needs the Detection Rule's approval to include running playbooks.

## Run a playbook by hand

Open the playbook and select **Run**. The run starts at once and a message confirms that it was accepted. Follow it on **Executions**. A playbook must be enabled to run.

If the browser loses the answer while you run a playbook, the sheet shows **Run request** with the revision you ran. Select **Retry the same operation** to find the run without starting a second one, or **Abandon unconfirmed request** to make sure it never starts.

## Follow an execution

<figure><picture><source srcset="../.gitbook/assets/atlas-security-soar-execution-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-soar-execution.webp" alt="An execution open in its sheet with its status, trigger and times, and its step journal: a webhook step whose result is uncertain and a notify step that was skipped"></picture><figcaption><p>Follow an execution</p></figcaption></figure>

On **Executions**, select a run:

1. **Execution.** Its status, what started it, and when it started and finished.
2. **Step outcomes.** Every step of the run, in order. Each step is recorded before Atlas carries it out.
3. **State.** What happened to the step, for example **Succeeded**, **Failed**, **Uncertain** or **Skipped**.
4. **Dispatch.** **Dispatch boundary crossed** when Atlas sent the step to its receiver, **Not dispatched** when it never left Atlas.
5. **Error.** Why the step did not succeed.

Select a step to see its receipt, its history of state changes and, when it needs a decision, **Review step recovery**. The journal reloads every 10 seconds while the sheet is open.

| Execution status | Meaning |
| --- | --- |
| **Queued** or **Running** | The run waits for, or carries out, its steps. |
| **Success** | Every step succeeded. |
| **Partial** | Some steps succeeded, others did not. |
| **Failed** | No step succeeded, and at least one failed or was blocked. |
| **Uncertain** | A step was sent, but its result is unknown, for example a webhook that did not answer. |
| **Reconciled** | Every step succeeded, at least one by a recorded decision. |
| **Interrupted** | The run stopped before its steps completed. |

### Resolve an uncertain step

Atlas never repeats a step that was sent without a saved result, because the receiver may already have acted on it. Someone checks the receiver and records what happened:

1. Open the run, select the step, then **Review step recovery**.
2. Choose the **Decision**, for example **Record completion with evidence**, **Retry this unsent step and continue** or **Close without confirming completion**. Only the decisions that fit the step are offered.
3. Enter the **Reason** and the **Evidence reference**, for example a case ID or the receiver's reference.
4. Select **Record decision**.

Recording a completion does not start the later steps by itself. Choose **Resume later steps after recorded completion** to continue the run.

## Review automatic runs

<figure><picture><source srcset="../.gitbook/assets/atlas-security-soar-admissions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/atlas-security-soar-admissions.webp" alt="The Automatic runs tab of SOAR listing the alerts and gateway threat matches that started playbooks, with the playbooks they started and their state"></picture><figcaption><p>Automatic runs</p></figcaption></figure>

Each row is one alert or threat match that Atlas accepted for the automatic playbooks, newest first.

1. **Source.** **Local alert** for an alert from a Detection Rule, **Threat match** for a gateway match.
2. **Playbooks.** Every playbook it started, with the revision that ran.
3. **State.** **Queued** when the playbook run was created, **Blocked** when it could not start.
4. **Problem.** Why a playbook was blocked, or **None**.

Select a row to see each playbook it started with its step journal.

A Node with the Frontier `gateway` role matches traffic against the indicators Forecast publishes. Each match reaches Atlas once, even when the gateway retries, and starts every enabled **On threat match** playbook. The match carries the indicator, its type, severity and confidence, whether the gateway blocked the request, the client address and the request path, never the request content, headers or credentials. See [Working with other technologies](../working-with-other-products.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| See playbooks, executions, their steps and automatic runs | `soar:read` |
| Create, enable, disable or delete a playbook | `soar:manage` |
| Enable an automatic playbook | `soar:manage` and `soar:run`, held without conditions |
| Run a playbook | `soar:run` |
| Record a decision for a step | `soar:read` and `soar:reconcile_steps` |

**SOAR** is listed only when the tenant has SOAR switched on in **Feature switches**. It is on by default. See [Change Atlas Settings](../data-management/settings.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enter a playbook name**, **Add at least one response step** | The playbook has no name or no step. | Fill in **Name**, or select **Add step**. |
| **Enter a notification title**, **Enter a message**, **Enter an indicator value** | A step misses a required field. | Fill in the field named. |
| **Enter a valid HTTP or HTTPS URL** | The **Endpoint URL** is not a web address. | Enter an address that starts with `http` or `https`. |
| **Run** is unavailable and says **Enable this playbook before running it.** | The playbook is disabled. | Open **More actions** and select **Enable**. |
| **Enabling an automatic playbook approves it to run with your access, and your access does not include running playbooks.** | You may manage playbooks but not run them. | Ask an administrator for `soar:run`, or have someone who holds it enable the playbook. |
| **Your permission to run playbooks holds only under conditions, which an automatic run cannot meet.** | The role that lets you run playbooks has conditions, such as a time or address. | Ask an administrator for `soar:run` without conditions, or have someone who holds it enable the playbook. |
| A step shows **Uncertain** | The step was sent but its result was not saved. | Check the receiver, then record a decision. See [Resolve an uncertain step](#resolve-an-uncertain-step). |
| An automatic run shows **Blocked** | The playbook could not start, for example because its approved access changed. | Read **Problem**. When it says the approved access is missing or has changed, disable the playbook and enable it again. Run it by hand if needed. |

## Next steps

- [Investigate and close an alert](../security/alerts.md)
- [Manage cases](../security/cases.md)
- [Ask Forecast about a value](intelligence-requests.md)
- [Working with other technologies](../working-with-other-products.md)
