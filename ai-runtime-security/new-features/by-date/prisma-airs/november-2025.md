---
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/new-features/by-date/prisma-airs/november-2025
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:release-date/november-2025
tags:
  - productcategory-prisma-airs
pan_features:
  - id: 0ef898ea5841f072de4c3289499ee2eb
    title: AI Agent Discovery
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/november-2025
      - pan:productcategory/strata-cloud-manager
      - pan:productcategory/strata-cloud-manager/management
  - id: 95c4258ea9379c55cde753ae5ae7c4f6
    title: Discovery Data Deletion
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-firewall
      - pan:release-date/november-2025
  - id: c7c7ce443fa4f377e2a2f95e106399d0
    title: Multi-Cloud Security Fabric
    tags:
      - pan:productcategory/virtualization
      - pan:productcategory/virtualization/core
      - pan:release-date/november-2025
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-firewall
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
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

# New Features - Prisma AIRS - November 2025

{% hint style="info" icon="sparkles" %}
## AI Agent Discovery <a href="#id-0ef898ea5841f072de4c3289499ee2eb" id="id-0ef898ea5841f072de4c3289499ee2eb"></a>

Release Date: November 2025 | Last Updated: May 2026

[Prisma AIRS supports AI Agent Discovery to track enterprise AI agents you create](../../../../prisma-airs/ai-inventory/agent-discovery/README.md) using simple, no-code/low-code tools provided by cloud providers. Think of this process by creating an *inventory* and a *security guard* for your AI bots (or, *agents* ); these processes are built on cloud platforms like AWS Bedrock and Azure AI Foundry/Open AI.

AI Agent Discovery addresses two main objectives:

* **Determine what AI agents exist.** This part of the process, referred to as *configuration discovery*, involves finding the blueprint of each agent, including its name, description, the brain (Foundation Model) it uses, what it knows (Knowledge Bases), and what it can *do* (Tools).
* **Determine how the AI agents are used** . This part of the process, referred to as runtime interactions, involves watching the agent while it's working to see if it talks to another agent, uses a tool, or asks its brain (model) a question. This is primarily supported for AWS agents using their activity logs.

AI Agent Discovery supports SaaS and enterprise AI agents. With this functionality you can discover agents from an onboarded cloud account and secure them using the AI Runtime API Intercept workflow.

**Note:** At this release, only AWS Bedrock agents and Azure AI Foundry Service (and Azure OpenAI Assistants) are supported.

<i class="fa-filter">:filter:</i> Prisma AIRS | November 2025\
<i class="fa-filter">:filter:</i> Strata Cloud Manager | Management | November 2025\
<i class="fa-filter">:filter:</i> Strata Cloud Manager | Management | November 2025
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Discovery Data Deletion <a href="#id-95c4258ea9379c55cde753ae5ae7c4f6" id="id-95c4258ea9379c55cde753ae5ae7c4f6"></a>

Release Date: November 2025 | Last Updated: May 2026

[You can delete historical discovery data for cloud accounts in Prisma AIRS to meet data compliance requirements](../../../../prisma-airs/ai-inventory/cloud-resource-discovery/manage-discovery-data.md) when you need to remove collected asset information, flow logs, and audit logs from your environment. This feature addresses regulatory compliance scenarios where you must permanently remove specific data sets while maintaining operational security coverage. When you initiate discovery data deletion, the system validates your request and places the cloud account in an inactive state to prevent new data collection while a background process removes all associated data from storage systems and discovery databases.

The deletion process handles firewall deployments differently based on their deployment method. Manually-deployed firewalls continue inspecting traffic during data deletion, ensuring uninterrupted security coverage, while auto-deployed firewalls stop traffic inspection as the system undeploys them. You must manually delete the Terraform template associated with the cloud account regardless of deployment type. For auto-deployed firewalls, deleting the Terraform template removes the firewall from your deployment, whereas manually deployed firewalls require separate removal since only the template is deleted. The deletion process runs asynchronously to maintain system performance, during which you cannot modify account settings or enable additional monitoring features.

Prisma AIRS maintains audit timestamps throughout the deletion process to track when deletion was requested and completed, providing the visibility needed for compliance reporting and data lifecycle management activities. Once deletion completes, the account remains inactive and no longer collects data until you manually reactivate it through the cloud account interface in Strata Cloud Manager.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Firewall | November 2025
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Multi-Cloud Security Fabric <a href="#c7c7ce443fa4f377e2a2f95e106399d0" id="c7c7ce443fa4f377e2a2f95e106399d0"></a>

Release Date: November 2025 | Last Updated: May 2026

You can use Multi-Cloud Security Fabric (MSF) Deployment to [fully automate the deployment](../../../../prisma-airs/ai-runtime-security/airs-managed-saas-firewall/deploy-prisma-airs-runtime-firewalls-with-auto-execute/README.md) of AIRS and VM-Series firewall instances along with the complete networking infrastructure required for traffic redirection across your cloud environments. This feature eliminates the manual complexity of creating security VPCs in AWS or VNets in Azure, configuring load balancers, setting up subnets, and orchestrating cloud-native routing elements that was previously required when using basic Terraform templates from Strata Cloud Manager.

The automation handles multiple traffic flow scenarios including east-west flows within VPCs or VNets, between VPCs in single regions, across different regions in the same or multiple clouds, and north-south flows for internet egress traffic. You can deploy firewalls in any region regardless of where your applications are located, and the system automatically establishes the necessary tunnels, route tables, and cloud-native elements to ensure traffic reaches the appropriate firewall instances for inspection.

You benefit from this feature when you need to secure complex multi-cloud architectures without investing significant time in manual network configuration. The automated deployment reduces the risk of configuration errors that can occur when manually setting up VPC peering, transit gateway routing, and cross-account connectivity. You can redirect traffic from discovered applications with minimal clicks while maintaining visibility into all orchestration changes through both cloud dashboards and SCM.

The feature supports both new deployments where new security infrastructure is created and existing environments where you can integrate existing VM-series firewalls into the automated traffic paths. You maintain control over the deployment process with options to opt out of automatic networking setup if you prefer to handle routing configuration manually or if you have existing networking arrangements that should remain unchanged.

You can initiate deployments either from the [Cloud Asset Map](../../../../prisma-airs/ai-inventory/cloud-resource-discovery/cloud-asset-map.md) page where application context is automatically populated, or through the traditional deployment interface where you manually specify source and target details. The system minimizes traffic disruption by establishing tunnels before modifying route tables and provides end-to-end path tracing capabilities to validate traffic flows before and after firewall insertion.

<i class="fa-filter">:filter:</i> VM-Series | Core | November 2025\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Firewall | November 2025
{% endhint %}
