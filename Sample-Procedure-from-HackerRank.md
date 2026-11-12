#  Configure an automated ticket escalation policy

Use automated escalation policies to reassign unresolved tickets before they breach Service Level Agreements (SLAs).

> **Prerequisite:** You must have the `_itil_admin_` role to create or edit escalation policies.

## Before you begin

> **Warning:** Do not set a trigger threshold below **15 minutes**. Shorter intervals can flood the notification queue and degrade system performance.

Review the default escalation tiers before configuring your rule:

|Priority Level |Escalation Delay| Escalation Target|
| :---| :---| :---|
|**P1 - Critical|30 minutes**| On-Call Lead|
|**P2 - High**|2 hours | Team Manager|
|**P3 - Moderate**|24 hours | Queue Supervisor|

## Procedure

1. Navigate to **System Policy** > **Escalations**.
2. Select **Create New**.
3. Enter a descriptive **Name** for the policy.
4. Select the **Priority Threshold** from the dropdown menu (`P1`, `P2`, or `P3`).
5. *(Optional)* Select the **Notify User** checkbox to send an email alert to the ticket creator upon escalation.
6. Select **Submit**.

> **Note:** Policy updates can take up to **5 minutes** to sync across all server nodes.
