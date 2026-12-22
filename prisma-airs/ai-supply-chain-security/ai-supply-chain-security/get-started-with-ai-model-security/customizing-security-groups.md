---
description: Learn how to create, modify, and delete Supply Chain Security Groups in Prisma AIRS AI Supply Chain Security to configure security rules for your models and skills.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/get-started-with-ai-model-security/customizing-security-groups
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
  anchors:
    visible: true
---

# Customizing Supply Chain Security Groups

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

{% hint style="info" icon="file-pen" %}
For programmatic creation, modification, and deletion of Supply Chain Security Groups, see the [API documentation](https://pan.dev/prisma-airs-model-security/api/aisecuritymodel/aisecuritymodel/).
{% endhint %}

## Create a Supply Chain Security Group <a href="#task-ssg_crt_nhc" id="task-ssg_crt_nhc"></a>

To create a Supply Chain Security Group in Strata Cloud Manager, follow these steps:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to the **AI Security** > **AI Supply Chain Security** > **Configuration** > **Security Groups** page.
{% endstep %}

{% step %}
Select **Create New** > **Security Groups**.

<figure><img src="../../../.gitbook/assets/create-new-security-groups.png" alt=""></figure>
{% endstep %}

{% step %}
Enter a **Name** and a **Description** for the Supply Chain Security Group.
{% endstep %}

{% step %}
Select any number of model sources, and then set each [rule](../model-security-to-secure-your-ai-models/understanding-ai-model-security-rules.md) to **Disabled**, **Allowing**, or **Blocking**.

<figure><img src="../../../.gitbook/assets/model-sources.png" alt=""></figure>
{% endstep %}

{% step %}
Set the skill security rules to **Disabled**, **Allowing**, or **Blocking**.
{% endstep %}

{% step %}
Select **Create Group**.

<figure><img src="../../../.gitbook/assets/create-new-security-group.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Modify a Supply Chain Security Group <a href="#task-ssg_mod_nhc" id="task-ssg_mod_nhc"></a>

To modify a Supply Chain Security Group, select the pencil icon <img src="../../../.gitbook/assets/edit-icon.png" alt="" data-size="line"> adjacent to the group name, or the pencil icon when viewing the security group's flyout. You can edit the name, description, and rule configurations for any source type and artifact type from this edit mode. Select **Save Changes** to apply the changes when you're done editing.

<figure><img src="../../../.gitbook/assets/customizing-supply-chain-security-groups.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
If you uncheck a source type for a supply chain security group, all the configurations for that source type, such as custom rule associations and rule states, will be lost and need to be reconfigured if you add that source type back.
{% endhint %}

Each rule can be in one of the three states:

| Rule State | State Description |
| - | - |
| **Enabled and blocking** | This rule will always be evaluated and, if violated, will cause the scan to fail and the Model Security CLI to exit with an error code. |
| **Enabled and not blocking** | This rule will always be evaluated, but violations will not affect the overall scan result. The evaluation will still be recorded for future reference. |
| **Disabled** | This rule will not be evaluated when in this state. |

## Delete a Supply Chain Security Group <a href="#task-ssg_del_nhc" id="task-ssg_del_nhc"></a>

To delete a Supply Chain Security Group, select the trash icon <img src="../../../.gitbook/assets/delete-icon-553ac04b.png" alt="" data-size="line"> next to its name, and then confirm the deletion.

<figure><img src="../../../.gitbook/assets/delete-model-security-group.png" alt=""></figure>
