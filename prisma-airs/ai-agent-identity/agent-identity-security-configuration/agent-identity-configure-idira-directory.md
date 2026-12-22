---
description: Federate your enterprise identity provider with CyberArk Idira so that user identities can be resolved during AI agent authentication and access policy enforcement.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/agent-identity-configure-idira-directory
source_modified: Wed Oct 14 21:24:12 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-agent-identity
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-agent-identity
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

# Configure User Directory Synchronization in Idira

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS — Agent Identity Security (US East region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Agent Identity Security module licensed and activated via Strata Cloud Manager

<i class="fa-clone">:clone:</i> AI Gateway activated with at least one data plane instance running

<i class="fa-clone">:clone:</i> Enterprise IdP (Okta or Microsoft Entra ID) federated with CyberArk Idira

<i class="fa-clone">:clone:</i> User directory synced to AI Gateway via Cloud Identity Engine (CIE)
{% endcolumn %}
{% endcolumns %}

Configuring user directory synchronization in Idira federates your enterprise identity provider with Idira so that user identities can be resolved during agent authentication and policy enforcement. If Idira is not yet connected, go to **AI Security** > **Agent Identity** > **Agent Identities** — a prompt banner appears to **Connect Directories via IDIRA**.

Following are the steps to configure an external identity provider (IdP) and map federated users in the Idira Identity Administration interface:

{% stepper %}
{% step %}
Log in to your Idira Admin Portal.

You can find your login URL in the invitation **email** sent by Idira. Alternatively, in the Strata Cloud Manager console, click **Connect Directories via IDIRA** on the banner under **AI Security** > **Agent Identity** > **Agent Identities**.

<figure><img src="../../.gitbook/assets/connect-idiraon-airs.png" alt=""></figure>
{% endstep %}

{% step %}
In the Idira console, click **Setup**.

<figure><img src="../../.gitbook/assets/idira-setup.png" alt=""></figure>
{% endstep %}

{% step %}
Go to **Deployment** > **Identity Sources** > **External Identity Providers** and select the identity provider you want to configure.

{% hint style="success" icon="lightbulb" %}
To create a new external identity provider, see [Federate with an external IDP](https://docs.cyberark.com/setup/latest/en/content/identity/coreservices/usersroles/oidcexternalidp.htm) in the CyberArk documentation.
{% endhint %}

<figure><img src="../../.gitbook/assets/idira-external-identity-provider.png" alt=""></figure>
{% endstep %}

{% step %}
Click the **Authentication** tab and set the following options:

<table>
<thead><tr><th width="422">Field</th><th width="281">Recommended Value</th></tr></thead>
<tbody>
<tr><td>Map federated user to existing directory user</td><td>Required</td></tr>
<tr><td>Federated user attribute to be mapped</td><td><code>UserPrincipalName</code></td></tr>
<tr><td>Mapped Directory service</td><td>Idira Cloud Directory</td></tr>
<tr><td>Directory user attribute to be mapped</td><td><code>Name</code></td></tr>
<tr><td>Update cloud users with federated user attributes</td><td>Selected</td></tr>
<tr><td>Update federated users with attributes from external IdP</td><td>Selected</td></tr>
<tr><td>Add mapped users to federated groups</td><td>Selected</td></tr>
<tr><td>Allow mapping to users in other federations</td><td>Not selected (typical)</td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Click **Save**.

For more information, see [Provision users to the Idira Cloud Directory with SCIM](https://docs.cyberark.com/setup/latest/en/content/identity/coreservices/usersroles/provision-with-scim.htm) in the CyberArk documentation.
{% endstep %}
{% endstepper %}
