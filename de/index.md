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
Der Name Daruma geht auf die japanische Daruma-Figur (だるま) zurück. Einem verbreiteten Brauch zufolge malt man beim Fassen eines Wunsches das erste Auge aus. Geht der Wunsch in Erfüllung, malt man das zweite aus. [Japanische Fremdenverkehrszentrale](https://www.japan.travel/en/sg/story/daruma-history-maebashi-hatsuichi/)

Das erste Auge unseres Darumas steht für den Wunsch nach einer komfortablen Unix-Umgebung auf macOS. Solange wir Daruma weiterentwickeln, verfolgen wir diesen Wunsch weiter. Mit jeder Änderung stellt sich neu, wie Daruma den Alltag angenehmer machen kann.

Das zweite Auge bekommt unser Daruma erst, wenn das Projekt eines Tages in Rente geht.
{% endcapture %}
{% include mascot.html story=mascot_story alt="Darumas Maskottchen mit weißer Kapuze, einer Apfelpupille im roten Auge, einem freien Auge und einem Ohrring in Form des Terminalprompts." %}

## Entwicklungsstand

Daruma befindet sich im Aufbau. Zuerst entsteht eine eigene Umgebung, in
der Daruma seine Pakete bauen, testen und verwalten kann. Der Fortschritt
ist im [Quellrepository](https://github.com/Nijida-Studio/Daruma-Project/issues)
nachvollziehbar.
