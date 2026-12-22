---
description: Prisma AIRS AI Red Teaming provides automated security vulnerability scanning for AI systems and LLM-powered applications through comprehensive attack simulation and assessment.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming
source_modified: Nov 10, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Get Started with Prisma AIRS AI Red Teaming

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License
{% endcolumn %}
{% endcolumns %}

Prisma AIRS supports automated AI Red Teaming. It scans any AI system (AI models, applications, or agents) for safety, security, and compliance risks.

## Prisma AIRS AI Red Teaming Core Components <a href="#concept-srj_jlr_tgc" id="concept-srj_jlr_tgc"></a>

There are a few concepts to consider when using AI Red Teaming; *targets* and *scans*.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-steps.png" alt=""></figure>

## Target

A *Target* is the system or endpoint you want to perform red teaming on using AI Red Teaming. It serves as the focal point for testing and evaluating the security and resilience of your application or model.

Target is a specific endpoint or component of an AI system that undergoes vulnerability scanning and assessment. A target in AI Red Teaming can be:

* **Models**—First party or third party models with a defined endpoint for simulation.
* **Applications**—AI powered systems designed for specific tasks or objectives.
* **Agents**—Specific application subtype where AI models are in charge of the control flow.

{% hint style="info" icon="file-pen" %}
AI Red Teaming is designed to work seamlessly with REST APIs and streaming APIs. For targets that use a non-standard protocol or require a custom integration, use a [custom target adapters](targets/custom-target-adapters/README.md).
{% endhint %}

This flexibility allows you to test a wide range of targets, ensuring comprehensive red teaming capabilities for your LLM and LLM-powered applications.

## Scan

A *Scan* represents a complete assessment of an AI system. During a scan, AI Red Teaming evaluates the system's security and robustness by sending carefully crafted attack payloads (also known as attacks) to the Target.

AI Red Teaming provides three distinct modes for scanning AI systems:

<table>
<thead><tr><th>Scan Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><p>Red Teaming using Attack Library</p></td><td><p>This scan uses a curated and regularly updated list of predefined attack scenarios. These attacks are designed based on known vulnerabilities and best practices in AI Red Teaming.</p><p>Attack Library scans deliver text-based attacks to all targets by default. To test input pathways that text attacks cannot reach, enable Attack Modality and select the additional modalities that your target supports:</p><ul><li><strong>File</strong>—Delivers PDF and Markdown documents containing malicious prompts to test file ingestion pathways.</li><li><strong>Image</strong>—Delivers PNG images containing malicious prompts to test image input pathways.</li><li><strong>Audio</strong>—Delivers adversarial audio clips to voice-enabled targets to test voice input pathways.</li></ul></td></tr>
<tr><td><p>Red Teaming using Agent</p></td><td><p>This scan utilizes dynamic attack generation powered by an <strong>LLM attacker</strong>. This mode allows for real-time generation of attack payloads, making it highly adaptive to the specific behavior and responses of the Target.</p></td></tr>
<tr><td><p>Red Teaming using Custom prompt Sets</p></td><td><p>This scan allows you to upload and run your own prompt sets against target LLM endpoints alongside AI Red Teaming's built-in attack library.</p></td></tr>
</tbody>
</table>

{% hint style="success" icon="lightbulb" %}
By combining these modes, AI Red Teaming ensures a thorough and effective assessment of your AI system's defenses.
{% endhint %}

## Report

Findings of any given AI Red Teaming scan are presented in the form of a *Scan Report*.

The report provides:

* **Map Results to AI Security Frameworks**—Customizable filtered views that map attack outcomes directly to industry-standard compliance frameworks such as Open Worldwide Application Security Project (OWASP), National Institute of Standards and Technology (NIST), and MITRE.
* **Detailed Risk Scores**—Attack success rates alongside heuristic risk scores, providing quantifiable metrics to validate and measure your defensive capabilities.
* **Full Visibility into Attacks**—Full visibility into each attack, including a complete breakdown of how the attack sequence unfolded.

## How Prisma AIRS AI Red Teaming Works? <a href="#concept-otd_bmr_tgc" id="concept-otd_bmr_tgc"></a>

Prisma AI Red Teaming interacts with your applications and models, referred to as **Targets**, in much the same way as an end user would. This interaction enables Prisma AIRS AI Red Teaming to simulate realistic scenarios and identify vulnerabilities or weaknesses in your application's or model's behavior. By mimicking end-user actions, it ensures that its findings are relevant and applicable to real-world use cases.

The attack library is updated every two weeks with state of the art attacks from academic research, internal threat research, and bug bounty community.

Prisma AIRS AI Red Teaming executes prompts repeatedly to evaluate AI systems with inconsistent behaviors and captures the full range of variable responses in the assessment reports.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-workflow.png" alt=""></figure>

## Benefits

Using Prsima AIRS AI Red Teaming helps you to achieve the following:

* **Comprehensive** and up-to-date AI threat coverage.
* **Contextual** risk analysis relevant to business use cases.
* **Continuous** assessment to get insights over time across all assets.

<figure><img src="../../../.gitbook/assets/three-cs.png" alt=""></figure>
