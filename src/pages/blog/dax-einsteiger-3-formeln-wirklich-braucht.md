---
layout: ../../layouts/BlogPost.astro
title: "DAX für Einsteiger: Die 3 Formeln, die man wirklich braucht"
excerpt: "DAX muss nicht kompliziert sein. Wir zeigen, welche drei Formeln Anfänger beherrschen sollten, um erste sinnvolle Reports zu bauen."
date: 2026-12-17
tag: Modelle & Reports
readTime: 5
---

## DAX – das ist nicht zwingend Hexenwerk

Wer sich das erste Mal mit Power BI oder Analysis Services auseinandersetzt, begegnet unweigerlich DAX. Die Data Analysis Expressions wirken zunächst abschreckend – eine eigene Sprache, eigene Logik, eigene Fallstricke. Aber ehrlich gesagt: Für viele praktische Anforderungen im Mittelstand braucht man gar nicht so viel. Wir sehen immer wieder, dass Entscheider und ihre Teams sich von der Komplexität abschrecken lassen, obwohl sie mit wenigen, gut verstandenen Formeln bereits sehr weit kommen.

Die Realität ist: Wer diese drei grundlegenden Konzepte beherrscht, kann bereits strukturierte Reports bauen, die konkrete Fragen beantworten. Das ist nicht wenig.

## 1. SUMX – die Brücke zwischen Tabellen und Zahlen

Fangen wir mit etwas an, das fast jede Auswertung braucht. Es geht darum, über viele Datensätze hinweg etwas zu addieren – aber nicht einfach stur zusammenzuzählen, sondern mit Bedingungen und Logik dahinter.

Stellen Sie sich vor: Ein Unternehmen verkauft Produkte, und es gibt eine Tabelle mit allen Verkäufen. Jeder Verkauf hat ein Datum, eine Menge, einen Preis und eine Kategorie. Man möchte nun wissen, wie viel Umsatz in einem bestimmten Monat gemacht wurde, aber nur für die Kategorie "Premium". Hier kommt die Idee von SUMX ins Spiel.

Wir können damit sagen: "Gehe durch jede Zeile in meiner Verkaufstabelle, und wenn die Kategorie Premium ist, multipliziere Menge mal Preis. Dann addiere alles zusammen." Das ist nicht nur eine Summe – das ist eine Summe mit Intelligenz dahinter. Man addiert nicht rohe Werte, sondern berechnete Werte.

Why is das wertvoll? Weil sich die meisten Geschäftsfragen nicht beantworten lassen durch einfaches Addieren von Spalten. Sie brauchen Logik: Wenn dies, dann das. Wenn jene Bedingung erfüllt, zähle nur diesen Teil.

## 2. CALCULATE – der Filter-Zauberstab

Jetzt wird es noch praktscher. CALCULATE ist die Formel, die man in jedem Power-BI-Report findet – und deshalb sollte man sie verstehen.

Die Frage, die CALCULATE beantwortet, ist diese: "Wie viel wäre X, wenn ich einen bestimmten Filter anwenden würde?" Oder umgekehrt: "Ich habe einen Kontext (zum Beispiel: der Benutzer schaut sich März an), aber ich möchte die Zahl für Februar sehen."

Ein konkretes Szenario: Ein Controller schaut sich einen Dashboard an, auf dem die aktuelle Verkaufssumme für den Monat November angezeigt wird. Oben daneben soll aber auch die Summe vom November des Vorjahres stehen – zum Vergleichen. Der Bericht filtert bereits alles auf November 2024, aber wir brauchen die Zahlen von November 2023.

Mit CALCULATE können wir sagen: "Berechne die Summe, aber ignoriere die aktuelle Monatsfilterung und nutze stattdessen November 2023." Das ist extrem mächtig, denn es ermöglicht Vergleiche, Benchmarks und Trend-Analysen ohne umständliche workarounds.

Wir empfehlen oft, CALCULATE als das Werkzeug zu verstehen, mit dem man den Kontext eines Reports überschreiben kann. Man arbeitet innerhalb eines bestimmten Datenschnittes (zum Beispiel: nur Vertrieb Nord, nur Q3), aber die eine Kennzahl soll sich anders verhalten.

## 3. IF und einfache logische Strukturen – die Klammern um Entscheidungen

Die dritte Formel ist fast zu einfach, um darüber zu sprechen – aber gerade deswegen wird sie oft falsch gemacht oder gar nicht genutzt.

Es geht um Entscheidungen: "Wenn A, dann B, sonst C." Das ist nicht exotisch – das ist normal. Ein Einzelhandelsunternehmen möchte die Warenverfügbarkeit kennzeichnen. Wenn der Lagerbestand über 50 Stück ist, grünes Häkchen. Wenn zwischen 10 und 50, Orange-Warnung. Wenn unter 10, rotes Licht. Das ist eine Kaskade von Bedingungen.

Oder: Ein Vertriebsleiter schaut auf ein Report und möchte sehen, für welche Produkte die Quote erreicht wurde und für welche nicht. Das ist ja oder nein. Mit IF kann man das direkt im Report visualisieren – nicht im Excel neben dem Report.

Was viele Anfänger nicht wissen: IF und die verwandten logischen Funktionen (AND, OR, NOT) sind nicht einfach nur für bunte Ampeln da. Sie ermöglichen es, komplexe Geschäftsregeln direkt im Datenmodell abzubilden. Eine Rechnung braucht Rechnungsnummern und Datum? IF kann prüfen, ob diese Felder gefüllt sind. Eine Lieferkette braucht Status-Tracking? IF kann verschiedene Status unterschiedlich bewerten.

## Warum diese drei, nicht zehn?

Es gibt hunderte DAX-Funktionen. Aber die allermeisten Anforderungen lassen sich mit Kombinationen dieser drei Bauklötze lösen. SUMX für Aggregationen mit Logik, CALCULATE für Kontext-Änderungen, IF für Entscheidungen.

Darüber hinaus gibt es noch Dinge wie COUNT, DISTINCTCOUNT, oder AVERAGE – aber das sind Variationen des gleichen Gedankens: eine Menge von Daten zusammenfassen.

Wer diese drei versteht, versteht auch, wie man neue Probleme anpackt. Wer versteht, warum man SUMX braucht, kann auch andere Aggregationsmuster lernen. Wer CALCULATE beherrscht, kann später auch mit komplexeren Filter-Szenarien umgehen.

## Der Weg zur Praxis

Die beste Art zu lernen ist, nicht Dokumentation zu lesen, sondern eine konkrete Frage aus dem Geschäft zu nehmen und sie zu beantworten. "Wie viel Umsatz haben wir in der Region Süd erzielt?" ist eine gute Startfrage. "Wie viel war es im gleichen Monat letztes Jahr?" bringt CALCULATE ins Spiel. "Für welche Produkte haben wir die Zielquote erreicht?" macht IF notwendig.

Wir empfehlen, nicht stur alle Funktionen zu durchforsten, sondern das Datenmodell zu verstehen, eine Frage zu stellen und dann die Formel zu bauen, die die Antwort gibt. Das funktioniert besser als das Gegenteil.

Auch hier gilt: Professionelle Reports bauen ist kein Hexenwerk, wenn man die Grundlagen hat und einen klaren Kopf. Die meisten Unternehmen im Mittelstand scheitern nicht an DAX, sondern daran, dass unklar ist, welche Frage man eigentlich stellen möchte. Wenn das klar ist, folgt die Formel oft von selbst.

Wenn Sie sich unsicher sind, wie Sie DAX in Ihrem Unternehmen sinnvoll einsetzen oder ob Power BI überhaupt der richtige Weg ist – gerne schauen wir gemeinsam mit Ihnen auf Ihre konkreten Anforderungen. [Lassen Sie uns unkompliziert ins Gespräch kommen](/kontakt).