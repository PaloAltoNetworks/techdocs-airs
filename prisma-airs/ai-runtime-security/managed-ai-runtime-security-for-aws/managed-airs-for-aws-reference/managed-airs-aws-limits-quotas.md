---
description: Learn the limits and quotas of the Managed AIRS for AWS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-reference/managed-airs-aws-limits-quotas
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Managed AIRS for AWS Limits and Quotas

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager (SCM)
{% endcolumn %}
{% endcolumns %}

The following tables list the limits for your Managed AIRS for AWS. Unless indicated otherwise, you can request an increase for these limits.

Use the [Managed AIRS for AWS pricing estimator](https://www.paloaltonetworks.com/resources/tools/ngfw-pricing-estimator) to help you determine AWS limits and quotas for your Managed AIRS for AWS subscription.

Managed AIRS for AWS offers different SKUs to accommodate varying deployment size requirements.

* **Standard:** Recommended for cloud-native environments requiring increased compute power. It supports 16 GB of memory and can scale out to secure 45 Gbps of traffic.
* **Premium:** Ideal for high-demand, mission-critical applications requiring maximum performance at a higher hourly price. A Premium resource can scale out to secure 100 Gbps of traffic.

**SKU Selection Quick Recommendations**

* **Standard SKU** (Recommended Default)
  * Best for most standard deployments. A Standard resource can scale out to secure 45 Gbps of traffic.
  * Cost: No additional cost over Base.
* **Premium SKU**
  * Best for large configurations or policy sets that exceed Standard limits, or Managed AIRS for AWS deployments using Egress NAT to minimize Egress IP allocation.
  * Cost: Incurs additional tier-based pricing.

To deploy a Managed AIRS for AWS resource with these advanced capacity capabilities, [Create a Managed AIRS for AWS Resource](https://docs.paloaltonetworks.com/cloud-ngfw-aws/administration/deploy-and-configure/deploy-and-configure-in-aws-console/create-a-managed-airs-for-aws). To upgrade an existing active resource, [change or upgrade Managed AIRS for AWS resource tiers](https://docs.paloaltonetworks.com/cloud-ngfw-aws/administration/deploy-and-configure/deploy-and-configure-in-aws-console/create-a-managed-airs-for-aws).

## Managed AIRS for AWS Management <a href="#concept-ghb_v55_lbc" id="concept-ghb_v55_lbc"></a>

<table>
<thead><tr><th width="377">Name</th><th width="195">Default Limits per Managed AIRS for AWS Tenant</th><th width="194">Adjustable</th></tr></thead>
<tbody>
<tr><td><p>Managed AIRS for AWS endpoints for each NGFW resource</p></td><td><p>300</p></td><td><p>No</p></td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
To change any of the adjustable limits listed above, contact Palo Alto Networks Customer Support.
{% endhint %}

## Strata Cloud Manager Policy Management <a href="#concept-rz5_1v5_lbc" id="concept-rz5_1v5_lbc"></a>

<table>
<thead><tr><th width="420">Attribute</th><th width="169">Standard SKU Maximum Limit per Managed AIRS for AWS Resource*</th><th width="177">Premium SKU Maximum Limit per Managed AIRS for AWS Resource*</th></tr></thead>
<tbody>
<tr><td colspan="3"><p><strong>Policy</strong></p></td></tr>
<tr><td><p>Security rules</p></td><td><p>10,000</p></td><td><p>20,000</p></td></tr>
<tr><td><p>Decryption rules</p></td><td><p>1,000</p></td><td><p>2,000</p></td></tr>
<tr><td colspan="3"><p><strong>Objects</strong></p></td></tr>
<tr><td><p>Address objects</p></td><td><p>20,000</p></td><td><p>40,000</p></td></tr>
<tr><td><p>Address groups</p></td><td><p>2,500</p></td><td><p>4,000</p></td></tr>
<tr><td><p>Members per address group</p></td><td><p>2,500</p></td><td><p>2,500</p></td></tr>
<tr><td><p>FQDN address groups</p></td><td><p>2,000</p></td><td><p>2,000</p></td></tr>
<tr><td><p>Service objects</p></td><td><p>2,000</p></td><td><p>2,500</p></td></tr>
<tr><td><p>Service groups</p></td><td><p>250</p></td><td><p>250</p></td></tr>
<tr><td><p>Members per service group</p></td><td><p>500</p></td><td><p>500</p></td></tr>
<tr><td colspan="3"><p><strong>EDL</strong></p></td></tr>
<tr><td><p>Max number of DNS per domain system</p></td><td><p>2,000,000</p></td><td><p>2,000,000</p></td></tr>
<tr><td><p>Max number of IPs per system</p></td><td><p>50,000</p></td><td><p>50,000</p></td></tr>
<tr><td><p>Max number of URLs per system</p></td><td><p>100,000</p></td><td><p>100,000</p></td></tr>
<tr><td><p>Max number of custom lists</p></td><td><p>30</p></td><td><p>30</p></td></tr>
<tr><td colspan="3"><p><strong>URL Filtering</strong></p></td></tr>
<tr><td><p>Total entities for allow list, block list and custom categories</p></td><td><p>25,000</p></td><td><p>25,000</p></td></tr>
<tr><td><p>Max custom categories</p></td><td><p>500</p></td><td><p>1,000</p></td></tr>
<tr><td><p>Max v-Router limits</p></td><td><p>20</p></td><td><p>125</p></td></tr>
</tbody>
</table>

\* The limits on policy and objects specified are unidimensional maximum. Palo Alto Networks recommends additional testing within your environment to ensure you meet your policy authoring objectives.
