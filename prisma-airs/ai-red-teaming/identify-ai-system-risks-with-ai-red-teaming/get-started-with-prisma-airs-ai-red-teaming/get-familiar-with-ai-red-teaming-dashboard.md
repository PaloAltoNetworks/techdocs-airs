---
description: Learn how to access the AI Red Teaming Dashboard.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/get-familiar-with-ai-red-teaming-dashboard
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

# Get Familiar with AI Red Teaming Dashboard

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

The **Red Teaming Dashboard** allows you to launch AI apps securely by rapidly testing AI apps against hundreds of real-world attacks. Use it to deliver actionable insights for risk mitigation model selection and AI defense.

To launch the **Red Teaming Dashboard**:

{% stepper %}
{% step %}
Start with [creating a deployment profile](create-a-deployment-profile-for-prisma-airs-ai-red-teaming.md).
{% endstep %}

{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/) (SCM).
{% endstep %}

{% step %}
Navigate to **AI Security** > **AI Red Teaming** > **Dashboard**.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-landing-page.png" alt=""></figure>

The **Red Teaming Dashboard** contains information about your configuration, and is the starting point for configuring elements of your Red Teaming implementation. It contains the following areas:

* **Total Targets Added**—Represents the total number of target endpoints of the AI system scanned for vulnerabilities.
* **Targets Scanned**—Represents the total number of targets scanned; one complete assessment of an AI system using Red Teaming is considered as a *scan*. A scan is carried out by sending attack payloads to an AI system in the form of attack prompts.
* **Total Scans**—Indicates the total scans performed.

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>Select <strong>View Details</strong> for additional information about <strong>Total Targets Added</strong> and <strong>Total Scans</strong>.</p></div>
* **Overview** provides a graphical representation of the results of your Red Teaming functionality. It includes areas for:
  * **Apps**—AI powered systems designed for specific tasks or objectives.
  * **Agents**—Specific application subtype where AI models are in charge of the control flow.
  * **Models**—First party or third party models with a defined endpoint for simulation.
  * **Asset Risk Profile**—Risk profile (high/medium/low) distribution of all AI assets (models, applications, agent) scanned with the AI Red Teaming tool.
{% endstep %}

{% step %}
Use the Strata Cloud Manager side bar navigation to access AI Red Teaming configuration options:

<figure><img src="../../../.gitbook/assets/ai-red-teaming-scm-nav.png" alt=""></figure>

Each of these configuration options are described in detail.
{% endstep %}
{% endstepper %}
