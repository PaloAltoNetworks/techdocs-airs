---
description: Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and GCP to protect VM workloads and Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/scm-config-protect-vms-k8s/scm-config-protect-vms-k8s-gcp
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

# GCP

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in GCP
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security Firewall in GCP](../../airs-managed-saas-firewall/add-ai-instance-for-gcp.md)
{% endcolumn %}
{% endcolumns %}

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
