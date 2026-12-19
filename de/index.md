---
layout: nijida-home
title: Daruma
kicker: Unix-Werkzeuge für macOS
hero_text: Daruma bringt Unix-Werkzeuge und Bibliotheken auf Macs mit Apple Silicon. Die Programme laufen in der gewohnten Shell. Daruma verwaltet seine Pakete mit RPM und führt eine eigene Paketdatenbank.
hero_actions:
  - label: Quellcode auf GitHub
    url: https://github.com/Nijida-Studio/Daruma-Project
    primary: true
lang: de
nav_id: projects
local_nav_id: overview
permalink: /de/
translations: { de: /de/, en: /en/, ja: /ja/ }
---

## In macOS integriert

Daruma soll sich wie ein natürlicher Teil des Macs anfühlen. Programme lassen
sich genauso aus dem Terminal, aus Skripten und aus Build-Abläufen aufrufen
wie andere Unix-Werkzeuge. Daruma verwaltet die eigene Software und
Konfiguration und lässt Apple-verwaltete Dateien unberührt.

## Name und Maskottchen
{: #name-and-mascot}

{% capture mascot_story %}
Unser Maskottchen **Mirai Yuki** ist ein Daruma (だるま), eine traditionelle japanische Glücksfigur, der unser Projekt seinen Namen verdankt. [Nach japanischem Brauch](https://www.japan.travel/en/sg/story/daruma-history-maebashi-hatsuichi/) malt man einem Daruma das erste Auge aus, wenn man sich etwas wünscht. Geht der Wunsch in Erfüllung, malt man das zweite aus.

*Mirai* (未来) bedeutet „Zukunft“ und steht für das, was wir mit Daruma noch vorhaben. *Yuki* (雪) bedeutet „Schnee“ und erinnert an ihr weißes Haar und ihre weiße Kapuze.

Mit Mirai Yukis erstem Auge verbinden wir den Wunsch nach einer komfortablen Unix-Umgebung auf macOS. Solange wir Daruma weiterentwickeln, finden wir immer wieder neue Wege, die tägliche Arbeit auf dem Mac angenehmer zu machen.

Ihr zweites Auge bekommt Mirai Yuki deshalb erst, wenn das Projekt eines Tages in Rente geht.
{% endcapture %}
{% include mascot.html story=mascot_story alt="Darumas Maskottchen Mirai Yuki mit weißer Kapuze, einer Apfelpupille im roten Auge, einem freien Auge und einem Ohrring in Form des Terminalprompts." %}

## Entwicklungsstand

Daruma befindet sich im Aufbau. Zuerst entsteht eine eigene Umgebung, in
der Daruma seine Pakete bauen, testen und verwalten kann. Der Fortschritt
ist im [Quellrepository](https://github.com/Nijida-Studio/Daruma-Project/issues)
nachvollziehbar.
