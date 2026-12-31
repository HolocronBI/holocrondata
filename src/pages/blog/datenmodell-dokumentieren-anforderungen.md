---
layout: ../../layouts/BlogPost.astro
title: "Datenmodell dokumentieren: Was rein muss, damit andere damit arbeiten können"
excerpt: "Eine gute Dokumentation des Datenmodells ist das Fundament für funktionierende BI. Wir zeigen, welche Informationen rein müssen, damit Kolleginnen und Kollegen wirklich damit arbeiten können."
date: 2026-12-31
tag: Modelle & Reports
readTime: 5
---

## Das Problem fehlender Dokumentation

Wer kennt das nicht: Jemand aus dem Team hat vor Monaten ein Datenmodell aufgebaut. Die Anforderungen waren klar, die Tabellen sinnvoll benannt, die Berechnungen nachvollziehbar. Doch jetzt sollen neue Reports entstehen, und plötzlich tauchen Fragen auf. Was bedeutet dieses Feld wirklich? Welche Quelle hat Vorrang, wenn Werte nicht übereinstimmen? Warum ist diese Dimension mit dieser Faktentabelle verknüpft, und nicht mit jener?

Ohne dokumentiertes Wissen entsteht Abhängigkeit. Die eine Person, die das Modell kennt, wird zur unverzichtbaren Flaschenhals. Neue Kolleginnen und Kollegen brauchen Wochen, um produktiv zu werden. Und mit jeder Änderung am Modell wächst das Risiko, dass Fehler unbemerkt bleiben.

Wir wissen: In vielen Unternehmen wird Dokumentation als lästig wahrgenommen — als Zusatzaufwand ohne unmittelbaren Nutzen. Die Realität ist das Gegenteil. Eine strukturierte Dokumentation ist die Grundlage dafür, dass ein Datenmodell nicht eine Blackbox bleibt, sondern zum gemeinsamen Werkzeug wird.

## Was rein muss: Die Ebenen der Dokumentation

Es geht nicht darum, alles aufzuschreiben. Es geht darum, die richtigen Dinge aufzuschreiben — aus der Perspektive dessen, der mit dem Modell arbeiten soll.

### 1. Das Ziel und der Kontext des Modells

Bevor jemand die erste Tabelle anschaut, muss klar sein, wozu dieses Modell existiert. Welche Fragen soll es beantworten? Welche Geschäftsprozesse abbilden? Wer sind die Nutzer?

Ein Beispiel: Das Modell soll die Vertriebstätigkeit abbilden — Bestellungen, Kundenverläufe, Produktmixe. Es richtet sich an Verkäuferinnen und Verkäufer, Kundenmanager und die Geschäftsleitung. Das ist das Versprechen des Modells. Jeder, der es öffnet, versteht sofort, ob er hier die richtige Anlaufstelle hat.

### 2. Die Tabellen-Übersicht

Wir empfehlen, eine klare Liste aller Tabellen zu schaffen: Welche sind Faktentabellen, welche sind Dimensionen? Was wird gemessen, was beschreibt den Kontext?

Für jede Tabelle sollte dokumentiert sein, wann sie aktualisiert wird, aus welcher Quelle die Daten kommen und ob es zeitliche Verzögerungen gibt. Ein Beispiel: Die Tabelle "Bestellungen" wird täglich nachts aus dem ERP-System importiert, die Daten sind daher bis 06:00 Uhr aktuell. Die Rechnungsdaten werden monatlich konsolidiert und sind mit 5 Tagen Verzögerung verfügbar.

### 3. Felddefinitionen mit Geschäftslogik

Hier passieren die meisten Missverständnisse: Was bedeutet ein Feld wirklich? Ein einfaches Beispiel ist der Begriff "Kunde". Bezieht sich das auf die Rechnungsadresse? Die operative Stelle? Das Konzernunternehmen? Je nach Kontext können das völlig unterschiedliche Zahlen sein.

Für jedes wichtige Feld sollte dokumentiert sein: Was wird gemessen? Welche Einheit? Gibt es Filter oder Ausschlüsse? Ein Feld "Umsatz" könnte zum Beispiel Brutto- oder Nettowert sein, Rechnungswert oder Zahlungswert, und es könnte Retouren enthalten oder nicht.

Auch Besonderheiten sollten hier rein: Welche Werte sind möglich? Gibt es Codes, deren Bedeutung erklärungsbedürftig ist? Was bedeutet es, wenn ein Feld leer ist — Fehlende Daten oder bewusster Wert?

### 4. Berechnungen und abgeleitete Felder

Es ist ein großer Unterschied, ob ein Feld direkt aus der Quelle kommt oder ob es berechnet wurde. Berechnete Felder sind der Ort, wo Fehler entstehen — weil sie Annahmen codieren, die manchmal falsch sind.

Für jedes berechnete Feld muss die Logik dokumentiert sein. Wie entsteht der Wert? Welche Fälle sind berücksichtigt? Gibt es Grenzfälle, die zu unerwarteten Ergebnissen führen? Ein Beispiel: Ein Deckungsbeitrag wird berechnet als Umsatz minus Kosten. Aber welcher Umsatz — mit oder ohne Rabatte? Welche Kosten — nur Material? Welche Kalkulationssätze werden verwendet? Diese Fragen müssen beantwortet sein, nicht im E-Mail-Verkehr, sondern in der Dokumentation.

### 5. Beziehungen und Filter

Wir erleben häufig Situationen, in denen Zahlen nicht stimmen, weil unklar ist, wie Tabellen miteinander verknüpft sind. Warum führt ein bestimmtes Feld in Tabelle A zu keinen Ergebnissen in Tabelle B? Weil ein innerer Join verwendet wird und nicht alle Kombinationen vorkommen.

Die Dokumentation sollte die wichtigsten Beziehungen erklären: Welche Dimensionen sind zu welcher Faktentabelle verbunden? Welche Konsequenzen hat das für die Ergebnisse? Wenn es Filter gibt — auf Ebenen, auf Datumsbereiche, auf bestimmte Sparten — sollten diese explizit aufgelistet sein.

### 6. Häufige Fallstricke

Auch das sollte dokumentiert sein: Wo lauern typischerweise Fehler? Ein Beispiel: "Die Produktklassifikation wurde im März umgestellt. Bei Vergleichen über den März hinweg muss manuell reclassifiziert werden." Oder: "Einige Regionen liefern ihre Daten mit 2-3 Tagen Verzögerung. Tagesberichte sollten immer mit einem Hinweis versehen sein."

Solche Informationen verhindern, dass Falschaussagen entstehen.

## Das richtige Format wählen

Die Form ist weniger wichtig als der Inhalt. Ein Markdown-Dokument im Wiki, eine Seite in einem Konfluence-System, sogar eine strukturierte Excel-Datei — alles kann funktionieren. Wichtig ist nur, dass es zentral zugänglich ist und mit dem Modell verknüpft sein kann.

Wir empfehlen, die Dokumentation nicht im BI-Tool selbst zu verstecken, sondern öffentlich zugreifbar zu machen. Das erhöht die Chance, dass sie tatsächlich gelesen wird.

## Wartung und Aktualität

Dokumentation veraltet schnell. Daher ist es sinnvoll, die Dokumentation als Teil der Modell-Verwaltung zu sehen — nicht als separates Projekt. Wenn das Modell ändert, ändert sich auch die Dokumentation. Das muss in die Prozesse eingebaut sein.

Es hilft, die Dokumentation regelmäßig zu überprüfen. Jedes Halbjahr eine kurze Durchsicht — Was hat sich geändert? Was ist obsolet? Wo fehlen Informationen, die wir aus Nachfragen gelernt haben?

## Fazit

Ein dokumentiertes Datenmodell ist kein Luxus. Es ist der Unterschied zwischen einem Modell, das wirklich genutzt wird, und einem, das unverzichtbare Einzelne schafft. Es spart Zeit, reduziert Fehler und macht Daten zu einem echten Gemeingut im Unternehmen.

Wenn Sie unsicher sind, wo Sie bei der Dokumentation Ihrer Modelle anfangen sollen — sprechen Sie mit uns. Wir helfen dabei, die richtige Balance zu finden zwischen Gründlichkeit und Praktikabilität.

[Kontakt aufnehmen](/kontakt)