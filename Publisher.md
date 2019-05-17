# Kentico Cloud Docs - Publisher

## Overview

Publisher is a microservice responsible for publishing and scheduling content items in [Kentico Cloud](https://app.kenticocloud.com), whose content is then visible on the [Kentico Cloud Docs website](https://docs.kenticocloud.com). The service is written in TypeScript as a Azure function with an HTTP trigger and a timer trigger.

Publisher has been created in order to solve overhead with publishing linked items of a content item. It searches for items of any content type in specific workflow steps: `Cascade publish` and `Scheduled`.

* Items in the `Cascade publish` workflow step are published alongside its all inner items (modular content of richtext elements, including inner items of inner items and so on...).

* Items in the `Scheduled` workflow step are not published, but all of their inner items (children, grandchildren...) are published.

## Specification

### Triggers

##### HTTP

The HTTP trigger provides a way to immediately run the service by making an HTTP `GET` or `POST` request to the Azure function endpoint.

##### Timer

The service is run periodically every 5 minutes so the items are published in a reasonable time so the content developer can see the result on the website in a few minutes.

### How it works

The Azure function retrieves all content items of all content types (in order to make the cascade publish work independantly of the type) using Kentico Cloud Delivery SDK. 