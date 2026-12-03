<h1 align="center">Building AI Digital Assistant</h1>

<p align="center">
  <strong>Exploring conversational AI and Retrieval-Augmented Generation (RAG) with Amazon Bedrock and Amazon Lex.</strong>
</p>

<p align="center">
  <a href="https://aws.amazon.com/"><img src="https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonaws&logoColor=white" alt="Amazon Web Services"></a>
  <img src="https://img.shields.io/badge/Amazon_Bedrock-Generative_AI-5A3E85" alt="Amazon Bedrock">
  <img src="https://img.shields.io/badge/Amazon_Lex-Conversational_AI-146EB4" alt="Amazon Lex">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue" alt="GNU General Public License version 3.0">
</p>

<p align="center">
  <img src="images/self-service-digital-assistant.gif" alt="Conceptual architecture showing a user interface, Amazon Lex, a Bedrock knowledge base, S3, and CloudFront" width="900">
</p>


A hands-on AWS project exploring how to build a self-service digital assistant that combines conversational interfaces, foundation models, and document-grounded question answering.

The project documents the configuration of AWS AI services, knowledge-base integration concepts, and the architecture of an intelligent assistant.
> **Project scope:** This repository contains AWS console screenshots and a high-level architecture illustration. It does not contain application source code, infrastructure-as-code, or a runnable deployment.

## Overview

This project documents a practical exploration of an AWS-based self-service assistant for FAQ-style questions. The intended design combines **Amazon Lex** for conversational interaction with an **Amazon Bedrock Knowledge Base** for answers grounded in documents stored in **Amazon S3**. The project diagram also describes **CloudFront** delivery for a static web interface.

The material is useful to developers learning how conversational AI, retrieval from a document knowledge base, and AWS hosting services can fit together. Screenshots illustrate selected console configuration steps; they should not be read as evidence that the full web application is deployed or integrated end to end.

## What the repository demonstrates

| Area | Evidence in this repository | Status |
|---|---|---|
| Lex bot setup | Screenshots of bot creation, locale setup, intents, and a QnA intent | Console walkthrough; some views are draft or not built |
| Bedrock knowledge base | Screenshots of an S3 data source, an embeddings-model selection, and a knowledge-base status page | Console configuration is illustrated |
| Model selection | Titan Embeddings G1 – Text and Anthropic Claude 3 Haiku appear in the console screenshots | Selected in the illustrated configuration |
| Example question and answer | Screenshots show a question about a passage and a response in a test/chat view | Example interaction only |
| Static web delivery | The architecture illustration and existing README describe S3 and CloudFront | Described architecture; no frontend implementation is included |

## Architecture

The diagram separates services/configurations visible in console screenshots from the frontend and delivery path shown only in the architecture illustration. Dashed arrows represent conceptual relationships; this repository cannot verify runtime connectivity.

```mermaid
flowchart LR
    subgraph Screenshots["AWS services or configuration visible in screenshots"]
        Docs[Amazon S3 document source]
        KB[Amazon Bedrock Knowledge Base]
        Titan[Amazon Titan Embeddings G1 - Text]
        Vector[Quick-create vector store option]
        Lex[Amazon Lex QnA intent]
        Claude[Anthropic Claude 3 Haiku]

        Docs -. "S3 data source configured" .-> KB
        KB -. "Embedding model selected" .-> Titan
        KB -. "Quick-create option selected" .-> Vector
        Lex -. "Knowledge base selected" .-> KB
        Lex -. "Answer model selected" .-> Claude
    end

    subgraph Intended["Components shown only in the intended architecture"]
        User[End user]
        Browser[Browser and chat interface]
        CloudFront[Amazon CloudFront]
        WebBucket[Amazon S3 website assets]

        User -. "Uses" .-> Browser
        Browser -. "Static content delivery" .-> CloudFront
        CloudFront -. "Origin content" .-> WebBucket
    end

    Browser -. "Chat request; transport not included" .-> Lex
    Lex -. "Intended response path; not verified" .-> Browser

    classDef screenshot fill:#e9f5ec,stroke:#2e7d32,color:#1b1b1b
    classDef intended fill:#eff4fb,stroke:#355c8a,color:#1b1b1b
    class Docs,KB,Titan,Vector,Lex,Claude screenshot
    class User,Browser,CloudFront,WebBucket intended
```

**Legend:** Green nodes are AWS services or configurations illustrated by screenshots; blue nodes are components represented only in the intended architecture; dashed arrows are conceptual relationships, not verified runtime integrations.

### Component responsibilities

| Component | Role in the documented design |
|---|---|
| Amazon Lex | Conversational bot, intent handling, and the illustrated Bedrock QnA intent |
| Amazon Bedrock Knowledge Bases | Document retrieval using an S3 data source |
| Anthropic Claude 3 Haiku on Amazon Bedrock | Model selected in the Lex QnA configuration screenshot |
| Amazon Titan Embeddings G1 – Text | Embeddings model selected in the knowledge-base setup screenshots |
| Amazon S3 | Document source for the knowledge base; also shown as the static-site origin in the architecture illustration |
| Amazon CloudFront | Delivery layer shown in the architecture illustration for the static interface |

## Technology stack

| Category | Technology | Evidence and scope |
|---|---|---|
| Conversational AI | Amazon Lex | Bot and QnA intent setup appears in the screenshots |
| Generative AI | Anthropic Claude 3 Haiku via Amazon Bedrock | Selected as the answer model in the Lex QnA configuration screenshot |
| Embeddings | Amazon Titan Embeddings G1 – Text | Selected in the Bedrock knowledge-base setup screenshot |
| Retrieval | Amazon Bedrock Knowledge Bases | Screenshots show knowledge-base creation and an S3 data source |
| Object storage | Amazon S3 | Used as the illustrated knowledge-base source; also shown for website assets in the architecture |
| Content delivery | Amazon CloudFront | Included in the documented architecture; no distribution configuration is included |
| Access management | AWS IAM | A Lex service-role setup is shown in the console screenshots |



## Understanding the RAG Architecture

The materials suggest a retrieval-augmented generation (RAG) design. The table distinguishes the conceptual stages from the evidence available in the screenshots.

| Stage | Conceptual role | What the repository demonstrates |
|---|---|---|
| Document ingestion | Provide source documents to the knowledge base from object storage | S3 bucket contents and a Bedrock S3 data-source configuration are shown; a completed ingestion run is not verified |
| Embedding generation | Convert document chunks into vectors for semantic matching | Titan Embeddings G1 – Text v1.2 is selected in the console; an indexing run is not shown |
| Vector storage | Persist embeddings so they can be searched | The quick-create vector-store option is selected; the screenshot describes an Amazon OpenSearch Serverless store, but provisioning is not independently confirmed |
| Semantic retrieval | Retrieve document passages relevant to a user's question | This is the intended knowledge-base behavior; no retrieval trace or application code is included |
| Context-grounded answer generation | Use retrieved context to produce a natural-language answer | Claude 3 Haiku is selected in the Lex QnA configuration, and example responses are pictured; the complete runtime path is not verified |

## Implementation walkthrough

The screenshots below are console walkthrough material. AWS console screens can change over time, and the images may show draft, example, or historical states rather than the current state of any AWS account.

### 1. Prepare S3 storage

The first screenshot shows the S3 bucket creation form. The second shows example PDF objects in a bucket, illustrating the type of documents that could serve as knowledge-base content.

![Amazon S3 console form for creating a bucket](images/create-bucket.png)

*Creating an S3 bucket for project content. Use a globally unique bucket name in your own account.*

![Amazon S3 bucket listing with example PDF source documents](images/create-bucket-files.png)

*Example PDF objects visible in an S3 bucket; the screenshot does not establish that these documents are currently synchronized to a knowledge base.*

### 2. Configure an Amazon Bedrock Knowledge Base

The screenshots trace the console flow from the knowledge-base entry point through knowledge-base details, an S3 data source, embeddings and vector-store choices, and a status view.

![Amazon Bedrock Knowledge Bases page with the create action](images/create-knowledge-based.png)

*Knowledge Bases console landing page and the entry point for creating a knowledge base.*

![Knowledge-base details and IAM role configuration](images/create-knowledge-based1.png)

*Knowledge-base details form, including the runtime-role choice.*

![Amazon S3 selected as the knowledge-base data source](images/create-knowledge-based2.png)

*Data-source configuration pointing the knowledge base to an S3 location. Sensitive identifiers in the screenshot are obscured.*

![Titan Embeddings G1 Text selected with the quick-create vector-store option](images/create-knowledge-based3.png)

*The console shows Titan Embeddings G1 – Text v1.2 selected and the quick-create vector-store option.*

![Bedrock knowledge-base status page with an available data source](images/create-knowledge-based4.png)

*Knowledge-base overview showing a Ready status and an Available data source at the time of capture.*

### 3. Configure an Amazon Lex bot and QnA intent

The key screenshots show the bot setup and the QnA configuration selecting a Bedrock knowledge base and Claude 3 Haiku. Several console views are draft or not built; supporting setup screenshots are grouped below.

![Amazon Lex bot creation form for a blank bot](images/lex3.png)

*Bot creation form showing a blank-bot setup.*

![Amazon Lex QnA configuration selecting Claude 3 Haiku and a Bedrock knowledge base](images/lex11.png)

*QnA configuration showing Anthropic Claude 3 Haiku and a Bedrock knowledge base selection. Identifiers are obscured.*

![Amazon Lex build action and closing-response settings](images/lex12.png)

*Intent editor controls for building and testing; this screenshot alone does not confirm a completed build or deployment.*

<details>
<summary>Additional Lex setup and intent screenshots</summary>

![Amazon Lex bot list with the create-bot action and no bots listed](images/lex.png)

*Bot list before a bot is present in the console view.*

![Amazon Lex role, privacy, and session-timeout settings](images/lex2.png)

*Bot setup options, including the service role and session timeout.*

![Amazon Lex English US locale configuration](images/lex-add-english.png)

*English (US) locale setup screen.*

![Amazon Lex French locale configuration](images/lex4.png)

*French (FR) locale setup screen; this does not verify a bilingual deployment.*

![Amazon Lex draft intent configuration](images/lex5.png)

*Draft intent editor showing a language that has not been built.*

![Amazon Lex sample utterance entry form](images/lex6.png)

*Intent editor section for adding sample utterances.*

![Amazon Lex intent list containing fallback and custom intents](images/lex7.png)

*Intent list in the bot console.*

![Amazon Lex intent list before adding the QnA intent](images/lex8.png)

*Intent list and the add-intent action.*

![Amazon Lex built-in QnA intent selection dialog](images/lex9.png)

*Built-in `AMAZON.QnAIntent` selection dialog.*

![Amazon Lex QnABotIntent details](images/lex10.png)

*QnA intent details in the draft bot.*

</details>

### 4. Review example assistant interactions

The existing examples show a question about information in a passage and a response that refers to that passage. They illustrate the intended grounded-answer experience; they are not a live demo of an application hosted by this repository.

![Example question asking about new African geographies and a passage-based answer](images/prompt01.png)

*Example question and response displayed as a chat exchange.*

![Amazon Bedrock test chat showing a response to a question about source material](images/prompt02.png)

*Test-chat view with a similar question and response. The screenshot is a console/test view, not a deployed web client.*

## How the intended workflow fits together

In the intended design, a browser interface delivered through CloudFront and S3 sends a question to Lex. The QnA intent is configured with a Bedrock Knowledge Base and Claude 3 Haiku; the knowledge base is intended to retrieve relevant passages from S3-backed content. See the [RAG architecture](#understanding-the-rag-architecture) section for the retrieval and embedding stages.

The browser-to-Lex connection, CloudFront distribution, and complete request/response path are architectural intent only; this repository does not include the frontend or deployment configuration needed to verify them.

## Getting started

This repository is a documentation and screenshot collection, not a runnable application. There are no package manifests, source files, deployment templates, environment-variable files, or local run commands.

### Prerequisites for following the AWS console walkthrough

- An AWS account. See the [AWS environment setup guide](https://aws.amazon.com/getting-started/guides/setup-environment/).
- Permissions to create and configure the AWS resources used in the walkthrough. Prefer narrowly scoped IAM permissions for your environment.
- Access to Amazon Bedrock and the required models in a supported AWS Region. The screenshots identify **Amazon Titan Embeddings G1 – Text** and **Anthropic Claude 3 Haiku**; availability and access requirements can vary by Region and account.
- An S3 bucket and source documents if you want to follow the illustrated knowledge-base setup. The bucket name in the screenshots is only an example and must not be reused as a required name.

### Clone the repository

```bash
git clone https://github.com/fermat01/Building-ai-digital-assistant.git
cd Building-ai-digital-assistant
```

After cloning, review the screenshots and follow the relevant AWS console steps for your account. AWS resource creation may incur charges; review current AWS pricing and clean up resources you no longer need.

## Configuration and usage

There is no `.env.example`, application configuration, credential file, or deployed URL in the repository. Do not add AWS credentials or other secrets to this project. Configure AWS access through your normal AWS identity and credential-management practices when working in your own account.

Because no runnable interface or deployment instructions are included, there is no verified local command or public URL for chatting with the assistant. The included conversation images are examples from a test/chat view.

## Project structure

```text
.
├── README.md
├── LICENSE
└── images/
    ├── create-bucket.png
    ├── create-bucket-files.png
    ├── create-knowledge-based.png
    ├── create-knowledge-based1.png
    ├── create-knowledge-based2.png
    ├── create-knowledge-based3.png
    ├── create-knowledge-based4.png
    ├── lex-add-english.png
    ├── lex.png
    ├── lex2.png
    ├── lex3.png
    ├── lex4.png
    ├── lex5.png
    ├── lex6.png
    ├── lex7.png
    ├── lex8.png
    ├── lex9.png
    ├── lex10.png
    ├── lex11.png
    ├── lex12.png
    ├── prompt01.png
    ├── prompt02.png
    └── self-service-digital-assistant.gif
```

`images/` contains the AWS console walkthrough screenshots, example interactions, and the architecture animation. There is no application source tree in this repository.

## Project Status

This repository documents a hands-on exploration of AWS AI services, including Amazon S3, Amazon Bedrock Knowledge Bases, and Amazon Lex.

The project focuses on service configuration, architectural concepts, and example interactions. It does not currently include a complete application implementation, automated deployment, or verified end-to-end integration.

Some configuration steps are documented through screenshots, including draft or not-built states.

## Learning outcomes

The project material illustrates several AI engineering and cloud concepts:

- Separating intent handling and conversational flow (Amazon Lex) from generative response generation (Claude 3 Haiku).
- Grounding answers in documents through a knowledge base and S3 data source.
- Using an embeddings model to prepare source content for semantic retrieval.
- Configuring IAM roles for AWS service access.
- Designing a static-content delivery path with S3 and CloudFront.
- Distinguishing a conceptual architecture and console walkthrough from a reproducible, deployed application.



## Future Improvements & Exploration

The following enhancements could extend this project into a more complete AI-powered digital assistant:

- **Frontend Development:** Build a web interface using React to interact with the assistant.
- **Backend Integration:** Explore the AWS SDK and API Gateway to connect the frontend with AWS AI services.
- **Monitoring & Observability:** Investigate Amazon CloudWatch for monitoring application activity, performance, and errors.
- **Infrastructure as Code:** Explore AWS CDK or Terraform to automate and reproduce infrastructure deployment.
- **End-to-End Integration:** Connect Amazon Lex, Amazon Bedrock Knowledge Bases, and the frontend into a fully functional application.

## License

This repository is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for the full license text.

