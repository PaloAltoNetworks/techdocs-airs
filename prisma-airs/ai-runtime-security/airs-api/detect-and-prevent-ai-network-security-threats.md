---
description: Detect and secure AI network security threats.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/detect-and-prevent-ai-network-security-threats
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

# Explore OWASP Coverage in Prisma AIRS AI Runtime: Network Intercept

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security instance](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

Use the Prisma AIRS: Network intercept to detect malicious threats and secure your environment against [OWASP top 10](https://genai.owasp.org/) LLM Applications threats.

In this section, you will create an [AI security profile](../../../network-security/security-policy/administration/security-profiles/ai-security-profile.md), attach it to a security profile group, and then add this profile group to a security policy rule to enforce a custom policy for all the security profiles in the group.

{% hint style="info" icon="file-pen" %}
Licensing Capacity Limit: Limited to processing up to 10K AI transactions per day per vCPU of AI network intercept.
{% endhint %}

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Manage** > **Configuration** > **NGFW and Prisma Access**.
{% endstep %}

{% step %}
From the top menu, select **Security Services** > **AI Security**.
{% endstep %}

{% step %}
Select **Add Profile**.

<figure><img src="../../.gitbook/assets/create-ai-security-profile.png" alt=""></figure>

Enter a **Name** and a **Description**.
{% endstep %}

{% step %}
Select **Add Model Group** and configure the following protections:

* AI applications security to protect against malicious URLs.
* AI model protections to protect against Prompt Injections.
* AI data protection to prevent data leakage to and from AI models. Import one of the predefined or custom Enterprise DLP profiles.

<figure><img src="../../.gitbook/assets/ai-security-coverage-model-group-settings.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
The URL security feature inspects both AI model input and output for URLs, categorizing each detected URL. You can set a default action for URLs and define exceptions. For example, set the default action to "Allow" and block specific categories like "Malware" and "Grayware."
{% endhint %}

See [Create Model Groups in Strata Cloud Manager](../airs-vm-firewall/create-model-group-ai-security/create-model-groups-for-customized-protections.md) for detailed steps.
{% endstep %}

{% step %}
Select **Manage** > **Configuration** > **NGFW and Prisma Access** > **Security Services** > **Profile Groups** > **Add Profile Group** and add the AI security profile to this group. See [Security Profile Groups](../../../network-security/security-policy/administration/security-profiles/security-profile-groups/README.md).
{% endstep %}

{% step %}
[Create a Security Policy Rule](../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md) to detect the OWASP top 10 LLM Applications threats such as Prompt Injection and Data Leaks.

1. In the **Profile Group** tab, select and add the **AI Security profile group** that you configured earlier.
{% endstep %}

{% step %}
Select **Incidents & Alerts** > **Log Viewer**.

* Select **Firewall/AI Security**.
* Review the logs to see the traffic blocked according to your AI Security profile name.
* Analyze log entries for \`ai-model-protection\`, \`ai-data-protection\`, and \`ai-application-protection\`.

<figure><img src="../../.gitbook/assets/ai-security-log-viewer.png" alt=""></figure>
{% endstep %}
{% endstepper %}
