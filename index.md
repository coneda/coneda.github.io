---
layout: home
title: ConedaKOR – Die graphbasierte Datenbank für Sammlungen
ueberschrift: Die graphbasierte Datenbank für Sammlungen
lead: ConedaKOR ist ein webbasiertes Datenbanksystem für die Verwaltung und Präsentation von Objektsammlungen in den bildbasierten Kultur- und Geisteswissenschaften. Abbildungen, Videos, PDFs, Personen, Orte und Werke werden als Entitäten in einem Graphen gespeichert und über Beziehungen verknüpft. So lassen sich Zusammenhänge erkunden, statt sie in Listen nachzupflegen.
aktionen:
  - text: Mit Docker ausprobieren
    url: https://github.com/coneda/kor/blob/master/docs/docker.md
  - text: Beispiel ansehen
    url: https://classicmayan.kor.de.dariah.eu/
redirect_from:
  - /conedakor-3/
uebersetzung: /en/
---

<section markdown="1">

## Was ConedaKOR kann

- Medien aller Art hochladen; Bilder und Videos werden automatisch fürs Web aufbereitet
- ein eigenes Datenmodell festlegen: welche Entitäten über welche Beziehungen verbunden werden, auch auf Basis von Erlangen CRM
- Volltextsuche, Wikidata-Anbindung, REST-API und OAI-PMH-Schnittstelle
- feingranulare Rechte für Nutzergruppen und Sammlungen
- Import und Export über Excel

</section>

<section markdown="1">

## So sieht ConedaKOR aus

<figure class="bildschirmfoto">
  <a href="{{ '/assets/img/conedakor-5-1-de.webp' | relative_url }}">
    <picture>
      <source media="(max-width: 40rem)" srcset="{{ '/assets/img/conedakor-5-1-de-ausschnitt.webp' | relative_url }}" width="480" height="420">
      <img src="{{ '/assets/img/conedakor-5-1-de.webp' | relative_url }}" width="1153" height="953" loading="lazy" alt="Bildschirmfoto von ConedaKOR 5.1.0: links die Angaben zu einem Maya-Monument, darunter seine Beziehungen zu Ort, Sammlung, Herkunft und Person, rechts drei verknüpfte Fotos.">
    </picture>
  </a>
  <figcaption>Ein Werk und seine Beziehungen im <a href="https://classicmayan.kor.de.dariah.eu/">Maya Image Archive</a>, das ConedaKOR 5.1.0 einsetzt; hier mit deutscher Oberfläche, die Daten sind auf Englisch erfasst. Fotos: Karl Herbert Mayer (1978, 1980), <a href="https://creativecommons.org/licenses/by/4.0/deed.de">CC BY 4.0</a>, veröffentlicht im Maya Image Archive: <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1978_F46_R02_06">KHM_1978_F46_R02_06</a>, <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1980_F70_R01_00">KHM_1980_F70_R01_00</a>, <a href="https://classicmayan.kor.de.dariah.eu/resolve/KHM_1980_F70_R01_01">KHM_1980_F70_R01_01</a></figcaption>
</figure>

</section>

<section markdown="1">

## Offen und aktiv weiterentwickelt

ConedaKOR ist freie Software unter der AGPL-3.0. Quellcode, Dokumentation und alle Versionen liegen auf [GitHub](https://github.com/coneda/kor). Die aktuelle Version {{ site.data.version.nummer }} ist im {{ site.data.version.datum_de }} erschienen; was sich geändert hat, steht [in den Neuigkeiten]({{ site.data.version.beitrag | relative_url }}) und im [Changelog](https://github.com/coneda/kor/blob/master/CHANGELOG.md).

</section>

<section markdown="1">

## Wer ConedaKOR nutzt

Hochschulinstitute, Forschungseinrichtungen und Archive, darunter das Kunstgeschichtliche Institut der Goethe-Universität Frankfurt mit einer [Installation](https://kor.uni-frankfurt.de/) von rund 350.000 Entitäten und rund 1.000 Nutzenden.

[Alle Referenzen]({{ '/referenzen/' | relative_url }})

</section>

<section markdown="1">

## Loslegen und Hilfe

- [Dokumentation](https://github.com/coneda/kor/blob/master/docs/overview.md) mit Docker-Schnellstart
- Videoanleitungen auf YouTube:
  - [ConedaKOR mit Docker installieren](https://www.youtube.com/watch?v=S7HrlhOMVkc)
  - [ConedaKOR auf Debian 11 installieren](https://www.youtube.com/watch?v=ejQngJ2Zp-Y)
  - [Entitätstypen, Entitäten und Relationen anlegen](https://www.youtube.com/watch?v=vAR8FjORVzg)
  - [Felder und Generatoren anlegen](https://www.youtube.com/watch?v=801feeJ3Zuc)
  - [Eine UI-Komponente mit ConedaKOR als Backend schreiben](https://www.youtube.com/watch?v=0dWDk4LCl4I)
- Fehler melden und Funktionen vorschlagen: [GitHub Issues](https://github.com/coneda/kor/issues)
- Kommerziellen Support bietet die [Wendig OÜ](https://wendig.io) an.

</section>

<div class="hinweis" markdown="1">
Die Coneda UG wurde zum 31. Oktober 2020 aufgelöst. ConedaKOR wird seitdem als Open-Source-Projekt dezentral weiterentwickelt. [Mehr dazu]({{ '/ende-der-coneda-ug-fortleben-von-conedakor/' | relative_url }})
</div>
