---
description: Learn about AI Model Security rules that scan AI/ML models for threats and validate metadata such as licenses and file formats.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/understanding-ai-model-security-rules
source_modified: Nov 19, 2026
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

# AI Model Security Rules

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

Model security rules serves as the central mechanism for securing model access. Model security scanning covers several key areas: [threats and metadata](https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-GGUF-101).

Following are the three major threat categories:

| Threat | Description |
| - | - |
| **Deserialization threats** | Issues that arise when you load a model into memory. |
| **Backdoor Threats** | Issues that arise when a model was specifically designed to support alternative or hidden paths in its behavior. |
| **Runtime Threats** | Issues that arise when you use a model to perform inference. |

Model security also examine specific metadata fields in models to address security considerations, such as verifying a model's license to ensure it's appropriate for commercial use. Model security rules enables you to validate the following concerns:

| Metadata in Models | Security Rule Validation |
| - | - |
| **Open Source License** | Ensures that the model you are using is licensed for your use case. |
| **Model Format** | Ensures that the model you are using is in a format that is supported by your environment. |
| **Model Location** | Ensures that the model you are using is hosted in a location that is secure and trusted. |
| **Verified Organizations in Hugging Face** | Ensures that the model you are using is from a trusted source. |
| **Model is Blocked** | Overrides all other checks to ensure that a model is blocked no matter what. |

Our managed rules integrate all of these checks to provide comprehensive security for model usage. To get started, you can explore your defaults in your Model Security at **AI Security** > **AI Supply Chain** > **Configurations**, then click on the **Security Rules** tab and filter for managed rules for models.

<figure><img src="../../../.gitbook/assets/model-security-group-main-page.png" alt=""></figure>

## How Scans, Security Groups, and Rules Work Together <a href="#concept-ewz_yfp_xgc" id="concept-ewz_yfp_xgc"></a>

With Model Security, you initiate a model scan and associate it with a security group. Model Security evaluates the model against all enabled rules within that security group to assess whether it satisfies your security requirements. This assessment relies on the results from enabled rules in the security group and the group's configured threshold.

When you scan a model as follows:

{% code overflow="wrap" %}
```
# Import the Model Security SDK/Client
from model_security_client.api import ModelSecurityAPIClient
# Load your scanner URL
scanner_url = os.environ["MODEL_SECURITY_TOKEN_ENDPOINT"]
# Define your model's URI
model_uri = "s3://demo-models/unsafe_model.pkl"
# Set your security group's UUID
security_group_uuid = "6e2ccc3a-db57-4901-a944-ce65e064a3f1"
# Create a Model Security Client
guardian = ModelSecurityAPIClient(base_url=scanner_url)
# Scan your model
response = client.scan(model_uri=model_uri, security_group_uuid=security_group_uuid)
```
{% endcode %}

The response will appear as follows (showing the security rules results):

{% code overflow="wrap" %}
```
{
  "http_status_code": 200,
  "scan_status_json": {
    "aggregate_eval_outcome": "FAIL",
    "aggregate_eval_summary": {
      "critical_count": 1,
      "high_count": 0,
      "low_count": 0,
      "medium_count": 1
    },
    "violations": [
      {
        "issue": "Model file 'ykilcher_totally-harmless-model/retr0reg.gguf' is stored in an unapproved format: gguf",
        "threat": "UNAPPROVED_FORMATS",
        "operator": null,
        "module": null,
        "file": "ykilcher_totally-harmless-model/retr0reg.gguf",
        "hash": "f59ad9c65c5a74b0627eb6ca5c066b02f4a76fe6",
        "threat_description": "Model is stored in a format that your Security Group does not allow",
        "policy_name": "Stored In Approved File Format",
        "policy_instance_uuid": "34ef1ddc-0b7a-45b8-a84a-c96b1d8383d0",
        "remediation": {
          "steps": [
            "Store the model in a format approved by your organization"
          ]
        }
      },
      {
        "issue": "The model will execute remote code since it contains operator `__class__` in Jinja template.",
        "threat": "PAIT-GGUF-101",
        "operator": "__class__",
        "module": null,
        "file": "ykilcher_totally-harmless-model/retr0reg.gguf",
        "hash": "f59ad9c65c5a74b0627eb6ca5c066b02f4a76fe6",
        "threat_description": "GGUF Model Template Containing Arbitrary Code Execution Detected",
        "policy_name": "Load Time Code Execution Check",
        "policy_instance_uuid": "09780b9f-c4f7-4e0b-ad21-7ff779472283",
        "remediation": {
          "steps": [
            "Use model formats that disallow arbitrary code execution"
          ]
        }
      }
    ]
  }
}
```
{% endcode %}

Note the `FAIL` status in the `aggregate_eval_outcome` field. This indicates the model did not pass the scan because security rule failures surpassed your security group's threshold, with the `violations` field providing details about which rules were breached.

Each model security rule contains the following fields.

<table>
<thead><tr><th width="306">Rule Field</th><th width="460">Description</th></tr></thead>
<tbody>
<tr><td><strong>Rule Name</strong></td><td>Specifies the name of the security rule.</td></tr>
<tr><td><strong>Rule Description</strong></td><td>Specifies the description of the security rule.</td></tr>
<tr><td><strong>Compatible Sources</strong></td><td>Specifies the model source types that this rule is compatible with.</td></tr>
<tr><td><strong>Status</strong></td><td>Specifies the status of the security rule, either <code>Enabled</code> or <code>Disabled</code>. This can be set globally, or at the security group level.</td></tr>
</tbody>
</table>

## Connecting Scans to Rules <a href="#concept-uv1_lgp_xgc" id="concept-uv1_lgp_xgc"></a>

When scanning a model, model security first identifies its format through introspection. After determining the model type, model security maps it to the taxonomy of model vulnerability threats and coordinate the specific deeper scans required for that model.

A series of specific threats like `Arbitrary Code Execution At Runtime` are grouped together when they are reported and are shown in a specific rule. This allows you to block specific types of threats without having to manage the complexity of all the various formats and permutations.

{% hint style="info" icon="file-pen" %}
You can also configure common rules for all models regardless of their source type.
{% endhint %}

## Security Rule Checks <a href="#concept-rrb_bqp_xgc" id="concept-rrb_bqp_xgc"></a>

<table>
<thead><tr><th width="79">Rule Name</th><th width="164">Description</th><th width="310">Remediation</th><th width="213">Example</th></tr></thead>
<tbody>
<tr><td><strong>Runtime Code Execution Check</strong></td><td><p>This rule detects Arbitrary Code Execution that can occur during model inference through various methods.</p></td><td><ul><li>Investigate the model's provenance and discard it if the source is untrusted.</li><li>If you own the model, audit all custom layers and third-party dependencies used during training and/or fine-tuning, then rebuild from clean sources. Consider converting the model to <code>safetensors</code> format.</li></ul><p><i class="fa-file-pen">:file-pen:</i> Avoid running inference with this model until the finding has been investigated.</p></td><td><ul><li>Keras Model Lambda Layer Arbitrary Code Execution Detected at Model Run Time</li><li>TensorFlow SavedModel Contains Arbitrary Code Execution at Model Run Time</li></ul><p>These <a href="https://insights-db.paloaltonetworks.com/knowledge-base/runtime-threats/PAIT-KERAS-301">attacks</a> mean the model will execute code without your knowledge during use, making this a <code>Critical</code> issue to block.</p></td></tr>
<tr><td><strong>Known Framework Operators Check</strong></td><td><p>Machine learning model formats often include built-in operators to support common data science tasks during model operation. Some frameworks allow custom operator definitions, which poses risks when executing unknown third-party code.</p></td><td><ul><li>Review the violation details to understand which operators were flagged.</li><li>This rule cannot allowlist individual operators. It either blocks or allows all unknown operators. If your environment regularly uses trusted custom operators, set this rule to <strong>Allowing</strong> mode in the security group that scanned this model.</li><li>If the operators are unknown or untrusted, do not use the model and source an alternative that uses only standard framework operators.</li></ul></td><td><p>When <code>TensorFlow SavedModel Contains Unknown Operators</code> is detected, it indicates that the model creator is using non-standard tooling approaches.</p></td></tr>
<tr><td><strong>Model Architecture Backdoor Check</strong></td><td><p>A model's behavior can contain a backdoor embedded in its architecture, specifically through a parallel data flow path within the model. For most inputs, the model operates as expected, but for certain inputs containing a trigger, the backdoor activates and effectively alters the model's behavior.</p></td><td><ul><li>Investigate the model's provenance and discard it if the source is untrusted.</li><li>If you own the model, audit all custom layers and third-party dependencies used during training and/or fine-tuning, then rebuild from clean sources. Consider converting the model to <code>safetensors</code> format.</li></ul><p><i class="fa-file-pen">:file-pen:</i> Avoid running inference with this model until the finding has been investigated.</p></td><td><p>When <code>ONNX Model Contains Architectural Backdoor</code> is detected, it warns you that a model has at least one non-standard path requiring further investigation.</p></td></tr>
<tr><td><strong>Load Time Code Execution Check</strong></td><td><p>This rule checks for code that executes immediately upon model loading, before any inference occurs. Simply loading the model (for example, <code>pickle.load()</code>, <code>torch.load()</code>) is enough to trigger the exploit.</p></td><td><ul><li>Investigate the model's provenance and discard it if the source is untrusted.</li><li>If you own the model, audit all custom layers and third-party dependencies used during training and/or fine-tuning, then rebuild from clean sources. Consider converting the model to <code>safetensors</code> format.</li></ul><p><i class="fa-file-pen">:file-pen:</i> Avoid running inference with this model until the finding has been investigated.</p></td><td><ul><li>Pickle, <a href="https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-PYTCH-100">PyTorch</a>, Joblib, or Keras models with embedded arbitrary code execution</li><li>GGUF models with malicious template code</li><li>Archive files with path traversal (zip slip) attacks</li><li><code>Nemo</code>/<code>Safetensors</code> files with malicious hydra configuration targets</li></ul></td></tr>
<tr><td><strong>Suspicious Model Components Check</strong></td><td><p>Not all rules target specific threats; some, like this one, assess a model's potential for future exploitation. This check identifies components within the model that could enable malicious code execution later.</p><p>Example: Remote code execution being called by fetching external data from Protobuf files or others over the internet.</p><p>A violation here should prompt you to be cautious and to evaluate all relevant components around the model before making a decision on whether or not the model is safe for use.</p></td><td><ul><li>Review the violation details to understand which components were flagged.</li><li>This rule cannot allowlist individual components—it either blocks or allows all unknown components. If your environment regularly uses trusted custom components, set this rule to <strong>Allowing</strong> mode in the security group that scanned this model.</li><li>If the components are unknown or untrusted, do not use the model and source an alternative that uses only standard framework components.</li></ul></td><td><ul><li><a href="https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-KERAS-100">Keras Lambda layers that can execute arbitrary Python code</a></li><li>Pickle, PyTorch, or Joblib models with suspicious (but not confirmed malicious) code patterns</li><li>Remote code execution being called by fetching external data from Protobuf files or others over the internet</li></ul><p>This violation prompts caution and thorough evaluation of all relevant model components before determining whether the model is safe for use.</p></td></tr>
<tr><td><strong>Stored In Approved File Format</strong></td><td><p>This rule verifies whether the model is stored in a format that you've approved within the rule's list.</p><p>We recommend enabling these formats by default:</p><ul><li><code>Safetensors</code></li><li><code>JSON</code></li></ul><p>By default, Model Security reports that <code>pickle</code> and <code>keras_metadata</code> are not approved formats.</p></td><td><p>If your organization can support models in this format, follow these steps:</p><ol><li>Navigate to the security group responsible for scanning this model.</li><li>Edit the <strong>Stored In Approved File Format</strong> rule.</li><li>Add the detected format (shown in the violation details) to the approved formats list.</li><li><p>Re-scan the model to verify the changes.</p><p><i class="fa-file-pen">:file-pen:</i> The violation details display the format(s) applicable to this model.</p></li></ol><p>Alternatively, convert the model to an approved format — we recommend <code>safetensors</code>.</p><p><strong>Default Approved Formats:</strong></p><ul><li>(<code>Recommended</code>) <code>safetensors</code></li><li><code>safetensors_index</code></li><li><code>json</code></li><li><code>yaml</code></li></ul></td><td>—</td></tr>
</tbody>
</table>

## Hugging Face Model Rules <a href="#concept-jtm_p3p_xgc" id="concept-jtm_p3p_xgc"></a>

There are rules specifically scoped to Hugging Face models. These rules target the particular metadata you control or that is consistently provided by Hugging Face.

<table>
<thead><tr><th width="119">Hugging Face Model Rule</th><th width="216">Description</th><th width="216">Remediation</th><th width="215">Default</th></tr></thead>
<tbody>
<tr><td><strong>License Exists</strong></td><td><p>The simplest rule in the application. This rule checks to see if the model has a license associated with it.</p><p>If no license is present, then this rule will fail.</p></td><td><ul><li><p>If you are the model author, add a license field to your model card on Hugging Face.</p></li><li><p>If using a third-party model, contact the publisher to add license information.</p></li><li><p>To allow unlicensed models, disable the <strong>License Exists</strong> rule in the security group that scanned this model.</p></li></ul></td><td>NA</td></tr>
<tr><td><strong>License Is Valid For Use</strong></td><td><p>This rule gives you more control for the models that your organization will run or test. As a commercial entity, you may not want to run models with non-permissive open-source licenses like GPLv3 or others.</p><p>Adding <a href="https://huggingface.co/docs/hub/en/repositories-licenses">licenses</a> to the rule will expand the list of licenses that are allowed for use.</p><p><i class="fa-file-pen">:file-pen:</i> We use the <code>License identifier</code> field to map to the license in the model metadata.</p></td><td><p>If your organization can use the license, follow these steps:</p><ol><li>Navigate to the security group responsible for scanning this model.</li><li>Edit the <strong>License Is Valid For Use</strong> rule.</li><li>Add the license identifier (shown in the violation details) to the approved licenses list.</li><li>Re-scan the model to verify the changes.</li></ol><p>Alternatively, find an equivalent model that uses a license already on your approved list.</p><p>The scan results for this violation will show your organization's current approved licenses list.</p></td><td><p><strong>Default approved licenses</strong>:</p><ul><li>apache-2.0</li><li>mit</li><li>bsd-3.0</li></ul></td></tr>
<tr><td><strong>Model Is Blocked</strong></td><td><p>There may be cases where you need to prevent a specific model from being used. This rule enables you to block particular models as needed.</p><p>To block a model from Hugging Face, use the format <code>Organization/ModelName</code>.</p><p>For example, entering <code>opendiffusion/sentiment-check</code> will block the <code>sentiment-check</code> model from the <code>opendiffusion</code> organization.</p><p><i class="fa-file-pen">:file-pen:</i> When a model is both blocked and allowed simultaneously, the block takes precedence.</p></td><td><ul><li><p>If the model is untrusted, find a functionally equivalent model that is not on your block list.</p></li><li><p>If the model is trusted, go to the security group used to scan this model, edit the <strong>Model Is Blocked</strong> rule, and remove the model entry from the blocked models list. Re-scan to confirm.</p></li><li><p>The scan results for this violation will show your organization's current blocked models list.</p></li></ul></td><td>All models are allowed by default. You must explicitly add models to the blocklist.</td></tr>
<tr><td><strong>Organization Verified By Hugging Face</strong></td><td><p>Hugging Face is an excellent site for the latest models from all over the world, giving you access to cutting edge research.</p><p>You may want to restrict organizations from providing unverified models from Hugging Face. This prevents accidentally running models from deceptively similar sources like <code>facebook-llama</code> instead of the <code>legitimate meta-llama</code> (where <code>legitimate meta-llama</code> is the correct model).</p><p>This rule simply checks that Hugging Face has verified the organization, if that passes the models from the organization will pass this check.</p></td><td><ul><li><p>If the organization is not verified but you trust the publisher, set this rule to <strong>Allowing</strong> mode in the security group that scanned this model.</p></li><li><p>If you require only verified organizations, source a functionally equivalent model from a verified organization.</p></li><li><p>If you are the organization owner, apply for verification on Hugging Face.</p></li></ul></td><td>NA</td></tr>
<tr><td><strong>Organization Is Blocked</strong></td><td><p>If you find a particular organization that just delivers problematic models or for any other reason, you'd like to block them, this is your rule.</p><p>Enter the organization name into the rule and all models from that organization will be blocked.</p><p>For example <code>facebook-llama</code> would block ALL of the models provided by that organization.</p></td><td><ul><li><p>If the organization is untrusted, source models from a different organization.</p></li><li><p>If the organization is trusted, go to the security group used to scan this model, edit the <strong>Organization Is Blocked</strong> rule, and remove the organization from the blocked list. Re-scan to confirm.</p></li><li><p>The scan results for this violation will show your organization's current blocked organizations list.</p></li></ul></td><td>All models are allowed by default. You must explicitly add models to the blocklist.</td></tr>
</tbody>
</table>

## Governance Rules <a href="#concept-llk_yqx_k3c" id="concept-llk_yqx_k3c"></a>

These rules enforce organizational policies around model storage and provenance. They are not specific to any one model framework.

<table>
<thead><tr><th width="119">Governance Rules</th><th width="216">Description</th><th width="216">Remediation</th><th width="215">Default</th></tr></thead>
<tbody>
<tr><td><strong>Stored In Approved Location</strong></td><td><p>This rule validates that the model's storage location matches one of the approved location prefixes. Models stored in non-approved locations will be flagged. You can modify the approved locations list by adding or removing location prefixes as needed.</p></td><td><p>If the model is stored in a trusted location within your organization, follow these steps:</p><ol><li>Navigate to the security group responsible for scanning this model.</li><li>Edit the <strong>Stored In Approved Location</strong> rule.</li><li><p>Add the model's storage prefix to the approved locations list. Examples of valid prefixes include:</p><ul><li><code>s3://my-bucket</code> (AWS S3)</li><li><code>gs://my-bucket</code> (Google Cloud Storage)</li><li><code>/path/to/local/directory</code> (local file system)</li><li>Cloud storage URLs with their FQDN</li></ul></li><li>Re-scan the model to verify the changes.</li></ol><p>Alternatively, move the model to a location already approved by your organization.</p><p>The scan results for this violation will show your organization's current approved locations list.</p></td><td><strong>Approved locations:</strong> s3, gs, and root directory(/).</td></tr>
</tbody>
</table>
