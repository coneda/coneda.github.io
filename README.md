# coneda.net als statische Website

Die Website von ConedaKOR, gebaut mit [Jekyll](https://jekyllrb.com/) für GitHub Pages. Sie enthält alle Inhalte der bisherigen WordPress-Seite: die Beiträge seit 2009, die Startseite, Referenzen, Impressum und Datenschutz auf Deutsch und Englisch sowie alle Bilder und Videos, die in den Beiträgen vorkommen.

Es gibt keine Datenbank, keinen Login, kein PHP, keine Cookies und kein Tracking. Schriften, Bilder und Videos liegen im Repository; die Seite lädt nichts von fremden Servern.

## Pflege

- **Neues Release:** `_data/version.yml` anpassen und einen Beitrag unter `_posts` anlegen.
- **Beiträge:** `description` im Kopf ist der Anreißer auf der Seite „Neuigkeiten“ und die Beschreibung für Suchmaschinen, also ein bis zwei vollständige Sätze. Englische Beiträge bekommen `textsprache: en`.
- **Zweisprachige Seiten:** `uebersetzung` nennt die Adresse der anderen Sprachfassung; der Sprachumschalter führt dorthin.
- **Bildschirmfoto auf der Startseite:** `assets/img/conedakor-5-1.webp`, bei einer neuen Version ersetzen.

## Lizenzen

Die Schriften Barlow und Literata stehen unter der SIL Open Font License 1.1, die Lizenztexte liegen in `assets/fonts`. Hinweise zu den Abbildungen stehen im Impressum.
