# Kentico Kontent Docs - Algolia Integration

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

The portal uses [Algolia](https://www.algolia.com/)'s search as a service solution for its search functionality. When a user searches for a term on the portal, the website communicates directly with Algolia.

This page describes all the nuances of integrating data, that originates in Kentico Kontent with Algolia's own specific data representation. Here are some links that describe the basics:

* [The search bar](https://www.algolia.com/doc/guides/getting-started/how-algolia-works/in-depth/what-does-algolia-do/?language=javascript#the-search-bar) - point of entry for the users.
* [Formatting and structuring the data](https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/)
* [Configuration](https://www.algolia.com/doc/guides/getting-started/how-algolia-works/in-depth/what-does-algolia-do/?language=javascript#configuration)  
* [The Search workflow](https://www.algolia.com/doc/guides/getting-started/how-algolia-works/in-depth/what-does-algolia-do/?language=javascript#the-search-workflow)

### Data

In general, Algolia only needs data that can help people find what they need. Basically, these are the only necessary types of data from Kentico Kontent that will be indexed on Algolia's servers:

* *Searchable data* - descriptive content that the users are searching for.
* *Data to filter records* - metadata for both managing the index itself and sorting the search results.
* *Data to show in the results* - for example, a title of an article.

The workflow of managing the index on Algolia consists of the following 3 steps:

1. [Fetch data from your data source](https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/?language=javascript#fetch-data-from-your-data-source) - Handled by [Reference Preprocessor](https://github.com/KenticoDocs/kontent-docs-web/wiki/ReferencePreprocessor) and [Tutorial Search](https://github.com/KenticoDocs/kontent-docs-web/wiki/TutorialSearch).
2. [Transform your extracted data](https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/?language=javascript#transform-your-extracted-data) - Handled by [Reference Search](https://github.com/KenticoDocs/kontent-docs-web/wiki/APIReferenceSearch) and [Tutorial Search](https://github.com/KenticoDocs/kontent-docs-web/wiki/TutorialSearch).
3. [Push your records to an Algolia Index](https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/?language=javascript#push-your-records-to-an-algolia-index) - Handled by the [Index Sync](https://github.com/KenticoDocs/kontent-docs-web/wiki/IndexSync) service.

According to the Algolia's [best practices](https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/in-depth/simplify-records/), *keeping record size small is crucial*, not only because of the [record size limit](https://www.algolia.com/doc/faq/basics/is-there-a-size-limit-for-my-index-records/). Having blocks of text split into multiple records with small pieces of information vastly improves search relevance and provides opportunities for further optimization of the search experience. Therefore, both services are responsible for creating records for indexing, had to find a way to split potentially large blocks of text into smaller records.

#### Record structure

##### Tutorials

```javascript
{
  "content": "Because your application doesn't require any server-side code, you can host it as a collection of static files for free on Surge, Github pages, or a similar service. ...",
  "id": "<GUID>",
  "title": "Building your first React app",
  "heading": "Build and deploy",
  "codename": "building_your_first_react_app",
  "order": 32,
  "platforms": [
    "react"
  ],
  "section": "tutorials",
  "objectID": "building_your_first_react_app_32"
}
```

##### API reference

```javascript
{
  "content": "Create a new content item based on a specific content type. ...",
  "title": "Content management API v2",
  "heading": "Add a content item",
  "codename": "add_item",
  "section": "API",
  "id": "<GUID>",
  "objectID": "add_item"
}
```

### Configuration

In order to have the **Index Sync** service and the Search box on the website work correctly, one has to set up the index within the Algolia UI accordingly:

* **Searchable attributes:** *title*, *heading*, *content* (in this order starting with the most relevant)
* **Ranking and Sorting:** *order* as a custom ranking attribute (ascending)
* **Attributes for faceting:** *codename*, *id*, *section* (as not searchable)
* **[Deduplication and Grouping](https://www.algolia.com/doc/guides/managing-results/refine-results/grouping/):** *codename* as an attribute for *distinct*
