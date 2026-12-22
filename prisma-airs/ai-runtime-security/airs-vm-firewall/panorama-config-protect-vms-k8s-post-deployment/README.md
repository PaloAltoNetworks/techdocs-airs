---
description: Panorama configurations to secure your VM workloads/vNets and Kubernetes clusters after you deploy Panorama managed Prisma AIRS AI Runtime Firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment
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

# Panorama Post-Deployment Configuration for VM Workloads and Kubernetes Clusters

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)
{% endcolumn %}
{% endcolumns %}

This page covers the configurations you need to secure your VM workloads/vNets and Kubernetes clusters, and route traffic after you apply the Panorama-managed deployment Terraform template in your cloud environment.

On this page, you will:

* Configure the following in Panorama:
  * Interfaces
  * Zones
  * NAT Policy
  * Routers
  * Security Policies
* Secure VM workloads only for public clouds
* Secure Kubernetes clusters in public and private clouds
* Install a Kubernetes application with Helm

<details>

<summary>(Optional) Configure labels in your cloud environment for manual deployments.</summary>

The deployment Terraform you generate from Strata Cloud Manager, automatically adds the required labels to organize your Prisma AIRS AI Runtime Firewall. For manual deployments, ensure you have the following labels (key-value pairs) in your Terraform template.

* Add the following labels (key-value pairs) under Tags in the Terraform template file under your downloaded path \`\<azure|aws-deployment-terraform-path>/architecture/security\_project/terraform.tfvars\`. The value of these keys must be unique.
* For **GCP**: \`paloaltonetworks\_com-trust\` and \`paloaltonetworks\_com-occupied\`.
* For **Azure** and **AWS**: \`paloaltonetworks.com-trust\` and \`paloaltonetworks.com-occupied\`.
* Ensure the network interface name in the security\_project Terraform is suffixed by \`-trust-vpc\`.

</details>

{% hint style="info" icon="file-pen" %}
Prisma AIRS AI Runtime Firewall is only supported for public clusters on GCP, Azure, and AWS cloud platforms and a few private clouds such as OpenShift, ESXi, and KVM.
{% endhint %}

Before proceeding, complete the following steps:

* Complete the steps in [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md) for your cloud to save and download the Terraform template.
* Unzip and navigate to the \`\<unzipped-folder>\` that has the following structure:

  ```
  |____architecture
      |____LICENSE
      |____README.md
      |____security_project
      |____application_project
      |____helm
  |____modules
  ```
* Enable SSL/TLS decryption on Prisma AIRS AI Runtime Firewall to decrypt traffic between AI applications and AI models using [Configure an SSL/TLS Service Profile](../../../../ngfw/administration/certificate-management/configure-ssl-tls-service-profile/README.md#configure-an-ssltls-service-profile-pan-os) in Panorama (**Device** > **Certificate Management** > **SSL/TLS Service Profile**).
* [Add a Template](../../../../panorama/administration/manage-firewalls/manage-templates-and-template-stacks/add-a-template.md) and [configure a Template stack](../../../../panorama/administration/manage-firewalls/manage-templates-and-template-stacks/configure-a-template-stack.md) in Panorama.
* [Add a Device group](../../../../panorama/administration/manage-firewalls/manage-device-groups/add-a-device-group.md) in Panorama.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>After you create a template stack and a device group in Panorama, the first <a href="../../../../panorama/administration/administer-panorama/commit-selective-configuration-changes-for-managed-devices.md"><strong>Commit</strong></a><strong>All Changes</strong> pushes all the configuration changes to the Panorama managed firewall.</li><li><p>You can also <a href="../../../../panorama/administration/manage-firewalls/schedule-a-configuration-push-to-managed-firewalls.md">schedule a Configuration Push to Managed Firewalls</a> after <a href="../deploy-panorama-managed-airs-firewall.md">deploying an AI network intercept managed by Panorama</a>, and then select <strong>Commit -&gt; Commit to Panorama</strong> and <strong>Commit -&gt; Push to Devices.</strong>(This flexibility allows you to decide the order of operations that best suits your deployment workflow.)</p><p>Select the AI Runtime Security platform under Device Groups in the Push Scope Selection.</p></li></ul></div>

{% tabs %}
{% tab title="GCP" %}
Prisma AIRS AI Runtime Firewall post-deployment configurations in Panorama and GCP to protect VM workloads and Kubernetes clusters.

This guide provides step-by-step instructions to configure Panorama for securing VM workloads and Kubernetes clusters in GCP. The configurations include setting up interfaces, zones, NAT policies, virtual routers, and security policies.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Panorama

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall in GCP](../../airs-managed-saas-firewall/add-ai-instance-for-gcp.md)

{% stepper %}
{% step %}
**Configure Interfaces**:

1. [Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
2. Go to Network > [Interfaces](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
3. Configure Ethernet Interfaces: [Configure a Layer 3 Interface](../../../../ngfw/networking/configure-interfaces/layer-3-interfaces/configure-layer-3-interfaces/README.md#iddbbbe6ae-7fb2-44bc-969c-aa88a84e5088) for eth1/1 and eth1/2:
   * Interfaces: eth1/1 and eth1/2
   * Location: Specify the location if applicable
   * Interface Type: Layer3
   * IP Address: Dynamic (DHCP Client)
4. Select [Network > Interfaces > Loopback](https://docs.paloaltonetworks.com/pan-os/11-2/pan-os-web-interface-help/network/network-interfaces-loopback):
   * In **IPv4s**, enter the private IP address of the ILB (Internal Load Balancer).
   * Set **Security Zone** to trust for eth1/2 and untrust for eth1/1.
   * Ensure VR (Virtual Router) is set to default or the same as eth1/2.
{% endstep %}

{% step %}
Configure [Zones](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md#idd5f608e0-6f9f-4438-8526-23d34d00b01a).
{% endstep %}

{% step %}
Configure a [logical router](../../../../ngfw/help/11-2/network/network-routing-logical-routers/network-routing-logical-routers-bgp.md):

1. Create a Logical Router and add the Layer 3 interfaces (eth1/1 and eth1/2).
2. Configure a Static Route with the ILB static IP addresses for routing. Use the trust interface gateway IP address.

You don’t have to configure the Virtual router, as advanced routing is enabled on Prisma AIRS AI Runtime Firewall, by default.
{% endstep %}

{% step %}
Add a [security policy](https://docs.paloaltonetworks.com/pan-os/11-2/pan-os-web-interface-help/policies/policies-security/creating-and-managing-policies). Set the action to **Allow**.

Ensure the policy allows [health checks](../../../../panorama/administration/manage-firewalls/device-monitoring-on-panorama/README.md) from the GCP Load Balancer (LB) pool to the internal LB IP from Panorama. Check session IDs to ensure the firewall responds correctly on the designated interfaces.

Select **Commit** > **Commit and Push** to push the policy configurations to Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Configurations to Secure VM Workloads <a href="#task-nc1_nwh_42c" id="task-nc1_nwh_42c"></a>

{% stepper %}
{% step %}
[Configure Static Routes](https://docs.paloaltonetworks.com/pan-os/11-2/pan-os-web-interface-help/network/network-virtual-routers/static-routes) for VPC endpoints.

1. **For VPC subnet**:
   * **Edit** the **IPv4 Static Routes** and add the VPC IPv4 range CIDR subnets route.
   * Set the **Next Hop** as eth1/2.
   * Set the **Destination** as the trust subnet gateway IP from Strata Cloud Manager.
   * **Update** the static route.

   **Save** the Logical Router.
{% endstep %}

{% step %}
Push the policy configurations to the Prisma AIRS AI Runtime Firewall managed by Panorama ([Panorama > Scheduled Config Push](../../../../ngfw/help/10-2/network/network-virtual-routers/README.md)).
{% endstep %}
{% endstepper %}

## Configurations to Secure Kubernetes Clusters <a href="#id_lp4_wwh_42c" id="id_lp4_wwh_42c"></a>

{% stepper %}
{% step %}
Add pod and service IP Subnets to Prisma AIRS AI Runtime Firewall trust firewall rules:

1. Get the IP addresses for the pod and service subnets:

&#x200B;

1. Select **Kubernetes Engine** > **Clusters**.
2. Select a Cluster and copy the **Cluster Pod IPv4** and **IPv4 Service range** IP addresses.

   <figure><img src="../../../.gitbook/assets/kubernetes-clustes-cidr-ipv4.png" alt=""></figure>
{% endstep %}

{% step %}
To save and download the Terraform template, follow the section on [Deploy Prisma AIRS AI Runtime Firewall in GCP](../../airs-managed-saas-firewall/add-ai-instance-for-gcp.md).
{% endstep %}

{% step %}
Edit the Terraform template to allow the following IP addresses in your VPC network firewall rules:

* Open the `<unzipped-folder>/architecture/security_project` directory.
* Edit the \`terraform.tfvars\` file to add the copied IP addresses list to your \`source\_ranges\`.

  ```
  firewall_rules = {
        allow-trust-ingress = {
          name             = "allow-trust-vpc"
          source_ranges    = ["35.xxx.0.0/16", "130.xxx.0.0/22", "192.xxx.0.0/16", "10.xxx.0.0/14", "10.xx.208.0/20"] # 1st 2 IPs are for health check packets. Add APP VPC/Pod/Service CIDRs
          priority         = "1000"

         allowed_protocol = "all"
          allowed_ports    = []
        }
  }
  ```
{% endstep %}

{% step %}
Apply Terraform:

{% code overflow="wrap" %}
```
terraform init
terraform plan
terraform apply
```
{% endcode %}
{% endstep %}

{% step %}
Add [Static Routes](https://docs.paloaltonetworks.com/pan-os/11-2/pan-os-web-interface-help/network/network-virtual-routers/static-routes) on the logical router for Kubernetes workloads:

1. **Pod Subnet**:
   * **Edit** the **IPv4 Static Routes** and add a route with the Pod IPv4 range CIDR.
   * Set the **Next Hop** as eth1/2 (trust interface).
   * Set the **Destination** as the trust subnet gateway IP from Panorama.

&#x200B;

1. **Service Subnet**

* **Edit** the **IPv4 Static Routes** add a route with the IPv4 Service range CIDR.
* Set the **Next Hop** as eth1/2 (trust interface).
* Set the **Destination** as the trust subnet gateway IP from Panorama.
{% endstep %}

{% step %}
Add [source NAT policy](../../../../ngfw/networking/nat/configure-nat/translate-internal-client-ip-addresses-to-your-public-ip-address-source-dipp-nat.md) for outbound traffic:

* Source Zone: Trust
* Destination Zone: Untrust (eth1/1)
* Policy Name: trust2untrust or similar.
* Set the Interface to eth1/1. (The translation happens at eth1/1).

  If needed, create a complementary rule for the reverse direction (for example, untrust2trust).
{% endstep %}

{% step %}
Push the policy configurations to Prisma AIRS AI Runtime Firewall managed by Panorama ([Panorama > Scheduled Config Push](../../../../ngfw/help/11-1/panorama-web-interface/panorama-scheduled-config-push/README.md)).

If you have a Kubernetes cluster running, follow the section to install a Kubernetes application with Helm.
{% endstep %}
{% endstepper %}

## Secure a Kubernetes Application with Helm <a href="#task-swp_jd2_scc" id="task-swp_jd2_scc"></a>

{% stepper %}
{% step %}
Go to the downloaded tar file and extract the contents:

{% code overflow="wrap" %}
```
tar -xvzf <your-terraform-download.tar.gz>
```
{% endcode %}
{% endstep %}

{% step %}
Go to the appropriate Helm directory based on your deployment configuration:

* For VPC-level security:

  ```
  cd <unzipped-folder>/architecture/helm
  ```
* For namespace-level security with traffic steering inspection:

  ```
  cd <unzipped-folder>/architecture/helm-<complete-app-name-path>
  ```

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>Open each Helm application folder. When you configure traffic steering inspection, separate Helm charts are generated for each protected namespace, allowing granular security policies per application.</li><li>GKE Autopilot clusters do not support Helm deployments due to restrictions on modifying the kube-system namespace.</li></ul></div>
{% endstep %}

{% step %}
Install the Helm chart using the appropriate command:

* For VPC-level security:

  ```
  helm install ai-runtime-security helm --namespace kube-system --values helm/values.yaml
  ```
* For namespace-level security with traffic steering inspection:

  ```
  helm install ai-runtime-security helm-<complete-app-name-path> --namespace kube-system --values helm-<complete-app-name-path>/values.yaml
  ```

  Repeat this command for each namespace-specific Helm chart generated during the deployment process.

This creates a container network interface (CNI), but doesn’t protect the container traffic until you annotate the application \`yaml\` or \`namespace\`.
{% endstep %}

{% step %}
Verify the Helm installation:

{% code overflow="wrap" %}
```
#List all Helm releases
helm list -A

#Ensure the output shows your installation with details such as:
NAME                    NAMESPACE      REVISION  UPDATED                   STATUS      CHART                         APP VERSION
ai-runtime-security     kube-system    1         2024-08-13 07:00 PDT      deployed   ai-runtime-security-0.1.0    11.2.2
```
{% endcode %}
{% endstep %}

{% step %}
Check the pod status:

{% code overflow="wrap" %}
```
kubectl get pods -A
#Verify that the pods with names similar to `pan-cni-*****` are present.
```
{% endcode %}
{% endstep %}

{% step %}
Check the endpoint slices:

{% code overflow="wrap" %}
```
kubectl get endpointslice -n kube-system

#Confirm that the output shows an ILB IP address:
NAME             ADDRESSTYPE PORTS   ENDPOINTS            AGE
my-endpointslice IPv4      80/TCP  10.2xx.0.1,10.2xx.0.2 12h
```
{% endcode %}
{% endstep %}

{% step %}
Verify the Kubernetes resources were created properly:

{% code overflow="wrap" %}
```
a. Check the service accounts

kubectl get serviceaccounts -n kube-system | grep pan

b. Check the secrets

kubectl get secrets -n kube-system | grep pan

c. Check the services:

`kubectl get svc -n kube-system | grep pan`
```
{% endcode %}

You should see resources like pan-cni-sa (service accounts), pan-plugin-user-secret (secrets), and pan-ngfw-svc (service).
{% endstep %}

{% step %}
Annotate at the pod level in your application `yaml` so that the traffic from the pod is redirected to the Prisma AIRS AI Runtime Firewall for inspection.

Annotate the pod using the below command:

* For VPC-level security:

  ```
  kubectl annotate namespace <namespace-to-be-annotated> paloaltonetworks.com/firewall=pan-fw
  ```
* For namespace-level security with traffic steering inspection:

  ```
  kubectl annotate pods --all paloaltonetworks.com/subnetfirewall=ns-secure/bypassfirewall
  ```

Ensure every pod has this annotation to be moved to the ‘protected’ state across all cloud environments.

Restart the existing application pods after applying Helm and annotating the pods for all changes to take effect. This enables the firewall to inspect the pod traffic and secure the containers.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Azure" %}
Prisma AIRS AI Runtime Firewall post deployment configurations in Panorama and Azure to protect VM workloads and Kubernetes clusters.

This guide provides step-by-step instructions to configure Panorama for securing VM workloads and Kubernetes clusters in Azure. The configurations include setting up interfaces, zones, NAT policies, virtual routers, and security policies.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Panorama

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall in Azure with Terraform](../../airs-managed-saas-firewall/add-ai-instance-for-azure.md)

## Configure Panorama <a href="#task-ypw_m13_42c" id="task-ypw_m13_42c"></a>

### Interfaces

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Select **Network**[Interfaces](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Set the **Configuration Scope** to your AI Runtime Security folder.
{% endstep %}

{% step %}
Select **Add Interface**.

**In the Ethernet tab, Configure a Layer 3 Interface for eth1/1(trust) and eth1/2(untrust):**

* Enter Interface Name (Create interfaces for both eth1/1(trust) and eth1/2(untrust) interfaces).
* Select **Layer3 Interface type**.
* In Logical Routers, select \`lr-private\` for eth1/1 and \`lr-public\` for eth1/2.
* In Zone, select **trust** for eth1/1 and **untrust** for eth1/2.
* Select **DHCP Client** type under IPV4 address.
* Enable **IPV4** for both eth1/1 and eth1/2 interfaces.
* For eth1/2 (untrust) only, enable **Automatically create default route pointing to default gateway provided by server**.
* Select **Advanced Settings** > **Other Info**.
* Select a **Management Profile** switch **HTTPS** enabled under **Administrative Management Services** or create a new one:
* **Add**.

**Configure Network > Interfaces > Loopback to receive health checks from each load balancer:**

* Select the **Logical Routers**.
* Set the trust **Zone** for private Logical Router and untrust Zone for the public **Logical Router**.
* In the **IPv4s** section, enter the private IP address of the Internal Load Balancer (ILB).

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>This IP address is in the output displayed after successfully deploying the `security_project` Terraform, as described in the <a href="../../airs-managed-saas-firewall/add-ai-instance-for-azure.md">Deploy AI Runtime Security Firewall in Azure</a> page.</p></div>
* Expand **Advanced Settings** > **Management Profile** and add your allow-health-checks profile.
* **Add** or **Save**.
{% endstep %}
{% endstepper %}

### Zones

{% stepper %}
{% step %}
Configure [Zones](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md#idd5f608e0-6f9f-4438-8526-23d34d00b01a) (**Network** > **Zones**).
{% endstep %}

{% step %}
Select **Add Zone**.
{% endstep %}

{% step %}
Enter a **Name**.
{% endstep %}

{% step %}
Select **Layer3** Interface type.
{% endstep %}

{% step %}
In Interfaces, add $eth1 interface for trust zone and $eth2 interface for untrust zone.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

### NAT

Configure the NAT policies for inbound and outbound traffic:

{% stepper %}
{% step %}
Configure [NAT policy](../../../../ngfw/networking/nat/configure-nat/README.md) for inbound traffic:

1. Enter a **Name** indicating inbound traffic (for example, inbound-web).
2. **Original Packet:**
   * In **Source** zones, click add and select **untrust** zone **.**
3. **Destination**:
   * select **untrust Zone**.
   * Select **any Interface**.
   * In **Addresses**, click the add (+) icon and select the public Elastic Load Balancer (**ELB)** address.
4. Choose any **Service**.
5. **Translated Packet**:
   * In **Translation**, select **Both**.
   * In **Source Address Translation,** select the **Dynamic IP and Port** translation type.
   * In **choice,** select **Interface Address**.
   * In **Interface,** select **eth1(ethernet1/1)**.
   * In **Choice**, select **IP** address.
   * Set the **Static IP** address as the **Translation Type.**
   * Select the destination **Translated Address**.
6. **Save**.
{% endstep %}

{% step %}
**Configure NAT Policy for Outbound traffic**:

1. Enter a **Name** indicating outbound traffic (for example, outbound-internet).
2. **Original Packet**:
   * In **Source** zones, click add and select **trust** zone **.**
   * In **Addresses**, click the add (+) icon and select the app-vnet and the Kubernetes pods CIDR you want to secure.
3. **Destination**:
   * Select **untrust** destination zone.
   * Select **any** interface.
4. Choose any **Service.**
5. **Translated Packet**:
   * In **Translation,** select **Source Address Only**.
   * In **Source Address Translation,** select the **Dynamic IP and Port** translation type.
   * In **choice,** select **Interface Address**.
   * In **Interface,** select **eth2(ethernet1/2)**.
   * In **Choice,** select **IP** address.
6. **Save**.
{% endstep %}
{% endstepper %}

### Routers

Configure private and public virtual routers:

{% hint style="info" icon="file-pen" %}
Azure health probe fails with a single virtual router (VR). Create multiple VRs to ensure probe success.
{% endhint %}

{% stepper %}
{% step %}
Configure routing in Panorama (**Network** > **Logical Routers** > **Router Settings**):
{% endstep %}

{% step %}
Enter a **Name** indicating private and public routers (for example, lr-private and lr-public).
{% endstep %}

{% step %}
In **Interfaces,** select **eth1(ethernet1/1)** for lr-private route and **eth2(ethernet1/2)** for lr-public route.

{% hint style="info" icon="file-pen" %}
See the Interfaces section for information on configuring the $eth1 and $eth2 interfaces.
{% endhint %}
{% endstep %}

{% step %}
In **Advanced Settings**, select **Edit** to configure the **IPV4 Static Routes** for **lr-private** and **lr-public**.

1. Select **Add Static Route** and add the following routes:
2. **Application routing:**
   1. Enter a **Name (** for example, app-vnet).
   2. In **Destination,** enter the CIDR address of your application.
   3. In **Next Hop:**
      * For **lr-private**, in the **IP Address** field, enter the gateway IP address of the private interface (eth1/1).

        <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The gateway IP address is the first usable IP in the subnet's range (example, 192.168.1.1 for a /24 subnet). To find it, go to <strong>Azure Portal &gt; Virtual Networks &gt; [Your Virtual Network] &gt; Subnets &gt; [Private Subnet]</strong>.</p></div>
      * For lr-public, in the **Next Router** field, select \`lr-public\`.
   4. In **Interface,** select **eth1(ethernet1/1)** subnet for \`lr-private\` and **None** for \`lr-public\`.
3. **Default routing**:
   1. Enter a **Name**.
   2. In **Destination,** enter 0.0.0.0/0.
   3. In **Next Hop**:
      * For lr-private, in the **Next Router** field, enter \`lr-private\`.
      * For lr-public, in the **IP Address** field, enter the gateway IP address of the \`lr-public\` interface (eth1/2).
   4. In **Interface,** choose **None** for \`lr-private\` and **eth2(ethernet1/2)** for \`lr-public\`.
   5. **Add** or **Update**.
4. **Azure Load Balancer’s health probe**:
   1. Enter a **Name**.
   2. In **Destination,** enter the IP address of the Azure Load Balancer’s health probe (168.63.129.16/32).
   3. In **Next Hop,** select **IP Address** for vr-private and vr-public.
      * In **IP Address**, enter the gateway IP address of the corresponding interfaces.
   4. In **Interface**, select **eth1(ethernet1/1)** for lr-private and **eth2(ethernet1/2)** for lr-public.
5. Select **Add**.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

### Security Policy

{% stepper %}
{% step %}
Add a [security policy](https://docs.paloaltonetworks.com/pan-os/11-2/pan-os-web-interface-help/policies/policies-security/creating-and-managing-policies).

Ensure the policy allows health checks from the Azure Load Balancer (LB) pool to the internal LB IP from Panorama. Check session IDs to ensure the firewall responds correctly on the designated interfaces.
{% endstep %}

{% step %}
Select **Commit** > **Commit and Push** to push the policy configurations to the Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Configurations to Secure VM Workloads <a href="#task-jcf_vc2_scc" id="task-jcf_vc2_scc"></a>

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md)

Configure routes for vNet endpoints as explained in the Routers section above to ensure there is a route to your application.
{% endstep %}

{% step %}
Select **Commit** and **Push to Devices** to push the policy configurations to your Prisma AIRS AI Runtime Firewall managed by Panorama.
{% endstep %}

{% step %}
Create or update the NAT policy (see the NAT section above) to secure the VM workloads. Set the source address of the application you want to secure.
{% endstep %}
{% endstepper %}

## Configurations to Secure Kubernetes Clusters <a href="#task-cdg_hd2_scc" id="task-cdg_hd2_scc"></a>

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md)
{% endstep %}

{% step %}
Configure static routes (see the routes section above) on the Logical Router for Kubernetes workloads.
{% endstep %}

{% step %}
Follow the below configurations for pod and service subnets static routes for pod for the Kubernetes workloads:

1. Pod Subnet and Service subnet for lr-private:

<table>
<thead><tr><th width="97">Route Type</th><th width="97">Name</th><th width="96">Destination</th><th width="96">Next Hop</th><th width="155">Next Hop Value</th><th width="96">Interface</th></tr></thead>
<tbody>
<tr><td>Pod subnet</td><td>pod_route</td><td>Pod IPV4 range CIDR</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
<tr><td>Service subnet</td><td>service_route</td><td>172.16.0.0/24</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
</tbody>
</table>

2. Pod Subnet and Service subnet for lr-public:

<table data-header-hidden>
<thead><tr><th width="97"></th><th width="97"></th><th width="96"></th><th width="96"></th><th width="155"></th><th width="96"></th></tr></thead>
<tbody>
<tr><td>Route Type</td><td>Name</td><td>Destination</td><td>Next Hop</td><td>Next Hop Value</td><td>Interface</td></tr>
<tr><td>Pod subnet</td><td>pod_route</td><td>Pod IPV4 range CIDR</td><td>Next Router</td><td>lr-public</td><td>None</td></tr>
<tr><td>Service subnet</td><td>service_route</td><td><em>172.16.0.0/24</em></td><td>Next Router</td><td>lr-public</td><td>None</td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Using the NAT policy defined in the above section, secure the Kubernetes clusters and set the source address of the Kubernetes pods CIDR you want to secure.
{% endstep %}

{% step %}
Select **Commit** and **Push to Devices** to push the policy configurations to your Prisma AIRS AI Runtime Firewall managed by Panorama.
{% endstep %}
{% endstepper %}

## Secure a Kubernetes Application with Helm <a href="#task-swp_jd2_scc" id="task-swp_jd2_scc"></a>

This section covers how to install and configure the Helm chart to secure your Kubernetes applications based on the protection level you selected during [deployment](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md).

The Helm chart installation process and directory structure vary depending on whether you selected VPC-level protection or namespace-level protection with traffic steering inspection. VPC-level protection secures all applications within the VPC, while namespace-level protection with traffic inspection provides granular control over specific application traffic flows and CIDR-based inspection rules.

Your deployment configuration determines the specific Helm chart structure and commands required for your environment.

{% stepper %}
{% step %}
Go to the downloaded tar file and extract the contents:

{% code overflow="wrap" %}
```
tar -xvzf <your-terraform-download.tar.gz>
```
{% endcode %}
{% endstep %}

{% step %}
Go to the appropriate Helm directory based on your deployment configuration:

* For VPC-level security:

  ```
  cd <unzipped-folder>/architecture/helm
  ```
* For namespace-level security with traffic steering inspection:

  ```
  cd <unzipped-folder>/architecture/helm-<complete-app-name-path>
  ```

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Open each Helm application folder. When you configure traffic steering inspection, separate Helm charts are generated for each protected namespace, allowing granular security policies per application.</p></div>
{% endstep %}

{% step %}
Install the Helm chart using the appropriate command:

* For VPC-level security:

  ```
  helm install ai-runtime-security helm --namespace kube-system --values helm/values.yaml
  ```
* For namespace-level security with traffic steering inspection:

  ```
  helm install ai-runtime-security helm-<complete-app-name-path> --namespace kube-system --values helm-<complete-app-name-path>/values.yaml
  ```

  Repeat this command for each namespace-specific Helm chart generated during the deployment process.

This creates a container network interface (CNI), but doesn’t protect the container traffic until you annotate the application \`yaml\` or \`namespace\`.

{% hint style="info" icon="file-pen" %}
Enable "Bring your own Azure virtual network" to discover Kubernetes-related vnets:

1. In Azure Portal, navigate to **Kubernetes services → \[Your Cluster\]→ Settings→ Networking**.
2. Under **Network configuration**, select **Azure CNI** as the Network plugin, then enable **Bring your own Azure virtual network**.
{% endhint %}
{% endstep %}

{% step %}
Verify the Helm installation:

{% code overflow="wrap" %}
```
#List all Helm releases
helm list -A

#Ensure the output shows your installation with details such as:
NAME                    NAMESPACE      REVISION  UPDATED                   STATUS      CHART                         APP VERSION
ai-runtime-security     kube-system    1         2024-08-13 07:00 PDT      deployed   ai-runtime-security-0.1.0    11.2.2
```
{% endcode %}
{% endstep %}

{% step %}
Check the pod status:

{% code overflow="wrap" %}
```
kubectl get pods -A
```
{% endcode %}

Verify that the result of the above command lists the pods with names similar to \`pan-cni-\*\*\*\*\*\`.
{% endstep %}

{% step %}
Check the endpoint slices:

{% code overflow="wrap" %}
```
kubectl get endpointslice -n kube-system

#Confirm that the output shows an ILB IP address:
NAME             ADDRESSTYPE PORTS   ENDPOINTS            AGE
my-endpointslice IPv4      80/TCP  10.2xx.0.1,10.2xx.0.2 12h
```
{% endcode %}
{% endstep %}

{% step %}
Verify the Kubernetes resources were created properly:

{% code overflow="wrap" %}
```
a. Check the service accounts

kubectl get serviceaccounts -n kube-system | grep pan

b. Check the secrets

kubectl get secrets -n kube-system | grep pan

c. Check the services:

`kubectl get svc -n kube-system | grep pan`
```
{% endcode %}

You should see resources like pan-cni-sa (service accounts), pan-plugin-user-secret (secrets), and pan-ngfw-svc (service).
{% endstep %}

{% step %}
Annotate at the pod level in your application `yaml` so that the traffic from the pod is redirected to the Prisma AIRS AI Runtime Firewall for inspection.

Annotate the pod using the below command:

* For VPC-level security:

  ```
  kubectl annotate namespace <namespace-to-be-annotated> paloaltonetworks.com/firewall=pan-fw
  ```
* For namespace-level security with traffic steering inspection:

  ```
  kubectl annotate pods --all paloaltonetworks.com/subnetfirewall=ns-secure/bypassfirewall
  ```

Ensure every pod has this annotation to be moved to the ‘protected’ state across all cloud environments.

Restart the existing application pods after applying Helm and annotating the pods for all changes to take effect. This enables the firewall to inspect the pod traffic and secure the containers.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="AWS" %}
Prisma AIRS AI Runtime Firewall post deployment configurations in Panorama and AWS to protect VM workloads and Kubernetes clusters.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Panorama

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security Firewall in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md)

## Configure Panorama <a href="#task-hth_4x5_42c" id="task-hth_4x5_42c"></a>

### Interfaces

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Go to Network > [Interfaces](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Set the **Configuration Scope** to your AI Runtime Security folder.
{% endstep %}

{% step %}
Select **Add Interface**.

**In the Ethernet tab, Configure a Layer 3 Interface for eth1/1(trust):**

* In Interface Name, enter eth1/1.
* Select **Layer3Interface type**.
* In Logical Routers, select \`vr-private\` for eth1/1.
* In Zone, select **trust** for eth1/1.
* Select **DHCP Client** type under IPV4 address.
* Enable **IPV4** for both eth1/1.
* Select **Advanced Settings** > **Other Info**.
* Select a **Management Profile** switch **HTTPS** enabled under **Administrative Management Services** or create a new one:
* **Add**.
{% endstep %}
{% endstepper %}

### Zone

{% stepper %}
{% step %}
Configure [Zones](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md#idd5f608e0-6f9f-4438-8526-23d34d00b01a) (**Network** > **Zones**).
{% endstep %}

{% step %}
Select **Add Zone**.
{% endstep %}

{% step %}
Enter a **Name**.
{% endstep %}

{% step %}
Select **Layer3** Interface type.
{% endstep %}

{% step %}
In Interfaces, add $eth1 interface for trust zone.
{% endstep %}

{% step %}
**Save**.
{% endstep %}
{% endstepper %}

### Security Policy

{% stepper %}
{% step %}
Add a [security policy](../../../../pan-os/11-1/pan-os-admin/policy/security-policy/create-a-security-policy-rule.md) and set the action to **Allow**.
{% endstep %}

{% step %}
Select **Commit** > **Commit and Push** to push the policy configurations to Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Secure a Kubernetes Application with Helm <a href="#task-swp_jd2_scc" id="task-swp_jd2_scc"></a>

This section covers how to install and configure the Helm chart to secure your Kubernetes applications based on the protection level you selected during [deployment](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md).

The Helm chart installation process and directory structure vary depending on whether you selected VPC-level protection or namespace-level protection with traffic steering inspection. VPC-level protection secures all applications within the VPC, while namespace-level protection with traffic inspection provides granular control over specific application traffic flows and CIDR-based inspection rules.

Your deployment configuration determines the specific Helm chart structure and commands required for your environment.

Before proceeding, complete the following steps:

* Go to your downloaded Terraform template and navigate to \`\<unzipped-folder>/architecture/helm\`.
* Apply Terraform for the \`security\_project\` as shown in the [Deploy Prisma AIRS AI Runtime Security in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md).

  Deploying the Terraform for the security project creates the GWLB endpoints in your AWS account.
* Open the \`values.yaml\` file found in the path: \`\<unzipped-folder>/architecture/helm\`.
* Update the \`endpoints1\` and \`endpoints2\` values with your GWLB endpoints IP addresses. Below is a sample \`values.yaml\` file:

  ```
  # Default values for ai-runtime-security.
  # This is a YAML-formatted file.
  # Declare variables to be passed into your templates.

  # Configure vpc endpoint per zone. This makes sure kubernetes
  # traffic is not sent across zone. Endpoints can be added or
  # removed based on requirements and zone availability.
  # GWLB VPC endpoint zone1 IP address.
  endpoints1: ""
  endpoints1zone: us-east-1a

  # GWLB VPC endpoint zone2 IP address.
  endpoints2: ""
  endpoints2zone: us-east-1b

  # PAN CNI image.
  cniimage: gcr.io/pan-cn-series/airs/pan-cni:latest

  # Resource namespace name.
  namespace: kube-system

  # Kubernetes ClusterID value range 1-2048.
  clusterid: 1
  ```
* Apply the helm chart by following the below steps.

{% stepper %}
{% step %}
Go to the downloaded tar file and extract the contents:

{% code overflow="wrap" %}
```
tar -xvzf <your-terraform-download.tar.gz>
```
{% endcode %}
{% endstep %}

{% step %}
Go to the appropriate Helm directory based on your deployment configuration:

* For VPC-level security:

  ```
  cd <unzipped-folder>/architecture/helm
  ```
* For namespace-level security with traffic steering inspection:

  ```
  cd <unzipped-folder>/architecture/helm-<complete-app-name-path>
  ```

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Open each Helm application folder. When you configure traffic steering inspection, separate Helm charts are generated for each protected namespace, allowing granular security policies per application.</p></div>
{% endstep %}

{% step %}
Install the Helm chart using the appropriate command:

* For VPC-level security:

  ```
  helm install ai-runtime-security helm --namespace kube-system --values helm/values.yaml
  ```
* For namespace-level security with traffic steering inspection:

  ```
  helm install ai-runtime-security helm-<complete-app-name-path> --namespace kube-system --values helm-<complete-app-name-path>/values.yaml
  ```

  Repeat this command for each namespace-specific Helm chart generated during the deployment process.

This creates a container network interface (CNI), but doesn’t protect the container traffic until you annotate the application \`yaml\` or \`namespace\`.
{% endstep %}

{% step %}
Verify the Helm installation:

{% code overflow="wrap" %}
```
#List all Helm releases
helm list -A

#Ensure the output shows your installation with details such as:
NAME                    NAMESPACE      REVISION  UPDATED                   STATUS      CHART                         APP VERSION
ai-runtime-security     kube-system    1         2024-08-13 07:00 PDT      deployed   ai-runtime-security-0.1.0    11.2.2
```
{% endcode %}
{% endstep %}

{% step %}
Check the pod status:

{% code overflow="wrap" %}
```
kubectl get pods -A
#Verify that the pods with names similar to `pan-cni-*****` are present.
```
{% endcode %}
{% endstep %}

{% step %}
Check the endpoint slices:

{% code overflow="wrap" %}
```
kubectl get endpointslice -n kube-system

#Confirm that the output shows an ILB IP address:
NAME             ADDRESSTYPE PORTS   ENDPOINTS            AGE
my-endpointslice IPv4      80/TCP  10.2xx.0.1,10.2xx.0.2 12h
```
{% endcode %}
{% endstep %}

{% step %}
Verify the Kubernetes resources were created properly:

{% code overflow="wrap" %}
```
a. Check the service accounts

kubectl get serviceaccounts -n kube-system | grep pan

b. Check the secrets

kubectl get secrets -n kube-system | grep pan

c. Check the services:

`kubectl get svc -n kube-system | grep pan`
```
{% endcode %}

You should see resources like pan-cni-sa (service accounts), pan-plugin-user-secret (secrets), and pan-ngfw-svc (service).
{% endstep %}

{% step %}
Annotate at the pod level in your application `yaml` so that the traffic from the pod is redirected to the Prisma AIRS AI Runtime Firewall for inspection.

Annotate the pod using the below command:

* For VPC-level security:

  ```
  kubectl annotate namespace <namespace-to-be-annotated> paloaltonetworks.com/firewall=pan-fw
  ```
* For namespace-level security with traffic steering inspection:

  ```
  kubectl annotate pods --all paloaltonetworks.com/subnetfirewall=ns-secure/bypassfirewall
  ```

Ensure every pod has this annotation to be moved to the ‘protected’ state across all cloud environments.

Restart the existing application pods after applying Helm and annotating the pods for all changes to take effect. This enables the firewall to inspect the pod traffic and secure the containers.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Secure Container Traffic in Private Cloud" %}
Use Prisma AIRS AI Runtime Firewall to secure container traffic in private clouds.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure container traffic deployed in private cloud using Prisma AIRS AI Runtime Firewall

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Panorama **Software Version** \`11.2.5\` and above

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> Deploy [Prisma AIRS AI Runtime Firewall for Private Clouds](../../airs-managed-saas-firewall/deploy-airs-on-private-clouds.md)

<i class="fa-clone">:clone:</i> [Panorama Plugin for Kubernetes](../../../../cn-series/activation-and-onboarding/install-the-kubernetes-plugin-for-cn-series.md) version 3.0.4, only if you have container workloads

<i class="fa-clone">:clone:</i> [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](../../airs-managed-saas-firewall/manual-bootstrap-ai-firewall.md)

<i class="fa-clone">:clone:</i> [Panorama Managed AI Runtime Security Onboarding Prerequisites](../ai-runtime-security-panorama-onboarding-prerequisities.md)

This section shows how to configure Prisma AIRS AI Runtime Firewall to secure Kubernetes workloads—including containers and AI applications—in private cloud environments using Panorama managed firewall. Prisma AIRS AI Runtime Firewall supports Rosa OpenShift and Rancher.

This page also covers Panorama configurations to route traffic through Prisma AIRS AI Runtime Firewall.

If you have clusters in a private cloud, you can follow this workflow by applying the Helm chart and routing the traffic through Prisma AIRS AI Runtime Firewall.

For Panorama managed Prisma AIRS AI Runtime Firewall, you can apply the Prisma AIRS Helm chart without going through the deployment workflow on the Strata Cloud Manager.

<figure><img src="../../../.gitbook/assets/prisma-airs-secure-cnf-traffic.png" alt=""></figure>

The diagram shows how Prisma AIRS AI Runtime Firewall integrates with OpenShift using **CNI chaining**. In this setup, Prisma AIRS AI Runtime Firewall runs as a secondary CNI plugin, alongside the cluster’s primary CNI. In this setup, Prisma AIRS AI Runtime Firewall redirects east-west container traffic through Panorama-managed firewalls for real-time, AI-driven inspection and policy enforcement.

## Configure Panorama to Secure Kubernetes Clusters <a href="#task-r2k_b3q_4fc" id="task-r2k_b3q_4fc"></a>

### Interfaces

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Select **Network**[Interfaces](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Set the **Configuration Scope** to your AI Runtime Security folder.
{% endstep %}

{% step %}
Select **Add Interface**.

* In the **Ethernet** tab, [Configure a Layer 3 Interface](../../../../ngfw/networking/configure-interfaces/layer-3-interfaces/configure-layer-3-interfaces/README.md#iddbbbe6ae-7fb2-44bc-969c-aa88a84e5088) for eth1/1(trust).
* Enter Interface Name (Create interface for eth1/1(trust) interface).
* Select the **Layer3 Interface type**.
* In Logical Routers, select \`lr-private\` for eth1/1.
* In Zone, select **trust** for eth1/1.
* In the IPV4 address, select **Static** or **DHCP Client** type.
* Enable **IPV4** for eth1/1.
* Select **Advanced Settings** > **Other Info**.
* Select a **Management Profile** or create a new one.

  In **Administrative Management Services**, enable **HTTPS**.
* Click **Add**.
{% endstep %}
{% endstepper %}

### Zones

{% stepper %}
{% step %}
Configure [Zones](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md#idd5f608e0-6f9f-4438-8526-23d34d00b01a) (**Network** > **Zones**).
{% endstep %}

{% step %}
Select **Add Zone**.
{% endstep %}

{% step %}
Enter a **Name**.
{% endstep %}

{% step %}
Select the **Layer3** Interface type.
{% endstep %}

{% step %}
In Interfaces, add the $eth1 interface for the trust zone.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

### NAT Policy

**Configure the NAT Policy for outbound traffic**.

{% stepper %}
{% step %}
Configure [NAT policy](../../../../ngfw/networking/nat/configure-nat/README.md) for inbound traffic:

1. Enter a **Name** indicating inbound traffic (for example, inbound-web).
2. **Original Packet:**
   * In **Source** zones, click add and select **trust** zone **.**
3. **Destination**:
   * Select **trust destination zone**.
   * Select **any Interface**.
   * In **Addresses**, click the add (+) icon and select the \`app-vnet\` and the Kubernetes pods CIDR you want to secure.
4. Choose any **Service**.
5. **Translated Packet**:
   * In **Translation**, select **Source Address Only**.
   * In **Source Address Translation**, select the **Dynamic IP and Port** translation type.
   * In **choice**, select **Interface Address**.
   * In **Interface**, select **eth1(ethernet1/1)**.
   * In **Choice**, select an **IP** address.
6. Select **Save**.
{% endstep %}
{% endstepper %}

### Logical Routers

**Configure private logical routers**.

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Select **Network** > **Logical Routers** > **Router Settings**.
{% endstep %}

{% step %}
Enter a **Name** indicating a private router (for example, lr-private).
{% endstep %}

{% step %}
In **Interfaces,** select **eth1(ethernet1/1)** for lr-private route.

{% hint style="info" icon="file-pen" %}
See the Interfaces section for instructions on configuring the $eth1 interface.
{% endhint %}
{% endstep %}

{% step %}
In **Advanced Settings**, select **Edit** to configure the **IPv4 Static Routes** for **lr-private**.

1. Select **Add Static Route** and add the following routes:
2. **Application routing:**
   1. Enter a **Name** (for example, app-vnet).
   2. In **Destination**, enter the CIDR address of your application.
   3. In the **Next Hop:**
      * For lr-private, in the **IP Address** field, enter the gateway IP address of the private interface.
3. **Default routing**:
   1. Enter a **Name**.
   2. In **Destination**, enter 0.0.0.0/0.
   3. In the **Next Hop**:
      * For lr-private, in the **IP Address** field, enter the gateway IP address of the private interface.
   4. Select **Add** or **Update**.
{% endstep %}

{% step %}
In **Interface**, select **eth1(ethernet1/1)** for lr-private.
{% endstep %}

{% step %}
Select **Add**.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

### Security Policy

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Add a [security policy](../prevent-network-security-threats.md) rule with an AI security profile attached to it.
{% endstep %}

{% step %}
Set the security policy action to **Allow**.
{% endstep %}

{% step %}
Select **Commit** > **Commit and Push** to push the policy configurations to the Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Install Kubernetes Cluster and Set Up Panorama <a href="#task-w2c_f4q_4fc" id="task-w2c_f4q_4fc"></a>

**Install Kubernetes cluster and set up Panorama.**

{% stepper %}
{% step %}
Complete the [Panorama managed Prisma AIRS AI Runtime onboarding prerequisites](../ai-runtime-security-panorama-onboarding-prerequisities.md).
{% endstep %}

{% step %}
**Install the Kubernetes Plugin and Set up Panorama**.

Add Kubernetes cluster information to Panorama to ensure that the two can communicate with each other.

Check the monitoring interval. The default interval at which Panorama polls the Kubernetes API server endpoint is 30 seconds.

1. Select **Panorama** > **Plugins** > **Kubernetes** > **Setup** > **General**.
2. Ensure to select the **Enable Monitoring** checkbox.
3. Click the gear icon to edit the **Monitoring Interval** and change to a range of 30-300 seconds.
4. Select **Panorama** > **Plugins** > **Kubernetes** > **Setup** > **Cluster**, and **Add Cluster**.

   Ensure that you don’t add the same Kubernetes cluster to more than one Panorama (single instance or HA pair) appliance because you may see inconsistencies in how the IP-address-to mappings are registered to the device groups.
5. Enter a **Name** and the **API Server Address**.

   This is the Endpoint IP address for the cluster, which you can get from your Kubernetes deployment. Enter a name, up to 20 characters, to uniquely identify the name of the cluster. You can’t modify this name because Panorama uses the cluster name when it creates tags for the pods, nodes, and services it discovers within the cluster. The format of the API server address can be a hostname or an IP address:port number, and you don’t need to specify the port if you are using port 443, which is the default port.
6. Select the environment **Type** on which your cluster is deployed.

   The available options are AKS, EKS, GKE, Native Kubernetes, OpenShift, and Other.
7. Upload the service account **Credential** that Panorama requires to communicate with the cluster. As described in the [create service accounts for cluster authentication](../../../../cn-series/getting-started/create-service-accounts-for-cluster-authentication-with-cn-series.md) workflow, the filename for this service account is `plugin-svc-acct.json`.

   If you are uploading the service credentials through CLI/API, please gzip the file, and then do a base64 encoding of the compressed file before you upload or paste the file contents into the Panorama CLI or API. These steps are not required if you are uploading the service credential file on the GUI.
8. Click **OK**.

   You can leave the Label Filter and Label Selector configuration to be filled in later. This optional task enables you to retrieve any custom or user-defined labels for which you want Panorama to create tags.
{% endstep %}
{% endstepper %}

### Apply Helm chart to Deploy Prisma AIRS AI Runtime Firewall

This section covers how to install and configure the Helm chart to secure your Kubernetes applications based on the protection level .

{% stepper %}
{% step %}
Clone the [GitHub repository](https://github.com/PaloAltoNetworks/prisma-airs-helm).
{% endstep %}

{% step %}
The helm structure looks like:

{% code overflow="wrap" %}
```
|____helm
    |____templates
    |____.helmignore
    |____Chart.yaml
    |____plugin-serviceaccount.yaml
    |____values.yaml
```
{% endcode %}
{% endstep %}

{% step %}
Edit the \`values.yaml\` file as per your firewall deployment:

* For a standalone firewall, update the endpoints value with the trust IP address of the standalone firewall.
* For an active/passive firewall deployment, update the endpoints value with the trust interface IP address of the active-primary server.

  These changes are valid for OpenShift and Rancher.

Here’s a sample \`values.yaml\` file:

{% code overflow="wrap" %}
```
# Default values for ai-runtime-security.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

# Firewall trust interface IP Address for on-prem
endpoints: 10.101.255.253

# This is the PAN CNI image
cniimage: gcr.io/pan-cn-series/airs/pan-cni:latest

# This is the AI firewall trust CIDR and is an optional parameter.
# Helps in reducing hops in East-West cluster traffic.
fwtrustcidr: ""

# Resource namespace name
namespace: kube-system

# This is the Kubernetes Cluster ID value ranging between 1 and 2048.
clusterid: 1
```
{% endcode %}
{% endstep %}

{% step %}
Install the helm chart with the following command:

{% code overflow="wrap" %}
```
helm install ai-runtime-security helm --namespace kube-system --values helm/values.yaml
```
{% endcode %}
{% endstep %}

{% step %}
Verify the Helm installation with the following command:

{% code overflow="wrap" %}
```
#List all Helm releases
helm list -A
```
{% endcode %}

The output looks similar to:

{% code overflow="wrap" %}
```
#Ensure the output shows your installation with details such as:
NAME                    NAMESPACE      REVISION  UPDATED                   STATUS      CHART                         APP VERSION
ai-runtime-security     kube-system    1         2024-08-13 07:00 PDT      deployed   ai-runtime-security-0.1.0    11.2.2
```
{% endcode %}
{% endstep %}

{% step %}
Check the pod status with the following command:

{% code overflow="wrap" %}
```
kubectl get pods -A
```
{% endcode %}

Verify that the result of the above command lists the pods with names similar to \`pan-cni-\*\*\*\*\*\`.
{% endstep %}

{% step %}
Check the endpoint slices using the following command:

{% code overflow="wrap" %}
```
kubectl get endpointslices -n kube-system | grep pan
```
{% endcode %}

Confirm that the output shows an ILB IP address:

{% code overflow="wrap" %}
```
NAME             ADDRESSTYPE PORTS   ENDPOINTS            AGE
pan-ngfw-svc-endpoints IPv4  6080    10.101.255.253 12h
```
{% endcode %}

Ensure that the endpoint slice IP address points to the trust interface IP address of the firewall.
{% endstep %}

{% step %}
Verify the Kubernetes resources were created properly:

{% code overflow="wrap" %}
```
a. Check the service accounts

kubectl get serviceaccounts -n kube-system | grep pan

b. Check the secrets

kubectl get secrets -n kube-system | grep pan

c. Check the services:

`kubectl get svc -n kube-system | grep pan`
```
{% endcode %}

You should see resources like `pan-cni-sa` (service accounts), `pan-plugin-user-secret` (secrets), and `pan-ngfw-svc` (service).
{% endstep %}

{% step %}
Annotate at the pod level in your application `yaml` so that the traffic from the pod is redirected to the Prisma AIRS AI Runtime Firewall for inspection.

1. Annotate the pod using the below command:

   For VPC-level security:

   ```
   kubectl annotate namespace <namespace-to-be-annotated> paloaltonetworks.com/firewall=pan-fw
   ```

&#x200B;

1. In OpenShift, use the following command to annotate the app pod \`yaml\` file:

   ```
   kubectl annotate namespace <namespace-to-be-annotated> k8s.v1.cni.cncf.io/networks=pan-cni
   ```
2. For namespace-level security with traffic steering inspection:

   ```
   kubectl annotate pods --all paloaltonetworks.com/subnetfirewall=ns-secure/bypassfirewall
   ```

Annotate each pod, so the pods are moved to the "protected" state across all cloud environments.

Restart the existing application pods after applying Helm and annotating the pods for all changes to take effect. This enables the firewall to inspect the pod traffic and secure the containers.
{% endstep %}

{% step %}
For OpenShift, to make the \`multus\` plugin work, deploy "NetworkAttachmentDefinition" "pan-cni" in every app pod's namespace:

{% code overflow="wrap" %}
```
kubectl apply -f pan-cni-net-attach-def.yaml -n <target-namespace>
```
{% endcode %}
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}
