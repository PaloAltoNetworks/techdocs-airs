---
description: Supported AI models and public cloud platforms for Prisma AIRS deployments.
source_url: https://docs.paloaltonetworks.com/prisma-airs/getting-started/ai-models-public-clouds-support
source_modified: Mon Sep 21 04:02:01 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/getting-started
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-getting-started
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

# AI Models on Public Clouds Support

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-getting-started.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS — AI Runtime Security (Network Intercept)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> AWS, Azure, or Google Cloud deployment
{% endcolumn %}
{% endcolumns %}

**AI Models Support**

The following matrix shows the AI model groups, the AI model name, and the model ID supported by the Prisma AIRS AI Runtime: Network intercept in the respective public cloud.

{% hint style="info" icon="file-pen" %}
We support each model name along with any Model IDs that start with the specified name. For example, support for 'gemini-1.5-pro' includes 'gemini-1.5-pro' itself and any Model IDs that begin with 'gemini-1.5-pro' followed by additional identifiers, such as 'gemini-1.5-pro-x.
{% endhint %}

<table>
<thead><tr><th width="180">AI Model Group</th><th width="193">Model Name</th><th width="393">Model ID</th></tr></thead>
<tbody>
<tr><td>Google Vertex AI</td><td>GCP - Embeddings for Text</td><td><p>text-embedding-004</p><p>textembedding-gecko</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Multilingual Embeddings for Text</td><td><p>textembedding-gecko-multilingual</p><p>text-multilingual-embedding</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.0 Pro</td><td><p>gemini-pro</p><p>gemini-1.0-pro</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.0 Ultra</td><td>gemini-1.0-ultra</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.0 Pro Vision</td><td><p>gemini-1.0-pro-vision</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.0 Ultra Vision</td><td>gemini-1.0-ultra-vision</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.5 Pro</td><td><p>gemini-1.5-pro</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini Experimental</td><td>gemini-experimental</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - PaLM 2 Text Bison</td><td>text-bison</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - PaLM 2 Text Bison 32K</td><td>text-bison-32k</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - PaLM 2 Text Unicorn</td><td>text-unicorn</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - PaLM 2 Chat Bison</td><td>chat-bison</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - PaLM 2 Chat Bison 32K</td><td>chat-bison-32k</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Codey Code Bison</td><td>code-bison</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Codey Code Bison 32K</td><td>code-bison-32k</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Codey Code Gecko</td><td>code-gecko</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Codey CodeChat Bison</td><td>codechat-bison</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Codey CodeChat Bison 32K</td><td>codechat-bison-32k</td></tr>
<tr><td>Google Vertex AI</td><td><p>GCP - Vertex Enterprise Search</p><p>Note: The model name refers to the queries made to the <a href="https://cloud.google.com/enterprise-search">Vertex AI Search</a>.</p></td><td>-</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 1.5 Flash</td><td><p>gemini-1.5-flash</p><p>gemini-1.5-flash-001</p></td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 2.0 Flash</td><td>gemini-2.0-flash-exp</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Gemini 2.0 Flash Thinking Mode</td><td>gemini-2.0-flash-thinking</td></tr>
<tr><td>Google Vertex AI</td><td>GCP - Other Models</td><td><p>Finetuned Models: projects/${PROJECT_ID}/locations/${LOCATION_ID}/endpoints/${ENDPOINT_ID}</p><p><i class="fa-file-pen">:file-pen:</i> "GCP - Other Models" refers to API requests to custom endpoints created in Vertex AI. These endpoints can be used to serve custom or fine tuned models. Requests to these endpoints will have the above API structure, as defined by GCP.</p><p>Other Models: Fallback Model Name</p></td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Titan Text G1 - Express</td><td>amazon.titan-text-express-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Titan Text G1 - Lite</td><td>amazon.titan-text-lite-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Titan Embeddings G1 - Text</td><td>amazon.titan-embed-text-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude</td><td>anthropic.claude-v2</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude 3 Sonnet</td><td>anthropic.claude-3-sonnet-20240229-v1:</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude 3 Haiku</td><td>anthropic.claude-3-haiku-20240307-v1:</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude Instant</td><td>anthropic.claude-instant-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Jurassic-2 Mid</td><td>ai21.j2-mid-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Jurassic-2 Ultra</td><td>ai21.j2-ultra-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Cohere Command</td><td>cohere.command-text-v14</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Cohere Command Light</td><td>cohere.command-light-text-v14</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Cohere Embed English</td><td>cohere.embed-english-v3</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Cohere Embed Multilingual</td><td>cohere.embed-multilingual-v3</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Llama 2 Chat 13B</td><td>meta.llama2-13b-chat-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Llama 2 Chat 70B</td><td>meta.llama2-70b-chat-v1</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Mistral 7B Instruct</td><td>mistral.mistral-7b-instruct-v0:</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Mixtral 8X7B Instruct</td><td>mistral.mixtral-8x7b-instruct-v0:</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Mistral Large</td><td>mistral.mistral-large-2402-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p></td><td>AWS - Mistral Small</td><td>mistral.mistral-small-2402-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p></td><td>AWS - Mistral Large</td><td>mistral.mistral-large-2407-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p></td><td>AWS - Titan Text Premier</td><td>amazon.titan-text-premier-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude 3 Opus</td><td>anthropic.claude-3-opus-20240229-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Claude 3.5 Sonnet</td><td>anthropic.claude-3-5-sonnet-20240620-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Llama 3 8B Instruct</td><td>meta.llama3-8b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Llama 3 70B Instruct</td><td>meta.llama3-70b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Llama 3.1 8B Instruct</td><td>meta.llama3-1-8b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Llama 3.1 70B Instruct</td><td>meta.llama3-1-70b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - Llama 3.1 405B Instruct</td><td>meta.llama3-1-405b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p></td><td>AWS - Cohere Command R</td><td>cohere.command-r-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Other Models</td><td><p>For example, arn:aws:bedrock:us-east-1:654654158677:provisioned-model/p1vgneruau99</p><p><i class="fa-file-pen">:file-pen:</i> "AWS - Other Models" refers to any model on AWS Bedrock that uses provisioned throughput, including custom and fine-tuned models</p></td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p><p>Invoke Model API</p></td><td>AWS - Claude 3.5 Haiku</td><td>us.anthropic.claude-3-5-haiku-20241022-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p><p>Invoke Model API</p></td><td>AWS - Llama 3.2 1B Instruct</td><td>us.meta.llama3-2-1b-instruct-v1:0, eu.meta.llama3-2-1b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p><p>Invoke Model API</p></td><td>AWS - Llama 3.2 3B Instruct</td><td>us.meta.llama3-2-3b-instruct-v1:0, eu.meta.llama3-2-3b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p><p>Invoke Model API</p></td><td>AWS - Llama 3.2 11B Instruct</td><td>us.meta.llama3-2-11b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Converse API</p><p>Invoke Model API</p></td><td>AWS - Llama 3.2 90B Instruct</td><td>us.meta.llama3-2-90b-instruct-v1:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p></td><td>AWS - Claude 3.5 Sonnet</td><td>anthropic.claude-3-5-sonnet-20241022-v2:0</td></tr>
<tr><td><p>Amazon Bedrock</p><p>Invoke Model API</p><p>Converse API</p></td><td>AWS - DeepSeek</td><td>deepseek.r1-v1:0</td></tr>
<tr><td>Azure OpenAI</td><td>Azure OpenAI - Language Models</td><td><p>gpt-3.5-turbo</p><p>gpt-4</p><p>gpt-4-turbo</p><p>gpt-4o</p><p>gpt-4o-mini</p></td></tr>
<tr><td>Azure OpenAI</td><td>Azure OpenAI - Embedding Models</td><td><p>text-embedding-3-large</p><p>text-embedding-3-small</p><p>text-embedding-ada-002</p></td></tr>
<tr><td>Azure OpenAI</td><td>Azure OpenAI - Language Models</td><td>o1-mini</td></tr>
<tr><td>Azure OpenAI</td><td>Azure OpenAI - Language Models</td><td>o1</td></tr>
<tr><td>Azure OpenAI</td><td>Azure OpenAI - Other Models</td><td>-</td></tr>
<tr><td>Azure OpenAI</td><td><p>Azure OpenAI - Other Models</p><p>Note: This name refers to the above list of model IDs, as well as fine tuned versions of GPT-3.5 and GPT-4.</p></td><td>&lt;model name&gt;.ft-&lt;random string&gt;-&lt;user defined suffix&gt;</td></tr>
<tr><td>OpenAI</td><td>OpenAI - GPT 3.5 Turbo</td><td><p>gpt-3.5-turbo</p></td></tr>
<tr><td>OpenAI</td><td>OpenAI - GPT 4 Turbo and GPT 4</td><td><p>gpt-4</p><p>gpt-4-turbo</p></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td>OpenAI</td><td>OpenAI - Text Embedding V3 large</td><td>text-embedding-3-large</td></tr>
<tr><td>OpenAI</td><td>OpenAI - Text Embedding V3 small</td><td>text-embedding-3-small</td></tr>
<tr><td>OpenAI</td><td>OpenAI - Text Embedding Ada 002</td><td>text-embedding-ada-002</td></tr>
<tr><td>OpenAI</td><td>OpenAI - Other Models</td><td><p>ft:&lt;model name&gt;:&lt;org_name&gt;:&lt;user defined project name&gt;:&lt;random string&gt;</p><p><i class="fa-file-pen">:file-pen:</i> "OpenAI - Other Models" refer to fine-tuned versions of GPT-3.5 and GPT-4</p></td></tr>
<tr><td>OpenAI</td><td>OpenAI - GPT 4o</td><td>gpt-4o</td></tr>
<tr><td>OpenAI</td><td>OpenAI - GPT 4o mini</td><td>gpt-4o-mini</td></tr>
</tbody>
</table>
