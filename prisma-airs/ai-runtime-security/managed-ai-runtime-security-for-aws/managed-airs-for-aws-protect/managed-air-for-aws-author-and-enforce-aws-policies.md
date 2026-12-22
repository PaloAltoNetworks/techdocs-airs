---
description: Configure AI security policies, associate best-practice snippets, and assign AI security profiles to protect Managed AIRS for AWS resources.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-protect/managed-air-for-aws-author-and-enforce-aws-policies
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

# Author and Enforce Managed AIRS for AWS Policies in Strata Cloud Manager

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

Managed AI Runtime security resource is an instance of the Cloud NGFW service platform, you can author and enforce network security policies similar to other Cloud NGFW resources in Strata Cloud Manager.

You can configure, author, and enforce Managed AIRS (AI Access Security) policies for your Managed AIRS using the Strata Cloud Manager (SCM) console. The workflow begins by organizing your resources into designated management folders in Strata Cloud Manager. You can then target a specific folder scope in SCM to set up **AI Security Policies** and optionally apply the predefined `AIRS-Best-Practice` configuration snippet to quickly baseline security settings.

To enforce targeted protection, administrators must create custom AI security profiles and set up model groups mapped to their specific AI environments, such as AWS Bedrock. These profiles define action policies to alert on or block threats like prompt injections, data leaks, and toxic content, with an option to enable custom model support for cloud-based inspection. Finally, an outbound decryption rule with a trusted certificate must be configured and attached to the policy so the firewall can inspect encrypted payloads and prompt strings.

For more information, see [Author and Enforce Managed AIRS for AWS Policies in Strata Cloud Manager](../../../../cloud-ngfw-aws/administration/protect/strata-cloud-manager-policy-management/author-and-enforce-managed-air-for-aws-policies-in-scm.md).
