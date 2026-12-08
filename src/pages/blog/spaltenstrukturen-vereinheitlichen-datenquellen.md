---
layout: ../../layouts/BlogPost.astro
title: "Spaltenstrukturen vereinheitlichen: Wie man heterogene Datenquellen harmonisiert"
excerpt: "Unterschiedliche Systeme speichern gleiche Informationen völlig verschieden. Wir zeigen, wie man Spaltenstrukturen harmonisiert und Daten zusammenführt."
date: 2026-12-08
tag: Daten bereinigen
readTime: 5
---

## Das Problem der fragmentierten Datenlandschaft

Viele Unternehmen mit mehreren Betriebsstätten, Tochterfirmen oder über die Jahre gewachsenen IT-Systemen kennen dieses Szenario: Die gleiche Information — beispielsweise eine Kundenadresse oder eine Produktkategorie — existiert in völlig unterschiedlichen Formaten nebeneinander. Ein System speichert Vornamen und Nachname in separaten Feldern, ein anderes kombiniert sie in einer Spalte. Das eine Verkaufssystem führt Länder als zwei-stellige Ländercode, das andere als vollständigen Namen. Eine Datenbank kennt nur "Ja" und "Nein", eine andere arbeitet mit "True" und "False" oder sogar numerischen Werten.

Wenn man später diese Quellen zusammenbringen möchte — für Reporting, für eine neue Business-Intelligence-Lösung oder für die Konsolidierung in einem zentralen Data Warehouse — wird diese Fragmentierung zum echten Hindernis. Die Auswertungen werden fehlerhaft. Duplikate entstehen. Analysen, die scheinbar einfach sein sollten, werden zum Projekt.

## Warum Spaltenstrukturen so unterschiedlich sind

Wir sehen in der Praxis oft, dass diese Unterschiede historisch gewachsen sind. Jedes System wurde zu einer anderen Zeit beschafft, oft von unterschiedlichen Anbietern, manchmal sogar intern entwickelt. Die Anforderungen waren immer leicht verschieden. Ein System brauchte Flexibilität bei Namensvarianten, ein anderes sollte kompakte Speicherung ermöglichen. Niemand plante von vorne herein ein unternehmensweites Datenformat.

Hinzu kommt: Wenn Systeme lange im Einsatz sind, entstehen auch organisch kleine Abweichungen. Felder werden erweitert, Werte werden anders interpretiert, Dezimaltrennzeichen variieren zwischen Komma und Punkt. Was anfangs standardisiert war, zerfasert mit der Zeit.

## Der erste Schritt: Bestandsaufnahme und Dokumentation

Wir empfehlen, zunächst konsequent zu inventarisieren, wie die Spalten und ihre Werte wirklich aussehen. Das klingt trivial, ist aber essentiell. Man sollte für jede relevante Datenquelle dokumentieren:

Welche Spalten gibt es? Wie heißen sie genau? Welche Datentypen sind definiert (Text, Zahl, Datum)? Welche Werte kommen tatsächlich vor? Sind Leerzeichen möglich? Wie werden Dezimalzahlen kodiert? Gibt es Abkürzungen oder Codes, und falls ja — nach welchem Standard?

Für ein einfaches Beispiel: Wenn eine Spalte "Status" heißt, könnte sie "Aktiv" und "Inaktiv" enthalten, oder "A" und "I", oder "1" und "0", oder sogar "True" und "False". Wenn man das nicht dokumentiert, entstehen bei der Zusammenführung Fehler.

Diese Bestandsaufnahme sollte nicht aus Gesprächen oder Dokumentation bestehen — sondern aus der tatsächlichen Analyse der Daten selbst. Ein Blick in die Realität zeigt oft, dass die dokumentierten Strukturen nicht dem entsprechen, was wirklich in den Systemen steht.

## Harmonisierung: Ein zentrales Format definieren

Auf Basis dieser Bestandsaufnahme wird es möglich, einen harmonisierten Standard zu entwerfen. Das heißt nicht, die Quelltabellen zu verändern. Vielmehr erstellt man eine konzeptionelle Abbildung: Wie sollen die Daten aussehen, wenn sie in einem zentralen System zusammenlaufen?

Für Namensdaten könnte man beschließen, dass immer ein Vorname und ein Nachname separat gespeichert werden, beide als Text ohne führende oder nachfolgende Leerzeichen. Für Länder könnte man sich auf den ISO-3166-1-Alpha-2-Standard einigen — zwei Buchstaben, immer in Großbuchstaben. Für Datumsangaben entscheidet man: ISO-Format YYYY-MM-DD, keine Zeitzone, keine Millisekunden.

Das Wichtige: Diese Entscheidung muss konsequent dokumentiert sein. Sie ist der Vertrag, nach dem alle Systeme ihre Daten liefern werden.

## Die Transformation: Von Quelle zum Standard

Jetzt folgt die praktische Arbeit. Für jede Quelle schreibt man eine Transformationlogik auf, die die bestehenden Spalten in das neue Format überführt. Häufige Transformationen sind:

Trimmen: Leerzeichen am Anfang und Ende entfernen. Ein Kunde kann versehentlich mit einem Leerzeichen eingetragen sein — das führt sonst zu Duplikaten beim Abgleich.

Groß- und Kleinschreibung vereinheitlichen. Ein System speichert "DEUTSCHLAND", ein anderes "deutschland". In Analysen sollen beide als gleich gelten.

Werte ersetzen oder neu kodieren. Wenn System A "M" und "F" nutzt, System B aber "Männlich" und "Weiblich", braucht man eine Zuordnung, die beide auf ein einheitliches Format mapped — etwa "male" und "female".

Datentypen konvertieren. Wenn eine Quelle ein Datum als Text "31.12.2023" speichert, muss es in ein echtes Datum konvertiert werden.

Aufteilen oder Kombinieren. Wenn eine Quelle "Mustermann, Hans" speichert, man aber getrennte Felder braucht, muss der String aufgeteilt werden.

Null-Werte behandeln. Unterschiedliche Systeme drücken "keine Angabe" unterschiedlich aus: manchmal als NULL, manchmal als leerer String, manchmal als "-" oder "N/A". Man einigt sich auf einen Standard.

## Praktisches Beispiel: Produktkategorien harmonisieren

Um das konkreter zu machen: Ein mittelständisches Handelsunternehmen hat drei Verkaufssysteme. In System A sind Produkte unter "Elektronik", "Möbel", "Kleidung" kategorisiert. System B arbeitet mit Nummern: 1, 2, 3, 4, 5 — aber niemand kennt mehr die genaue Zuordnung. System C nutzt ein Kategorie-Baum-System, bei dem auch "Elektronik > Großgeräte > Kühlgeräte" möglich ist.

Wir empfehlen, einen Master-Katalog zu schaffen: eine definitive Liste aller gültigen Kategorien, etwa "Electronics", "Furniture", "Apparel". Dann erstellt man für jedes der drei Systeme eine explizite Transformationsregel. System A kann direkt gemappt werden. Bei System B müssen die Codes zunächst durch Recherche aufgelöst werden — nur dann lässt sich die Zuordnung automatisieren. System C wird auf die Hauptkategorie reduziert.

Der Clou: Diese Transformationsregeln werden dokumentiert und versioniert. Wenn später jemand fragt, warum Code 3 aus System B zu "Furniture" wird, findet man die Antwort sofort.

## Validierung und Qualitätssicherung

Nach der Transformation ist vor der Validierung. Wir empfehlen, konkrete Prüfungen einzubauen:

Sind nach der Transformation noch NULL-Werte vorhanden, wo keine erlaubt sind? Gibt es noch Leerzeichen, wo sie nicht sein sollen? Fallen bei der Harmonisierung Datensätze weg? Entstehen Duplikate, die vorher nicht existierten?

Am besten lässt man diese Validierungen automatisiert laufen, jeden Mal wenn neue Daten kommen. So fällt auf, wenn plötzlich ein System mit einem neuen, unbekannten Wert startete — und man kann schnell reagieren.

## Die laufende Wartung: Der oft unterschätzte Teil

Harmonisierung ist kein One-Time-Projekt. Systeme ändern sich. Neue Quellen kommen hinzu. Werte, die lange nicht vorkamen, treten plötzlich auf. Wir empfehlen, die Transformationslogiken regelmäßig zu überprüfen und die Dokumentation aktuell zu halten. Das verhindert, dass der harmonisierte Datenbestand nach einigen Monaten wieder fragmentiert.

Auch empfiehlt es sich, ein Team oder einen Verantwortlichen zu benennen, der die Datenstandards überwacht. Das ist keine große Aufgabe, aber es braucht Kontinuität.

## Erste praktische Schritte

Mit einer Harmonisierung muss man nicht gleich das ganze Unternehmen umstellen. Es macht Sinn, mit einer Quelle oder einer kritischen Spalte zu beginnen — beispielsweise mit Kundendaten und der Spalte "Kundenname". Man dokumentiert, transformiert, validiert und lernt aus dem Projekt. Die nächste Spalte wird dann leichter.

Wenn später eine neue Reporting-Lösung geplant ist oder ein Data Warehouse aufgebaut wird, zahlt sich diese Vorarbeit massiv aus. Die Daten sind bereiter, die Integrationsprojekte schneller, die Ergebnisse zuverlässiger.

Wir helfen Unternehmen gerne, solche Harmonisierungsprojekte zu strukturieren und umzusetzen. Falls Sie gerade mit fragmentierten Daten kämpfen oder eine Integration mehrerer Systeme planen: Schauen Sie sich unsere [Kontaktseite](/kontakt) an. Ein kurzer Austausch klär oft schon, wo die größten Hebel liegen.