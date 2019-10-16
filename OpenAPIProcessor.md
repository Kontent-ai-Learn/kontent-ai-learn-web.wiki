# Kentico Kontent Docs - OpenAPI Processor

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

OpenAPI Processor is a microservice responsible for creating HTML documents that represent API reference pages on the [documentation portal](https://docs.kontent.ai/), and passing them forward using [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/). It is an Azure function written in Typescript.

<div style="text-align:center"><img src="./images/openapi-processor.png"/></div>

## Specification

### Trigger

The service has a single [EventGrid](https://azure.microsoft.com/en-us/services/event-grid/) trigger, which responds to creation of a blob in the Azure Blob Storage.

### How it works

OpenAPI Processor receives an event which includes information about the blob stored by [Reference Preprocessor](https://github.com/KenticoDocs/kontent-docs-web/wiki/ReferencePreprocessor). The blob contains data related to a single API Reference specification. It is retrieved from an URL that is a part of the EventGrid event. The OpenAPI Processor then processes the data accordingly:

1. Using the [kontent-docs-shared-code](https://www.npmjs.com/package/kontent-docs-shared-code) package, it creates a YAML file that describes a single API Reference page on the documentation portal. The file satisfies the [OpenAPI Specification 3.0.2](https://github.com/OAI/OpenAPI-Specification).

2. Then, the [kentico-kontent-docs-redoc](https://www.npmjs.com/package/kentico-kontent-docs-redoc) package is used to generate the API Reference HTML page from the YAML file.

3. Finally, a blob with the generated HTML is stored to an Azure Blob Storage.

#### Configuration for integration tests

If the blob sent by Reference Preprocessor is stored in a folder with `-tests` suffix, this service runs with an alternative set of environment variables that are used for integration tests. Consecutively, the OpenAPI Processor then also saves the generated HTML into a container with `-tests` suffix.
