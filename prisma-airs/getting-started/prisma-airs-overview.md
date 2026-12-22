---
description: Prisma AIRS security platform overview.
source_url: https://docs.paloaltonetworks.com/prisma-airs/getting-started/prisma-airs-overview
source_modified: Sep 21, 2026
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

# Prisma AIRS Overview

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-getting-started.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Securing your entire enterprise architecture
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Licenses

<i class="fa-clone">:clone:</i> [VM-Series Firewall Licensing](../../vm-series/activation-and-onboarding/vm-series-firewall-licensing/README.md)

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for Prisma AIRS](../ai-runtime-security/airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for VM-Series Firewall](../../vm-series/activation-and-onboarding/software-ngfw/create-a-deployment-profile-vm-series.md)

<i class="fa-clone">:clone:</i> [Onboard a cloud account in Strata Cloud Manager](../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

Welcome to the Prisma® AIRS™ administration guide. Now that you have successfully onboarded your Prisma AIRS security platform, follow this administration guide to learn how to deploy Prisma AIRS AI Runtime Network intercept and VM-Series firewalls.

The guide covers how to configure traffic routes, secure your workloads by creating security policy rules, and monitor threat logs.

This guide applies to securing your complete architecture. Whether you are an IT professional, security practitioner, developer, system administrator, or business leader, follow this guide to understand, deploy, configure, or manage Prisma AIRS and VM-Series firewalls.

The guide covers securing diverse workloads including AI applications, containers, virtual machines, and serverless functions with the appropriate security platform based on your specific requirements.

## Prisma AIRS AI Runtime <a href="#task-d5s_skq_dgc" id="task-d5s_skq_dgc"></a>

Prisma AIRS AI Runtime is a purpose-built, centralized, comprehensive AI security platform designed to secure the entire AI attack lifecycle. Prisma AIRS protects all AI and traditional applications, agents, models, and datasets enterprises build or use.

## Prisma AIRS Comprehensive Security <a href="#task-vdd_5kq_dgc" id="task-vdd_5kq_dgc"></a>

Prisma AIRS provides security across three critical layers: in the **code**, at **runtime**, and in the **cloud**. It secures:

* **Your workloads**, deployed in public, private, and hybrid clouds, with easy configurations and traffic routing.
* **All network traffic**, including inbound, outbound, and east-west traffic in your cloud environment.
* **Kubernetes clusters** and containerized applications, including [pod-to-pod communication in private clouds](airs-secure-traffic-in-private-cloud.md).
* **AI and traditional applications** running on virtual machines, containers, or cloud-native platforms.

## Key Components <a href="#task-ohz_wkq_dgc" id="task-ohz_wkq_dgc"></a>

Prisma AIRS offers a comprehensive multi-layered security solution that addresses the full AI security lifecycle through these components:

* **Prisma AIRS AI Runtime: Network Intercept**: An inline security intercept that provides real-time, AI-powered network protection. Monitors your cloud network architecture for AI-specific and conventional network attacks.
* **Prisma AIRS AI Runtime: API Intercept**: Secures your AI model, AI applications, AI data, and AI agents by embedding Security-as-Code directly into your source code. The APIs scan prompts and model responses to identify potential threats programmatically and provide actionable recommendations.
* **AI Model Security**: Scans all the AI models thoroughly for vulnerabilities and secures it before deployment to production environments. Implements security guards at the model registry level and establishes robust pre-deployment validation processes to prevent compromised models from reaching distribution.
* **AI Red Teaming**: Prisma AIRS Provides automated AI Red Teaming that you can use for scanning your AI applications or agents for security vulnerabilities.

## Deployment Types <a href="#task-n4z_xkq_dgc" id="task-n4z_xkq_dgc"></a>

This guide covers multiple Prisma AIRS AI Runtime: Network intercept and VM-Series firewall deployments to fit your architecture:

* **[Public clouds](deploy-ai-instances-in-public-clouds-as-a-software.md)**: Deploy in public clouds such as GCP, AWS, and Azure environments.
* **[Private clouds](deploy-airs-on-private-clouds.md)**: On-premises and private infrastructure.
* **[Manual deployment](manual-bootstrap-ai-firewall.md)**: Custom bootstrap configurations for your private and on-premises deployments.
* **[Deploy a VM-Series Firewall from Strata Cloud Manager](deploy-vm-series.md)**: Generate and download deployable Terraform templates to deploy VM-Series firewalls using the same deployment workflow as Prisma AIRS AI Runtime: Network Intercept, streamlining your deployment process.

## Management Methods <a href="#task-lzb_zkq_dgc" id="task-lzb_zkq_dgc"></a>

* Prisma AIRS AI Runtime: Network intercept managed by Strata Cloud Manager: Centralized cloud-based management.
* Prisma AIRS AI Runtime: Network intercept managed by Panorama.

## Before you Begin <a href="#task-j2b_1lq_dgc" id="task-j2b_1lq_dgc"></a>

Start with activation and onboarding section to set up [Prisma AIRS licenses](../activation-and-onboarding/prisma-airs-licenses.md), create a deployment profile in the customer support portal, meet minimum prerequisites, and onboard your cloud account for asset discovery. Then move on to the [Cloud Resource Discovery](discover-your-cloud-resources.md) page to assess the risks and see what you are protecting.

## Get Started <a href="#task-gf1_blq_dgc" id="task-gf1_blq_dgc"></a>

Each section in the administration guide provides step-by-step instructions to deploy, configure, push security policy rules to the firewall, and monitor the traffic logs generated by Prisma AIRS AI Runtime: Network intercept or VM-Series firewall.

Whether you are securing a single AI application or protecting an entire enterprise AI and legacy ecosystem, this guide helps you configure Prisma AIRS AI Runtime: Network intercept or VM-Series firewall to meet your specific security needs.
