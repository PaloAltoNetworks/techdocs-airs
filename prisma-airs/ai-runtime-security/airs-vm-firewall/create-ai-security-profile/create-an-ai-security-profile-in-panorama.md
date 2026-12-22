---
description: Create an AI security profile to enable AI application protection, AI data protection, and AI model protection, and add it to your security policy.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/create-ai-security-profile/create-an-ai-security-profile-in-panorama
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

# Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Create an AI Security Profile
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)
{% endcolumn %}
{% endcolumns %}

This section helps you create and associate an AI security profile with a security policy rule. The AI security profile inspects and secures the AI traffic between AI applications and the [LLM models](../../../getting-started/ai-models-public-clouds-support.md) passing through Prisma AIRS AI Runtime: Network intercept managed by Panorama.

Ensure that Panorama CloudConnector Plugin 2.1.0 can connect to the cloud; see [Panorama onboarding prerequisites](../ai-runtime-security-panorama-onboarding-prerequisities.md) for detailed steps.

{% stepper %}
{% step %}
[Log in](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md) to the Panorama™ management server web interface.
{% endstep %}

{% step %}
Select **Objects** > **Security Profiles** > **AI Security** and select **Add**.
{% endstep %}

{% step %}
Enter a **Name** and a **Description**.
{% endstep %}

{% step %}
In **Model Groups**, select the default model group or **Add** a new one for customized protections. See [Create Model Groups for Customized Protections](../create-model-group-ai-security/README.md).

Deleting a default model results in a commit failure.
{% endstep %}

{% step %}
In the **Advanced Settings**, configure the following:

* **Max Inline Latency:** Set the maximum allowed latency for inline threat detection. The latency range is between 1-300 seconds.
* **Inline Timeout Action:** Specify the action to take if inline threat detection exceeds the Max Inline Latency.
  * Allow
  * Alert (Report threats asynchronously)
  * Block
* **Custom Models**: Enable threat detection for custom models.

  All traffic matching this security profile will be forwarded to the Palo Alto AI Security cloud service for threat inspection, rather than just traffic going to known model endpoints. When this is enabled, make sure your security policy's destination is configured for your specific custom AI model endpoints.
{% endstep %}

{% step %}
Select **OK**.

<figure><img src="../../../.gitbook/assets/ai-security-profile-in-panorama.png" alt=""></figure>

In Panorama, you can either attach the security profile to the security policy rule or a security profile group (**Objects** > **Security Profile Groups**).

To push the security policy rules to the firewall, select **Commit** > **Commit and Push**.

When a query is detected with the action alert or block, an AI security log is generated with the respective **AI Incident Type** and **AI Incident Subtype.**

As the user interacts with the application and the application makes requests to an AI model, the AI security logs are generated for each security policy rule. To view a detailed AI security report for Prisma AIRS AI Runtime: Network intercept managed by Panorama, see the [threat logs](../../../../ngfw/administration/monitoring/view-and-manage-logs/log-types-and-severity-levels.md) page in the Panorama documentation.
{% endstep %}
{% endstepper %}

## Configure Custom Error Response <a href="#task-g3f_blq_x3c" id="task-g3f_blq_x3c"></a>

Customer Error Response allows you to improve the management of responses for error conditions. This feature is supported on Panorama.

{% hint style="success" icon="lightbulb" %}
You can use Panorama to address common and custom LLMs. This ensures that the custom error response can be applied even when traffic is directed to proprietary or non-standard AI endpoints, provided the AI Security Profile is correctly attached to the security policy rule.
{% endhint %}

Create and associate an AI security profile with a security profile rule before configuring Custom Error Response in Panorama. The AI security profile inspects and secures AI traffic between AI applications and the [LLM models](../../../getting-started/ai-models-public-clouds-support.md) passing through the firewall managed by Strata Cloud Manager.

{% hint style="info" icon="file-pen" %}
This feature is supported on

PAN-OS 11.2.11+, and will be supported in release 12.1.8.
{% endhint %}

To configure Custom Error Response in Panorama:

{% stepper %}
{% step %}
[Log in](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md) to the Panorama™ management server web interface.
{% endstep %}

{% step %}
Select **Objects** > **Security Profiles** > **AI Security**.
{% endstep %}

{% step %}
In the AI Security Profile screen, select the **Advanced** tab.
{% endstep %}

{% step %}
In the **Custom Error Code** section, select the checkbox to **Send Back HTTP Error on Firewall Block Action**; when the block action is enabled, an error message is sent rather than a TCP reset.

<figure><img src="../../../.gitbook/assets/airs-ai-runtime-custom-error-code.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
Disabling this feature reverts the firewall to the default behavior of dropping packets and sending a TCP reset.
{% endhint %}
{% endstep %}
{% endstepper %}
