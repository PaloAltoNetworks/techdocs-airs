---
description: Prevent AI security threats by creating and enforcing security policy rules.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/prevent-network-security-threats
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# Defend: Create a Security Policy Rule to Prevent AI Security Threats

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure Cloud Architecture with AI Security Policy Rules
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security: Network intercept](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](deploy-panorama-managed-airs-firewall.md)
{% endcolumn %}
{% endcolumns %}

This section covers creating and enforcing security policy rules to secure your cloud assets from potential threats.

On this page, you will create an [AI security profile](create-ai-security-profile/README.md) with specific asset protections and add it to a security profile group. Next, create a security policy rule and attach the profile group to it. Push the security configurations for the security rule from Strata Cloud Manager or Panorama to Prisma AIRS AI Runtime: Network intercept in your cloud.

The Prisma AIRS AI Runtime: Network intercept deployed in your cloud environment gives you continuous real-time discovery and monitoring of your cloud resources. After you identify the malicious threats in your AI network traffic and correlate these with the cloud assets, such as AI applications, AI models, and AI datasets, you can then prevent threats by creating policy rules between the cloud resources. The AI security policy rule can be created and configured in Strata Cloud Manager or [Panorama](../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md).

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/) or Panorama.
{% endstep %}

{% step %}
[AI Security Profiles](create-ai-security-profile/README.md).
{% endstep %}

{% step %}
Create [Security Profile Groups](../../../network-security/security-policy/administration/security-profiles/security-profile-groups/README.md) and attach the AI Security profile to each profile group.

<figure><img src="../../.gitbook/assets/profile-group.png" alt=""></figure>

<figure><img src="../../.gitbook/assets/ai-security-profle-group-in-panorama.png" alt=""></figure>
{% endstep %}

{% step %}
Create [a security policy](../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md) rule in Strata Cloud Manager or Panorama.
{% endstep %}

{% step %}
Attach the security profile group to the security policy under **Profile Group.**

<figure><img src="../../.gitbook/assets/create-a-security-policy.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Manage** > **Configuration** > **Operations** > **Push Config** in Strata Cloud Manager or **Commit** > **Commit and Push** in Panorama.

This pushes the policy configurations to Prisma AIRS AI Runtime: Network intercept to enforce the policy rules on the traffic.
{% endstep %}

{% step %}
Select **Log Viewer**.

* Select **Firewall/AI Security**.
* Review the [AI Security Log Viewer](detect-and-alert-on-malicious-traffic/README.md) to see traffic blocked according to your AI Security profile.

For information on log fields, see the [Strata Logging Service Log Reference Guide](../../../strata-logging-service/log-reference/ai-security-logs/README.md).
{% endstep %}
{% endstepper %}
