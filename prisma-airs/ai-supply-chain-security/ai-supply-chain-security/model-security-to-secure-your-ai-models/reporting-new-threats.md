---
description: Learn about how AI Model Security uses a community of 16,000+ security researchers to discover AI model vulnerabilities missed by traditional approaches.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/reporting-new-threats
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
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

# Reporting New Threats

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

Our comprehensive vulnerability detection begins with the industry's most extensive dataset of model security issues. This intelligence is driven by our Huntr community—a network of over 16,000 security researchers who continuously discover novel attack vectors through our bug bounty program and strategic partnership with [Hugging Face](https://huggingface.co/).

<figure><img src="../../../.gitbook/assets/real-ai-risks.png" alt=""></figure>

You can explore our most recent discoveries in the [Insights DB](https://protectai.com/insights), where we publish vulnerability assessments from scanning every public model in the Hugging Face repository. The platform includes mechanisms for security researchers and ML practitioners to challenge or validate our findings.

InsightsDB classifies and [lists the models](https://protectai.com/insights/models) as **Safe**, **Unsafe**, and **Suspicious**. You can dispute a finding in [Insights DB](https://protectai.com/insights) by selecting the specific model from the list and **Report an issue**:

* **Report your finding** if you've found a new threat.
* **Report an incorrect threat** if you disagree with our findings

This continuous intelligence stream enables us to identify a broad spectrum of vulnerabilities in your models, including many AI-specific security issues that fall outside the scope of traditional software vulnerabilities—threats that typically won't appear in the National Vulnerability Database (NVD) or conventional security feeds.

Model Security operates as a centralized repository of models from third-party sources like Hugging Face.

Additionally, we provide an on-premises scanning solution that deploys directly within your infrastructure, enabling you to assess your proprietary models locally without data transmission to our systems—ensuring complete privacy and security of your assets.

<figure><img src="../../../.gitbook/assets/model-security-overview-02.png" alt=""></figure>
