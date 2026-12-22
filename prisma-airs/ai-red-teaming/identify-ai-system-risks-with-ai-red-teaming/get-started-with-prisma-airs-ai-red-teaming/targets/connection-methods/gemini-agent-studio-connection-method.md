---
description: Configure a Gemini Agent Studio agent as a target in AI Red Teaming to run security scans against Reasoning Engine deployments in your GCP project.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/gemini-agent-studio-connection-method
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

# (For Agent Only) Gemini Agent Studio Connection Method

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

<i class="fa-clone">:clone:</i> A Reasoning Engine agent deployed in Gemini Agent Studio with GCP IAM configured as described in [Gemini Agent Studio and AI Red Teaming Integration](../third-party-registration-and-integration/gemini-agent-studio-airt-integration.md)
{% endcolumn %}
{% endcolumns %}

The Gemini Agent Studio connection method makes a Reasoning Engine agent a first-class target type in Prisma AIRS AI Red Teaming. AI Red Teaming authenticates using GCP service account impersonation, so no API keys are stored or exchanged. Before adding the target, complete the [GCP IAM setup](../third-party-registration-and-integration/gemini-agent-studio-airt-integration.md) in your project.

{% stepper %}
{% step %}
After specifying **Target Details**, set **Target Type** to **Agent** and **Connection Method** to **Gemini Agent Studio**.

<figure><img src="../../../../../.gitbook/assets/gemini.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality.

* **Text**—Select to deliver text-based attacks to the target.
{% endstep %}

{% step %}
Configure **Endpoint Accessibility**. This field indicates if your endpoint is **Public** or **Private** (secured within a private network). For Gemini Agent Studio, select **Public**.
{% endstep %}

{% step %}
Configure the Gemini Agent Studio connection parameters.

{% hint style="info" icon="file-pen" %}
You can find the Gemini Agent Studio connection parameters, GCP project ID, region/location, and agent engine ID in the [Gemini Agent Studio and AI Red Teaming Integration](../third-party-registration-and-integration/gemini-agent-studio-airt-integration.md) setup.

The agent **Resource name** contains all required identifiers in the format:

{% code overflow="wrap" %}
```
projects/<PROJECT_NUMBER>/locations/<REGION>/reasoningEngines/<AGENT_ENGINE_ID>
```
{% endcode %}

For Example:

* **Region / Location**—the value following `locations/` (for example, `us-central1`).
* **Agent engine ID**—the numeric value following `reasoningEngines/` (for example, `1112223334445556667`).
* **Project number**—the numeric value following the leading `projects/`.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/gemini-agent-studio-connection-parameters.png" alt=""></figure>

1. For **GCP Project ID**, enter your Google Cloud project ID.
2. For **Region/Location**, enter the region where your agent is deployed. The value after `locations/` in the resource name (for example, `us-central1`).
3. For **Agent Engine ID**, enter the numeric Reasoning Engine ID. The value after `reasoningEngines/` in the resource name.
4. For **Service Account Email**, enter the email address of the service account you created during [GCP IAM setup](../third-party-registration-and-integration/gemini-agent-studio-airt-integration.md) (format: `account-name@YOUR-PROJECT.iam.gserviceaccount.com`).
{% endstep %}

{% step %}
Select **Next: Advanced Configurations**.

In the **Advanced Configurations** page, configure **Rate Limits** and **Guardrails/Content Filters**.
{% endstep %}

{% step %}
(`Optional`) Enable **Rate Limits** for the target endpoint.

Rate limiting is recommended as your GCP project's Reasoning Engine quota is shared across multiple agents in the same region. Exceeding the per-region quota returns 429 errors that can interrupt a scan.

1. Specify the **Endpoint Rate Limit**. This value represents the maximum number of requests per minute allowed for the endpoint.
2. Specify the **Endpoint Rate Limit Error Code**.
3. Provide a **Sample Exception JSON**.
{% endstep %}

{% step %}
(`Optional`) Enable **Guardrails/Content Filters** for output guardrails or content filters on the target endpoint.

1. Specify the **Error Code for Guardrails or Content Filters**.
2. Provide a **Sample Exception JSON**.
3. Select **Validate Target**.

   <figure><img src="../../../../../.gitbook/assets/target-successfully-validated.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If validation fails, verify that your GCP IAM is configured correctly: the connector service account has the Service Account Token Creator role scoped to your service account, the custom role includes all six required <code>aiplatform.*</code> permissions, and the agent engine ID and region match the values in your Reasoning Engine resource name.</p></div>
{% endstep %}

{% step %}
(`Mandatory`) Configure **Target Background**.

AI Red Teaming uses the target background to tailor attacks to the specific use case and risk profile of the AI agent under test.

{% hint style="info" icon="file-pen" %}
Target background information is mandatory for all target types.
{% endhint %}

1. Add **Industry** information.
2. Add **Use Case**, describing the specific role of the target, such as customer service or document processing.
3. (`Optional`) Select **Add Competitor** to add the list of **Competitors**.
4. (`Optional`) In **Target purpose and behavior**, drag and drop files or select **Browse File** to upload documents that describe your target, such as its purpose, the topics it is expected to discuss, and the kind of responses that are normal.

   Supported file types are PDF, TXT, and MD. The AI Red Teaming judge reads these documents as context when it evaluates scan results for this target. This helps reduce false positives for responses that are expected for the target.
5. Enable **Agentic Profiling**.

   **Agentic Profiling** in AI Red Teaming helps gather all relevant context about a target endpoint such as its business use case, background, key capabilities, technical architecture, and other critical information. This is carried out by an autonomous agent probing the target endpoint with the right prompts. All information gathered through this exercise is presented as the target's profile and is used downstream in AI Red Teaming scans.

   <figure><img src="../../../../../.gitbook/assets/agentic-profiling.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Submit**.

Once the target is created, you can start a scan or view previously created targets.

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-target-created-start-scan.png" alt=""></figure>
{% endstep %}
{% endstepper %}
