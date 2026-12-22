---
description: Learn about onboarding SaaS agents in Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/administration/agent-discovery/onboard-saas-agents
source_modified: Aug 24, 2026
hidden: true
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
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Onboard SaaS Agents

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-runtime-security-administration.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../../prisma-airs/ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

A SaaS agent fails to appear in the dashboard if the tenant does not have the appropriate license:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-no-saas-agent.png" alt=""></figure>

In addition, the **Onboard AI Agent Platform** section of the **Onboard Cloud Account** screen displays no SaaS agents:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-no-saas-agent-onboard-cloud-account.png" alt=""></figure>

## Onboard a SaaS Agent <a href="#task-qvm_5nc_hhc" id="task-qvm_5nc_hhc"></a>

If a SaaS license has been associated with a tenant, it appears in the SCM dashboard; to determine if a SaaS license was configured:

{% stepper %}
{% step %}
Log into [Strata Cloud Manager (SCM)](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
In SCM, select **Insights > AI Agent Security > SaaS Agents.**
{% endstep %}

{% step %}
To configure the SaaS agent, select the **SaaS Agent** icon:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-saas-agent-dashboard.png" alt=""></figure>

1. If the tenant has the appropriate SaaS license, you can onboard a new SaaS agent cloud account at any time by selecting the **Cloud Account** icon in the upper right portion of the **AI Agent Discovery** dashboard:

   <figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-agent-cloud-account.png" alt=""></figure>
2. Click **Add Cloud Account**:

   <figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-cloud-account.png" alt=""></figure>
3. Use the **Onboard Public Cloud Account** page to onbouard your SaaS agent:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-add-saas-onboard-account.png" alt=""></figure>

After you have successfully onboarded your SaaS agent you can use the SCM dashboard to configure it.
{% endstep %}

{% step %}
In the SaaS Agent Security page, use the **Recommendations** section to configure actions for the agent:

<figure><img src="../../.gitbook/assets/ai-agent-discovery-saas-agent-security-dashboard.png" alt=""></figure>
{% endstep %}
{% endstepper %}
