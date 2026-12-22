---
description: Harvesting IP-tags for public and hybrid Kubernetes clusters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/use-case-harvesting-ip-tags-k8s-clusters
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

# Harvest IP-Tags from Public and Hybrid Kubernetes Clusters to Enforce Security Policy Rules

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure Container Traffic with Prisma AIRSAI Runtime Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Activate the Cloud Identity Engine](../../../identity/activation-and-onboarding/get-started-with-the-cloud-identity-engine/activate-the-cloud-identity-engine/README.md)

<i class="fa-clone">:clone:</i> Kubernetes plugin version 3.1.0 or above

<i class="fa-clone">:clone:</i> [Cloud Identity Engine User Context](../../../identity/cloud-identity-engine/identify-users-and-devices-with-cie/redistribute-identification-information-from-ngfws-to-the-cloud/cloud-identity-engine-user-context/README.md)

<i class="fa-clone">:clone:</i> [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

This section explains how to configure the IP-tag collector to harvest IP-tags from Kubernetes clusters with private CIDR blocks across various cloud environments, enabling security policy rules based on these tags.

{% hint style="info" icon="file-pen" %}
In PAN-OS release 11.2.10-h2 (and later), the tag collector only harvests IP tags from AWS and Azure *private* Kubernetes clusters. Using the tag collector for AWS and Azure *public* cluster and GCP clusters is currently not supported.
{% endhint %}

The IP-tag collector sends these tags to the Prisma AIRS AI Runtime Firewall in Strata Cloud Manager, so the Strata Cloud Manager can detect these IP-tags while creating the security policy rules.

The Prisma AIRS AI Runtime Firewall protects traffic to and from non-AI and AI applications and models, which may involve containerized and VM-based workloads. Given the short lifecycle of container pods in Kubernetes (often around 3 minutes), dynamic IP-tag collection is essential. The IP-tag collector helps capture IP-tags, such as Kubernetes labels for namespaces, services, and pods, in real-time. This allows automatic IP address registration and tag management within AI Runtime Security, dynamically adapting security policy rules based on current cluster activity.

For further information on dynamic IP addresses and tags, see [Dynamic Address Groups in Security Policy](../../../pan-os/11-1/pan-os-admin/policy/monitor-changes-in-the-virtual-environment/use-dynamic-address-groups-in-policy.md).

{% hint style="info" icon="file-pen" %}
* Setting up the [Cloud Identity Engine User Context](../../../identity/cloud-identity-engine/identify-users-and-devices-with-cie/redistribute-identification-information-from-ngfws-to-the-cloud/cloud-identity-engine-user-context/README.md) helps to isolate the user mappings and tags by region or use case, enabling granular access control and security.
* When you deploy the Terraform for the \`security\_project\`, the Terraform will deploy two instances: the Prisma AIRS AI Runtime Firewall and the tag collector; see the workflow for your cloud provider in [AI Runtime Firewall, VM-Series, and CNGFW Deployment in Public Clouds](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for the deployment steps.
{% endhint %}

On this page, you will:

* [Configure IP-Tag Collector to Send IP-Tags to Edge Service](#task-kjq_gts_3dc)
* [Configure IP-Tag Collector as Redistribution Agent on Prisma AIRS AI Runtime Firewall](#task-dqr_j5z_3dc)
* [Add Address Group and Filter the IP-Tag Mappings for Kubernetes Clusters](#task_ymk_cjf_4dc)
* [Add a Security Policy Rule](#task-qkv_pnz_3dc)

{% hint style="info" icon="file-pen" %}
The IP-tag collector uses 1 vCPU.
{% endhint %}

## Configure IP-Tag Collector to Send IP-Tags to Edge Service <a href="#task-kjq_gts_3dc" id="task-kjq_gts_3dc"></a>

{% stepper %}
{% step %}
Verify the IP-tag collector mode status is enabled by the Prisma AIRS AI Runtime Firewall deployment Terraform:

{% code overflow="wrap" %}
```
show system info | match tag-collector-mode
```
{% endcode %}

This shows the collector mode as enabled.

{% code overflow="wrap" %}
```
tag-collector-mode: enabled
```
{% endcode %}
{% endstep %}

{% step %}
Configure the Strata Cloud Manager region to enable the IP-tag collector to send the IP-tags to Strata Cloud Manager.

View and enter the Strata Cloud Manager regions:

{% code overflow="wrap" %}
```
request plugins kubernetes set-tag-collector-config region
```
{% endcode %}

{% code overflow="wrap" %}
```
request plugins kubernetes set-tag-collector-config region <region_name>
```
{% endcode %}
{% endstep %}

{% step %}
Configure the Kubernetes cluster:

1. If you have access to perform secure copy (`scp`) transfer of your credential file to the IP-tag collector, use the following commands:

   ```
   scp import k8s-service-account
   ```

   ```
   set deviceconfig plugins kubernetes setup \
   cluster-credentials <cluster_name> \
   api-server-address <cluster-external-endpoint-ip> \
   cluster-type [GKE|AKS|EKS] \
   cluster-credential-file \
   [GCP-service-account-json|AWS-credentials-file|Azure-credentials-file] <filename>
   labels no-labels
   ```

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li><p>Replace the value for the variable: `&lt;cluster-external-endpoint-ip&gt;` with the external endpoint IP address of your cluster (GKE, AKS, EKS) in your cloud console (Google, Azure, or Amazon).</p><p>For example, to fetch the GKE cluster in the Google Cloud Console, navigate to <strong>Kubernetes Engine &gt; Clusters &gt; [Your Cluster] &gt; External endpoint</strong> and copy the external endpoint IP address.</p></li><li>Enter the credential file type (<code>GCP-service-account-json</code>, <code>AWS-credentials-file</code>, or <code>Azure-credentials-file</code>) based on your cloud provider.</li></ul></div>
2. If you don't have access to perform a secure copy (\`scp\`) transfer of your credential file to the IP-tag collector:

   Compress (\`gzip\`) and encode (\`base64\`) your credential file, and then use it in the following command. For detailed instructions on creating the credential file, see the following [documentation](../../../cn-series/getting-started/create-service-accounts-for-cluster-authentication-with-cn-series.md).

   ```
   #Enter the configuration mode
   configure

   set deviceconfig plugins kubernetes setup \
   cluster-credentials <cluster_name> \
   api-server-address <Cluster API server IP address or FQDN> \
   cluster-type [GKE|AKS|EKS] \
   cluster-credential-file \
   service-account-cred <credential_str>
   labels no-labels
   ```
{% endstep %}

{% step %}
Create the monitoring definitions on the IP-tag collector:

{% code overflow="wrap" %}
```
set deviceconfig plugins kubernetes \
monitoring-definition <mon_def_name> \
cluster-credentials <cluster_name> \
enable yes
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
You can map only one cluster to a monitoring definition and one monitoring definition to a cluster.
{% endhint %}
{% endstep %}

{% step %}
**commit** to save your changes.
{% endstep %}

{% step %}
Run the following command to view your cluster name and cluster status:

{% code overflow="wrap" %}
```
show plugins kubernetes status
```
{% endcode %}

Your cluster's status should show as "Connected" indicating successful onboarding.
{% endstep %}
{% endstepper %}

## Configure IP-Tag Collector as Redistribution Agent on Prisma AIRS AI Runtime Firewall <a href="#task-dqr_j5z_3dc" id="task-dqr_j5z_3dc"></a>

Data redistribution also provides granularity, allowing you to redistribute only the types of information you specify to the devices you select. You can also filter the **IP to User** mappings or **IP to Tag** mappings using subnets and ranges to ensure the firewalls collect only the mappings they need to enforce the policy; see [Firewall Deployment for Data Redistribution](../../../ngfw/administration/user-id/deploy-user-id-in-a-large-scale-network/redistribute-user-mappings-and-authentication-timestamps/firewall-deployment-for-user-id-redistribution.md) for architecture guidance.

You can configure the IP-tag collector as a redistribution agent on your Prisma AIRSAI Runtime Firewall console or Strata Cloud Manager. Plan the redistribution architecture, configure the data sources from which your redistribution agents obtain the data to redistribute to their clients, and then configure the authentication policy.

Configure the IP-tag collector as a redistribution agent using [Configure Data Redistribution](../../../ngfw/administration/user-id/deploy-user-id-in-a-large-scale-network/redistribute-user-mappings-and-authentication-timestamps/configure-user-id-redistribution.md) and [identity redistribution in Strata Cloud Manager](../../../strata-cloud-manager/navigation/configuration-scm/manage-configuration-ngfw-and-prisma-access/identity-services.md#configure-identity-redistribution).

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Identity Services** > **Identity Redistribution**.
{% endstep %}

{% step %}
Select the Configuration Scope where you want to configure identity redistribution.
{% endstep %}

{% step %}
Select **Add Agent**.

<figure><img src="../../.gitbook/assets/tag-collector-redistribution-agent-data-type-mapping.png" alt=""></figure>
{% endstep %}

{% step %}
Enter a descriptive **Name** for the redistribution agent.

1. Confirm that the agent is enabled.
2. Enter the **Host** IP address.
3. Enter the **Port** (default port is 5007, and the range is 1-65535).
4. Select one or more data types that you want to redistribute in the **Data Type Mapping**:
   * **IP to User:** Maps IP addresses to user names for User-ID
   * **Host Information Profile (HIP):** Maps data for [HIP-based Policy Enforcement](../../../globalprotect/administration/host-information/host-information-profile-hip-in-security-policy-enforcement/configure-hip-based-policy-enforcement.md)
   * **IP to Tag**: Maps IP address to tags for [dynamic address groups](../../../network-security/security-policy/administration/objects/address-groups/README.md)
   * **User to Tag**: Maps user names to tags for [dynamic user groups](../../../network-security/security-policy/administration/objects/auto-tag-action/README.md)
   * **Quarantined Device List**: List of devices identified as [quarantined](../../../globalprotect/administration/host-information/host-information-profile-hip-in-security-policy-enforcement/quarantine-devices-using-host-information/view-quarantined-device-information.md) by GlobalProtect

   Ensure to select **IP to Tag** mapping.
5. (`Optional`) Enter the **Collector Name** to identify which system you want to use as a redistribution agent.
6. (`Optional`) Enter and confirm the Collector Pre-Shared Key for the system you want to use as a redistribution agent.

<figure><img src="../../.gitbook/assets/tag-collector-identity-redistribution-create.png" alt=""></figure>
{% endstep %}

{% step %}
**Save**.
{% endstep %}

{% step %}
**Commit**.
{% endstep %}

{% step %}
**Push Config** from Strata Cloud Manager to the AI Runtime Security managed folder.
{% endstep %}

{% step %}
For the redistribution client to show up on the agent and for local distribution to work, run the following commands on your IP-tag collector:

{% code overflow="wrap" %}
```
#Enter the configuration mode
configure
```
{% endcode %}

The \`userid\` service may be disabled by default. Use the below command to enable the \`userid\` service (This is an optional step, and you can skip it if the \`userid\` is already enabled):

{% code overflow="wrap" %}
```
set deviceconfig system service disable-userid-service no

commit
```
{% endcode %}
{% endstep %}

{% step %}
Display the status and configuration of all redistribution service clients:

{% code overflow="wrap" %}
```
show redistribution service client all
```
{% endcode %}

{% code overflow="wrap" %}
```
#Output
IP address/port    Vsys-ID    Version    Status    Redistribution
10.13.0.3/58742    1          6          idle      ITUH
```
{% endcode %}
{% endstep %}

{% step %}
Run the following commands to show, debug, or request the Kubernetes plugin information:

{% code overflow="wrap" %}
```
show plugins kubernetes [ counters | details-dashboard | ip-details | status | tag-details ]

debug plugins kubernetes [dump-cluster-response | kubernetes-db-dump | kubernetes-tags ]

request plugins kubernetes [merge-logs | set-tag-collector-config | validate-cluster-creds ]
```
{% endcode %}
{% endstep %}
{% endstepper %}

## Add Address Group and Filter the IP-Tag Mappings for Kubernetes Clusters <a href="#task_ymk_cjf_4dc" id="task_ymk_cjf_4dc"></a>

In a large-scale network, instead of configuring all your firewalls directly to query the mapping information sources, you can streamline resource usage by configuring some firewalls to collect mapping information through redistribution. Data redistribution also provides granularity, allowing you to redistribute only the types of information you specify to only the devices you select. Filter the IP-tag mappings using subnets and ranges to ensure the firewalls collect only the mappings they need to enforce security policy rules.

After configuring Strata Cloud Manager for your Prisma AIRSAI Runtime Firewall, add an address group and filter the IP-tag mappings for your Kubernetes clusters.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Configuration** > **NGFW and Prisma Access** > **Objects** > **Address** > **Address Groups** > **Add Address Group** with the required IP address-to-tag mappings.
{% endstep %}

{% step %}
Enter an address group **Name**.
{% endstep %}

{% step %}
Enter a **Description**.
{% endstep %}

{% step %}
Select the `Dynamic` address group **Type**.
{% endstep %}

{% step %}
Click **Add Match Criteria**.
{% endstep %}

{% step %}
Switch to the **CIE** tab to view the list of Kubernetes tags sent from the IP-Tag collector to Strata Cloud Manager.
{% endstep %}

{% step %}
Select the required Kubernetes tags to create an address group.

<figure><img src="../../.gitbook/assets/add-address-group-cie-tab-tag-collector-k8s-ips.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Save**.
{% endstep %}
{% endstepper %}

## Add a Security Policy Rule <a href="#task-qkv_pnz_3dc" id="task-qkv_pnz_3dc"></a>

Create a [security policy rule](prevent-network-security-threats.md) with the address group containing the set of harvested Kubernetes IP-tags. Push this policy rule to the Prisma AIRS AI Runtime Firewall deployed in your cloud environment to enforce the policy rules on these IP-tags.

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
Click pre-rule or post-rule.
{% endstep %}

{% step %}
Enter your security policy rule **Name**.
{% endstep %}

{% step %}
Enter a **Description** for the policy.
{% endstep %}

{% step %}
Select the Source and Destination match criteria.
{% endstep %}

{% step %}
In the **Source** section, click **Select** under **Addresses**.

1. For the **Source Address**, select the Dynamic Address Group you created with the harvested IP tags in the previous section.
{% endstep %}

{% step %}
Specify the action: **Allow** or **Deny** for the traffic.
{% endstep %}

{% step %}
`Optional` Attach the security profile group to the security policy under **Profile Group.**
{% endstep %}

{% step %}
**Save**.
{% endstep %}

{% step %}
Select **Push Config** to push configuration changes to your Prisma AIRS Firewall.

The IP-tag collector will now be listed as a cloud-managed [device](https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/workflows-device-management) on Strata Cloud Manager under **Workflows** > **NGFW Setup** > **Device Management** > **Cloud Managed Devices**.
{% endstep %}

{% step %}
After a successful push configuration, log in to your Prisma AIRS AI Runtime Firewall command line interface and run the following command to view the IP-tags and security policies list.

{% code overflow="wrap" %}
```
show object registered-ip all

#Output
registered IP			Tags
--------------------------     --------
10.111.22.108 *	 	    "k8s.ns_gmp-system (never expire)"
          			   "k8s.ns_gmp-operator (never expire)"
10.111.19.125 *		     "k8s.svc_metrics-server (never expire)"
```
{% endcode %}
{% endstep %}
{% endstepper %}
