---
description: Prerequisites for onboarding an AWS cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prerequisites
source_modified: Fri Nov 06 05:17:23 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# AWS Cloud Account Onboarding Prerequisites

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

This section outlines the prerequisites for onboarding an AWS cloud account in Strata Cloud Manager.

On this page, you will:

* [Create an AWS S3 Bucket](#task-ebh_nkf_bdc)
* [AWS VPC Flow Logs](#task-wxv_xkf_bdc)
* [Enable Access from AWS in EKS Authentication](#task-j4q_mlf_bdc)
* [Associate a Role for VM Model Invocation](#task-jt4_b4f_bdc)
* [Assign Role to Pods for Model Access](#task-s3h_44f_bdc)

{% hint style="info" icon="file-pen" %}
Palo Alto Networks is migrating Discovery services to a new infrastructure from the Strata Cloud Manager environment to the Multi-Cloud Security Fabric (MSF) platform. This change affects existing customers who have onboarded cloud accounts and requires action. See the section [Migrate from Discovery Services](#task-qtm_hwf_wjc).
{% endhint %}

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

## Create an AWS S3 Bucket <a href="#task-ebh_nkf_bdc" id="task-ebh_nkf_bdc"></a>

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Open the **S3** service.
{% endstep %}

{% step %}
Click on **Create bucket**.
{% endstep %}

{% step %}
View the AWS region where your bucket will be created. The region must be the same region in which you have your AI models.
{% endstep %}

{% step %}
Enter a unique **Bucket name.**
{% endstep %}

{% step %}
Configure options (if needed) and choose **Create bucket**.

See [Amazon S3 bucket creation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html?icmpid=docs_s3_hp_create_bucket_page) for available options.
{% endstep %}
{% endstepper %}

## AWS VPC Flow Logs <a href="#task-wxv_xkf_bdc" id="task-wxv_xkf_bdc"></a>

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Go to the **VPC dashboard > Subnets.**
{% endstep %}

{% step %}
Select the subnet for application VPC and switch to the **Flow logs** tab.
{% endstep %}

{% step %}
Create a flow log or edit an existing flow log.

<figure><img src="../../.gitbook/assets/aws-flow-logs.png" alt=""></figure>

1. Enter a **Name**.
2. Under **Destination**, select **Send to an Amazon S3 bucket** you created in the previous section and provide the ARN for the S3 bucket.
3. Enter the **S3 bucket ARN**.
4. For Log record format, choose **Custom Format** and select all the **Standard attributes.**
5. To partition your flow logs per hour, choose Every 1 hour (60 mins) in **Partition logs by time**.
6. Leave the remaining settings as default, unless your use case requires specific configurations.
7. Choose **Create flow log** or **Save**.
{% endstep %}

{% step %}
Go to the [AWS Bedrock Console](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) to manage model permissions and enable model access.

1. In the left navigation pane, select **Settings** under the **Bedrock Configurations** section.
2. Toggle **Model invocation logging** to enable logging.
3. Choose **S3 only** as the logging destination.
4. In the **S3 location** field, select the S3 bucket name you created earlier for storing logs.
5. Click **Save settings** to apply your changes.
{% endstep %}
{% endstepper %}

## Enable Access from AWS in EKS Authentication <a href="#task-j4q_mlf_bdc" id="task-j4q_mlf_bdc"></a>

Allow the EKS clusters to authenticate users based on their IAM roles. Configure the following so the Prisma AIRS AI Runtime firewall can discover the pod assets.

Before you begin, [create an Amazon EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html) in your cloud environment.

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Go to Elastic Kubernetes Service.
{% endstep %}

{% step %}
Open the EKS Console.
{% endstep %}

{% step %}
Click on your EKS cluster and select the **Access** tab within that cluster page.

1. Click **Manage access**.
2. Under **Cluster authentication mode**, select **EKS API and ConfigMap**.

   <figure><img src="../../.gitbook/assets/aws-configure-clusters.png" alt=""></figure>
3. **Save changes**.
4. Add the following IP addresses to allow the Strata Cloud Manager to access your public cluster for discovery (This step is applicable when you have enabled **Public** access to your cluster endpoint):
   * Navigate to your cluster and go to **Networking > Manage endpoint access.**
   * Under **cluster endpoint access** select **Public**.
   * Expand **Advanced settings** to allow the perimeter firewall and add the following IP addresses to access this cluster:

   **For perimeter firewall IP addresses in specific regions**:

| Country | Region | IP Address | Total IPs |
| - | - | - | - |
| US | us-central1 | 34.135.174.89 | 15 |
| US | us-central1 | 34.173.206.52 | 15 |
| US | us-central1 | 34.172.74.250 | 15 |
| US | us-central1 | 34.66.246.164 | 15 |
| US | us-central1 | 35.225.238.124 | 15 |
| US | us-central1 | 35.223.231.169 | 15 |
| US | us-central1 | 34.58.60.130 | 15 |
| US | us-central1 | 35.238.28.62 | 15 |
| US | us-central1 | 34.67.76.48 | 15 |
| US | us-central1 | 104.154.217.19 | 15 |
| US | us-central1 | 35.202.179.253 | 15 |
| US | us-central1 | 34.123.101.142 | 15 |
| US | us-central1 | 35.223.77.154 | 15 |
| US | us-central1 | 34.136.4.143 | 15 |
| US | us-central1 | 34.136.232.4 | 15 |
| UK | europe-west2 | 35.197.230.50 | 3 |
| UK | europe-west2 | 34.142.88.154 | 3 |
| UK | europe-west2 | 34.153.135.44 | 3 |
| IN | asias-south1 | 34.47.134.16 | 3 |
| IN | asias-south1 | 34.47.232.163 | 3 |
| IN | asias-south1 | 35.200.177.181 | 3 |
| SG | asia-southeast1 | 34.142.217.106 | 2 |
| SG | asia-southeast1 | 34.124.247.210 | 2 |
| CA | northamerica-northeast1 | 34.118.182.133 | 3 |
| CA | northamerica-northeast1 | 34.19.130.171 | 3 |
| CA | northamerica-northeast1 | 34.19.130.16 | 3 |
| DE | europe-west10 | 34.32.8.22 | 3 |
| DE | europe-west10 | 34.32.127.161 | 3 |
| DE | europe-west10 | 34.32.63.252 | 3 |
| AU | australia-southeast1 | 34.87.236.168 | 3 |
| AU | australia-southeast1 | 35.244.93.204 | 3 |
| AU | australia-southeast1 | 34.40.145.131 | 3 |

<figure><img src="../../.gitbook/assets/aws-whitelist-ip-addresses.png" alt=""></figure>
{% endstep %}

{% step %}
**Save Changes**.
{% endstep %}
{% endstepper %}

## Associate a Role for VM Model Invocation <a href="#task-jt4_b4f_bdc" id="task-jt4_b4f_bdc"></a>

Grant EC2 instances permissions to invoke Bedrock models. Associate a role to log actions under that role, enhancing security and simplifying permission management without using local keys.

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Open **IAM Roles**.
{% endstep %}

{% step %}
Create a new role or edit an existing one.
{% endstep %}

{% step %}
Under **Trust relationships** Select Trusted Entity.
{% endstep %}

{% step %}
**Configure Trust Policy** and add the following Trust Policy:

{% code overflow="wrap" %}
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
{% endcode %}

This policy grants EC2 instances permission to assume the role, enabling them to use the permissions defined in the role's policy.
{% endstep %}

{% step %}
Under the **Permissions** tab, click on your policy.

1. Search and attach the *Bedrock > InvokeModel* services under **Add actions**.
2. Click **Next** and **Save changes**.
3. Or, create or attach a policy with the following permissions:

   ```
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "VisualEditor0",
         "Effect": "Allow",
         "Action": "bedrock:InvokeModel",
         "Resource": "*"
       }
     ]
   }
   ```

   This step ensures that the EC2 instances have the necessary permissions to invoke models using the Bedrock service.
4. Review and Create Role.
{% endstep %}

{% step %}
Choose **Next: Tags**, add any tags if needed, then choose **Next: Review**.
{% endstep %}

{% step %}
Review your settings and select **Create role**.
{% endstep %}
{% endstepper %}

## Assign Role to Pods for Model Access <a href="#task-s3h_44f_bdc" id="task-s3h_44f_bdc"></a>

Assign a role to the pods to enable access to the models, similar to the configuration for unprotected VM traffic.

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Go to **Elastic Kubernetes Service (EKS)**.
{% endstep %}

{% step %}
Select your EKS cluster.
{% endstep %}

{% step %}
Go to **Access > Pod Identity associations**.
{% endstep %}

{% step %}
[Assign IAM roles to Kubernetes service accounts - Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html).
{% endstep %}
{% endstepper %}

## Migrate from Discovery Services <a href="#task-qtm_hwf_wjc" id="task-qtm_hwf_wjc"></a>

When migrating consider the following:

* If you have public EKS or self-managed Kubernetes clusters, add the following new perimeter firewall public IP addresses to the API server endpoint allow list. These IPs replace those from the Strata Cloud Manager infrastructure. Container workload discovery will be interrupted until the new IPs are added.
* AWS account enable/disable status is not affected by this migration. Only customers with public clusters need to take action to restore container workload discovery.
* Cloud IP Tag service (CIPT) is not impacted by this migration for AWS accounts.

{% hint style="success" icon="trophy" %}
Migration instructions are provided on the [Migrate from Discovery Services](../cloud-resource-discovery/migrate-from-discovery-services.md) page.
{% endhint %}
