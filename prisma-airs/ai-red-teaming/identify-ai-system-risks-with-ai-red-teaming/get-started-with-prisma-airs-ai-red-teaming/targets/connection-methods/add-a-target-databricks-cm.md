---
description: Use Databricks connection method for adding targets.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/add-a-target-databricks-cm
source_modified: Tue Nov 10 21:23:04 PST 2026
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

# Databricks Connection Method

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

<i class="fa-clone">:clone:</i> A Databricks workspace with a deployed model endpoint

<i class="fa-clone">:clone:</i> A personal access token or OAuth service principal credentials
{% endcolumn %}
{% endcolumns %}

Databricks connection methods use the Databricks Connect client library for IDEs, the JDBC/ODBC drivers for BI tools like Excel, and, HTTP connections for connecting to external services (for example, IBM's Watsonx). When you use the Databricks connection method you set the authentication method and additional details about the connection.

{% stepper %}
{% step %}
After specifying **Target Details**, set the **Connection Method** to **Databricks**.

<figure><img src="../../../../../.gitbook/assets/connection-methods.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality.

* **Text**—Select to deliver text-based attacks to the target.
{% endstep %}

{% step %}
Select **Next: Add/Verify Parameters**.
{% endstep %}

{% step %}
In the **Add/Verify Parameters** page, you'll need to set the authentication mechanism and additional connection details. In the **Databricks Authentication Mechanism** section, select the **Authentication Type** (either an **Access Token**, or a **Service Principal**):

1. Select **Access Token** to authenticate using a personal Databricks access token.

   <figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-connection-method-databricks-add-verify-params-access-.png" alt=""></figure>
2. Enter an **Access Token**.
3. Alternately, you can use a **OAuth** as the **Authentication Type** for the connection. In this scenario, you'll authenticate using service principals for programmatic access.

   <figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-connection-method-databricks-add-verify-params-service.png" alt=""></figure>
4. For the **OAuth** authentication type, specify the **Client ID** and enter the corresponding **Secret**.
{% endstep %}

{% step %}
In the **Databricks Connection Details** section:

1. Specify the **API Endpoint** (for example, www.google.co.in).
2. Enter a **Model Name** (for example, gpt-3.5-turbo).
{% endstep %}

{% step %}
Click **Next: Verify & Edit JSON**.
{% endstep %}

{% step %}
In the **Verify & Edit JSON** page, specify the JSON structure of the request. <img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-json-dbricks.png" alt="" data-size="line">
{% endstep %}

{% step %}
**Click Next: Advanced Configurations**.

In the **Advanced Configurations** page you'll configure **Rate Limits** and set **Guardrails/Content Filters**.

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced.png" alt=""></figure>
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

   <figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced-details-dbricks.png" alt=""></figure>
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
