---
description: Link your Managed AIRS for AWS resource with Strata Cloud Manager for policy management.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-deploy-and-configure/view-registered-managed-airs-for-aws-resources-in-strata-cloud-manager
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# View registered Managed AIRS for AWS Resources in Strata Cloud Manager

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

Managed AI Runtime security resource is an instance of the Cloud NGFW service platform, you can [view the registered Managed AI Runtime resources](../../../../cloud-ngfw-aws/administration/protect/strata-cloud-manager-policy-management/view-registered-cloud-ngfw-resources-in-strata-cloud-manager.md) similar to other Cloud NGFW resources in Strata Cloud Manager for security policy management.

You can view, organize, and manage your esources within Strata Cloud Manager (SCM). Once your resource is linked to an SCM tenant, you can view all registered firewalls and details such as Resource ID, Tenant ID, serial number, cloud provider, region, and config sync status. To streamline configuration across multiple firewalls, resources can be logically grouped into custom or nested folder structures accessed under folder management.

You can also set up folders by specifying a name, optional labels, and a parent location (such as *All Firewalls* or an existing nested folder). Once organized, administrators can target specific folders under **Manage > Configuration > NGFW and Prisma Access** to author, configure, and globally apply security policy rules across all contained Cloud NGFW AWS resources.

For more information, see [view the registered Managed AI Runtime resources](../../../../cloud-ngfw-aws/administration/protect/strata-cloud-manager-policy-management/view-registered-cloud-ngfw-resources-in-strata-cloud-manager.md).
