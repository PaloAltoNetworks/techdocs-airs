---
description: 'Use Prisma AIRS AI Runtime: API intercept to embed Prisma AIRS Security-as-Code in your applications.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/ai-runtime-security-api-intercept-overview
source_modified: Nov 20, 2026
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

# Prisma AIRS AI Runtime: API Intercept Overview

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Security-in-Code with Prisma AIRS AI Runtime: API intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

Prisma AIRS AI Runtime: API intercept is a threat detection service designed to secure AI applications. It helps discover and protect applications using REST APIs by embedding **Security-as-Code** directly into source code.

The **Scan API service** scans prompts and models responses to identify potential threats and provides actionable recommendations.

The APIs protect your AI models, applications, and datasets by programmatically scanning prompts and models for threats, enabling robust protection across public and private models with model-agnostic functionality. Its model-agnostic design ensures seamless integration with any AI model, regardless of its architecture or framework. This enables consistent security across diverse AI models without any model-specific customization.

You can use this API in your application to send prompts or model responses and receive a threat assessment, along with the recommended actions based on your API security profile.

For information on using the APIs, see the [Prisma AIRS API reference](https://pan.dev/prisma-airs/api/airuntimesecurity/airuntimesecurityapi/) documentation.

**Key Features**:

* Simple integration: Secure AI application models and datasets from insecure model outputs, prompt injections, and sensitive data loss.
* Comprehensive threat detection: Provides extensive app, model, and data threat detection while maintaining ease of use.
* Exceptional flexibility and defense: Integrates API-based threat detection to deliver unmatched adaptability and layered protection.

**Activation and Onboarding Workflow**

<figure><img src="../../.gitbook/assets/airs-apis-onboarding-workflow.png" alt=""></figure>

**Use Cases**

* **Secure AI models in production**: Validate prompt requests and responses to protect deployed AI models.
* **Detect data poisoning**: Identify contaminated training data before fine-tuning.
* **Protect adversarial input**: Safeguard AI agents from malicious inputs and outputs while maintaining workflow flexibility.
* **Prevent sensitive data leakage**: Use API-based threat detection to block sensitive data leaks during AI interactions.

**Limitations**

* One API key per deployment profile - Each deployment profile in the [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) allows a single API key.
* Each API key created in a specific region can only be used within that region. Cross-region use of API keys isn’t supported. A region can have multiple API keys associated with it.
* 2 MB maximum payload size per synchronous scan request - Limited to a maximum of 100 URLs per request.
* 5 MB maximum payload size per asynchronous scan request - Limited to a maximum of 100 URLs per request.
* Asynchronous requests are limited to a maximum of 25 batched requests.
