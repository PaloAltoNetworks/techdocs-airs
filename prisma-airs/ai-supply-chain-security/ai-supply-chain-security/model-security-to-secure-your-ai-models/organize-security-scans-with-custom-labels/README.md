---
description: Custom Labels enables you to attach arbitrary key-value string labels to model scan results through SDK/APIs and web interface.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/organize-security-scans-with-custom-labels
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

# Organize Security Scans with Custom Labels

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

Model Scan Labels provide a foundational organizational capability that empowers security teams to categorize, manage, and efficiently navigate their scan results through a flexible custom labeling system. This feature enables you to attach arbitrary key-value string labels to model scan results through SDK/APIs and web interface, creating powerful filtering and organizational capabilities that align with their specific operational needs.

Whether organizing by deployment environment, team ownership, compliance requirements, or custom workflows, labels offer the metadata structure necessary to manage scan results at scale. The system supports full CRUD (Create, Read, Update, Delete) operations for label management and provides advanced filtering capabilities in the web interface, allowing security teams to structure their scan data according to their organizational model. Our expanded API suite includes new endpoints and enhanced existing functionality to support comprehensive label management across all scan operations.

All label APIs follow these validation rules:

| Property | Specification/Validation Rule |
| - | - |
| Label Keys | 1-128 characters, alphanumeric with \_ and - allowed |
| Label Values | 1-256 characters, alphanumeric with \_ and - allowed |

A maximum of 50 labels can be applied for one scan.

{% hint style="warning" icon="circle-exclamation" %}
Labels should contain organizational metadata only (such as, environment, team, and region). Do not include sensitive data such as PII, credentials, or confidential business information.
{% endhint %}

{% tabs %}
{% tab title="Include Label while Scan Creation" %}
Include labels during scan creation by providing the `labels` parameter.

## `CreateScan` API with Labels

Include labels during scan creation by providing the `labels` parameter:

**Using CLI**

{% code overflow="wrap" %}
```
model-security scan \
    --security-group-uuid "your-security-group-uuid" \
    --model-uri "https://huggingface.co/microsoft/DialoGPT-medium" \
    -l env=production \
    -l team=ml-platform \
    -l region=us-west \
    -l compliance=soc2
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

# Scan with labels attached
result = client.scan(
    security_group_uuid=UUID("your-security-group-uuid"),
    model_uri="https://huggingface.co/microsoft/DialoGPT-medium",
    labels={
        "env": "production",
        "team": "ml-platform",
        "region": "us-west",
        "compliance": "soc2"
    }
)

print(f"Scan {result.uuid} created with labels")
print(f"Labels: {result.labels}")
```
{% endcode %}
{% endtab %}

{% tab title="Add Scan Labels" %}
Add new labels or modify existing ones on a scan.

## `AddLabels` API

Add new labels or modify existing ones on a scan. When a label key already exists, the previous value will be replaced:

**Using CLI**

{% code overflow="wrap" %}
```
model-security add-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --labels '[{"key":"owner","value":"alice"},{"key":"priority","value":"high"},{"key":"reviewed","value":"true"}]'
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.data.models.LabelsCreateRequestSchema import LabelsCreateRequestSchema
from model_security_client.generated.data.models.LabelSchema import LabelSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

scan_uuid = UUID("550e8400-e29b-41d4-a716-446655440000")


# Add new labels or update existing ones
client.add_scan_labels(
    scan_uuid=scan_uuid,
    data=LabelsCreateRequestSchema(
        labels=[
            LabelSchema(key="owner", value="alice"),
            LabelSchema(key="priority", value="high"),
            LabelSchema(key="reviewed", value="true"),
        ]
    )
)
```
{% endcode %}
{% endtab %}

{% tab title="Scan Label Replacement" %}
Replace the complete set of existing labels on the scan with the new provided labels.

## SetLabels API

Replace the complete set of existing labels on the scan with the new provided labels.

**Using CLI**

{% code overflow="wrap" %}
```
model-security set-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --labels '[{"key":"env","value":"staging"},{"key":"version","value":"v2-0"},{"key":"deployed","value":"false"}]'
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.data.models.LabelsCreateRequestSchema import LabelsCreateRequestSchema
from model_security_client.generated.data.models.LabelSchema import LabelSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

scan_uuid = UUID("550e8400-e29b-41d4-a716-446655440000")

# Replace all existing labels
client.set_scan_labels(
    scan_uuid=scan_uuid,
    data=LabelsCreateRequestSchema(
        labels=[
            LabelSchema(key="env", value="staging"),
            LabelSchema(key="version", value="v2-0"),
            LabelSchema(key="deployed", value="false"),
        ]
    )
)

print(f"Labels set for scan {scan_uuid} (all previous labels removed)")
```
{% endcode %}
{% endtab %}

{% tab title="Scan Label Deletion" %}
Remove specific labels from a scan using their keys. Keys that do not exist on the scan are ignored.

## RemoveLabels API

Remove specific labels from a scan using their keys. Keys that do not exist on the scan are ignored.

**Using CLI**

{% code overflow="wrap" %}
```
model-security delete-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --keys "temporary" \
    --keys "draft" \
    --keys "old-label"
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

scan_uuid = UUID("550e8400-e29b-41d4-a716-446655440000")

# Remove specific labels by key
client.delete_scan_labels(
    scan_uuid=scan_uuid,
    keys=["temporary", "draft", "old-label"]
)

print(f"Labels removed from scan {scan_uuid}")
```
{% endcode %}
{% endtab %}

{% tab title="Filter and View Labels" %}
Using Strata Cloud Manager, view the complete set of labels for each scan in the console.

Using Strata Cloud Manager, view the complete set of labels for each scan in the console.

<figure><img src="../../../../.gitbook/assets/labels.png" alt=""></figure>

Labels enable advanced scan filtering based on custom attributes. Follow these steps to filter using labels:

1. Login to Strata Cloud Manager.
2. Navigate to the **AI Security** > **AI Supply Chain** > **Scans**.
3. Select **Labels** filter option.
4. Create a list of label criteria to filter by, then select **Done**.

   <figure><img src="../../../../.gitbook/assets/filter-labels.png" alt=""></figure>
{% endtab %}

{% tab title="Scan Filtering using Labels" %}
The `ListScans` API includes a `labels_query` parameter that enables scan filtering based on labels.

## Using `ListScans` API with `labels_query`

The `ListScans` API includes a `labels_query` parameter that enables scan filtering based on labels. This parameter supports AND/OR logic with grouping functionality.

The `labels_query` syntax combines label filters with logical operators.

**Label Filters**

A label filter follows the format `key:value_type` where:

* `key:value`—Match exact key-value pair (for example, `env:prod`).
* `key:*`—Match any value for the specified key (for example, `env:*`)

**Operators**

Valid operators are:

* `AND`—Logical AND operation (for example, `env:prod AND team:guardian`).
* `OR`—Logical OR operation (for example, `env:prod OR env:staging`).
* `( )`—Single-level grouping for precedence (for example, `(env:prod OR env:staging) AND team:platform`).

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Nested subqueries are not supported (for example, <code>((env:prod OR env:dev) AND team:ml) OR region:us-west</code>).</p></div>

**Using CLI**

{% code overflow="wrap" %}
```
model-security list-scans \
    --labels-query "(env:production OR env:staging) AND (team:ml-platform OR team:security)"
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient

client = ModelSecurityAPIClient(base_url="https://api.sase.paloaltonetworks.com/aims")

# List scans that have a label key 'env' with value 'production' or 'staging' and have a label key 'team' with value 'ml-platform' or 'security'
scans = client.list_scans(
    labels_query="(env:production OR env:staging) AND (team:ml-platform OR team:security)"
)

for scan in scans.scans:
    print(f"Scan {scan.uuid}: {scan.model_uri}")
    print(f"  Labels: {scan.labels}")
    print(f"  Outcome: {scan.eval_outcome}")
```
{% endcode %}
{% endtab %}
{% endtabs %}
