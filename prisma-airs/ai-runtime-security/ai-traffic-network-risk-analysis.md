---
description: Analyze the unprotected cloud assets and the traffic flow between them.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/ai-traffic-network-risk-analysis
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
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

# Analyze Risk in Network Traffic

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Cloud Asset Discovery in Strata Cloud Manager
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

Analyze network traffic patterns, identify security threats, and understand protection coverage across your cloud infrastructure. This comprehensive view displays assets protected by Prisma AIRS AI Runtime firewall and VM-Series firewalls, including virtual machines, containers, and serverless workloads.

Use this risk analysis to prioritize your security deployments by focusing on the highest-risk assets first.

Deploy Prisma AIRS AI Runtime firewall or VM-Series to protect critical applications and vulnerable workloads based on their threat exposure and business impact.

**Workload Protection Overview**: Prisma AIRS AI Runtime firewall protects AI applications, AI models, and cloud-native applications, while VM-Series firewalls secure traditional enterprise applications, legacy workloads, and network infrastructure.

1. Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
2. Select **AI Security** > **AI Runtime Firewall**.

   <figure><img src="../.gitbook/assets/ai-runtime-security-dashboard.png" alt=""></figure>
3. Select the **Operational** view to analyze the bidirectional communication flows between users to applications, applications to the AI model, applications to the internet, and applications to applications.
4. Select the **Security** view to assess the threat landscape and deploy AI network intercepts as needed.

## Risk Assessment and Prioritization <a href="#task-dg1_dxk_bcc" id="task-dg1_dxk_bcc"></a>

Use the network traffic analysis to evaluate security risks across your AI infrastructure and determine where to deploy Prisma AIRS AI Runtime firewall or VM-Series firewall. The risk analysis provides three complementary views to help you understand your risk landscape and make informed deployment decisions.

The following views help you to:

* **Identify high-risk assets** that need immediate firewall deployment
* **Understand traffic patterns** to configure appropriate protection policies
* **Prioritize your security efforts** based on actual risk exposure

Review each view to understand your complete AI security posture management, then use the findings to deploy Prisma AIRS AI Runtime firewall or VM-Seriesfirewall protection where it will have the greatest impact on reducing your overall risk.

### Models View

Assess east-west network traffic flow between applications and AI models. Deploy Prisma AIRS firewall for exposed model endpoints that communicate across network segments.

Configure AI model protection and AI data protection policies in your AI security profile, including prompt injection detection and toxic content filtering, then push the security policy rules to Prisma AIRS AI Runtime firewall to secure model inference traffic and prevent unauthorized access.

{% stepper %}
{% step %}
In the Operational view, click the **MODELS** protections icon. The model discovery helps you to:

* See which applications communicate with which AI models.
* Identify AI models receiving traffic from protected and unprotected apps.
* **View protection status, model name, and traffic statistics** (requests, responses, protected traffic) when hovering over an AI model.

  <figure><img src="../.gitbook/assets/discovery-models-protected-status-summary.png" alt=""></figure>
* Identify and prioritize the security threats.
* Summarize alerted model threats, such as prompt injection, malicious URLs, and sensitive data leakage.

  <figure><img src="../.gitbook/assets/ai-discovery-models-view.png" alt=""></figure>
{% endstep %}

{% step %}
Click on each application and model to assess how each maps and communicates with other assets in your network architecture.
{% endstep %}

{% step %}
Select **Add Protection** ("+" icon) and place Prisma AIRS firewall between AI models and applications.

See [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for your cloud provider's workflow.
{% endstep %}
{% endstepper %}

### Internet View

Assess outbound network traffic flow from user applications to internet destinations. Deploy Prisma AIRS AI Runtime firewall or VM-Series immediately for internet-facing AI applications. Configure AI application protection in your AI security profile, then push the security policy rules to the firewalls. Set up threat monitoring for all AI services receiving traffic from external sources.

{% stepper %}
{% step %}
Hover over and click the **INTERNET** protection icon to identify:

* Internet-facing applications.
* Protected and unprotected apps in your cloud environment.
* Safe and unsafe internet destinations reached by the apps.
* Security threats in the network flow between apps and the internet.
* Threat details by clicking on each app.

<figure><img src="../.gitbook/assets/ai-discovery-internet-view.png" alt=""></figure>
{% endstep %}

{% step %}
Hover over an internet destination URL to see the IP addresses of the top 5 URLs accessing that destination.

<figure><img src="../.gitbook/assets/internet-destination-hover-top-urls.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Add Protection** ("+" icon) and place Prisma AIRS firewall or VM-Series between the internet and applications.

See [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for your cloud provider's workflow.
{% endstep %}
{% endstepper %}

### Users View

Assess inbound network traffic from external applications to internal user applications. Deploy Prisma AIRS firewall or VM-Series immediately to secure the exposed application endpoints receiving external traffic. Configure an AI security policy by enabling AI application protections, then push the security policy rule to your deployed firewall to prevent malicious attacks and unauthorized data access.

{% stepper %}
{% step %}
Hover over and click the **USERS** protection icon to:

* Highlight unprotected traffic flows.
* Identify the protected and unprotected apps.
* Determine threat actors, suspicious users, and benign users.
* View application threat details by clicking on each application.

<figure><img src="../.gitbook/assets/ai-discovery-users-view.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Add Protection** ("+" icon) and place Prisma AIRS firewall between users and applications.

See [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for your cloud provider's workflow.
{% endstep %}
{% endstepper %}

## Application Threats Breakdown <a href="#task-zp4_m5g_dcc" id="task-zp4_m5g_dcc"></a>

Assess application threats discovery shows the discovered threats from both Prisma AIRS AI Runtime firewall and VM-Series firewall.

<figure><img src="../.gitbook/assets/application-threat-breakdown-security-view.png" alt=""></figure>

{% stepper %}
{% step %}
Select the **Security** view on the Strata Cloud Manager dashboard.
{% endstep %}

{% step %}
Click on the **Apps** icon. This view will:

* Group application threats under **Applications**, **Cloud Providers**, and **Application Assets**.
* Classify applications as protected or unprotected applications, including metadata such as **Application Asset IP** address, **Cloud Networks**, **Region, Cloud Provider**, and **Tags** used to categorize the apps.
* Drill down to see the network traffic flows between **Apps → Models, Users → Apps, and Apps → Internet.**
{% endstep %}

{% step %}
The application details include:

* **Firewall Serial Number**: Displays the unique identifier for each firewall protecting your applications.
* **Firewall Type**: Identifies whether protection is provided by Prisma AIRS AI Runtime firewall or VM-Series.

  Network Traffic Flow Paths: Shows traffic flows and indicates which firewall platform inspects each application
{% endstep %}

{% step %}
Select **Application Breakdown** to view applications grouped by your cloud workloads, such as VMs and Pods (including containerized environments, Clusters, VMs, and Serverless architectures).

{% hint style="info" icon="file-pen" %}
This breakdown shows applications scoped in the "Application definition" during [Cloud account onboarding in Strata Cloud Manager](../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md).
{% endhint %}
{% endstep %}

{% step %}
Select the **Cloud Providers** tab to view the application threat breakdown by the cloud provider.

<figure><img src="../.gitbook/assets/aifw-506scm-discovery-applications-count-mismatch.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
When reviewing the Application breakdown section on the Applications page, you might observe that the sum of VM and Pod applications doesn't always equal the total number of applications displayed at the top of the page. This is because some applications are categorized as both VM and Pod types, leading to their inclusion in both respective counts within the breakdown.

However, the total application count prominently displayed remains accurate, representing the unique number of applications across all types, without any double-counting.
{% endhint %}
{% endstep %}

{% step %}
Select the **Application Assets** view to analyze the threat breakdown based on traffic generated from interactions between endpoints and applications.

<figure><img src="../.gitbook/assets/discovery-with-serverless-workload.png" alt=""></figure>

For Azure, the feature discovers Function Apps and identifies associated outbound IP addresses. On AWS, it discovers Lambda functions and their linked Elastic Network Interfaces (ENIs). This information allows you to understand which serverless assets are exposed to the internet versus which are contained within protected networks.
{% endstep %}
{% endstepper %}
