---
description: AI Model Security is an application designed to ensure that your internal and external AI models meet rigorous security standards.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models
source_modified: Tue Sep 01 00:57:11 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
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

# Secure Your AI Models with AI Model Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Model Security License
{% endcolumn %}
{% endcolumns %}

## What is AI Model Security? <a href="#what-is-guardian" id="what-is-guardian"></a>

AI Model Security is an enterprise application designed to enforce comprehensive security standards for both internal and external machine learning models deployed in production environments. The application addresses a critical gap in organizational security practices where machine learning models, despite their significant impact on business operations, often lack the rigorous security validation that is standard for other data inputs and systems.

In most enterprise environments, traditional data inputs such as PDF files undergo extensive security scrutiny before processing, yet machine learning models that drive critical business decisions frequently bypass equivalent security measures. This disparity creates substantial operational risk, as compromised or inadequately validated models can impact business logic, data integrity, and decision-making processes. AI Model Security solves this problem by providing comprehensive model validation through automated security assessments, multi-source support for both internally developed and third-party models, and proactive identification and remediation of model-related security vulnerabilities.

By implementing AI Model Security, organizations can establish consistent security standards across all ML model deployments, significantly reducing operational risk from unvalidated or compromised models. It enables secure adoption of third-party ML solutions while maintaining organizational security rules and industry compliance standards. Additionally, it provides comprehensive audit trails and compliance reporting capabilities, ensuring that AI Model Security assessments meet regulatory requirements and internal governance standards.

## What is a Model? <a href="#concept-nfb_lqx_ygc" id="concept-nfb_lqx_ygc"></a>

A Model represents a complete set of files necessary to execute one fundamental inference operation. The Model follows this organizational structure:

* **Source**—Where the AI model lives.
* **Model**—Logical entity (like "sentiment-analyzer").
* **ModelVersion**—Specific AI model version (like "v1.2.3").
* **Files**—Artifacts of that AI model version.

Models are the foundational asset of AI/ML workloads and already power many of your key systems in use today. AI model security focuses on securing your models against threats like:

* **Deserialization Threats**: Protecting your models from executing malicious and unknown code at load time.
* **Neural Backdoors**: Detecting Manchurian Candidate like models.
* **Runtime Threats**: Protecting your models from executing malicious and unknown code at inference time.
* **Invalid Licenses**: Ensuring that your models are not using invalid licenses.
* **Insecure Formats**: Ensuring that your models use formats that help prevent threats.

## Impact of Model Vulnerabilities <a href="#concept-af4_cs4_tgc" id="concept-af4_cs4_tgc"></a>

Models can execute arbitrary code and existing tooling is not checking that for you. Models have been found at the root of cloud take over attacks, and can be used to exfiltrate data, or even to execute ransomware attacks. The sensitivity of the data that models are trained on and exposed to at inference time makes them a prime target for attackers.

## AI Model Security Core Components <a href="#concept-m35_plj_wgc" id="concept-m35_plj_wgc"></a>

AI Model Security enables you to have flexible controls to secure, validate, and manage AI models across different sources through *Security Groups*, *Sources*, *Rules*, and *Scans*.

AI Model Security delivers a comprehensive framework to establish and enforce security standards for AI models across your organization. Unlike traditional security tools that simply scan for malware, AI Model Security recognizes that AI models require more nuanced security considerations that incorporate license validation, file format verification, and context-specific security checks based on the teams and environments using the models.

The AI Model Security approach moves beyond the simplified first-party versus third-party model distinction to provide granular security controls that scale with enterprise needs. This approach centers around four key components: *Security Groups*, *Sources*, *Rules*, and *Scans*.

<table>
<thead><tr><th width="97">Entity</th><th width="512">Description</th><th width="157">Examples</th></tr></thead>
<tbody>
<tr><td>Security Groups</td><td>Serve as the foundation of your AI Model Security posture, allowing you to combine specific rules and requirements for models from a particular source.</td><td><ul><li>HuggingFace-Research</li><li>S3-Production</li><li>Partner-S3-Audit</li></ul></td></tr>
<tr><td>Source</td><td>Each Security Group is assigned to a specific <em>Source</em>, which represents where model artifacts reside, such as Hugging Face for external models or Local Storage and Object Storage for internal models. The source designation is crucial as it provides metadata that powers specific security rules applicable to models from that source.</td><td><ul><li>Hugging Face</li><li>S3</li><li>Local Disk</li></ul></td></tr>
<tr><td>Rules</td><td>Within each Security Group, you configure <em>Rules</em> that define the specific evaluations performed on models. Rules can verify proper licensing, check for approved file formats, scan for malicious code, and detect architectural backdoors. Each Rule can be enabled or disabled and configured as blocking or non-blocking, giving you precise control over which security issues prevent model usage versus those that simply generate warnings.</td><td><ul><li>License Existence Check</li><li>Serialization Format Safety</li><li>Author Verification</li><li>Malicious Backdoor Detection</li></ul></td></tr>
<tr><td>Scan</td><td><p>When models are evaluated against these Rules, a <em>Scan</em> is performed, documenting the verdict across all rules. These Scans create an audit trail of security evaluations and serve as decision points to either promote secure models forward or block potentially threatening ones early in your workflow.</p><p>Here's what a typical scan will look like:</p><p><img src="../../.gitbook/assets/scan-example.png" alt=""></p></td><td>Scan of fraud-detector:v2.1.0 using S3-Production group</td></tr>
</tbody>
</table>

AI Model Security leverages rules to help organizations establish sophisticated, scalable security frameworks tailored to their specific requirements. This flexible approach enables teams to enforce strict blocking mechanisms for high-severity threats while maintaining non-disruptive alerting for compliance monitoring—allowing security teams to effectively manage risk without hindering developer productivity. The result delivers dual benefits: end users gain confident access to vetted models through a seamless experience, while security teams receive comprehensive protection for their AI/ML infrastructure.

To implement AI Model Security effectively, you'll typically need at least two Security Groups: one for external models using Hugging Face as a Source, and another for internal models using Local or Object Storage Sources. This separation allows you to apply appropriate security standards based on the origin and intended use of models across your organization.

<figure><img src="../../.gitbook/assets/vulnerability-detection.png" alt=""></figure>
