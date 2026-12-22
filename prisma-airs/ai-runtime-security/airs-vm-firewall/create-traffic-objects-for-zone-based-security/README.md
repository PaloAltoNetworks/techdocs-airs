---
description: Create traffic objects to specify cloud entities within specific clusters or VPC endpoints to enforce customized security policy rules.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/create-traffic-objects-for-zone-based-security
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

# Traffic Objects for Zone-Based Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime: Network security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Create deployment profile for Prisma AIRS](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in Strata Cloud Manager](../../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security: Network intercept](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS for Panorama managed firewall](../deploy-panorama-managed-airs-firewall.md)

<i class="fa-clone">:clone:</i> PAN-CNI plugin on K8s Cluster

<i class="fa-clone">:clone:</i> Panorama 11.2.5 and later releases

<i class="fa-clone">:clone:</i> [AI Security Profiles](../create-ai-security-profile/README.md)

<i class="fa-clone">:clone:</i> [Helm](https://helm.sh/docs/intro/install/)
{% endcolumn %}
{% endcolumns %}

This section helps you to create a traffic object with specific cloud assets and map the traffic object to a zone. Attach the zone to a security policy to enforce the policy rules on the AI traffic sourced from this zone.

Use either Strata Cloud Manager or Panorama to create traffic objects for firewalls managed by their respective platforms.

This feature is part of the Prisma AIRS AI Runtime: Network intercept licensing. The AI traffic from the zone is routed to the Prisma AIRS AI Runtime: Network intercept for inspection.

Install a Kubernetes Application with Helm as shown in the [VM Workload and Kubernetes Cluster Security](../scm-config-protect-vms-k8s/README.md) section, then use the `clusterid` value from your `<deployment-folder>/architecture/helm/values.yaml` file to create the traffic object. To create a policy object of type traffic objects:

{% tabs %}
{% tab title="Strata Cloud Manager" %}
Create traffic objects to specify cloud entities within specific clusters or VPC endpoints to enforce customized security policy rules.

This page helps you to create a traffic object with specific cloud assets and map the traffic object to a zone. Attach the zone to a security policy to enforce the policy rules on the AI traffic sourced from this zone.

To create a policy object of type traffic objects:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Manage** > **Configuration** > **NGFW and Prisma Access**.
{% endstep %}

{% step %}
From the top menu, select **Objects** > **Traffic Objects**.
{% endstep %}

{% step %}
Select **Add Traffic Object**.

<figure><img src="../../../.gitbook/assets/create-traffic-object.png" alt=""></figure>
{% endstep %}

{% step %}
Enter a **Name** for the Traffic Object.
{% endstep %}

{% step %}
Write a **Description**.
{% endstep %}

{% step %}
In the **Type** field, select `K8s Cluster ID` or `VPC Endpoint ID`.

To get the VPC Endpoint ID, go to the [AWS Console](https://aws.amazon.com/console/) and search for **VPC**. Click on **Endpoints**, find your endpoint, and copy the ID from the "Endpoint ID" column (see [Create and View NGFW Endpoints](https://docs.paloaltonetworks.com/cloud-ngfw/aws/cloud-ngfw-on-aws/create-cloud-ngfw-instances-and-endpoints/create-cloud-ngfw-endpoints)).
{% endstep %}

{% step %}
In the **Traffic Object ID** field, enter the K8s Cluster ID or the VPC Endpoint ID.

* If the type is **K8s Cluster ID**, the traffic object ID values can be between 1-2048.
* If the type is **VPC Endpoint ID**, the Traffic Object ID format is:

  ```
  vpc-xxxxxxxxxxxxxxxxx (with 17 alphanumeric characters)
  ```
{% endstep %}

{% step %}
Select the existing ingress **Zone** for the traffic object or [create a new zone](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Select the **Router** (see [Configure a Logical Router](../../../../ngfw/networking/advanced-routing/configure-a-logical-router/README.md)).
{% endstep %}

{% step %}
Select **Save** to create the traffic object.

This creates a sub-interface using the zone and the Traffic Object ID, and we map the sub-interface to the zone. This zone defines granular security policies on the cloud assets within a zone.

{% hint style="info" icon="file-pen" %}
Ensure that the traffic object is attached to a zone within the security policy. You can associate traffic objects with either a new zone and attach it to a security policy or with an existing zone that is already part of a security policy.
{% endhint %}
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Panorama" %}
Create traffic objects to specify cloud entities within specific clusters or VPC endpoints to enforce customized security policy rules.

This page helps you to create a traffic object with specific cloud assets and map the traffic object to a zone. Attach the zone to a security policy to enforce the policy rules on the AI traffic sourced from this zone.

To create a policy object of type traffic objects:

{% stepper %}
{% step %}
[Log in to the Panorama Web Interface](../../../../panorama/README.md#id60bb9ed6-4859-441a-8c86-f2a81f2cb38e).
{% endstep %}

{% step %}
Select **Network** > **Traffic Objects**.
{% endstep %}

{% step %}
Select **Add**.

<figure><img src="../../../.gitbook/assets/panorama-create-traffic-object.png" alt=""></figure>
{% endstep %}

{% step %}
Enter a **Name** for the Traffic Object.
{% endstep %}

{% step %}
In the **Location field,** select your [virtual systems](../../../../ngfw/administration/virtual-systems/README.md).
{% endstep %}

{% step %}
Write a **Description**.
{% endstep %}

{% step %}
In the **Type** field, select `K8s Cluster ID` or `VPC Endpoint ID`.

To get the VPC Endpoint ID, go to the [AWS Console](https://aws.amazon.com/console/) and search for **VPC**. Click on **Endpoints**, find your endpoint, and copy the ID from the "Endpoint ID" column (see [Create and View NGFW Endpoints](../../../../cloud-ngfw-aws/administration/deploy-and-configure/deploy-and-configure-in-aws-console/create-cloud-ngfw-endpoints.md)).
{% endstep %}

{% step %}
In the **Traffic Object ID** field, enter the K8s Cluster ID or the VPC Endpoint ID.

* If the type is **K8s Cluster ID**, the traffic object ID values can be between 1-2048.
* If the type is **VPC Endpoint ID**, the Traffic Object ID format is:

  ```
  vpc-xxxxxxxxxxxxxxxxx (with 17 alphanumeric characters)
  ```
{% endstep %}

{% step %}
Select the existing ingress **Zone** for the traffic object or [create a new zone](../../../../ngfw/getting-started/initial-setup-configuration-ngfws/segment-your-network/configure-interfaces-and-zones/README.md).
{% endstep %}

{% step %}
Select the Logical **Router** from the list or create a new Logical Router under **Network** > **Routing** > **Logical Routers**.

You don’t have to configure the Virtual router, as advanced routing is enabled by default.
{% endstep %}

{% step %}
Select **OK** to create the traffic object.
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}
