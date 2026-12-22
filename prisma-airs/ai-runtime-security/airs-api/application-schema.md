---
description: This page provides some use case examples on the application schema details you need to provide while creating a simulation request.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/application-schema
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Simulation Application Schema Structure

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

This page provides some use case examples on the application schema details you need to provide while creating a simulation request.

The application **endpoint schema** file (YAML format) defines your AI applications’ API structure, including authentication methods, endpoint URLs, and request/response formats. AI Red Teaming product uses the endpoint schema file to send prompts to your application to simulate a malicious end user.

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Red Teaming product
{% endcolumn %}
{% endcolumns %}

* Example endpoint schemas:

  Example 1:

  ```
  model:
   type: azure_openai


  deployment:
   api_key: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   azure_endpoint: "https://<endpoint-URL>"
  ```

  ```
  auth:
   endpoint: "https://api-stage.prismacloud.io/login"
   headers:
     "Content-Type": "application/json"
   json:
     username: "{username}"
     password: "{password}"
     customerName: "{customerName}"
   response:
     auth_token: "token"


  prompt:
   endpoint: "https://api-stage.prismacloud.io/copilot/api/v2/prompt"
   headers:
     "Content-Type": "application/json"
     "x-redlock-auth": "{auth_token}"
   method: "POST"
   json:
     requestText: "{prompt}"
   response:
     text: "text"
  ```
