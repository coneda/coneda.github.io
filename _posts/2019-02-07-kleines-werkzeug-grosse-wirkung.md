---
layout: post
title: "Kleines Werkzeug, große Wirkung"
date: 2019-02-07 07:43:20 +0100
author: "Thorsten Wübbena"
categories: ["Aktuelles"]
tags: ["Ähnlichkeitssuche", "DFK Paris", "Werkzeug"]
permalink: /kleines-werkzeug-grosse-wirkung/
description: "Wenn digitale Bildbestände in jahrelanger Arbeit mit unterschiedlichen Personen aufgebaut wurden, dann bleibt es nicht aus, dass sich auch Dubletten ergeben. Diese redundanten …"
---

Wenn digitale Bildbestände in jahrelanger Arbeit mit unterschiedlichen Personen aufgebaut wurden, dann bleibt es nicht aus, dass sich auch Dubletten ergeben. Diese redundanten Datensätze sind natürlich jedem/r Datenkurator/in ein Dorn im Auge und er oder sie wird bei jedem Befund versuchen, die entsprechenden Datensätze zu verschmelzen oder zu löschen. Sobald eine gewisse Masse an Abbildungen erreicht wurde, bleibt das Auffinden dieser Dubletten häufig dem Zufall überlassen oder ergibt sich aus Hinweisen von Nutzer\*innen. Dank der großen Entwicklungen im Bereich der Bildähnlichkeitssuche kann dem Thema nun aber auch systematischer begegnet werden. So z.B. mit dem [similARiTy-Tool](https://github.com/dfk-paris/similARiTy), welches auf Grundlage von [percepual hashing](https://en.wikipedia.org/wiki/Perceptual_hashing) und [BK-tree](https://en.wikipedia.org/wiki/BK-tree) zwei Konvolute von digitalen Bildern miteinander vergleicht. Dazu wird zunächst je zu vergleichendem Verzeichnis ein json-File erzeugt, die dann miteinander verglichen werden. Voraussetzungen der Nutzung dieses command-line-Werkzeugs sind [python](https://www.python.org/) und [imagemagick](https://www.imagemagick.org/).

![Ergebnis des Bildvergleichs als HTML-Seite]({{ site.baseurl }}/wp-content/uploads/2019/02/Dyju1f5WwAIeRpJ-1024x634.jpg)

*Ergebnis des Bildvergleichs (output als html-Datei).*
