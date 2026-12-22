---
description: Learn about Prisma AIRS AI Runtime Microsoft Foundry integration.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/integrate-microsoft-foundry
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

# Integrate Microsoft Foundry

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

Prisma AIRS AI Runtime integrates with Microsoft Foundry. Microsoft Foundry represents a unified Azure platform-as-a-service offering for enterprise AI operations, model builders and application development. It unifies agents, models and tools under a single management grouping while supporting built-in enterprise readiness capabilities (see the [Microsoft Azure AI Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/what-is-azure-ai-foundry?view=foundry-classic)).

With this integration, Prisma AIRS natively scans prompts and model responses in Microsoft Foundry using the Prisma AIRS API. This integration delivers real-time threat detection as developers build, test and deploy AI applications, providing instant protection for:

* prompt injections to block attempts to manipulate AI behavior through malicious prompts.
* sensitive data loss to prevent PII, credentials and confidential information from being exposed.
* malicious code and URLS to detect and stop harmful code or dangerous links in outputs.
* toxic content to identify and block offensive or inappropriate responses.
* custom topics that define and filter specific content categories relevant to your organizational policies.
* agents and MCP to inspect LLM assistant output for risks like sensitive data and malicious code that could be sent to downstream agent tools.

To leverage this functionality, you will need to:

* Purchase software NGFW credits (see [Activate Your Software NGFW Credits](../../activation-and-onboarding/activate-your-software-ngfw-credits.md) for more information.
* create a [Prisma AIRS deployment profile](ai-deployment-profile-airs-api-intercept.md).
* create an app and API key for Microsoft Foundry.
* [create and configure](api-intercept-create-configure-security-profile.md) to link the profile newly created API key.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You can optionally create a service account for the Strata Cloud Manager tenant to receive a client ID and client credential key for OAuth token generation.</p></div>

To integrate Prisma AIRS with Microsoft Foundry you need to configure Strata Cloud Manager (Strata Cloud Manager) first, then access the Microsoft application to complete the configuration.

**Current Limitations**

The following limitations exist:

* A detection latency limit exists when any detections exceeding a 300ms round trip are rejected. Palo Alto Networks is working with Microsoft to address this limitation; to resolve this issue, only enable prompt injection and toxic content on security profiles that are linked to Microsoft Foundry.
* The first detector that returns a threat prevents the other detectors from executing on that payload. The first detector that returns a block cancels out the verdict of other detectors. For example, if a threat contains both a prompt injection and toxic content, but the prompt injection executes first, the verdict (visible in the violation and session views) returned to Microsoft Foundry shows prompt injection exclusively; this functionality conserves latency for Microsoft Foundry users.
* Exclusivity text does not support the handling of images, audio files, or any other modalities.
* No agent I/O at launch. Microsoft Foundry integration currently supports the handling of prompts and model responses. Tool calls and responses will be supported in a later release.
* The following Azure regions are supported:
  * USA: West 1, West 2, and West 3 via USA AIRS endpoint. No current support for Central and East.
  * Europe: Supported across all regions via EU AIRS endpoint.
  * Asia: Southeast Asia, East Asia via Singapore AIRS endpoint.

## Configure Prisma AIRS for Microsoft Foundry Integration using Strata Cloud Manager <a href="#task-rjy_bdh_g3c" id="task-rjy_bdh_g3c"></a>

To configure Prisma AIRS for Microsoft Foundry integration using Strata Cloud Manager:

{% stepper %}
{% step %}
Ensure that you have [purchased](../../activation-and-onboarding/activate-your-software-ngfw-credits.md) the appropriate software NGFW credits.
{% endstep %}

{% step %}
Create a [deployment profile](ai-deployment-profile-airs-api-intercept.md) for the AI Runtime API where the credits are allocated.
{% endstep %}

{% step %}
Associate the deployment profile with a specific Strata Cloud Manager tenant on the Palo Alto Networks [Hub](https://apps.paloaltonetworks.com/apps); this process links the deployment profile to your Strata Cloud Manager tenant.
{% endstep %}

{% step %}
Activate the deployment profile in Strata Cloud Manager; this process generates a new API key; you’ll use this key when configuring Microsoft Foundry.
{% endstep %}

{% step %}
Create an API security profile (as part of deployment profile you created in Step 3) to indicate which security features you want to enable in Microsoft Foundry.
{% endstep %}

{% step %}
Set the default profile (in Step 5) for any future requests using that API key.

{% hint style="success" icon="lightbulb" %}
Setting the default profile simplifies future requests if a profile name is not explicitly provided during the onboarding process.
{% endhint %}
{% endstep %}

{% step %}
Optionally create a service account for the Strata Cloud Manager tenant to receive a client ID and client credential key for OAuth token generation. This process (part of the [onboarding and activating](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) a cloud account) allows for token-based authentication instead of using only the API key.

After you obtain the necessary credentials and generate the API key, configure the integration between Prisma AIRS and Microsoft Foundry.
{% endstep %}
{% endstepper %}

## Configure Microsoft Foundry for Prisma AIRS Integration <a href="#task-k3g_cfh_g3c" id="task-k3g_cfh_g3c"></a>

With the appropriate credentials and the generated API key you can configure the integration between Prisma AIRS and Azure AI Foundry. Before setting up the integration for the first time, ensure that you:

* Setup an Azure subscription. You must have the **Owner** role for the subscription. The subscription must be **allowlisted**.
* Create at least one key vault and ensure that you have the **Key Vault Administrator** role.
* Create a Foundry project. Create a project (West US 1/2/3 is recommended for US regions) and verify that you have the **Azure AI User** and **Azure AI Account Owner** roles.
* Setup a **Managed Identity**. Create at least one user-assigned Managed Identity and attach it to the Foundry in Azure portal; select **Foundry** > **Resource Management** > **Identity**.
* Select **Foundry** > **Build** > **Guardrails** in Microsoft Foundry; you will see a new tab (**Integrations**) next to **Guardrails** and **Blocklists**.

{% stepper %}
{% step %}
Log into the [Microsoft Foundry site](https://ai.azure.com/home).
{% endstep %}

{% step %}
Select **Guardrails** > **Integrations**.
{% endstep %}

{% step %}
In the **Add an Integration** page, click **Add**.
{% endstep %}

{% step %}
In Step 1 Configuration, use the drop-down menu to select **Palo Alto Networks**. Select **Key Vault**.

{% hint style="info" icon="file-pen" %}
You can view the previously created API key (see step 4 in the section [Configure Prisma AIRS for Microsoft Foundry using Strata Cloud Manager](#integrate-microsoft-foundry_task-rjy_bdh_g3c)).
{% endhint %}
{% endstep %}

{% step %}
In Step 2, click **Edit** and configure the following:

1. Select **Key Vault**; you need the **Owner** role on the subscription and the **Key Vault Administrator** role.
2. Select a **Managed Identity**. If none exist, create one and attach it to Foundry.
3. Add or remove the endpoint and API key in the table.
4. Click **Next** then proceed to the next step.
{% endstep %}

{% step %}
Select a **Guardrail** with a model attached so you can test using that model (note the model name).
{% endstep %}

{% step %}
Click **Save**.

After saving, confirm that:

* **PANW** appears in the list view.
* The status shows **Running**. If you see **Error** or **Warning** check the tooltip for guidance.
* Click the **PANW** entry to review details.

You can test the configuring using **Playground**:

1. Select **Playground**.
2. Test the Guardrail that includes the 3P Integration using your own prompts or the provided examples.
3. To reassign to a different Guardrail, click the three dots (**…**) and follow the **Edit** workflow. Ensure that the Guardrail

   has a model attached.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>Capabilities are only configurable using Prisma AIRS. You cannot configure individual controls like you can when using Foundry native Guardrails.</p></div>
{% endstep %}
{% endstepper %}
