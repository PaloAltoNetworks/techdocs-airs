---
description: 'Use case: inspect traffic between the user and the AI medical assistant.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/use-case-inspect-traffic-between-apps-chatbot
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Use Case: Inspect Traffic between User and AI Medical Assistant

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Inspecting Traffic Between User and App
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security: Network intercept](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

This page provides an example configuration to protect traffic flow between an AI medical patient assistant and its end users. The AI application provides answers on medical diagnoses and queries patient data where needed.

The Prisma AIRS AI Runtime: Network intercept will automatically discover your AI datasets, applications, models, and their traffic flow. Given that your chatbot uses an AI model, it’s essential to protect against prompt injections and malicious URLs, and ensure personal health data does not leak into outputs. We’ll set up an AI Security profile to address these concerns.

<figure><img src="../../.gitbook/assets/topology-ai-medical-app.png" alt=""></figure>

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
{% endstep %}

{% step %}
Configure the following:

* **AI Model Protection**: Enable prompt injection detection with the action Block.
* **AI App Protection**: Allow benign URLs by setting the default URL action to **Allow**. Select the following 14 harmful URL categories and choose the action **Block**: Command and control, copyright-infringement, dynamic DNS, extremism, grayware, malware, newly-registered-domain, parked, phishing, proxy-avoidance-and-anonymizers, questionable, ransomware, scanning-activity, unknown.
* **AI Data Protection**: Specifically for model responses, import the predefined Enterprise DLP profile "PHI" to alert on personal health information in model responses.
* **Latency setting**: Set the maximum detection latency to 5 seconds, and continue detection asynchronously afterward so any threats are reported offline.
{% endstep %}

{% step %}
[Create a Security Policy Rule](../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md).

Add the AI security profile to a security group. Add this security group to the security policy you created between the Chatbot and the AI model. As the user app interacts with the AI Medical Assistant, the Prisma AIRS: Network intercept monitors the traffic and generates logs.
{% endstep %}

{% step %}
Select **Incidents and Alerts** > **Log Viewer**.

* Select **Firewall/AI Security**.
* Review the logs to see traffic blocked according to your AI Security profile.
* Analyze log entries for \`ai-model-protection\`, \`ai-data-protection\`, and \`ai-application-protection\`.

For example, if a prompt injection is detected in a request to an LLM, the traffic is blocked (based on the setting in the AI Security profile), and a log will be generated in the AI Security log viewer. Additionally, if personal health information is detected in a model response, an AI Security log will be generated, and you will see an alert for data leakage from the model.
{% endstep %}
{% endstepper %}
