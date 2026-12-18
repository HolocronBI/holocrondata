---
layout: ../../layouts/BlogPost.astro
title: "Faktentabellen und Dimensionstabellen: Der Kern eines guten Datenmodells"
excerpt: "Ein stabiles Datenmodell braucht klare Strukturen. Wir erklären, wie Fakten- und Dimensionstabellen zusammenwirken und warum diese Aufteilung für verlässliche Reports entscheidend ist."
date: 2026-12-18
tag: Modelle & Reports
readTime: 5
---

## Warum die richtige Struktur alles ist

Ein Unternehmen sammelt täglich Datenmengen an. Verkaufszahlen, Kundeninformationen, Produktdetails, Zeitstempel. Ohne klare Struktur wird aus dieser Sammlung schnell ein Chaos, aus dem sich kaum noch verlässliche Erkenntnisse ziehen lassen. Wir sehen in der Praxis: Unternehmen, die ihre Daten strukturiert ablegen, treffen bessere Entscheidungen — und zwar schneller.

Der Schlüssel liegt in einem durchdachten Datenmodell. Und das Fundament eines solchen Modells bilden zwei zentrale Bausteine: Faktentabellen und Dimensionstabellen. Diese beiden Komponenten arbeiten zusammen wie zwei Seiten einer Medaille. Verstehen Unternehmen dieses Zusammenspiel, öffnet sich der Weg zu Reports, die tatsächlich helfen.

## Faktentabellen: Die Handlungen und Ereignisse

Stellen wir uns ein E-Commerce-Unternehmen vor. Jedes Mal, wenn ein Kunde einen Artikel kauft, passiert etwas Wichtiges: Ein Verkauf findet statt. Dieser Verkauf hat Eigenschaften — eine Menge, einen Preis, ein Datum, einen Kunden. Genau solche Ereignisse landen in Faktentabellen.

Faktentabellen speichern also die messbaren, numerischen Kernereignisse eines Unternehmens. Das können Verkäufe sein, aber auch Website-Klicks, Support-Tickets, Bestellmengen oder Produktionsausfallzeiten. Der Name ist Programm: Sie speichern die Fakten, die zählbar sind.

In einer Faktentabelle finden sich typischerweise die Werte selbst — etwa der Umsatz einer Bestellung oder die Anzahl verkaufter Einheiten — sowie Referenzen zu anderen Informationen. Diese Referenzen sind Schlüsselnummern, die auf die Dimensionstabellen verweisen. Die Faktentabelle selbst bleibt dadurch fokussiert und schlank: Sie speichert keine redundanten Wiederholungen von Kundennamen oder Produktbeschreibungen. Sie behält nur die Zahlen und die Links.

Wer Faktentabellen richtig nutzt, schafft damit die Grundlage für ein System, das wächst, ohne zu ersticken. Die Datenmengen bleiben überschaubar, und die Abfragen bleiben schnell.

## Dimensionstabellen: Der Kontext und die Eigenschaften

Nun zurück zu unserem E-Commerce-Beispiel. Die Faktentabelle sagt: "Am 15. Januar wurde eine Bestellung mit 3 Einheiten zu einem Gesamtpreis von 89,99 Euro aufgegeben." Aber wer war der Kunde? In welcher Stadt lebt er? Welches Produkt wurde gekauft? Wie kategorisiert sich das Produkt?

Hier betreten wir das Reich der Dimensionstabellen. Sie beantworten die Fragen, die um die Fakten herumkreisen. Dimensionstabellen sind die Nachschlagewerke des Datenmodells.

Eine Kundendimension könnte Name, Adresse, Registrierungsdatum und Kundentyp enthalten. Eine Produktdimension speichert Produktname, Kategorie, Lieferant und Größe. Eine Zeitdimension zerlegt ein Datum in Jahr, Monat, Woche und Wochentag — was bei der späteren Analyse unglaublich praktisch ist.

Dimensionstabellen ändern sich normalerweise langsamer als die Fakten. Ein neuer Kunde kommt hinzu, oder eine Produktkategorie wird umbenannt — aber nicht täglich tausendfach. Das ist ein wichtiger Unterschied. Während Faktentabellen täglich anschwellen, bleiben Dimensionen relativ stabil.

## Wie sie zusammenwirken: Das Sternschema

Wir nennen diese Anordnung oft das Sternschema. Im Mittelpunkt sitzt die Faktentabelle, und um sie herum gruppieren sich die Dimensionstabellen wie Zacken eines Sterns. Jede Dimension verbindet sich über einen eindeutigen Schlüssel mit der Faktentabelle.

Dieser Aufbau ist nicht zufällig gewählt. Er macht es möglich, Fragen wie diese elegant zu beantworten: "Wie viel Umsatz haben wir in Q3 in der Region Süd erzielt, gruppiert nach Produktkategorie?" Die Abfrage nutzt die Zahlenwerte aus der Faktentabelle, kombiniert sie aber mit Informationen aus der Zeit- und Regionsdimension sowie der Produktdimension.

Ohne diese klare Struktur würde man auf eine Tabelle treffen, in der alles durcheinander liegt — Zahlenwerte neben Texten, wiederholte Kundendetails, aufgeschwollene Datenmengen. Solche Tabellen sind langsam, fehleranfällig und schwer zu warten.

## Ein praktisches Problem: Redundanz und Konsistenz

Stellen wir uns vor, ein Unternehmen speichert in jeder Verkaufstranssaktion den vollständigen Kundennamen, die Adresse und die Kategorie ab. Was passiert, wenn dieser Kunde umzieht? Die Adresse muss in Hunderten oder Tausenden von Datensätzen aktualisiert werden. Die Wahrscheinlichkeit von Inkonsistenzen wächst mit jedem Mal.

Mit Dimensionstabellen geschieht das anders. Der Kundendatensatz wird an einer Stelle aktualisiert — in der Kundendimension. Alle Verkaufstransaktionen verweisen auf diese eine Stelle und bekommen dadurch automatisch die aktuelle Information. Eine Änderung, sichere Daten, keine Brüche.

Auch die Performance spielt eine Rolle. Faktentabellen können gigantisch werden — Millionen von Einträgen pro Jahr sind normal. Dimensionstabellen bleiben überschaubar — oft nur Tausende von Zeilen. Datenbankabfragen auf diese kleineren Tabellen sind blitzschnell.

## Worauf Unternehmen achten sollten

Wer ein Datenmodell aufbaut, sollte bewusst entscheiden: Was ist eine Tatsache, die ich messen will? Das sind die Kandidaten für die Faktentabelle. Was ist der Kontext, die beschreibende Information? Das gehört in Dimensionen.

Es geht auch nicht darum, alles zu zergliedern. Eine zu fragmentierte Struktur mit zu vielen, zu dünnen Tabellen wird schwer zu handhaben. Balance ist wichtig: Ausreichend Trennung für Klarheit und Wartbarkeit, nicht so viel, dass die Komplexität überhandnimmt.

Auch die Zeit ist eine Dimension, die oft vergessen wird. Ein explizites Zeitmodell macht Trends sichtbar, ermöglicht Vergleiche zwischen Perioden und beantwortet Fragen nach Saisonalität.

## Das Fundament für bessere Entscheidungen

Unterschätzen Sie nicht die Kraft einer klaren Struktur. Unternehmen, die ihre Daten in gut durchdachte Fakten- und Dimensionstabellen aufteilen, gewinnen Tempo bei der Berichterstattung. Sie können neue Fragen schneller beantworten. Die Zahlen werden konsistenter. Und die Mitarbeitenden verstehen die Daten, weil die Logik dahinter sichtbar ist.

Es ist kein technisches Schachspiel — es ist handwerklich solide Arbeit, die sich auszahlt. Ein gutes Datenmodell braucht Zeit und Überlegung am Anfang. Aber dann trägt es das Unternehmen über Jahre.

Wenn Sie derzeit mit chaotischen Datenstrukturen kämpfen oder eine neue Analyselandschaft aufbauen möchten: Das ist der richtige Zeitpunkt, diese Grundlagen ernst zu nehmen. Wir unterstützen Sie gerne dabei, ein Modell zu entwickeln, das zu Ihren Fragen passt und mit Ihren Daten wächst.

[Lassen Sie uns über Ihr Datenmodell sprechen](/kontakt) — wir helfen Ihnen, die richtige Struktur zu finden.