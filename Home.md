# Kentico Kontent Documentation Wiki

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

[Kentico Kontent Documentation portal](https://docs.kontent.ai/) is a website that describes [Kentico Kontent](https://app.kontent.ai/) and provides tutorials for its users. The portal uses Kentico Kontent as a source of its [data](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels).

The portal website is server-side rendered and built using NodeJS and its [Express framework](https://expressjs.com/). The content of the website is stored in Kentico Kontent itself. Additionally, the website is also supported by a backend that provides:

* Search functionality across the website.
* Ability to fetch code samples from GitHub repository to Kentico Kontent.
* Bulk publish and schedule to publish functionality for Kentico Kontent.
* API Reference generation.

The backend utilizes microservice architecture and its services are built using Microsoft [Azure Functions](https://azure.microsoft.com/en-us/services/functions/).

<div style="text-align:center"><img src="./images/overview.png" /></div>

## Backend Architecture

The portal responds instantly to any change of published content in Kentico Kontent. For this reason, it has a [**Dispatcher**](https://github.com/KenticoDocs/kontent-docs-web/wiki/Dispatcher) function that receives webhooks from Kentico Kontent. It processes the webhook and then publishes an event to Azure [Event Grid](https://azure.microsoft.com/en-us/services/event-grid/) topic. The topic is consumed by Tutorial Search, Reference Preprocessor, and Publisher.

[**Notifier**](https://github.com/KenticoDocs/kontent-docs-web/wiki/Notifier) service provides a way to notify about a successful or a failed run of its caller service by sending a message to [Microsoft Teams](https://products.office.com/en-us/microsoft-teams/group-chat-software).

<div style="text-align:center"><img src="./images/architecture.png" /></div>

### Search Functionality

The portal uses [Algolia](https://github.com/KenticoDocs/kontent-docs-web/wiki/Algolia)'s search as a service solution for its search functionality. When a user searches for a term on the portal, the website communicates directly with Algolia.

The [**Tutorial Search**](https://github.com/KenticoDocs/kontent-docs-web/wiki/TutorialSearch) service is thus responsible for indexing the content of the website's tutorials. After receiving an event from Dispatcher, it fetches the relevant data from Kentico Kontent, splits it into smaller records and saves it to an [Azure Blob storage](https://azure.microsoft.com/en-us/services/storage/blobs/).

[**API Reference Search**](https://github.com/KenticoDocs/kontent-docs-web/wiki/APIReferenceSearch) search works similarly with the content of the API Reference pages. However, it does not fetch the data directly from Kentico Kontent, but it receives it in a preprocessed format from [Reference Preprocessor](https://github.com/KenticoDocs/kontent-docs-web/wiki/ReferencePreprocessor).

[**Index Sync**](https://github.com/KenticoDocs/kontent-docs-web/wiki/IndexSync) then responds to a new blob file created in the blob storage - It reads the saved data records and updates the index on Algolia accordingly.

<div style="text-align:center"><img src="./images/architecture-search.png" /></div>

### GitHub Integration

Because the portal contains numerous code samples, it is also integrated with GitHub, where all of the code samples are [stored](https://github.com/KenticoDocs/kontent-docs-samples). The code samples are being automatically stored in Kentico Kontent as well thanks to Github Reader and Samples Manager services:

[**Github Reader**](https://github.com/KenticoDocs/kontent-docs-web/wiki/GitHubReader) reacts to each commit made to the [code samples repository](https://github.com/KenticoDocs/kontent-docs-samples). It fetches files affected by the commit from GitHub, and extracts marked code samples. Then, it stores the content of the files to its own local storage and the code samples to an Azure Blob Storage.

[**Samples Manager**](https://github.com/KenticoDocs/kontent-docs-web/wiki/SamplesManager) responds to a new blob file created in the blob storage. It reads the stored code samples and updates the corresponding content items in Kentico Kontent.

<div style="text-align:center"><img src="./images/architecture-github.png" /></div>

### Bulk Publishing / Scheduling to Publish

Finally, the [**Publisher**](https://github.com/KenticoDocs/kontent-docs-web/wiki/Publisher) service simplifies the process of publishing (or scheduling to publish) a non-trivial content item. By reacting to webhooks from Kentico Kontent, it publishes any content item in Kentico Kontent that is in _Cascade Publish_ workflow step, along with all of its linked items and modular content. When an item is in the _Scheduled_ workflow step, the Publisher will set the same step of all of its linked items and modular content as well.

### API Reference

[**Reference Preprocessor**](https://github.com/KenticoDocs/kontent-docs-web/wiki/ReferencePreprocessor) listens to events sent by the Dispatcher. After receiving an event, it fetches the data relevant to the [API Reference model](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels#api-reference-section) from Kentico Kontent. Then it transforms the data to a predefined format and saves it to an Azure Blob storage. Afterwards, 3 different services react to the new saved blob:

* [**API Reference Search**](https://github.com/KenticoDocs/kontent-docs-web/wiki/APIReferenceSearch) splits the preprocessed API Reference data into records and then saves the records to an Azure Blob storage.
* [**OpenAPI Github Writer**](https://github.com/KenticoDocs/kontent-docs-web/wiki/OpenAPIGithubWriter) transforms the preprocessed data into an [OpenAPI specification version 3]((https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md#openapi-specification)) compliant format. Then, it saves the API specification to a [GitHub repository](https://github.com/KenticoDocs/kontent-docs-samples) as YAML files.
* [**OpenAPI Processor**](https://github.com/KenticoDocs/kontent-docs-web/wiki/OpenAPIProcessor) creates HTML files that represent the API Reference pages. In order to do that, it utilizes our [forked Redoc package](https://www.npmjs.com/package/kentico-kontent-docs-redoc). The HTML files are then saved to an Azure Blob storage. Finally, the [**Blob Provider**](https://github.com/KenticoDocs/kontent-docs-web/wiki/BlobProvider) provides web server with an up-to-date HTMLs.

<div style="text-align:center"><img src="./images/architecture-api-reference.png" /></div>

## Environments

Kentico Kontent Documentation operates on 5 different environments:

### 1. Live Master

Master branches of all services + live (published) data from Kentico Kontent project. [Live website](https://docs.kontent.ai/) runs in this environment as well.

### 2. Live Dev

Develop branches of all services + live (published) data from Kentico Kontent project.
This environment is used for reviewing new features on the web with live data.

### 3. Preview Master

Master branch of website + [not yet published](https://docs.kontent.ai/reference/delivery-api#section/Production-vs.-Preview) data from Kentico Kontent project.
This environment is used by content writers for previewing changes within content before publishing.

### 4. Preview Dev

Develop branch of website + [not yet published](https://docs.kontent.ai/reference/delivery-api#section/Production-vs.-Preview) data from Kentico Kontent project.
This environment is used by content writers for reviewing new features  new features on the web with testing (not published) data.

### 5. Live Dev Tests

Develop branch of website deployed to a seperate web app + Kentico Kontent test project and develop branches of all services (shared with Live Dev environment).
This environment is used for [integration tests](https://github.com/KenticoDocs/kontent-docs-web/wiki/IntegrationTests).

<div style="text-align:center"><img src="./images/environments.png" /></div>
