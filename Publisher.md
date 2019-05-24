# Kentico Cloud Docs - Publisher

## Overview

Publisher is a microservice responsible for publishing content items in [Kentico Cloud](https://app.kenticocloud.com), whose content is then visible on the [Kentico Cloud Docs website](https://docs.kenticocloud.com). The service is written in TypeScript as an Azure function with an HTTP trigger and a timer trigger.

Publisher has been created in order to solve overhead with publishing modular content of a content item. It searches for items of any content type in specific workflow steps: `Cascade publish` and `Scheduled`.

* Items in the `Cascade publish` workflow step are published alongside its all inner items (modular content of richtext elements, including inner items of inner items and so on...).

* Items in the `Scheduled` workflow step are not published, but all of their inner items are published.

<div style="text-align:center"><img src="https://draftusaeast.blob.core.windows.net/f776396b-6260-0051-a3d2-f273cf0d0879/a6a3f793-70ba-42b1-aec1-a080815ec2f5/OHP%20infrastructure-Publisher.png?sv=2017-07-29&sr=b&sig=BkddfC2X7YptNoZsFsZWT7kFewriOEA9KVDmMvPZqNE%3D&se=2019-05-25T08%3A07%3A19Z&sp=r" /></div>

## Specification

### Triggers

##### HTTP

The HTTP trigger provides a way to immediately run the service by making an HTTP `GET` or `POST` request to the Azure function endpoint.

##### Timer

The service is run periodically every 5 minutes so the items are published in a reasonable time so the content developer can see the result on the website in a few minutes.

### How it works

The Azure function retrieves all content items of all content types (any item can be set to the `Cascade publish` or the `Scheduled` step) using Kentico Cloud Delivery SDK. After that, these items are checked for their workflow step using Content Management API SDK. Items in the `Cascade publish` and `Scheduled` step are then further processed - all of their inner items in richtext elements are published. Components in richtext are ignored - publishing them would cause an error. Inner items in element of type `Linked items` are not being published, the only exception is content type `code_samples` - its linked items `code_sample` are being published.

After all inner items are published with success, then the item set to one of the workflow steps is published. Items in `Scheduled` step are published only if the scheduled time is less than 10 minutes away in the future from the current time - this ensures that the item will be processed earlier by the publisher service rather than Kentico Cloud's publishing service (that would result in not published inner items).

If there is any kind of error while publishing content items, e.g. a required element is not filled, a notification is sent to the Customer success Teams channel and the process continues with other content items.