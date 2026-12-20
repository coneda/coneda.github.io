---
layout: post
title: "Unit- und Acceptance-Tests bei der Arbeit!"
date: 2018-07-05 23:49:40 +0200
author: "Thorsten Wübbena"
categories: ["Aktuelles"]
tags: ["Installation", "Test"]
permalink: /unit-und-acceptance-tests-bei-der-arbeit/
description: "Im Zusammenhang mit der Erstellung eines „Steckbriefs“ zu ConedaKOR, der im Rahmen eines Rundgesprächs zum Projekt „Kulturerbe als Linked Open Data. Pilotprojekt für den Census“ …"
---

Im Zusammenhang mit der Erstellung eines „Steckbriefs“ zu ConedaKOR, der im Rahmen eines Rundgesprächs zum Projekt „Kulturerbe als Linked Open Data. Pilotprojekt für den Census“ angefertigt werden sollte, hatten wir uns entschlossen, dort auch mal ein paar Worte über die Test-Suite zu verlieren. Und die Quintessenz nun auch hier: ConedaKOR ist eine Ruby on Rails Anwendung mit derzeit etwa 40.000 Codezeilen. Die [Test-Suite](https://travis-ci.org/coneda/kor/builds/392963577) besteht aus 440 Modultests (*unit tests*) und 216 Akzeptanz-Tests (user *acceptance tests*). Dadurch wird bei Bugfixes, neuen Feature-Entwicklungen und vor allem bei Umstrukturierungen die fehlerfreie Funktionalität sichergestellt. Wer sich da Durchlaufen dieser Tests mal genauere ansehen möchte, kann das in den hier bereitgestellten Clips tun.

<video controls preload="metadata" src="{{ site.baseurl }}/wp-content/uploads/2018/07/integration-tests.kor3_.0.mp4">
  <a href="{{ site.baseurl }}/wp-content/uploads/2018/07/integration-tests.kor3_.0.mp4">Video herunterladen</a>
</video>

<video controls preload="metadata" src="{{ site.baseurl }}/wp-content/uploads/2018/07/unit-tests.kor3_.0.mp4">
  <a href="{{ site.baseurl }}/wp-content/uploads/2018/07/unit-tests.kor3_.0.mp4">Video herunterladen</a>
</video>
