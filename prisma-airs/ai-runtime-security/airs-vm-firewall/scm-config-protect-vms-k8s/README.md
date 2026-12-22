---
description: Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and cloud to protect VM workloads and Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/scm-config-protect-vms-k8s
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

# VM Workload and Kubernetes Cluster Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

This section covers the configurations you need to secure your VM workloads/vNets and Kubernetes clusters, and route traffic after you apply the Prisma AIRS AI Runtime Firewall deployment Terraform template in your cloud environment.

In this section you will:

* Configure the following in Strata Cloud Manager:
  * Interfaces
  * Zones
  * NAT Policy
  * Routers
  * Security Policies
* Secure VM workloads only for public clouds
* Secure Kubernetes clusters in private and public clouds
* Install a Kubernetes application with Helm

{% hint style="info" icon="file-pen" %}
<details>

<summary>(Optional) Configure labels in your cloud environment for manual deployments.</summary>

The Prisma AIRS AI Runtime Firewall deployment Terraform you generate from Strata Cloud Manager, automatically adds the required labels to organize your Prisma AIRS AI Runtime Firewall. For manual deployments, ensure you have the following labels (key-value pairs) in your Terraform template.

* Add the following labels (key-value pairs) under Tags in the Terraform template file under your downloaded path \`\<azure|aws-deployment-terraform-path>/architecture/security\_project/terraform.tfvars\`. The value of these keys must be unique.
* For **GCP**: \`paloaltonetworks\_com-trust\` and \`paloaltonetworks\_com-occupied\`.
* For **Azure** and **AWS**: \`paloaltonetworks.com-trust\` and \`paloaltonetworks.com-occupied\`.
* Ensure the network interface name in the security\_project Terraform is suffixed by \`-trust-vpc\`.

</details>
{% endhint %}

{% hint style="info" icon="file-pen" %}
Prisma AIRS AI Runtime Firewall is only supported for public clusters on GCP, Azure, and AWS cloud platforms and a few private clouds such as OpenShift, ESXi, and KVM.
{% endhint %}

Before proceeding, complete the following steps:

* Complete the deployment steps in [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for your cloud to save and download the Terraform template.
* Unzip and navigate to the \`\<unzipped-folder>\` that has the following

  structure:

  ```
  |____architecture
      |____LICENSE
      |____README.md
      |____security_project
      |____application_project
      |____helm
  |____modules
  ```

<details>

<summary>(Optional) Enable SSL/TLS decryption on Prisma AIRS AI Runtime Firewall to decrypt traffic between AI applications and AI models:</summary>

The decryption helps you to detect and enforce AI security protection.

These steps involve creating a decryption policy and exporting the Root CA from Strata Cloud Manager.

* Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
* Select **Configuration** > **NGFW and Prisma Access** > **Security Services** > **Decryption**.
* **Add** a new [decryption policy rule](../../../../network-security/decryption/administration/enabling-decryption/create-decryption-policy-rule/README.md), or modify an existing one.
* Configure the source and destination zones.
* Under "Action and Advanced Inspection", set the action to **decrypt**.
* Select the decryption type to **SSL Forward Proxy**.
* Select a [**Decryption Profile**](../../../../network-security/decryption/administration/enabling-decryption/create-decryption-profile/README.md) to perform additional checks on traffic that matches the policy rule.
* Select **Configuration** > **NGFW and Prisma Access** > **Objects** > **Certificate Management**.
* Select `Root CA` and click **Export Certificate**.
* Push the changes to the Prisma AIRS AI Runtime Firewall and wait for the push to complete.

  <figure><img src="../../../.gitbook/assets/decryption-policy-ai-apps-models.png" alt=""></figure>

</details>

{% tabs %}
{% tab title="GCP" %}
Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and GCP to protect VM workloads and Kubernetes clusters.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in GCP

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security Firewall in GCP](../../airs-managed-saas-firewall/add-ai-instance-for-gcp.md)

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Configure Prisma AIRS AI Runtime Firewall interfaces:

1. Select **Configuration** > **NGFW and Prisma Access**.
2. Select **Device Settings** > **Interfaces**.
3. Set the **Configuration Scope** to your AI Runtime Security folder.
4. In the **Ethernet** tab:

   [Configure a Layer 3 Interface](../../../../ngfw/networking/configure-interfaces/layer-3-interfaces/configure-layer-3-interfaces/README.md#iddbbbe6ae-7fb2-44bc-969c-aa88a84e5088) for eth1/1 and eth1/2:
   * Interfaces: eth1/1 and eth1/2
   * Location: Specify location if applicable
   * Interface Type: Layer3
   * IP Address: Dynamic (DHCP Client)
5. Select the **Loopback tab** to configure the [Loopback interface](../../../../ngfw/networking/advanced-routing/configure-a-loopback-interface.md):
   * In **IPv4s,** enter the ILB (Internal Load Balancer) private IP address
   * Set Security Zone to trust for eth1/2 and untrust for eth1/1
   * Ensure VR (Virtual Router) is set to default or the same as eth1/2
{% endstep %}

{% step %}
Create zones. Select **Manage** > **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Zones**.
{% endstep %}

{% step %}
[Configure a Logical Router](../../../../ngfw/networking/advanced-routing/configure-a-logical-router/README.md):

* Create a Logical Router and add the Layer 3 interfaces (eth1/1 and eth1/2).
* Configure a Static Route with the ILB static IP addresses for routing. Use the trust interface gateway IP address.
{% endstep %}

{% step %}
Add a [security policy](../../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md) (**Configuration** > **NGFW and Prisma Access** > **Security Services** > **Security Policy** > **Add Rule**).
{% endstep %}

{% step %}
Set the action to **Allow**.

Ensure the policy allows health checks from the GCP Load Balancer (LB) pool to the internal LB IP from Strata Cloud Manager. Check session IDs to ensure the firewall responds correctly on the designated interfaces.
{% endstep %}
{% endstepper %}

## Configurations to Secure VM Workloads <a href="#task-jcf_vc2_scc" id="task-jcf_vc2_scc"></a>

{% stepper %}
{% step %}
[Configure Static Routes](../../../../ngfw/networking/static-routes/configure-a-static-route.md) for VPC endpoints.

1. Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
2. Select **Manage** > **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Routing** > **Logical Routers**.
3. For VPC Subnet:
   * **Edit** the **IPv4 Static Routes** and add VPC IPv4 range CIDR subnets route.
   * Set the **Next Hop** as eth1/2.
   * Set the **Destination** as the trust subnet gateway IP from Strata Cloud Manager.
   * **Update** the static route.

   **Save** the Logical Router.
{% endstep %}

{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **Push Config** and push the policy configurations to Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Configurations to Secure Kubernetes Clusters <a href="#task-cdg_hd2_scc" id="task-cdg_hd2_scc"></a>

{% stepper %}
{% step %}
Add pod and service IP Subnets to Prisma AIRS AI Runtime Firewall trust firewall rules:

1. Get the IP addresses for pod and service subnets:

&#x200B;

1. Select **Kubernetes Engine** > **Clusters**.
2. Select a Cluster and copy the Cluster Pod IPv4 and IPv4 Service range IP addresses.

   <figure><img src="../../../.gitbook/assets/kubernetes-clustes-cidr-ipv4.png" alt=""></figure>
{% endstep %}

{% step %}
Follow the [AI network intercept deployment in GCP](../../airs-managed-saas-firewall/add-ai-instance-for-gcp.md) to save and download the Terraform template.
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
Add static routes on the logical router for Kubernetes workloads:

1. Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
2. Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Routing** > **Logical Routers**.
3. [Configure Static Routes](../../../../ngfw/networking/static-routes/configure-a-static-route.md) for the pod and service subnets for the Kubernetes workloads:

   **Pod Subnet**:
   * **Edit** the **IPv4 Static Routes** and add a route with the Pod IPv4 range CIDR.
   * Set the **Next Hop** as eth1/2 (trust interface).
   * Set the **Destination** as the trust subnet gateway IP from Strata Cloud Manager.

   **Service Subnet**:
   * **Edit** the **IPv4 Static Routes** add a route with the IPv4 Service range CIDR.
   * Set the **Next Hop** as eth1/2 (trust interface).
   * Set the **Destination** as the trust subnet gateway IP from Strata Cloud Manager.
{% endstep %}

{% step %}
Add source NAT Policy for Outbound Traffic:

1. Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
2. Select **Configuration** > **NGFW and Prisma Access** > **Network Policies** > **NAT**.

   <figure><img src="../../../.gitbook/assets/k8s-protect-nat-policy.png" alt=""></figure>
3. Create or modify a source NAT Policy:
   * Source Zone: Trust
   * Destination Zone: Untrust (eth1/1)
   * Policy Name: trust2untrust or similar.

   <figure><img src="../../../.gitbook/assets/k8s-protect-source-nat-policy.png" alt=""></figure>
{% endstep %}

{% step %}
Configure NAT settings:

Interface Address Section:

* Set the Interface to eth1/1. (The translation happens at eth1/1).

  If needed, create a complementary rule for the reverse direction (for example, untrust2trust).
{% endstep %}

{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **Push Config** and push the policy configurations to Prisma AIRS AI Runtime Firewall.

If you have a Kubernetes cluster running, follow the section to install a Kubernetes application with Helm.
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
Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and Azure to protect VM workloads and Kubernetes clusters.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Azure

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall in Azure with Terraform](../../airs-managed-saas-firewall/add-ai-instance-for-azure.md)

## Configure Strata Cloud Manager <a href="#task-wvb_gwr_b2c" id="task-wvb_gwr_b2c"></a>

### Interfaces

{% stepper %}
{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Interfaces**.
{% endstep %}

{% step %}
Set the **Configuration Scope** to your Prisma AIRS AI Runtime Firewall folder.
{% endstep %}

{% step %}
Select **Add Interface**.

**In the Ethernet tab, configure a Layer 3 Interface for eth1/1(trust) and eth1/2(untrust):**

* Enter Interface Name (Create interfaces for both eth1/1(trust) and eth1/2(untrust) interfaces).
* Select **Layer3 Interface type**.
* In Logical Routers, select \`vr-private\` for eth1/1 and \`vr-public\` for eth1/2.
* In Zone, select **trust** for eth1/1 and **untrust** for eth1/2.
* Select **DHCP Client** type under IPV4 address.
* Enable **IPV4** for both eth1/1 and eth1/2 interfaces.

<figure><img src="../../../.gitbook/assets/configure-azure-interfaces.png" alt=""></figure>

* For eth1/2 (untrust) only, enable **Automatically create default route pointing to default gateway provided by server**.
* Select **Advanced Settings** > **Other Info**.
* Select a **Management Profile** or create a new one.

  In **Administrative Management Services**, enable **HTTPS**.

<figure><img src="../../../.gitbook/assets/azure-interface-create-management-profile.png" alt=""></figure>

* Click **Add**.

**Select the Loopback tab to configure the Loopback interface to receive health checks from each load balancer:**

* Select the **Logical Routers**.
* Set the trust **Zone** for private Logical Router and untrust Zone for the public **Logical Router**.
* In the **IPv4s** section, enter the private IP address of the Internal Load Balancer (ILB).

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>This IP address is in the output displayed after successfully deploying the `security_project` Terraform, as described in the <a href="../../airs-managed-saas-firewall/add-ai-instance-for-azure.md">Deploy AI Runtime Security Firewall in Azure</a> page.</p></div>
* Expand Advanced Settings → Management Profile and add your allow-health-checks profile.
* **Add** or **Save**.
{% endstep %}
{% endstepper %}

### Zones

{% stepper %}
{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Zones**.

<figure><img src="../../../.gitbook/assets/azure-scm-config-zones.png" alt=""></figure>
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
In Interfaces, add $eth1 interface for the trust zone and $eth2 interface for the untrust zone.
{% endstep %}

{% step %}
**Save**.
{% endstep %}
{% endstepper %}

### NAT

Configure the NAT policies for inbound and outbound traffic:

{% stepper %}
{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Network Policies** > **NAT**.
{% endstep %}

{% step %}
**Configure NAT Policy for inbound traffic:**

1. Enter a **Name** indicating inbound traffic (for example, inbound-web).
2. **Original Packet:**
   * In **Source** zones, click add and select the **untrust** zone **.**
3. **Destination**:
   * Select **trust Zone**.
   * Select **any Interface**.
   * In **Addresses**, click the add (+) icon and select the public Elastic Load Balancer (**ELB)** address.
4. Choose any **Service**.
5. **Translated Packet**:
   * In **Translation**, select **Both**.
   * In **Source Address Translation,** select the **Dynamic IP and Port** translation type.
   * In the **choice,** select **Interface Address**.
   * In **Interface,** select **eth1(ethernet1/1)**.
   * In the **Choice**, select **IP** address.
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
   * Select the **untrust** destination zone.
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
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Routing**.
{% endstep %}

{% step %}
Enter a **Name** indicating private and public routers (for example, vr-private and vr-public).
{% endstep %}

{% step %}
In **Interfaces**, select **eth1(ethernet1/1)** for the vr-private route and **eth2(ethernet1/2)** for the vr-public route.

{% hint style="info" icon="file-pen" %}
See the Interfaces section for instructions on configuring the $eth1 and $eth2 interfaces.
{% endhint %}
{% endstep %}

{% step %}
In **Advanced Settings**, select **Edit** to configure the **IPV4 Static Routes** for **vr-private** and **vr-public**.

1. Select **Add Static Route** and add the following routes:
2. **Application routing:**
   1. Enter a **Name** for example, app-vnet.
   2. In **Destination**, enter the CIDR address of your application.
   3. In **Next Hop:**
      * For **vr-private**, in the **IP Address** field, enter the gateway IP address of the private interface (eth1/1).

        <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The gateway IP address is the first usable IP in the subnet's range (example, 192.168.1.1 for a /24 subnet). To find it, go to <strong>Azure Portal &gt; Virtual Networks &gt; [Your Virtual Network] &gt; Subnets &gt; [Private Subnet]</strong>.</p></div>
      * For **vr-public**, in the **Next Router** field, enter \`vr-public\`.
   4. In **Interface**, select **eth1(ethernet1/1)** subnet for \`vr-private\` and **None** for \`vr-public\`.
3. **Default routing**:
   1. Enter a **Name**.
   2. In **Destination**, enter 0.0.0.0/0.
   3. In **Next Hop**:
      * For vr-private, in the **Next Router** field, enter the \`vr-private\`.
      * For vr-public, select **IP Address** . In the IP Address field, enter the gateway IP address of the vr-public interface (eth1/2).
   4. In **Interface,** choose **None** for \`vr-private\` and **eth2(ethernet1/2)** for \`vr-public\`.
   5. Click **Add** or **Update**.
4. **Azure Load Balancer’s health probe**:
   1. Enter a **Name**.
   2. In **Destination**, enter the IP address of the Azure Load Balancer’s health probe (168.63.129.16/32).
   3. In **Next Hop**, select **IP Address** for vr-private and vr-public.
      * In **IP Address**, enter the gateway IP address of the corresponding interface.
   4. In **Interface,** select **eth1(ethernet1/1)** for vr-private and **eth2(ethernet1/2)** for vr-public.
5. Click **Add**.
{% endstep %}

{% step %}
Click **Save**.
{% endstep %}
{% endstepper %}

### Security Policy

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Add a [security policy](../../../../network-security/security-policy/administration/security-rules/create-a-security-policy-rule/README.md) (**Configuration** > **NGFW and Prisma Access** > **Security Services** > **Security Policy** > **Add Rule**).
{% endstep %}

{% step %}
Set the action to **Allow**.

Ensure the policy allows health checks from the Azure Load Balancer (LB) pool to the internal LB IP from Strata Cloud Manager. Check session IDs to ensure the firewall responds correctly on the designated interfaces.
{% endstep %}
{% endstepper %}

## Configurations to Secure VM Workloads <a href="#task-jcf_vc2_scc" id="task-jcf_vc2_scc"></a>

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).

Configure routes for vNet endpoints as explained in the Routers section above to ensure a route to your application.
{% endstep %}

{% step %}
Select **Configuration** > **Push Config** and push the policy configurations to your Prisma AIRS AI Runtime Firewall.
{% endstep %}

{% step %}
Create or update the NAT policy (see the NAT section above) to secure the VM workloads. Set the source address of the application you want to secure.
{% endstep %}
{% endstepper %}

## Configurations to Secure Kubernetes Clusters <a href="#task-cdg_hd2_scc" id="task-cdg_hd2_scc"></a>

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Configure static routes (see the routes section above) on the Logical Router for Kubernetes workloads.
{% endstep %}

{% step %}
Below are the configurations for pod and service subnets static routes for the Kubernetes workloads:

1. Pod Subnet and Service subnet for vr-private:

<table>
<thead><tr><th width="97">Route Type</th><th width="97">Name</th><th width="96">Destination</th><th width="96">Next Hop</th><th width="155">Next Hop Value</th><th width="96">Interface</th></tr></thead>
<tbody>
<tr><td>Pod subnet</td><td>pod_route</td><td>Pod IPV4 range CIDR</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
<tr><td>Service subnet</td><td>service_route</td><td>172.16.0.0/24</td><td>IP Address</td><td>Subnet Gateway IP address</td><td>eth1(ethernet1/1)</td></tr>
</tbody>
</table>

2. Pod Subnet and Service subnet for vr-public:

<table data-header-hidden>
<thead><tr><th width="97"></th><th width="97"></th><th width="96"></th><th width="96"></th><th width="155"></th><th width="96"></th></tr></thead>
<tbody>
<tr><td>Route Type</td><td>Name</td><td>Destination</td><td>Next Hop</td><td>Next Hop Value</td><td>Interface</td></tr>
<tr><td>Pod subnet</td><td>pod_route</td><td>Pod IPV4 range CIDR</td><td>Next Router</td><td>vr-public</td><td>None</td></tr>
<tr><td>Service subnet</td><td>service_route</td><td><em>172.16.0.0/24</em></td><td>Next Router</td><td>vr-public</td><td>None</td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Using the NAT policy defined in the above section, secure the Kubernetes clusters and set the source address of the Kubernetes pods CIDR you want to secure.
{% endstep %}

{% step %}
Select **Configuration** > **Push Config** and push the policy configurations to Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Secure a Kubernetes Application with Helm <a href="#task-swp_jd2_scc" id="task-swp_jd2_scc"></a>

This section covers how to install and configure the Helm chart to secure your Kubernetes applications based on the protection level you selected during [deployment](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md).

The Helm chart installation process and directory structure vary depending on whether you selected VPC-level protection or namespace-level protection with traffic steering inspection. VPC-level protection secures all applications within the VPC, while namespace-level protection with traffic inspection provides granular control over specific application traffic flows and CIDR-based inspection rules.

Your deployment configuration determines the specific Helm chart structure and commands required for your environment.

.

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

{% hint style="info" icon="file-pen" %}
Enable "Bring your own Azure virtual network" to discover Kubernetes-related vnets:

1. In Azure Portal, navigate to **Kubernetes services → \[Your Cluster\]→ Settings→ Networking**.
2. Under **Network configuration**, select **Azure CNI** as the Network plugin, then enable **Bring your own Azure virtual network**.
{% endhint %}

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

{% tab title="AWS" %}
Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and AWS to protect VM workloads and Kubernetes clusters.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in AWS

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Security in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md)

## Interfaces <a href="#task-p3w_511_lgc" id="task-p3w_511_lgc"></a>

To configure a firewall with overlay routing enabled, you must use two interfaces:

**trust-interface (ethernet1/1)** and **untrust-interface (ethernet1/2)**. If overlay routing is not enabled, then configure the firewall with only one interface, the **trust-interface**.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Interfaces**.
{% endstep %}

{% step %}
Set the **Configuration Scope** to your Prisma AIRS AI Runtime Firewall folder.
{% endstep %}

{% step %}
Select **Add Interface**.
{% endstep %}

{% step %}
In **Ethernet** tab:

1. Enter an **Interface Name**.
2. Select the **Default Interface Assignment** from the available list.
3. In **Interface Type,** select **Layer 3.**
4. When configuring the Ethernet tab, you can either:
   * Associate an existing Logical Router and Zone from the available lists.
   * Leave the selections empty and associate them later when the logical router and zone are created.

   Assign the `trust-zone` to the trust interface and the `untrust-zone` to the untrust interface.
5. In **IPv4**, select Dynamic (DHCP Client).

{% hint style="info" icon="file-pen" %}
For overlay routing, uncheck the box for "Automatically create default route pointing to default gateway provided by server" on the **ethernet1/1 (trust)** interface.
{% endhint %}
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

## Zones <a href="#task-pxw_pb1_lgc" id="task-pxw_pb1_lgc"></a>

{% stepper %}
{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Zones**.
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
In **Interfaces**, add **ethernet1/1** interface for the `trust-zone` and **ethernet1/2** for the `untrust-zone`.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

## Routers <a href="#task-mnb_xb1_lgc" id="task-mnb_xb1_lgc"></a>

Configure \`trust-logical-router\` and \`untrust-logical-router\`:

{% stepper %}
{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Device Settings** > **Routing**.
{% endstep %}

{% step %}
Enter the routing **Name**. Use `trust-logical-router` for **ethernet1/1** and `untrust-logical-router` for **ethernet1/2**.
{% endstep %}

{% step %}
In **Interfaces**, select `$trust-interface` or `$untrust-interface` for `trust-logical-router` and `untrust-logical-router` logical routers, respectively.
{% endstep %}

{% step %}
In **Advanced Settings**, select **Edit** to configure the **IPV4 Static Routes** for`trust-logical-router` and `untrust-logical-router`.
{% endstep %}

{% step %}
Select **Add Static Route** and add 4 static routes for \`trust-logical-router\` and 3 for \`untrust-logical-router\`.

The following are the configurations for each logical router:

**trust-logical-router**

| Name | Destination | Interface | Next Hop |
| - | - | - | - |
| 10.x-route | 10.0.0.0/8 | $eth1 | IP Address |
| 172.16.x-route | 172.16.0.0/12 | $eth1 | IP Address |
| 192.168.x-route | 192.168.0.0/16 | $eth1 | IP Address |
| default | 0.0.0.0/0 | None | Next Logical Router: untrust-lr |

The IP Address is the gateway IP address for the ethernet1/1 subnet.

The **Next Logical Router** is the \`untrust\` logical router for ethernet1/1.

**untrust-logical-router**

| Name | Destination | Interface | Next Hop |
| - | - | - | - |
| 10.x-route | 10.0.0.0/8 | None | Next Logical Router: trust-lr |
| 172.16.x-route | 172.16.0.0/12 | None | Next Logical Router: trust-lr |
| 192.168.x-route | 192.168.0.0/16 | None | Next Logical Router: trust-lr |

The **Next Logical Router** is the trust logical router \`trust-lr\`.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

## NAT <a href="#task-kzx_hc1_lgc" id="task-kzx_hc1_lgc"></a>

Add a NAT policy for outbound traffic if you have enabled overlay routing on the firewall.

{% stepper %}
{% step %}
Select **Manage** > **Configuration** > **NGFW and Prisma Access** > **Network Policies** > **NAT**.
{% endstep %}

{% step %}
Enter a **Name** (trust-to-untrust-zone-nat).
{% endstep %}

{% step %}
**Original Packet**:

1. In **Source** zones, click add and select the **trust** zone **.**
{% endstep %}

{% step %}
**Destination**:

1. In **Zone**, select `untrust-zone`.
2. In **Interface**, select `untrust-interface (ethernet1/2)`.
{% endstep %}

{% step %}
Choose any **Service**.
{% endstep %}

{% step %}
**Translated Packet**:

1. In **Translation,** select **Source Address Only**.
2. In **Source Address Translation,** select the **Dynamic IP and Port** translation type.
3. In **Choice,** select **Interface Address**.
4. In **Interface,** select \`$untrust-interface (ethernet1/2)\`.
5. In **Choice**, select the **IP** address.
{% endstep %}

{% step %}
Select **Save**.
{% endstep %}
{% endstepper %}

## Security Policy <a href="#task-n5k_xc1_lgc" id="task-n5k_xc1_lgc"></a>

Create a security policy with an allow rule and associate it with a security policy profile group to permit necessary traffic.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Security Services** > **Security Policy**.
{% endstep %}

{% step %}
Select **Add Rule**.
{% endstep %}

{% step %}
Set the action to **Allow**.
{% endstep %}

{% step %}
Select **Configuration** > **Push Config** and push the policy configurations to the Prisma AIRS AI Runtime Firewall.
{% endstep %}
{% endstepper %}

## Secure a Kubernetes Application with Helm <a href="#task-swp_jd2_scc" id="task-swp_jd2_scc"></a>

This section covers how to install and configure the Helm chart to secure your Kubernetes applications based on the protection level you selected during [deployment](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md).

The Helm chart installation process and directory structure vary depending on whether you selected VPC-level protection or namespace-level protection with traffic steering inspection. VPC-level protection secures all applications within the VPC, while namespace-level protection with traffic inspection provides granular control over specific application traffic flows and CIDR-based inspection rules.

Your deployment configuration determines the specific Helm chart structure and commands required for your environment:

* Go to your downloaded Terraform template, unzip it, and navigate to \`\<unzipped-folder>/architecture/helm\`.
* Apply Terraform for the `application_project` as shown in the [AWS deployment workflow](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md).

  Deploying Terraform for the `application_project` creates the GWLB endpoints in your AWS account.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>To view and copy the GWLB endpoints1 and endpoints2 IP addresses, log in to the <a href="https://aws.amazon.com/console/">Amazon Management Console</a>. Go to <strong>VPC &gt; Endpoints</strong> and under the <strong>Subnets</strong> tab, copy the IP addresses for your region.</p></div>
* Open the \`values.yaml\` file in the path: \`\<unzipped-folder>/architecture/helm\`.
* Update the \`endpoints1\` and \`endpoints2\` values with your GWLB endpoints' IP addresses. Below is a sample \`values.yaml\` file:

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
* Apply the helm chart by following the steps below:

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

Repeat the above prerequisites, update the \`values.yaml\` file with the [GWLB endpoints](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md) for each VPC/namespace you entered while creating the AWS deployment terraform, and apply the helm chart.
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
{% endtabs %}
