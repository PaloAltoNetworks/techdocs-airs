---
description: Prisma AIRS AI Runtime Firewall post deployment configurations in Panorama and AWS to protect VM workloads and Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/panorama-configs-for-aws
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

# AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure VMs and Kubernetes Clusters in Panorama
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security Firewall in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md)
{% endcolumn %}
{% endcolumns %}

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
