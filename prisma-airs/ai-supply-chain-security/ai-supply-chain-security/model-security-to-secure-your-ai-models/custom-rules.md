---
description: Learn how to create, view, list, update, archive, and unarchive custom rules in Prisma AIRS AI Model Security.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/custom-rules
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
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

# Custom Rules

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

Custom rules let you define your own security checks in addition to the built-in managed rules. A custom rule is a tenant-wide rule that evaluates a model scan's labels and the pass/fail results of managed rules, combined with AND/OR logic, and produces a violation message and remediation steps that you define when its condition matches.

A custom rule is defined at the tenant level and then assigned to one or more security groups, where each assignment is blocking, allowing (non-blocking), or disabled. A custom rule can only be assigned to a security group whose source type is in the rule's compatible sources.

The `rule_action` field controls the polarity of the check. `FAIL` (default) produces a violation when the condition matches. `PASS` produces a violation when the condition does not match.

When you create or update a custom rule, its condition is validated. A request is rejected with a `422` error if it references a managed rule that does not exist, if the condition is unsatisfiable (an AND group that can never be true), is a tautology (an OR group that is always true), or exceeds the depth or leaf-node limits.

Custom rules follow these limits:

<table>
<thead><tr><th width="460">Property</th><th width="306">Limit</th></tr></thead>
<tbody>
<tr><td>Active custom rules per tenant</td><td>100</td></tr>
<tr><td>Custom rule assignments per security group</td><td>25</td></tr>
<tr><td>Condition nesting depth</td><td>25 levels</td></tr>
<tr><td>Condition leaf nodes (<em>total per rule</em>)</td><td>100</td></tr>
</tbody>
</table>

## Create a Custom Rule <a href="#task-create-custom-rule" id="task-create-custom-rule"></a>

A Custom Model Security Rule in Prisma AIRS is a user-defined policy that establishes specific criteria and automated responses for evaluating AI model security posture. These rules enable tailored security enforcement beyond default policies by integrating various data points to determine compliance or identify violations in your environment.

The core components of a Custom Model Security Rule include rule details, conditions, and actions.

* ***Rule*** details define the custom rule's identity and scope. This includes unique identifiers, descriptive metadata, and the [AI model sources](../../../../ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/default-security-groups-and-rules.md) the rule evaluates.
* ***Conditions*** are criteria that a Custom Model Security Rule evaluates against an AI model or its metadata.
* When met, these conditions trigger the rule's defined ***actions***, providing granular control in your network.
  * Label-based conditions evaluate specific key-value pairs (labels) associated with an AI model. This enables contextual evaluation based on organizational tagging or metadata, such as checking if an *environment* label is *development*.
  * Managed rule-based conditions incorporate outcomes from existing, predefined Prisma AIRS security rules. This enables the custom rule to leverage other security evaluations, such as checking if a *Managed Rule* like *Organization is Blocked* has a *Pass* outcome, supporting hierarchical rule logic in your environment.

  Actions define the specific response when all conditions of a Custom Model Security Rule are met. This includes determining the security posture and providing feedback. An action can set the rule outcome to *PASS*. Custom violation and remediation text can be configured to provide specific details and guidance when a rule is violated.

Custom Model Security Rules are assigned to Model Security Groups, which are logical containers dictating which rules apply to specific AI models. This facilitates organized and scalable policy enforcement in your environment. Link custom rules to one or more existing Model Security Groups to activate their evaluation.

You can create a custom rule through Strata Cloud Manager, the Python SDK, or the CLI.

**Create using CLI**

{% code overflow="wrap" %}
```
model-security create-custom-rule \
    --name "Block unlicensed production models" \
    --description "Enforce licensing on production HF models" \
    --violation-message "Production models must pass the License Exists check" \
    --remediation-message "Add a license to the model card" \
    --rule-action FAIL \
    --compatible-sources HUGGING_FACE \
    --condition '{"operator":"and","conditions":[{"type":"label","key":"env","operator":"equals","value":"production"},{"type":"rule_result","rule_uuid":"12345678-1234-1234-1234-123456789012","operator":"equals","value":"FAILED"}]}'
```
{% endcode %}

**Create using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.mgmt.models.CustomRuleCreateRequestSchema import CustomRuleCreateRequestSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

rule = client.create_custom_rule(
    data=CustomRuleCreateRequestSchema(
        name="Block unlicensed production models",
        description="Enforce licensing on production HF models",
        compatible_sources=["HUGGING_FACE"],
        rule_action="FAIL",
        violation_message="Production models must pass the License Exists check",
        remediation_message="Add a license to the model card",
        condition={
            "operator": "and",
            "conditions": [
                {"type": "label", "key": "env", "operator": "equals", "value": "production"},
                {"type": "rule_result", "rule_uuid": "12345678-1234-1234-1234-123456789012", "operator": "equals", "value": "FAILED"},
            ],
        },
    )
)

print(f"Created custom rule: {rule.uuid}")
```
{% endcode %}

**Create using Strata Cloud Manager**

This procedure guides you through creating a custom model security rule in Prisma AIRS. Custom rules enhance your AI supply chain security by defining specific conditions and actions based on your organization's compliance and risk management needs.

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations** > **Security Rules**, and then **New Custom Rule**.

   <figure><img src="../../../.gitbook/assets/custom-rule-builder.png" alt=""></figure>
2. Define the **Rule Details**:
   1. For **Rule Name**, enter a descriptive name.
   2. For **Rule Description**, enter a description of the rule.
   3. For **Compatible Sources for this rule**, select all [compatible sources](../../../../ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/default-security-groups-and-rules.md) the rule applies to.

      <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>The compatible sources you select will determine which Model Security Group it can be assigned to. Therefore select all the sources that this rule would be compatible with.</li><li>You cannot change compatible sources after you create the rule.</li></ul></div>
3. Configure the **Conditions and Actions** for the rules:
   1. Define one or more **Label based** conditions. For example, set **environment** equals **development**.
   2. Define one or more **Managed Rule based** conditions. For example, set **Organization is Blocked** equals **Pass**.
   3. For **Action**, select **If the condition is true, the rule outcome is PASS**, **If the condition is true, the rule outcome is FAIL**.
   4. For custom **Violation Text**, enter the message to display when the rule is violated.
   5. For custom **Remediation Text**, enter the remediation guidance.
4. Assign the rule to one or more Model Security Groups by selecting them from the list.
5. Select the **Assign Rule and Finish**. The custom rule is saved and applied to the selected model security groups.

## View a Custom Rule <a href="#task-view-custom-rule" id="task-view-custom-rule"></a>

You can view a custom rule through the Python SDK or the CLI.

**View using CLI**

{% code overflow="wrap" %}
```
model-security get-custom-rule \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012"
```
{% endcode %}

**View using Python SDK**

{% code overflow="wrap" %}
```
rule = client.get_custom_rule(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012"
)
```
{% endcode %}

## List Custom Rules <a href="#task-list-custom-rules" id="task-list-custom-rules"></a>

You can list custom rules through Strata Cloud Manager, the Python SDK, or the CLI.

**List using CLI**

{% code overflow="wrap" %}
```
model-security list-custom-rules \
    --search-query "Block" \
    --source-types HUGGING_FACE \
    --is-archived false \
    --sort-field created_at \
    --sort-dir desc \
    --limit 50 \
    --skip 0
```
{% endcode %}

**List using Python SDK**

{% code overflow="wrap" %}
```
result = client.list_custom_rules(
    search_query="Block",
    source_types=["HUGGING_FACE"],
    is_archived=False,
    sort_field="created_at",
    sort_dir="desc",
    limit=50,
    skip=0,
)
```
{% endcode %}

**List using Strata Cloud Manager**

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations**.
2. Select the **Security Rules** tab to view all custom rules.

   <figure><img src="../../../.gitbook/assets/list-custom-rules.png" alt=""></figure>

## Update a Custom Rule <a href="#task-update-custom-rule" id="task-update-custom-rule"></a>

You can update the name, description, condition, rule action, violation message, and remediation message of a custom rule through the Python SDK or the CLI. An archived rule cannot be updated (returns a `422` error). Unarchive it first.

**Update using CLI**

{% code overflow="wrap" %}
```
model-security update-custom-rule \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012" \
    --name "Updated name" \
    --description "Updated description" \
    --rule-action FAIL \
    --violation-message "Updated violation message" \
    --remediation-message "Add a license to the model card" \
    --condition '{"type":"label","key":"team","operator":"exists"}'
```
{% endcode %}

**Update using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.generated.mgmt.models.CustomRuleUpdateRequestSchema import CustomRuleUpdateRequestSchema

rule = client.update_custom_rule(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012",
    data=CustomRuleUpdateRequestSchema(
        name="Updated name",
        description="Updated description",
        rule_action="FAIL",
        violation_message="Updated violation message",
        remediation_message="Add a license to the model card",
        condition={"type": "label", "key": "team", "operator": "exists"},
    ),
)
```
{% endcode %}

**Update using Strata Cloud Manager**

This procedure guides you through modifying existing Model Security Rules within your Prisma AIRS AI Supply Chain configuration. It covers editing rule names and descriptions from both the main list view and the detailed rule view, demonstrating a full edit cycle in your environment.

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations** and then **Security Rules** tab.
2. Locate the custom rule you want to update and select the **Edit Rule** icon. The **Edit Model Security Rule Overview** dialog opens.
3. Update the rule details as needed:
   * For **Rule Name**, enter the new name.
   * (`Optional`) For **Description**, enter the new description.
4. Select **Save Changes**. The updated details appear in the rule list.

## Associate Custom Rules with a Security Group <a href="#task-associate-custom-rules" id="task-associate-custom-rules"></a>

Custom rules have an immutable set of compatible model source types. They can be assigned to any supply chain security group that contains configurations for any corresponding source types. For example, if your custom rule is compatible with Hugging Face and S3 sources, it can be assigned to a [supply chain security group](../get-started-with-ai-model-security/customizing-security-groups.md) that has Hugging Face rules enabled, S3 rules enabled, or both. You can update a supply chain security group's compatible model sources at any time if you'd like to make it compatible with a custom rule.

A custom rule is evaluated during a scan only after you assign it to the security group used for that scan. Each assignment has one of three states: `BLOCKING`, `ALLOWING`, or `DISABLED`. You can assign a custom rule to one or more security groups through the Python SDK or the CLI.

{% hint style="info" icon="file-pen" %}
* If you remove that source type from the supply chain security group in the future, the custom rule will NOT be reassigned if you add the source type back later. You must manually redo the association.
* Batch assignment uses partial-success processing: each security group is processed independently, so a failure on one does not roll back the others. Check the per-item status in the response before assuming all assignments succeeded. You cannot assign an archived custom rule; unarchive it first.
{% endhint %}

**Assign a Custom Rule to Security Groups using CLI**

{% code overflow="wrap" %}
```
model-security batch-assign-custom-rule \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012" \
    --assignments '[{"security_group_uuid":"aaaaaaaa-1111-1111-1111-aaaaaaaaaaaa","state":"BLOCKING"},{"security_group_uuid":"bbbbbbbb-2222-2222-2222-bbbbbbbbbbbb","state":"ALLOWING"}]'
```
{% endcode %}

**Assign a Custom Rule to Security Groups using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.mgmt.models.BatchAssignCustomRuleRequestSchema import BatchAssignCustomRuleRequestSchema
from model_security_client.generated.mgmt.models.CustomRuleAssignmentSchema import CustomRuleAssignmentSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

result = client.batch_assign_custom_rule(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012",
    data=BatchAssignCustomRuleRequestSchema(
        assignments=[
            CustomRuleAssignmentSchema(
                security_group_uuid="aaaaaaaa-1111-1111-1111-aaaaaaaaaaaa",
                state="BLOCKING",
            ),
            CustomRuleAssignmentSchema(
                security_group_uuid="bbbbbbbb-2222-2222-2222-bbbbbbbbbbbb",
                state="ALLOWING",
            ),
        ]
    ),
)
```
{% endcode %}

**Assign a Custom Rule to Security Groups using Strata Cloud Manager**

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations**.
2. Select the **Security Rules** tab and select the desired custom rule.
3. Navigate to the **Compatible Model Security Groups** tab.
4. Expand any of the supply chain security groups, and select which compatible model source types in that security group to apply this custom rule to.

<figure><img src="../../../.gitbook/assets/assign-custom-rule-to-sc.png" alt=""></figure>

You can list the security groups a custom rule is assigned to through the Python SDK or the CLI.

**List the Security Groups a Custom Rule is Assigned To using CLI**

{% code overflow="wrap" %}
```
model-security list-custom-rule-security-groups \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012" \
    --limit 50 \
    --skip 0
```
{% endcode %}

**List the Security Groups a Custom Rule is Assigned To using Python SDK**

{% code overflow="wrap" %}
```
result = client.list_custom_rule_security_groups(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012",
    limit=50,
    skip=0,
)
```
{% endcode %}

You can remove a custom rule assignment from a security group through the Python SDK or the CLI.

**Remove a Custom Rule Assignment using CLI**

{% code overflow="wrap" %}
```
model-security remove-custom-rule-assignment \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012" \
    --sg-uuid "aaaaaaaa-1111-1111-1111-aaaaaaaaaaaa"
```
{% endcode %}

**Remove a Custom Rule Assignment using Python SDK**

{% code overflow="wrap" %}
```
client.remove_custom_rule_assignment(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012",
    sg_uuid="aaaaaaaa-1111-1111-1111-aaaaaaaaaaaa",
)
```
{% endcode %}

## Archive a Custom Rule <a href="#task-archive-custom-rule" id="task-archive-custom-rule"></a>

Archiving is a soft delete; the rule is retained and can be unarchived later. You can archive a custom rule through Strata Cloud Manager, the Python SDK, or the CLI.

**Archive using CLI**

{% code overflow="wrap" %}
```
model-security archive-custom-rule \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012"
```
{% endcode %}

**Archive using Python SDK**

{% code overflow="wrap" %}
```
client.archive_custom_rule(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012"
)
```
{% endcode %}

**Archive using Strata Cloud Manager**

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations**.
2. Select the **Security Rules** tab.
3. Locate the custom rule you want to archive from the **Active** rules list.
4. Select the **Archive Rule** icon next to the desired rule.
5. In the confirmation dialog, select **Archive this rule**.

   <figure><img src="../../../.gitbook/assets/archive-custom-rule.png" alt=""></figure>
6. Select the **Archived** tab to verify the rule appears in the list.

## Unarchive a Custom Rule <a href="#task-unarchive-custom-rule" id="task-unarchive-custom-rule"></a>

You can unarchive a custom rule through Strata Cloud Manager, the Python SDK, or the CLI.

**Unarchive using CLI**

{% code overflow="wrap" %}
```
model-security unarchive-custom-rule \
    --custom-rule-uuid "12345678-1234-1234-1234-123456789012"
```
{% endcode %}

**Unarchive using Python SDK**

{% code overflow="wrap" %}
```
client.unarchive_custom_rule(
    custom_rule_uuid="12345678-1234-1234-1234-123456789012"
)
```
{% endcode %}

**Unarchive using Strata Cloud Manager**

1. Select **Prisma AIRS** > **AI Supply Chain** > **Configurations**.
2. Select the **Security Rules** tab.
3. Select the **Archived** tab to view archived custom rules.
4. Locate the custom rule you want to unarchive.
5. Select the **Unarchive Rule** icon next to the rule. The selected rule will be successfully restored.
6. Select the **Active** tab to verify the rule appears in the list.
