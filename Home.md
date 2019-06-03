# Kentico Cloud Documentation Wiki

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

[Kentico Cloud Documentation portal](https://docs.kenticocloud.com/) is a website that describes [Kentico Cloud](https://app.kenticocloud.com/) and provides tutorials for its users.
The portal website is server-side rendered and built using NodeJS and its [Express framework](https://expressjs.com/). The content of the website is stored in Kentico Cloud itself. Additionally, the website is also supported by a backend that provides: 
* Search functionality across the website.
* Ability to fetch code samples from GitHub repository to Kentico Cloud.
* Bulk publish functionality for Kentico Cloud.
* API Reference generation.

The backend utilizes microservice architecture and its services are built using Microsoft [Azure Functions](https://azure.microsoft.com/en-us/services/functions/).

<div style="text-align:center"><img src="https://i.ibb.co/hF41jt6/OHP-infrastructure-Overview.png" /></div>

### Backend Architecture

The portal responds instantly to any change of published content in Kentico Cloud. For this reason, it has a [**Dispatcher**](https://github.com/Kentico/kentico-cloud-docs-dispatcher) function
that receives webhooks from Kentico Cloud. It processes the webhook and then publishes an event to Azure [Event Grid](https://azure.microsoft.com/en-us/services/event-grid/) topic. The topic is consumed by either [Search Service](https://github.com/Kentico/kentico-cloud-docs-search) or an [API Reference Service](https://github.com/Kentico/kentico-cloud-docs-api-reference).

The portal uses [Algolia](https://www.algolia.com/)'s search as a service solution for its search functionality. The **Search Service** is thus responsible for indexing the content of the website's tutorials. After receiving an event from Dispatcher, it fetches the relevant content from Kentico Cloud and updates the index accordingly. When a user then searches for a term on the portal, the website communicates directly with Algolia.

Because the portal contains numerous code samples, it is also integrated with GitHub, where all of the code samples are [stored](https://github.com/Kentico/kentico-cloud-docs-samples). The code samples are being automatically stored in Kentico Cloud as well thanks to [GithubSync](https://github.com/Kentico/kentico-cloud-docs-github-sync) and [CodeSamples Manager](https://github.com/Kentico/kentico-cloud-docs-samples-manager). 

**GithubSync** reacts to each commit made to the [code samples repository](https://github.com/Kentico/kentico-cloud-docs-samples). It fetches files affected by the commit from GitHub, and extracts marked code samples. Then, it stores them both to its own local storage and to an [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/). **Code Samples Manager** responds to a new blob file created in the blob storage. It reads the stored code samples and updates the corresponding content items in Kentico Cloud. 

Finally, the **Publisher** function simplifies the process of publishing a non-trivial content item. Being triggered every few minutes, it publishes any content item in Kentico Cloud that is in Cascade Publish workflow step, along with all of its linked items and modular content.

<div style="text-align:center"><img src="https://i.ibb.co/555M7vW/OHP-infrastructure-Architecture.png" /></div>

## Environments

Kentico Cloud Documentation operates on 4 different environments:

### 1. Live Master

Master branches of all services + live (published) data prom Kentico Cloud project. 
[Live website](https://docs.kenticocloud.com/) runs in this environment as well. 

### 2. Live Dev

Develop branches of all services + live (published) data from Kentico Cloud project.
This environment is used for [integration tests](https://github.com/Kentico/kentico-cloud-docs-integration-tests) and reviewing new features on the web with live data.

### 3. Preview Master

Master branch of website + [not yet published](https://developer.kenticocloud.com/v1/reference#section-production-vs-preview) data from Kentico Cloud project.
This environment is used by content writers for previewing changes within content before publishing.

### 4. Preview Dev

Develop branch of website + [not yet published](https://developer.kenticocloud.com/v1/reference#section-production-vs-preview) data from Kentico Cloud project.
This environment is used by content writers for reviewing new features  new features on the web with testing (not published) data.

<div style="text-align:center"><img src="https://i.ibb.co/YZF0dB3/OHP-infrastructure-Environments.png" /></div>
