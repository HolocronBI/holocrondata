---
layout: ../../layouts/BlogPost.astro
title: "Outlier in Datensaetzen: Fehler oder wertvolle Information?"
excerpt: "Outlier sind Datenpunkte, die aus dem Muster fallen. Wir zeigen, wie Sie unterscheiden, ob sie Messfehler sind oder echte Geschaeftssignale."
date: 2026-12-04
tag: Daten bereinigen
readTime: 5
---

## Das Dilemma mit Ausreissern

In fast jedem Datensatz finden sich Werte, die auffällig anders sind als der Rest. Ein Kunde bestellt plötzlich die zehnfache Menge. Eine Maschine produziert eine Charge mit doppelt so vielen Fehlern wie normal. Ein Verkäufer macht einen Deal, der alle bisherigen Rekorde bricht. Diese Ausreisser – sogenannte Outlier – werfen sofort die Frage auf: Ist das ein Fehler in den Daten, oder zeigt sich da etwas Wichtiges?

Wir erleben regelmässig, dass Unternehmen diese Frage falsch beantworten. Die einen löschen jeden verdächtigen Wert automatisch aus ihren Analysen. Die anderen ignorieren Ausreisser komplett und arbeiten mit Daten, die die Realität nicht widerspiegeln. Beide Ansätze führen zu falschen Entscheidungen.

## Warum Outlier entstehen

Um sinnvoll mit Ausreissern umzugehen, hilft es zu verstehen, woher sie kommen. Ein häufiges Problem ist schlicht ein Erfassungsfehler. Jemand tippt eine Ziffer doppelt, ein Dezimaltrennzeichen sitzt an der falschen Stelle, oder ein Datensatz wird doppelt importiert. Solche technischen Fehler sind echte Probleme und gehören bereinigt.

Es gibt aber auch legitime Gründe für Ausreisser. Ein ungewöhnlich hoher Umsatz kann von einem neuen Grosskundenvertrag stammen. Eine Produktionsanlage, die plötzlich mehr Ausfallzeiten hat, zeigt möglicherweise einen beginnenden Verschleiss. Ein Mitarbeiter, der in einem Monat deutlich weniger Stunden gearbeitet hat, könnte in Elternzeit gegangen sein – völlig normal, aber ein Ausreisser in den Produktivitätsdaten.

Die Fähigkeit, zwischen Fehler und echtem Signal zu unterscheiden, ist zentral. Denn wenn Sie echte Ausreisser löschen, verfälschen Sie Ihre Analysen. Wenn Sie Erfassungsfehler behalten, bekommen Sie schiefe Ergebnisse.

## Wie man Outlier identifiziert

Es gibt verschiedene statistische Methoden, um Ausreisser aufzudecken. Eine einfache Herangehensweise ist die Quartil-Methode: Man schaut sich an, wo die mittleren 50 Prozent der Daten liegen, und markiert Werte, die deutlich darüber oder darunter fallen. Je nachdem, wie streng man dabei ist, kommen mehr oder weniger Ausreisser zum Vorschein.

Anders funktioniert die Standardabweichungs-Methode. Sie schaut, wie weit ein Wert vom Durchschnitt entfernt ist. Ein Wert, der mehr als drei Standardabweichungen vom Mittelwert entfernt liegt, gilt oft als Ausreisser. Wichtig: Diese Methoden sind Werkzeuge zur Identifikation, nicht zur Lösung. Sie helfen Ihnen, verdächtige Datenpunkte zu finden – entscheiden müssen Sie selbst.

## Der entscheidende Schritt: Kontext verstehen

Wir empfehlen, jeden markierten Ausreisser einzeln zu überprüfen. Die Frage ist nicht abstrakt, sondern konkret: Passt dieser Wert zur Realität des Unternehmens?

Beispiel: Im Verkaufsdatensatz gibt es eine Bestellung mit einer Menge, die zehn Mal höher ist als normal. Das könnte ein Tippfehler sein – oder es könnte sein, dass tatsächlich ein Grossunternehmen diese Menge bestellt hat. Um das herauszufinden, schauen Sie in die zugehörigen Daten. Welcher Kunde war es? Gibt es eine Bestellung aus dieser Zeit im System? Passt die Menge zu diesem Kunden?

Oder ein anderes Beispiel: Bei den Maschinenlaufzeiten gibt es einen Tag mit extrem hohen Ausfallzeiten. Das könnte ein Fehler im Messsystem sein – oder die Maschine hatte tatsächlich eine Störung. Prüfbar ist das über Wartungstickets, Schichtberichte oder Gespräche mit dem Schichtleiter.

Dieser Schritt ist zeitaufwändig, aber unvermeidbar. Es gibt keinen statistischen Trick, der Ihnen die Sachkenntnis ersetzt.

## Behandlung von echten Ausreissern

Wenn Sie einen Ausreisser als echt identifizieren, aber für Ihre aktuelle Analyse problematisch ist, gibt es Möglichkeiten, damit umzugehen, ohne die Daten zu verfälschen.

Manche Analyseverfahren reagieren einfach nicht empfindlich auf einzelne Ausreisser – das ist dann eine Eigenschaft der Methode, nicht der Daten. Andere Verfahren ermöglichen es, einzelne Fälle separat zu betrachten. Sie könnten etwa Ihre normale Kundengruppe analysieren und danach separat prüfen, wie sich Ihre Grosskundenaufträge verhalten.

In manchen Fällen lohnt sich auch eine Transformation der Daten. Statt mit den absoluten Werten zu arbeiten, nutzen Sie beispielsweise Prozentsätze oder logarithmische Skalen. Das kann extreme Ausreisser weniger dominant machen, ohne sie zu löschen.

Was definitiv vermeiden sollten Sie: willkürlich Daten entfernen. Jeder gelöschte Datenpunkt muss eine dokumentierte Begründung haben.

## Outlier als Warnsignal

Es gibt noch einen weiteren Grund, Outlier ernst zu nehmen. Sie sind oft ein erstes Warnsignal, dass etwas Neues passiert. Ein unerwarteter Ausreisser in den Fehlquoten kann auf ein Problem bei einem bestimmten Lieferanten hindeuten. Eine ungewöhnliche Verteilung in den Mitarbeiterverfügbarkeiten kann zeigen, dass es ein Burnout-Problem gibt.

Statt Ausreisser einfach wegzuräumen, lohnt sich manchmal die umgekehrte Frage: Was können wir von diesem Ausreisser lernen? Das ist besonders wertvoll in Bereichen wie Qualitätssicherung, Vertrieb oder Ressourcenplanung.

## Fazit

Ausreisser sind weder pauschal zu löschen noch zu ignorieren. Die richtige Antwort auf die Frage, ob ein Outlier ein Fehler oder eine wertvolle Information ist, lautet fast immer: Das kommt drauf an. Es kommt auf den Kontext an, auf die Datenquelle, auf das Geschäftswissen.

Unsere Empfehlung: Entwickeln Sie einen systematischen Prozess. Definieren Sie, welche Datenpunkte als Ausreisser gelten. Dokumentieren Sie, warum Sie einen Ausreisser behalten oder entfernen. Und nutzen Sie diesen Prozess nicht nur zur Datenbereinigung, sondern auch zur Identifikation von echten Geschäftssignalen.

Wenn Sie bei der Bereinigung Ihrer Datensätze unsicher sind oder systematisch vorgehen möchten, [kontaktieren Sie uns gerne](/kontakt). Wir helfen Ihnen, die richtige Balance zwischen Datenqualität und Aussagekraft zu finden.