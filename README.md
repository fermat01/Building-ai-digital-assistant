# Building-ai-digital-assistant

Building self-service digital assistant using **Amazon Bedrock**, **Amazon Lex**, **CloudFront**, and **Amazon S3 bucket**.

![GitHub](https://img.shields.io/github/license/fermat01/Building-ai-digital-assistant?style=flat)
![GitHub top language](https://img.shields.io/github/languages/top/fermat01/Building-ai-digital-assistant?style=flat)
![GitHub language count](https://img.shields.io/github/languages/count/fermat01/Building-ai-digital-assistant?style=flat)
![GitHub last commit](https://img.shields.io/github/last-commit/fermat01/Building-ai-digital-assistant?style=flat)
![ViewCount](https://views.whatilearened.today/views/github/fermat01/Building-ai-digital-assistant.svg?cache=remove)

---

## 1. Introduction

This project provides a step-by-step guide to building a modern AI-powered self-service digital assistant on AWS.  
It integrates **Amazon Bedrock** for AI foundation models, **Amazon Lex** for conversational AI, **Amazon S3** for hosting static frontend assets, and **Amazon CloudFront** for secure, low-latency global delivery.

The assistant can be used for customer self-service portals, FAQ bots, or internal enterprise assistants.




---

## 2. Requirements

Before starting this guide, you will need:

- An **AWS account** ([Set up your environment](https://aws.amazon.com/getting-started/guides/setup-environment/))
- An **IAM user** with permissions to create and manage AWS resources.
- Model access enabled for:
  - **Amazon Titan Embeddings G1 – Text** on Amazon Bedrock
  - **Anthropic Claude 3 Haiku** on Amazon Bedrock

---

## 3. Architecture

The high-level architecture:

- **Amazon Bedrock** – AI engine to process and generate intelligent responses.
- **Amazon Lex** – Conversational interface that understands user intent.

- **Amazon S3** – Hosting static web-based interface.
- **Amazon CloudFront** – Distributing the frontend globally with low latency.

<br>

 <img src="images/self-service-digital-assistant.gif" width=""/>

---

## 4. Setup Steps

### 4.1 AWS Resource Setup
- Create an **S3 bucket** for hosting frontend assets.
- Configure bucket policy & static site hosting.
- Create a **CloudFront distribution** linked to the S3 bucket.
- Set up **IAM roles** with least privilege.

### 4.2 Enable Required Bedrock Models
- In the Bedrock console, request access to:
  - Amazon Titan Embeddings G1 – Text
  - Anthropic Claude 3 Haiku

### 4.3 Create & Configure Lex Bot
- Create a Lex bot in AWS Console.
- Define **intents, utterances, and slots**.

<br>

 <img src="images/lex.png" width=""/>

### 4.4 Frontend Development
- Create the web interface with React.js.
- Use AWS SDK or API Gateway calls to connect Lex & Bedrock.

### 4.5 Integration & Testing
- Test conversation flows end-to-end.
- Configure logging and error handling via CloudWatch.



---

## 5. Usage

Once deployed, the assistant can be accessed via the CloudFront-distributed URL.  
End-users can interact in natural language, and the system will respond with AI-generated, context-aware answers.




To be continued ...


---

## 7. License

Distributed under the **MIT License**.  
See [LICENSE](LICENSE) for more information.



