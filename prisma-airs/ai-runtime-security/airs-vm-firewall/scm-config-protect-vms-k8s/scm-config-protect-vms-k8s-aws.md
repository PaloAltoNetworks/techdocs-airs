---
description: Prisma AIRS AI Runtime Firewall post-deployment configurations in Strata Cloud Manager and AWS to protect VM workloads and Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/scm-config-protect-vms-k8s/scm-config-protect-vms-k8s-aws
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

* Secure VMs and Kubernetes Clusters in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Security in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md)
{% endcolumn %}
{% endcolumns %}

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
