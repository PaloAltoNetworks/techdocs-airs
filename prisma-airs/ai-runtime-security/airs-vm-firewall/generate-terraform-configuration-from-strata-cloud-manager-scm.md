---
description: Generate a Terraform configuration from Strata Cloud Manager to automate and reproduce your firewall cluster deployment.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/generate-terraform-configuration-from-strata-cloud-manager-scm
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

# Generate Terraform Configuration from Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> PAN-OS 12.1.5 & later

<i class="fa-clone">:clone:</i> A controller or a VM to apply terraforms with SSH key authentication for KVM host root access
{% endcolumn %}
{% endcolumns %}

The following are the steps to generate a terraform template from the Strata Cloud Manager.

{% stepper %}
{% step %}
Log in to **Strata Cloud Manager** and select **Insights** > **Deployment**.
{% endstep %}

{% step %}
Select KVM under the Private Cloud section and choose **Deploy a New Firewall** and select **Start from scratch**.

<figure><img src="../../.gitbook/assets/hsf-kvm1.png" alt=""></figure>
{% endstep %}

{% step %}
Fill out the **HSF Cluster Configuration** details including:

* Cluster Name
* Template Stack Name
* Device Group Name
* Panorama IP
* Secondary Panorama IP
* VM Auth Key
* Auth Code
* Image Path

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The Absolute image path should be the same as the path provisioned on the host for local deployment and path provisioned on the remote controller for remote deployment.</p><ul><li>DNS Primary (Optional)</li><li>DNS Secondary (Optional)</li></ul></div>
* (Optional) Select Jumbo Frame if you wish to enable Jumboframe on your cluster.

  <figure><img src="../../.gitbook/assets/hsf-kvm2.png" alt=""></figure>
* Click Add More Bootstrap Parameters and add the Key Value pair, if you wish to add optional bootstrap parameters.

  <figure><img src="../../.gitbook/assets/hsf-kvm3.png" alt=""></figure>
{% endstep %}

{% step %}
Configure **Common Networking** settings for Management Link, Control Interconnect Link and Traffic Interconnect Link.
{% endstep %}

{% step %}
Select **DHCP** or **Static** as the Management Interface IP.
{% endstep %}

{% step %}
Select Local Server or Remote Server under **Server Deployment** information including remote KVM host IP, User Name and Private SSH Key Path.

<figure><img src="../../.gitbook/assets/hsf-kvm4.png" alt=""></figure>
{% endstep %}

{% step %}
Define **Node Specifications** for P-Nodes and S-Nodes.

Add the individual Node Specifications details such as:

* Choose a Server
* Management Interface IP - DHCP or Static
* Management IP Address
* Gateway IP
* Subnet Mask
* Network Devices
  * Management
  * Cluster Interconnect
  * Traffic Interconnect Interface

{% hint style="info" icon="file-pen" %}
You may add up to 4 P-Nodes and 6 S-Nodes. However, a minimum of 2 P-Nodes are necessary to maintain resiliency.
{% endhint %}

<figure><img src="../../.gitbook/assets/hsf-kvm-5.png" alt=""></figure>
{% endstep %}

{% step %}
Review the deployment summary and give a name to the template.
{% endstep %}

{% step %}
Click **Create Terraform Template** and then **Download Terraform template**.

<figure><img src="../../.gitbook/assets/hsf-kvm6.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Execute Terraform Deployment <a href="#task-o3z_lbw_l3c" id="task-o3z_lbw_l3c"></a>

For Terraform prerequisites, see [KVM Host Permissions for Local or Remote Deployments](https://docs.paloaltonetworks.com/ai-runtime-security/administration/hyperscale-security-fabric/deploy-and-manage-prisma-airs-hsf-on-kvm).

* Extract the downloaded Terraform ZIP file to your central controller or KVM host.
* Open the extracted directory containing the node-specific Terraform folders.
* Perform one of the following deployment methods:
  * **Local Deployment:** - Inside each node's folder, execute the following commands:

    ```
    terraform init
    ```

    ```
    terraform plan
    ```

    ```
    terraform apply
    ```

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Ensure that you are logged in as the sudo user before issuing terraform command.</p></div>
  * **Remote Deployment (Recommended):**
    1. Ensure SSH keys are correctly set up and added to the SSH agent.
    2. Use the provided deploy-cluster.sh script (for example, `./deploy-cluster.sh setup`) to automate terraform init, plan, and apply across all node directories.
    3. Monitor the terminal output for Terraform provisioning status.

## Verify Cluster Deployment and Initial Configuration <a href="#task-asc_2dw_l3c" id="task-asc_2dw_l3c"></a>

1. Access the **Panorama UI** and navigate to **Managed Devices** and **Firewall Clusters** to confirm nodes are registered and the cluster is forming.
2. Monitor content and configuration pushes from Panorama through the node's CLI (show jobs all) and Panorama's task manager.
3. Confirm the cluster is online and functional after auto-commit and content installation jobs complete.

<figure><img src="../../.gitbook/assets/hsf-kvm7.png" alt=""></figure>
