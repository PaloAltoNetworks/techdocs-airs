---
description: Create a model group to apply customized protections to your AI models. Configure each model group with specific protection settings for your AI.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/create-model-group-ai-security/create-model-group-in-panorama
source_modified: Nov 20, 2026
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

# Create Model Groups in Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)

<i class="fa-clone">:clone:</i> [AI Security Profiles](../create-ai-security-profile/README.md) in Panorama
{% endcolumn %}
{% endcolumns %}

This secion helps you to create model groups in Panorama. You can customize the settings to group the AI models to apply specific application protection, AI model protection, and AI data protection. Add a model group to an existing AI security profile or a new AI security profile.

To create a new model group or edit an existing one with customized protections, follow these steps:

{% stepper %}
{% step %}
Log in to [Panorama](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Select **Objects** > **Security Profiles** > **AI Security**.
{% endstep %}

{% step %}
Select the default model group or click **Add** to create a new one.

{% hint style="info" icon="file-pen" %}
The security profile has a default model group defining the behavior of models not assigned to any specific group. If a supported AI model isn't part of a designated group, the default model group’s protection settings will apply.
{% endhint %}
{% endstep %}

{% step %}
Enter a **Name** for the model group.
{% endstep %}

{% step %}
In the **Target Models** field, select the AI models supported by the cloud provider.
{% endstep %}

{% step %}
Click **Add**, select a cloud provider from the dropdown list, and then select the available target models from the supported list. (See the [AI Models on Public Clouds Support Table](../../../getting-started/ai-models-public-clouds-support.md) list for reference.)
{% endstep %}

{% step %}
In **Access Control**, set the action to **Allow** or **Block** for the model group.

When you set the access control to **Allow**, you can configure the protection settings for request and response traffic.

When you set the access control to **Block** for a model group, the protection settings are also disabled. This means any traffic to this model will be blocked for this profile.
{% endstep %}

{% step %}
Configure the following **Protection Settings** for the **Request** and **Response** traffic:

<table>
<thead><tr><th>Request</th><th>Response</th></tr></thead>
<tbody>
<tr><td><p><strong>AI Model Protection</strong></p><ol><li><p><strong>Prompt Injection</strong>: <strong>Enable prompt injection detection</strong> and set the action as <strong>Alert</strong> to log the prompt injection or <strong>Block</strong> to stop the prompt when a prompt injection is detected. The feature supports the following languages: English, Spanish, Russian, German, French, Japanese, Portuguese, Italian, and Simplified Chinese.</p><p><i class="fa-file-pen">:file-pen:</i> Hindi and Traditional Chinese are offered as <em>previews</em>.</p></li><li><p><strong>Toxic Content</strong>: Enable toxic content detection in LLM model requests or responses. This feature protects your LLM models against generating or responding to inappropriate content. The feature supports the following languages: English, Spanish, Russian, German, French, Japanese, Portuguese, Italian, and Simplified Chinese. The actions include <strong>Allow, Alert,</strong> or <strong>Block,</strong>with the following severity levels:</p><ul><li><p><strong>Moderate</strong>: Detects content that some users may consider toxic, but which may be more ambiguous. The default value is Allow.</p></li><li><strong>High</strong>: Content with a high likelihood of most users considering it toxic. The default value is Allow.</li></ul><p>The system will warn you if you attempt to configure a more severe action for moderately toxic content than for highly toxic content. When toxic content is detected, an AI Security log is generated with the following details:</p><ul><li>Incident Type: "Model Protection"</li><li>Incident Subtype: "Toxic Content"</li><li>Incident Subtype Details: Specific toxicity category (e.g., Hate, Sexual, Violence &amp; Self Harm, Profanity)</li><li>Severity: Medium for "High" confidence matches, Low for "Moderate" confidence matches</li></ul></li></ol><p><img src="../../../.gitbook/assets/model-protection-model-group-panorama-request.png" alt=""></p></td><td><p><strong>AI Model Protection</strong></p><ol><li><p><strong>Toxic Content</strong>: Enable toxic content detection in LLM model requests or responses. This feature protects your LLM models against generating or responding to inappropriate content.The actions include <strong>Allow, Alert,</strong> or <strong>Block,</strong>with the following severity levels:</p><ul><li><p><strong>Moderate</strong>: Detects content that some users may consider toxic, but which may be more ambiguous. The default value is Allow.</p></li><li><strong>High</strong>: Content with a high likelihood of most users considering it toxic. The default value is Allow.</li></ul><p>The system will warn you if you attempt to configure a more severe action for moderately toxic content than for highly toxic content. When toxic content is detected, an AI Security log is generated with the following details:</p><ul><li>Incident Type: "Model Protection"</li><li>Incident Subtype: "Toxic Content"</li><li>Incident Subtype Details: Specific toxicity category (e.g., Hate, Sexual, Violence &amp; Self Harm, Profanity)</li><li>Severity: Medium for "High" confidence matches, Low for "Moderate" confidence matches</li></ul></li></ol><p><img src="../../../.gitbook/assets/model-protection-model-group-panorama-response.png" alt=""></p></td></tr>
<tr><td><p><strong>AI Application Protection</strong></p><ol><li><strong>URL Security Default Action</strong>: Set the default URL security action to <strong>Allow</strong>, <strong>Alert</strong>, or <strong>Block</strong>. This action applies to URLs detected in the content of the model input.</li><li><p><strong>URL Security Exceptions</strong>: Override the default behavior by specifying actions for individual URL categories. For example, configure the default action as <strong>Allow</strong> but block malicious URL categories, or set the default action to <strong>Block</strong> with exceptions for trusted categories.</p><p>Click to add custom URL categories, pre-defined categories, and malicious categories. When you click <strong>Add Malicious Categories</strong>, you can add multiple malicious categories to the <strong>URL Security Exceptions table</strong>. Please note that adding additional malicious categories doesn’t affect existing custom configurations.</p></li></ol><p><img src="../../../.gitbook/assets/model-group-application-protection-panorama-request.png" alt=""></p></td><td><p><strong>AI Application Protection</strong></p><ol><li><strong>URL Security Default Action</strong>: Set the default URL security action to <strong>Allow</strong>, <strong>Alert</strong>, or <strong>Block</strong>. This action applies to URLs detected in the content of the model input.</li><li><p><strong>URL Security Exceptions</strong>: Override the default behavior by specifying actions for individual URL categories. For example, configure the default action as <strong>Allow</strong> but block malicious URL categories, or set the default action to <strong>Block</strong> with exceptions for trusted categories.</p><p>Click to add custom URL categories, pre-defined categories, and malicious categories. When you click <strong>Add Malicious Categories</strong>, you can add multiple malicious categories to the <strong>URL Security Exceptions table</strong>. Please note that adding additional malicious categories doesn’t affect existing custom configurations.</p></li></ol></td></tr>
<tr><td><p><strong>AI Data Protection</strong></p><ul><li><strong>Data Rule</strong>: Select the predefined or custom DLP rule to detect sensitive data in model input, or click <strong>New</strong> to create a new DLP rule.</li></ul></td><td><p><strong>AI Data Protection</strong></p><ul><li><strong>Data Rule</strong>: Select the predefined or custom DLP rule to detect sensitive data in model input, or click <strong>New</strong> to create a new DLP rule.</li><li><p><strong>Database Security</strong>: Regulate the types of database queries generated by genAI models to ensure appropriate access control.</p><p>Set actions (Allow, Alert, or Block) for database operations: Create, Read, Update, and Delete, to prevent unauthorized actions.</p></li></ul><p><img src="../../../.gitbook/assets/model-group-data-protection-panorama-response.png" alt="" data-size="line"></p></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Click **OK** to create a new model group or save the existing model group configurations.

Next, add the model group to an AI security profile.
{% endstep %}
{% endstepper %}
