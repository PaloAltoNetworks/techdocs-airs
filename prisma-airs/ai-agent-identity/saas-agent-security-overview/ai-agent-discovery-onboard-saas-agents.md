---
description: Learn about onboarding SaaS agents for AI Agent Discovery in Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/saas-agent-security-overview/ai-agent-discovery-onboard-saas-agents
source_modified: Wed Oct 14 21:24:12 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-agent-identity
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-agent-identity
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

# Onboard SaaS Agents for AI Agent Discovery

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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

This page contains information about onboarding SaaS agents for AI Agent Discovery. You must have an active [Prisma AIRS license](../../activation-and-onboarding/prisma-airs-licenses.md) to use this feature.

When using AI Agent Discovery, a SaaS agent fails to appear in the dashboard if the tenant does not have the appropriate license:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-no-saas-agent.png" alt=""></figure>

In addition, the **Onboard AI Agent Platform** section of the **Onboard Cloud Account** screen displays no SaaS agents:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-no-saas-agent-onboard-cloud-account.png" alt=""></figure>

## Onboard a SaaS Agent <a href="#task-qvm_5nc_hhc" id="task-qvm_5nc_hhc"></a>

If a SaaS license has been associated with a tenant, it appears in the Strata Cloud Manager dashboard; to determine if a SaaS license was configured:

{% stepper %}
{% step %}
Log into [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Insights** > **AI Agent Security** > **SaaS Agents**.
{% endstep %}

{% step %}
To onboard the SaaS agent, select the **Cloud Account** icon:

1. If the tenant has the appropriate SaaS license, you can onboard a new SaaS agent cloud account at any time by selecting the **Cloud Account** icon in the upper right portion of the **AI Agent Discovery** dashboard:

   <figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-agent-cloud-account.png" alt=""></figure>
2. Click **Add Cloud Account**:

   <figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-cloud-account.png" alt=""></figure>
3. Use the **Onboard Public Cloud Account** page to onbouard your SaaS agent:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-onboard-account.png" alt=""></figure>

After you have successfully onboarded your SaaS agent you can use the Strata Cloud Manager dashboard to configure it.
{% endstep %}

{% step %}
In the SaaS Agent Security page, use the **Recommendations** section to configure actions for the agent.

<figure><img src="../../.gitbook/assets/ai-agent-discovery-saas-agent-security-dashboard.png" alt=""></figure>
{% endstep %}
{% endstepper %}
