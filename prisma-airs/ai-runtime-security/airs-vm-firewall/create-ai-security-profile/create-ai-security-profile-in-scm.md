---
description: Create an AI security profile to enable AI application protection, AI data protection, and AI model protection, and add it to your security policy.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/create-ai-security-profile/create-ai-security-profile-in-scm
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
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

# Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Create an AI Security Profile
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

This page helps you create and associate an AI security profile with a security policy rule. The AI security profile inspects and secures the AI traffic between AI applications and the [LLM models](../../../getting-started/ai-models-public-clouds-support.md) passing through Prisma AIRS AI Runtime: Network intercept managed by Strata Cloud Manager.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Security Services** > **AI Security**.
{% endstep %}

{% step %}
Select the **Configuration Scope** as **Global** or limit it to your AI security profile.
{% endstep %}

{% step %}
Select **AI Security** > **Add Profile**.

<figure><img src="../../../.gitbook/assets/ai-security-profile.png" alt=""></figure>
{% endstep %}

{% step %}
Enter a **Name** and a **Description**.
{% endstep %}

{% step %}
**Add Model Group** for customized protections. See [Create Model Groups in Strata Cloud Manager](../create-model-group-ai-security/create-model-groups-for-customized-protections.md).

For example, a model group with URL categorization and prompt injection alert settings is attached to the following security profile for a target AI model. You can attach a security policy as a zone or a Dynamic Address Group:

* For zone-based security, follow the use case on how to [Traffic Objects for Zone-Based Security](../create-traffic-objects-for-zone-based-security/README.md) using specific clusters to monitor the ingress and east-west traffic. Attach this zone to a security policy rule to enforce security policy rules on the AI traffic sourced from this zone and the traffic objects within this zone.
* For protecting the source AI applications, use [Dynamic Address Groups in Policy](../../../../pan-os/9-1/pan-os-admin/policy/monitor-changes-in-the-virtual-environment/use-dynamic-address-groups-in-policy.md) and reference these DAGs in the security policy rule.
{% endstep %}

{% step %}
In the **Advanced Settings**, configure the following:

* **Max Inline Latency:** Set the maximum allowed latency for inline threat detection. The latency range is between 1 and 300 seconds.
* **Inline Timeout Action:** Specify the action to be taken when the inline threat detection exceeds the max inline latency.
  * Allow
  * Alert (Report threats asynchronously)
  * Block
* **Custom Model Support**: When enabled, all traffic matching this security profile will be forwarded to the Palo Alto Networks AI security cloud service for threat inspection, rather than just traffic to known model endpoints.
{% endstep %}

{% step %}
Click **Create**.
{% endstep %}

{% step %}
To push the security policy rules to the firewall, select **Manage** > **Configuration** > **Operations**.
{% endstep %}

{% step %}
Select **Push Config**.

When a query is detected with the action alert or block, an AI security log is generated with the respective **AI Incident Type** and **AI Incident Subtype.**

As the user interacts with the application and the application makes requests to an AI model, the AI security logs are generated for each security policy rule. Check the specific logs in the AI Security Report under [AI Security Log Viewer](../detect-and-alert-on-malicious-traffic/README.md).
{% endstep %}
{% endstepper %}
