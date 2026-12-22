---
description: Configure security rules to protect AI traffic flowing through Managed AIRS for AWS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-protect/managed-airs-for-aws-secure-ai-traffic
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

# Secure AI Traffic on Managed AIRS for AWS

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

**Prerequisites:**

Ensure the structural configuration snippet includes the baseline default AIRS best practices profile for proper classification.

Outbound SSL decryption rules must be explicitly configured alongside matching decryption certificates. Since prompt data payloads are encrypted under standard HTTPS traffic, a lack of decryption configuration prevents the firewall from parsing payload contents, rendering threat inspection non-functional. The application chatbot or container pod store must be configured to trust this root certificate in its CA chain.

Following are the steps to secure and configure security rules to protect AIT traffic on Managed AIRS for AWS:

{% stepper %}
{% step %}
[Deploy Managed AIRS for AWS in Strata Cloud Manager](../managed-airs-for-aws-deploy-and-configure/managed-airs-for-aws-deploy-in-strata-cloud-manager-console.md).
{% endstep %}

{% step %}
[Create Endpoints for Managed AIRS for AWS](../managed-airs-for-aws-deploy-and-configure/create-managed-airs-for-aws-endpoints.md).
{% endstep %}

{% step %}
[Author and Enforce Managed AIRS for AWS Policies in AIRS Profile](aws-policies-with-airs-profile.md).
{% endstep %}
{% endstepper %}
