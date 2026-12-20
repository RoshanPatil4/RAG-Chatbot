# Serverless RAG Chatbot

A retrieval augmented generation (RAG) chatbot built during my internship at Ernst & Young to help a banking client answer compliance and policy queries. The client previously searched documents manually, which made query resolution slow.

The chatbot brings relevant policy passages into the response workflow using Amazon Bedrock. The project reported 70–80% faster query resolution and approximately one second of response latency.

## Repository contents

| File or folder | Purpose |
| --- | --- |
| `index.html` | Browser interface for entering questions and displaying responses. |
| `LambdaInvoke.txt` | Python Lambda function source used to invoke the Bedrock Agent. |
| `Datasets/` | Policy documents used as inputs to the knowledge base. |

This repository contains the application files and dataset inputs. The managed AWS resources were created separately in the cloud.

## Architecture

- **Amazon S3** hosts the static interface and stores the policy documents in a separate data location.
- **Amazon API Gateway** receives questions from the interface and forwards them to AWS Lambda.
- **AWS Lambda** invokes the Bedrock Agent and returns the response to the interface.
- **Amazon Bedrock Agent** uses Anthropic Claude to coordinate the response and retrieve relevant passages from the knowledge base.
- **Amazon Bedrock Knowledge Bases** uses Titan Text Embeddings and Amazon OpenSearch Serverless for document retrieval.

The agent is instructed to cite source documents and acknowledge when the available material does not answer a question.

## Project scope

This is a reference implementation of the chatbot components. Running the interface requires a separately provisioned AWS environment and an API endpoint for the application. 
