---
description: Create and associate a deployment profile in the Customer Support Portal for Prisma AIRS AI Runtime API.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/ai-deployment-profile-airs-api-intercept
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

# Create a Deployment Profile for Prisma AIRS AI Runtime API

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS Runtime API
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AI Runtime Security (for token-based consumption)

<i class="fa-clone">:clone:</i> Strata Cloud Manager Essentials or Strata Cloud Manager Pro

<i class="fa-clone">:clone:</i> Network Administrator role

<i class="fa-clone">:clone:</i> Superuser role
{% endcolumn %}
{% endcolumns %}

Token-based licensing for the Prisma AIRS Runtime API is a consumption model that shifts from fixed API calls to token consumption, where usage is priced per billion monthly tokens. This model aligns with industry standards for AI applications, providing a more granular, content-driven metric for measuring your Prisma AIRS Runtime API usage.

For context, one token is equal to four characters. This licensing is based on billions of tokens per month. At the end of each calendar month, your token quota resets. Whenever you send a prompt, model response, or tool call to the Prisma AIRS Runtime API, the system counts the number of tokens and subtracts it from your monthly quota.

This licensing model fundamentally changes how you measure consumption. The new model measures consumption based on the volume of "tokens" processed from your scan content. You now define Monthly Tokens (Billions) in your Prisma AIRS Runtime API deployment profile. For each Prisma AIRS Runtime API deployment profile, enter the number of tokens (billions) that you expect to consume per deployment profile per month.

The token-based licensing architecture involves several key components that interact

to manage your API usage:

* **Prisma AIRS API**—This is the primary service endpoint that receives your scan requests and initiates the token computation process from your scan content.
* **Customer Support Portal (CSP)**—You use this interface to define and manage your token-based deployment profiles, specifying your allocated monthly tokens.
* **Strata Cloud Manager**—This management platform allows you to activate subscriptions, associate deployment profiles with your tenants, generate API keys, and monitor your token consumption through dashboards.

The token lifecycle begins when you define your deployment profile in the Customer Support Portal (CSP). You specify your desired **Monthly Tokens (Billions)** in the CSP to establish the licensed capacity for your Prisma AIRS Runtime API usage. You then activate your Prisma AIRS API deployment profile by onboarding Prisma AIRS in Strata Cloud Manager. You associate the defined deployment profile with a specific Tenant Service Group (TSG) in Strata Cloud Manager, either an existing one or a new one. This process activates the token-based subscription by calling a new IT license activate endpoint, which registers the license and enables token-based consumption for your deployment profile.

{% hint style="info" icon="file-pen" %}
You might see a higher token count in Strata Cloud Manager than in your support account; this is because Prisma AIRS rounds up to the highest integer in Strata Cloud Manager.
{% endhint %}

You generate unique API keys within Strata Cloud Manager for your applications. You use these keys to authenticate scan requests to the Prisma AIRS API, and they link to your activated token-based deployment profile. When you submit a scan request to the Prisma AIRS API, the system analyzes the content of the scan and computes the corresponding token count. The system persists the computed token counts for each scan request in a backend database and simultaneously transmits them.

## Prerequisites <a href="#task-pwt_tbx_b2c" id="task-pwt_tbx_b2c"></a>

* Prisma AIRS AI Runtime: API intercept is supported in FedRAMP Moderate environments. To deploy in one, follow the steps in [FedRAMP Moderate Support](fedramp-moderate-support.md).
* Contact Palo Alto Networks support for the first-time activation of a TSG in the Customer Support Portal.
* To activate the deployment profile, you must have super-user privileges in TSG.
* Ensure you have a credit pool available for Software NGFW credits, as these are required for licensing Prisma AIRS Runtime API. Your subscription includes Strata Cloud Manager, Enterprise DLP, and Strata Logging Service.
* For onboarding Prisma AIRS AI Runtime: API intercept, ensure your TSG does not have an existing AIOps subscription. If it does, create a new TSG without AIOps (Strata Cloud Manager Base).

## Create a Runtime API Deployment Profile <a href="#task-jsq_vpc_g3c" id="task-jsq_vpc_g3c"></a>

{% stepper %}
{% step %}
Log in to the **Customer Support Portal**.
{% endstep %}

{% step %}
Select **Products** > **Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate your credit pool and click **Create Deployment Profile**.
{% endstep %}

{% step %}
Enter the desired **Monthly Tokens (Billions)**. This value defines the total token capacity allocated for your Prisma AIRS API for a monthly billing cycle. New profiles are created in steps of 1 billion tokens, with a minimum value of 1 billion, and you must use integral numbers as fractional values are not supported. The deployment profile creation form in CSP displays **Monthly Tokens (Billions)** instead of **Max API calls per day** for this new model.

{% hint style="info" icon="file-pen" %}
The **AI Security Package 3** and **Use Credits to Enable** are selected by default and cannot be changed.
{% endhint %}
{% endstep %}

{% step %}
Click **Create Deployment Profile** to complete the procedure.

<figure><img src="../../.gitbook/assets/token-based-deployment-profile.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Activate the Subscription and Generate an API Key <a href="#task-j1f_kf3_g3c" id="task-j1f_kf3_g3c"></a>

{% stepper %}
{% step %}
Log in to **Strata Cloud Manager**.
{% endstep %}

{% step %}
Select the relevant tenant or create a new one,
{% endstep %}

{% step %}
Associate the deployment profile with the tenant by either onboarding Prisma AIRS API, or creating a new app and activating the Prisma AIRS API deployment profile.
{% endstep %}

{% step %}
Select **AI Security** > **API Applications**.
{% endstep %}

{% step %}
Create a security profile and an application.
{% endstep %}

{% step %}
Generate a new **API Key** for the application. When you create an app key pair, Strata Cloud Manager shows a list of deployment profiles and displays the monthly token (billions) usage for Prisma AIRS API deployment profile.
{% endstep %}
{% endstepper %}
