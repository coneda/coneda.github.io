---
layout: post
title: "Daten aus Wikidata in ConedaKOR importieren"
date: 2016-07-09 10:32:16 +0200
author: "Thorsten Wübbena"
categories: ["Aktuelles", "neue Features"]
tags: ["Graph", "Import", "Wikidata"]
permalink: /daten-aus-wikidata-in-conedakor-importieren/
description: "Aufgrund ihres Kenntnisstands sind Studierende in einer frühen Phase des Kunstgeschichtsstudiums häufig nicht in der Lage, über die textuelle Suche in einem Bilddatenbanksystem zu …"
---

Aufgrund ihres Kenntnisstands sind Studierende in einer frühen Phase des Kunstgeschichtsstudiums häufig nicht in der Lage, über die textuelle Suche in einem Bilddatenbanksystem zu einem befriedigenden Ergebnis zu kommen. Sie wissen schlicht nicht, wonach sie suchen müssen bzw. was es einzutippen gilt, um das entsprechende Resultat zu erhalten. Beim Einsatz von ConedaKOR hilft hier sicher die Option, explorativ an den Daten entlang zu gehen. So reicht es zum Beispiel, die aufbewahrende Institution zu kennen, um zu einem bestimmten Bildwerk zu gelangen. Man klickt sich von der übergeordneten Entität mittels der entsprechenden Relationen durch die diversen Räume bis hin zu den Werken.

Diese Möglichkeit stellt verständlich keine spezifische Besonderheit dar, macht aber deutlich, dass nur eine hohe Datendichte dieses Vorgehen wirklich sinnvoll macht. Um nun die eingeschränkten personellen Ressourcen im Frankfurter Kunstgeschichtlichen Institut zu unterstützen, haben wir uns eine semi-automatisierte Lösung im Zusammenspiel mit dem Datenbestand aus [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) überlegt.

Da in der Frankfurter [ConedaKOR-Installation](https://kor.uni-frankfurt.de/) die [GND-ID](http://www.dnb.de/DE/Standardisierung/GND/gnd_node.html) für Personen und Orte abgelegt wird und genau diese Identifier auch in Wikidata vorhanden sind, werden die Relationen zwischen den – mit einer GND-ID versehenen – Entitäten in Wikidata mit denen in der Frankfurter KOR-Installation verglichen. Jede dort nicht vorhandene Relation wird eingetragen und mit einem entsprechenden Label („Aussage aus Wikidata übernommen“) versehen.

Interesse am Script? Schreiben Sie uns eine Mail!

[![Wikidata-Logo]({{ site.baseurl }}/wp-content/uploads/2017/05/Wikidata_Stamp_RecL_ight.svg_.png)](https://www.wikidata.org/wiki/Wikidata:Main_Page)[![ConedaKOR-Logo]({{ site.baseurl }}/wp-content/uploads/2015/07/cropped-130px-Conedakor-logo_horizontal1-300x220.png)]({{ site.baseurl }}/)
