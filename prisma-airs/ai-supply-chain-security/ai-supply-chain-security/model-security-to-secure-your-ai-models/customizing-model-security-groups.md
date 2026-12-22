---
description: Learn how to create, modify, and delete model security groups using the Python SDK or the CLI to configure security rules for protecting your AI models.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/customizing-model-security-groups
source_modified: Nov 19, 2026
pan_tags:
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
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

# Customizing Model Security Groups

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

**Model Security Groups have become part of Supply Chain Security Groups**

{% hint style="warning" icon="circle-exclamation" %}
Model security groups are now part of Supply Chain Security Groups. One Supply Chain Security Group can hold several model security groups, one for each model source type. Model security group APIs are maintained for backward compatibility, but may have new side effects. Going forward, configure your model security groups using Strata Cloud Manager or the Supply Chain Security API for Supply Chain Security Groups. For more information, see [Customizing Supply Chain Security Groups](../get-started-with-ai-model-security/customizing-security-groups.md).
{% endhint %}

## Create a Model Security Group <a href="#task-nrt_5gd_nhc" id="task-nrt_5gd_nhc"></a>

You can create a model security group through the Python SDK or the CLI. Creating a model security group programmatically will create a parent Supply Chain Security Group as well.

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

## Modify a Model Security Group <a href="#task-v5z_gtd_nhc" id="task-v5z_gtd_nhc"></a>

You can modify a model security group through the Python SDK or the CLI.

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

## Delete a Model Security Group <a href="#task-vwf_r5d_nhc" id="task-vwf_r5d_nhc"></a>

You can delete a model security group through the Python SDK or the CLI.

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
