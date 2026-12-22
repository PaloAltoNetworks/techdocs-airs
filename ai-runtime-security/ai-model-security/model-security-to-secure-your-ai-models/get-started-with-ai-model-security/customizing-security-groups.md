---
description: Learn how to create, modify, and delete model security groups in Prisma AIRS AI Model Security to configure security rules for protecting your AI models.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/customizing-security-groups
source_modified: Tue Sep 01 00:57:11 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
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

# Customizing Security Groups

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Model Security License
{% endcolumn %}
{% endcolumns %}

## Create a Model Security Group <a href="#task-nrt_5gd_nhc" id="task-nrt_5gd_nhc"></a>

You can create a model security group through the Strata Cloud Manager user interface, the Python SDK, or the CLI.

**Create using CLI**

{% code overflow="wrap" %}
```
model-security create-security-group \
    --name "Production S3 Policy" \
    --source-type S3 \
    --description "Security group for production S3 models" \
    --rule-configurations '{}'
```
{% endcode %}

**Create using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.mgmt.models.ModelSecurityGroupCreateRequestSchema import ModelSecurityGroupCreateRequestSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

group = client.create_security_group(
    data=ModelSecurityGroupCreateRequestSchema(
        name="Production S3 Policy",
        source_type="S3",
        description="Security group for production S3 models",
        rule_configurations={}
    )
)

print(f"Created security group: {group.uuid}")
```
{% endcode %}

**Create using Strata Cloud Manager**

To create a new model security group, follow these steps:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to the **AI Security** > **AI Model Security** > **Model Security Groups** and **Create a Group**.

<figure><img src="../../../.gitbook/assets/create-a-group.png" alt=""></figure>
{% endstep %}

{% step %}
Enter the **Group Name** and select the **Model Source** type from the drop-down list. Optionally, configure the security rules that appear and add a description.
{% endstep %}

{% step %}
(`Optional`) Configure the compatible security rules by enabling or blocking the rule.
{% endstep %}

{% step %}
Add a Description for the **Model Security Group**.

<figure><img src="../../../.gitbook/assets/source-type-ms-group.png" alt=""></figure>
{% endstep %}

{% step %}
**Save Changes**.
{% endstep %}
{% endstepper %}

## Modify a Model Security Group <a href="#task-v5z_gtd_nhc" id="task-v5z_gtd_nhc"></a>

You can modify a model security group through the Strata Cloud Manager user interface, the Python SDK, or the CLI.

**Modify using CLI**

{% code overflow="wrap" %}
```
model-security update-security-group \
    --uuid "12345678-1234-1234-1234-123456789012" \
    --name "Updated Name" \
    --description "Updated description"
```
{% endcode %}

**Modify using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.generated.mgmt.models.ModelSecurityGroupUpdateRequestSchema
import ModelSecurityGroupUpdateRequestSchema

group = client.update_security_group(
    uuid="12345678-1234-1234-1234-123456789012",
    data=ModelSecurityGroupUpdateRequestSchema(
        name="Updated Name",
        description="Updated description"
    )
)
```
{% endcode %}

**Modify using Strata Cloud Manager**

To modify a security group's name or description, select the pencil icon <img src="../../../.gitbook/assets/edit-icon.png" alt="" data-size="line"> adjacent to the group name. To change the existing [security group's rules](../understanding-ai-model-security-rules.md), click directly on the group name.

Each rule can be in one of the three states:

| Rule State | State Description |
| - | - |
| **Enabled and blocking** | This rule will always be evaluated and, if violated, will cause the scan to fail and the Model Security CLI to exit with an error code. |
| **Enabled and not blocking** | This rule will always be evaluated, but violations will not affect the overall scan result. The evaluation will still be recorded for future reference. |
| **Disabled** | This rule will not be evaluated when in this state. |

## Delete a Model Security Group <a href="#task-vwf_r5d_nhc" id="task-vwf_r5d_nhc"></a>

You can delete a model security group through the Strata Cloud Manager user interface, the Python SDK, or the CLI.

**Delete using CLI**

{% code overflow="wrap" %}
```
model-security delete-security-group --uuid "12345678-1234-1234-1234-123456789012"
```
{% endcode %}

**Delete using Python SDK**

{% code overflow="wrap" %}
```
client.delete_security_group(uuid="12345678-1234-1234-1234-123456789012")
```
{% endcode %}

**Delete using Strata Cloud Manager**

To delete a model security group, select the trash icon <img src="../../../.gitbook/assets/delete-icon.png" alt="" data-size="line"> next to its name, and then confirm the deletion.

<figure><img src="../../../.gitbook/assets/delete-model-security-group.png" alt=""></figure>
