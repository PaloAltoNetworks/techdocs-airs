---
description: The Software Firewall Orchestration plugin is introduced to orchestrate the HSF Cluster deployments in ESXi environments.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-hsf-using-software-firewall-orchestration-plugin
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

# HSF Deployment with Software Firewall Orchestration Plugin

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits

<i class="fa-clone">:clone:</i> HSF subscription license
{% endcolumn %}
{% endcolumns %}

The Software Firewall Orchestration plugin is introduced to orchestrate the HSF Cluster deployments in ESXi environments. Using the Software Firewall Orchestration plugin you can configure, deploy, update, and monitor your HSF cluster. You can also autoscale and manage software migrations in the Prisma AIRS firewall cluster using this plugin.

The following are the prerequisites to deploy the HSF:

## Plugin Prerequistes <a href="#concept-p1l_fb5_lgc" id="concept-p1l_fb5_lgc"></a>

You will need to install three plugins:

* Software Firewall Orchestration plugin version 1.0.1 - The main plugin used to orchestrate HSF.
* Clustering plugin version 3.0.0 - For visibility, monitoring and to obtain metric data needed for autoscaling.
* VM-Series plugin on Panorama version 6.0.1 - To establish communication with the VM-Series plugin on your firewalls.

<figure><img src="../../.gitbook/assets/hsf-plugins.png" alt=""></figure>

## Prerequistes on ESXi <a href="#concept-s55_4b5_lgc" id="concept-s55_4b5_lgc"></a>

You will need to install three plugins:

* **vCenter**: Add ESXi servers to the vCentre by navigating to Datacentre —> vSphere Cluster —-> ESXi Server hosts. vCenter credentials must have global level administrator privileges for cluster deployment.You can now enable a user to create successful deployments using the orchestration plugin without granting them full administrator privileges for the vSphere cluster, host, or content library. Configure the necessary roles by following these steps.
  * [Create a role on vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vsphere-security/vsphere-permissions-and-user-management-tasks/using-roles-to-assign-privileges/create-a-custom-role.html) with the following permissions:
    1. Content Library: Download files, View configuration settings
    2. Datastore: Allocate space, Browse datastore
    3. Host:

       Configuration: Network configuration
    4. Network: Assign network
    5. Resource: Assign virtual machine to resource pool
    6. vApp: Import
    7. Virtual machine:
       * Change Configuration: Add existing disk, Add new disk, Add or remove device, Advanced configuration, Change CPU count, Change Memory, Change Settings, Change resource
       * Edit Inventory: Create from existing, Remove
       * Interaction: Guest operating system management by VIX API, Power off, Power on
  * [Create a User.](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vcenter-configuration/configuring-vcenter-server-using-the-appliance-shell/managing-local-user-accounts-in-vcenter-server/create-a-local-user-account-in-vcenter-server.html)
  * Open Global Permissions, select the newly created user, and [assign the created role](https://knowledge.broadcom.com/external/article/316586/creating-and-assigning-a-role-with-privi.html). Ensure the **Propagate to children** option is selected.
  * Use this user and the corresponding password while onboarding the setup within the Orchestration plugin. This is required to create a deployment.

  <figure><img src="../../.gitbook/assets/vcenter-prereq.png" alt=""></figure>
* **vCenter and ESXi version**: The plugin supports vCenter version 7.0+ and ESXi version 7.0.
* **vSphere cluster with ESXI servers**: All ESXi servers in a vSphere cluster must have identical host resources, network resources.
* **Port Groups**: Ensure that the port group and network is configured and available for the ESXi servers vNIC. Configure the portgroups with the same name across all the hosts. You can configure a standard switch or distributed switch.Create the following vSwitch and Port groups for the interfaces of the deployed resources.
  * Management
  * Cluster Control Interconnect
  * Cluster Traffic Interconnect
  * Data Interfaces

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You will need a minimum of three port groups for management, cluster control link, and cluster traffic link for the firewalls in the cluster. You may use the rest of the port groups to the data links.</p></div>

    <figure><img src="../../.gitbook/assets/vcenter-prereq2.png" alt=""></figure>
  * Ensure to set the MAC address changes of the Management VSwitch to accept config.
  * Cluster Traffic Interconnect interface is to be set between 2000 to 9000 MTU in ESXi environments.
* **vSphere Cluster**:
  * Create 1-2 vSphere Clusters – Based on cluster deployment needs, both P-Nodes and S-Nodes can be deployed in the same or separate vSphere clusters. Ensure to have at least one dedicated [vCenter cluster created](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vcenter-and-host-management/organizing-your-inventory-host-management/creating-and-configuring-clusters-host-management.html) on vCenter and have the ESXi hosts added to it before you go ahead with the VM HSF Cluster deployment.
  * All the hosts in a vCenter cluster must be identical (host resources, network, and so on).
  * Create an iSCSI [shared storage on the vCENTER](https://infohub.delltechnologies.com/en-us/l/smartfabric-storage-software-deployment-guide/create-datastore-for-esxi-host-3/) for multiple hosts to download the image from a common location.

    Shared storage can be used with multiple host deployment, to download the image from a common location. The P-Node and S-Node deployment happens using the shared storage. Alternatively, local datastore can also be used. All the hosts in the same cluster should have the same name for local datastore (for example, datastore, datastore(1), and so on).

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Ensure that the iSCSI drive is visible in the datastore of all the hosts in the cluster. It is recommended that you use a 10 gig link for your shared storage, for faster completion of the cluster deployment.</p></div>
  * **Image**: Ensure to upload the OVA image of Prisma AIRS in the vCenter **local** content library.

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If the OVA deployment times out on the vCenter content library, ensure to <a href="https://knowledge.broadcom.com/external/article/318566/exporting-a-vm-as-ovf-template-to-conten.html">increase the timeout</a> to greater than 20 mins.</p></div>

    <figure><img src="../../.gitbook/assets/vcenter-prereq3.png" alt=""></figure>
  * Credentials with **administrator** permission for VM HSF deployment.
  * If you are using Intel 810 SR-IOV, ensure to configure more queues (around 16).

## Panorama Requirements <a href="#concept-e1q_2f5_lgc" id="concept-e1q_2f5_lgc"></a>

* License authcode with HSF subscription.

* Configure license API-key on panorama to delicense the deleted VMs as part of the undeploy workflow or scale-in event - [generate licensing API.](../../../vm-series/activation-and-onboarding/vm-series-models/licensing-api/manage-the-licensing-api-key.md)

  `request license api-key set key <key>`

* (optional) **Log Collector Group**: Create a log collector group.
* **Template**:
  * Policy template: Create a template for cluster nodes external interfaces and policies
  * Custer Template - The Software Firewall Orchestration plugin will automatically deploy a fixed template. This template contains interfaces for cluster traffic ports based on the required config for AI-Gateways to enable traffic flow. For SRIOV, clone and modify the fixed template which contains the cluster traffic interconnect

    interface config for all nodes.

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li><p>You may choose the fixed template created by the plugin <code>AI-HSF-CLUSTERING-DO-NOT-MODIFY.</code></p></li><li><p>If you are using SRIOV, then clone the <code>AI-HSF-CLUSTERING-DO-NOT-MODIFY</code> template and make the necessary changes to it and then choose the new cloned template.</p></li><li><p>By default, the fixed template is for VMxNet3 deployments and the first Interface (eth1/1 ) is used for Cluster traffic Interconnect. For SRIOV based deployments or if you change the CT interface to a different one, then a fixed template can be cloned or edited to change the Cluster Traffic for each node.</p></li></ul></div>

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>Download the same content on the Local and Device Deployment page of the Panorama.</li><li>Schedule Download and Install of App&amp;Thread and AV at the same time on both local and Device Deployment page of the Panorama.</li></ul></div>

    <figure><img src="../../.gitbook/assets/vcenter-prereq4.png" alt=""></figure>
* Clustering plugin should be installed on Panorama - This is needed to obtain metric data needed for autoscaling and for firewall cluster visibility.
* Commit the vCenter credentials and check the validity of the onboarded credentials.
