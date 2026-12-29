---
layout: home
lang: en
title: ConedaKOR – The graph-based database for collections
description: Graph-based database for collections in the image-based humanities and cultural studies.
permalink: /en/
ueberschrift: The graph-based database for collections
lead: ConedaKOR is a web-based database for managing and presenting object collections in the image-based humanities and cultural studies. Images, videos, PDFs, people, places and works are stored as entities in a graph and linked by relationships, so connections can be explored instead of being maintained in lists.
aktionen:
  - text: Try it with Docker
    url: https://github.com/coneda/kor/blob/master/docs/docker.md
  - text: See an example
    url: https://classicmayan.kor.de.dariah.eu/
uebersetzung: /
---

<section markdown="1">

## What ConedaKOR does

- Upload any kind of media; images and videos are converted for the web automatically
- Define your own data model: which entities may be linked by which relations, including models based on Erlangen CRM
- Full-text search, Wikidata integration, REST API and OAI-PMH interface
- Fine-grained permissions for user groups and collections
- Import and export via Excel

</section>

<section markdown="1">

## What ConedaKOR looks like

<figure class="bildschirmfoto">
  <a href="{{ '/assets/img/conedakor-5-1.webp' | relative_url }}">
    <picture>
      <source media="(max-width: 40rem)" srcset="{{ '/assets/img/conedakor-5-1-en-ausschnitt.webp' | relative_url }}" width="480" height="420">
      <img src="{{ '/assets/img/conedakor-5-1.webp' | relative_url }}" width="1153" height="1012" loading="lazy" alt="Screenshot of ConedaKOR 5.1.0: details of a Maya monument on the left, below them its relationships to a place, a collection, a provenance and a person, and three linked photographs on the right.">
    </picture>
  </a>
  <figcaption>A work and its relationships in the <a href="https://classicmayan.kor.de.dariah.eu/">Maya Image Archive</a>, which runs ConedaKOR 5.1.0. Photographs: Karl Herbert Mayer (1978, 1980), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>, published by the Maya Image Archive: <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1978_F46_R02_06">KHM_1978_F46_R02_06</a>, <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1980_F70_R01_00">KHM_1980_F70_R01_00</a>, <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1980_F70_R01_01">KHM_1980_F70_R01_01</a></figcaption>
</figure>

</section>

<section markdown="1">

## Open source, actively developed

ConedaKOR is free software under the AGPL-3.0. Source code, documentation and all releases are on [GitHub](https://github.com/coneda/kor). Version {{ site.data.version.nummer }} was released in {{ site.data.version.datum_en }}; the [release notes]({{ site.data.version.release }}) and the [changelog](https://github.com/coneda/kor/blob/master/CHANGELOG.md) list what has changed.

</section>

<section markdown="1">

## Who uses ConedaKOR

University departments, research institutions and archives, among them the Institute of Art History at Goethe University Frankfurt, whose [installation](https://kor.uni-frankfurt.de/) holds around 350,000 entities for around 1,000 users.

[All references]({{ '/en/references/' | relative_url }})

</section>

<section markdown="1">

## Getting started and support

- [Documentation](https://github.com/coneda/kor/blob/master/docs/overview.md) including a Docker quickstart
- Video tutorials on YouTube:
  - [Installing ConedaKOR with Docker](https://www.youtube.com/watch?v=S7HrlhOMVkc)
  - [Installing ConedaKOR on Debian 11](https://www.youtube.com/watch?v=ejQngJ2Zp-Y)
  - [Creating entity types, entities and relations](https://www.youtube.com/watch?v=vAR8FjORVzg)
  - [Creating fields and generators](https://www.youtube.com/watch?v=801feeJ3Zuc)
  - [Writing a UI component with ConedaKOR as a backend](https://www.youtube.com/watch?v=0dWDk4LCl4I)
- Report bugs and request features: [GitHub Issues](https://github.com/coneda/kor/issues)
- Commercial support is available from [Wendig OÜ](https://wendig.io).

</section>

<div class="hinweis" markdown="1">
Coneda UG was dissolved on 31 October 2020. Since then, ConedaKOR has been developed further as an open-source project by its community. News on this website is in German.
</div>
