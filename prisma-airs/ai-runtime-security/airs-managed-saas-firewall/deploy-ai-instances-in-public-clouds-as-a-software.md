---
description: Deploy Prisma AIRS AI Runtime and VM-Series firewalls in public clouds.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software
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

# AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

This section provides an overview of the deployment workflow overview for Prisma AIRS AI Runtime Firewall, VM-Series and CNGFW firewalls in public cloud environments. It can be deployed in-line with your traffic to actively monitor and protect your network in real-time.

You can use the deployment workflow in Strata Cloud Manager (**AI Security > AI Runtime Firewall)** to generate a Terraform template. This template deploys either Prisma AIRS AI Runtime Firewall or VM-Series firewalls in your cloud environment.

Additionally, you [Auto-Execute](deploy-prisma-airs-runtime-firewalls-with-auto-execute/README.md) the deployment of AI Runtime firewalls and VM-Series firewalls in AWS and Azure.

**Management**: Depending on the deployment Terraform type that you create and deploy in your environment, the firewall can be managed by either Strata Cloud Manager or Panorama.

The following sections summarize the deployment workflow, provide links to detailed steps, and explain how to view and manage your deployment Terraform templates.

**Additional Deployment Options**:

* **VM-Series firewall deployment**: See [Deploy a VM-Series Firewall from Strata Cloud Manager](../airs-vm-firewall/deploy-vm-series.md).
* **CNGFW Firewall deployment**: See [Deploy Cloud NGFW from Strata Cloud Manager](#concept-jst_xvx_x3c).
* **Manual deployment and bootstrapping**: See [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](manual-bootstrap-ai-firewall.md).

## Deploy Cloud NGFW from Strata Cloud Manager <a href="#concept-jst_xvx_x3c" id="concept-jst_xvx_x3c"></a>

In addition to using cloud-native portals, you can initiate the deployment of Cloud NGFW directly from the Strata Cloud Manager unified workflow.

1. **Access the Deployment Workflow**:
   * Log in to the **Strata Cloud Manager** console.
   * Go to **Insights** > **Discovery**.
   * Click **Add Firewall (+)** icon and select **Add Firewall Deployment**.
2. **Select Management Type**:
   * In the **Firewall Management** section, select **PANW Managed**.
3. **Choose Your Cloud Provider**:
   * **For CNGFW for AWS**:
     * Select **Amazon Cloud Platform**.
     * Click **Create Firewall**.

       <figure><img src="../../.gitbook/assets/cloudprovider-aws.png" alt=""></figure>

       Strata Cloud Manager redirects you to the integrated **Cloud NGFW for AWS** setup wizard within the Strata Cloud Manager console to finalize your tenant and regional configuration; see [Deploy and Manage Cloud NGFW resources](../../../cloud-ngfw-aws/getting-started/getting-started-from-the-strata-cloud-manager/README.md) for details.
   * **For CNGFW for Azure**:
     * Select **Azure**.

       <figure><img src="../../.gitbook/assets/service-provider-azure.png" alt=""></figure>
     * Click **Go to Microsoft Azure Portal**. You will be redirected to the Microsoft Azure Portal to complete resource provisioning for the managed service.

## Deploy, Configure, and Secure High-Level Workflow <a href="#concept-r25_zgx_12c" id="concept-r25_zgx_12c"></a>

This is the high-level workflow to:

* Deploy Prisma AIRS AI Runtime Firewall and VM-Series firewall.

  Select the deployment workflow for your chosen platform and cloud provider.
* Configure Strata Cloud Manager or Panorama to secure your resources: VM workloads and Kubernetes clusters (at the namespace level with traffic steering inspection). Also, configure interfaces, zones, NAT policy, and routers.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Enable <a href="../airs-vm-firewall/scm-config-protect-vms-k8s/README.md">SSL/TLS decryption</a> on Prisma AIRS Firewall to decrypt traffic between AI applications and the AI models to detect and enforce AI security protection.</p></div>
* (`Optional`) Configure [IP-tag harvesting](../airs-vm-firewall/use-case-harvesting-ip-tags-k8s-clusters.md) to collect the application tags from your public and hybrid Kubernetes clusters and enforce security policy rules based on these harvested application tags.
* Create security policy rules to inspect AI and traditional traffic.
* [Threat Logs and AI Security Logs](../airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md).

## View and Manage Terraform Templates <a href="#concept-rct_chx_12c" id="concept-rct_chx_12c"></a>

1. Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
2. Select **AI Security** > **AI Runtime Firewall**.
3. Select **Network** from the AI Runtime Security drop-down list at the top.
4. Click on the Terraform deployment shield icon on the top right.
5. View a list of Terraform templates under the **Firewall Protection** tab:
   1. **Terraform template name.**
   2. Deployment **Status** (deployed or not deployed).
   3. **Application Type** (AI Runtime Security or VMSeries).

      To confirm that the Prisma AIRS AI Runtime Firewall is deployed in your cloud environment, ensure that the **Application Type** is listed as "AI Runtime Security."
   4. **Cloud** type, which the network intercept will protect.
   5. Strata Cloud Manager **Region.**
   6. **Managed by** column indicates the platform used to manage your firewall:
      * **cloud** for firewalls managed by Strata Cloud Manager.
      * **panorama:\<ip-address>** for firewalls managed by Panorama.

      <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>For Panorama managed firewalls, the dashboard displays a status of "Not Deployed". To verify successful deployment, check that the <strong>Managed By</strong> field shows the IP address of your Panorama instance.</p></div>
   7. Number of **Applications** discovered (protected and unprotected).
   8. Terraform **Creation** date.
   9. In the **Actions** tab you can:
      * Download Terraform templates
      * Delete Terraform templates
      * View associated firewalls for each template

      <figure><img src="../../.gitbook/assets/manage-onboarded-terraform-templates.png" alt=""></figure>
