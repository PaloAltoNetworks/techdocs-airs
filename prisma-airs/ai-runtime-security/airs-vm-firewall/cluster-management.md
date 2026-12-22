---
description: Learn about the horizontal and vertical scaling of nodes in a KVM HSF cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/cluster-management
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

# Cluster Management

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

**Horizontal Scale Out (Add Node):**

{% stepper %}
{% step %}
Log in to **Strata Cloud Manager** and select **Insights** > **Deployment**.
{% endstep %}

{% step %}
Select **Private Cloud KVM** and select **Modify an Existing Firewall Cluster**.
{% endstep %}

{% step %}
Select the HSF cluster you wish to modify and click **Next**.
{% endstep %}

{% step %}
Modify the parameters you wish to change such as Number of vCPUs, memory, image path and so on.
{% endstep %}

{% step %}
Click **Create Terraform Template** and then **Download Terraform template**.

{% hint style="info" icon="file-pen" %}
The parameters that are greyed out are not modifiable. You may choose to Clone an existing Terraform as a template.
{% endhint %}

<figure><img src="../../.gitbook/assets/hsf-kvm8.png" alt=""></figure>
{% endstep %}

{% step %}
Download the new, updated ZIP file from Strata Cloud Manager.
{% endstep %}

{% step %}
Unzip and overwrite existing files in the deployment directory, preserving `.tfstate`.
{% endstep %}

{% step %}
Go to the new node's directory and run terraform init, terraform plan, terraform apply.

{% hint style="info" icon="file-pen" %}
* Avoid running terraform apply on the folder containing nodes that are already deployed. This operation is not supported for existing deployments.
* You can also use the deploy-cluster.sh script for this if using the remote deployment. This script is not relevant for local deployments.
{% endhint %}
{% endstep %}
{% endstepper %}

## Horizontal Scale In (Delete Node) <a href="#task-nvv_ffw_l3c" id="task-nvv_ffw_l3c"></a>

Deleting a node requires you to:

* Manually delicense the firewall
* Manually remove the node from the Panorama

Execute the following steps in the order listed below:

1. **Manually delicense the firewall -** You can manually delicense the firewall using the Licensing API key through UI or CLI:
   * UI - De-licensing requires the 'Licensing API' key to be configured on the Panorama. This key can be [obtained from CSP](../../../vm-series/activation-and-onboarding/vm-series-models/deactivate-the-licenses/deactivate-vm.md).
   * CLI - Execute the command:

     ```
     request batch license deactivate VM-Capacity mode auto devices <serial-number>
     ```
2. **Note Serial Number** - Record the serial number of the node to be deleted.
3. **Terraform Destroy** - Open the respective node's directory and run terraform destroy.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>All terraform commands need to be executed by sudo user.</p></div>
4. **Cleanup**:
   1. Delete Folder: Remove the respective node folder from the local system.
   2. Update Strata Cloud Manager: Remove the node from the Strata Cloud Manager template configuration.
   3. Panorama/CSP Cleanup: Manually remove the node from Panorama (device group, template stack, log collector group, cluster, mgt-config)

      using the following commands:

      <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Execute the following commands in configure mode.</p></div>

      ```
      delete device-group <device-group-name> devices <serial-number>
      ```

      ```
      delete template-stack <template-stack-name> devices <serial-number>
      ```

      ```
      delete log-collector-group <lc-name> devices <serial-number>
      ```

      ```
      delete mgt-config devices <serial-number>
      ```

      ```
      delete cluster <cluster-name> devices <serial-number>
      ```

      ```
      commit
      ```
5. Release CSP Credits: Manually release the credits associated with the deleted node's serial number.

## Cluster Delete <a href="#task-enc_xgw_l3c" id="task-enc_xgw_l3c"></a>

The cluster can be deleted using:

* Local Deployment - To remove all cluster nodes, follow the same steps as for a Horizontal Scale In. This involves:
  1. Delicensing
  2. Panorama cleanup
  3. Running terraform destroy sequentially within each folder
* Instead of running terraform destroy in each folder (as in step 3 for local deployment), execute the script `./deploy_cluster.sh destroy.` This script will perform the terraform destroy operation for all nodes and provide a final summary.

Additionally, after all references on Panorama have been removed, execute the `delete cluster` command to finalize the removal of the cluster. This deletion can also be performed through the UI, followed by a commit to Panorama.

{% code overflow="wrap" %}
```
delete cluster <cluster-name>
```
{% endcode %}

{% code overflow="wrap" %}
```
commit
```
{% endcode %}

## Vertical Scaling (Resource Update) <a href="#task-mhw_23w_l3c" id="task-mhw_23w_l3c"></a>

1. Power off the KVM instance for the node.
2. Manually modify vCPU, memory, or network interface parameters on the KVM host using the virt-manager or CLI.
3. Power on the KVM instance.
4. Update corresponding parameters in the **Strata Cloud Manager** template for consistency.

{% hint style="warning" icon="circle-exclamation" %}
Applying Terraform after changing variables such as vCPU or memory is not recommended. Doing so may not only prevent the changes from taking effect but could also result in the destruction of the cluster.
{% endhint %}

## Interface Attachor Detach (P-Nodes Only) <a href="#task-txz_k3w_l3c" id="task-txz_k3w_l3c"></a>

1. Power off the VM.
2. Manually attach or detach interfaces using libvirt commands.
3. Power on the VM.

## Upgrade or Downgrade Software <a href="#task-gvn_43w_l3c" id="task-gvn_43w_l3c"></a>

1. Ensure all existing nodes have transitioned to the new image through the Panorama update process.
2. Update the **Strata Cloud Manager** template with the new image name.
3. New nodes added through Strata Cloud Manager will use the new image; existing nodes will need to be [manually upgraded](../../../pan-os/11-1/pan-os-upgrade/upgrade-the-vm-series-firewall/upgrade-the-vm-series-pan-os-software-using-panorama.md), one node upgrade at a time, starting with lowest node1 and going to next node ID through **Panorama** > **Managed devices**.
