---
layout: ../../layouts/BlogPost.astro
title: "Power Query vs. DAX: Was wohin gehört"
excerpt: "Power Query und DAX sind beide mächtige Werkzeuge in Power BI – aber sie lösen unterschiedliche Probleme. Wir zeigen, wo jedes Tool seinen Platz hat."
date: 2026-12-28
tag: Modelle & Reports
readTime: 5
---

# Power Query vs. DAX: Was wohin gehört

In der täglichen Arbeit mit Power BI stoßen Unternehmen regelmäßig auf die gleiche Frage: Soll ich das in Power Query oder in DAX lösen? Die Antwort fällt vielen schwer, weil beide Technologien auf den ersten Blick ähnlich wirken – beide können Daten transformieren, beide können berechnen. Doch sie verfolgen fundamentale unterschiedliche Zwecke.

Wir erleben in Gesprächen mit Entscheidungsträger:innen häufig, dass diese Unterscheidung verschwimmt. Das führt zu ineffizienten Modellen, zu Performance-Problemen und zu Lösungen, die schwer zu warten sind. Deshalb lohnt sich eine klare Abgrenzung.

## Die grundlegende Unterscheidung

Die einfachste Faustregel lautet: Power Query formt die Daten, DAX arbeitet mit ihnen. Power Query ist das Werkzeug der Datenvorbereitung – es bereinigt, transformiert und strukturiert Rohdaten, bevor sie ins Datenmodell fließen. DAX hingegen ist die Sprache für Berechnungen und Analysen auf Basis eines bereits strukturierten Modells.

Das klingt abstrakt, wird aber schnell konkret: Wenn Daten aus verschiedenen Quellen kommen und unterschiedliche Formate haben, wenn Spalten umbenannt oder Zeilen gefiltert werden müssen, wenn Daten zusammengefasst oder aufgeteilt werden sollen – das ist die Welt von Power Query. Hier passiert die handwerkliche Arbeit der Datenbereinigung.

DAX kommt ins Spiel, wenn die Daten bereits sauber sind und es um Auswertungen geht. Hier werden Summen gebildet, prozentuale Anteile berechnet, Vergleiche angestellt oder Trends analysiert. DAX arbeitet auf dem bereinigten, strukturierten Modell und erzeugt die Kennzahlen, die Geschäftsführer:innen sehen wollen.

## Ein praktisches Szenario

Stellen wir uns ein Unternehmen vor, das Verkaufsdaten aus zwei Systemen bezieht: Einem alten System aus dem Lager und einem neuen ERP-System im Vertrieb. Die Daten unterscheiden sich in Spaltenbezeichnungen, Datumsformaten und Sortierung. Zudem gibt es Duplikate, und einige Datensätze haben unvollständige Informationen.

Hier beginnt die Arbeit in Power Query. Die unterschiedlichen Quellen werden geladen, ihre Strukturen angeglichen, die Duplikate entfernt, Lücken gefüllt. Das Datumsformat wird vereinheitlicht, Spalten werden umbenannt nach einem einheitlichen Schema. Am Ende dieses Prozesses liegt ein sauberer, konsistenter Datensatz vor – bereit für die Analyse.

Nun sollen aus diesen Daten Erkenntnisse entstehen: Welche Produkte haben im letzten Quartal den höchsten Umsatz? Wie hat sich der Trend vom Vorjahr entwickelt? Welcher Mitarbeiter hat die beste Quote? Diese Fragen beantwortet DAX. Hier werden Summen gebildet, bedingte Logiken angewendet, Zeitvergleiche hergestellt.

## Warum die Grenze wichtig ist

Die klare Trennung zwischen Power Query und DAX schafft Ordnung auf mehreren Ebenen.

Zum einen verbessert sich die Performance. Power Query lädt Daten einmal – beim Refresh des Modells. DAX hingegen wird bei jeder Interaktion mit dem Report ausgeführt. Wenn Transformationen, die in Power Query hätten stattfinden sollen, stattdessen in DAX gelöst werden, muss DAX diese Transformationen bei jeder Benutzerinteraktion neu durchführen. Das macht Reports langsam.

Zum anderen wird der Code wartbar. Ein sauberes Datenmodell, das von Power Query hergestellt wird, ist der Grundstein. DAX-Berechnungen können sich auf dieses Fundament verlassen und bleiben dadurch überschaubar. Wenn Datenvorbereitung und Berechnung vermischt werden, wird es schnell chaotisch – neue Entwickler:innen verstehen den Code nicht mehr, Fehler entstehen leicht, Anpassungen werden zum Risiko.

Zum dritten bleibt die Lösung flexibel. Wenn sich an den Anforderungen etwas ändert – etwa weil eine neue Datenquelle hinzukommt oder ein Filter anders gesetzt werden muss – lässt sich das in Power Query anpassen, ohne dass die DAX-Logik angefasst werden muss. Die Rollen bleiben sauber getrennt.

## Typische Aufgaben für Power Query

In Power Query gehören Datenbereinigung, Konsolidierung verschiedener Quellen, Datentyp-Umwandlungen, das Entfernen von Duplikaten, das Füllen von Lücken, das Trennen oder Kombinieren von Spalten und die Filterung von Rohdaten. Auch das Umbenennen von Spalten, das Neuordnen von Zeilen und das Hinzufügen berechneter Spalten für rein technische Transformationen (nicht für Geschäftslogik) gehört hierher.

Eine Faustregel: Wenn die Transformation die Form oder Struktur der Daten verändert, gehört sie in Power Query.

## Typische Aufgaben für DAX

DAX ist für Aggregationen zuständig – Summen, Durchschnitte, Zählungen. DAX berechnet Vergleiche zwischen Perioden, Prozentanteile, Rang-Platzierungen. DAX implementiert Geschäftslogik: Wie wird Umsatz tatsächlich definiert? Welche Rechnungsarten sind im Standard-KPI enthalten? DAX schafft Hierarchien, berechnet Prognosen und stellt Daten in verschiedenen Perspektiven bereit – jeweils für unterschiedliche Nutzende und unterschiedliche Fragen.

Eine Faustregel: Wenn die Transformation eine geschäftliche Frage beantwortet, gehört sie in DAX.

## Die häufigsten Fehler

In der Praxis sehen wir immer wieder, dass Unternehmen zu viel in DAX zu lösen versuchen. Besonders beliebt ist die Versuchung, in DAX zu filtern oder zu transformieren, weil es schneller aussieht als der Umweg über Power Query. Das führt zu schlecht performanten Reports und schwer zu wartenden Lösungen.

Der andere Fehler ist seltener, aber nicht minder problematisch: Zu viel handwerkliche Arbeit in Power Query, wenn sie eigentlich in DAX gehörte. Das führt zu aufgeblähten Datenmodellen, in denen Informationen redundant vorliegen.

## Die Balance finden

Wir empfehlen, bei jedem Problem zunächst zu fragen: Ist dies eine Datenvorbereitung (Power Query) oder eine Auswertung (DAX)? Die Antwort fällt dann meist klar aus. Power Query sollte das Modell klein und schlank halten. DAX sollte die volle Rechenpower des Modells nutzen, um komplexe Fragen zu beantworten.

Ein gutstrurkturiertes Datenmodell spart Zeit bei der Wartung, verbessert die Performance und macht die Lösung nachvollziehbar – für das aktuelle Team und für künftige Entwickler:innen.

Falls Sie unsicher sind, ob Ihre aktuelle Lösung die richtige Balance gefunden hat, werfen Sie einen Blick auf Ihre Power Query-Schritte und Ihre DAX-Formeln. Wo verschwimmt die Grenze? Wo könnte eine klare Aufteilung das System vereinfachen? Wir helfen Ihnen gerne, diese Fragen zu klären.

[Kontaktieren Sie uns](/kontakt) – wir schauen uns Ihre Modelle gerne gemeinsam an.