# coneda.net als statische Website

Die Website von ConedaKOR, gebaut mit [Jekyll](https://jekyllrb.com/) für GitHub Pages. Sie enthält alle Inhalte der bisherigen WordPress-Seite: 41 Beiträge (2009–2021), die Seiten Referenzen, Impressum und Datenschutz, eine neue Startseite auf Deutsch und Englisch sowie alle Bilder und Videos, die in den Beiträgen vorkommen.

Es gibt keine Datenbank, keinen Login, kein PHP, keine Cookies und kein Tracking. Schriften, Bilder und Videos liegen im Repository; die Seite lädt nichts von fremden Servern.

## Veröffentlichen mit GitHub Desktop

1. Diesen Ordner nach `Dokumente/GitHub/` legen.
2. In GitHub Desktop: **File → Add Local Repository…**, den Ordner wählen und „create a repository“ bestätigen. Danach **Publish repository**.
3. Auf github.com im Repository: **Settings → Pages**. Unter „Build and deployment“ **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, speichern. GitHub baut die Seite dann bei jedem Push selbst.

### Testen vor dem Umzug

Die Seite ist zunächst unter `https://<konto>.github.io/<repository>/` erreichbar. Damit dort alle Links stimmen, in `_config.yml` vorübergehend setzen:

```yaml
baseurl: "/<repository>"
```

Liegt das Repository in der Organisation `coneda` und heißt `coneda.github.io`, ist das nicht nötig.

### Umzug auf coneda.net

1. In **Settings → Pages** bei „Custom domain“ `coneda.net` eintragen. GitHub legt dabei die Datei `CNAME` an.
2. Beim Domain-Anbieter die DNS-Einträge so setzen, wie es die [Anleitung von GitHub](https://docs.github.com/de/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) beschreibt.
3. Sobald das Zertifikat da ist, **Enforce HTTPS** einschalten.
4. In `_config.yml` wieder `baseurl: ""` setzen.

Die Adressen der Beiträge sind dieselben wie bisher (`coneda.net/<titel>/`), ebenso die Pfade der Bilder (`/wp-content/uploads/…`). Alte Links bleiben damit gültig. `/category/aktuelles/` und `/conedakor-3/` leiten auf die neuen Seiten weiter.

## Inhalte bearbeiten

| Was | Wo |
| --- | --- |
| Startseite | `index.md` (Deutsch), `en/index.md` (Englisch) |
| Beiträge | `_posts/JJJJ-MM-TT-titel.md` |
| Referenzen, Impressum, Datenschutz | `referenzen.md`, `impressum.md`, `datenschutz.md` |
| Menü | `_data/navigation.yml` |
| Gestaltung | `assets/css/style.css`, `_layouts/`, `_includes/` |
| Bilder und Videos | `wp-content/uploads/` |

Ein neuer Beitrag ist eine neue Datei in `_posts/`, zum Beispiel `2026-12-20-conedakor-5-1.md`:

```markdown
---
title: "ConedaKOR 5.1 ist erschienen"
date: 2026-12-20 10:00:00 +0100
author: "Thorsten Wübbena"
permalink: /conedakor-5-1/
description: "Ein Satz für die Übersicht der Neuigkeiten."
---

Der Text in Markdown. Bilder so einbinden:
![Beschreibung des Bildes]({{ site.baseurl }}/wp-content/uploads/2026/12/bild.png)
```

Videos bitte vorher verkleinern (Ziel: unter 50 MB je Datei). GitHub nimmt keine Dateien über 100 MB an.

## Vorschau auf dem eigenen Rechner (optional)

Mit installiertem Ruby:

```sh
bundle install
bundle exec jekyll serve
```

Dann ist die Seite unter <http://localhost:4000> zu sehen.

## Vor dem Umzug noch offen

- Postanschrift in Impressum und Datenschutzerklärung ergänzen (Markierungen `TODO` in beiden Dateien).
- Datenschutzerklärung rechtlich prüfen lassen; der Abschnitt zu GitHub Pages ist neu.
- Die Zahlen aus Frankfurt auf der Startseite prüfen und mit Datum versehen.
- Zwei Beiträge von 2011 hatten Bilder von fremden Websites eingebunden („Gründerpreis MediaAward“, „CeBIT 2011“). Diese Bilder fehlen jetzt.
- YouTube- und Vimeo-Videos sind keine Einbettungen mehr, sondern Links. So lädt die Seite nichts von diesen Diensten.

## Lizenz

ConedaKOR selbst steht unter der AGPL-3.0. Abbildungen auf dieser Website stehen, soweit nicht anders angegeben, unter CC BY-SA 3.0 DE.
