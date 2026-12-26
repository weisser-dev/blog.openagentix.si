---
ref: continuing-an-orphaned-project-with-agents
lang: de
title: "Ein verwaistes Open-Source-Projekt mit Agenten weiterführen und die Entscheidungen behalten"
description: "Wie Agenten mir geholfen haben, kinesis zu übernehmen, eine Mac-App für das Meta Neural Band: Forks prüfen, Issues sichten, die Oberfläche übersetzen. Mergen, Posten und Testen blieb bei einem Menschen."
date: 2026-12-29T07:00:00+01:00
author: "Erik Weisser"
tags: [wearables, agents, open-source]
---

![Vorschau von Sprechernotizen im Glas einer smarten Brille, darunter die aktuelle Folie und Buttons zum Ausprobieren der Gesten](/images/blog/continuing-an-orphaned-project-with-agents-1.png)

*Die interaktive Brillen-Vorschau auf der Projektseite von kinesis-v2. Sie ist ein Prototyp und lief noch nicht auf einer echten Brille.*

Open Source scheitert oft leise: Ein nützliches Projekt bewegt sich nicht mehr. Pull Requests warten, Issues sammeln dieselbe Frage, und Forks beheben jeweils ein Stück davon für sich. So ging es mir mit [kinesis](https://github.com/callbacked/kinesis), einer Mac-App von callbacked und Alex, die Gesten am Meta Neural Band, einem EMG-Armband, in Mac-Steuerung übersetzt. Der letzte Commit ist vom 1. Oktober 2026, und mit der neueren Firmware meines Bands koppelte die App nicht.

Ich habe sie als [kinesis-v2](https://github.com/weisser-dev/kinesis-v2) weitergeführt. Der größte Teil der Arbeit lief mit Coding-Agenten. In diesem Beitrag geht es darum, wo sie geholfen haben und wo ich sie nicht habe entscheiden lassen.

## Was die Agenten gemacht haben

Ein Projekt zu übernehmen heißt vor allem lesen. Dort waren Agenten für mich der deutlichste Gewinn (Meinung):

- **Forks.** Von 20 Forks hatten fünf eigene Commits. Ein Agent hat jeden Kandidaten geklont, seine Commits auf den aktuellen Code übertragen, gebaut, die Tests laufen lassen und berichtet, was sich anwenden ließ, was kollidierte und warum. Drei Forks kamen hinein: aufgenommene Tastenkürzel und Halten wie bei Push-to-Talk, eine Suche der Handschrift-Einstellungen des Bands per Name sowie die Aktionen Zurück, Vorwärts und Scrollen (gebaut). Ein Linux-Port und ein Fork, der nur CI enthält, nicht.
- **Issues.** Ein weiterer Agent hat die vier offenen Issues gegen den Code gelesen und Antworten vorgeschlagen, jeweils mit dem, was behoben ist und was nicht am Gerät geprüft ist.
- **Übersetzung.** Vier Agenten haben die Oberfläche parallel ins Deutsche, Spanische, Russische und Chinesische übersetzt, und ein Skript hat geprüft, dass jeder Platzhalter erhalten blieb (gebaut). Die App folgt der Sprache des Mac (gebaut).

## Was bei mir blieb

Die Agenten konnten vorschlagen; ein paar Dinge durften sie nicht allein:

- **Auf fremden Repositories posten.** Kommentare auf die ursprünglichen Pull Requests und Issues gingen erst raus, als ich darum gebeten hatte, und für die Pull Requests habe ich den Wortlaut gewählt. Jeder sagt, wo die Arbeit weiterlebt und was geprüft ist, mehr nicht.
- **Code von anderen übernehmen.** Ein sauber angewendeter Commit ist noch keine Entscheidung zum Mergen. Welche Forks hineinkommen, habe ich entschieden, und ihre Autorinnen und Autoren bleiben in der Commit-Historie und in den Credits.
- **Sagen, dass etwas fertig ist.** Der Handschrift-Fix ist gemergt und durch Tests abgedeckt, aber nicht auf jedem Band bestätigt, und genau so steht es in den Kommentaren. Ob die Folien beim Wischen wirklich weiterspringen, konnte nur das Band an meinem Handgelenk beantworten.

Ich halte diese Aufteilung für wichtiger als die Geschwindigkeit (Meinung). Ein Agent, der 20 Forks in ein paar Minuten liest, ist nützlich. Ein Agent, der ungefragt unter meinem Namen auf 20 Repositories postet, ist nichts, was ich will.

## Wo Wearables ins Spiel kommen

Die Funktion, die ich wollte, war Präsentieren ohne Presenter. kinesis-v2 legt Wischgesten als einfache Pfeiltasten auf nächste und vorherige Folie und funktioniert damit in PowerPoint, Keynote, PDF-Viewern und HTML-Präsentationen (gebaut). Die andere Hälfte eines Presenters sind die Sprechernotizen. Laut Meta bekommen Web Apps für die Ray-Ban Display Richtungseingaben vom Touchpad und, wenn vorhanden, vom Neural Band als Pfeiltasten; das reicht für eine Notizansicht, die den Folien folgt. [Meta: Input and navigation](https://wearables.developer.meta.com/docs/develop/webapps/build/input-and-navigation) Die Vorschau oben zeigt diese Idee; eine Version auf echter Brille ist geplant.

Eine Grenze übersieht man leicht: Beim Koppeln mit kinesis wird der Mac Besitzer des Bands. Das Band löst sich von der Brille, bis es wieder mit ihr gekoppelt wird (gebaut, auf der [Projektseite](https://weisser-dev.github.io/kinesis-v2/#install) beschrieben). Das Band gleichzeitig für Folien am Mac und Notizen in der Brille zu nutzen, geht heute nicht.

## Ausprobieren

kinesis-v2 ist ein unabhängiges Open-Source-Projekt unter der MIT-Lizenz und nicht mit Meta verbunden. Jeder Push auf den Hauptbranch wird gebaut und veröffentlicht (gebaut), und die [Projektseite](https://weisser-dev.github.io/kinesis-v2/) zeigt die Brillen-Vorschau. OpenAgentix ist eine Sammlung privater, nicht kommerzieller Open-Source-Experimente von [weisser-dev](https://github.com/weisser-dev).

## Quellen

- kinesis, [ursprüngliches Repository](https://github.com/callbacked/kinesis), callbacked, abgerufen am 26. Dezember 2026.
- kinesis-v2, [Repository und README](https://github.com/weisser-dev/kinesis-v2#readme) und [Projektseite](https://weisser-dev.github.io/kinesis-v2/), weisser-dev, abgerufen am 26. Dezember 2026.
- Meta, [Web Apps for Meta Ray-Ban Display: Input and navigation](https://wearables.developer.meta.com/docs/develop/webapps/build/input-and-navigation), Entwicklerdokumentation, abgerufen am 26. Dezember 2026.
