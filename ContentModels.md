# Kentico Kontent Docs - Content Models

![status badge](https://img.shields.io/static/v1.svg?label=WIKI%20PAGE%20STATUS&message=IN%20PROGRESS&color=orange&style=popout&logo=github "Wiki page status")

## Tutorials Section

### Article

The main type of this section that represents a single page on the website.

Notable elements:

* **Title** - _Text element_, serves as an \<h1> and is used for generating URL slug
* **Short title** - _Text element_, title shown in the navigation
* **Introduction** - _Rich text element_, introductory paragraphs that can contain _Content Chunk_ and _Callout_ types
* **Content** - _Rich text element_, main body of the article, can contain _Content Chunk_, _Callout_, _Code Sample_ and _Code Samples_ types
* **Next steps** - _Rich text element_, short summary, can contain _Content Chunk_, _Callout_, _Code Sample_ and _Code Samples_ types
* **Platform** - _Taxonomy element_, specifies which resources the article covers, for example .NET or JavaScript
* **Visibility** - _Taxonomy element_, determines whether the article is findable through KCD search and whether it should be displayed in the navigation

### Scenario

Describes the top level scenarios within the Tutorials section.

Notable elements:

* **Title** - _Text element_, serves as an \<h1> and is used for generating URL slug
* **Short title** - _Text element_, title shown in the navigation
* **Introduction** - _Rich text element_, introductory paragraphs that can contain _Content Chunk_ and _Callout_ types
* **Content** - _Rich text element_, main body of the scenario, can contain _Content Chunk_, _Callout_, _Code Sample_ and _Code Samples_ types
* **Visibility** - _Taxonomy element_, determines whether the scenario is findable through KCD search and whether it should be displayed in the navigation

### Content Chunk

Serves as a piece of text that can be reused. It can also can be targetted only at a specific platform.

Notable elements:

* **Content** - _Rich text element_, can contain _Callout_, _Code Sample_ and _Code Samples_ types
* **Platform** - _Taxonomy element_, specifies which resources the article covers, for example .NET or JavaScript

## API Reference Section

Multiple different content types are a part of this section. In general, they vaguely mirror the [OpenAPI specification version 3](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md#openapi-specification).

## Shared Models

### Callout

A tip, warning, or other distinctive piece of information.

Notable elements:

* **Content** - _Rich text element_
* **Type** - _Multiple choice element_, specifies the callout's color and significance

### Code Sample

Describes content of a code block in a single language.
Notable elements:

* **Code** - _Text element_
* **Programming language** - _Taxonomy element_, the programming language that the code is written in
* **Platform** - _Taxonomy element_, the technology of the code sample

### Code Samples

Serves as a wrapper for multiple code sample items that describe a single scenario in multiple languages.

* **Code Samples** - _Linked items element_ that contains specific _Code Sample_ items
