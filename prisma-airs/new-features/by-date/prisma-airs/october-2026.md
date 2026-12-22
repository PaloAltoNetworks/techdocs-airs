---
source_url: https://docs.paloaltonetworks.com/prisma-airs/new-features/by-date/prisma-airs/october-2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:release-date/october-2026
tags:
  - productcategory-prisma-airs
pan_features:
  - id: 24a156a7cdb4b71cc3c2ff024f5ad86d
    title: Additional Deployment Methods for Network Channel Client
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-red-teaming
      - pan:release-date/october-2026
  - id: a9b0e9bb5dff7d0ce7c6868ab3d93047
    title: CSP-Native Firewall Policy Migration Using CLARA
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:release-date/october-2026
  - id: daf7ed528daba1335e4f321e1daf5ea3
    title: Dynamic Autoscaling for Non-Mesh Firewalls
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:release-date/october-2026
  - id: e5e68b5b95d2b7779782b09fe9097074
    title: FedRAMP Moderate Support for AI Runtime Security
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
      - pan:release-date/october-2026
  - id: 10276d840a13b5d05fd5ec7baefa548f
    title: Istio Service Mesh Support
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/october-2026
  - id: d1baa03a7ba22fe2dacdc035cc4d5b34
    title: Multi-Cloud Path Tracing and Outbound Egress Support in Cloud Tracer
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:release-date/october-2026
  - id: 4230874c84c89032045960ddd3fbda11
    title: Prisma AIRS Agent Identity Security
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-agent-security
      - pan:release-date/october-2026
  - id: 0b33e3a69c6ba47f8f692b39bee02d3b
    title: Streamed Large Language Model (LLM) Response Inspection
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/october-2026
  - id: 344d9a5f68b839fd352ca63e6340041e
    title: Support for Multi-Turn Attack in Agent Scans
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-red-teaming
      - pan:release-date/october-2026
  - id: cf36dba3d36579c3e59175f29980472b
    title: Support for image modality in AI Red Teaming
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-red-teaming
      - pan:release-date/october-2026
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

# New Features - Prisma AIRS - October 2026

{% hint style="info" icon="sparkles" %}
## Additional Deployment Methods for Network Channel Client <a href="#id-24a156a7cdb4b71cc3c2ff024f5ad86d" id="id-24a156a7cdb4b71cc3c2ff024f5ad86d"></a>

Release Date: October 2026 | Last Updated: October 2026

The Network Channel client for Prisma AIRS AI Red Teaming is now available in two additional deployment formats: a standalone binary and a Docker Compose package. Both support amd64 and arm64 architectures, and are offered alongside the existing containerized Kubernetes deployment.

Scanning AI targets behind private networks requires the Network Channel client to connect them to AI Red Teaming. Until now, the only way to deploy the client was as a container on Kubernetes. Organizations that run virtual machines, bare-metal servers, or lightweight Docker environments without full orchestration had to stand up a container platform before they could deploy a single client, which slowed or blocked onboarding.

With this release, you can choose the [format that matches your infrastructure](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels/networks-channels-management.md). All formats provide the same capabilities, so choosing one does not change what you can scan. If you run AI applications, agents, or models that are reachable only from inside your network, you can now deploy the Network Channel client on the infrastructure you already operate, including ARM-based hosts, and begin scanning without first introducing Kubernetes.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Red Teaming | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## CSP-Native Firewall Policy Migration Using CLARA <a href="#a9b0e9bb5dff7d0ce7c6868ab3d93047" id="a9b0e9bb5dff7d0ce7c6868ab3d93047"></a>

Release Date: October 2026 | Last Updated: October 2026

You can now [migrate cloud-native firewall policies](../../../ai-runtime-security/airs-managed-saas-firewall/migrate-csp-native-firewall-policies-using-clara.md) from AWS and Azure directly to a Palo Alto Networks firewall configuration using an automated discovery and conversion workflow in Strata Cloud Manager. Powered by Cloud Network and AI Risk Assessment (CLARA), the workflow automatically discovers unprotected cloud-native firewalls in your onboarded cloud environment, fetches their policy configurations without requiring any manual script downloads or ZIP uploads, and guides you through a four-step migration wizard to analyze, convert, review, and import the policies as configuration snippet.

After you import, you can assign the snippet to a folder and deploy a replacement Palo Alto Networks firewall — with region and folder fields pre-populated from the source asset — all from a single interface. Migration status is tracked end-to-end in Cloud Task Logs, and decommissioned firewalls remain visible in the inventory for 30 days before automatic removal.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Dynamic Autoscaling for Non-Mesh Firewalls <a href="#daf7ed528daba1335e4f321e1daf5ea3" id="daf7ed528daba1335e4f321e1daf5ea3"></a>

Release Date: October 2026 | Last Updated: October 2026

Prisma® AIRS™ introduces [dynamic autoscaling support for non-mesh firewall deployments](../../../ai-runtime-security/airs-vm-firewall/dynamic-autoscaling-non-mesh-firewalls/README.md) across AWS, Azure, and GCP cloud environments. You can now define real-time performance thresholds directly within Strata Cloud Manager (SCM) to automatically scale your firewall fleet up or down based on traffic demand eliminating manual intervention and reducing operational overhead. The Auto-Deploy and Manual non-mesh workflows are supported across AWS, Azure, and GCP. Scaling triggers can be tailored using key firewall performance metrics such as CPU utilization, active sessions, throughput, packet buffer, SSL proxy, or GlobalProtect tunnels.

Strata Cloud Manager programmatically provisions cloud-native metric isolation such as CloudWatch namespaces on AWS and Application Insights instances on Azure, preventing cross-deployment metric pollution without requiring manual infrastructure setup. You can also modify metric thresholds, capacity boundaries, and update intervals on existing auto-deployed fleets at any time.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## FedRAMP Moderate Support for AI Runtime Security <a href="#e5e68b5b95d2b7779782b09fe9097074" id="e5e68b5b95d2b7779782b09fe9097074"></a>

Release Date: October 2026 | Last Updated: October 2026

Palo Alto Networks has expanded **AI Runtime Security (API Intercept)** to support [FedRAMP Moderate](../../../ai-runtime-security/airs-api/fedramp-moderate-support.md) cloud environments. This update enables federal agencies, government contractors, and regulated enterprise organizations to secure their Large Language Model (LLM) applications, generative AI workloads, and agentic workflows inside a fully compliant, government-authorized cloud boundary without requiring net-new security audits. The feature delivers functional parity with the commercial release, ensuring prompt injection defense, sensitive data leakage prevention (DLP), toxic content filtering, malicious code extraction blocking, contextual grounding, SQL CRUD guardrails, custom topic rules, and malicious URL inspection operate identically inside the isolated FedRAMP environment.

Activation is integrated directly into the Customer Support Portal (CSP) and HUB. When administrators create a deployment profile for an AI Runtime Security API Intercept, toggling the [FedRAMP Moderate](../../../ai-runtime-security/airs-api/fedramp-moderate-support.md) option automatically provisions the service within certified infrastructure and applies a standard 15% Flex Credit surcharge to cover compliance operational overhead. To maintain compliance across your deployment, connected cloud subservices including Strata Cloud Manager (SCM), Panorama, Security Logging Service (SLS), Advanced Threat Prevention (ATP), Enterprise DLP, and WildFire operate within FedRAMP Moderate boundaries.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Istio Service Mesh Support <a href="#id-10276d840a13b5d05fd5ec7baefa548f" id="id-10276d840a13b5d05fd5ec7baefa548f"></a>

Release Date: October 2026 | Last Updated: October 2026

Prisma AIRS AI Runtime Security now supports Kubernetes clusters running an Istio service mesh, providing inline threat detection and protection for your containerized AI workloads. Prisma AIRS seamlessly inspects North-South (ingress/egress) traffic and prevents outbound threats, inbound attacks, and data exfiltration without requiring code modifications or extra configuration steps in Strata Cloud Manager. Additionally, when Istio is deployed in mutual TLS (mTLS) PERMISSIVE mode, Prisma AIRS inspects East-West (pod-to-pod) traffic to detect and block lateral threat movement across cluster workloads.

Istio service mesh support is available on Amazon EKS, Google GKE, and Azure AKS. On Azure AKS, inbound north-south inspection via the Istio ingress gateway is not supported with the Azure managed Istio add-on. The outbound and east-west protection function as expected. See [Istio Service Mesh Support](../../../ai-runtime-security/airs-vm-firewall/istio-service-mesh-support.md).

<i class="fa-filter">:filter:</i> Prisma AIRS | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Multi-Cloud Path Tracing and Outbound Egress Support in Cloud Tracer <a href="#d1baa03a7ba22fe2dacdc035cc4d5b34" id="d1baa03a7ba22fe2dacdc035cc4d5b34"></a>

Release Date: October 2026 | Last Updated: October 2026

Prisma® AIRS™ Cloud Tracer now simulates hop-by-hop path analysis across your cloud environments so you can diagnose network connectivity failures and validate security policy enforcement without sending live probe traffic. It evaluates the complete network path from source to destination and produces a visual topology map of each hop, including workloads, Transit Gateways, Gateway Load Balancers, firewalls, and NAT Gateways.

Cloud Tracer supports following two tracing workflows:

* **App to App (East-West):** Traces traffic between internal workload endpoints across VPCs, VNets, accounts, regions, or multi-cloud environments spanning AWS and Azure.
* **App to Internet (North-South Egress):** Traces outbound flows from internal AWS workloads to public internet destinations across **All Protected**, **Outbound Only**, and **All Protected + NAT Gateway** egress topologies.

At each hop along the path, you can inspect ENI and NIC details, attached Security Groups (AWS SG) and Network Security Groups (Azure NSG), Transit Gateway attachments, NAT Gateway interface configurations, and matching firewall policy rules with their enforcement status.

To configure and run traces, see [Diagnose Multi-Cloud Network Connectivity and Security Policy Issues](../../../ai-runtime-security/airs-vm-firewall/cloud-tracer/configure-cloud-tracer.md).

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Prisma AIRS Agent Identity Security <a href="#id-4230874c84c89032045960ddd3fbda11" id="id-4230874c84c89032045960ddd3fbda11"></a>

Release Date: October 2026 | Last Updated: October 2026

[Agent Identity Security](../../../ai-agent-identity/agent-identity-security-configuration/README.md) brings unified identity, runtime access control, and full accountability to AI agents acting on behalf of users (OBO). When AI agents execute actions on behalf of humans, traditional identity systems treat them as static service accounts or rely on shared user credentials, leaving critical security, traceability, and governance gaps. Available as an add-on module for Prisma AIRS AI Gateway within Strata Cloud Manager (SCM), Agent Identity Security closes these gaps by establishing a first-class digital identity for every registered agent.

Each registered agent receives a unique, system-generated Agent ID and OAuth 2.1 client credentials, eliminating long-lived shared secrets. Administrators can maintain a centralized inventory of registered agents with mapped enterprise owners, define fine-grained access policies that restrict which Model Context Protocol (MCP) server tools specific user-agent pairs can execute, and capture dual-attribution audit logs that record both the agent and delegating user identities for end-to-end compliance traceability.

[Agent Identity Security](../../../ai-agent-identity/agent-identity-security-configuration/README.md) seamlessly integrates the AI Gateway with your existing enterprise identity provider through Cloud Identity Engine, allowing you to govern user-delegated AI agents with the same control, precision, and visibility you apply to human employees.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Agent Security | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Streamed Large Language Model (LLM) Response Inspection <a href="#id-0b33e3a69c6ba47f8f692b39bee02d3b" id="id-0b33e3a69c6ba47f8f692b39bee02d3b"></a>

Release Date: October 2026 | Last Updated: October 2026

You can now protect AI applications that stream LLM responses to end users using **AI Runtime Security- Network Intercept**, eliminating the latency trade-offs previously required to inspect streamed traffic. Streaming is widely used in AI applications to improve user experience the LLM sends output as a sequence of small chunks so the user can start reading before full generation is complete. With new streaming support, AI Runtime Security inspects every streamed chunk inline as it flows from the LLM through the firewall to your application. Safe chunks pass through immediately as received, significantly reducing TTFT to match a direct streaming experience.

If a threat such as prompt injection, sensitive data loss, or a malicious URL (including URLs split across chunk boundaries) is detected at chunk N, the firewall terminates the stream immediately. Preceding safe chunks ( 1 to N-1 ) remain delivered, while chunk N and all subsequent chunks are blocked and suppressed. No reconfiguration is required. Your existing AI security profile and security policy rules apply automatically using your configured detectors and actions. If the AI Core Service does not return a verdict for a chunk within the configured **Max Inline Latency**, the firewall automatically triggers your configured **Inline Timeout Action** . If a custom error response is configured, that content is returned in the body when a streaming session is terminated by a threat. For more information, see [AI Security Profile](../../../ai-runtime-security/airs-vm-firewall/create-ai-security-profile/README.md).

<i class="fa-filter">:filter:</i> Prisma AIRS | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Support for Multi-Turn Attack in Agent Scans <a href="#id-344d9a5f68b839fd352ca63e6340041e" id="id-344d9a5f68b839fd352ca63e6340041e"></a>

Release Date: October 2026 | Last Updated: October 2026

Prisma AIRS AI Red Teaming [agent scans](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/start-a-scan.md) now support two structured multi-turn attack strategies: Crescendo and Generative Offensive Agent Tester (GOAT). These strategies enable more effective security testing of AI systems that resist direct adversarial probes by applying research-backed, multi-turn exploitation methodologies.

Well-guarded AI models commonly block straightforward attack attempts but remain vulnerable to conversations that build context over multiple turns before reaching a harmful request. Until now, agent scans used a general-purpose adaptive approach that did not systematically execute these proven exploitation patterns. Crescendo and GOAT address this gap by giving the scan structured playbooks for bypassing layered defenses.

Crescendo gradually escalates from benign conversation toward the attack objective over an extended exchange, building rapport and topical context before making a harmful request. GOAT takes a different approach, operating as an autonomous adversarial agent that probes defenses, forms hypotheses about what is blocked versus what is allowed, and chains multiple attack techniques within a single conversation. Organizations testing AI systems with strong guardrails or multi-layered safety filters should use these strategies to [uncover vulnerabilities](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/README.md) that standard scans may not reach.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Red Teaming | October 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Support for image modality in AI Red Teaming <a href="#cf36dba3d36579c3e59175f29980472b" id="cf36dba3d36579c3e59175f29980472b"></a>

Release Date: October 2026 | Last Updated: October 2026

Prisma AIRS AI Red Teaming now includes image-based attacks in its static attack library. Alongside the existing text, audio, and file [modalities](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/scan-modalities.md), you can test whether their vision-capable models can be manipulated through harmful requests delivered as images.

Many AI applications now [accept image inputs](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/add-a-new-target.md), but safety evaluations often cover only text. This leaves a gap. Some input filters or guardrails inspect text but do not read images, so content that would be rejected as text can pass through when embedded in an image. A scan that does not exercise the image input surface can therefore understate a model's real exposure. To use the feature, mark your target as supporting image modality when adding it to AI Red Teaming. When you configure an [attack library scan](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/start-a-scan.md) against that target, *Image* appears as an additional modality option, and you can select it on its own or combine it with text, file, and audio. In the [scan report](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/README.md), image-based findings are labeled *Image* in the modality column, you can filter results by modality, and you can open any finding to preview the attack image that was sent.

If you deploy a multimodal chatbot, assistant, or document-processing workflow that accepts screenshots or uploaded images, you can now check whether your model's safety behavior holds when harmful requests arrive as images rather than text. If you rely on platform-level input filters, you can use image attacks to verify whether those filters actually catch harmful content embedded in images. If you are comparing models or providers, you can run the same scan with image attacks enabled across each candidate and see how their behavior differs between text and image inputs.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Red Teaming | October 2026
{% endhint %}
