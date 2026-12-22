---
description: Use Prisma AIRS AI Runtime Firewall to secure container traffic in private clouds.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/airs-secure-traffic-in-private-cloud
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

# Secure Container Traffic in Private Cloud

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure container traffic deployed in private cloud using Prisma AIRS AI Runtime Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Panorama **Software Version** \`11.2.5\` and above

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> Deploy [Prisma AIRS AI Runtime Firewall for Private Clouds](../airs-managed-saas-firewall/deploy-airs-on-private-clouds.md)

<i class="fa-clone">:clone:</i> [Panorama Plugin for Kubernetes](../../../cn-series/activation-and-onboarding/install-the-kubernetes-plugin-for-cn-series.md) version 3.0.4, only if you have container workloads

<i class="fa-clone">:clone:</i> [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](../airs-managed-saas-firewall/manual-bootstrap-ai-firewall.md)

<i class="fa-clone">:clone:</i> [Panorama Managed AI Runtime Security Onboarding Prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md)
{% endcolumn %}
{% endcolumns %}

This section shows how to configure Prisma AIRS AI Runtime Firewall to secure Kubernetes workloads—including containers and AI applications—in private cloud environments using Panorama managed firewall. Prisma AIRS AI Runtime Firewall supports Rosa OpenShift and Rancher.

This page also covers Panorama configurations to route traffic through Prisma AIRS AI Runtime Firewall.

If you have clusters in a private cloud, you can follow this workflow by applying the Helm chart and routing the traffic through Prisma AIRS AI Runtime Firewall.

For Panorama managed Prisma AIRS AI Runtime Firewall, you can apply the Prisma AIRS Helm chart without going through the deployment workflow on the Strata Cloud Manager.

<figure><img src="../../.gitbook/assets/prisma-airs-secure-cnf-traffic.png" alt=""></figure>

The diagram shows how Prisma AIRS AI Runtime Firewall integrates with OpenShift using **CNI chaining**. In this setup, Prisma AIRS AI Runtime Firewall runs as a secondary CNI plugin, alongside the cluster’s primary CNI. In this setup, Prisma AIRS AI Runtime Firewall redirects east-west container traffic through Panorama-managed firewalls for real-time, AI-driven inspection and policy enforcement.

## Configure Panorama to Secure Kubernetes Clusters <a href="#task-r2k_b3q_4fc" id="task-r2k_b3q_4fc"></a>

### Interfaces

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Select **Network**[Interfaces](../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Set the **Configuration Scope** to your AI Runtime Security folder.
{% endstep %}

{% step %}
Select **Add Interface**.

* In the **Ethernet** tab, [Configure a Layer 3 Interface](../../../ngfw/networking/configure-interfaces/layer-3-interfaces/configure-layer-3-interfaces/README.md#iddbbbe6ae-7fb2-44bc-969c-aa88a84e5088) for eth1/1(trust).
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
Configure [Zones](../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md#idd5f608e0-6f9f-4438-8526-23d34d00b01a) (**Network** > **Zones**).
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
Configure [NAT policy](../../../ngfw/networking/nat/configure-nat/README.md) for inbound traffic:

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
[Log in to the Panorama Web Interface](../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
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
[Log in to the Panorama Web Interface](../../../panorama/getting-started/set-up-panorama/access-and-navigate-panorama-management-interfaces/log-in-to-the-panorama-web-interface.md).
{% endstep %}

{% step %}
Add a [security policy](prevent-network-security-threats.md) rule with an AI security profile attached to it.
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
Complete the [Panorama managed Prisma AIRS AI Runtime onboarding prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md).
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
7. Upload the service account **Credential** that Panorama requires to communicate with the cluster. As described in the [create service accounts for cluster authentication](../../../cn-series/getting-started/create-service-accounts-for-cluster-authentication-with-cn-series.md) workflow, the filename for this service account is `plugin-svc-acct.json`.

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
