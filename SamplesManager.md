# Kentico Cloud Docs - Samples Manager

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

Samples manager is a microservice responsible for storing content items (Code sample or Code samples items) to [Kentico Cloud](https://app.kenticocloud.com). The service is written in Javascript as an Azure Durable function with an [EventGrid trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid).

Samples manager has been created in order to handle synchronization between GitHub code and code sample items in [Kentico Cloud](https://app.kenticocloud.com). It consumes data prepared by [GitHub sync](https://github.com/KenticoDocs/cloud-docs-web/wiki/GitHubSync) which extract the samples from GitHub files and store them in the [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/). Samples manager responds to changes in the [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) and then updates content items in [Kentico Cloud](https://app.kenticocloud.com) project accordingly.


<div style="text-align:center"><img src="https://i.postimg.cc/bvgrcZzg/samples-manager.png"/></div>

## Specification

### Triggers

##### EventGrid

The [EventGrid trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid) of [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) provides a way to immediately run the service after the creation of new blob in the [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/).

### How it works

##### Blob storage of code fragments
Samples manager is invoked after the change in the blob storage. [GitHub sync](https://github.com/KenticoDocs/cloud-docs-web/wiki/GitHubSync) adds new blob into the [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) and event grid event is sent to invoke Samples Manager. An example code fragment blob in JSON can look like this:
```javascript
{
    "codeFragments": [
        {
            "identifier":"test_codename",
            "content":"const KenticoCloud = require('kentico-cloud-delivery');",
            "language":"javascript",
            "platform":"javascript",
            "status":"added",
            "codename":"test_codename_js"
        }
    ],
    "mode":"update"
}
```
Value of `mode` stored in the blob can be either `update` or `initialize` and it defines the behavior of the Samples Manager. The initialize mode is designed to clear stored information in the table storage and process all of the code fragments from the blob, which is intended to be done by a user to make sure there is no inconsistency between code samples in GitHub repository and code samples in [Kentico Cloud](https://app.kenticocloud.com). The update mode is designed to perform modification of the content in [Kentico Cloud](https://app.kenticocloud.com) after processed commit by [GitHub sync](https://github.com/KenticoDocs/cloud-docs-web/wiki/GitHubSync).

##### Chunk size
All code fragments loaded from blob are divided into the chunks of size 10. The reason for splitting fragments into the chunks is the optimization of the amount of [Kentico Cloud](https://app.kenticocloud.com) CM API calls and the run time of function. Timeout of Azure Function is 5 minutes - Azure Durable Function brings us an benefit of generator approach which provides us longer run of function than 5 minutes.

##### CleanCodeSampleInfo   
CleanCodeSampleInfo is an [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/) invoked when blob with mode initialize triggered Samples manager. It simply removes all data from the related [Azure Table Storage](https://docs.microsoft.com/en-us/azure/storage/tables/table-storage-overview) table.

##### PrepareCodeFragments
PrepareCodeFragments is an [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/) responsible for loading and parsing data from specified blob.

##### CodeSampleManager
CodeSampleManager is an [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/) responsible for managing content items of Code Sample type in [Kentico Cloud](https://app.kenticocloud.com). It prepares objects of data and passes it to the [Kentico Cloud](https://app.kenticocloud.com).

##### CodeSamplesManager
CodeSamplesManager is an [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/) responsible for managing content items of Code Samples type in [Kentico Cloud](https://app.kenticocloud.com). Function is also responsible for managing table in [Azure Table Storage](https://docs.microsoft.com/en-us/azure/storage/tables/table-storage-overview). In this table, function stores information about already processed code samples together with its status (active/archived). Current table entity consists of:
* `Partition Key` - is represented by the codename of the code samples content item
* `Row Key` - is represented by the codename of the code sample content item
* `Timestamp` - auto-generated timestamp
* `Status` - either active or archived - used for archiving code samples items
 
 Function creates new code samples item and take care of correct linking of related code sample items if 2 or more related code sample items are already stored in [Kentico Cloud](https://app.kenticocloud.com). Next responsibility is to add linked item if new related item was created by CodeSampleManager. Function archives code samples item if all code sample items linked in the specified item are marked as archived in the related table. 

For further information about Orchestrator and Starter function, please read through [official documentation of Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview).

After the successful run of Samples Manager the content between GitHub repository and [Kentico Cloud](https://app.kenticocloud.com) project should be synchronized and ready to use in other content types of the project.
