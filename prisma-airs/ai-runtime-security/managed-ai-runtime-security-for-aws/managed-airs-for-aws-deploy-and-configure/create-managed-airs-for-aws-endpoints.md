---
description: Create and view endpoints for Managed AIRS for AWS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-deploy-and-configure/create-managed-airs-for-aws-endpoints
source_modified: Fri Nov 20 09:12:20 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Create Endpoints for Managed AIRS for AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager (SCM)
{% endcolumn %}
{% endcolumns %}

After your Managed AIRS for AWS resource is successfully deployed, you must locate your endpoint service name, create the endpoints in AWS, and configure your routing to direct traffic to the firewall for inspection.

The subnets where you attach Managed AIRS endpoints must be in the virtual private cloud (VPC) you specified during its creation.

{% stepper %}
{% step %}
Locate the firewall endpoint service name in Strata Cloud Manager.

1. In the SCM console, select **System Settings** > **Device Management** > **Cloud NGFWs**.
2. Click the Firewall ID or firewall name of your deployed Managed AIRS for AWS resource.
3. Select **Endpoint Management** from the left navigation pane.
4. Under **Endpoints**, copy the VPC Endpoint Service Name.

   <figure><img src="../../../.gitbook/assets/endpoint-management-mairs.png" alt=""></figure>
{% endstep %}

{% step %}
Create NGFW endpoints in your AWS VPC.

1. Log in to your AWS Management Console and select **VPC** > **Endpoints**.
2. Click **Create endpoint**.
3. Under **Service category**, select **Other endpoint services**.
4. Paste the **Service Name** you copied from SCM and click **Verify service**.
5. Select the **VPC** and the **Availability Zones/Subnets** where you want the firewall endpoints to reside (your Trust or App subnets).
6. Select the **Security Group** that allows the necessary traffic to pass to the endpoint.
7. Click **Create endpoint**.

   <figure><img src="../../../.gitbook/assets/create-endpoint-aws.png" alt=""></figure>
{% endstep %}

{% step %}
Update VPC route tables to redirect traffic to the Managed AIRS for AWS endpoint.

Modify your AWS VPC route tables (for example, your Internet Gateway ingress route table or private subnet route tables) to set the Managed AIRS for AWS endpoints as the next hop for traffic you want to inspect.

1. In the AWS Console, select **VPC** > **Route Tables**.
2. Select the route table for the subnets you want to protect, such as your Public Subnet or Private App Subnet.
3. Click **Edit Routes**.
4. Add or modify a route (for example, 0.0.0.0/0) and set the **Target** to **VPCE Endpoint**.
5. Select the **Endpoint ID** you created in the previous step.
6. Click **Save changes**.

   Traffic now flows from your VPC through the Managed AIRS for AWS resource for inspection.

   <figure><img src="../../../.gitbook/assets/edit-routes.png" alt=""></figure>
{% endstep %}
{% endstepper %}
