---
description: Learn how to view and protect agents using API Intercept in Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/protect-agents-using-api-intercept
source_modified: Wed Sep 23 09:42:31 PDT 2026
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

# View and Protect Agents Using API Intercept

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-activation-onboarding.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

AI Agent Discovery allows you to discover agents from an onboarded cloud account and secure them using the AI Runtime API Intercept workflow. With the API intercept workflow, you protect applications using REST APIs by embedding Security-as-Code directly into source code.

The APIs protect your AI models, applications, and datasets by programmatically scanning prompts and models for threats, enabling robust protection across public and private models with model-agnostic functionality. Its model-agnostic design ensures seamless integration with any AI model, regardless of its architecture or framework. This enables consistent security across diverse AI models without any model-specific customization; see the [API Intercept Overview](../ai-runtime-security/airs-api/ai-runtime-security-api-intercept-overview.md) for deployment details.

Before using Strata Cloud Manager to view and configure enterprise agents for AI Agent Discovery you need to [Onboard and activate](../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md) Prisma AIRS AI Runtime API intercept;during this process, when you click **+** in the **Agent Details** page an API security profile is created.

{% hint style="success" icon="lightbulb" %}
This process allows you to activate an AUTH key to retrieve an API key and the sample code template you can embed in your application to detect threats. Once you have onboarded and activated API Intercept you can enforce security policy rules. After onboarding you can

use AI Agent Discovery for your enterprise AI agents.
{% endhint %}

## Use Strata Cloud Manager to View and Configure Enterprise Agents <a href="#task-mqd_k1d_hhc" id="task-mqd_k1d_hhc"></a>

To view and configure Enterprise Agents using Strata Cloud Manager:

{% stepper %}
{% step %}
Log into [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
In Strata Cloud Manager, select **AI Security > AI Agent Security > Enterprise Agents**.

The **All Agents** page appears. You can use this page to view models, tools and knowledge bases. With this page, you can:

* View all the Enterprise Agents that have been onboarded.
* View details for each Enterprise Agent; point your cursor to the agent for additional information:

  <figure><img src="../.gitbook/assets/ai-agent-discovery-view-all-agents.png" alt=""></figure>
* Filter the view based on a specific time frame (for example, past 24 hours).
* [Manage APIs](../ai-runtime-security/airs-api/airs-apirs-manage-api-keys-profile-apps.md). With this option, you can manage added agents, added API keys, added security profiles, or manage custom topics.
* View potential threats.
{% endstep %}

{% step %}
If an agent has a deployment profile that has not been activated you can activate it. Select the agent, then click the **+** icon to display the **Activate Deployment Profile**.

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-add-deployment-profile.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
When you click **+** to activate a deployment profile, existing profiles appear; if you select a profile you can go through the process of creating a new security profile. You can use an unexpired API key for a cloud provider to protect the agent belonging to the provider.
{% endhint %}
{% endstep %}

{% step %}
In the **Onboard API Account** page, select the radio button next to the profile, then click **Next**:

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-activate-deployment-profile.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
After you activate the deployment profile, you can create a security profile if one hasn't been configured (see [Create and Configure API Security Profile](../../ai-runtime-security/administration/prevent-network-security-threats/api-intercept-create-configure-security-profile.md)).
{% endhint %}
{% endstep %}

{% step %}
In the **Create Security Profile** page:

* Enter a **Security Profile Name**.
* Select the **AI Model Protection** options you want to use.
* Click **Create Profile**.

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-create-security-profile.png" alt=""></figure>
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

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-add-application.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Input API Details** page:

1. Enter the **API Key Name**. This field represents the name of the API key associated with the previously created AI application.
2. Select the appropriate **Rotation** to set the rotation frequency of the created API key.
3. Click the **Generate API** key.

   <figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-input-api-details.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
After you generate the API key you can integrate the AIRS API into your application using the [API reference documentation](https://pan.dev/prisma-airs/api/airuntimesecurity/airuntimesecurityapi/).
{% endhint %}

When AI agents exist in the *unprotected* state they are displayed in the **All Agents** dashboard:

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-protected.png" alt=""></figure>

If you select an AI agent in the *unprotected state*, you can use the dashboard to activate it (see Step 3 above):

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-unprotected.png" alt=""></figure>

When an AI agent exists in the *protected* state it is displayed in the **All Agents** dashboard. This view illustrates the protected threats and associated models, tools and knowledge bases:

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-single-agent.png" alt=""></figure>

When AI agents exist in both the *protected* and *unprotected* state, the All Agents dashboard changes to show the status of both agents:

<figure><img src="../.gitbook/assets/ai-agent-discovery-enterprise-agent-full-view.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Important Considerations When Using the Prisma AIRS AI Runtime API <a href="#task-dp4_q3d_hhc" id="task-dp4_q3d_hhc"></a>

In addition to using Strata Cloud Manager to configure elements of AI Agent Discovery, you can also leverage the Prisma AIRS AI Runtime API to help discover and protect applications using REST APIs via the [API reference documentation](https://pan.dev/prisma-airs/api/airuntimesecurity/airuntimesecurityapi/) for more information.

There are a few important things to consider when using APIs for Agent Discovery:

* An API key created for one cloud account cannot be used in another cloud account.
* There are agent metadata requirements for:
  * AWS: all 3 agent metadata fields are required.
  * Azure: only the `agent_id` field is required.
