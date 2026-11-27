---
description: "Build a SOAR playbook that runs ordered response steps manually, on an alert, or on a gateway threat match, and follow each execution step by step."
tags: [SOAR, Response, Automation, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run SOAR playbooks

A SOAR playbook is an ordered list of response steps that Atlas executes. A playbook starts in one of three ways: an operator runs it, an alert triggers it, or a threat match from a Frontier gateway triggers it. Every run is an execution with a journal of what each step did.

Open **SOAR** under **Intelligence & Response** (`/atlas/soar`). The page lists **Playbooks**, **Executions** and **Trigger admissions**.

## Before you begin

- `soar:read` to view playbooks, executions and journals; `soar:manage` to create, edit, enable, disable or delete playbooks; `soar:run` to run one. See [Permissions](../reference/permissions.md).
- For playbooks triggered **On alert** or **On threat match**: a service account to execute as, and permission to read service accounts. See the [platform identity documentation](/docs/platform/README.md).
- For **On alert**: Detection Rules that produce alerts. See [Detection Rules](../security/detection-rules.md).
- For **On threat match**: a Node running the Frontier `gateway` role with published indicators. See [Working with other products](../working-with-other-products.md).
- The **SOAR** feature switched on in [Atlas Settings](../data-management/settings.md). It is on by default.

## Create a playbook

1. Select **Create playbook**.
2. Under **Playbook identity**, enter the **Name** (for example `Contain malicious endpoint`) and the **Purpose**.
3. Choose the **Trigger**: **Manual**, **On alert** or **On threat match**.
4. Under **Response sequence**, select **Add step** for each action. Steps run in order. Use **Move up**, **Move down**, **Duplicate** and **Remove** to arrange them.
5. Save. The playbook needs at least one step.

### Step actions

| Action | Configuration | Effect |
| --- | --- | --- |
| **Notify** | **Notification title**, **Severity**, **Message** | Raises a realm notification with the title, message and the triggering alert. The raw trigger payload is not copied. |
| **Webhook** | **Endpoint URL**, **Method** (`POST`, `PUT`, `PATCH`) | Sends the step to an external receiver. The URL must use `http` or `https` and pass the Control Plane's outbound network guard. |
| **Add indicator** | **Indicator type** (**IP address**, **Domain**, **URL**, **File hash**, **Email**), **Indicator value** | Adds the indicator to Forecast, tagged `soar`, with this execution recorded as its provenance. |
| **Execution note** | A note | Records the note in the execution journal. |

{% hint style="info" %}
**Add indicator** writes to Forecast, the threat intelligence product. When the Forecast license's indicator limit is reached, the step records `indicator left out` and the execution continues. See [Working with other products](../working-with-other-products.md).
{% endhint %}

### Set the execution account

An automatic playbook (**On alert** or **On threat match**) runs as a service account. Open the playbook and choose the **Service account** under **Execution account**. To change it, disable the playbook first. An automatic playbook without an execution account is refused with `automatic playbook has no execution service account`.

## Run a playbook manually

1. Select **Run** on the playbook.
2. Confirm. The run appears under **Executions**.

## Threat matches from a Frontier gateway

A Node running the Frontier `gateway` role receives the indicators Forecast publishes on its Node Policy bundle and matches each request's client IP and content against them inline. Each match is published to Atlas with a stable event identity, so a retried publication is admitted once. It carries its `indicator_type`, `indicator`, `severity`, `confidence`, whether the gateway `enforced` a block, the `client_ip` and the request path. Prompt, response, headers and credentials are not included. Atlas admits the match durably and starts every enabled **On threat match** playbook.

**Trigger admissions** lists each automatic trigger Atlas admitted. Select **Open journal** to see the admissions of one playbook.

## Follow an execution

Select an execution to see the **Playbook**, **Revision**, **Execution service account**, **Started**, **Finished** and the **Step outcomes**. The **Step journal** shows each recorded receipt, and **Transition history** shows every state change of a step.

| Execution status | Meaning |
| --- | --- |
| running | A step is pending or dispatching. |
| success | Every step succeeded. |
| partial | Some steps succeeded, others did not. |
| failed | No step succeeded and at least one failed or was blocked. |
| uncertain | A step was dispatched but its result is unknown, for example a webhook that timed out. |
| reconciled | Every step succeeded, at least one by an operator's recorded decision. |
| interrupted | The execution stopped before its steps completed. |

### Resolve an uncertain step

A step that was dispatched without a saved result becomes uncertain and is never repeated automatically, because the receiver may already have acted.

1. Open the execution and select **Review step recovery** on the step.
2. Choose the **Decision** and enter the **Reason** with a **Case ID or receiver receipt reference**.
3. Select **Record decision**.

Recording completion does not resume later steps. Resolving a step decision needs `soar:reconcile_steps`.

## Permissions

| Action | Permission |
| --- | --- |
| View playbooks, executions, journals, admissions | `soar:read` |
| Create, edit, enable, disable, delete; set the execution account | `soar:manage` |
| Run a playbook | `soar:run` |
| Record a decision for an uncertain step | `soar:reconcile_steps` |
| Admit a gateway threat match (machine identity) | `internal:soar:trigger` |

## Troubleshooting

| Message | Cause | What to do |
| --- | --- | --- |
| `playbook must contain at least one step` | The playbook has no steps. | Select **Add step**. |
| `invalid action or configuration at step N` | A step has an unknown action or missing configuration. | Correct the step. |
| `step N requires a non-empty execution note` | An **Execution note** step is empty. | Enter the note. |
| `webhook URL is invalid at step N` | The URL is not `http`/`https` or the network guard refused the host. | Use a reachable external receiver URL. |
| `automatic playbook has no execution service account` | An automatic playbook has no account. | Set the **Service account**. |
| `playbook is disabled or its revision changed` | The playbook changed or was disabled after the trigger. | Enable it, then run it again. |
| `ATLAS_FEATURE_DISABLED` | SOAR is switched off. | Switch it on in **Feature switches**. |

## Next steps

- [Alerts](../security/alerts.md)
- [Cases](../security/cases.md)
- [Received intelligence](received-intelligence.md)
- [Working with other products](../working-with-other-products.md)
