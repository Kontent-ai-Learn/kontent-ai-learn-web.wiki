# Kentico Cloud Docs - OpenAPI provider

## Overview

OpenAPI provider is a microservice responsible for serving up-to-date HTML with API reference to the [Kentico Cloud Docs website](https://docs.kenticocloud.com). The API reference is stored in and updated through Kentico Cloud. The OpenAPI provider service is written in C# as an Durable function with an EventGridEvent trigger and an HTTP trigger.

<div style="text-align:center"><img src="./images/openapi-provider.png" /></div>

## Specification

### Triggers

##### HTTP

###### Starter

The main *starter* is an HTTP triggered function, which is used by [Kentico Cloud Docs website](https://docs.kenticocloud.com) to retrieve HTML with API reference specified by its codename.

##### EventGridEvent

###### Notifier

Notifier is another *starter* function which is triggered when a blob is triggered when a blob is created by the OpenAPI Processor. The service is also triggered by the API Reference Preprocessor when there was a change in the API reference made in the Kentico Cloud.

### How it works

The OpenAPI service deals with 3 different scenarios:

1. The Kentico Cloud Docs website asks for a live API reference page
2. The Kentico Cloud Docs website asks for a preview API reference page
3. The API reference is changed in the Kentico Cloud

In the first case, the web makes a request with a API reference codename to the HTTP trigger starter endpoint and awaits a response with the HTML containing the API reference. The starter starts an orchestrator by its instance id, and the orchestrator invokes activities that do the hard work. Everytime when there is a request to one of the API references and the website doesn't have it in its cache, a new instance of the ProviderStarter is created. Every instance of the starter function has an access to Orchestrator instances (which can store data in themselves), which brings an advantage in terms of optimizations. The ProviderStarter instances can either:

1. Start a new Orchestrator instance (with an instance id of the API reference which was requested), which will cause regeneration of the API reference by other services. The result will be stored in the Orchestrator instance which is possible to retrieve in the Starter function.
2. Wait for an Orchestrator instace to finish - the starter function can ask about the running state of an Orchestrator instance. When the process is finished, the starter returns the result from the Orchestrator instance.
3. Return immediately the result from the Orchestrator instance (if available), i.e. when the Orchestrator instance's running status is `completed`.

In the second case, when the website asks for a preview API reference page, the starter always starts a new Orchestrator instance, waits for the result and then returns it to the website.

The third case is initiated by a content change in the Kentico Cloud.
