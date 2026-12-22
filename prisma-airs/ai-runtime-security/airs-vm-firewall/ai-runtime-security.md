---
description: Use the AI Runtime Security dashboard in Strata Cloud Manager to understand the cloud assets discovery and AI traffic network flows.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-security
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

# Dashboard: AI Runtime Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

The Strata Cloud Manager Command Center dashboard provides a consolidated view of the cloud workloads deployed in Clusters and VMs, such as the pods, the models, the apps, the VMs, and namespaces.

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Activate Your AI Runtime Security License](../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [AI Runtime Security Setup Prerequisites](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

## Discover Cloud Resources <a href="#task-cwj_nwz_dcc" id="task-cwj_nwz_dcc"></a>

On successfully onboarding your cloud account in Strata Cloud Manager and activating your service account, the Strata Cloud Manager dashboard provides a unified real-time asset discovery of your cloud workloads.

The **Cloud Application Command Center** in Strata Cloud Manager under **Insights** > **AI Runtime Security** provides actionable insights into discovering all the cloud assets in your onboarded cloud account.

The assets discovery on the Strata Cloud Manager dashboard is classified into the operational view and security view.

The discovery shows the threats breakdown based on threat urgency and risk categories such as vulnerability detection, URL Security, and Prompt Injection.

1. The **Operational view** is an aggregated view of:
   1. A total count and breakdown of assets discovered in your onboarded cloud environments
   2. Traffic flows - protected and unprotected by AI Runtime Security instance
   3. Application workloads (Containers, Serverless functions, and VMs)
   4. AI models being queried
   5. User applications accessing the internet destinations
   6. Application users applications being accessed from external applications
   7. Inbound and outbound traffic statistics

   <figure><img src="../../.gitbook/assets/ai-runtime-security-dashboard.png" alt=""></figure>
2. In **Security view**:
   1. You can add an (“+” icon) AI Runtime Security instance to protect the unprotected network traffic as identified in the operational view.
   2. If the AI Runtime Security instance protection already exists, redirect the unprotected traffic through the available AI Runtime Security instance.

      <figure><img src="../../.gitbook/assets/ai-dashboard-security-view.png" alt=""></figure>

Next, detect the risky network flow paths between the user apps, AI models, and the internet. See [AI Traffic Network Risk Analysis](../../ai-inventory/ai-traffic-and-application-visibility/ai-traffic-network-risk-analysis.md) and [Deploy an AI Runtime Security instance](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) to monitor and defend your cloud network architecture.
