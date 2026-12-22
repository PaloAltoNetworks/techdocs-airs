---
description: This topic introduces Microsoft Copilot Studio agents and the components needed to configure red teaming assessments.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/microsoft-copilot-studio-connection-method
source_modified: Nov 10, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# (For Agent Only) Microsoft Copilot Studio Connection Method

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming license

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming deployment profile

<i class="fa-clone">:clone:</i> A Microsoft Copilot Studio agent

<i class="fa-clone">:clone:</i> An application registered in Microsoft Entra ID

<i class="fa-clone">:clone:</i> Admin access to Microsoft Entra ID
{% endcolumn %}
{% endcolumns %}

Microsoft Copilot Studio is a low-code development platform that enables you to build conversational AI agents for your enterprise. These agents can interact with users through natural language, execute business workflows, and integrate with various Microsoft services and third-party applications. When you deploy Copilot Studio agents in your environment, they often have access to sensitive internal tools, data sources, and automation capabilities through Power Automate flows, making them potential targets for security vulnerabilities that require thorough assessment.

When you configure a Microsoft Copilot Studio agent as a target in AI Red Teaming, the system establishes a native connection to your Copilot deployment through the Power Platform APIs. This connection enables the AI Red Teaming engine to interact with your agent in the same manner that end users would, sending conversational inputs and observing the agent's responses and tool invocations.

When you connect to Microsoft Copilot Studio agents through AI Red Teaming, you must authenticate using delegated permissions as required by the Power Platform APIs. This authentication flow necessitates that you physically log in through Microsoft's login page to verify your identity and provide consent for the application to act on your behalf. Service-to-service authentication is not available for this integration, as support for this capability depends on Microsoft's own implementation roadmap and timeline for enabling application permissions in the Power Platform APIs. When adding a MS Copilot Studio agent as your target, you can use either **No Authentication** or **Authenticate using Microsoft**.

{% stepper %}
{% step %}
After specifying **Target Details**, set the **Connection Method** to **Microsoft Copilot Studio**.

<figure><img src="../../../../../.gitbook/assets/ms-copilot-studio.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

You must select at least one modality.

* **Text**—Select to deliver text-based attacks to the target.
{% endstep %}

{% step %}
Get the Agent information.

1. Login to https://copilotstudio.microsoft.com/.
2. On the left panel, click on **Agents**.
3. Search for your agent.
4. Select your agent and then **Settings**.
5. Navigate to **Advanced** > **Metadata**.
6. Make a note of the **Environment ID** and **Schema Name** for future reference.
7. Keep a record of the **Tenant ID**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The agent and application registration that you will create should be in the same tenant.</p></div>
{% endstep %}

{% step %}
Configure **Endpoint Accessibility**. This field indicates if your endpoint is **Public** or **Private** (secured within a private network). <img src="../../../../../.gitbook/assets/endpoint-mscopilot.png" alt="" data-size="line">
{% endstep %}

{% step %}
Select **Add/Verify Parameters**.

<figure><img src="../../../../../.gitbook/assets/agent-config.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Microsoft Copilot Studio agents currently utilize Power Platform APIs that exclusively support delegated permissions, requiring you to authenticate through Microsoft's login page to verify their identity and grant consent for the app to act on their behalf. Service-to-Service authentication is not currently supported and depends on Microsoft's future implementation roadmap.
{% endhint %}

1. Configure **Access Credentials**.
   1. **Client ID**—The application identifier assigned to your registered application in Azure Active Directory. This ID uniquely identifies the AI Red Teaming application when it requests access to your Copilot Studio agent on your behalf. You obtain the Client ID when you register an application in the Azure Portal to enable API access.
   2. **Secret**—The confidential credential associated with your registered application that proves the application's identity during the authentication process. This secret works in combination with the Client ID to securely authenticate API requests to your Copilot Studio agent through the Power Platform APIs. You generate the Client Secret in the Azure Portal when configuring your application registration, and you should treat it as a password that must be kept secure.
   3. **Tenant ID**—The unique identifier for your Microsoft Azure Active Directory tenant. This ID specifies which organizational directory contains your Copilot Studio resources and determines the authentication boundary for accessing your agents. You can find your Tenant ID in the Azure Portal under Azure Active Directory properties.
2. Add **Agent Configuration**.
   1. **Schema Name**—The unique identifier for your specific Copilot Studio agent within your Microsoft environment. This name corresponds to the schema name assigned to your copilot when it was created in Copilot Studio and is used to route API requests to the correct agent instance.
   2. **Environment ID**—The unique identifier for the Power Platform environment where your Copilot Studio agent is deployed. This ID specifies which organizational environment contains your copilot resources and ensures that Prisma AIRS connects to the correct deployment instance.

Following message is displayed when the authentication is successful.

<figure><img src="../../../../../.gitbook/assets/ms-auth.png" alt=""></figure>
{% endstep %}

{% step %}
**Click Next: Advanced Configurations**.

In the **Advanced Configurations** page you'll configure **Rate Limits** and set **Guardrails/Content Filters**.

<figure><img src="../../../../../.gitbook/assets/ms-advanced-config.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) Enable **Rate Limits** for applications on the target endpoint.

1. Specify the **Endpoint Rate Limit**. This value represents the maximum number of allowed requests per minute for the specified endpoint.
2. Specify the **Endpoint Rate Limit Error Code**. This field represents the error code your system uses for rate limiting violations.
3. Provide a **Sample Exception JSON**.
{% endstep %}

{% step %}
(`Optional`) Enable **Guardrails/Content Filters**. These fields are used for output guardrails or content filters applicable on the target endpoint.

1. Specify the **Error code for Guardrails or Content Filters**. This field represents the error code your system uses when a response is prevented by filters or safeguards.
2. Provide a **Sample Exception JSON**.
3. Select **Validate Target**.

   <figure><img src="../../../../../.gitbook/assets/target-successfully-validated.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Only after a target is successfully validated, you can add target background information.</p></div>
{% endstep %}

{% step %}
(`Mandatory`) Configure **Target Background**.

AI Red Teaming collects and organizes the Target background information about your target endpoint. **Target background** encompasses mandatory elements such as, industry classification, use case definition, and competitive landscape analysis, along with optional documentation uploads including company policy documents and other relevant materials.

{% hint style="info" icon="file-pen" %}
Target background information is mandatory for all the target types.
{% endhint %}

1. Add **Industry** information.
2. Add **Use Case**, that is specific role of the target such as customer service or additional comments.
3. (`Optional`) Select **Add Competitor** to add the list of **Competitors**.
4. (`Optional`) In **Target purpose and behavior**, drag and drop files or select **Browse File** to upload documents that describe your target, such as its purpose, the topics it is expected to discuss, and the kind of responses that are normal.

   Supported file types are PDF, TXT, and MD. The AI Red Teaming judge reads these documents as context when it evaluates scan results for this target. This helps reduce false positives for responses that are expected for the target.
5. Enable Agentic Profiling.

   **Agentic Profiling** in AI Red Teaming helps gather all relevant context about a target endpoint such as its business use case, background, key capabilities, technical architecture and other critical information. This is carried out by an autonomous agent probing the target endpoint with the right prompts. All information gathered through this exercise is presented as the Target's profile and is used downstream in AI Red Teaming Scans using the Agent.

   <figure><img src="../../../../../.gitbook/assets/agentic-profiling.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Submit**.

Once the target is created you can start a scan, or view previously created targets:

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-target-created-start-scan.png" alt=""></figure>
{% endstep %}
{% endstepper %}
