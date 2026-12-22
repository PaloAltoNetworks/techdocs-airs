---
description: Learn how to view enterprise agents using AI Agent Discovery in Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/agent-discovery/view-enterprise-agents
source_modified: Nov 6, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# View Enterprise Agents

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

This page describes how to view enterprise agents using Prisma AIRS.

## View Enterprise Agents <a href="#task-rbz_1rm_fhc" id="task-rbz_1rm_fhc"></a>

To view Enterprise Agents:

{% stepper %}
{% step %}
Log into [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
In Strata Cloud Manager, select **Insights > AI Agent Security > Enterprise Agents:**

<figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-agents-nav.png" alt=""></figure>

The **All Agents** dashboard page appears. You can use this page to view models, tools and knowledge bases. With this page, you can:

* View all the Enterprise Agents that have been onboarded.
* View details for each Enterprise Agent; point your cursor to the agent for additional information:

  <figure><img src="../../.gitbook/assets/ai-agent-discovery-agents-details-dashboard.png" alt=""></figure>
* Filter the view based on a specific time frame (for example, past 24 hours).
* Manage APIs. With this option, you can manage added agents, added API keys, added security profiles, or manage custom topics.
* View potential threats.
{% endstep %}

{% step %}
If an agent has a deployment profile that has not been activated you can activate it. Select the agent, then click the **+** icon to display the **Activate Deployment Profile**.

<figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-agent-add-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Onboard API Account** page, select the radio button next to the agent, then click **Next**:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-activate-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Create Security Profile** page:

* Enter a **Security Profile Name**.
* Select the **AI Model Protection** options you want to use.
* Click **Create Profile**.

<figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-agent-create-security-profile.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Add Application (Agent)** page:

1. Enter an **Application Name**.
2. Select the **Cloud Provider**. This field represents the cloud where the AI application is running.
3. Select the **Environment** where the AI application is running. For example, PROD, Staging, or QA.
4. Select the **AI Agent Framework**; this field is associated with the Cloud Provider. For example, if you selected AWS as the Cloud Provider, this field will be set to AWS Agent Builder.
5. Select the **Deployment Profile**.
6. Configure the **Security Profile**; you can use this option to link to an existing security profile, or choose which profile to use in your app code. Use the slider to link or unlink the profile.
7. Click **Next**.

<figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-agent-add-application.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Input API Details** page:

1. Enter the **API Key Name**. This field represents the name of the API key associated with the previously created AI application.
2. Select the appropriate **Rotation** to set the rotation frequency of the created API key.
3. Click the **Generate API** key.

   <figure><img src="../../.gitbook/assets/ai-agent-discovery-enterprise-agent-input-api-details.png" alt=""></figure>
{% endstep %}
{% endstepper %}
