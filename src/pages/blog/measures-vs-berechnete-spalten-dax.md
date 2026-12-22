---
layout: ../../layouts/BlogPost.astro
title: "Measures vs. berechnete Spalten in DAX: Wann was sinnvoll ist"
excerpt: "Measures und berechnete Spalten lösen unterschiedliche Probleme. Wir zeigen, wie Sie die richtige Wahl treffen und Performance-Probleme vermeiden."
date: 2026-12-22
tag: Modelle & Reports
readTime: 5
---

## Das Dilemma der DAX-Anfänger

Wer mit Power BI oder Analysis Services arbeitet, steht früher oder später vor einer Entscheidung: Soll ich die Berechnung als Measure oder als berechnete Spalte implementieren? Die Antwort lautet fast immer: Es kommt darauf an. Und genau das macht es schwierig.

In unserer Arbeit sehen wir regelmäßig Datenmodelle, in denen diese Entscheidung ad hoc getroffen wurde — mit Konsequenzen für Performance, Wartbarkeit und Speicherbedarf. Wir zeigen dir, wie du die richtige Wahl triffst.

## Berechnete Spalten: Daten mit Kontext berechnen

Eine berechnete Spalte ist eine neue Spalte in deiner Faktentabelle oder Dimensionstabelle, deren Werte zur Ladezeit berechnet werden. Sie existiert als konkreter Wert in deinem Modell — genau wie jede andere Spalte auch.

Stellen wir uns vor, du hast eine Tabelle mit Verkaufstransaktionen. Jede Zeile enthält den Bruttobetrag und den Steuersatz. Du möchtest die Steuern berechnen — das ist ein klassischer Anwendungsfall für eine berechnete Spalte. Die Berechnung läuft zeilenweise: Der Steuerbetrag wird für jede einzelne Transaktion ermittelt und gespeichert.

Berechnete Spalten sind sinnvoll, wenn:

- Du Werte brauchst, die sich auf Einzeldatensätze beziehen
- Die Berechnung nicht von Filterung oder Kontext abhängt
- Du die Ergebnisse für Sortierung oder Gruppierung brauchst
- Die Anzahl der Zeilen überschaubar ist

Das letzte Punkt ist wichtig. Eine berechnete Spalte wird für jede Zeile berechnet — wenn deine Faktentabelle eine Million Zeilen hat, entstehen auch eine Million berechnete Werte. Das verbraucht Speicher und verlangsamt das Laden des Modells.

## Measures: Dynamische Aggregationen

Measures sind anders. Sie werden nicht zur Ladezeit berechnet, sondern erst dann, wenn du sie in einem Report verwendest. Ein Measure reagiert dynamisch auf Filter und Kontext — es liefert also unterschiedliche Ergebnisse je nachdem, welche Daten gerade sichtbar sind.

Stellen wir uns vor, du möchtest den Gesamtumsatz eines Jahres berechnen. Das ist ein perfekter Use-Case für ein Measure. Das Measure wird erst dann ausgeführt, wenn jemand ein Dashboard öffnet und einen bestimmten Zeitraum filtert. Dann summiert das Measure alle relevanten Positionen auf.

Measures sind sinnvoll, wenn:

- Die Berechnung auf Basis von Filtern oder Kontext unterschiedliche Ergebnisse liefert
- Du Aggregationen benötigst (Summe, Durchschnitt, Zählung)
- Du Performance sparen möchtest — der Speicher wird nicht belastet
- Die Logik komplex ist und sich möglicherweise noch ändert

## Ein praktisches Beispiel: Rabattsystem

Nimm an, du verkaufst Produkte mit gestaffelten Rabatten. Die Rabatte hängen von Menge und Kundentyp ab. Wie implementierst du das?

Falsch: Eine berechnete Spalte für jeden Rabatt. Du würdest den Rabatt auf Ebene der Einzeltransaktionen berechnen und speichern. Das funktioniert, kostet aber Speicher und ist starr.

Richtig: Ein Measure, das Rabatte berechnet. Das Measure reagiert auf Filter — wenn der Benutzer einen bestimmten Kunden oder ein Produkt wählt, berücksichtigt das Measure automatisch die richtigen Rabattstufen. Die Berechnung ist flexibel und speichereffizient.

Aber warte: Was ist mit der Produktkategorie? Wenn du die Kategorie brauchst, um Produkte zu gruppieren, das ist eine berechnete Spalte. Die Kategorie ist ein Attribut des Produkts, kein Ergebnis einer Aggregation. Sie wird einmal berechnet und ist für alle Reports verfügbar.

## Die Performance-Falle

Ein häufiger Fehler ist, Measures als berechnete Spalten zu implementieren. Konkret: Du brauchst dynamische Berechnungen, aber du schreibst sie als Spalten, weil es sich einfacher anfühlt. Das Ergebnis ist ein aufgeblähtes Modell, das langsam lädt und viel RAM frisst.

Umgekehrt gibt es Fälle, in denen man zu viele Measures schreibt. Wenn die Berechnung wirklich nur auf Einzeldatensätze zutrifft und sich niemals ändert, dann ist eine berechnete Spalte oft die bessere Wahl.

Die Entscheidung ist also nicht ideologisch, sondern pragmatisch: Was kostet weniger? Was ist wartbarer? Wie stark ändert sich die Anforderung?

## Kleine Checkliste für die Entscheidung

Frag dich vor der Implementierung: Brauche ich das Ergebnis dieser Berechnung in jedem Report? Hängt das Ergebnis von Filtern ab? Ist die zugrunde liegende Tabelle sehr groß? Wird die Logik sich in Zukunft ändern?

Wenn du bei einer dieser Fragen mit Ja antwortest, ist wahrscheinlich ein Measure die bessere Wahl. Wenn alle Fragen mit Nein beantwortet werden, könnte eine berechnete Spalte Sinn machen.

## Fazit

Measures und berechnete Spalten sind Werkzeuge für unterschiedliche Probleme. Measures sind flexibel, speichereffizient und dynamisch. Berechnete Spalten sind einfach, aber speicherintensiv und starr. Die richtige Wahl hängt von deinen konkreten Anforderungen ab — und davon, ob die Anforderung morgen schon anders aussieht.

Wenn du unsicher bist, ob dein Modell richtig strukturiert ist, schauen wir uns das gerne gemeinsam an. [Kontaktiere uns](/kontakt), um zu besprechen, wie wir dich unterstützen können.