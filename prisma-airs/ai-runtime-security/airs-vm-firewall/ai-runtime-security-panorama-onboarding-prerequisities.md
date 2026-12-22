---
description: Discovery onboarding prerequisites for Panorama .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-security-panorama-onboarding-prerequisities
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

# Panorama Managed Prisma AIRS AI Runtime Onboarding Prerequisites

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime: Network Intercept managed by Panorama
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama](ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Setup Prerequisites and Limitations](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> Panorama **Software Version** \`11.2.5\` and above

<i class="fa-clone">:clone:</i> Prisma AIRS: Network intercept \`11.2.5\` and above

<i class="fa-clone">:clone:</i> [Add a template and device group in Panorama](panorama-config-protect-vms-k8s-post-deployment/README.md)
{% endcolumn %}
{% endcolumns %}

Follow these steps to prepare your environment to support the firewall discovery on Panorama.

After completing the prerequisite steps, proceed to the cloud-specific [onboarding workflow](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) in Strata Cloud Manager. The cloud account helps configure your cloud account details and generate an onboarding Terraform template. Next, you download and apply the template in your cloud environment for cloud assets discovery.

{% stepper %}
{% step %}
Deploy Panorama in [standalone](../../../panorama/administration/manage-log-collection/log-collection-deployments/deploy-panorama-virtual-appliances-with-local-log-collectors.md) or [High Availability](../../../panorama/administration/configure-panorama-for-high-availability/README.md) (HA) mode.

* Select **Interface** > **PANORAMA** > **High availability** in the Panorama web interface.
* Copy and save the active/passive Panorama IP address.
{% endstep %}

{% step %}
[Generate the VM Auth Key on Panorama](../../../vm-series/getting-started/bootstrap-the-vm-series-firewall/generate-the-vm-auth-key-on-panorama.md).
{% endstep %}

{% step %}
`Optional` For Panorama managed firewalls deployed on public clouds:

* Add the public IP address of the firewall under **Panorama** > **Setup** > **Interfaces** > **Management**.
* Select the Network Connectivity Services to allow on the interface (such as SSH access).
* Click **OK** to save your changes to the interface.
* Select **Commit** > **Commit to Panorama** and **Commit** your changes.
{% endstep %}

{% step %}
[Panorama CloudConnector Plugin 2.1.0](../../../plugins/vm-series-and-panorama-plugins-release-notes/panorama-plugin-for-aiops/panorama-cloudconnector-plugin-2-1-0.md) (if not already installed).

* Verify the connection status of the Panorama cloud connector (It may take more than 30 minutes for Panorama to get connected to Strata Logging Service).
* [Install the Panorama Device Certificate](../../../panorama/getting-started/set-up-panorama/install-the-panorama-device-certificate.md).
* Enable the cloud connector plugin on your Panorama if not already

  enabled:

  ```
  admin@Panorama> request plugins cloudconnector enable basic
  ```
* Check the cloud connector plugin connection:

  ```
  admin@Panorama> show plugins cloudconnector status
  ```

  Output:

  ```
  pass
  CloudConnector plugin is enabled. Cloud NGFW functionality is disabled.
  Connectivity to region https://prod.us.secure-policy.cloudmgmt.paloaltonetworks.com and license check is a success.
  ```
{% endstep %}

{% step %}
[Enterprise DLP Plugin on Panorama](../../../enterprise-dlp/activation-and-onboarding/install-the-enterprise-dlp-plugin-on-panorama/README.md) 5.0.5 or above.
{% endstep %}

{% step %}
Select the Telemetry region as **Americas**.

{% hint style="info" icon="file-pen" %}
While enabling [telemetry](../../../ngfw/administration/device-telemetry/device-telemetry-configure/device-telemetry-enable.md) is optional for this feature, it is recommended to set the Telemetry region to Americas if you have not already configured it.
{% endhint %}
{% endstep %}

{% step %}
`Optional` Onboard Panorama to Strata Logging Service.

This is an optional step if you want the Prisma AIRS: Network intercept to forward the logs to Strata Logging Service and Panorama to retrieve the logs from Strata Logging Service. Refer [Onboarding the firewalls to Strata Logging Service](../../../strata-logging-service/activation-and-onboarding/onboard-overview/README.md) for details.
{% endstep %}

{% step %}
Enable automatic [configuration push to managed firewalls](../../../panorama/administration/manage-firewalls/schedule-a-configuration-push-to-managed-firewalls.md) on the template stack on Panorama before onboarding Prisma AIRS: Network intercept.

Panorama pushes the AI profiles to the AI cloud service.
{% endstep %}

{% step %}
Select **Commit** > **Commit to Panorama** and commit your changes.
{% endstep %}
{% endstepper %}

## What’s Next <a href="#task-zwm_xlf_2gc" id="task-zwm_xlf_2gc"></a>

Follow the [onboarding workflow for your cloud provider](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) to enable the discovery of your cloud assets.
