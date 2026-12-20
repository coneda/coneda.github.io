---
layout: post
title: "ConedaKOR 5.1.0 ist erschienen"
date: 2025-12-17 02:04:31 +0100
author: "Thorsten Wübbena"
categories: ["Aktuelles", "neue Features"]
tags: ["Release", "Version 5"]
permalink: /conedakor-5-1-0-ist-erschienen/
description: "Die neue Version bringt einen statischen Modus für reine Präsentationen, eine natürliche Sortierung, eine eigene Reihenfolge für verknüpfte Entitäten und mehr."
---

Am 17. Dezember 2025 ist ConedaKOR 5.1.0 erschienen. Kurz zuvor, am 9. Dezember, war bereits die Fehlerbehebungsversion 5.0.1 veröffentlicht worden. Die wichtigsten Neuerungen in 5.1.0:

- **Statischer Modus:** Eine KOR-Instanz kann als reine Präsentation laufen. Anmeldung, Bearbeitungsfunktionen, Zwischenablage und Verwaltung sind dann ausgeblendet, und die Suche beschränkt sich auf die wichtigsten Felder.
- Entitäten werden natürlich sortiert: „Abb. 2“ steht also vor „Abb. 10“.
- Verknüpfte Entitäten lassen sich in eine eigene Reihenfolge bringen.
- In der Suchmaske verhalten sich die Felder von Datensätzen jetzt ihrem Feldtyp entsprechend.
- OAI-PMH-Antworten zu Relationen enthalten nun auch Datierungen.
- Unter der Haube: CoffeeScript wird nicht mehr benötigt, und für Medien-Uploads ersetzt eine gepflegte Bibliothek das nicht mehr weiterentwickelte Paperclip.

Alle Änderungen stehen im [Changelog](https://github.com/coneda/kor/blob/master/CHANGELOG.md) und in der [Übersicht zum Meilenstein v5.1.0](https://github.com/coneda/kor/issues?q=is%3Aissue+milestone%3Av5.1.0). Den Quellcode gibt es als [Release v5.1.0](https://github.com/coneda/kor/releases/tag/v5.1.0) auf GitHub.
