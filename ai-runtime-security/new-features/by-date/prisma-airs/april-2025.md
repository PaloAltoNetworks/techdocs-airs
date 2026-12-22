---
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/new-features/by-date/prisma-airs/april-2025
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:release-date/april-2025
tags:
  - productcategory-prisma-airs
pan_features:
  - id: d6786e0ae83dd4aea08b86f76897b00a
    title: Extend AI Security to Private Clouds
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/core
      - pan:release-date/april-2025
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:productcategory/prisma-airs/ai-runtime-firewall
  - id: 2b1c7f151dc4e2b9177b3c0f774fcf22
    title: 'Streamline Upgrades for Prisma AIRS AI Runtime: Network Intercept'
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:release-date/april-2025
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

# New Features - Prisma AIRS - April 2025

{% hint style="info" icon="sparkles" %}
## Extend AI Security to Private Clouds <a href="#d6786e0ae83dd4aea08b86f76897b00a" id="d6786e0ae83dd4aea08b86f76897b00a"></a>

Release Date: April 2025 | Last Updated: May 2026

You can secure and monitor AI workloads that are deployed in private clouds, such as those built on ESXi and KVM servers. This capability extends [protection to your AI applications](../../../../prisma-airs/ai-runtime-security/airs-managed-saas-firewall/deploy-airs-on-private-clouds.md) and models even when they interact with public cloud Large Language Model (LLM) providers. By protecting the traffic between your private cloud workloads and external LLMs, you can safeguard against data exfiltration, prompt injection, and other threats specific to AI interactions. This functionality is essential for organizations with hybrid cloud strategies. It ensures that security is not a barrier to leveraging AI, allowing you to maintain control and visibility over your AI ecosystem regardless of where your data and applications are located.

To enable this, the Prisma AIRS™ AI Runtime: Network intercept can be manually deployed and bootstrapped in your private cloud environment. This deployment provides a crucial security layer for AI workloads that reside outside of public cloud infrastructure. Once deployed, the firewall can be centrally managed by either Strata™ Cloud Manager or Panorama, allowing for consistent policy enforcement and monitoring across your entire network.

<i class="fa-filter">:filter:</i> Prisma AIRS | Core | April 2025\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | April 2025\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Firewall | April 2025
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Streamline Upgrades for Prisma AIRS AI Runtime: Network Intercept <a href="#id-2b1c7f151dc4e2b9177b3c0f774fcf22" id="id-2b1c7f151dc4e2b9177b3c0f774fcf22"></a>

Release Date: April 2025 | Last Updated: May 2026

You can now upgrade your **Prisma® AIRS™ AI Runtime: Network Intercept** to maintain protection against AI-specific threats. The platform now supports multiple upgrade paths, providing flexibility and ensuring continuous security.

The firewall image format, with a `*.aingfw` extension, ensures [compatibility](../../../../prisma-airs/ai-runtime-security/airs-vm-firewall/upgrade-airs-image/README.md) specifically with the Prisma AIRS environment. This dedicated `*.aingfw` format ensures compatibility with Prisma AIRS environments protecting AI workloads while simplifying security operations.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | April 2025
{% endhint %}
