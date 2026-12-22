---
description: Learn about editing, deleting, and auditing deployment profiles in the Credit Management System, including credit consumption and allocation concepts.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-reference/credit-distribution/edit-deployment-profiles-in-credit-management-system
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

# Deployment Profile Management in Credit Management System

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Managed AIRS for AWS subscription

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Portal account

<i class="fa-clone">:clone:</i> Credit Admin or Super User role in Customer Support Portal
{% endcolumn %}
{% endcolumns %}

After you create your deployment profile you can edit (add or remove allocated credits), delete it, or view an audit trail. Before modifying your deployment profile, ensure that you understand the following terms—*consumption* and *allocation* in the context of Software NGFW credits:

* Consumption — the number of Software NGFW credits used by a deployment profile to license deployed firewalls and subscriptions.
* Allocation — the total number of Software NGFW credits assigned to a particular deployment profile.

**Edit a Deployment Profile**

To edit an existing deployment profile:

1. In the **Cloud NGFW Credits** page, select the deployment profile you want to edit.
2. In the **Edit Deployment Profile** screen, change the **Number of Credits**.

   <figure><img src="../../../../.gitbook/assets/managed-airs-aws-enable-smart-credit.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>The number of available credits appears below the <strong>Number of Credits</strong> field.</p></div>
3. After changing the number of credits, click **Save**.
