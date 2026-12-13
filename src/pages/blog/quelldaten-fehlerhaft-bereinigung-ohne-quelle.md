---
layout: ../../layouts/BlogPost.astro
title: "Wenn Quelldaten fehlerhaft sind: Wie man mit dem Problem umgeht ohne die Quelle zu ändern"
excerpt: "Fehlerhafte Daten in der Quelle sind ein häufiges Problem. Wir zeigen, wie man die Daten auf der Ebene der Verarbeitung bereinigt, ohne die ursprüngliche Quelle anzutasten."
date: 2026-12-13
tag: Daten bereinigen
readTime: 5
---

## Das Problem: Fehlerhafte Quelldaten, die man nicht ändern kann

In der Praxis erleben wir immer wieder dasselbe Szenario: Ein Unternehmen bezieht Daten aus einem System, das es nicht selbst kontrolliert. Das kann ein ERP-System eines Partners sein, eine Legacy-Anwendung, die niemand anfassen darf, oder eine externe Datenquelle, bei der Änderungen Wochen dauern würden. Und natürlich: Die Daten sind fehlerhaft.

Es gibt darin Duplikate, Tippfehler, inkonsistente Formate, fehlende Werte oder logische Unstimmigkeiten. Man könnte die Quelle reparieren, aber das ist entweder technisch unmöglich, politisch unerwünscht oder organisatorisch nicht zu vertreten.

Was tun?

Die Antwort liegt in einer Strategie, die wir Transformationsebenen-Bereinigung nennen: Man lässt die Quelle unverändert, arbeitet aber mit den Daten in einer Zwischenschicht, bevor sie in die finale Analyse oder das Reporting fließen. Das ist nicht nur machbar, sondern oft die sauberere Lösung.

## Warum die Quelle selbst nicht berühren?

Es gibt gute Gründe, die Quelldaten intakt zu lassen. Erstens schafft man damit eine nachverfolgbare Differenz: Man kann jederzeit sehen, was die Quelle liefert und wie man es transformiert hat. Das ist wertvoll für Debugging und für die Nachvollziehbarkeit von Zahlen.

Zweitens: Wenn mehrere Systeme die gleiche Quelle nutzen, beeinflussen Änderungen an der Quelle potenziell alle Konsumenten. Das ist riskant. Mit einer Transformationsschicht habt ihr die Kontrolle über euer spezifisches Reporting, ohne andere Abteilungen zu beeinflussen.

Drittens gibt es in vielen Unternehmen strikte Regeln, wer was ändern darf. Die Quelldaten zu modifizieren könnte gegen diese Regeln verstoßen oder erfordert lange Genehmigungsprozesse.

## Die Transformationsschicht: Praktische Ansätze

Wir empfehlen, sich die Daten beim Eingang anzuschauen und dort die Probleme zu lösen. Das funktioniert auf verschiedenen Ebenen.

**Auf der ETL- oder ELT-Ebene:** Wenn Daten aus der Quelle in ein Datenlager oder eine Datenbank gepumpt werden, geschieht das üblicherweise durch ein Skript oder ein Tool. Genau dort kann man die Bereinigung einbauen. Beim Laden der Daten werden Duplikate erkannt und dedupliziert, Tippfehler mit Referenztabellen abgeglichen, Datentypen standardisiert, fehlende Werte werden entweder gefüllt oder gekennzeichnet.

**Im Datenlager selbst:** Viele Unternehmen haben inzwischen ein zentrales Datenlager oder Data Lake. Dort können bereinigungsregeln als zusätzliche Spalten oder sogar als separate Tabelle definiert werden. Die Quelldaten bleiben intakt, aber es gibt berechnete Felder oder eine Bereinigungslogik, die beim Abfragen aktiv wird.

**Im Reporting-Tool:** Manche Probleme lassen sich elegant erst im Reporting-Tool lösen. Wenn ein Business-Intelligence-Tool die Daten visualisiert, können dort Filter, Transformationen und Validierungen stattfinden. Duplikate werden mit eindeutigen Identifikatoren erkannt, Kategorien werden standardisiert, Ausreißer werden gekennzeichnet.

## Konkrete Beispiele aus der Realität

Stellen wir uns ein Unternehmen vor, das Kundendaten aus mehreren Quellen bezieht. Eine Quelle liefert Kundennamen in unterschiedlichen Formaten: manchmal "Müller, Hans", manchmal "hans mueller", manchmal "HANS MUELLER". Die Daten können nicht in der Quelle standardisiert werden, da dort viele andere Systeme dranhängen.

Wir würden diese Daten beim Eingang in die Transformationsschicht standardisieren. Der Name wird auf Großbuchstaben normalisiert, Umlaute werden konsistent transkribiert (oder nicht), und es wird ein zusätzliches Feld angelegt, das die Wahrscheinlichkeit angibt, dass zwei Einträge dieselbe Person sind. Im Reporting kann man dann wählen, ob man deduplizieren möchte oder beide Versionen zeigen will.

Anders Beispiel: Ein Unternehmen bezieht Verkaufsdaten von einem Partnersystem, bei dem die Produktkategorien inkonsistent gepflegt werden. Der Artikel "Schraube M5" steht mal in der Kategorie "Hardware", mal in "Verschleißteile", manchmal in "Sonstiges". Statt die Quelle zu ändern, legt man eine Zuordnungstabelle an, die Produktnamen auf korrekte Kategorien abbildet. Diese wird beim Laden der Daten abgeglichen. Damit das funktioniert, braucht man eine Wartung dieser Tabelle, aber die liegt jetzt in der Hand des Unternehmens, nicht des Partners.

Oder: Zahlendaten aus Legacy-Systemen kommen mit fehlenden Werten oder Platzhaltern wie "N/A" oder "9999". Bei der Transformation definiert man, wie mit diesen Werten umgegangen wird. Werden sie als NULL interpretiert? Werden sie entfernt? Wird ein Standardwert gesetzt? Das alles geschieht in der Bereinigungslogik, nicht in den Quelldaten.

## Häufige Fallstricke

Es gibt aber auch Probleme, die dieser Ansatz nicht komplett löst. Wenn die Fehler so fundamental sind, dass man nicht weiß, wie man sie korrigieren soll, nützt auch die beste Transformationsschicht nichts. Wenn zum Beispiel ein Datensatz völlig widersprüchliche Informationen enthält, kann man ihn bereinigen, aber man weiß nicht, was die Wahrheit ist.

Auch: Die Transformationsschicht selbst wird zu Code oder Konfiguration, die gepflegt werden muss. Wenn diese Regeln nicht dokumentiert sind oder ständig ad-hoc angepasst werden, verliert man wieder die Nachverfolgbarkeit und Zuverlässigkeit.

Und es gibt einen klassischen Fehler: Man behebt Symptome, nicht die Ursache. Wenn die Quelldaten dauerhaft fehlerhaft sind, ist das ein Symptom für ein tieferes Problem in den Quelltäten. Irgendwann sollte man der Frage nachgehen, warum die Daten überhaupt so schlecht sind.

## Eine nachhaltige Strategie

Wir empfehlen, das Problem auf zwei Ebenen gleichzeitig anzugehen. Kurzfristig: Die Transformationsschicht aufbauen und die Daten dort bereinigen. Das gibt euch sofort bessere Daten zum Arbeiten und schafft Nachverfolgbarkeit.

Langfristig: Mit dem Besitzer der Quelle reden. Warum sind die Daten fehlerhaft? Kann man dort etwas verbessern? Vielleicht sind es Trainings-probleme, Validierungslücken in der Software, oder einfach nur fehlende Priorisierung. Mit konkreten Beispielen aus eurer Transformationsschicht könnt ihr das Gespräch führen.

Am Ende wird die beste Datenqualität immer an der Quelle erreicht. Aber bis dahin — und manchmal auch danach — ist eine intelligente Transformationsschicht ein professioneller und zuverlässiger Weg, damit umzugehen.

Wenn euer Unternehmen mit ähnlichen Problemen kämpft, schauen wir uns gerne an, wie eine Transformationslogik für eure spezifische Situation aussehen könnte. Schreibt uns — wir helfen bei der Planung: [Kontakt aufnehmen](/kontakt)