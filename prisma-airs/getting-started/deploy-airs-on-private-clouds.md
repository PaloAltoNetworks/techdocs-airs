---
description: This page covers the Prisma AIRS AI Runtime Firewall deployment in private clouds.
source_url: https://docs.paloaltonetworks.com/prisma-airs/getting-started/deploy-airs-on-private-clouds
source_modified: Sep 21, 2026
hidden: true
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

# Prisma AIRS AI Runtime Firewall for Private Clouds

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-getting-started.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRSAI Runtime Firewall Security in Private Clouds
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [AI Runtime Security Licenses](../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> Create and associate a deployment profile for Prisma AIRS Firewall [managed by Strata Cloud Manager](../../vm-series/activation-and-onboarding/software-ngfw/create-a-deployment-profile-vm-series.md) or [Panorama](../ai-runtime-security/airs-vm-firewall/ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> Panorama CloudConnector Plugin 2.1.0 or later (see [Panorama onboarding prerequisites](../ai-runtime-security/airs-vm-firewall/ai-runtime-security-panorama-onboarding-prerequisities.md))

<i class="fa-clone">:clone:</i> [Generate a Device Certificate](../ai-runtime-security/airs-vm-firewall/generate-a-device-certificate.md)
{% endcolumn %}
{% endcolumns %}

This page covers the Prisma AIRS AI Runtime Firewall deployment in private clouds. It is deployed between the applications in private clouds, interacting with large language model (LLM) models on public clouds. Refer to the public models support table to view a list of public clouds we support. Prisma AIRS AI Runtime Firewall is supported on private clouds, such as ESXi, KVM, OpenShift, and Rancher.

You can manually deploy and bootstrap the Prisma AIRS AI Runtime Firewall in private cloud environments. The firewall can be managed by Strata Cloud Manager or Panorama.

Strata Cloud Manager supports only Logical Router (LR) configuration, while Panorama supports both LR and Virtual Router (VR) configurations.

See [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](manual-bootstrap-ai-firewall.md) for manual bootstrap details.

<figure><img src="../.gitbook/assets/private-cloud-network-architecture.png" alt=""></figure>

You can manually deploy Prisma AIRS AI Runtime Firewall in one of the following methods:

* [Active/Passive](../../ngfw/administration/high-availability/README.md) mode.
* [Standalone firewall](../../vm-series/upgrade/upgrade-pan-os.md) for [ESXi Server](../../vm-series/deployment/private-cloud/set-up-a-vm-series-firewall-on-an-esxi-server/README.md) (use the \*.ova file) and [KVM](../../vm-series/deployment/private-cloud/set-up-the-vm-series-firewall-on-kvm/README.md) (use the \*.qcow2 file).

Follow the steps below to deploy Prisma AIRS AI Runtime Firewall in private clouds:

In this section, you will:

* **Download** a private cloud (ESXi or KVM) image for Prisma AIRS Firewall and create a VM.
* **Deploy** and **manually bootstrap** the firewall in a private cloud (ESXi or KVM) VM server.
* **Manage** and configure the firewall deployed in the private cloud.
* **Secure** with a security policy rule and **push** configurations from Strata Cloud Manager or Panorama to the firewall deployed in the private cloud.
* Generate traffic and verify that the firewall monitors the traffic against the security policy rules.

## Deploy and Bootstrap <a href="#task-unh_dq1_v2c" id="task-unh_dq1_v2c"></a>

{% stepper %}
{% step %}
**Download** the Prisma AIRS AI Runtime Firewall base image for the private cloud (ESXi or KVM).

1. Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
2. Select **Updates** > **Software Updates**.
3. In the **Content type,**

* Search for **PAN-OS for AI Runtime Security ESXi Base Images** to download the \`PA-VM-ESX-11.2.5-h1.aingfw.ova\` image.

  <figure><img src="../.gitbook/assets/airs-private-image-esxi.png" alt=""></figure>
* Search for **PAN-OS for AI Runtime Security KVM Base Images** to download the \`PA-VM-KVM-11.2.5-h1.aingfw.qcow2\` image.

  <figure><img src="../.gitbook/assets/airs-private-image-kvm.png" alt=""></figure>

The following setup shows how to bring up a Prisma AIRS AI Runtime Firewall image in ESXi. Follow a similar workflow for KVM.
{% endstep %}

{% step %}
Create a [VM in ESXi](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vsphere-virtual-machine-administration-guide-7-0/deploying-ovf-templatesvm-admin.html) server with an OVF or OVA file type using the image you downloaded:

* Enter a name for the VM.
* Upload the ESXi image (\*.ova file) in the OVA image field.
* Configure the three interfaces - management, client-side, and server-side.
* Configure the VM with a minimum of 2 CPUs and 4.5 GB of memory.
* **Finish**.
{% endstep %}

{% step %}
Manually **Deploy** and [bootstrap](manual-bootstrap-ai-firewall.md) Prisma AIRS AI Runtime Firewall.

* [Bootstrap the firewall on ESXi](../../vm-series/getting-started/bootstrap-the-vm-series-firewall/README.md) cloud with an ISO or Block Storage Device.
* [Bootstrap the firewall on KVM](../../vm-series/getting-started/bootstrap-the-vm-series-firewall/bootstrap-the-vm-series-firewall-on-kvm.md) cloud with an ISO or Block Storage Device.

1. On your local client or laptop, or in a public cloud storage bucket, create the following folders:

   ```
   content
   software
   plugins
   license
   config
   ```
2. Create a file named \`auth codes\` in the `license` folder, and paste the VM authcode in it without any leading or trailing spaces or new lines.

   ```
   vim license/authcodes // Paste your auth code in this file.
   ```
3. Create the `init-cfg.txt` file in the `config` folder to save the bootstrapping parameters (see [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](manual-bootstrap-ai-firewall.md)).

   ```
   vim config/init-cfg.txt

   type=static
   ip-address=10.3.254.85 //
   default-gateway=10.3.254.1
   netmask=255.255.255.0
   hostname=demo-esxi
   panorama-server=cloud // For Strata Cloud managed firewall
   panorama-server=10.x.x.20* // Panorama server 1 IP address, for Panorama managed firewall only
   panorama-server-2=10.x.x.21* // Panorama server 1 IP address, for Panorama managed firewall only
   plugin-op-commands=advance-routing:enable // For both Strata Cloud Manager and Panorama
   dgname=esxi-demo
   dns-primary=8.8.8.8
   dns-secondary=10.55.66.11
   vm-series-auto-registration-pin-id=9f72117c-e9b3-4f43-b4c2-9ab0f259e249
   vm-series-auto-registration-pin-value=cb4cc73d1b6c4568b1ca1f2a3bb88ee2
   ```
4. Create an `ISO` image and boot up the private cloud VM from this \`ISO\` image. This automatically bootstraps the parameters you provided.
{% endstep %}

{% step %}
**Manage** Prisma AIRS AI Runtime Firewall deployed in private clouds. See [here](panorama-config-protect-vms-k8s-post-deployment.md) to configure interfaces, zones, security policy rules, and routers in private cloud. Configure the firewalls using the instructions in [managed by Strata Cloud Manager](../ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md) or [managed by Panorama](../ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md).
{% endstep %}
{% endstepper %}

## Verify Bootstrap Completion <a href="#task-j1h_2r1_v2c" id="task-j1h_2r1_v2c"></a>

{% stepper %}
{% step %}
**Private Cloud**: Connect to your private cloud VM (ESXi or KVM) and run the following command to view the bootstrapped parameters:

{% code overflow="wrap" %}
```
$show system info

# Review the output for the following key values:

ip-address: <ip-address> // IP address of the AI firewall deployed in private cloud
model: AI-Runtime-Security
serial: xxxxxxxx <note this serial number>
vm-license: AI-RUNTIME-SECURITY-2
software-version: 11.2.5-h1
vm-mode: VMWare ESXi  // vm-mode: KVM for KVM cloud
vm-cpuid: AIESX:F1060400FFFB8B1F (only for ESXi)
vm-cpuid: AIKVM:<number>
cloud-mode: non-cloud // For private cloud
advanced-routing: on
device-certificate-status: Valid

// Confirm the success status of the bootstrap phases
show system bootstrap status

// Look for `commitAll` jobs indicating the configurations are being forwarded to the firewall in the ESXi server
show jobs All
```
{% endcode %}
{% endstep %}

{% step %}
**Strata Cloud Manager**: Verify that the firewall device with the above serial number shows as **Connected** and is **In Sync** under **System Settings** > **Device Management**.
{% endstep %}
{% endstepper %}

## Monitor and Secure Traffic in Private Clouds <a href="#task-uyr_gr1_v2c" id="task-uyr_gr1_v2c"></a>

{% stepper %}
{% step %}
Create an AI security policy rule and attach an AI security profile for the Prisma AIRS Firewall managed by [Strata Cloud Manager](../ai-runtime-security/airs-vm-firewall/prevent-network-security-threats.md) or [Panorama](../../pan-os/11-1/pan-os-admin/policy/security-policy/create-a-security-policy-rule.md).
{% endstep %}

{% step %}
Push the security configuration to the Prisma AIRS AI Runtime Firewall to monitor the traffic against these rules.

Push the configuration using the steps for [Panorama](../../panorama/administration/administer-panorama/push-selective-configuration-changes-to-managed-devices.md) or [Strata Cloud Manager](../../strata-cloud-manager/navigation/configuration-scm/operations/push-config.md).
{% endstep %}

{% step %}
Generate traffic between your server and the ESXi server secured by Prisma AIRS AI Runtime Firewall.

See the system session details to see the security policy you created earlier being enforced on the traffic and the interfaces.
{% endstep %}

{% step %}
Investigate the log viewer for [threat logs](../../ngfw/administration/monitoring/view-and-manage-logs/README.md#id7baab0a1-70ae-4207-86c3-961f1d9e7fc7) and [AI Security](../ai-runtime-security/airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md) logs in Strata Cloud Manager or Panorama.
{% endstep %}
{% endstepper %}
