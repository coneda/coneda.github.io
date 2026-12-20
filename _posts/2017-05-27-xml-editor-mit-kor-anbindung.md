---
layout: post
title: "XML Editor connected to ConedaKOR"
date: 2017-05-27 20:44:31 +0200
author: "Moritz Schepp"
categories: ["Aktuelles"]
tags: ["API", "XML"]
permalink: /xml-editor-mit-kor-anbindung/
description: "Sometimes, you’d like to enrich XML documents with entities while referencing an external database. We played around with ACE a bit to create an online XML editor. We believe the …"
veraltet: "Die Online-Demo des XML-Editors ist nicht mehr verfügbar."
---

Sometimes, you’d like to enrich XML documents with entities while referencing an external database. We played around with ACE a bit to create an online XML editor. We believe the approach has great potential, but see for yourself (the online demo is no longer available):

To see the magic, use type any word anywhere and hit `ctrl-space`. That should bring up a drop down menu with various choices. Selecting one will insert an XML tag referencing the entry. Try „darwin“, for example.

This has been built on top of the existing ConedaKOR API as it is available at <https://kor.uni-frankfurt.de>.
