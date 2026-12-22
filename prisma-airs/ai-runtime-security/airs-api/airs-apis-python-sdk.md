---
description: Install the aisecurity package for Prisma AIRS API Python SDK.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/airs-apis-python-sdk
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

# Prisma AIRS API Python SDK

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS Python SDK
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Create a Deployment Profile for Prisma AIRS AI Runtime API](ai-deployment-profile-airs-api-intercept.md)

<i class="fa-clone">:clone:</i> [Create a Prisma AIRS AI Runtime API Application](onboard-api-runtime-security-api-intercept-in-scm.md)
{% endcolumn %}
{% endcolumns %}

Prisma AIRS API Python SDK simplifies the integration of advanced AI security scanning capabilities into Python applications. It provides a streamlined way to detect and mitigate potential threats in AI applications and AI agents, supporting synchronous and asynchronous scanning options.

It handles authentication, error management, and data parsing, allowing developers to focus on core functionality.

Prisma AIRS API Python SDK offers easy `PyPI` installation, open-source availability, and simplified API integration across platforms. It provides synchronous and asynchronous scanning with concurrent capabilities, comprehensive error handling, and clear type definitions.

It enables real-time content scanning, threat detection, and detailed reporting while incorporating flexible retry strategies. This makes it ideal for a wide range of AI applications, including chatbots and content moderation systems, ensuring robust security in AI-driven interactions.

## Requirements for Python SDK Usage <a href="#task-tx4_snr_3fc" id="task-tx4_snr_3fc"></a>

{% stepper %}
{% step %}
API key token: This token is generated when you onboard [Create a Prisma AIRS AI Runtime API Application](onboard-api-runtime-security-api-intercept-in-scm.md).
{% endstep %}

{% step %}
[API security profile](../../../ai-runtime-security/administration/prevent-network-security-threats/api-intercept-create-configure-security-profile.md) name or API security profile ID.
{% endstep %}

{% step %}
`Optional` Use the default US endpoint or specify the EU endpoint if your operations are primarily in Europe.

* US: [https://service.api.aisecurity.paloaltonetworks.com](https://service.api.aisecurity.paloaltonetworks.com/)
* EU (Germany): [https://service-de.api.aisecurity.paloaltonetworks.com](https://service-de.api.aisecurity.paloaltonetworks.com/)
{% endstep %}
{% endstepper %}

## Prerequisites <a href="#task-qx2_c4r_3fc" id="task-qx2_c4r_3fc"></a>

{% stepper %}
{% step %}
Python 3.9 through 3.13
{% endstep %}
{% endstepper %}

## Installation <a href="#task-p5d_d4r_3fc" id="task-p5d_d4r_3fc"></a>

{% stepper %}
{% step %}
Create and activate a virtual environment:

{% code overflow="wrap" %}
```
python3 -m venv --prompt aisec-api-sdk-${USER} .venv && source .venv/bin/activate
```
{% endcode %}
{% endstep %}

{% step %}
Install the recent stable v1 compatible release version of \`aisecurity\` package

{% code overflow="wrap" %}
```
python3 -m pip install pan-aisecurity
```
{% endcode %}
{% endstep %}
{% endstepper %}

## Configuration: Python SDK Usage <a href="#task-njv_spr_3fc" id="task-njv_spr_3fc"></a>

{% stepper %}
{% step %}
**API Key**: Update the API key environment variable:

* Using an environment variable:

  ```
  export PANW_AI_SEC_API_KEY=YOUR_API_KEY_GOES_HERE
  ```
* Load the API key through init by passing api\_key as a parameter:

  ```
  aisecurity.init(api_key="YOUR_API_KEY_GOES_HERE")
  ```
{% endstep %}

{% step %}
**API endpoint**: You can set a custom API endpoint using the api\_endpoint parameter:

{% code overflow="wrap" %}
```
aisecurity.init(api_endpoint="https://api.example.com")
```
{% endcode %}

If there is no custom API endpoint set, the Python SDK uses a default API endpoint: "https://service.api.aisecurity.paloaltonetworks.com".
{% endstep %}

{% step %}
**Profile name or profile ID**: Set either the profile name or profile ID is sufficient; both are not mandatory

{% code overflow="wrap" %}
```
ai_profile = AiProfile(profile_id="DEMO_AI_PROFILE_ID")
# or
ai_profile = AiProfile(profile_name="DEMO_AI_PROFILE_NAME")
```
{% endcode %}
{% endstep %}

{% step %}
`Optional` \`num\_retries\` value: the default value is 5.

**Next**, follow the Python SDK [API reference](https://pan.dev/prisma-airs/api/airuntimesecurity/airuntimesecurityapi/) docs to trigger API scans using the Python code snippets.
{% endstep %}
{% endstepper %}
