---
description: Cloud NGFW pay-as-you-go (PAYG) pricing.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-reference/managed-airs-aws-pricing
source_modified: Nov 20, 2026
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

# Managed AIRS for AWS Pricing

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Account (CSP)

<i class="fa-clone">:clone:</i> User role (either tenant or administrator)
{% endcolumn %}
{% endcolumns %}

Managed AIRS for AWS is available as a pay-as-you-go (PAYG) subscription in the [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-nkug66dl4df4i). With this model, you pay only for what you use each month, with all charges consolidated on the invoice you receive from AWS. You can also enjoy AWS Marketplace benefits such as consolidated billing [Amazon Web Services Enterprise Discount Program (EDP)](https://aws.amazon.com/marketplace/pp/prodview-3fx7t7nmhpksw).

You pay an hourly rate for each Managed AIRS resource. You also pay for the amount of traffic, billed by the gigabyte, processed by the NGFW resource. Additionally, you pay an hourly rate and for the amount of traffic processed by your Managed AIRS resource when you configure security services add-ons (such as Threat Prevention, Advanced URL Filtering, DNS Security, or WildFire) or the centralized management add-on. The rate charged for the traffic also depends on the aggregate traffic processed by all NGFWs in the tenant during the month (referred to as tiered traffic pricing).

**Credit Pricing Model**

You can procure and associate [Software NGFW Credits](credit-distribution/README.md) to your tenant by paying an upfront cost for a long-term contract of one, two, or three years. You purchase these credits while taking advantage of AWS Marketplace benefits such as consolidated billing, AWS EDP, and automated or configurable renewals. Software NGFW credits allow you to consume Managed AIRS resources in your tenant at a lower cost up to a specific capacity until your contract expires. You can add contract credits to your tenant through the [Software NGFW Credits](credit-distribution/README.md) process.

The Managed AIRS for AWS platform manages all credit enforcement as follows:

* The platform ensures a tenant has an active Cloud Marketplace subscription and meters consumption hourly as PAYG units.
* When a customer allocates credits to a tenant, the platform begins to meter that tenant's usage both as hourly PAYG units and equivalent Credit units.
* It continuously validates if the tenant's consumption exceeds the allocated credits.
* If a customer goes over their limit, the platform calculates the overage and sends PAYG metering records to the Cloud Provider's marketplace metering service.

  Thus, the platform seamlessly switches between Software NGFW credits and an active Marketplace subscription to ensure uninterrupted service. For example, when credits expire, the tenant automatically reverts to PAYG.

{% hint style="info" icon="file-pen" %}
If your monthly average consumption exceeds the purchased credits, overages are charged at PAYG rates.
{% endhint %}

{% hint style="info" icon="file-pen" %}
If you add Software NGFW credits during a free-trial period, your contract starts immediately and overrides the free trial.
{% endhint %}

{% hint style="info" icon="file-pen" %}
Use the [Managed AIRS for AWS pricing estimator](https://www.paloaltonetworks.com/resources/tools/ngfw-pricing-estimator) to help you determine AWS pricing for your Managed AIRS tenant.
{% endhint %}

**Metering and Billing**

Managed AIRS for AWS consumption translates to pay-as-you-go hourly pricing or as Software NGFW credits as described in the tables below.

You pay an hourly rate for each Managed AIRS resource. You also pay for the amount of traffic, billed by the gigabyte, processed by the NGFW resource.

<table>
<thead><tr><th width="287">SKU Type</th><th width="192">Standard SKU</th><th width="287">Premium SKU</th></tr></thead>
<tbody>
<tr><td>Base Charge</td><td>$0.00 / hour (Base rate applies)</td><td>$1.50 Base + $1.50 Premium / hour (Total: $3.00 / hr) (250.0 Credits)</td></tr>
<tr><td>Traffic Tier 1 (up to 15 TB)</td><td>Included in Base (Base rate applies)</td><td>$0.065 / GB (5.4 Credits)</td></tr>
<tr><td>Traffic Tier 2 (15 TB to 30 TB)</td><td>Included in Base (Base rate applies)</td><td>$0.045 / GB (3.87 Credits)</td></tr>
<tr><td>Traffic Tier 3 (Above 30 TB)</td><td>Included in Base (Base rate applies)</td><td>$0.030 / GB (2.5 Credits)</td></tr>
<tr><td>Each Additional AZ</td><td>$0.00 / hour (Base rate applies)</td><td>$0.50 Base + $0.50 Premium / hour (Total: $1.00 / hr) (83.4 Credits)</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
Usage hour is metered on each NGFW resource you deploy. *Traffic* is metered across all NGFW resources deployed in your Managed AIRS for AWS tenant.
{% endhint %}

**Cloud-Delivered Security Services (CDSS) add-on Consumption**

Your security services add-on consumption is metered on each NGFW resource for each hour you have enabled the add-on and for the amount of traffic processed by that NGFW, when you configured it. The charged rate for the traffic also depends on the aggregate traffic processed by all NGFWs in the tenant during the month (referred to as *tiered traffic pricing*).

<table>
<thead><tr><th colspan="2">Threat Prevention add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.300</td><td></td><td>25.0</td><td>11.40</td><td>9.66</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.100</td><td></td><td>8.3</td><td>3.80</td><td>3.22</td></tr>
<tr><td rowspan="2">Usage Hour (Premium)</td><td>Up to 3 AZs</td><td>$ 0.600</td><td></td><td>50.0</td><td>22.90</td><td>19.41</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.200</td><td></td><td>16.7</td><td>7.60</td><td>6.44</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.013</td><td>1.1</td><td>0.5</td><td>0.42</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.009</td><td>0.7</td><td>0.3</td><td>0.25</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.006</td><td>0.5</td><td>0.2</td><td>0.17</td></tr>
</tbody>
</table>

<table>
<thead><tr><th colspan="2">Advanced Threat Prevention add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.450</td><td></td><td>37.5</td><td>17.10</td><td>14.49</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.150</td><td></td><td>0.3</td><td>5.70</td><td>4.83</td></tr>
<tr><td rowspan="2">Usage Hour* (Premium)</td><td>Up to 3 AZs</td><td>$ 0.900</td><td></td><td>75</td><td>34.30</td><td>29.07</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.300</td><td></td><td>25.00</td><td>11.40</td><td>9.66</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.020</td><td>1.7</td><td>0.8</td><td>0.68</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.014</td><td>1.2</td><td>0.5</td><td>0.42</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.009</td><td>0.8</td><td>0.3</td><td>0.25</td></tr>
</tbody>
</table>

<table>
<thead><tr><th colspan="2">Advanced DNS Security add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.450</td><td></td><td>37.5</td><td>17.10</td><td>14.49</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.1485</td><td></td><td>12.37</td><td>5.70</td><td>4.83</td></tr>
<tr><td rowspan="2">Usage Hour* (Premium)</td><td>Up to 3 AZs</td><td>$ 0.900</td><td></td><td>75</td><td>34.30</td><td>29.07</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.300</td><td></td><td>24.75</td><td>11.40</td><td>9.66</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.019</td><td>1.626</td><td>0.8</td><td>0.68</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.0135</td><td>1.125</td><td>0.5</td><td>0.42</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.009</td><td>0.75</td><td>0.3</td><td>0.25</td></tr>
</tbody>
</table>

<table>
<thead><tr><th colspan="2">Advanced WildFire add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.450</td><td></td><td>37.5</td><td>17.10</td><td>14.49</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.1485</td><td></td><td>12.375</td><td>5.70</td><td>4.83</td></tr>
<tr><td rowspan="2">Usage Hour* (Premium)</td><td>Up to 3 AZs</td><td>$ 0.900</td><td></td><td>75</td><td>34.30</td><td>29.07</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.300</td><td></td><td>24.75</td><td>11.40</td><td>9.66</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.0195</td><td>1.626</td><td>0.8</td><td>0.68</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.0135</td><td>1.125</td><td>0.5</td><td>0.42</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.009</td><td>0.75</td><td>0.3</td><td>0.25</td></tr>
</tbody>
</table>

<table>
<thead><tr><th colspan="2">Advanced URL Filtering add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.450</td><td></td><td>37.5</td><td>17.10</td><td>14.49</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.100</td><td></td><td>8.3</td><td>5.70</td><td>4.83</td></tr>
<tr><td rowspan="2">Usage Hour* (Premium)</td><td>Up to 3 AZs</td><td>$ 0.900</td><td></td><td>75</td><td>34.30</td><td>29.07</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.300</td><td></td><td>25.00</td><td>11.40</td><td>9.66</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.020</td><td>1.7</td><td>0.8</td><td>0.68</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.014</td><td>1.2</td><td>0.5</td><td>0.42</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.009</td><td>0.8</td><td>0.3</td><td>0.25</td></tr>
</tbody>
</table>

<table>
<thead><tr><th colspan="2">DLP add-on</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour* (Standard)</td><td>Up to 3 AZs</td><td>$ 0.600</td><td></td><td>50.0</td><td>22.90</td><td>19.41</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.200</td><td></td><td>16.7</td><td>7.60</td><td>6.44</td></tr>
<tr><td rowspan="2">Usage Hour* (Premium)</td><td>Up to 3 AZs</td><td>$ 1.200</td><td></td><td>100</td><td>45.70</td><td>38.73</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.400</td><td></td><td>33.3</td><td>15.20</td><td>12.88</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.026</td><td>2.2</td><td>1</td><td>0.85</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.018</td><td>1.5</td><td>0.7</td><td>0.59</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.012</td><td>1.0</td><td>0.5</td><td>0.42</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
\*Usage hour is metered on each NGFW resource with CDSS add-on enabled.
{% endhint %}

**Centralized Management add-on Consumption**

You can use a Strata Cloud Manager to manage policy rules in your Managed AIRS resources. In that case, your centralized management add-on consumption is metered on each NGFW resource for each hour you have associated with a Strata Cloud Manager and for the amount of traffic processed by that NGFW resource, when you configured it. The rate you're charged for the traffic also depends on the aggregate traffic processed by all NGFWs in the tenant during the month (referred to as *tiered traffic pricing*).

{% hint style="info" icon="file-pen" %}
Managed AIRS sends logs to the same Strata Logging Services associated with your Strata Cloud Manager. You don't pay for additional storage. When used with Managed AIRS for AWS, Strata Logging Services automatically scales along with the Managed AIRS for AWS resources. As traffic throughput increases on these Managed AIRS resources, so does your available storage so that you don't need to worry about making manual adjustments to storage to save your log data.
{% endhint %}

<table>
<thead><tr><th colspan="2">Palo Alto Networks Centralized Management add-on (Strata Cloud Manager)</th><th>Price (per hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2">Usage Hour (Standard)</td><td>Up to 3 AZs</td><td>$ 0.450</td><td></td><td>37.0</td><td>17.10</td><td>14.49</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.150</td><td></td><td>12.5</td><td>5.70</td><td>4.83</td></tr>
<tr><td rowspan="2">Usage Hour (Premium)</td><td>Up to 3 AZs</td><td>$ 0.900</td><td></td><td>75.0</td><td>34.30</td><td>29.07</td></tr>
<tr><td>Each additional AZ</td><td>$ 0.300</td><td></td><td>25.0</td><td>11.40</td><td>9.66</td></tr>
<tr><td rowspan="3">Traffic Secured</td><td>First 15 TB/month</td><td></td><td>$ 0.020</td><td>1.1</td><td>0.80</td><td>0.68</td></tr>
<tr><td>Next 15 TB/month</td><td></td><td>$ 0.014</td><td>1.2</td><td>0.50</td><td>0.42</td></tr>
<tr><td>Above 30 TB/month</td><td></td><td>$ 0.009</td><td>0.8</td><td>0.34</td><td>0.29</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
*Usage hour* is metered on each NGFW resource associated with a Strata Cloud Manager.
{% endhint %}

**Networking add-on Consumption**

You can configure public IP addresses for the Managed AIRS resource using one of two methods. You can configure the Managed AIRS resource to use Palo Alto Networks managed AWS Elastic IP Address (EIP) addresses to perform source NAT for your VPC traffic. In this case, you will pay Palo Alto Networks for the hourly EIP management costs. Alternatively, you can transfer your BYOIPs to the Managed AIRS from your AWS account to avoid the hourly EIP management costs. For more information, see [BYOIPs with AWS IPAM](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-byoip.html).

<table>
<thead><tr><th colspan="2">Palo Alto Networks Egress NAT Add-On</th><th>Price (per Hour)</th><th>Price (per GB)</th><th>Equivalent Cloud NGFW Credits</th><th>Equivalent Software NGFW Credit with Premium Support</th><th>Equivalent Software NGFW Credit without Premium Support</th></tr></thead>
<tbody>
<tr><td rowspan="2"><strong>Egress NAT IP</strong></td><td>Palo Alto Networks managed AWS EIP</td><td>$0.01</td><td></td><td>0.8</td><td>0.3809</td><td>0.32</td></tr>
<tr><td>Bring Your Own IP</td><td>$0.00</td><td></td><td>0.0</td><td>0.0</td><td>0.00</td></tr>
<tr><td rowspan="2"><strong>Egress Data Transfer</strong></td><td>US East (N.Virginia), US East (Ohio), US West (N.California), US West (Oregon), Canada (Central), Europe (Ireland), Europe (London), Europe (Stockholm), Europe (Frankfurt), Europe (Paris), Europe (Milan)</td><td></td><td>$0.090</td><td>7.5</td><td>3.4</td><td>2.90</td></tr>
<tr><td>Other AWS regions</td><td></td><td>$0.120</td><td>10</td><td>4.5704</td><td>3.87</td></tr>
</tbody>
</table>

**AWS Marketplace Metering Mechanism**

Managed AIRS uses the AWS SaaS subscription pricing model by translating the tenant's consumption into **Units** across multiple **Custom** dimensions and reporting it to AWS Marketplace, as shown in the table below. This mechanism provides the flexibility to aggregate your entire tenant's consumption based on a few dimensions. These dimensions include the deployment hours of all NGFWs, the amount of traffic they secure, and the number of security features they use per hour. The Managed AIRS translates Software NGFW credits and reports them as add-on units to the AWS Metering service.

<table>
<thead><tr><th colspan="2">AWS Marketplace</th><th>Managed AIRS SaaS Subscription Price</th></tr></thead>
<tbody>
<tr><td colspan="2"><strong>Base NGFW Usage Hours</strong></td><td>$ 1.5/unit</td></tr>
<tr><td colspan="2">(1 unit = 1 usage hour) up to 3 AZs</td><td></td></tr>
<tr><td colspan="2">(0.333 units = 1 usage hour) for additional AZs</td><td></td></tr>
<tr><td colspan="2"><strong>Traffic Secured &gt; First 15 TB/month</strong></td><td>$ 0.065/unit</td></tr>
<tr><td>(1 unit = 1 GB secured)</td><td></td><td></td></tr>
<tr><td colspan="2"><strong>Traffic Secured &gt; Next 15 TB/month</strong></td><td>$ 0.045/unit</td></tr>
<tr><td>(1 unit = 1 GB secured)</td><td></td><td></td></tr>
<tr><td colspan="2"><strong>Traffic Secured &gt; Above 30 TB/month</strong></td><td>$ 0.030/unit</td></tr>
<tr><td>(1 unit = 1 GB secured)</td><td></td><td></td></tr>
<tr><td colspan="2"><strong>Add-ons</strong></td><td>$ 0.012/unit</td></tr>
<tr><td colspan="2">(1 unit = 1 Cloud NGFW credit)</td><td></td></tr>
<tr><td colspan="2">Refer to the add-on tables above.</td><td></td></tr>
</tbody>
</table>
