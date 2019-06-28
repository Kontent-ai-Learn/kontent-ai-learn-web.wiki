# Kentico Cloud Docs - Tutorial Search

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

Along with the [Indexing Service](https://github.com/KenticoDocs/cloud-docs-web/wiki/IndexSync), Tutorial Search is a microservice responsible for indexing content of the [Kentico Cloud documentation portal](https://docs.kenticocloud.com/) on the [Algolia](https://www.algolia.com/) search engine. It responds to events sent by [Dispatcher](https://github.com/KenticoDocs/cloud-docs-web/wiki/Dispatcher), then it fetches content from Kentico Cloud and returns the content in the form of [Algolia-compatible records](https://www.algolia.com/doc/faq/basics/what-is-a-record/). Finally, it stores the records in an [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/), where the following Indexing Service can access them.

<div style="text-align:center"><img src="https://i.ibb.co/28bckB0/diagrams-Search.png" /></div>

## Specification

### Triggers

The service has 2 endpoints which differ in the types of triggers:

#### Initialize

Http trigger accepting either a `GET` or `POST` request. This endpoint serves as a "restart" button - the index of all tutorials get cleared and then repopulated with current data from Kentico Cloud project.

#### Update

[Event grid trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid), that is used to consume events published by Dispatcher. This allows the service to react to webhooks from Kentico Cloud project.

### How it works

In order to understand how are tutorials split into records, read the [introduction to Algolia](https://github.com/KenticoDocs/cloud-docs-web/wiki/Algolia-integration) beforehand.

#### Records - specification



#### Content types

As described on the [Content Models page](https://github.com/KenticoDocs/cloud-docs-web/wiki/ContentModels#tutorials-section), Tutorials consist of multiple content items with text elements that are supposed to be searchable:

* **Article** - *Introduction*, *Content* (Rich Text elements), *Title* (Text element)
* **Scenario** - *Introduction*, *Content* (Rich Text elements), *Title* (Text element)
* **Content chunk** - *Content* (Rich Text element)
* **Callout** - *Content* (Rich Text element)
* **Code sample** - *Code* (Text element)

Tutorial Search therefore provides a way to ...


#### Records - algorithm


#### Example output


#### Configuration for integration tests
