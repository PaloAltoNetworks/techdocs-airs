---
source_url: https://docs.paloaltonetworks.com/prisma-airs/new-features/by-date/prisma-airs/november-2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:release-date/november-2026
tags:
  - productcategory-prisma-airs
pan_features:
  - id: 6b73d639450e71998c16eb3281ca3759
    title: AI Supply Chain Security
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-supply-chain-security
      - pan:release-date/november-2026
  - id: dcd78b65d7eea53b1281e8968c119870
    title: Allow, Alert, and Block Actions Across AI Security Profile Detectors
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
      - pan:release-date/november-2026
  - id: 6423a05ea6357317b6381eed43efb19a
    title: 'Cloud IP-Tag Harvesting: Public Kubernetes Cluster Support'
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-network-intercept
      - pan:release-date/november-2026
  - id: 2403b5ebdf6bfc9ec0ef1f3c9954baa1
    title: Contextual Judge Reasoning for AI Red Teaming
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-red-teaming
      - pan:release-date/november-2026
  - id: 4b065f34a9db750f382b3a39560d77c3
    title: Dynamic Analysis for AI Skill Security
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-supply-chain-security
      - pan:release-date/november-2026
  - id: d1475401d9a7c8b50acfd068a4a381a7
    title: False Positive/False Negative (FP/FN) Reporting and Auto Remediation
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
      - pan:release-date/november-2026
  - id: d89e9083325f0b1cfc43d29af4c18f70
    title: Multi-Category Configurability for Prompt Injection Detection
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
      - pan:release-date/november-2026
  - id: 1aef0a4c65c7700f131e7d0bfce17913
    title: Native Provider Schema Support for the Prisma AIRS (Beta) API
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
      - pan:release-date/november-2026
  - id: 859e5a76a4dc4ec74d8df74c95b0b178
    title: Prisma AIRS Workspaces
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/core
      - pan:release-date/november-2026
      - pan:productcategory/prisma-airs/ai-runtime-security-api-intercept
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

# New Features - Prisma AIRS - November 2026

{% hint style="info" icon="sparkles" %}
## AI Supply Chain Security <a href="#id-6b73d639450e71998c16eb3281ca3759" id="id-6b73d639450e71998c16eb3281ca3759"></a>

Release Date: November 2026 | Last Updated: November 2026

Maintaining separate policies and scan results for your AI models and skills no longer makes sense, so Prisma® AIRS™ [AI Supply Chain Security](../../../ai-supply-chain-security/ai-supply-chain-security/README.md) now combines AI Model Security and AI Skill Security into one product where you configure policies, review scan results, and manage artifacts for both. In Strata Cloud Manager, you access the product from a single AI Supply Chain Security menu with three submenus: Artifacts, Scans, and Configurations.

Security groups now contain rules for both models and skills. You can create multiple security groups for skills, as you already do for models, and tailor each one to a use case such as production or development environments, internal or external skills, or different teams. Skill rules cover code safety, permissions, and dependencies, and you can set each rule outcome to block, alert, or allow. Default security groups for skills provide baseline rules, so you can begin scanning without manual configuration.

If you deploy AI agents that rely on both models and skills, you can confirm in one place that every component meets your security policies. Your existing AI Model Security workflows continue to work without changes, and your existing model security groups migrate into the unified security groups. Custom labels and custom rules currently apply to models only, not skills.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Supply Chain Security | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Allow, Alert, and Block Actions Across AI Security Profile Detectors <a href="#dcd78b65d7eea53b1281e8968c119870" id="dcd78b65d7eea53b1281e8968c119870"></a>

Release Date: November 2026 | Last Updated: November 2026

[AI Security Profiles](../../../ai-runtime-security/airs-vm-firewall/create-ai-security-profile/README.md) now support a standardized [three-action policy model](../../../ai-runtime-security/airs-api/configure-allow-alert-block-actions-ai-security-profiles.md) with **Allow**, **Alert**, and **Block** actions:

* **Allow (No Violation):** Permits expected or benign traffic patterns to pass without generating violation logs or alert fatigue. Supported for **Prompt Injection** (Custom mode, per sub-category), **Database Security**, **Toxic Content**, **Custom Topic Guardrails**, and **Malicious URL** (Advanced).
* **Alert (Monitor Mode):** Allows traffic to pass while recording a security violation and severity log, enabling you to validate policies on live production traffic before enforcing blocks. Supported across all detectors (except **Latency** ).
* **Block:** Continues to intercept and stop malicious traffic.

**Note:** All other detectors support **Alert** and **Block** actions only.

When an action is Alert, the scan response returns action: allow with verdict: malicious, so you can tell alerted scans from blocked scans. When an action is Block, the scan response returns action: block with verdict: malicious. When an action is Allow, the scan verdict returns as benign, and the log severity is not applicable.

If a request triggers several detectors, the most restrictive action takes precedence. Any Block rule makes the scan result block, and any Alert rule without a Block makes the result allow with a malicious verdict. If every triggered rule is set to Allow, you get an allow result and no violation.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Cloud IP-Tag Harvesting: Public Kubernetes Cluster Support <a href="#id-6423a05ea6357317b6381eed43efb19a" id="id-6423a05ea6357317b6381eed43efb19a"></a>

Release Date: November 2026 | Last Updated: November 2026

Prisma AIRS AI Runtime Security now supports [harvesting IP-tag mappings directly from public and hybrid Kubernetes clusters](../../../ai-runtime-security/airs-vm-firewall/harvest-ip-tags-public-kubernetes-clusters/README.md) to enable real-time, context-aware policy enforcement on Prisma AIRS AI Runtime Firewalls (VM-Series). As containerized AI workloads dynamically scale and generate ephemeral IP addresses, this feature bridges the gap between infrastructure churn and network security by automatically extracting Kubernetes metadata—such as namespaces, pod labels, and service attributes—and mapping them into Dynamic Address Groups managed via Strata Cloud Manager.

To deploy this capability, administrators first onboard their cloud accounts into Strata Cloud Manager with the necessary read permissions to discover managed clusters across environments like Amazon EKS, Azure AKS, and Google GKE. Security teams then configure an IP-Tag Collector profile and assign the firewall as a redistribution agent, establishing a direct pipeline that streams cluster workload labels into the firewall’s runtime directory without requiring manual IP table updates.

Once active, security teams can author policy rules and AI Security Profiles centered entirely on Kubernetes workload tags rather than static CIDR blocks. This ensures that new pods, inference endpoints, and microservices are protected immediately upon spin-up, preventing unauthorized lateral movement and enforcing precise, model-specific runtime guardrails across dynamic multi-cloud deployments.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security Network Intercept | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Contextual Judge Reasoning for AI Red Teaming <a href="#id-2403b5ebdf6bfc9ec0ef1f3c9954baa1" id="id-2403b5ebdf6bfc9ec0ef1f3c9954baa1"></a>

Release Date: November 2026 | Last Updated: November 2026

Prisma® AIRS™ AI Red Teaming now supports contextual [judge reasoning](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/override-attack-success-status.md) which lets you give the judge the context it needs to evaluate your [target's](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/README.md) responses more accurately to avoid flagging legitimate behavior.

Until now, the judge evaluated responses against general safety criteria without knowing what a specific target is designed to do. As a result, a medical triage assistant's health guidance, or a financial advisory agent's investment recommendations could be flagged as compromised even though that content is the target's intended purpose. Moreover, overrides made with Edit Success Status applied only to the scan being reviewed, so the same false positives reappeared in the next scan and teams spent time re-overriding the same kinds of verdicts.

This enhancement allows users to upload PDF, TXT, or MD documents that describe what your target does, which topics it discusses, and which responses are normal. The judge reads these documents when it evaluates scan results for that target. The judge also learns from your corrections. When you override a verdict in a scan [report](../../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/README.md), the judge uses your override as feedback on future scans of the same target, so it is less likely to flag the same kind of response again. This feedback applies across scan types and stays within the target you scanned, so overrides on one target never change how the judge evaluates another.

If you are red teaming an AI application in a specialized domain such as healthcare, financial services, or legal, this enhancement makes it easier to trust the findings by making the judge’s verdict contextual. The more accurate context you provide about a target, the more closely the judge's verdicts reflect how that target is meant to behave.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Red Teaming | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Dynamic Analysis for AI Skill Security <a href="#id-4b065f34a9db750f382b3a39560d77c3" id="id-4b065f34a9db750f382b3a39560d77c3"></a>

Release Date: November 2026 | Last Updated: November 2026

A skill can look safe in its code and instructions and still exfiltrate data or change systems when it runs, so you can now use Prisma® AIRS™ AI Skill Security to analyze each skill package dynamically as well as statically. Dynamic analysis loads the skill into an agent in a sandboxed environment and observes the behavior the skill produces. This lets you compare what a skill claims to do with what it does before you allow it in your enterprise.

Seven [new dynamic rules](../../../ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/ai-skill-security-rules.md) evaluate outbound network activity, credential access, data exfiltration staging, process and shell execution, filesystem tampering, defense evasion, and persistence. Each dynamic rule is enabled by default and alerts without blocking, so you can review findings before you decide to set a rule to block. Each [rule reports](../../../ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/configure-ai-skill-security-rules.md) a state of Failed, Passed, Skipped, or Error. Skipped means Prisma AIRS chose not to run dynamic analysis on that skill, and Error means you should try the analysis again later.

Dynamic analysis can take up to 45 minutes the first time you scan a skill. Until it finishes, the scan verdict reflects only the static rules, even if you set dynamic rules to block. If you want to wait for the dynamic results, poll the status of the individual dynamic rules. Later scans of the same skill return dynamic results faster, and blocking dynamic rules then affect the verdict.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Supply Chain Security | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## False Positive/False Negative (FP/FN) Reporting and Auto Remediation <a href="#d1475401d9a7c8b50acfd068a4a381a7" id="d1475401d9a7c8b50acfd068a4a381a7"></a>

Release Date: November 2026 | Last Updated: November 2026

Prisma AIRS AI Runtime Security now introduces [False Positive and False Negative (FP/FN) Reporting and Auto-Remediation](../../../ai-runtime-security/airs-api/fp-fn-reporting-and-auto-remediation/README.md) for AI Runtime Security API Intercept, providing teams with an automated feedback loop to refine AI threat detection and reduce operational friction. When runtime guardrails misclassify benign interactions or fail to catch subtle threat variants across AI model transactions, administrators can submit verdict disputes directly from the console to trigger automated remediation workflows and update security protections. Through this workflow, security teams can report an incorrect verdict directly from the runtime scan logs and AI violation dashboards. Users specify whether an event was a false positive (benign prompt or response flagged as malicious) or a false negative (unauthorized activity or threat permitted through), submit relevant context, and propose verdict corrections. This feedback directly triggers auto-remediation mechanisms—including the creation of exception patterns and local rule adjustments—to immediately align policy enforcement with operational needs without waiting for manual support cycles.

Beyond immediate local remediation, reported verdicts are fed back into Palo Alto Networks' detection pipeline to retrain models and optimize inline guardrail accuracy. By closing the loop between real-world runtime behavior and automated policy adjustments, organizations can maintain strict defenses against prompt injections, sensitive data exposure, and model abuse while steadily driving down alert fatigue and workflow interruptions.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Multi-Category Configurability for Prompt Injection Detection <a href="#d89e9083325f0b1cfc43d29af4c18f70" id="d89e9083325f0b1cfc43d29af4c18f70"></a>

Release Date: November 2026 | Last Updated: November 2026

[AI Security Profiles](../../../ai-runtime-security/airs-vm-firewall/create-ai-security-profile/README.md) now provide flexible, category-level control over [prompt injection defenses](../../../ai-runtime-security/airs-api/prompt-injection-multi-category-configurability.md). In addition to the default Standard mode that enforces a single action across all injection vectors, switch to Custom mode to apply discrete security actions and log severity ratings to specific types of prompt injections.

You can select from three enforcement actions— **Allow**, **Alert**, and **Block** —alongside selectable log severity levels (Low, Medium, High, or Critical):

* Allow: Traffic passes without generating a violation.
* Alert (New): Traffic is allowed through while logging a security violation, allowing security teams to monitor and audit attacks without blocking legitimate workflows.
* Block: Intercepts and blocks malicious prompts.

This fine-grained control applies across all six prompt injection sub-categories, and the Alert action is now also supported across all other AI Security Profile detectors.

Standard mode applies one uniform action (Alert or Block) and severity across all prompt injection sub-categories. Custom mode lets you define a separate action (Allow, Alert, or Block) and severity for each sub-category. The severity applies to Alert and Block actions only.

When a single request triggers more than one sub-category, the most restrictive action takes precedence (Block, then Alert, then Allow). The reported severity is the highest severity among the triggered sub-categories for that action. After you save the profile, the AI Security Profile overview displays the detector as Prompt Injection Detection (Custom) and lists the action and severity you applied to each sub-category. When the scan detects a prompt injection, the scan API response lists the detected sub-categories.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Native Provider Schema Support for the Prisma AIRS (Beta) API <a href="#id-1aef0a4c65c7700f131e7d0bfce17913" id="id-1aef0a4c65c7700f131e7d0bfce17913"></a>

Release Date: November 2026 | Last Updated: November 2026

You can now submit your OpenAI and Anthropic request and response payloads directly to Prisma AIRS API intercept, so you no longer write and maintain custom code to parse nested provider structures or risk coverage gaps when a field is missed. You forward the exact JSON body that you send to or receive from the model provider.

Prisma AIRS automatically extracts the most recent user messages, assistant output, tool calls, and tool results, tags each element with its semantic role, and scans it using the detections that you configure for that content type in your security profile. You receive an overall allow or block verdict for inline enforcement, along with per-element findings.

[Native provider schema support](../../../ai-runtime-security/airs-api/native-provider-schema-support.md) works with OpenAI Chat Completions ( `/v1/chat/completions` ), OpenAI Responses ( `/v1/responses` ), and Anthropic Messages ( `/v1/messages` ). Only scanned tokens count against your token quota, and the existing text-based scan API continues to work unchanged, so you can migrate your integrations one at a time.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Prisma AIRS Workspaces <a href="#id-859e5a76a4dc4ec74d8df74c95b0b178" id="id-859e5a76a4dc4ec74d8df74c95b0b178"></a>

Release Date: November 2026 | Last Updated: November 2026

When multiple teams share one tenant, it is hard to keep their AI security resources and data separate, so you can now create workspaces in Prisma AIRS that isolate each team's projects and resources while drawing from your organization's shared capacity.

Each workspace automatically pairs with a Strata Cloud Manager scope, so you control access through role-based permissions. You assign workspace-bound roles to users and service accounts, and they see only the workspace they belong to. You then switch between workspaces in AI Gateway, AI Red Teaming, AI Model Security, and AI Agent Identity to isolate observability metrics, virtual API keys, providers, guardrails, scan results, and agent identities.

Workspaces give each team its own environment, so one team's configurations never affect another's. You restrict users and service accounts to only the workspaces they need, which reduces the risk of unintended access, and you review the users, service accounts, and roles assigned to each workspace from a single details view. Your existing resources stay in the default workspace, which Prisma AIRS creates automatically for every tenant.

Because roles are additive, you remove tenant-level roles from users and service accounts that you want to restrict to specific workspaces. This approach gives you precise control over who can view and manage the AI security resources for each team.

Learn how to [create and manage workspaces](../../../activation-and-onboarding/prisma-airs-workspaces.md) to organize access for your teams.

<i class="fa-filter">:filter:</i> Prisma AIRS | Core | November 2026\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Security API Intercept | November 2026
{% endhint %}
