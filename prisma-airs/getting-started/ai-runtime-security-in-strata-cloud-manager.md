---
description: Use Strata Cloud Manager to discover, deploy, and monitor Prisma AIRS across your cloud network architecture.
source_url: https://docs.paloaltonetworks.com/prisma-airs/getting-started/ai-runtime-security-in-strata-cloud-manager
source_modified: Mon Sep 21 04:02:01 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/getting-started
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-getting-started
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

# Comprehensive AI Runtime Security Solution in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-getting-started.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (Managed by Strata Cloud Manager)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> No prerequisites needed
{% endcolumn %}
{% endcolumns %}

The Prisma AIRS instance provides visibility and security insights into your cloud network architecture. The Strata Cloud Manager Command Center dashboard provides a holistic graphical view of all the cloud assets discovered and prioritizes the threats based on severity. The Strata Cloud Manager dashboard helps to assess and provides actionable insights on the risky network traffic flow between user applications, AI models, and the internet.

To secure your cloud network architecture, create an AI Runtime Security deployment profile in CSP and onboard your cloud account in Strata Cloud Manager.

In Strata Cloud Manager, select **Insights** > **AI Runtime Security** and click **Get Started**.

<figure><img src="../.gitbook/assets/ai-runtime-security-add-cloud-account-scm.png" alt=""></figure>

**Landscape Discovery**

Discover all the cloud assets and correlate the AI network traffic interactions between the discovered resources such as AI applications, AI models, and AI data. The Cloud Application Command Center in Strata Cloud Manager provides holistic runtime posture management. It summarizes the threats breakdown based on the severity of risks and the category of the risk identified such as vulnerability detection, URL security, and Prompt Injection.

<figure><img src="../.gitbook/assets/ai-runtime-security-dashboard.png" alt=""></figure>

You can further drill down into each asset discovery to assess the threat and place an AI Runtime Security instance to protect the network traffic flow between AI applications, AI models, and the Internet.

<figure><img src="../.gitbook/assets/ai-discovery-models-view.png" alt=""></figure>

**Deploy Protections**

Deploy an Prisma AIRS instance to secure the network traffic path between discovered assets. The protection configuration generates a Terraform script for your cloud network architecture. Download, customize, and deploy it in your cloud network to create the necessary resources. This allows Strata Cloud Manager to access, discover, and monitor your protected cloud assets in real time. See [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](deploy-ai-instances-in-public-clouds-as-a-software.md).

<figure><img src="../.gitbook/assets/review-protection-architecture.png" alt=""></figure>

**Threat Detections**

The AI Network flow logs help you to detect and flag runtime malicious threats and correlate them with cloud assets discovered in the Strata Cloud Manager Command Center dashboard.

<figure><img src="../.gitbook/assets/ai-security-log-viewer.png" alt=""></figure>

**Traffic Protection**

Defend all network transactions and prevent AI and non-AI-related network threats by creating security policy rules. To prevent security threats, create an AI security profile configured with AI application protection, AI model protection, and AI data protection.

Create an AI security profile, attach this profile to a security profile group, create a security policy, and attach this security profile group to this policy. Push policy configurations to the AI Runtime Security instance in your AI network architecture.

<figure><img src="../.gitbook/assets/create-a-security-policy.png" alt=""></figure>

The Prisma AIRS instance enforces policy rules on traffic and generates logs with the verdict. View threat logs filtered by AI security threats in Strata Cloud Manager under **Incidents and Alerts > Log Viewer**.
