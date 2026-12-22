---
description: Prisma AIRS AI Runtime Firewall post deployment configurations in Panorama and Azure to protect VM workloads and Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/panorama-configs-for-azure
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Azure

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

This guide provides step-by-step instructions to configure Panorama for securing VM workloads and Kubernetes clusters in Azure. The configurations include setting up interfaces, zones, NAT policies, virtual routers, and security policies.

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Panorama
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall in Azure with Terraform](../../airs-managed-saas-firewall/add-ai-instance-for-azure.md)
{% endcolumn %}
{% endcolumns %}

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
<thead><tr><th width="107">Route Type</th><th width="107">Name</th><th width="106">Destination</th><th width="106">Next Hop</th><th width="171">Next Hop Value</th><th width="106">Interface</th></tr></thead>
<tbody>
<tr><td>Pod subnet</td><td>pod_route</td><td>Pod IPV4 range CIDR</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
<tr><td>Service subnet</td><td>service_route</td><td>172.16.0.0/24</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
</tbody>
</table>

2. Pod Subnet and Service subnet for lr-public:

<table data-header-hidden>
<thead><tr><th width="107"></th><th width="107"></th><th width="106"></th><th width="106"></th><th width="171"></th><th width="106"></th></tr></thead>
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
