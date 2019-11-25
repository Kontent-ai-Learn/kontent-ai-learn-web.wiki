# Kentico Kontent Docs - Notifier

## Overview

Notifier is a microservice responsible for sending notifications to the defined Microsoft Teams channels.  It is used by other services of Kentico Kontent Docs (e.g [Publisher](https://github.com/KenticoDocs/kontent-docs-publisher) and [Samples Manager](https://github.com/KenticoDocs/kontent-docs-samples-manager)) for notifying about successful or failed run of caller microservice. 

<div style="text-align:center"><img src="./images/notifier.png" /></div>

## Specification

### Triggers

The service has a single [EventGrid](https://azure.microsoft.com/en-us/services/event-grid/) trigger.

The data of the event should have these properties:
* `mode` - one of `error` or `success`
* `activityTitle` - the value of activity title of the notification in the team's channel
* `text` - the value of text of the notification in the team's channel

### How it works
The service is triggered by an HTTP request sent to the service's endpoint. Notifier creates a notification for Microsoft Teams and sends it to the defined team channels. Environment variable `Teams.NotificationUrls` contains URLs of the teams to be notified concatenated with `;`. The service is able to send notification about successful run `(mode="succes")` or failed run `(mode="error")`.
