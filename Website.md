# Kentico Kontent Docs - Website

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Overview

The website's goal is to educate users about all the possibilities of Kentico Kontent as a product. The website consumes content from Kentico Kontent and Algolia and renders it into a user interface.

The website relies on the NodeJS platform hosted on Microsoft Azure. Pages are rendered server-side using [Express](https://expressjs.com/) as a server framework and [Pug](https://pugjs.org/api/getting-started.html) as templating language. The back-end, as well as client-side logic, utilizes vanilla JavaScript.

## Connected services

Services the website communicates with.

![Diagram of services the website communicates with](./images/website.png)

## Website structure

The website targets multiple use cases; therefore, its content is divided into sections.

### Homepage

A single page that acts as a signpost for visitors. It lets them navigate to specific pages as per their needs. The homepage consumes content from the `Home` content item in the Kentico Kontent project.

## Tutorials

The purpose of this section is to teach visitors how they can achieve their scenarios in Kentico Kontent. The Tutorials section structure is 3 levels or, in a specific case, 4 levels deep. Specific content types in the Kentico Kontent project represent each of the levels:

1. [`Scenario`](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels#scenario) - Provides an introductory overview and groups topics.
2. `Topic` - Groups specific articles by common topic.
3. [`Article`](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels#article)  - Provides multimedia content for tutorials.

For the 4 level structure:

1. [`Scenario`](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels#scenario) - Provides an introductory overview and groups topics.
2. `Topic` - Groups specific articles by common topic.
3. `Multiplatform article` - Wraps articles that contain content relevant for a specific technology in tutorials.
4. [`Article`](https://github.com/KenticoDocs/kontent-docs-web/wiki/ContentModels#article) - Provides multimedia content for a specific technology in tutorials.

### API reference

A 3rd party solution ensures functionality and hosting for API reference section. As the solution is not sufficient from a user experience and an editor's perspective, a new API reference is under development. It is going to be based on a customised fork of [Redoc](https://github.com/Redocly/redoc). In the future, the section might be completely custom-developed like the other sections of the website.

### API changelog

This section provides information on updates in Kentico Kontent APIs. Technically, this section gets rendered the same way as the Tutorials section.

### Certification

This section provides information on certifications the visitors can get with Kentico Kontent. Visitors can enrol to a certification exam using a form that integrates an [LMS](https://learn.with.kentico.com/). Technically, this section gets rendered the same way as the Tutorials section. The only exception is that instead of the Scenario content type, the `Certification` content type is used.

## Technical solution

Below, there is an explanation of key features and concepts.

### How are pages rendered

Below you can find a simplified explanation of how the program flows on server-side:

1. A visitor requests a URL.
2. The `app.js` file
    * evaluates environment (preview or master)
    * checks for the existence of a page on the URL
    * optionally handles server-side cache
    * handles routing according to the appropriate URL pattern
3. In a routing file in the `/routes` folder
    * content gets requested from Kentico Kontent or server-side cache
    * is processed with the use of helpers located in the `/helpers` folder
    * overhands processed content to view to ensure rendering
4. In a Pug templating file in the `/views` folder, a page gets assembled and sent to the client.

### What do pages consist of

Besides the main content of a page, the page contains other elements that are usually common for multiple pages. To get these elements, usually, separate requests are made to the Kentico Kontent project and their responses get stored in separate cache keys. These are 

* Main navigation
* Footer
* UI Messages
* URL map
* Platforms config

### URL mapping

The website implements a logic to render a URL map that contains a pairing of content items codenames from the Kentico Kontent project and URLs to pages where their content is accessible. The URL map is implemented in the  `/helpers/urlMap.js` file. Its output is stored in the cache key starting with `urlMap_`.

The purpose of the URL map is to evaluate:

* URLs in Algolia search
* Page existence when a URL is requested by a visitor
* Preview and redirect URLs and URL aliases

### Caching

Client-side caching is ensured by sending the `Cache-Control` header.

The server-side cache stores responses from the Kentico Kontent project as separate cache keys. When a URL is requested, there is a check for the existence of cache keys that store appropriate content to be used for assembling a page. If the cache key is not present, content from the Kentico Kontent project gets requested and the response stored in a cache key. If the cache key is present, its content is used to assemble a page without requesting the Kentico Kontent project.
Cache invalidation happens based on a webhook sent from the Kentico Kontent project to the `/cache-invalidate` endpoint.
Server-side caching is enabled only for _Master_ environments.

### Client-side assets

Files intended to be used on the client side (images, stylesheets and Javascript files) are stored in the `/public` folder.
Javascript and CSS files are intended to get built with the use of the [Prepros](https://prepros.io/) utility.

## Contributing

In the [Readme file](https://github.com/KenticoDocs/kontent-docs-web/blob/master/README.md), there is information on how to set up the project locally.

### Deployment

To deploy the project, you need to push a commit into the `develop` branch. Make sure to run `npx eslint .` command and resolve all issues found by that command before making the commit.
The commit triggers a Travis CI build process that runs tests and eslint on the project and deploys it to testing environments that could be found at the following URLs:

* [https://kcd-web-preview-dev.azurewebsites.net/](https://kcd-web-preview-dev.azurewebsites.net/)
* [https://kcd-web-live-dev.azurewebsites.net/](https://kcd-web-live-dev.azurewebsites.net/)

To deploy the project to the live environment, a commit has to be made to the `master` branch (usually, the `develop` branch gets merged into the `master` branch).

### Using Prepros

Prepros is a utility that ensures build process over Javascript and LESS files in the project. To run it on your end:

1. Download, install and open [Prepros](https://prepros.io/).
2. Add the project folder in Prepros by clicking the `+` icon in the bottom left corner of its window.
3. That should be it. Prepros automatically handles the `prepros-6.config` file in the project root and builds files as intended. In case you need the live reload feature, open the website on the following URL: [http://localhost:7905](http://localhost:7905)

To add/remove LESS files in the final build, in the `/public/css/src` folder there are files that contain includes.
The same applies to Javascript files, whereas the folder is `/public/js/src`.
