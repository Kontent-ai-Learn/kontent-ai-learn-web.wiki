# Kentico Cloud Docs - Notifier

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

Notifier is a microservice responsible for sending notifications to the defined Microsoft Teams channels.  It is used by other services of Kentico Cloud Docs (e.g [Publisher](https://github.com/KenticoDocs/cloud-docs-publisher) and [Samples manager](https://github.com/KenticoDocs/cloud-docs-samples-manager)) for notifying about successful or failed run of caller microservice. 

<div style="text-align:center"><img src="https://i.ibb.co/J2c8926/Notifier.png" /></div>

## Specification

### Triggers

The service has a single [EventGrid](https://azure.microsoft.com/en-us/services/event-grid/) trigger.

The data of the event should have these properties:
* `mode` - one of `error` or `success`
* `activityTitle` - the value of activity title of the notification in the team's channel
* `text` - the value of text of the notification in the team's channel

### How it works
The service is triggered by an HTTP request sent to the service's endpoint. Notifier creates a notification for Microsoft Teams and sends it to the defined team channels. Environment variable `Teams.NotificationUrls` contains URLs of the teams to be notified concatenated with `;`. The service is able to send notification about successful run `(mode="succes")` or failed run `(mode="error")`.
