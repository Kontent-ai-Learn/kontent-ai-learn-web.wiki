# Kentico Cloud Docs - Dispatcher

## Overview

Dispatcher is a microservice responsible for responding to webhooks from [Kentico Cloud](https://app.kenticocloud.com). It does stuff with the webhooks. The service is written in TypeScript as an Azure function.

Dispatcher serves as a single endpoint of the Documentation portal backend from the view of Kentico Cloud - it filters and distributes webhook messages to the appropriate services. It does that by publishing events to an [Azure Event Grid](https://azure.microsoft.com/en-us/services/event-grid/) topic.

<div style="text-align:center"><img src="https://draftusaeast.blob.core.windows.net/f776396b-6260-0051-a3d2-f273cf0d0879/1643a740-633c-4e3c-abbc-11588419108d/OHP%20infrastructure-Dispatcher.png?sv=2017-07-29&sr=b&sig=%2FMvY7d5xTFPz0JwN63aFp9envQAY4mlei%2Bk%2FTsa9F3M%3D&se=2019-06-01T07%3A28%3A28Z&sp=r" /></div>

## Specification

The service is accessible by its Azure function endpoint. In order to validate the request, the user has to specify a query parameter - _source_. Additionally, the service requires that the body of the request has the form of [Kentico Cloud webhook](https://developer.kenticocloud.com/v1/reference#webhooks-and-notifications).

### Trigger

The service has a single HTTP trigger that accepts both `GET` and `POST` requests.

#### Query parameters

* *source* - required, value `kentico-cloud` necessary
* *test* - optional, see [Configuration for integration tests](https://github.com/KenticoDocs/cloud-docs-web/wiki/Dispatcher#configuration-for-integration-tests)

### How it works

After receiving a webhook from Kentico Cloud, the service does the following:

1. Validates the source parameter of the request's query.
2. Validates the request body.
3. In some cases, a single change of published content fires 2 webhooks: One for the _content item_ and the second one for the specific _content item variant_. The service does not want to process 2 webhooks describing the same change, so it filters away webhooks for content items, with one exception - _upsert_ operation on a _content item_.
4. Finally, the service then composes the event according to the [event schema](https://docs.microsoft.com/en-us/azure/event-grid/event-schema#event-schema) and populates it with data from the received webhook.

### Output format

```javascript
{
    "data": {
        "test": string, (used for testing configuration)
        "webhook": JSON (data from KC webhook)
    },
    "dataVersion": string,
    "eventTime": string,
    "eventType": string (source - query parameter),
    "id": string (GUID),
    "subject": string (operation specified in KC webhook)
}
```

### Example output

```javascript
{
  "data": {
    "test": "disabled",
    "webhook": {
      "items": [
        {
          "language": "default",
          "codename": "article_codename",
          "type": "article"
        }
      ],
      "taxonomies": []
    }
  },
  "dataVersion": "1.0",
  "eventTime": "2019-06-07T10:33:19.052Z",
  "eventType": "kentico-cloud",
  "id": "12345678-04f1-415d-af1e-723e936205ac",
  "subject": "publish"
}
```

#### Configuration for integration tests

In order to support the [integration tests](https://github.com/Kentico/kentico-cloud-docs-integration-tests), the Dispatcher offers a possibility to run all of its subscribed services in a testing configuration (a different set of environment variables). An additional `test=enabled` query parameter will get propagated to the output message.
